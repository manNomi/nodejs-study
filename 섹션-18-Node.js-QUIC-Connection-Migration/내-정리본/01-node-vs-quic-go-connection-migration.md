# Node.js QUIC CM vs quic-go 비교

## 분석 대상

- Node.js: `8f5fda2d2354f500ca46e83a8cdc4218df74753e`
- quic-go: `3354ecf0bc6f7b7e781426dee9965233bb3a8fd3`

CM은 connection migration의 약자다. QUIC에서는 connection이 4-tuple(local IP/port, remote IP/port)에 강하게 묶이지 않기 때문에, 네트워크가 바뀌거나 endpoint가 여러 개일 때도 같은 connection을 유지할 수 있다.

## 최종 결론

Node.js QUIC은 connection migration을 위한 내부 기반과 preferred address migration은 갖고 있다. 하지만 quic-go처럼 애플리케이션이 직접 새 path를 추가하고 검증한 뒤 전환하는 active migration API는 없다.

정리하면 Node.js는 "일부 자동 migration 지원"이고, quic-go는 "애플리케이션 제어형 path migration까지 지원"한다.

## 기능 비교표

| 항목 | Node.js QUIC | quic-go |
| --- | --- | --- |
| preferred address migration | 지원. 기본은 보안상 `ignore`, `use`일 때 사용 | 현재 migration 용도로는 사용하지 않음 |
| 앱 주도 active migration | public API 없음 | `Conn.AddPath`, `Path.Probe`, `Path.Switch` 지원 |
| NAT rebinding | ngtcp2 내부 path 처리 가능성은 있으나 Node 통합 테스트 근거 부족 | 구현과 통합 테스트 존재 |
| path validation 이벤트 | `onpathvalidation`, diagnostics channel 제공 | 내부 path manager로 처리 |
| PMTUD | 비활성화 | DPLPMTUD 지원 |
| CID generator 제어 | 내부 TODO, JS 노출 없음 | `ConnectionIDGenerator` 공개 |
| `disable_active_migration` 설정 | local transport parameter가 항상 false | peer가 비활성화하면 `AddPath` 거부 |

## Node.js에서 확인한 지원 기능

### 1. preferred address migration

Node.js 문서는 `preferredAddressPolicy`를 제공한다. 기본값은 `ignore`이고, 신뢰하는 서버에 연결할 때만 `use`로 설정하라고 설명한다.

근거:

- `doc/api/quic.md:3036-3051`
- `test/parallel/test-quic-session-preferred-address.mjs:3-8`
- `test/parallel/test-quic-session-preferred-address-ipv6.mjs:5`

테스트에서는 서버가 preferred endpoint 주소를 transport parameter로 광고한다. 클라이언트는 `preferredAddressPolicy: 'use'`로 연결하고, handshake 이후 preferred address로 path validation을 수행한 뒤 datagram 전송이 계속되는지 확인한다.

이 부분은 quic-go보다 Node.js가 앞서 있다. quic-go의 `connection.go`에는 preferred address를 읽기는 하지만 "connection migration을 아직 지원하지 않으므로 preferred_address를 쓸 일이 없다"는 주석이 있다.

근거:

- quic-go `connection.go:2431-2434`

### 2. SessionManager 기반 cross-endpoint routing

Node.js 내부에는 `SessionManager`가 있다. 이 컴포넌트는 CID에서 session으로 가는 전역 라우팅을 담당한다.

근거:

- `src/quic/session_manager.h:17-24`
- `src/quic/session_manager.cc:13-29`
- `src/quic/endpoint.h:463-475`
- `src/quic/README.md:308-319`

이 구조 덕분에 preferred address endpoint로 들어온 packet도 기존 session으로 라우팅할 수 있다.

### 3. path validation 관찰 API

Node.js는 `onpathvalidation` 콜백과 `quic.session.path.validation` diagnostics channel을 제공한다.

근거:

- `doc/api/quic.md:1146-1154`
- `doc/api/quic.md:3617-3633`
- `doc/api/quic.md:4236-4250`
- `lib/internal/quic/quic.js:3804-3829`

다만 이 API는 관찰용이다. 사용자가 임의의 새 path를 만들고 검증을 시작하는 API는 아니다.

## quic-go에서 확인한 지원 기능

### 1. 앱 주도 active migration

quic-go는 클라이언트 connection에 새 `Transport`를 붙이는 `AddPath` API를 제공한다.

근거:

- quic-go `connection.go:3082-3105`
- quic-go `path_manager_outgoing.go:38-87`
- quic-go `integrationtests/self/connection_migration_test.go:109-143`

흐름은 다음과 같다.

1. `conn.AddPath(tr2)`로 새 transport/path를 추가한다.
2. `path.Switch()`를 바로 호출하면 `ErrPathNotValidated`가 난다.
3. `path.Probe(ctx)`가 PATH_CHALLENGE를 보내고 PATH_RESPONSE를 기다린다.
4. validation이 끝나면 `path.Switch()`로 실제 송신 path를 바꾼다.
5. 테스트는 이후 packet이 새 path로만 나가는지 확인한다.

