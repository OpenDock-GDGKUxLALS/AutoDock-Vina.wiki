# `src/lib/utils.h`

## 개요
`utils.h`는 파일 경로 처리, 출력 파일명 생성, 진행 상황 콘솔 출력 등 도킹 알고리즘과 직접 관련 없는 범용 유틸리티 함수들을 선언하는 헤더다. 최적화 엔진(BFGS/몬테카를로) 자체의 계산 로직에는 관여하지 않지만, Vina 실행 파일이 입력 리간드 파일을 읽고 도킹 결과(예: 몬테카를로가 만든 `output_container`)를 파일로 저장할 때 필요한 이름 규칙과 경로 처리를 제공한다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `separator` | `inline char separator()` | OS별 경로 구분자(`\\` 또는 `/`) 반환 |
| `make_path` | `path make_path(const std::string& str)` | 문자열을 `boost::filesystem::path`(`path` 타입, `file.h`에서 typedef 추정)로 변환 |
| `doing` | `void doing(const std::string& str, int verbosity, int level=0)` | verbosity가 level보다 높으면 "str ... " 형태로 진행 메시지 출력(줄바꿈 없이 flush) |
| `done` | `void done(int verbosity, int level=0)` | verbosity가 level보다 높으면 "done.\n" 출력 |
| `default_output` (4종 오버로드) | `std::string default_output(const std::string& input_name)` 등 | 입력 파일명으로부터 기본 출력 파일명(`_out.pdbqt`, `_instanceN_out.pdbqt` 등) 생성, 디렉터리 경로 결합 버전 포함 |
| `is_directory` | `bool is_directory(const std::string& directory_pathname)` | 주어진 경로가 디렉터리인지 확인(`stat` 기반) |
| `get_filename` | `std::string get_filename(const std::string& s)` | 전체 경로에서 파일명만 추출(구분자 기준 마지막 세그먼트) |
| `get_file_contents` | `std::string get_file_contents(const std::string& filename)` | 파일 전체 내용을 문자열로 읽어 반환 |

## 동작 방식
대부분 표준 C 라이브러리(`<sys/stat.h>`)와 문자열 처리로 구현된 소규모 헬퍼 함수 모음이며, 서로 조합되어 사용된다(예: `default_output(input_name, directory_pathname)`은 내부에서 `default_output(input_name)`과 `separator()`를 조합). 최적화 알고리즘 로직과는 독립적이지만, Vina 실행 파이프라인에서 "입력 파일 읽기 → 도킹(몬테카를로+BFGS) → 결과 파일 쓰기"의 앞뒤 단계를 지원한다.

## 의존성
- include: `<string>`, `<sys/types.h>`, `<sys/stat.h>`, `file.h`(`path`, `ifile`, `file_error` 등 제공 추정).
- 사용하는 파일: `grep -rn "utils.h"` 결과 `src/lib/utils.cpp`(자기 구현), `src/lib/vina.h`, `src/lib/parse_pdbqt.cpp`, `src/main/main.cpp`에서 include된다.

## 참고
- [[Lib-utils-cpp]] — 구현부.
- 이 파일은 BFGS/몬테카를로 최적화 엔진과 직접적인 함수 호출 관계는 없으며, Vina 실행 파일 수준(입출력)에서만 관여한다.
