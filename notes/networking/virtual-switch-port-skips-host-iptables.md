---
status: 활성
verified: 2026-12-28
---
# OVS 포트로 들어온 패킷은 호스트 iptables 를 지나지 않는다 — rx_handler 가 IP 스택보다 앞이다

> 네트워크 장치를 Open vSwitch 의 포트로 붙이면 그 장치에 rx_handler 가 등록되고, 패킷은 IP 스택에 가기 전에 OVS 가 가져간다.
> 그래서 그 장치로 들어온 패킷에는 호스트의 PREROUTING, 라우팅, INPUT, FORWARD 규칙이 적용되지 않는다.
> 서버 전체에서 OVS 와 iptables 중 하나만 쓴다는 뜻은 아니다. 장치 하나를 지나는 순간에만 갈린다.

## 왜 그렇게 동작하나

- `[코드]` `__netif_receive_skb_core()` 는 장치의 `rx_handler` 를 먼저 부르고, 그 함수가 패킷을 가져갔다고 답하면 프로토콜 처리로 넘기지 않는다. netfilter 의 PREROUTING 은 프로토콜 처리인 `ip_rcv()` 안에 있다.
- `[코드]` OVS 는 포트를 추가할 때 그 장치에 자기 수신 함수를 rx_handler 로 등록한다(net/openvswitch/vport-netdev.c).
- `[코드]` OVS 가 내보낼 때는 나가는 장치의 송신 함수로 바로 넘기므로 POSTROUTING 도 지나지 않는다. tc egress 는 장치 송신 경로에 있어 지난다.
- `[문서]` OVS 의 `internal` 포트는 호스트 쪽에서 보면 평범한 장치다. OVS 가 internal 포트로 내보낸 패킷은 그 장치로 들어온 것이 되어 IP 스택과 iptables 를 지난다.

## 확인하는 방법

```
$ grep -n "rx_handler = \|rx_handler(&skb)\|deliver_ptype_list_skb(skb, &pt_prev, orig_dev" net/core/dev.c      # v5.15
5331:	rx_handler = rcu_dereference(skb->dev->rx_handler);
5337:		switch (rx_handler(&skb)) {
5394:		deliver_ptype_list_skb(skb, &pt_prev, orig_dev, type,
5399:	deliver_ptype_list_skb(skb, &pt_prev, orig_dev, type,
5403:		deliver_ptype_list_skb(skb, &pt_prev, orig_dev, type,
```

장치가 어디에 붙어 있는지는 `ip -d link show <장치>` 에서 `openvswitch_slave` 표시로 본다.

## 이 노트가 틀렸다면

- OVS 포트인 장치로 들어온 패킷이 호스트 `iptables -t raw -nvL PREROUTING` 의 카운터를 올린다(다른 장치 경유가 아님) → 이 노트가 틀렸다
- OVS 플로우가 비어 있는데도 그 장치의 패킷이 호스트 소켓에 닿는다 → rx_handler 가 가져가지 않는 경우가 있다는 뜻이다

## 적용 범위

- 리눅스 5.15 의 커널 datapath OVS
- 리눅스 브리지도 rx_handler 를 쓰지만 `br_netfilter` 가 켜져 있으면 브리지 패킷이 iptables 를 거친다 `[문서]`. OVS 에는 이 설정이 적용되지 않는다
- OVS 의 `ct()` action 은 netfilter 의 conntrack 을 쓴다 `[문서]`. iptables 규칙을 지나지 않을 뿐, conntrack 테이블은 관련될 수 있다

## 함정

- ⚠️ 물리 NIC 를 OVS 브리지에 넣으면 그 NIC 에 있던 IP 로는 통신이 안 된다. IP 는 브리지의 internal 포트로 옮긴다
- 💡 VM 트래픽을 막으려고 호스트 INPUT 이나 FORWARD 에 규칙을 넣었는데 효과가 없으면 이 경우를 의심한다

## 검증 이력

| 날짜 | 무엇을 했나 | 결과 |
| --- | --- | --- |
| 2026-12-28 | 최초 작성 | `[코드]` 기반. 카운터로 확인하는 실험은 하지 않음 |

## 관련

- [[rx-capture-sits-after-xdp-and-before-iptables]]
- [[vxlan-packet-climbs-the-receive-path-twice]]
