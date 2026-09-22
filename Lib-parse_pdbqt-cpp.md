# `src/lib/parse_pdbqt.cpp`

## 개요

이 파일은 [[Lib-parse_pdbqt-h]]가 선언한 PDBQT 파싱 진입점(`parse_receptor_pdbqt`, `parse_ligand_pdbqt_from_file`, `parse_ligand_pdbqt_from_string`)의 실제 구현이며, AutoDock Vina 라이브러리에서 가장 복잡한 파일 중 하나다. PDBQT 텍스트(ROOT/BRANCH/ENDBRANCH/TORSDOF 등의 키워드로 표현된 원자-결합 트리)를 한 줄씩 읽어 임시 트리 자료구조(`parsing_struct`)로 조립한 뒤, 이를 다시 Vina의 런타임 트리 구조([[Lib-tree-h]]의 `flexible_body`/`main_branch`)로 변환하고, 최종적으로 [[Lib-model-h]]의 `model` 객체를 완성한다.

## 주요 구성요소

| 이름 | 설명 |
|---|---|
| `parsed_atom` (`atom` 상속) | 파싱 직후의 원자. PDBQT 상의 원자 번호(`unsigned number`)를 추가로 가짐 |
| `parse_pdbqt_atom_string(const std::string&)` | `ATOM`/`HETATM` 한 줄을 파싱해 `parsed_atom` 생성. 원자번호(7~11열), 좌표(31~54열), 전하(69~76열, 비어있으면 0), 원자 타입명(78~79열)을 각각 [[Lib-convert_substring-h]]로 추출. `string_to_ad_type()`으로 타입 변환, 비-AD4 금속이면 `XS_TYPE_Met_D` 지정, 유효하지 않은 타입이면 [[Lib-parse_error-h]]의 `pdbqt_parse_error`를 던짐 |
| `movable_atom` (`atom` 상속) | 가변 원자에 프레임 원점 기준 상대좌표(`relative_coords`) 추가 |
| `rigid` | 강체(고정) 수용체 원자 목록(`atomv atoms`) |
| `non_rigid_parsed` | 파싱 중간 산출물. 리간드 목록, 유연 잔기 목록, 가변/고정 원자 배열, 그리고 원자쌍 간 결합성(mobility)을 나타내는 세 개의 행렬(`atoms_atoms_bonds`, `atoms_inflex_bonds`, `inflex_inflex_bonds`)을 보관. `mobility_matrix()`로 이들을 합쳐 하나의 `distance_type_matrix` 생성 |
| `parsing_struct` / `parsing_struct::node_t<T>` | ROOT/BRANCH 트리를 그대로 반영한 재귀 트리. 각 노드는 원자(`parsed_atom a`)와 하위 브랜치들(`std::vector<T> ps`)을 가지며, `immobile_atom`(부모와 연결되는 고정점 원자 인덱스)을 기록 |
| `parse_pdbqt_rigid(path, rigid&)` | 고정 수용체 파일을 줄 단위로 읽어 `ATOM`/`HETATM`만 수집 |
| `parse_pdbqt_root_aux`, `parse_pdbqt_root`, `parse_pdbqt_branch`, `parse_pdbqt_branch_aux` | ROOT/BRANCH/ENDBRANCH 키워드를 재귀적으로 처리해 `parsing_struct` 트리를 구성 |
| `parse_pdbqt_aux(istream&, parsing_struct&, context&, torsdof, residue)` | ROOT를 먼저 파싱한 뒤 BRANCH/TORSDOF/END_RES 등을 반복 처리하는 공통 루프. 리간드는 `TORSDOF` 필수, 잔기는 `END_RES`로 종료 |
| `postprocess_branch<B>(...)` | `parsing_struct` 트리를 실제 [[Lib-tree-h]] 트리(`branch`, `segment` 등)로 변환. 원자 인덱스를 `non_rigid_parsed`에 삽입하고, 결합성 행렬(mobility matrix)에 고정/회전축 관계를 기록 |
| `postprocess_ligand`, `postprocess_residue` | 각각 리간드/유연 잔기 최상위 트리(`ligand`=`flexible_body`, `residue`=`main_branch`)를 조립 |
| `add_bonds`, `set_rotor`, `nr_update_matrixes` | 이동성 행렬에 고정(`DISTANCE_FIXED`)/회전(`DISTANCE_ROTOR`) 관계를 채우는 헬퍼 |
| `parse_pdbqt_ligand(istream 또는 path, non_rigid_parsed&, context&)` | 리간드 전체 파싱 진입점(두 오버로드: 스트림/파일) |
| `parse_pdbqt_flex(path, non_rigid_parsed&, context&)` | `BEGIN_RES`/`END_RES`로 구분된 여러 유연 잔기를 순회 파싱 |
| `pdbqt_initializer` | 파싱된 중간 데이터를 최종 `model m`으로 옮기는 클래스. `initialize_from_rigid()`(그리드 원자 설정), `initialize_from_nrp()`(가변 원자, 리간드/잔기 트리, 좌표 설정), `initialize(mobility)`(`model::initialize()` 호출 — 결합 판정/타입 할당/상호작용쌍 계산) |
| `parse_ligand_pdbqt_from_file/from_string`, `parse_receptor_pdbqt` | [[Lib-parse_pdbqt-h]]에 선언된 공개 진입점의 실제 구현 |

