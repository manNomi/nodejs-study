# Node.js QUIC API 문서 발췌 번역

원문 기준: Node.js `doc/api/quic.md`

## QUIC session은 주소 쌍에 고정되지 않는다

원문 위치: `doc/api/quic.md:86-91`

전통적인 TCP 연결과 달리 QUIC의 "connection"은 특정 로컬 포트와 원격 포트 쌍에 본질적으로 묶이지 않는다. 하나의 session은 QUIC endpoint를 통해 시작되지만, 생명주기 동안 다른 로컬 주소나 원격 주소로 이동할 수 있다. 또한 자신을 만든 endpoint보다 오래 살아남을 수 있고, 동시에 여러 endpoint와 연결될 수도 있다.

이 유연성 덕분에 QUIC은 connection migration, multi-homing, load balancing 같은 고급 사용 사례를 지원할 수 있다.

## `session.path`

원문 위치: `doc/api/quic.md:1354-1364`

`session.path`는 현재 session과 연결된 로컬/원격 소켓 주소를 나타내는 읽기 전용 객체이다.

```js
{
  local: SocketAddress,
  remote: SocketAddress
}
```

문서만 보면 migration 후에도 현재 path를 보여줄 것처럼 읽힌다. 하지만 실제 JS 구현에서는 이 값이 최초 접근 시 캐시되므로, migration 전에 `session.path`를 읽었다면 이후 path 변경이 반영되지 않을 가능성이 있다.

## `session.onpathvalidation`

원문 위치: `doc/api/quic.md:1146-1154`

`session.onpathvalidation`은 path validation 상태가 갱신될 때 호출되는 콜백이다. 읽기/쓰기가 가능하다.

이 콜백은 preferred address migration이나 새 path 검증 과정이 끝났을 때 애플리케이션이 결과를 관찰할 수 있게 해준다.

## `OnPathValidationCallback`

원문 위치: `doc/api/quic.md:3617-3633`

path validation 콜백은 다음 정보를 받는다.

- `result`: `'success'`, `'failure'`, `'aborted'` 중 하나
- `newLocalAddress`: 검증된 새 path의 로컬 주소
- `newRemoteAddress`: 검증된 새 path의 원격 주소
- `oldLocalAddress`: 이전 path의 로컬 주소. 클라이언트의 preferred address migration처럼 첫 path validation이면 `null`
- `oldRemoteAddress`: 이전 path의 원격 주소. 없으면 `null`
- `preferredAddress`: 클라이언트 측 preferred address migration으로 발생한 검증이면 `true`, 서버 측에서는 `undefined`

여기서 중요한 점은 path validation 이벤트가 "migration 관련 상태 변화"를 관찰하는 API이지, 애플리케이션이 직접 migration을 시작하는 API는 아니라는 것이다.

## `sessionOptions.preferredAddressPolicy`

원문 위치: `doc/api/quic.md:3036-3051`

원격 peer가 preferred address를 광고했을 때, Node.js 클라이언트가 이를 사용할지 무시할지 정하는 옵션이다.

- 타입: `'use' | 'ignore' | 'default'`
- 기본값: `'ignore'`

기본값이 `ignore`인 이유는 보안 때문이다. 서버가 광고한 preferred address를 따르면 클라이언트는 다른 IP 주소로 connection을 migration하게 된다. 이 동작은 네트워크 레벨에서 정상적인 QUIC connection migration과 구분하기 어렵기 때문에, 데이터 유출 공격에 악용될 수 있다.

따라서 신뢰하는 서버이고 preferred address migration이 필요한 경우에만 `'use'`로 설정해야 한다.

## server preferred address transport parameter

원문 위치: `doc/api/quic.md:3409-3425`

서버는 transport parameter로 preferred IPv4/IPv6 주소를 광고할 수 있다.

- `transportParams.preferredAddressIpv4`: 서버가 광고할 preferred IPv4 주소
- `transportParams.preferredAddressIpv6`: 서버가 광고할 preferred IPv6 주소

클라이언트가 `preferredAddressPolicy: 'use'`를 설정하면, 서버가 광고한 preferred address로 path validation을 수행하고 migration할 수 있다.

## diagnostics channel: `quic.session.path.validation`

원문 위치: `doc/api/quic.md:4236-4250`

Node.js는 path validation 완료 시 diagnostics channel 이벤트도 발행한다.

이 이벤트에는 `result`, `newLocalAddress`, `newRemoteAddress`, `oldLocalAddress`, `oldRemoteAddress`, `preferredAddress`, `session` 정보가 포함된다.

운영 관점에서는 이 채널로 migration/path validation이 발생했는지 추적할 수 있다.
