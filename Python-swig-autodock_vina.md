# `build/python/vina/autodock_vina.i`

## 개요
Python `vina_wrapper` 확장 모듈을 생성하기 위한 최상위 SWIG(Simplified Wrapper and Interface Generator) 인터페이스 파일이다. SWIG 모듈을 정의하고, C++ Vina 소스 트리의 모든 헤더를 SWIG 전처리 대상으로 포함시키며, C++ 예외를 Python 예외로 매핑하고, 표준 C++ 컨테이너(`std::vector` 등)에 대한 SWIG 템플릿을 등록한다. 마지막에 `%include "vina.i"`로 실제 `Vina` 클래스 바인딩을 가져온다.

## 주요 구성요소

| 지시자/블록 | 역할 |
|---|---|
| `%define DOCSTRING ... %enddef` | 생성된 파이썬 모듈의 docstring(인용 문구) 정의 |
| `%module(docstring=DOCSTRING, package="vina") vina_wrapper` | SWIG 모듈 이름을 `vina_wrapper`로 지정, 패키지는 `vina` |
| `%begin { ... }` | 생성된 C 래퍼 코드 최상단에 삽입될 코드 (`SWIG_PYTHON_2_UNICODE` 매크로 정의) |
| `%{ ... %}` (헤더 include 블록) | 실제 C++ 컴파일 시 포함될 헤더 목록 — `ad4cache.h`, `array3d.h`, `atom.h`, `bfgs.h`, `cache.h`, `common.h`, `conf.h`, `grid.h`, `model.h`, `monte_carlo.h`, `non_cache.h`, `parallel_mc.h`, `parse_pdbqt.h`, `precalculate.h`, `quasi_newton.h`, `scoring_function.h`, `vina.h` 등 Vina 라이브러리 전체 헤더 |
| `%include "exception.i"` + `%exception { ... }` | C++ 예외를 Python 예외로 변환: `pdbqt_parse_error` → `SWIG_TypeError`(`TypeError`), `vina_runtime_error` → `SWIG_RuntimeError`(`RuntimeError`) |
| `%pythonbegin`/`%pythoncode` (Linux 전용) | Open Babel 등 플러그인 로딩 호환을 위해 `sys.setdlopenflags(... | ctypes.RTLD_GLOBAL)`을 모듈 임포트 시점에 적용 후 원복 |
| `%include "std_array.i"`, `"std_list.i"`, `"std_map.i"`, `"std_vector.i"`, `"std_string.i"` | 표준 C++ 컨테이너 지원 |
| `namespace std { %template(...) }` | `IntVector`(`vector<int>`), `DoubleVector`(`vector<double>`), `DoubleVectorVector`(`vector<vector<double>>`), `StringVector`(`vector<string>`), `ConstCharVector`(`vector<const char*>`) 템플릿 인스턴스화 — Python에서 이 C++ 컨테이너들을 리스트처럼 다룰 수 있게 함 |
| `%include "vina.i"` | 실제 `Vina` 클래스 인터페이스를 포함 ([[Python-swig-vina]] 참고) |

## 동작 방식
SWIG는 이 파일을 파싱해 `_vina_wrapper`라는 C 확장 모듈 소스(`.cxx`)와 파이썬 쪽 래퍼 모듈(`vina_wrapper.py`)을 자동 생성한다. 흐름은: (1) 헤더 include 블록이 C++ 컴파일 시 실제 심볼 정의를 제공, (2) `%exception` 블록이 모든 래핑된 함수 호출을 try/catch로 감싸 C++ 예외를 Python 예외로 변환, (3) STL 템플릿 선언들이 `vina.h`의 `std::vector<double>` 등의 반환/인자 타입을 Python list/tuple과 자동 변환 가능하게 만든다. 실제로 Python에 노출되는 클래스/메서드 목록은 이 파일이 아니라 마지막에 include하는 `vina.i`(→ `vina.h`)에서 결정된다. `numpy.i` 관련 include는 주석 처리되어 있어 현재는 사용되지 않는다(정확한 사용 여부는 추가 확인 필요).

## 의존성
- **include하는 주요 파일**: Vina C++ 라이브러리의 거의 모든 헤더(`ad4cache.h`, `cache.h`, `model.h`, `parse_pdbqt.h`, `scoring_function.h`, `vina.h` 등, 위 표 참고), SWIG 표준 라이브러리 `.i` 파일들(`exception.i`, `std_*.i`), 그리고 `vina.i`.
- **이 파일을 사용하는 다른 파일**(grep 결과): `build/python/setup.py`가 `Extension('vina._vina_wrapper', sources=[..., autodock_swig_interface])`로 이 파일을 SWIG 컴파일 대상 소스에 포함시킨다(`autodock_swig_interface` 변수가 `vina/autodock_vina.i` 경로를 가리킴).

## 참고
- `Vina` 클래스 자체의 바인딩은 [[Python-swig-vina]] 참고.
- 빌드 과정(SWIG 옵션, Boost 탐색 등)은 [[Python-setup]] 참고.
- 생성된 파이썬 래퍼를 다시 감싸는 고수준 클래스는 [[Python-vina]] 참고.
