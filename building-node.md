# Node.js 빌드하기

원문: [`BUILDING.md`](https://github.com/nodejs/node/blob/main/BUILDING.md)

이 문서는 Node.js를 로컬에서 빌드하고 테스트하는 데 필요한 개발 환경 설정 섹션의 번역입니다. FIPS, 외부 core module, downstream 배포자 안내 같은 특수 빌드 주제는 원문 `BUILDING.md`를 참고하세요.

## 지원 플랫폼에서 Node.js 빌드하기

### 사전 요구 사항

* 빌드와 테스트를 위한 [지원되는 Python 버전][Python versions]
* [Temporal 지원을 포함해 Node.js를 빌드](#temporal-지원을-포함해-nodejs-빌드하기)하려면 Rust toolchain
* 메모리: 일반적으로 병렬 작업 4개로 컴파일할 때 예를 들어 `make -j4`를 쓰면 최소 8GB RAM이 필요합니다.

### Unix 및 macOS

#### Unix 사전 요구 사항

* `gcc`와 `g++` 13.2 이상 또는 `clang`과 `clang++` 19.1 이상
* GNU Make 3.81 이상
* [지원되는 Python 버전][Python versions]
  * 테스트 커버리지에는 pip가 포함된 Python 설치가 필요합니다.

Linux 패키지 매니저를 통한 설치 예시는 다음과 같습니다.

* Nix, NixOS: `nix-shell`
* Ubuntu, Debian: `sudo apt-get install python3 g++-13 gcc-13 make python3-pip`
* Fedora: `sudo dnf install python3 gcc-c++ make python3-pip`
* CentOS 및 RHEL: `sudo yum install python3 gcc-c++ make python3-pip`
* OpenSUSE: `sudo zypper install python3 gcc-c++ make python3-pip`
* Arch Linux, Manjaro: `sudo pacman -S python gcc make python-pip`

FreeBSD와 OpenBSD 사용자는 `libexecinfo`도 설치해야 할 수 있습니다.

#### macOS 사전 요구 사항

* macOS용 Xcode Command Line Tools 16.4 이상
* [지원되는 Python 버전][Python versions]
  * 테스트 커버리지에는 pip가 포함된 Python 설치가 필요합니다.

macOS에서는 `xcode-select --install`을 실행해 `Xcode Command Line Tools`를 설치할 수 있습니다. 이미 전체 Xcode가 설치되어 있다면 `Xcode -> Open Developer Tool -> More Developer Tools...` 메뉴에서 찾을 수 있습니다. 이 단계에서 `clang`, `clang++`, `make`가 설치됩니다.

#### Nix 통합

Nix와 direnv를 사용한다면 다음 명령으로 시작할 수 있습니다.

```bash
echo 'use_nix --arg sharedLibDeps {} --argstr icu small' > .envrc
direnv allow .
make build-ci -j12
```

대부분의 의존성은 공식 nixpkgs 캐시에 있을 가능성이 큽니다. 다만 일부 의존성은 upstream 저장소와 다르게 가져와야 해서 로컬에서 빌드될 수 있습니다. 이 경우 프로젝트용 Cachix 저장소를 사용할 수도 있습니다.

```bash
cachix use nodejs
```

자세한 내용은 <https://docs.cachix.org/>를 참고하세요.

`make build-ci`를 쓰는 이유는 `CONFIG_FLAGS` 환경 변수를 사용하도록 보장하기 위해서입니다. 직접 지정할 수도 있습니다.

```bash
./configure $CONFIG_FLAGS
make -j12
```

`--arg sharedLibDeps {}`를 전달하면 direnv와 Nix가 vendored-in native dependencies를 사용하는 환경을 생성합니다. vendored-in 의존성을 사용하면 공식 바이너리에 더 가까운 결과를 얻을 수 있지만, Nix 캐시의 의존성을 쓰지 않고 직접 빌드해야 하므로 빌드 시간이 더 길어질 수 있습니다. 이 플래그를 생략하면 모든 shared dependencies를 사용할 수 있고, 일부 의존성만 지정할 수도 있습니다.

```bash
cat -> .envrc <<'EOF'
use nix --arg sharedLibDeps '{
  inherit (import ./tools/nix/sharedLibDeps.nix {})
    openssl
    zlib
  ;
}'
EOF
```

`--argstr icu small`을 전달하면 direnv와 Nix가 `CONFIG_FLAGS` 환경 변수에 `--with-intl=small`을 넘기도록 지시합니다. 생략하면 Nix 캐시의 사전 빌드된 ICU를 사용하므로 컴파일 시간을 크게 줄일 수 있습니다.

`direnv` 사용은 선택 사항입니다. `nix-shell`을 직접 사용할 수도 있습니다. 예를 들어 벤치마크용 바이너리를 빌드하려면 다음처럼 실행할 수 있습니다.

```bash
# JS core 파일을 실행 파일에 포함하도록 컴파일러에 지시합니다.
# 이렇게 하면 로컬 변경의 영향을 받지 않아 유용한 벤치마크 결과를 얻는 데 필요합니다.
# node 빌드에 dev tools와 benchmark tools가 필요하지 않으므로 비웁니다.
nix-shell \
  --arg loadJSBuiltinsDynamically false \
  --arg devTools '[]' --arg benchmarkTools '[]' \
  --run 'make build-ci -j12'

mv out/Release/node ./node_old

# ...
# 로컬 변경을 만들고 node를 다시 빌드합니다.

nix-shell \
  --arg loadJSBuiltinsDynamically false \
  --arg devTools '[]' --arg benchmarkTools '[]' \
  --run 'make build-ci -j12'

nix-shell --pure --run './node benchmark/compare.js --old ./node_old  --new ./node http | Rscript benchmark/compare.R'
```

추가로 전달할 수 있는 attribute가 있습니다. 자세한 내용은 `shell.nix` 파일을 참고하세요.

#### Node.js 빌드하기

빌드 디렉터리 경로에 공백이 있으면 빌드가 실패할 가능성이 큽니다.

Node.js를 빌드하려면 다음을 실행합니다.

```bash
./configure
make -j4
```

> [!IMPORTANT]
> 이 과정에서 `error: no matching conversion for functional-style cast from 'unsigned int' to 'TypeIndex'` 같은 컴파일 오류가 발생하면 C++20과 호환되는 `g++` 또는 `clang` 버전을 사용하고 있는지 확인하세요.

[Ninja](https://ninja-build.org/)를 사용하면 빌드를 더 빠르게 할 수 있습니다. 자세한 내용은 [Ninja로 Node.js 빌드하기](./building-node-with-ninja.md)를 참고하세요.

`-j4` 옵션은 `make`가 동시에 4개의 컴파일 작업을 실행하게 해서 빌드 시간을 줄일 수 있습니다. 자세한 내용은 [GNU Make 문서](https://www.gnu.org/software/make/manual/html_node/Parallel.html)를 참고하세요.

위 명령은 `python`이 지원되는 Python 버전으로 해석되어야 합니다. [사전 요구 사항](#사전-요구-사항)을 참고하세요.

빌드 후 테스트 실행 중 들어오는 네트워크 연결 허용 팝업을 피하려면 [firewall rules](https://github.com/nodejs/node/blob/main/tools/macos-firewall.sh)를 설정할 수 있습니다.

macOS에서 다음 스크립트를 실행하면 `out` 디렉터리의 `node` 실행 파일과 프로젝트 루트의 심볼릭 `node` 링크에 대한 방화벽 규칙이 추가됩니다.

```bash
sudo ./tools/macos-firewall.sh
```

#### Node.js 설치하기

이 버전의 Node.js를 시스템 디렉터리에 설치하려면 다음을 실행합니다.

```bash
[sudo] make install
```

#### 테스트 실행하기

빌드를 검증하려면 다음을 실행합니다.

```bash
make test-only
```

이 시점부터 코드를 변경하고 테스트를 다시 실행할 수 있습니다.

Pull request 제출 전에 테스트를 실행한다면 다음을 사용하세요.

```bash
make -j4 test
```

`make -j4 test`는 문서 테스트를 포함해 코드베이스 전체를 검사합니다.

linter를 실행하려면 `make lint` 또는 Windows에서는 `vcbuild lint`를 사용합니다. JavaScript, C++, Markdown 파일을 검사합니다.

자동 수정 가능한 JavaScript lint 오류를 고치려면 다음을 사용합니다.

```bash
make lint-js-fix
```

테스트를 수정 중이고 단일 테스트 파일만 실행하려면 예를 들어 다음처럼 실행합니다.

```bash
tools/test.py test/parallel/test-stream2-transform.js
```

특정 subsystem의 전체 테스트 suite를 실행할 수도 있습니다.

```bash
tools/test.py child-process
```

`test/message` 같은 테스트 suite 디렉터리도 실행할 수 있습니다.

```bash
tools/test.py test/message
```

와일드카드 `*`를 사용해 특정 이름 패턴과 일치하는 테스트를 실행할 수 있습니다. 예를 들어 `test/parallel` 아래에서 이름이 `test-stream-`으로 시작하는 모든 테스트를 실행하려면 다음을 사용합니다.

```bash
tools/test.py test/parallel/test-stream-*
tools/test.py parallel/test-stream-*  # test/ 접두사는 생략할 수 있습니다.
# 일부 shell 환경에서는 패턴을 따옴표로 감싸야 할 수 있습니다.
tools/test.py "test/parallel/test-stream-*"
```

와일드카드 `*`는 경로 어느 부분에서도 사용할 수 있습니다. 예를 들어 디렉터리 위치와 관계없이 이름이 `test-inspector-`로 시작하는 모든 테스트를 실행하려면 다음을 사용합니다.

```bash
# test/sequential/test-inspector-*, test/parallel/test-inspector-*,
# test/known_issues/test-inspector-* 등에 일치합니다.
tools/test.py "test/*/test-inspector-*"
tools/test.py "*/test-inspector-*"  # test/ 접두사는 생략할 수 있습니다.
```

다른 옵션을 확인하려면 `--help` 옵션을 사용하세요.

```bash
tools/test.py --help
```

> 참고: Windows에서는 `python3` 실행 파일을 사용해야 합니다.
> 예: `python3 tools/test.py test/message`

대부분의 경우 node로 테스트를 직접 실행할 수도 있습니다.

```bash
./node test/parallel/test-stream2-transform.js
```

> 정보: `./node`는 로컬 Node.js 빌드를 가리킵니다.

`lib` 또는 `src` 디렉터리의 코드를 변경했다면 테스트 실행 사이에 `make -j4`로 다시 컴파일해야 합니다.

테스트는 IPv6 지원 여부를 감지하고, 적절한 경우 IPv6 테스트를 제외하려고 시도합니다. 주 네트워크 인터페이스에 IPv6 주소가 있다면 loopback 인터페이스에도 `::1`이 활성화되어 있어야 합니다. 일부 Ubuntu 기본 설치에서는 그렇지 않을 수 있습니다. Ubuntu에서 loopback 인터페이스의 `::1`을 활성화하려면 다음을 실행합니다.

```bash
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=0
```

IDE 설정이 있다면 [node-code-ide-configs](https://github.com/nodejs/node-code-ide-configs)를 사용해 테스트를 실행하거나 디버그할 수 있습니다.

#### 커버리지 실행하기

추가하거나 변경한 코드가 테스트로 커버되는지 확인하는 것이 좋습니다. 커버리지를 활성화해 테스트 suite를 실행할 수 있습니다.

```bash
./configure --coverage
make coverage
```

자세한 커버리지 보고서는 JavaScript 커버리지의 경우 `coverage/index.html`, C++ 커버리지의 경우 `coverage/cxxcoverage.html`에 기록됩니다.

JavaScript 테스트만 실행하려면 첫 번째 명령인 `./configure --coverage`를 실행할 필요가 없습니다. C++ 테스트 suite와 독립적으로 JavaScript 테스트를 실행하려면 `make coverage-run-js`를 실행합니다.

```bash
make coverage-run-js
```

테스트를 수정 중이고 단일 테스트 파일의 커버리지를 수집하려면 예를 들어 다음처럼 실행합니다.

```bash
make coverage-clean
NODE_V8_COVERAGE=coverage/tmp tools/test.py test/parallel/test-stream2-transform.js
make coverage-report-js
```

특정 subsystem의 전체 테스트 suite에 대한 커버리지를 수집할 수도 있습니다.

```bash
make coverage-clean
NODE_V8_COVERAGE=coverage/tmp tools/test.py --mode=release child-process
make coverage-report-js
```

`make coverage` 명령은 일부 도구를 프로젝트 루트 디렉터리에 다운로드합니다. 커버리지 보고서를 만든 뒤 정리하려면 다음을 실행합니다.

```bash
make coverage-clean
```

#### 문서 빌드하기

문서를 빌드하려면 다음을 실행합니다. 필요한 경우 Node.js를 먼저 빌드한 뒤, 그 빌드 결과를 사용해 문서를 빌드합니다.

```bash
make doc
```

이미 Node.js 빌드가 있다면 문서만 빌드할 수 있습니다.

```bash
NODE=/path/to/node make doc-only
```

man page를 읽으려면 다음을 사용합니다.

```bash
man doc/node.1
```

전체 문서를 브라우저에서 보고 싶다면 다음을 실행합니다.

```bash
make docserve
```

이 명령은 static file server를 띄우고 로컬에서 문서를 탐색할 수 있는 URL을 제공합니다.

운영체제가 기본 웹 브라우저에 연결한 프로그램으로 문서를 보는 것이 편하다면 다음을 실행합니다.

```bash
make docopen
```

이 명령은 탐색 가능한 모든 HTML 문서의 one-page 버전에 대한 file URL을 기본 브라우저에서 엽니다.

기존에 빌드한 문서를 정리하려면 다음을 실행합니다.

```bash
make docclean
```

Node.js가 올바르게 빌드되었는지 테스트하려면 다음을 실행합니다.

```bash
./node -e "console.log('Hello from Node.js ' + process.version)"
```

#### 디버그 빌드 만들기

JS stack trace가 제공하는 정보만으로 문제가 충분히 설명되지 않거나 오류가 JS VM 밖에서 발생한다고 의심된다면 debug enabled binary를 빌드해 볼 수 있습니다.

```bash
./configure --debug
make -j4
```

`./configure --debug`와 함께 `make`를 실행하면 두 개의 바이너리가 생성됩니다. 일반 release 바이너리는 `out/Release/node`에, debug 바이너리는 `out/Debug/node`에 생성됩니다. `make install`을 실행할 때 실제로 설치되는 것은 release 버전뿐입니다.

일반 의존성을 모두 사용하는 debug 빌드를 쓰려면 설치 디렉터리의 release 버전을 덮어씁니다.

```bash
make install PREFIX=/opt/node-debug/
cp -a -f out/Debug/node /opt/node-debug/node
```

debug 바이너리를 사용하면 crash가 발생할 때 core dump가 생성됩니다. 이 core dump는 해당 원본 debug 바이너리와 시스템 정보가 함께 제공될 때 디버깅에 유용합니다.

core dump를 읽으려면 core dump가 캡처된 것과 같은 플랫폼에서 빌드된 `gdb`가 필요합니다. 예를 들어 64-bit 시스템에서 빌드된 `node`에는 64-bit `gdb`, Linux에서 빌드된 `node`에는 Linux `gdb`가 필요합니다. 맞지 않으면 `not in executable format: File format not recognized` 같은 오류가 발생합니다.

core dump에서 backtrace를 생성하는 예시는 다음과 같습니다.

```bash
$ gdb /opt/node-debug/node core.node.8.1535359906
(gdb) backtrace
```

#### ASan 빌드 만들기

[ASan](https://github.com/google/sanitizers)은 다양한 메모리 관련 버그를 감지하는 데 도움이 됩니다. ASan 빌드는 현재 Linux에서만 지원됩니다. Windows 또는 macOS에서 확인하고 싶거나 Linux에서 일관된 toolchain을 쓰고 싶다면 [Docker](https://www.docker.com/products/docker-desktop/)를 사용해 볼 수 있습니다. 예를 들어 `gengjiawen/node-build:2020-02-14` 같은 이미지를 사용할 수 있습니다.

`--debug`는 필수는 아니며 빌드와 테스트를 느리게 만들지만, ASan이 문제를 발견했을 때 명확한 stack trace를 보여줄 수 있습니다.

```bash
./configure --debug --enable-asan && make -j4
make test-only
```

#### 개발 중 잦은 재빌드 속도 높이기

##### ccache

팁: `ccache` 유틸리티는 널리 사용되며 일반적으로 잘 동작합니다. 문제가 생기면 문제 해결 단계로 `mold`를 비활성화하는 것을 고려하세요.

Node.js를 자주 재빌드할 계획이라면, 특히 여러 branch를 쓴다면 `ccache` 설치가 빌드 시간을 크게 줄이는 데 도움이 됩니다.

GNU/Linux에서는 다음처럼 설정합니다.

팁: `mold`는 캐시할 수 없는 link 과정을 빠르게 할 수 있습니다. apt 버전이 아닌 최신 버전을 설치해야 할 수 있습니다.

```bash
sudo apt install ccache mold   # Debian/Ubuntu용이며 대부분의 Linux distro에 포함되어 있습니다.
export CC="ccache gcc"         # .profile에 추가합니다.
export CXX="ccache g++"        # .profile에 추가합니다.
export LDFLAGS="-fuse-ld=mold" # .profile에 추가합니다.
```

참고:

1. <https://ccache.dev/performance.html>
2. <https://github.com/rui314/mold>

macOS에서는 다음처럼 설정합니다.

```bash
brew install ccache            # https://brew.sh 참고
export CC="ccache cc"          # ~/.zshrc 또는 다른 shell config 파일에 추가합니다.
export CXX="ccache c++"        # ~/.zshrc 또는 다른 shell config 파일에 추가합니다.
```

##### JS 파일을 실행 파일에 포함하지 않고 디스크에서 로드하기

`lib`의 JS layer만 수정하는 경우 실행 파일을 수정하지 않고 외부에서 로드하도록 설정할 수 있습니다.

```bash
./configure --node-builtin-modules-path "$(pwd)"
```

생성된 바이너리는 JS 파일을 포함하지 않고, 지정한 디렉터리에서 JS 파일을 로드하려고 시도합니다. Visual Studio Code의 JS debugger는 2020년 11월 버전부터 이 구성을 지원하며 breakpoint 설정도 가능합니다.

#### Unix 및 macOS 빌드 문제 해결

오래된 build artifact 때문에 빌드 중 `file not found` 오류가 발생할 수 있습니다. 이 문제와 일부 다른 문제는 `make distclean`으로 해결할 수 있습니다. `distclean` recipe는 build artifact를 강하게 제거합니다. 이후 다시 빌드해야 합니다(`make -j4`). 모든 build artifact가 제거되므로 이 재빌드는 이전 빌드보다 훨씬 오래 걸릴 수 있습니다. 또한 `distclean`은 `./configure` 결과를 저장하는 파일도 제거합니다. `--debug` 같은 non-default 옵션으로 `./configure`를 실행했다면 `make -j4`를 호출하기 전에 다시 실행해야 합니다.

컴파일 중 `nodejs g++ fatal error compilation terminated cc1plus` 오류가 발생했다면 메모리 문제일 가능성이 큽니다. 더 많은 RAM을 제공하거나, toolchain 요구 사항을 감당할 수 있도록 swap space를 만들거나, 병렬 빌드 작업 수(`-j<n>`)를 줄이세요.

### Windows

#### 팁

zlib.lib(zlib1.dll) 관련 symbol redefinition link 오류가 발생하면 vcpkg integration을 비활성화해야 할 수 있습니다. 직접 설치한 적이 없더라도 vcpkg는 현재 CLion과 Visual Studio의 일부입니다.

```powershell
# vcpkg 위치를 찾습니다.
# vcpkg가 관련 파일을 설치했는지 다시 확인합니다.
vcpkg owns zlib.lib
vcpkg owns zlib1.dll
vcpkg integrate remove
```

참고:

1. <https://github.com/nodejs/node/issues/24448>
2. <https://github.com/microsoft/vcpkg/issues/37518> / <https://github.com/microsoft/vcpkg/discussions/37546>
3. [vcpkg](https://github.com/microsoft/vcpkg/)

#### Windows 사전 요구 사항

##### 옵션 1: 수동 설치

* [Windows에서 Python 사용하기][Using Python on Windows] 안내에 따라 현재 [Python 버전][Python downloads]을 설치합니다.
* [Visual Studio Downloads](https://visualstudio.microsoft.com/downloads/)에서 Visual Studio Community Edition 2026을 선택해 다운로드하거나, [Build Tools for Visual Studio 2026](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2026)을 다운로드한 뒤 설치합니다.
  * Build Tools Edition은 모든 edition 중 디스크 공간 요구 사항이 가장 낮습니다.
  * Professional 또는 Enterprise Edition을 선택할 수도 있습니다.
* Visual Studio 설치 중 `"Desktop development with C++"` workload를 선택합니다. Node.js 24.0.0부터 Windows에서 컴파일하려면 ClangCL이 필요합니다. 설치하려면 다음 두 optional component를 선택합니다.
  * C++ Clang Compiler for Windows (`Microsoft.VisualStudio.Component.VC.Llvm.Clang`)
  * MSBuild support for LLVM (clang-cl) toolset (`Microsoft.VisualStudio.Component.VC.Llvm.ClangToolset`)
* Visual Studio 2026 대신 Visual Studio 2022 Current channel Version 17.14를 [Evergreen bootstrappers](https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-history#evergreen-bootstrappers) 표에서 다운로드하고, 위와 같은 workload 및 optional component 선택으로 설치할 수도 있습니다.
* Node.js 26에서 도입된 Temporal 지원에 필요한 Rust toolchain을 설치하려면 Visual Studio가 이미 설치되어 있는지 확인한 뒤 [Install Rust](https://rust-lang.org/tools/install/)에서 받은 `rustup-init.exe`를 실행하고 기본값인 `"Proceed with standard installation"`을 선택합니다.
* 일부 테스트에는 기본 Unix 도구가 필요합니다. [Git for Windows](https://git-scm.com/download/win)는 Git Bash와 전역 `PATH`에 포함할 수 있는 도구를 제공합니다.
* OpenSSL assembler module을 위해 [NetWide Assembler](https://www.nasm.us/)가 필요합니다. 기본 위치에 설치하지 않았다면 `PATH`에 직접 추가해야 합니다. `openssl-no-asm` 옵션으로 빌드하거나 ARM64 Windows를 대상으로 하는 빌드에는 필요하지 않습니다.

Visual Studio Edition을 설치한 뒤에도 Visual Studio Installer의 Modify / Individual Components 탭에서 optional component를 추가할 수 있습니다.

MSI installer package 빌드에 필요한 optional component:

* .NET SDK individual component (`Microsoft.NetCore.Component.SDK`)

Windows on ARM64 컴파일에 필요한 optional components:

* MSVC Build Tools for ARM64/ARM64EC (`Microsoft.VisualStudio.Component.VC.Tools.ARM64`)
* C++ ATL for ARM64 (`Microsoft.VisualStudio.Component.VC.ATL.ARM64`)

참고: 현재 Visual Studio에서 제공하는 Clang으로만 컴파일을 지원합니다.

ClangCL로 빌드할 때 Visual Studio Installer에서는 component가 설치된 것으로 보이는데도 `vcbuild.bat` 출력에서 component가 설치되지 않았다고 표시된다면, 해당 component를 먼저 제거한 뒤 다시 설치해 보세요.

##### 옵션 2: WinGet으로 자동 설치

[WinGet configuration files](https://github.com/nodejs/node/tree/main/.configurations)를 사용하면 Node.js 개발에 필요한 사전 요구 사항을 쉽게 설치할 수 있습니다. 이 파일들은 다음 [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/) 패키지를 설치합니다.

* `git`과 Unix tools가 `PATH`에 추가된 Git for Windows
* `Python 3.14`
* `Visual Studio 2022` (Build Tools, Community, Professional 또는 Enterprise Edition), `"Desktop development with C++"` workload, Clang 및 ClangToolset optional components
* `Rust Toolchain MSVC`
* `NetWide Assembler`

다음 Desired State Configuration(DSC) 파일을 사용할 수 있습니다.

| Edition | DSC Configuration |
| --- | --- |
| Build Tools | [configuration.vsBuildTools.dsc.yaml](https://github.com/nodejs/node/blob/main/.configurations/configuration.vsBuildTools.dsc.yaml) |
| Community | [configuration.dsc.yaml](https://github.com/nodejs/node/blob/main/.configurations/configuration.dsc.yaml) |
| Professional | [configuration.vsProfessional.dsc.yaml](https://github.com/nodejs/node/blob/main/.configurations/configuration.vsProfessional.dsc.yaml) |
| Enterprise | [configuration.vsEnterprise.dsc.yaml](https://github.com/nodejs/node/blob/main/.configurations/configuration.vsEnterprise.dsc.yaml) |

PowerShell Terminal에서 위 DSC 파일 중 하나를 [winget configure](https://learn.microsoft.com/en-us/windows/package-manager/winget/configure#configure-subcommands)와 함께 사용해 Node.js 사전 요구 사항을 설치합니다. 예를 들어 Visual Studio Community Edition용 DSC 파일을 사용한다면 다음 명령을 실행합니다.

```powershell
winget configure .\.configurations\configuration.dsc.yaml
```

MSI 또는 ARM64 빌드용 optional component를 추가하려면 [옵션 1: 수동 설치](#옵션-1-수동-설치)를 참고하세요.

#### Node.js 빌드하기

* 아직 하지 않았다면 먼저 Git 명령으로 Node.js 저장소를 clone하고, Git이 만든 디렉터리로 이동합니다.

```powershell
git clone https://github.com/nodejs/node.git
cd node
```

> [!TIP]
> Windows에서는 기본적으로 symlink가 비활성화되어 있습니다. `-c core.symlinks=true` 플래그로 clone하면 활성화할 수 있습니다.
>
> ```powershell
> git clone -c core.symlinks=true <repository_url>
> ```

* 빌드 디렉터리 경로에 공백이나 non-ASCII 문자가 있으면 빌드가 실패할 가능성이 큽니다.

빌드를 시작하려면 다음을 실행합니다.

```powershell
.\vcbuild
```

테스트를 실행하려면 다음을 실행합니다.

```powershell
.\vcbuild test
```

Node.js가 올바르게 빌드되었는지 테스트하려면 다음을 실행합니다.

```powershell
Release\node -e "console.log('Hello from Node.js', process.version)"
```

> [!TIP]
> Windows에서 symlink를 만들려면 [Developer Mode][]를 활성화하거나 Administrator로 명령을 실행해야 합니다. symlink 생성을 허용하지 않으면 symlink 생성에 의존하는 테스트가 EPERM 오류로 실패할 수 있습니다.

##### ccache 사용하기

<https://github.com/ccache/ccache/wiki/MS-Visual-Studio>를 따르세요. 일반 obj 파일보다 obj 파일이 더 커지는 것을 볼 수 있습니다.

먼저 ccache를 설치합니다. ccache 설치 위치가 `c:\ccache`이고 그 안에 `ccache.exe`가 있다고 가정하면, 다음 명령으로 `c:\ccache\ccache.exe`를 `c:\ccache\cl.exe`로 복사합니다.

```powershell
cp c:\ccache\ccache.exe c:\ccache\cl.exe
```

최신 Visual Studio에서는 복사 대상이 `clang-cl.exe`여야 할 수 있습니다. `vcbuild.bat` 출력에서 `clang-cl.exe`가 없다고 나오면 다음처럼 다르게 복사합니다.

```powershell
cp c:\ccache\ccache.exe c:\ccache\clang-cl.exe
```

Node.js를 빌드할 때 option으로 ccache 경로를 제공합니다.

```powershell
.\vcbuild.bat ccache c:\ccache\
```

이렇게 하면 cache로 빌드했던 branch를 오갈 때 거의 즉시 재빌드할 수 있습니다.

## Temporal 지원을 포함해 Node.js 빌드하기

Temporal 지원을 포함한 빌드에는 Rust toolchain이 필요합니다. 세부 configure 옵션과 플랫폼별 특수 사항은 원문 `BUILDING.md`의 `Building Node.js with Temporal support` 섹션을 참고하세요.

[Developer Mode]: https://learn.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development
[Python downloads]: https://www.python.org/downloads/
[Python versions]: https://devguide.python.org/versions/#supported-versions
[Using Python on Windows]: https://docs.python.org/3/using/windows.html
