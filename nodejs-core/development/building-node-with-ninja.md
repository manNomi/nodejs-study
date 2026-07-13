# Ninja로 Node.js 빌드하기

원문: [`doc/contributing/building-node-with-ninja.md`](https://github.com/nodejs/node/blob/main/doc/contributing/building-node-with-ninja.md)

이 가이드의 목적은 [Ninja][]를 사용해 Node.js를 빌드하는 방법을 보여주는 것입니다. `make`를 사용하는 것보다 훨씬 빠를 수 있습니다. 설치 방법은 [Ninja 사이트][Ninja]를 참고하세요. Unix에서만 해당합니다.

[Ninja][]는 Makefile에서 지원됩니다. 일반 `make` 명령이 Ninja로 실행되도록 프로젝트를 configure하려면 다음을 실행합니다.

```bash
./configure --ninja
```

`lib`의 JS layer만 수정할 때는 다음을 사용할 수 있습니다.

```bash
./configure --ninja --node-builtin-modules-path "$(pwd)"
```

예를 들어 `make`는 내부적으로 `ninja -C out/Release`를 실행해 컴파일된 release binary를 생성합니다. 또한 `ln -fs out/Release/node node`도 실행하므로 프로젝트 루트에서 `./node`를 실행할 수 있습니다.

빌드가 성공하면 `make` 실행 중 다음과 비슷한 출력이 보입니다.

```console
ninja: Entering directory `out/Release`
[4/4] LINK node, POSTBUILDS
```

빌드 중 마지막 줄은 `[finished/total]` build step 형식으로 진행 상황을 보여주며 계속 바뀝니다. 이는 `make`가 제공하지 않는 유용한 출력이고 Ninja 사용의 장점 중 하나입니다. Ninja를 사용할 때 빌드는 기본적으로 시스템 CPU 수를 기준으로 항상 병렬 실행됩니다. 일반 `make`의 `-j` parameter와 같은 의미로 `-j` parameter를 사용해 이 동작을 override할 수 있습니다.

```bash
make -j4 # 이 flag를 쓰면 현재 머신의 core 수와 관계없이
         # Ninja가 병렬 작업을 4개로 제한합니다.
```

참고: macOS에서 GNU Make version `3.x`를 사용한다면 `-jn` flag가 동작하지 않습니다. `v4.x`로 upgrade하거나, 예를 들어 [Homebrew](https://formulae.brew.sh/formula/make#default) 같은 package manager를 사용해 upgrade하거나, `make JOBS=n`을 사용할 수 있습니다.

## debug build 생성하기

release build가 아니라 debug build를 만들려면 다음을 실행합니다.

```bash
./configure --ninja --debug && make
```

## `ninja` 경로 customizing

일부 시스템, 예를 들어 RHEL7 이하에서는 Ninja binary가 다른 이름으로 설치되어 있을 수 있습니다. 이런 시스템에서는 `NINJA` 환경 변수를 사용합니다.

```bash
./configure --ninja && NINJA="ninja-build" make
```

[Ninja]: https://ninja-build.org/
