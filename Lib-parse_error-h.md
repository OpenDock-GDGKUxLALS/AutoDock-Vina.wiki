# `src/lib/parse_error.h`

## 개요

AutoDock Vina는 수용체/리간드 구조를 PDBQT 텍스트 형식으로 입력받는데, 이 파일 형식은 컬럼 위치가 엄격히 정해져 있어 형식 오류가 발생하기 쉽다. `parse_error.h`는 PDBQT 파싱 중 발생하는 오류를 표준 예외 계층(`std::exception`)에 맞춰 표현하는 `pdbqt_parse_error` 클래스를 정의한다. 이를 통해 파싱 실패 시 어떤 줄에서 무엇이 잘못되었는지를 사용자에게 전달할 수 있다.

## 주요 구성요소

| 이름 | 종류 | 설명 |
|---|---|---|
| `pdbqt_parse_error` | class (`std::exception` 상속) | PDBQT 파싱 오류 예외. `explicit pdbqt_parse_error(const std::string& message)`: 메시지만으로 생성. `explicit pdbqt_parse_error(const std::string& message, const std::string& pdbqt_line)`: 메시지에 더해 문제가 된 원본 줄(`pdbqt_line`)도 포함. `virtual const char* what() const throw()`: 예외 메시지를 반환(오버라이드) |

## 동작 방식

두 생성자 모두 내부적으로 `m_message`라는 `const std::string` 멤버에 `"\n\nPDBQT parsing error: " + message [+ " > " + pdbqt_line] + "\n"` 형태의 완성된 오류 문자열을 미리 만들어 저장한다. `what()`은 이 문자열의 `c_str()`을 그대로 반환한다. `parse_pdbqt.cpp`의 모든 파싱 함수는 형식이 어긋난 줄을 만나면 이 예외를 던지며, 상위 호출부(`vina.cpp`, `main.cpp` 등)에서 `catch`하여 오류 메시지를 출력하고 종료하는 방식으로 사용된다.

## 의존성

- `common.h`: `std::string` 등 기본 타입/헤더 포함을 위해 include.
- 이 파일을 include하는 파일: `src/split/split.cpp`, `src/lib/parse_pdbqt.cpp`, `src/main/main.cpp`.

## 참고

- [[Lib-parse_pdbqt-cpp]]: 이 예외를 실제로 던지는 파싱 로직 전체가 위치한 곳.
