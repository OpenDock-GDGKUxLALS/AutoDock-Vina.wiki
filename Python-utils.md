# `build/python/vina/utils.py`

## 개요
Python `vina` 패키지 내부에서 쓰이는 작은 유틸리티 함수 모음이다. 현재는 파일 쓰기 가능 여부를 확인하는 함수 하나만 존재하며, `vina.py`의 각 출력(write) 메서드가 실제 파일 쓰기를 시도하기 전에 사전 검증을 수행하는 데 사용된다.

## 주요 구성요소

| 함수 | 시그니처 | 역할 |
|---|---|---|
| `check_file_writable(fnm)` | `(fnm: str) -> bool` | 주어진 경로에 파일을 쓸 수 있는지 확인. 경로가 이미 존재하고 파일이면 `os.access(fnm, os.W_OK)`로 쓰기 권한 확인, 디렉터리면 `False`. 경로가 존재하지 않으면 부모 디렉터리(없으면 현재 디렉터리 `.`)의 쓰기 권한을 확인 |

## 동작 방식
`os.path.exists()`로 경로 존재 여부를 먼저 분기한다.
- 존재하고 파일이면(심볼릭 링크로 실제 파일을 가리키는 경우 포함) `os.access(..., os.W_OK)`로 판단.
- 존재하지만 디렉터리이면 파일로 쓸 수 없으므로 `False`.
- 존재하지 않으면 생성 가능 여부를 판단하기 위해 부모 디렉터리(`os.path.dirname`)의 쓰기 권한을 확인하며, 부모 경로가 빈 문자열이면(상대 경로의 파일명만 주어진 경우) 현재 디렉터리(`.`)를 사용한다.

코드 상단 주석에 명시된 대로 이 구현은 외부 블로그(novixys.com)의 레시피를 참고한 것이다.

## 의존성
- **import하는 주요 파일**: `os` (표준 라이브러리) 외에는 없음.
- **이 파일을 사용하는 다른 파일**(grep 결과): `build/python/vina/vina.py`가 `from . import utils`로 임포트하며, `write_pose()`와 `write_poses()` 메서드에서 `utils.check_file_writable(pdbqt_filename)`을 출력 전 사전 검증으로 호출한다.

## 참고
- 호출부(사용 맥락)는 [[Python-vina]] 참고.
