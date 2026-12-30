---
status: 활성
verified: 2026-12-30
---
# `No route to host` 는 경로가 있어도 나온다 — 약 3초 뒤에 나오면 길 어딘가에서 ARP 답을 못 받은 것이다

> 연결 에러는 이름이 아니라 **언제 나왔는지**까지 봐야 원인이 갈린다.
> `No route to host` 가 약 3초 뒤에 나오면 경로는 있고 ARP 에 답이 없는 것이다. 내 서버의 next hop 일 수도, 뒤쪽 라우터가 찾던 목적지일 수도 있다. 바로 나오면 누군가 거절한 것이다.
> `Network is unreachable` 도 내 서버에 경로가 없을 때만 나오는 것이 아니다. 중간 라우터가 ICMP 로 알려 줘도 같은 문구가 나온다.

## 왜 그렇게 동작하나

- `[코드]` 경로 조회가 실패하면 `__fib_lookup()` 이 `-ENETUNREACH` 를 돌려준다. 패킷은 만들어지지 않는다.
- `[코드]` ARP 를 물어도 답이 없으면 `arp_error_report()` 가 `ipv4_link_failure()` 로 이어져, 자기 자신에게 ICMP host unreachable 을 만든다. 그래서 문구가 「호스트로 가는 경로 없음」 이다.
- `[문서]` ARP 는 기본값으로 1초 간격 3번 묻는다. 3초의 출처다.
- `[코드]` 받은 ICMP 코드는 `icmp_err_convert[]`(net/ipv4/icmp.c)로 errno 가 된다. net unreachable 은 `ENETUNREACH`, host unreachable 은 `EHOSTUNREACH` 다.

`[실측]` 원인을 하나씩 만들어 TCP `connect()` 를 했다. 각 1회.

| 만든 원인 | 에러 | 나온 시각 |
| --- | --- | --- |
| 내 서버에 맞는 경로 없음 | `Network is unreachable` | 0.00초, 나간 SYN 0개 |
| 중간 라우터에 경로 없음 (ICMP net unreachable) | `Network is unreachable` | 0.00초 |
| 내 서버의 next hop 이 ARP 에 무응답 | `No route to host` | 3.10초, next hop 은 `INCOMPLETE` |
| 뒤쪽 라우터가 목적지의 ARP 에 실패 | `No route to host` | 3.10초, 내 next hop 은 `REACHABLE` |
| 내 서버의 경로가 `unreachable` 로 등록됨 | `No route to host` | 0.00초 |
| 중간 라우터가 ICMP host unreachable 로 거절 | `No route to host` | 0.00초 |
| 상대 포트에 listen 소켓 없음 | `Connection refused` | 0.00초 |
| 방화벽이 RST 나 ICMP port unreachable 로 거절 `[코드]`, 재현 안 함 | `Connection refused` | |
| 중간에서 말없이 버림 | 앱이 정한 3초에 시간 초과 | 3.01초 |

## 확인하는 방법

```
$ ip route get <목적지>          # 에러면 내 서버의 경로 문제
$ ip neigh show <next hop>       # INCOMPLETE 나 FAILED 면 내 쪽 ARP 무응답, REACHABLE 이면 뒤쪽을 본다
<next hop> dev eth1 INCOMPLETE
$ tcpdump -ni any 'icmp[0] == 3' # 거절한 장비의 IP 가 출발지로 보인다
```

## 이 노트가 틀렸다면

- next hop 이 ARP 에 답하지 않는데 `Connection timed out` 으로만 끝난다 → ARP 부분이 틀렸다
- 내 서버에 경로가 있고 ICMP 도 오지 않았는데 `Network is unreachable` 이 나온다 → 원인 목록이 빠졌다

## 적용 범위

- IPv4 TCP `connect()`. 5.10 커널에서 `[실측]`, 5.15 소스에서 `[코드]`
- 3초는 이웃 테이블 기본값(`mcast_solicit` 3, `retrans_time_ms` 1000) 기준이다. 값을 바꿨으면 달라진다
- 시험 구성은 라우터가 바로 옆이라 ICMP 가 0.00초에 왔다. 멀면 왕복 시간만큼 늦는다

## 함정

- ⚠️ 앱의 연결 타임아웃이 3초보다 짧으면 ARP 무응답도 시간 초과로 보인다. 그때는 에러 문구가 아니라 `ip neigh` 를 본다
- ⚠️ ICMP 를 막는 구간이 있으면 거절도 시간 초과로 보인다

## 검증 이력

| 날짜 | 무엇을 했나 | 결과 |
| --- | --- | --- |
| 2026-12-30 | 최초 작성. 시험용 namespace 에서 원인 8가지를 만들어 에러와 시간을 잼 | `[실측]` — 위 표. 처음 알던 「unreachable 이면 SYN 이 안 나간다」 는 ICMP 경우에 틀려 고쳐 씀 |

## 관련

- [[next-hop-is-written-only-into-the-ethernet-destination]]
- [[reused-ip-stale-arp-blackholes-until-probe]]
- [[tx-capture-is-not-proof-of-transmission]]