Node.js에는 이 흐름에 대응하는 public API가 없다.

### 2. NAT rebinding 처리

quic-go는 서버 측에서 peer remote address가 바뀌면 path manager를 통해 새 path를 검증하고, 조건이 맞으면 remote address를 변경한다.

근거:

- quic-go `path_manager.go:20-29`
- quic-go `path_manager.go:66-148`
- quic-go `connection.go:1260-1304`
- quic-go `integrationtests/self/nat_rebinding_test.go:21-126`

특히 `path_manager.go`는 spoofed source address로 path가 계속 churn되는 공격을 막기 위해 `maxPaths = 3`, `pathTimeout = 5s` 제한을 둔다.

Node.js도 ngtcp2 내부에 path validation 로직은 있지만, Node repo의 통합 테스트에서는 NAT rebinding 시나리오를 직접 검증하는 테스트를 찾지 못했다.

### 3. Connection ID 관리

quic-go는 새 path probing에 사용할 connection ID를 path별로 할당하고, path를 포기하면 retire한다.

근거:

- quic-go `conn_id_manager.go:250-295`
- quic-go `conn_id_generator.go:81-97`
- quic-go `transport.go:78-83`

Node.js는 내부 `CID::Factory` 구조가 있지만 JS API로는 노출되지 않는다. `src/quic/session.cc:700`에 TODO가 남아 있다.

## Node.js에서 실제로 비어 있는 부분

### 1. active migration API 부재

Node.js가 vendored하는 ngtcp2에는 active migration API가 있다.

근거:

- `deps/ngtcp2/ngtcp2/lib/includes/ngtcp2/ngtcp2.h:5984-6030`
- `deps/ngtcp2/ngtcp2/lib/ngtcp2_conn.c:13787-13910`

하지만 Node.js의 JS API에는 이것을 호출하는 `session.addPath`, `session.migrate`, `path.probe`, `path.switch` 같은 표면이 없다.

따라서 Node.js 사용자는 quic-go처럼 직접 새 UDP socket/endpoint를 붙여 active migration을 수행할 수 없다.

### 2. `session.path` stale 가능성

Node.js C++ 구현은 path를 갱신한다.

근거:

- `src/quic/session.cc:3062-3071`

하지만 JS 구현의 `session.path`는 처음 접근할 때 객체를 만들고 캐시한다.

근거:

- `lib/internal/quic/quic.js:3176-3183`
- `test/parallel/test-quic-session-properties.mjs:5-7`

즉 migration 전에 `session.path`를 읽어둔 사용자는 이후 migration이 성공해도 이전 주소 객체를 계속 볼 수 있다. 문서상 `session.path`는 "session과 연결된 주소"로 설명되므로, 실제 동작과 기대가 어긋날 수 있다.

### 3. PMTUD 비활성화

Node.js는 Path MTU Discovery를 명시적으로 비활성화한다.

근거:

- `src/quic/session.cc:490-500`

반면 quic-go는 DPLPMTUD를 기능으로 제공한다.

근거:

- quic-go `README.md:18`
- quic-go `interface.go:169-172`
- quic-go `connection.go:994-996`
- quic-go `connection.go:2508-2515`

Migration 이후 path가 바뀌면 MTU도 달라질 수 있다. quic-go는 migration 때 MTU discoverer를 reset하지만, Node.js는 PMTUD 자체가 꺼져 있다.

### 4. CID factory 미노출

Node.js 내부 옵션에는 `cid_factory`가 있지만, JS 설정으로 받지 않는다.

근거:

- `src/quic/session.h:166-171`
- `src/quic/session.cc:700-701`

로드밸런싱이나 migration-friendly CID 정책을 애플리케이션이 직접 적용하기 어렵다.

## 보안 관점 요약

### preferred address는 안전한 기본값을 둔다

Node.js는 preferred address 사용 기본값을 `ignore`로 둔다. 서버가 원하는 주소로 클라이언트를 migration시키는 기능은 데이터 유출 공격에 악용될 수 있기 때문이다.

이 설계는 보수적이고 적절하다.

### 하지만 상태 관찰 정확성은 보완 필요

`session.path`가 stale할 수 있다면, 애플리케이션이 현재 peer 주소를 로깅하거나 접근 제어, 과금, 진단에 사용할 때 잘못된 값을 볼 수 있다.

이건 암호학적 취약점이라기보다는 API 정확성/운영 보안 문제에 가깝다.

### NAT rebinding 테스트 부족

Node.js가 ngtcp2에 기대어 NAT rebinding을 처리할 가능성은 있지만, Node 통합 테스트로 보장되는 수준은 quic-go보다 약하다.

운영 환경에서 모바일 네트워크 전환, NAT mapping 변경, Wi-Fi/LTE 전환을 중요하게 다룬다면 별도 재현 테스트가 필요하다.
