# `src/split/split.cpp`

## 개요
`vina_split`이라는 별도의 커맨드라인 유틸리티(`vina`와는 독립된 실행 파일)의 소스로, 도킹 결과로 나온 멀티모델(multi-MODEL) PDBQT 파일을 개별 리간드/플렉시블 사이드체인 파일들로 분리하는 도구다. Vina의 `Vina` 클래스를 전혀 사용하지 않고, PDBQT 텍스트 포맷의 `MODEL`/`ENDMDL`/`BEGIN_RES`/`END_RES` 태그를 직접 파싱하는 독립적인 텍스트 처리 로직으로 구성되어 있다.

## 주요 구성요소

| 구성요소 | 역할 |
|---|---|
| `make_path()` | 문자열을 `boost::filesystem::path`로 변환 |
| `default_prefix(input_name, add)` | 입력 파일명에서 `.pdbqt` 확장자를 제거하고 접미사(`add`)를 붙여 기본 접두사 생성 |
| `struct model { strl ligand; strl flex; }` | 한 개의 MODEL 블록에 속하는 리간드 라인들과 플렉시블 사이드체인 라인들을 각각 문자열 리스트로 저장 |
| `parse_multimodel_pdbqt(input)` | 입력 PDBQT 파일을 한 줄씩 읽으며 `MODEL`/`ENDMDL`/`BEGIN_RES`/`END_RES` 태그 상태를 추적해 `models`(model의 리스트)로 분해. 태그 순서가 잘못되면 `pdbqt_parse_error` 예외 발생 |
| `write_pdbqt(lines, name)` | 문자열 리스트를 파일로 기록 |
| `write_multimodel_pdbqt(m, ligand_prefix, flex_prefix)` | 각 model에 대해 순번을 0-padding한 파일명(`prefix + 0001.pdbqt` 등)으로 리간드/플렉시블 파일을 각각 저장 |
| `main(int argc, char* argv[])` | `--input`, `--ligand`(리간드 파일 접두사), `--flex`(플렉시블 파일 접두사), `--help`, `--version` 옵션을 `boost::program_options`로 파싱한 뒤 파싱→쓰기 실행 |

## 동작 방식
1. 커맨드라인에서 `--input`(필수), 선택적으로 `--ligand`/`--flex` 접두사를 받는다. 접두사가 지정되지 않으면 `default_prefix()`로 입력 파일명 기반 접두사(`<input>_ligand_`, `<input>_flex_`)를 자동 생성한다.
2. `parse_multimodel_pdbqt(input_name)`으로 입력 파일을 순회 파싱한다. 파서는 상태 플래그(`parsing_model`, `parsing_ligand`)를 이용해 태그의 중첩/순서 오류(예: MODEL 안에 MODEL, ENDMDL 없이 종료 등)를 검출하고 `pdbqt_parse_error`를 던진다. `BEGIN_RES`~`END_RES` 구간은 플렉시블 사이드체인 라인으로, 그 외 MODEL 내부 라인은 리간드 라인으로 분류된다.
3. `write_multimodel_pdbqt()`가 파싱된 각 model을 순번이 매겨진 개별 PDBQT 파일로 저장한다. 리간드 라인이 없거나 플렉시블 라인이 없는 model은 해당 파일을 생성하지 않는다(`write_pdbqt`에서 `lines.size() > 0` 체크).
4. 예외는 `main.cpp`와 유사한 계층 구조(`file_error`, `boost::filesystem::filesystem_error`, `usage_error`, `pdbqt_parse_error`, `std::bad_alloc`, 일반 예외)로 처리된다.

## 의존성
- **include하는 주요 파일**: `file.h`(`path`, `ifile`/`ofile` 등 파일 입출력 헬퍼), `parse_error.h`(`pdbqt_parse_error` 예외), `boost/program_options.hpp`(CLI 파싱), `boost/filesystem.hpp`. `vina.h`/`Vina` 클래스는 사용하지 않는다 — 도킹 로직과 완전히 독립적인 순수 텍스트 분할 도구다.
- **이 파일을 사용하는 다른 파일**(grep 결과): `build/makefile_common`(`SPLITOBJ = split.o`로 `vina_split` 실행 파일 빌드), `build/windows/vina_split.vcxproj`, `build/windows/vina_split.vcxproj.filters`(Windows 빌드 프로젝트).

## 참고
- `main.cpp`([[Main-cpp]])가 생성하는 다중 포즈 PDBQT 출력을 후처리하는 보조 도구로 이해하면 된다.
- `vina.h`/`vina.cpp`의 `Vina` 클래스와는 전혀 링크되지 않으며, 별도의 실행 파일(`vina_split`)로 빌드된다.
