---
status: 활성
verified: 2026-12-30
---
# `ip rule` 순서가 최장 접두사보다 먼저다 — 최장 접두사는 이미 고른 테이블 안에서만 이긴다

> 커널은 번호가 작은 rule 부터 보고, 그 rule 이 가리키는 테이블에 맞는 줄이 하나라도 있으면 거기서 끝낸다.
> 그래서 main 에 딱 맞는 /24 가 있어도, 앞선 rule 의 테이블에 `default` 만 있으면 그 default 로 나간다.
> 「더 구체적인 경로가 있으니 그쪽으로 갈 것」 이라는 판단은 rule 이 기본 3개일 때만 맞다.

## 왜 그렇게 동작하나

- `[코드]` `fib_rules_lookup()`(net/core/fib_rules.c)은 rule 목록을 순서대로 돌며 조건이 맞는 rule 의 테이블을 찾는다. 결과가 `-EAGAIN`(그 테이블에 맞는 줄 없음)일 때만 다음 rule 로 간다.
- `[코드]` 테이블 안에서는 `fib_table_lookup()` 이 최장 접두사를 고른다. 두 단계가 나뉘어 있어서 서로 다른 테이블의 접두사 길이는 비교되지 않는다.
- `[실측]` 새 network namespace 에는 rule 이 3개 있다. 0 번은 local, 32766 번은 main, 32767 번은 default 테이블이다. 번호는 순서이고 테이블 번호와는 별개다.
- `[실측]` 앞선 rule 의 테이블이 비어 있으면 다음 rule 로 넘어간다.
- `[코드]` 맞는 줄이 `unreachable` 이나 `blackhole` 이면 `-EAGAIN` 이 아니므로 거기서 실패로 끝난다. 못 찾은 것과 다르다.

이름이 비슷해 헷갈리는 둘은 서로 다르다. `lookup default` 는 default 라는 **테이블**이고, `default via …` 는 main 같은 테이블 안의 `0/0` **경로**다.

## 확인하는 방법

NIC 가 둘인 namespace 에서, 같은 서브넷의 이웃을 출발지만 바꿔 물어봤다. 테이블 100 에는 `default via <gw1> dev eth1` 한 줄만 있다.

```
$ ip rule
0:	from all lookup local
100:	from <eth1 IP> lookup 100
32766:	from all lookup main
32767:	from all lookup default

$ ip route get <eth0 쪽 이웃>
<이웃> dev eth0 src <eth0 IP> uid 0

$ ip route get <eth0 쪽 이웃> from <eth1 IP>
<이웃> from <eth1 IP> via <gw1> dev eth1 table 100 uid 0

$ ip route flush table 100
$ ip route get <eth0 쪽 이웃> from <eth1 IP>
<이웃> from <eth1 IP> dev eth0 uid 0
```

둘째 명령이 핵심이다. main 에 그 이웃의 /24 가 있는데도 테이블 100 의 default 가 뽑혔다.

## 이 노트가 틀렸다면

- 앞선 rule 의 테이블에 `default` 가 있는데 `ip route get` 이 main 의 더 긴 경로를 고른다 → 이 노트가 틀렸다
- 앞선 rule 의 테이블이 비었을 때 `Network is unreachable` 로 끝난다 → 「없으면 다음 rule」 이 틀렸다

## 적용 범위

- IPv4. 5.10 커널에서 `[실측]`, 5.15 소스에서 `[코드]`
- rule 에 `suppress_prefixlength` 를 붙이면 짧은 접두사 결과를 버리고 다음 rule 로 간다 `[코드]`. 이 노트의 예외다

## 함정

- ⚠️ `ip route` 는 main 만 보여준다. rule 이 추가된 서버에서는 `ip rule` 과 `ip route show table <번호>` 를 같이 본다
- ⚠️ rule 과 테이블은 network namespace 마다 따로 있다
- ⚠️ 정책 테이블에 default 만 넣으면 같은 서브넷 통신까지 게이트웨이로 돌아간다. 💡 연결된 서브넷 경로도 그 테이블에 같이 넣는다

## 검증 이력

| 날짜 | 무엇을 했나 | 결과 |
| --- | --- | --- |
| 2026-12-30 | 최초 작성. 시험용 namespace 에서 rule 과 테이블을 바꿔 가며 `ip route get` | `[실측]` — 앞선 테이블의 default 가 main 의 /24 를 이김, 비우면 main 으로 넘어감 |

## 관련

- [[tcp-connect-looks-up-the-route-again-with-the-chosen-source]]
- [[strict-rp-filter-drops-the-request-not-the-reply]]
- [[packets-to-own-ip-loop-through-lo]]
