# Node.js QUIC 및 HTTP/3 리서치

> 조사 기준: 2026-07-13, `nodejs/node`의 `main` 브랜치

## 핵심 결론

Node.js의 `node:quic`은 QUIC 클라이언트·서버와 HTTP/3까지 구현되어 있지만 아직 실험 기능입니다.

- 소스 빌드 시 `--experimental-quic`이 필요합니다.
- 실행 시에도 `--experimental-quic`이 필요합니다.
- 소스 문서의 안정성 표기는 `1.0 - Early development`입니다.
- 일반 배포 바이너리에 항상 포함되는 기능이 아닙니다.
- 연구와 Node.js Core 기여에는 활용할 수 있지만 안정적인 프로덕션 API로 의존하기에는 변경 가능성이 큽니다.

[Node.js CLI 문서](https://nodejs.org/api/cli.html#--experimental-quic)는 실행 옵션을 제공하지만, 소스 빌드 기본값은 `node_use_quic=false`입니다.

## 지원 범위

| 영역 | 지원 내용 |
| --- | --- |
| 연결 | QUIC 클라이언트 및 서버 |
| HTTP/3 | `h3`, QPACK, SETTINGS, GOAWAY, Priority |
| 스트림 | 양방향·단방향 스트림, Async Iterator, 백프레셔 |
| Datagram | RFC 9221 QUIC Datagram |
| 보안 | TLS 1.3, 인증서 검증, SNI |
| 성능 | 0-RTT, 세션 재개, 주소 토큰 |
| 네트워크 | 연결 마이그레이션, Preferred Address |
| 혼잡 제어 | Reno, CUBIC, BBR |
| 진단 | qlog, keylog, Diagnostics Channel, 통계 API |
| 보호 기능 | Retry·Reset 제한, BlockList, 전체 및 호스트별 연결 제한 |

공개 API는 `connect()`, `listen()`, `listEndpoints()`, `QuicEndpoint`, `QuicSession`, `QuicStream`을 중심으로 구성됩니다. 자세한 API는 공개 웹 문서보다 [`main`의 QUIC 소스 문서](https://github.com/nodejs/node/blob/main/doc/api/quic.md)를 기준으로 확인하는 것이 안전합니다.

## 내부 구조

```mermaid
flowchart LR
    JS["node:quic API"] --> Internal["lib/internal/quic"]
    Internal --> Endpoint["Endpoint / libuv UDP"]
    Endpoint --> Manager["SessionManager / CID routing"]
    Manager --> Session["Session / ngtcp2"]
    Session --> TLS["OpenSSL TLS 1.3"]
    Session --> App["Application"]
    App --> H3["nghttp3 / HTTP/3"]
    App --> Stream["QuicStream / DataQueue"]
```

- `Endpoint`: UDP 소켓과 패킷 송수신을 관리합니다.
- `SessionManager`: Connection ID를 이용해 패킷을 세션으로 라우팅합니다.
- `Session`: QUIC 연결과 ngtcp2 처리를 담당합니다.
- `Application`: 일반 QUIC ALPN 또는 HTTP/3 처리를 담당합니다.
- `Stream`: 송수신 데이터, 흐름 제어, 백프레셔를 관리합니다.

수신 경로는 대략 `libuv UDP -> Endpoint -> SessionManager -> Session -> ngtcp2 callback` 순서입니다. 송신 경로는 스트림 데이터를 ngtcp2 패킷에 반영한 뒤 `uv_udp_send`로 전달합니다. 자세한 내용은 [Node.js QUIC 내부 설계 문서](https://github.com/nodejs/node/blob/main/src/quic/README.md)를 참고합니다.

## 주요 의존성

조사 시점의 `main` 브랜치에는 다음 버전이 포함되어 있습니다.

- OpenSSL `3.5.7`
- ngtcp2 `1.24.0`
- nghttp3 `1.17.0`

ngtcp2는 QUIC 전송 계층, nghttp3는 HTTP/3 및 QPACK, OpenSSL은 TLS 1.3을 담당합니다. 최근 변경은 [ngtcp2 1.24.0 업데이트](https://github.com/nodejs/node/pull/64297)와 [Session/Application 책임 분리](https://github.com/nodejs/node/pull/64127)에서 확인할 수 있습니다.

## 빌드 및 실행

```bash
./configure --ninja --experimental-quic
ninja -C out/Release node

./out/Release/node --experimental-quic app.mjs
```

빌드 포함 여부는 다음 명령으로 확인할 수 있습니다.

```bash
./out/Release/node -p \
  '({ quic: process.features.quic, ngtcp2: process.versions.ngtcp2, nghttp3: process.versions.nghttp3 })'
```

Node.js의 별도 [QUIC CI 워크플로](https://github.com/nodejs/node/blob/main/.github/workflows/test-linux-quic.yml)는 `--experimental-quic`으로 빌드한 뒤 관련 JavaScript 및 C++ 테스트를 실행합니다.

## 공식 배포 바이너리 확인

조사 당시 공식 Node.js v26.5.0 macOS ARM64 바이너리를 확인한 결과는 다음과 같았습니다.

```text
process.features.quic       false
process.versions.ngtcp2     ""
process.versions.nghttp3    ""
```

`--experimental-quic`을 전달해도 `node:quic` 모듈을 불러올 수 없었습니다. 이는 해당 플랫폼과 버전의 공식 바이너리에 대한 확인 결과이며, 모든 배포판과 플랫폼을 포괄하는 보장은 아닙니다.

## 사용할 때 주의할 점

1. 컴파일과 실행 단계에 각각 QUIC 활성화 옵션이 필요합니다.
2. 공개 [QUIC 웹 문서](https://nodejs.org/api/quic.html)는 현재 소스보다 오래된 내용을 제공할 수 있습니다.
3. 0-RTT 데이터는 재전송 공격 가능성이 있으므로 멱등 요청에만 사용해야 합니다.
4. QUIC Datagram은 자체적으로 단편화하지 않으므로 애플리케이션에서 크기 제한을 처리해야 합니다.
5. 인증서 체인이 크면 QUIC anti-amplification 제한 때문에 핸드셰이크에 추가 RTT가 발생할 수 있습니다.
6. 최근에도 크래시, Datagram 정지, FIN 데이터 유실, 백프레셔 교착 상태 관련 수정이 이어지고 있어 구현 변경이 잦습니다.

## 관련 표준

- [RFC 9000: QUIC Transport](https://www.rfc-editor.org/rfc/rfc9000.html)
- [RFC 9001: Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001.html)
- [RFC 9002: QUIC Loss Detection and Congestion Control](https://www.rfc-editor.org/rfc/rfc9002.html)
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html)
- [RFC 9204: QPACK](https://www.rfc-editor.org/rfc/rfc9204.html)
- [RFC 9221: QUIC Datagrams](https://www.rfc-editor.org/rfc/rfc9221.html)

## 판단

현재 구현은 기능과 테스트 범위가 넓어 단순한 실험용 스텁 단계는 아닙니다. 다만 공식 배포 포함 여부, 문서 최신성, API 안정성, 최근 수정 빈도를 함께 고려하면 다음 용도로 구분하는 것이 적절합니다.

- 적합: Node.js Core 구조 학습, QUIC 및 HTTP/3 실험, Node.js 기여 작업
- 주의: 장기 유지보수가 필요한 서비스에서 `node:quic` API에 직접 의존
