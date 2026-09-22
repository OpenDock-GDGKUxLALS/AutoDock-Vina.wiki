# `build/python/vina/vina.i`

## 개요
`Vina` 클래스 자체를 SWIG에 노출시키는 인터페이스 파일이다. 내용은 단 3줄로 매우 단순하지만, `autodock_vina.i`가 정의한 예외 처리·STL 템플릿 설정이 모두 갖춰진 뒤 마지막에 include되어, 실제로 Python에서 사용 가능한 `Vina` 클래스와 그 메서드 시그니처를 결정하는 핵심 역할을 한다.

## 주요 구성요소

| 블록 | 역할 |
|---|---|
| `%{ #include "vina.h" %}` | 생성된 C++ 래퍼 코드가 실제로 `vina.h`를 include하도록 지시(컴파일 타임에 `Vina` 클래스 정의를 가져옴) |
| `%include "vina.h"` | SWIG가 `vina.h`를 파싱해, 그 안에 선언된 `Vina` 클래스의 모든 public 멤버(생성자, `set_receptor`, `set_ligand_from_string/file`, `set_vina_weights`, `set_vinardo_weights`, `set_ad4_weights`, `grid_dimensions_from_ligand`, `compute_vina_maps`, `load_maps`, `randomize`, `score`, `optimize`, `global_search`, `get_poses`, `get_poses_coordinates`, `get_poses_energies`, `write_pose`, `write_poses`, `write_maps`, `show_score`, `cite`, `seed`)과 `vina_runtime_error` 클래스를 그대로 Python 바인딩으로 생성 |

## 동작 방식
SWIG는 `%include "vina.h"`를 만나면 C++ 헤더를 파싱해 각 public 메서드에 대응하는 Python 래퍼 함수를 자동 생성한다. 이 때 앞서(`autodock_vina.i`에서) 등록된 STL 템플릿(`DoubleVector`, `DoubleVectorVector`, `StringVector` 등)과 예외 변환 규칙이 적용되므로, 예를 들어 C++의 `std::vector<double> score()`는 Python에서 리스트류 객체를 반환하는 `score()` 메서드가 되고, `vina_runtime_error`를 던지는 메서드는 Python에서 `RuntimeError`를 발생시킨다. 이 파일 자체는 별도의 예외/타입 매핑 규칙을 추가하지 않으며, 순수하게 `vina.h`의 선언을 그대로 전달하는 역할만 한다(SWIG의 "shadow class" 생성 방식이 적용되어, `setup.py`의 `-shadow` SWIG 옵션에 따라 Python 쪽에 진짜 클래스처럼 보이는 프록시가 생성된다).

## 의존성
- **include하는 주요 파일**: `vina.h`(C++ `Vina` 클래스 선언 원본, [[Lib-vina-h]] 참고) — 이것이 유일한 의존 대상이다.
- **이 파일을 사용하는 다른 파일**(grep 결과): `build/python/vina/autodock_vina.i`가 최하단에서 `%include "vina.i"`로 이 파일을 포함, `build/python/setup.py`가 SWIG 컴파일 시 `-I` 경로 등을 통해 간접 참조, `build/python/README.md`가 SWIG 인터페이스 파일 목록에서 언급, `build/python/vina/__init__.py` 주변 빌드 스크립트(`CustomSdist`)가 소스 배포판(sdist)에 `vina.i`를 포함시키는 로직을 갖고 있다.

## 참고
- 상위 모듈 정의 및 예외/템플릿 설정은 [[Python-swig-autodock_vina]] 참고.
- 원본 C++ 클래스 선언은 [[Lib-vina-h]], 구현은 [[Lib-vina-cpp]] 참고.
- 최종적으로 이 바인딩을 감싸는 Python 고수준 API는 [[Python-vina]] 참고.
