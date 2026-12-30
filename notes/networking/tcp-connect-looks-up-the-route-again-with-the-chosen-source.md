---
status: 활성
verified: 2026-12-30
---
# `from` rule 은 bind 하지 않은 TCP 연결에도 걸린다 — `connect()` 는 출발지를 고른 뒤 경로를 한 번 더 찾는다

> 앱이 출발지 IP 를 정하지 않으면 `from <IP>` rule 은 상관없어 보인다. TCP 는 그렇지 않다.
> `connect()` 는 경로를 한 번 찾아 출발지 IP 를 고르고, **그 IP 를 넣어 다시** 찾는다. 이때 `from` rule 이 걸리면 처음과 다른 길로 나간다.
> 출발지를 안 준 `ip route get` 은 첫 번째 결과만 보여주므로 실제 TCP 경로와 다를 수 있다.

## 왜 그렇게 동작하나

- `[코드]` `ip_route_connect()`(include/net/route.h)는 출발지가 비어 있으면 `__ip_route_output_key()` 로 한 번 찾아 `saddr` 를 채운다. 그 결과는 버리고, 채운 `saddr` 로 `ip_route_output_flow()` 를 다시 부른다.
- `[코드]` 소스 주석에 적힌 목적은 포트 할당에 쓸 주소 쌍을 먼저 얻는 것이다. rule 이 다시 걸리는 것은 그 결과다.
- `[실측]` 같은 목적지로 UDP `sendto()` 를 하면 첫 번째 결과대로 나간다. 같은 서버, 같은 목적지인데 TCP 와 UDP 가 다른 게이트웨이로 간다.

## 확인하는 방법

main 에 `<먼 대역>/16 via <gw2> dev eth1` 이 있고, 테이블 100 에는 `default via <gw1> dev eth1` 만 있다. 매번 이웃 테이블을 비우고, 커널이 누구의 MAC 을 물어봤는지로 실제 게이트웨이를 확인했다.

```
# rule 없음
$ ip route get <먼 목적지>
<먼 목적지> via <gw2> dev eth1 src <eth1 IP> uid 0
   TCP connect → ARP 를 물어본 상대: <gw2>
   UDP sendto  → ARP 를 물어본 상대: <gw2>

# ip rule add from <eth1 IP> lookup 100 priority 100
$ ip route get <먼 목적지>
<먼 목적지> via <gw2> dev eth1 src <eth1 IP> uid 0        # 그대로다
   TCP connect → ARP 를 물어본 상대: <gw1>                 # 바뀌었다
   UDP sendto  → ARP 를 물어본 상대: <gw2>
```

TCP 가 실제로 갈 길을 보려면 출발지를 넣어 한 번 더 묻는다.

```
$ ip route get <먼 목적지> from <첫 결과의 src>
```

## 이 노트가 틀렸다면

- `from` rule 을 넣은 뒤에도 bind 하지 않은 TCP 의 SYN 이 `ip route get` 과 같은 게이트웨이로 간다 → 이 노트가 틀렸다
- UDP `sendto()` 도 rule 을 따라간다 → TCP 와 UDP 의 차이가 틀렸다

## 적용 범위

- IPv4 TCP `connect()`, 연결하지 않은 UDP 소켓의 `sendto()`. 5.10 커널에서 `[실측]`, 5.15 소스에서 `[코드]`
- UDP 소켓에 `connect()` 를 부른 경우와 IPv6 는 확인하지 않았다

## 함정

- ⚠️ 응답 경로를 고치려고 넣은 `from` rule 이 그 서버가 **먼저 여는** 연결의 길도 바꾼다. main 에만 있는 구체적인 경로는 무시되므로, 필요한 경로는 정책 테이블에도 넣는다
- ⚠️ 「ping 은 되는데 TCP 는 안 된다」 의 원인이 될 수 있다 `[추정]` — ping 으로는 재현하지 않았다

## 검증 이력

| 날짜 | 무엇을 했나 | 결과 |
| --- | --- | --- |
| 2026-12-30 | 최초 작성. ARP 무응답을 재현하려던 시험이 예상과 다른 에러로 끝나 원인을 찾다가 발견. rule 유무 × TCP/UDP 4가지를 각 1회 | `[실측]` — rule 이 있을 때 TCP 만 게이트웨이가 바뀜 |

## 관련

- [[rule-order-picks-the-table-before-longest-prefix]]
- [[strict-rp-filter-drops-the-request-not-the-reply]]
- [[next-hop-is-written-only-into-the-ethernet-destination]]
