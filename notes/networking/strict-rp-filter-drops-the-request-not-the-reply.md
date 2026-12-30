---
status: 활성
verified: 2026-12-30
---
# NIC 가 두 개인 서버에서 rp_filter 1 은 응답이 아니라 요청을 버린다 — 캡처에 SYN 은 찍히는데 SYN-ACK 이 없다

> 커널은 들어온 NIC 를 기억해 응답을 그쪽으로 내보내는 것이 아니다. 목적지로 경로를 새로 찾으므로 main 의 default 쪽으로 나갈 수 있다.
> `rp_filter` 가 1(strict)이면 커널은 들어올 때 돌아갈 길을 미리 찾아보고, 들어온 NIC 와 다르면 **요청부터** 버린다.
> 0 이나 2(loose)면 요청은 받지만 응답이 다른 NIC 로 나가, 중간의 상태 추적 방화벽에서 막힐 수 있다.
> 둘 다 `from <그 IP>` rule 로 돌아갈 길을 맞추면 풀린다.

## 왜 그렇게 동작하나

- `[코드]` `__fib_validate_source()`(net/ipv4/fib_frontend.c)는 출발지와 목적지를 뒤집어 경로를 찾는다. 나온 장치가 들어온 장치와 다르고 값이 1 이면 `-EXDEV` 를 돌려주고, `ip_rcv_finish_core()` 가 `IPReversePathFilter` 카운터를 올리며 버린다.
- `[코드]` 이 검사는 입력 라우팅에 있다. PREROUTING 뒤, INPUT 앞이라 iptables INPUT 의 카운터는 늘지 않는다.
- `[코드]` 적용되는 값은 `conf.all` 과 그 인터페이스 값 중 **큰 쪽**이다(`IN_DEV_MAXCONF`).
- `[코드]` 뒤집어 찾을 때도 `ip rule` 을 거친다. 원래 목적지(내 IP)가 출발지 자리에 들어가므로 `from <내 IP>` rule 이 여기서도 걸린다.

`[실측]` 클라이언트가 eth1 의 IP 로 연결했고, main 의 default 는 eth0 이다. 조건마다 1회.

| all | eth1 | `from <eth1 IP>` rule | 연결 | eth1 에 온 SYN | SYN-ACK 이 나간 곳 | rp_filter 로 버린 수 |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 없음 | 됨 | 1 | eth0 | 0 |
| 0 | 1 | 없음 | 시간 초과 | 1 | 없음 | 1 |
| 1 | 0 | 없음 | 시간 초과 | 1 | 없음 | 1 |
| 1 | 2 | 없음 | 됨 | 1 | eth0 | 0 |
| 0 | 2 | 없음 | 됨 | 1 | eth0 | 0 |
| 1 | 1 | 있음 | 됨 | 1 | eth1 | 0 |

「됨」 인 줄은 시험 구성에 방화벽이 없어서다. 상태 추적 방화벽이 eth0 쪽 길에 있으면 SYN 을 본 적이 없으니 SYN-ACK 을 버릴 수 있다 `[추정]` — 방화벽을 넣은 시험은 하지 않았다.

## 확인하는 방법

```
$ sysctl net.ipv4.conf.all.rp_filter net.ipv4.conf.eth1.rp_filter
$ nstat -az TcpExtIPReversePathFilter      # 연결을 시도하며 늘어나는지 본다
$ ip route get <클라이언트 IP> from <eth1 IP>   # 응답이 나갈 길

# 고치기: 들어온 문으로 나가게 한다
$ ip route add default via <gw1> dev eth1 table 100
$ ip rule add from <eth1 IP> lookup 100 priority 100
```

## 이 노트가 틀렸다면

- strict 이고 돌아갈 길이 다른 NIC 인데 SYN-ACK 이 나간다 → 요청을 버린다는 주장이 틀렸다
- `all=1`, 인터페이스 `2` 에서 버려진다 → 「큰 쪽」 이 아니라 다른 규칙이다
- rule 을 넣고도 strict 에서 버려진다 → 뒤집어 찾을 때 rule 을 본다는 주장이 틀렸다

## 적용 범위

- IPv4. 5.10 커널에서 `[실측]`, 5.15 소스에서 `[코드]`. IPv6 에는 이 sysctl 이 없다 `[문서]`
- 배포판 기본값이 서로 다르다. 값을 가정하지 말고 `sysctl` 로 본다

## 함정

- ⚠️ `conf.all=0` 으로 바꿔도 인터페이스 값이 1 이면 계속 버린다. 반대도 같다
- ⚠️ 증상이 「서버가 답을 안 한다」 라서 앱이나 INPUT 규칙을 먼저 의심하기 쉽다. 카운터 하나로 갈린다
- ⚠️ 정책 테이블에 default 만 있으면 같은 서브넷으로 가는 응답도 게이트웨이를 거친다

## 검증 이력

| 날짜 | 무엇을 했나 | 결과 |
| --- | --- | --- |
| 2026-12-30 | 최초 작성. 시험용 namespace(클라이언트, 라우터, 서버)에서 값과 rule 6 조합을 각 1회 | `[실측]` — 위 표. 방화벽이 있는 경우와 iptables 카운터는 재지 않음 |

## 관련

- [[rule-order-picks-the-table-before-longest-prefix]]
- [[rx-capture-sits-after-xdp-and-before-iptables]]
- [[xdp-tx-assumes-a-symmetric-path]]
