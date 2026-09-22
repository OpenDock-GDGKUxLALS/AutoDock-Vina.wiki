# `build/python/vina/__init__.py`

## 개요
Python `vina` 패키지의 초기화 모듈이다. 패키지 버전(`__version__`)을 정의하고, 패키지의 공개 API를 `vina` 모듈(`vina.py`)의 `Vina` 클래스 하나로 노출한다. 사용자가 `import vina` 또는 `from vina import Vina`로 패키지를 사용할 수 있게 하는 최상위 진입점이다.

## 주요 구성요소

| 구성요소 | 내용 |
|---|---|
| `__version__` | `"1.2.7"` — 패키지 버전 문자열 (참고: `setup.py`의 `find_version()`은 `version.py`, `git describe`, 이 파일의 `__version__` 순으로 실제 배포 버전을 결정하며, 이 값은 최후의 폴백으로 쓰인다) |
| `from .vina import Vina` | 같은 패키지 내 `vina.py`에 정의된 `Vina` 클래스를 패키지 최상위로 재노출(re-export) |
| `__all__` | `["Vina"]` — `from vina import *` 시 노출되는 이름을 `Vina`로 한정 |

## 동작 방식
파일 내용이 짧고 로직이 없으며, 단순히 하위 모듈(`vina.py`)에서 `Vina` 클래스를 임포트해 패키지 네임스페이스로 끌어올리는 역할만 한다. 이렇게 함으로써 사용자는 `vina.vina.Vina`가 아니라 `vina.Vina`처럼 바로 클래스에 접근할 수 있다.

## 의존성
- **import하는 주요 파일**: `.vina`(같은 디렉터리의 `vina.py`, [[Python-vina]] 문서 참고). `vina.py`는 다시 SWIG로 생성된 `vina_wrapper` 확장 모듈을 감싼다.
- **이 파일을 사용/참조하는 다른 파일**(grep 결과): `build/python/README.md`(패키지 사용 예시에서 `from vina import Vina` 언급). `setup.py`는 `packages=['vina']`로 이 패키지 디렉터리 전체(즉 `__init__.py` 포함)를 배포 대상에 포함시킨다.

## 참고
- 실제 `Vina` 클래스 구현은 [[Python-vina]] 참고.
- 패키지 빌드 설정은 [[Python-setup]] 참고.
