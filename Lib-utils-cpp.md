# `src/lib/utils.cpp`

## 개요
`utils.cpp`는 [[Lib-utils-h]]에 선언된 파일/경로 유틸리티 함수들의 구현이다. 도킹 알고리즘의 핵심 로직과는 무관하지만, Vina가 입력 PDBQT 파일을 찾고 출력 파일명을 결정하며 진행 메시지를 콘솔에 표시하는 데 쓰이는 지원 코드다.

## 주요 구성요소

| 이름 | 역할 |
|---|---|
| `separator` | `#ifdef _WIN32`로 `'\\'`, 그 외에는 `'/'` 반환 |
| `make_path` | `boost::filesystem::path p(str); return p;` |
| `doing` | verbosity 조건을 만족하면 `std::cout << str << " ... " << std::flush` |
| `done` | verbosity 조건을 만족하면 `std::cout << "done.\n" << std::flush` |
| `default_output(input_name)` | 입력 파일명이 `.pdbqt`로 끝나면 그 확장자를 제거하고 `_out.pdbqt`를 붙임 |
| `default_output(input_name, idx)` | 위와 동일하되 `_instance<idx>_out.pdbqt`를 붙임(다중 실행 인스턴스 구분용) |
| `default_output(input_name, directory_pathname)` / `(..., idx)` | 위 함수 결과 앞에 `directory_pathname + separator()`를 붙여 전체 경로 구성 |
| `is_directory` | POSIX `stat()`으로 `S_IFDIR` 비트 확인 |
| `get_filename` | `s.rfind(separator(), ...)`로 마지막 구분자 위치를 찾아 그 뒤 부분 문자열 반환(구분자 없으면 전체 문자열 반환) |
| `get_file_contents` | `ifile`([[Lib-utils-h]]의 `file.h` 기반)로 파일을 열고, `seekg`로 크기를 구해 `std::string`에 한 번에 읽어들인 뒤 반환. 열기 실패 시 `file_error` 예외 발생 |

## 동작 방식
각 함수는 독립적인 소규모 로직이며 서로 조합해서 쓰인다(`default_output`의 디렉터리 버전이 파일명 버전을 재사용, `get_file_contents`가 `make_path`를 사용). 특이한 점은 `separator()`가 헤더와 `.cpp` 양쪽에서 `inline`으로 선언되어 있는 점인데, 헤더에 이미 `inline char separator();`가 있고 `.cpp`에도 동일하게 `inline char separator() {...}`로 재정의되어 있다 — 표준 C++에서는 각 인라인 정의가 정의와 일치해야 하며 보통 헤더에만 두는 것이 일반적이나, 여기서는 `.cpp`에도 구현이 있어 사실상 이 `.cpp` 내부에서만 정의가 유효하게 쓰인다(다른 번역 단위에서 `separator()`를 호출하면 링크 오류 가능성이 있음 — 정확한 동작은 추가 확인 필요).

## 의존성
- include: `utils.h`(자기 선언, `file.h`를 통해 `path`, `ifile`, `file_error` 등도 간접 사용).
- 사용하는 파일: 이 `.cpp`는 컴파일 단위. `utils.h`의 함수들을 호출하는 곳은 `vina.h`/`vina.cpp`, `parse_pdbqt.cpp`, `main/main.cpp` 등 입출력을 다루는 상위 코드로 추정된다(직접적인 호출부 확인은 이번 문서화 범위 밖).

## 참고
- [[Lib-utils-h]] — 함수 선언 및 개요.
- BFGS/몬테카를로 최적화 엔진과는 직접적인 연관이 없는 순수 I/O 보조 유틸리티다.
