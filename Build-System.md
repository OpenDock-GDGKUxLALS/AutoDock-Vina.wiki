# `build/` 디렉터리 — 빌드 시스템

## 개요
`build/`는 플랫폼별 네이티브 빌드 설정을 모아둔 디렉터리다. AutoDock Vina 본체(C++ 라이브러리 + `vina`/`vina_split` 실행 파일)는 Linux/Mac에서는 GNU Make, Windows에서는 Visual Studio 프로젝트로 빌드하고, Python 바인딩은 별도로 `build/python/`에서 SWIG + setuptools로 빌드한다. CMake는 사용하지 않는다.

## 디렉터리 구성

| 경로 | 역할 |
|---|---|
| `build/makefile_common` | Linux/Mac이 공통으로 include하는 Makefile 규칙. 소스 목록과 컴파일 규칙 정의 |
| `build/linux/{debug,release}/Makefile` | Linux용 debug/release 빌드 설정 (컴파일 옵션만 다르고 `makefile_common`을 include) |
| `build/mac/{debug,release}/Makefile` | macOS용 debug/release 빌드 설정 |
| `build/windows/*.sln`, `*.vcxproj` | Visual Studio 2019 솔루션/프로젝트 파일 (`vina.vcxproj`, `vina_split.vcxproj`) |
| `build/python/` | Python 바인딩 빌드 (SWIG + setuptools). [[Python-setup]], [[Python-swig-vina]] 참고 |

## 동작 방식
`build/makefile_common`이 핵심으로, 빌드 대상을 다음과 같이 정의한다:

```make
LIBOBJ = ad4cache.o cache.o non_cache.o conf_independent.o coords.o grid.o szv_grid.o model.o monte_carlo.o mutate.o parallel_mc.o parse_pdbqt.o quasi_newton.o quaternion.o random.o utils.o vina.o
MAINOBJ = main.o
SPLITOBJ = split.o
```

- `LIBOBJ`: `src/lib/`의 핵심 로직을 정적 라이브러리로 묶는 오브젝트 목록. 리스트에 없는 헤더 전용(`.h`만 있는) 파일들(`bfgs.h`, `matrix.h` 등)은 템플릿/inline 구현이라 별도 컴파일 단위가 필요 없다.
- `MAINOBJ = main.o`: [[Main-cpp]]를 컴파일해 `vina` 실행 파일을 만든다.
- `SPLITOBJ = split.o`: [[Split-cpp]]를 컴파일해 `vina_split` 실행 파일을 만든다.
- 버전 문자열은 `git describe`로 얻은 태그(fallback: `v1.2.7`)를 `-DVERSION` 매크로로 주입한다.
- `linux/release/Makefile` 기준 컴파일 옵션은 `-O3 -DNDEBUG -std=c++11 -static -pthread`로, 최적화된 정적 링크 바이너리를 만든다. Boost 라이브러리(`BOOST_INCLUDE`)에 의존한다.
- CI([[CI-Workflows]])는 이 Makefile들을 리눅스(x86_64/aarch64), macOS(x86_64/aarch64), Windows에서 각각 실행해 릴리스 바이너리를 만든다 — 지금 이 노트북 프로젝트가 다운로드하는 `vina_1.2.7_*` 바이너리가 바로 이 빌드의 산출물이다.

## 의존성
- `LIBOBJ` 목록의 각 항목은 `src/lib/*.cpp` (예: [[Lib-model-cpp]], [[Lib-vina-cpp]] 등)에 대응
- `MAINOBJ`는 [[Main-cpp]], `SPLITOBJ`는 [[Split-cpp]]
- Boost C++ 라이브러리(헤더/스레드) 필요
- Python 바인딩 빌드는 완전히 별도 경로: [[Python-setup]]

## 참고
- CI/CD에서 이 빌드가 어떻게 자동 실행되는지는 [[CI-Workflows]]
