# `src/lib/convert_substring.h`

## 개요

PDB/PDBQT 파일 형식은 각 필드가 줄(line) 안에서 고정된 컬럼 위치를 차지하는 "고정폭(fixed-width)" 텍스트 형식이다. 예를 들어 원자 좌표는 특정 컬럼 구간(예: 31~38번째 문자)에 위치한다. `convert_substring.h`는 이러한 1-based 컬럼 구간 문자열을 숫자 등 원하는 타입으로 변환하는 범용 템플릿 함수를 제공하며, AutoDock Vina의 PDBQT 파서가 각 줄을 해석하는 데 직접 사용하는 저수준 유틸리티다.

## 주요 구성요소

| 시그니처 | 설명 |
|---|---|
| `template<typename T> T convert_substring(const std::string& str, sz i, sz j)` | `str`의 `i`번째부터 `j`번째(1-based, inclusive)까지 부분 문자열을 앞쪽 공백을 건너뛴 뒤 `boost::lexical_cast<T>`로 변환. 범위가 잘못되었거나 변환에 실패하면 `bad_conversion` 예외를 던짐 |
| `bool substring_is_blank(const std::string& str, sz i, sz j)` | 지정 구간이 전부 공백 문자인지 확인 (예: 전하 필드가 비어있는지 검사할 때 사용) |
| `bad_conversion` | struct | 변환 실패를 나타내는 빈 예외 타입 |
| `template<> unsigned convert_substring<unsigned>(...)` | `unsigned` 타입에 대한 특수화. 먼저 `int`로 변환한 뒤 음수면 `bad_conversion`을 던지는 방식으로 처리(당시 `boost::lexical_cast<unsigned>`가 `"-123"` 같은 입력을 잘 처리하지 못했기 때문) |

## 동작 방식

`convert_substring`은 1-based 인덱스를 받아 내부적으로 0-based `substr()` 호출로 변환하며, 앞쪽 공백은 건너뛰지만 뒤쪽 공백은 `lexical_cast`가 처리하도록 남겨둔다(실제로는 `boost::lexical_cast`가 앞뒤 공백에 민감하므로, 안전을 위해 컬럼 값 파싱 시 앞쪽 공백만 제거). 모든 예외(파싱 실패, `lexical_cast` 실패 등)는 `bad_conversion`으로 통일되어, 호출부(`parse_pdbqt.cpp`)에서 이를 잡아 더 상세한 `pdbqt_parse_error`로 다시 포장한다.

## 의존성

- `common.h`: `sz` 타입 등 기본 정의를 위해 include.
- `<boost/lexical_cast.hpp>`: 실제 문자열→타입 변환에 사용.
- `<cctype>`: `isspace` 판정을 위해 include.
- 이 파일을 include하는 파일: `src/lib/parse_pdbqt.cpp`.

## 참고

- [[Lib-parse_pdbqt-cpp]]: `checked_convert_substring()` 등에서 이 파일의 `convert_substring`을 감싸 좀 더 친절한 오류 메시지(`pdbqt_parse_error`)를 만드는 실제 사용처.
- [[Lib-parse_error-h]]: 최종적으로 사용자에게 노출되는 파싱 오류 타입.