## 동작 방식

전체 흐름은 3단계다.

1. **텍스트 → `parsing_struct` 트리**: `parse_pdbqt_root`/`parse_pdbqt_branch`가 ROOT/BRANCH/ENDBRANCH 키워드를 재귀적으로 따라가며, 원본 PDBQT 줄들을 그대로 보존하는 `context`(줄 문자열 + 좌표 슬롯 인덱스의 쌍 목록)와, 트리 형태의 `parsing_struct`를 동시에 만든다. `context`는 나중에 결과를 다시 PDBQT로 출력할 때 좌표만 갱신해 원본 서식을 재현하는 데 쓰인다.
2. **`parsing_struct` → `non_rigid_parsed`**: `postprocess_branch`가 재귀적으로 트리를 내려가며 각 원자를 `non_rigid_parsed::atoms`(가변) 또는 `inflex`(고정 유연잔기 원자)에 삽입하고, `add_bonds`/`set_rotor`로 회전축 기반 이동성 행렬을 채운다. 매 BRANCH가 하나의 `segment`(회전 가능한 결합)가 된다.
3. **`non_rigid_parsed` → `model`**: `pdbqt_initializer::initialize_from_nrp()`가 가변/고정 원자를 `model::atoms`로 옮기고, 마지막으로 `model::initialize(mobility)`([[Lib-model-cpp]])를 호출해 실제 화학 결합(`assign_bonds`), 원자 타입(`assign_types`), 상호작용쌍(`initialize_pairs`)을 계산한다.

수용체(`parse_receptor_pdbqt`)는 리간드와 달리 고정(`rigid`) 부분과 유연(`flex`) 부분을 별도 파일로 받을 수 있으며, 유연 부분이 없으면 빈 `distance_type_matrix`로 초기화한다.

## 의존성

- `model.h`: 파싱 결과를 담을 `model`, `ligand`, `residue` 등 핵심 타입을 위해 include.
- `atom_constants.h`: `string_to_ad_type()`, `is_non_ad_metal_name()`으로 원자 타입 문자열을 해석하기 위해 include.
- `file.h`: `ifile`로 PDBQT 파일을 여는 데 사용.
- `convert_substring.h`: 고정폭 컬럼 파싱(`checked_convert_substring`, `substring_is_blank`)에 사용.
- `parse_pdbqt.h`, `parse_error.h`: 각각 자신의 선언 확인, 파싱 오류 예외(`pdbqt_parse_error`) 정의.
- `utils.h`: `make_path()` 등 유틸리티 함수 사용(정확한 시그니처는 추가 확인 필요).
- 이 파일을 include하는 다른 파일은 없음(구현 전용 `.cpp`).

## 참고

- [[Lib-parse_pdbqt-h]]: 이 구현의 공개 인터페이스.
- [[Lib-model-h]] / [[Lib-model-cpp]]: 파싱 결과가 최종적으로 채워지는 대상이자, `model::initialize()`가 호출되는 곳.
- [[Lib-tree-h]]: `postprocess_branch`가 생성하는 `segment`/`branch`/`flexible_body`/`main_branch` 트리 구조의 정의처.
- [[Lib-atom_constants-h]]: 원자 타입 문자열 해석에 사용하는 상수/함수의 원천.
- [[Lib-convert_substring-h]], [[Lib-parse_error-h]], [[Lib-file-h]]: 각각 컬럼 파싱, 오류 표현, 파일 입출력을 지원.
