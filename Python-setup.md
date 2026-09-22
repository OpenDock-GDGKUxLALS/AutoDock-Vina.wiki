# `build/python/setup.py`

## 개요
Python `vina` 패키지(PyPI 배포명 `vina`)를 빌드/설치하기 위한 `setuptools` 기반 빌드 스크립트다. Boost 라이브러리 자동 탐색, SWIG를 이용한 C++ → Python 확장 모듈(`_vina_wrapper`) 컴파일, 버전 결정 로직, 플랫폼별(macOS/Linux) 컴파일러 옵션 조정 등 이 저장소에서 Python 바인딩을 만드는 전체 빌드 파이프라인을 담당한다.

## 주요 구성요소

| 구성요소 | 역할 |
|---|---|
| `find_version()` | 버전 결정: `vina/version.py`(GitHub Actions에서 생성) → `git describe --tags` → `vina/__init__.py`의 `__version__` 순으로 시도, PEP 440 준수 여부(`packaging.version.Version`) 검증 |
| `locate_boost()` | conda 환경, macOS(`/opt/homebrew`, `/usr/local`), Linux(`/usr/local`, `/usr` 및 아키텍처별 lib 경로)를 순회하며 Boost의 include/lib 디렉터리를 자동 탐색 |
| `CustomBuild(build)` | `build_ext`를 먼저 실행하도록 순서 조정, `../../src`가 없으면 `src/`로 복사(manylinux 휠 빌드 호환) |
| `CustomInstall(install)` | 설치 시에도 동일하게 `build_ext` 우선 실행 + 설치 후 임시 복사한 `src` 정리 |
| `CustomSdist(sdist)` | 소스 배포판(sdist)에 `vina/vina.i`(SWIG 인터페이스)를 추가로 포함 |
| `CustomBuildExt(build_ext)` | 핵심 커스텀 로직: Boost 경로를 `include_dirs`/`library_dirs`에 추가, SWIG 옵션(`-c++ -small -naturalvar -fastdispatch -shadow -py3`) 설정, 컴파일러를 `g++`로 강제 지정, macOS에서 `-lboost_thread` → `-lboost_thread-mt` 치환 및 `@rpath` 설정, `-std=c++14` 등 컴파일 옵션 추가 |
| `obextension = Extension('vina._vina_wrapper', sources=[...])` | 컴파일 대상 소스 목록: `src/lib/random.cpp`, `utils.cpp`, `vina.cpp`, `quaternion.cpp`, `monte_carlo.cpp`, `non_cache.cpp`, `mutate.cpp`, `szv_grid.cpp`, `quasi_newton.cpp`, `parallel_progress.cpp`, `model.cpp`, `coords.cpp`, `ad4cache.cpp`, `grid.cpp`, `parallel_mc.cpp`, `conf_independent.cpp`, `parse_pdbqt.cpp`, `cache.cpp`, 그리고 `vina/autodock_vina.i`(SWIG 인터페이스). Boost 라이브러리(`boost_thread`, `boost_serialization`, `boost_filesystem`, `boost_program_options`)를 링크 |
| `setup(...)` | 패키지 메타데이터(`name='vina'`, 저자, 라이선스 `Apache-2.0`, `python_requires='>=3.5'`, `install_requires=['numpy>=1.18', 'setuptools>=50.3', 'wheel', 'packaging']`), `packages=['vina']`, `ext_modules=[obextension]` 등록 |

## 동작 방식
`python setup.py build`/`install`/`sdist` 실행 시: (1) `CustomBuild`/`CustomInstall`이 소스 디렉터리(`../../src`, 즉 저장소 루트의 `src/`)가 현재 위치에 없으면 로컬 `src/`로 복사해 SWIG/컴파일러가 참조할 수 있게 한다. (2) `CustomBuildExt.finalize_options()`가 `locate_boost()`로 Boost를 찾아 include/library 경로를 등록하고, 못 찾으면 예외를 던진다. (3) `build_extensions()`에서 컴파일러를 `g++`로 바꾸고 플랫폼별(macOS `-lboost_thread-mt`, `@rpath`) 옵션과 `-std=c++14` 등을 추가한다. (4) `swig_sources()`가 `vina/autodock_vina.i`를 SWIG로 변환해 `_vina_wrapper` C 확장 소스와 `vina_wrapper.py`를 생성하고, 실패 시 Boost 경로를 수동 지정하라는 안내 메시지를 출력한다. (5) 최종적으로 `src/lib`의 C++ 소스들과 SWIG 생성 소스를 함께 컴파일해 `vina._vina_wrapper` 확장 모듈을 만든다. 이 모듈이 바로 `vina.py`가 `from .vina_wrapper import Vina as _Vina`로 가져오는 대상이다.

`build/python` 디렉터리 자체가 이미 `src`를 build 시점에 복사해 두는 구조(즉 이 저장소의 `build/python`은 빌드 산출물을 담는 스테이징 디렉터리)이며, 저장소 루트의 `setup.py`(별도 파일, 이 문서의 대상 아님)가 이 로직을 감싸서 최상위에서도 빌드가 가능하도록 되어 있을 가능성이 있다 — 정확한 상위 빌드 오케스트레이션은 추가 확인 필요.

## 의존성
- **참조/사용하는 주요 파일**: `vina/autodock_vina.i`(SWIG 진입점, [[Python-swig-autodock_vina]]), `vina/vina.i`(간접적으로, SWIG의 `-I` 경로를 통해), `src/lib/*.cpp`(Vina C++ 라이브러리 소스, 특히 `vina.cpp` — [[Lib-vina-cpp]]), `vina/__init__.py`(버전 폴백 소스, [[Python-init]]), `README.md`(`long_description`).
- **이 파일을 사용하는 다른 파일**(grep 결과): `.github/workflows/pypi-build.yml`(CI에서 이 `setup.py`를 호출해 PyPI 배포용 wheel/sdist 빌드).

## 참고
- 생성되는 확장 모듈을 감싸는 Python 클래스는 [[Python-vina]] 참고.
- SWIG 인터페이스 구조는 [[Python-swig-vina]], [[Python-swig-autodock_vina]] 참고.
- Boost 자동 탐색 로직이나 상위 디렉터리의 `setup.py`(저장소 루트)와의 관계 등 빌드 시스템 전체 구조는 이 파일만으로는 완전히 파악되지 않으며, 정확한 동작은 추가 확인이 필요하다.
