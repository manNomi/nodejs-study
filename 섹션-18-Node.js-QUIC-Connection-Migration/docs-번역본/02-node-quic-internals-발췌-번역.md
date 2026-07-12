# Node.js QUIC 내부 문서/주석 발췌 번역

원문 기준:

- `src/quic/README.md`
- `src/quic/session_manager.h`
- `src/quic/session.cc`
- `src/quic/transportparams.cc`

## SessionManager의 역할

원문 위치:

- `src/quic/README.md:308-319`
- `src/quic/session_manager.h:17-24`

`SessionManager`는 Realm마다 하나씩 존재하는 singleton이다. 핵심 역할은 Connection ID(CID)를 QUIC session으로 라우팅하는 것이다.

Node.js 내부 설명에 따르면 `SessionManager`는 다음을 가능하게 한다.

- cross-endpoint routing: 어떤 endpoint로 패킷이 들어오더라도 CID를 기준으로 올바른 session을 찾는다.
- connection migration: session이 새 path로 이동하더라도 endpoint별 지식 없이 routing을 갱신할 수 있다.
- stateless reset token mapping: 어떤 endpoint에서 stateless reset이 들어오더라도 session을 찾을 수 있다.

중요한 점은 `SessionManager`가 JavaScript에 노출되지 않는 내부 구조라는 것이다. 즉 Node.js 내부에는 migration을 위한 라우팅 기반이 있지만, 애플리케이션이 직접 이 기능을 세밀하게 제어하는 API는 아니다.

## preferred address와 cross-endpoint CID

원문 위치: `src/quic/session_manager.h:36-41`

Node.js는 locally-generated CID 중 여러 endpoint에서 라우팅되어야 하는 CID를 `SessionManager`에 등록한다. 예시는 다음과 같다.

- preferred address CID
- multipath용 `NEW_CONNECTION_ID` CID

반면 connection 시작 과정에서 peer가 선택한 CID는 endpoint별 map에 둔다. peer가 선택한 값은 endpoint 사이에서 충돌할 수 있기 때문이다.

이 구조는 preferred address migration처럼 "패킷이 원래 endpoint가 아닌 다른 endpoint로 들어올 수 있는 상황"을 처리하기 위한 기반이다.

## preferred address migration packet redirect

원문 위치: `src/quic/session.cc:2958-2988`

Node.js는 ngtcp2가 특정 packet을 primary endpoint가 아닌 다른 path로 보내라고 요청할 수 있음을 처리한다. 주석상 이 상황은 path validation, preferred address, connection migration 중 발생한다.

예를 들어 PATH_RESPONSE는 primary endpoint가 아니라 preferred address endpoint에서 나가야 할 수 있다. 이때 Node.js는 local address에 해당하는 endpoint를 찾아 packet을 redirect한다.

## path 정보 갱신

원문 위치: `src/quic/session.cc:3062-3071`

C++ 쪽 `Session::UpdatePath`는 path storage의 remote/local 주소를 session 내부 상태에 반영한다.

다만 JS의 `session.path`는 최초 접근 시 객체를 캐시한다. 따라서 C++ 상태는 바뀌어도 JS에서 이미 캐시된 `session.path` 객체는 갱신되지 않을 수 있다.

## Path MTU Discovery 비활성화

원문 위치: `src/quic/session.cc:490-500`

Node.js는 현재 Path MTU Discovery를 비활성화한다. 주석의 이유는 libuv가 PMTUD probe에 필요한 `IP_DONTFRAG` 또는 `IP_MTU_DISCOVER` socket option을 노출하지 않기 때문이다.

즉 Node.js QUIC은 현재 경로별 MTU를 탐색해서 packet size를 최적화하는 기능을 제공하지 않는다.

## `disable_active_migration`은 항상 false

원문 위치:

- `src/quic/transportparams.cc:182-199`
- `test/parallel/test-quic-session-transport-params.mjs:45-53`

Node.js는 local transport parameter를 만들 때 `disable_active_migration` 값을 `0`으로 설정한다. 테스트에서도 기본값이 `false`임을 확인한다.

즉 현재 Node.js API에는 "상대방의 active migration을 금지하겠다"는 정책을 애플리케이션 옵션으로 켜는 표면이 보이지 않는다.
