---
status: 활성
verified: 2026-12-28
---
# VXLAN 패킷은 커널 수신 경로를 두 번 올라간다 — 바깥 패킷은 호스트의 INPUT 을 지난다

> 물리 NIC 로 들어온 VXLAN 패킷은 평범한 UDP 패킷으로 소켓까지 올라간 뒤 거기서 껍질을 벗는다.
> 벗겨진 안쪽 패킷은 VXLAN 장치로 들어온 새 패킷처럼 수신 경로를 처음부터 다시 탄다.
> 그래서 호스트 INPUT 이 터널 UDP 포트를 막으면 오버레이 전체가 끊기고, 가상 스위치 플로우를 봐도 원인이 안 보인다.
> 물리 NIC 와 VXLAN 장치 두 곳을 캡처해 비교하면 어느 구간인지 갈린다.

## 왜 그렇게 동작하나

- `[코드]` VXLAN 장치가 켜지면 커널이 UDP 소켓을 열고 `encap_rcv` 에 `vxlan_rcv` 를 등록한다(drivers/net/vxlan.c, net/ipv4/udp_tunnel_core.c). UDP 수신 처리는 이 함수가 있으면 소켓 버퍼에 넣지 않고 바로 부른다.
- `[코드]` 따라서 바깥 패킷은 UDP 에 닿기 전에 PREROUTING, 입력 라우팅, INPUT 을 모두 지난다.
- `[코드]` `vxlan_rcv()` 는 skb 의 장치를 VXLAN 장치로 바꾸고 `gro_cells_receive()` 로 코어별 대기열에 넣는다. 그 뒤 softirq 가 꺼내 수신 경로를 다시 시작한다. 패킷 데이터를 복사하지 않는다.
- `[추정]` Open vSwitch 는 VXLAN 장치 하나를 터널 여럿이 공유하고, skb 메타데이터의 VNI 와 바깥 IP 로 터널 포트를 가른다. OVS 쪽 소스에서 이 매칭 부분은 확인하지 않았다.

```
물리 NIC → tcpdump(물리) → PREROUTING → 라우팅 → INPUT → UDP 소켓 → vxlan_rcv()
                                                                        ↓ skb 의 장치를 바꿈
        VXLAN 장치 → tcpdump(VXLAN 장치) → tc ingress → rx_handler(OVS, 브리지)
```

## 확인하는 방법

```
$ grep -n "encap_rcv = vxlan_rcv\|gro_cells_receive" drivers/net/vxlan.c      # v5.15
1944:	gro_cells_receive(&vxlan->gro_cells, skb);
3543:	tunnel_cfg.encap_rcv = vxlan_rcv;
```

| 물리 NIC 캡처 | VXLAN 장치 캡처 | 볼 곳 |
| --- | --- | --- |
| 없음 | 없음 | 서버 도착 전, RX ring, XDP, 또는 하드웨어 오프로드 |
| 있음 | 없음 | 호스트 INPUT, rp_filter, 터널 끝점 IP |
| 있음 | 있음 | 가상 스위치 플로우, 그 뒤 구간 |

## 이 노트가 틀렸다면

- 호스트 INPUT 에서 터널 UDP 포트를 DROP 했는데도 VXLAN 장치 캡처에 안쪽 패킷이 계속 보인다(오프로드 없음) → 바깥 패킷이 INPUT 을 지난다는 주장이 틀렸다
- 같은 안쪽 패킷이 물리 NIC 캡처에는 없고 VXLAN 장치에만 있다 → 오프로드나 다른 수신 경로가 있다는 뜻이고 적용 범위가 좁아진다

## 적용 범위

- 리눅스 5.15, 커널 VXLAN 장치를 쓰는 구성. 커널 datapath 를 쓰는 Open vSwitch 도 여기 해당한다
- 터널 끝점 IP 가 호스트의 물리 NIC 에 직접 있는 구성 기준
- DPDK 나 하드웨어 오프로드는 해당하지 않는다

## 함정

- ⚠️ VNI 는 물리 NIC 캡처에서만 보인다. VXLAN 장치에서는 이미 벗겨져 있다
- ⚠️ 이 UDP 소켓은 커널이 연 것이라 `ss -ulnp` 에 프로세스 이름이 비어 있다. 비어 있다고 고장이 아니다
- 💡 안쪽 패킷은 VXLAN 장치가 가상 스위치의 포트면 호스트 iptables 를 지나지 않는다. 바깥 패킷에 건 규칙과 안쪽 패킷에 건 규칙은 서로 다른 곳에 있어야 한다

## 검증 이력

| 날짜 | 무엇을 했나 | 결과 |
| --- | --- | --- |
| 2026-12-28 | 최초 작성 | `[코드]` 기반. INPUT DROP 재현은 하지 않음 |

## 관련

- [[rx-capture-sits-after-xdp-and-before-iptables]]
- [[vpn-encapsulates-ip-packets-vxlan-encapsulates-ethernet-frames]]
- [[virtual-switch-port-skips-host-iptables]]
