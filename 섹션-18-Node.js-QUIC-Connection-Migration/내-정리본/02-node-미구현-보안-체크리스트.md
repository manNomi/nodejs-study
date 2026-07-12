# Node.js QUIC CM 미구현/보안 체크리스트

이 문서는 Node.js QUIC connection migration 분석에서 실제로 확인된 빈틈만 따로 모은 것이다.

## 1. active connection migration public API 없음

상태: 미구현

Node.js가 사용하는 ngtcp2에는 다음 API가 있다.

- `ngtcp2_conn_initiate_immediate_migration`
- `ngtcp2_conn_initiate_migration`

하지만 Node.js public JS API에는 이 기능이 노출되어 있지 않다.

quic-go와 비교하면 없는 것:

- `Conn.AddPath`
- `Path.Probe`
- `Path.Switch`
- `Path.Close`
- 새 UDP transport/path를 연결하는 사용자 제어 흐름

영향:

- 앱이 직접 Wi-Fi에서 LTE로 path를 바꾸는 식의 active migration을 구현하기 어렵다.
- multi-homing이나 사용자 제어형 네트워크 전환 실험을 Node.js만으로 하기 어렵다.

## 2. `session.path` 캐시로 인한 stale path 위험

상태: 버그 후보

Node.js JS 구현은 `session.path`를 최초 접근 시 캐시한다.

```js
return this.#inner.path ??= {
  local: new InternalSocketAddress(this.#handle.getLocalAddress()),
  remote: new InternalSocketAddress(this.#handle.getRemoteAddress()),
};
```

문제:

- C++에서는 path migration 중 local/remote address가 갱신된다.
- JS에서는 이전에 읽은 `session.path` 객체가 계속 반환될 수 있다.
- 사용자는 `session.path`가 현재 path를 의미한다고 기대하기 쉽다.

영향:

- 운영 로그가 잘못될 수 있다.
- diagnostics와 `session.path` 값이 서로 다르게 보일 수 있다.
- migration 이후 현재 remote address 기반 정책을 적용하면 잘못된 판단을 할 수 있다.

개선 아이디어:

- `session.path`를 매번 handle에서 새로 읽거나,
- path validation 성공/전환 시 `inner.path` 캐시를 무효화하거나,
- 문서에 캐시 의미와 migration 후 동작을 명확히 적는다.

## 3. NAT rebinding Node 통합 테스트 부족

상태: 테스트 갭

quic-go에는 NAT rebinding 통합 테스트가 있다. proxy가 client UDP mapping을 중간에 바꾸고, server가 PATH_CHALLENGE/PATH_RESPONSE를 통해 새 path를 검증하는지 확인한다.

Node.js에는 preferred address migration 테스트는 있지만, NAT rebinding 전용 통합 테스트는 찾지 못했다.

영향:

- ngtcp2 내부 기능이 있어도 Node binding, endpoint routing, JS lifecycle과 합쳐졌을 때 안정적인지 확신하기 어렵다.
- 모바일 네트워크 전환이나 NAT mapping 변경이 잦은 환경에서 회귀 위험이 있다.

개선 아이디어:

- proxy 기반 NAT rebinding 테스트 추가
- remote address 변경 후 `onpathvalidation` 이벤트 검증
- data flow가 끊기지 않는지 datagram/stream 양쪽으로 확인

## 4. Path MTU Discovery 비활성화

상태: 미구현

Node.js는 libuv socket option 제약 때문에 PMTUD를 끈다.

영향:

- 새 path의 실제 MTU를 찾아 packet size를 최적화하지 못한다.
- migration 후 path MTU가 낮아진 경우 효율 또는 안정성에 영향을 줄 수 있다.

quic-go와 비교:

- quic-go는 DPLPMTUD를 지원한다.
- migration 시 MTU discoverer를 reset한다.

## 5. CID factory public API 없음

상태: 미구현

Node.js 내부에는 `CID::Factory`가 있고, 코드에 나중에 설정을 지원하겠다는 TODO가 있다. 하지만 JS에서 custom CID generator를 제공할 수 있는 API는 보이지 않는다.

영향:

- 로드밸런서 친화적인 CID 설계를 직접 적용하기 어렵다.
- migration/multipath를 고려한 CID routing 정책을 앱 레벨에서 통제하기 어렵다.

quic-go와 비교:

- quic-go는 `ConnectionIDGenerator`를 공개한다.
- 사용자는 CID 길이와 생성 방식을 직접 통제할 수 있다.

## 6. `disable_active_migration` 설정 표면 없음

상태: 정책 옵션 부족

Node.js local transport parameter는 `disable_active_migration`을 항상 false로 설정한다.

영향:

- 서버 운영자가 "클라이언트 active migration을 금지한다"는 QUIC 정책을 명시적으로 켜기 어렵다.
- 보수적인 네트워크 정책을 적용해야 하는 환경에서는 옵션 부족이 될 수 있다.

## 우선순위

1. `session.path` stale 문제 재현 테스트 작성
2. NAT rebinding 통합 테스트 추가
3. active migration API 설계 검토
4. PMTUD/libuv socket option 지원 가능성 검토
5. CID factory JS API 설계
6. `disable_active_migration` transport parameter 옵션 추가 검토

## 개인 결론

현재 Node.js QUIC의 CM은 "preferred address 중심의 제한적 지원"으로 보는 것이 맞다. 일반 사용자가 Node.js로 QUIC 서버를 띄운다고 해서 quic-go 수준의 active connection migration을 바로 사용할 수 있는 것은 아니다.

실험이나 연구 목적으로 CM을 직접 다루려면 quic-go가 더 성숙한 표면을 제공한다. Node.js에서는 preferred address migration, diagnostics, 내부 SessionManager 흐름을 이해하는 수준까지는 좋지만, 직접 migration 제어를 하려면 Node core 쪽 API 추가가 필요하다.
