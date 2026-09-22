# `src/lib/file.h`

## 개요

AutoDock Vina는 수용체/리간드 PDBQT 파일을 읽고, 결과 도킹 자세를 다시 PDBQT로 써야 한다. `file.h`는 이러한 파일 입출력을 위해 `boost::filesystem`의 파일 스트림을 감싼 얇은 래퍼 클래스(`ifile`, `ofile`)와 파일 오류를 나타내는 예외 타입(`file_error`)을 정의한다. 파일을 열 때 실패하면 바로 예외를 던지도록 하여, 이후 코드에서 매번 스트림 상태를 확인하지 않아도 되게 한다.

## 주요 구성요소

| 이름 | 종류 | 설명 |
|---|---|---|
| `file_error` | struct | 파일 오류 예외. `path name`(파일 경로)과 `bool in`(입력 파일이었는지 여부)을 보관 |
| `ifile` | struct (`boost::filesystem::ifstream` 상속) | 입력 파일 스트림. 생성자에서 파일 열기에 실패하면 `file_error(name, true)`를 던짐. 경로만 받는 생성자와, 오픈 모드(`std::ios_base::openmode`)까지 받는 생성자 두 종류 제공 |
| `ofile` | struct (`boost::filesystem::ofstream` 상속) | 출력 파일 스트림. 실패 시 `file_error(name, false)`를 던짐. `ifile`과 동일하게 생성자 두 종류 |

## 동작 방식

`ifile`/`ofile`은 C++ 표준 스트림 클래스를 상속해 "생성 시점 검증"만 추가한 패턴이다. 생성자 본문에서 `if(!(*this))`로 스트림 상태를 확인하고, 실패 시 즉시 `file_error`를 던진다. 주석에도 명시되어 있듯 가상 소멸자가 없으므로 `ifstream*`/`ofstream*` 포인터로 다형적으로 소멸시키면 안 된다는 제약이 있다. 이 예외는 `parse_pdbqt.cpp`, `main.cpp` 등에서 잡아(catch) 사용자에게 적절한 오류 메시지를 출력하는 데 쓰인다.

## 의존성

- `common.h`: `path`(=`boost::filesystem::path`) 타입 등을 위해 include.
- `<boost/filesystem/fstream.hpp>`: `ifstream`/`ofstream` 기반 클래스 제공.
- 이 파일을 include하는 파일: `src/split/split.cpp`, `src/lib/utils.h`, `src/lib/vina.h`, `src/lib/parse_pdbqt.cpp`, `src/lib/grid.h`, `src/lib/cache.h`, `src/lib/model.cpp`, `src/lib/model.h`, `src/lib/ad4cache.h`.

## 참고

- [[Lib-parse_pdbqt-cpp]]: `ifile`로 PDBQT 파일을 열어 파싱.
- [[Lib-model-h]]: `write_structure()`, `write_model()` 등에서 `ofile`을 사용해 결과를 기록.
