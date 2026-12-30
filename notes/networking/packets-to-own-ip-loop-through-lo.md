---
status: 활성
verified: 2026-12-30
---
# 자기 IP 로 보낸 패킷은 그 IP 가 붙은 NIC 가 아니라 `lo` 로 돈다 — 서버 안의 curl 성공은 앱 응답만 증명한다

> 서버 안에서 자기 eth1 IP 로 curl 하면 패킷은 eth1 을 지나지 않는다. local 테이블에서 목적지가 「나」로 정해지고 `lo` 로 돌아온다.
> 그래서 이 curl 이 성공해도 eth1 의 링크, rp_filter, 밖에서 들어오는 경로와 방화벽은 하나도 확인되지 않는다.
> 실제로 밖에서는 연결이 안 되는 서버에서, 안의 curl 은 성공했다.

## 왜 그렇게 동작하나

- `[코드]` 인터페이스에 IP 를 붙이면 커널이 그 /32 를 local 테이블에 `RTN_LOCAL` 로 넣는다(`fib_add_ifaddr()`, net/ipv4/fib_frontend.c).
- `[실측]` local 테이블을 보는 rule 은 0 번이라 가장 먼저 본다. 다른 테이블의 경로보다 항상 앞선다.
- `[코드]` 출력 경로를 찾은 결과가 `RTN_LOCAL` 이면 나갈 장치를 `loopback_dev` 로 바꾼다(`ip_route_output_key_hash_rcu()`, net/ipv4/route.c).

| 안의 curl 이 성공하면 | |
| --- | --- |
| 확인된 것 | 앱이 그 IP 와 포트에서 listen 하고 응답한다 |
| 확인되지 않은 것 | NIC 와 링크, rp_filter, 밖에서 들어오는 경로, 중간 방화벽, 인터페이스를 지정한(`-i eth1`) iptables 규칙 |

## 확인하는 방법

NIC 가 둘인 namespace 에서 `<eth1 IP>:8080` 에 서버를 띄우고, 두 인터페이스를 같이 캡처했다. eth1 의 rp_filter 는 1 이고 돌아갈 경로는 eth0 이라, 밖에서 오는 요청은 버려지는 상태다.

```
$ ip route get <eth0 IP>
local <eth0 IP> dev lo src <eth0 IP> uid 0

# 서버 안에서 <eth1 IP>:8080 으로 연결
connected after 0.00s          # 캡처: lo 12개, eth1 0개

# 밖의 클라이언트에서 같은 주소로 연결
timeout after 2.01s
```

캡처는 tcpdump 와 같은 `AF_PACKET` 소켓으로 떴다.

## 이 노트가 틀렸다면

- 서버 안에서 자기 IP 로 보낸 패킷이 그 IP 가 붙은 NIC 의 캡처에 찍힌다 → 이 노트가 틀렸다
- `ip route get <자기 IP>` 가 `dev lo` 가 아니다 → local 테이블이나 rule 0 번을 누가 바꾼 것이다. 적용 범위가 좁아진다

## 적용 범위

- IPv4, 같은 network namespace 안에서 보낸 패킷. 5.10 커널에서 `[실측]`, 5.15 소스에서 `[코드]`
- 같은 호스트라도 다른 namespace(컨테이너, VM)에서 보낸 패킷은 해당하지 않는다. 그쪽에는 이 IP 가 local 테이블에 없다

## 함정

- ⚠️ 규칙에 인터페이스를 지정하지 않은 INPUT DROP 은 `lo` 로 돈 패킷에도 걸린다. 「안에서 되니 iptables 는 무관」도, 「안에서 되니 방화벽이 열려 있다」도 바로 결론 내릴 수 없다
- 💡 밖에서 되는지는 밖에서 확인한다. 그러면서 서버의 해당 NIC 를 캡처하면 SYN 이 왔는지부터 갈린다

## 검증 이력

| 날짜 | 무엇을 했나 | 결과 |
| --- | --- | --- |
| 2026-12-30 | 최초 작성. 시험용 namespace 에서 안쪽과 바깥쪽 연결을 각각 1회, 두 인터페이스 동시 캡처 | `[실측]` — 안쪽은 `lo` 로만 돌고 성공, 바깥쪽은 시간 초과 |

## 관련

- [[rule-order-picks-the-table-before-longest-prefix]]
- [[strict-rp-filter-drops-the-request-not-the-reply]]
- [[rx-capture-sits-after-xdp-and-before-iptables]]
