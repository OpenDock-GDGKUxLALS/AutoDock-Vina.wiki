# `src/lib/model.cpp`

## 개요

[[Lib-model-h]]에서 선언한 `model` 클래스의 실제 구현이다. 원자 간 화학 결합 추정, 원자 타입 할당, 상호작용쌍 계산, 두 모델 병합(`append`), 좌표 설정, 에너지/미분 평가, RMSD 계산, PDBQT 출력 등 AutoDock Vina 도킹 엔진의 핵심 로직 대부분이 이 파일에 있다.

## 주요 구성요소 (기능별)

### 모델 병합 — `model::append`
- `appender_info`: 병합 전 두 모델(`a`, `b`)의 원자 개수 스냅샷.
- `appender`: 병합 시 원자 인덱스를 새 배치로 변환하는 함수 객체. `is_a` 플래그로 어느 모델을 변환 중인지 전환하며, `atom_index`/`interacting_pair`/`ligand`/`residue`/`parsed_line`/`atom` 각각에 대한 `update()` 오버로드와, 벡터를 이어붙이며 인덱스를 갱신하는 `append()`/`coords_append()` 템플릿을 제공.
- `model::append(const model& m)`: `other_pairs`, `inter_pairs`, `glue_pairs`, `coords`, `minus_forces`, `ligands`, `flex`, `flex_context`, `grid_atoms`, `atoms`를 순서대로 병합한 뒤, 새로 추가된 원자 그룹과 기존 원자 그룹 사이의 상호작용쌍(주로 리간드-유연잔기)을 새로 계산해 추가한다. 유연 수용체 잔기를 별도 모델로 파싱한 뒤 메인 모델에 합치는 데 사용된다.

### 초기화 — `model::initialize` 계열
- `model::sz_to_atom_index(sz)`: 전역 인덱스를 grid/atoms 구분이 있는 `atom_index`로 변환.
- `model::distance_type_between(...)`: 두 `atom_index` 사이의 관계(`DISTANCE_FIXED/ROTOR/VARIABLE`)를 조회. 둘 다 grid면 고정, 하나만 grid면 movable 여부로 판정, 둘 다 atoms면 `mobility` 행렬 조회.
- `model::assign_bonds(mobility)`: 모든 원자를 공간적으로 버킷(`beads`, 반지름 15Å)에 나눈 뒤, 공유결합 반지름 합에 여유계수(1.1배)를 곱한 거리 이내이고 `DISTANCE_VARIABLE`이 아닌(즉 서로 움직이지 않는 관계인) 원자쌍을 후보로 모으고, 그 중 더 가까운 "중개 원자"가 없는 쌍만 실제 결합으로 확정(`atom_exists_between`)하여 `atom::bonds`를 채운다.
- `model::assign_types()`: 각 원자의 EL 타입(`assign_el()`)을 먼저 정한 뒤, AD 타입과 결합 관계(`bonded_to_HD`, `bonded_to_heteroatom`)를 바탕으로 XS 타입(`x`)을 결정한다. 예: 탄소는 헤테로원자에 결합했는지에 따라 `C_H`/`C_P` 구분, 질소/산소는 수소결합 공여체(`HD`에 결합)/수용체(`OA`/`NA`) 여부에 따라 `N_D/N_A/N_DA/N_P` 등으로 분기.
- `model::is_closure_clash`, `is_glue_pair`, `is_unmatched_closure_dummy`: 매크로사이클 closure를 표현하는 더미 원자(G0~G3/CG0~CG3) 관련 특수 페어링 규칙 판정.
- `model::initialize_pairs(mobility)`: 모든 원자쌍 중 `DISTANCE_VARIABLE`이고 1-4 이내(`bonded_to(i,3)`)가 아닌 쌍을 찾아, glue/리간드 내부(`ligands[i_lig].pairs`)/flex 내부(`other_pairs`)로 분류해 등록.
- `model::initialize(mobility)`: 위 세 단계(`assign_bonds` → `assign_types` → `initialize_pairs`)를 순서대로 호출하는 최상위 진입점. 파싱([[Lib-parse_pdbqt-cpp]]) 마지막 단계에서 호출된다.

### 조회/통계
- `num_internal_pairs`, `get_movable_atom_types`, `get_size`, `get_initial_conf`, `get_ligand_coords`, `get_heavy_atom_movable_coords`, `find_ligand`, `is_atom_in_ligand`, `is_movable_atom`, `center` 등 모델 상태를 조회하는 메서드들.

### 출력 — PDBQT 재구성
- `string_write_coord`, `coords_to_pdbqt_string`: 고정폭 PDBQT 좌표 컬럼(31~38, 39~46, 47~54열)을 새 좌표값으로 덮어써 원본 줄 서식을 유지.
- `model::write_context(...)`: `context`(원본 줄 + 좌표 슬롯) 순회하며 좌표가 있는 줄은 갱신된 좌표로, 없는 줄은 그대로 출력. 출력 전 `verify_bond_lengths()`로 결합 길이 일관성 검사.
- `model::write_model(sz, const std::string&)`: `MODEL .. ENDMDL` 블록으로 리간드+flex 구조를 문자열로 직렬화.

### 형태 설정과 에너지 평가
- `model::set(const conf& c)`: `ligands.set_conf(...)`, `flex.set_conf(...)`를 호출해 [[Lib-tree-h]] 트리 기반으로 모든 원자 좌표를 갱신.
- `model::gyration_radius(sz)`: 리간드의 회전반경(무게중심 대비 중원자 분산) 계산.
- `eval_interacting_pairs` / `eval_interacting_pairs_deriv` (전역 함수): 주어진 원자쌍 목록에 대해 컷오프 거리 이내인 쌍만 `precalculate_byatom`으로 에너지(및 힘)를 계산해 합산. `curl()`로 과도한 에너지를 완화(clash 시 발산 방지).
- `model::evalo/evali/eval_inter`: 각각 flex-flex, 리간드 내부, 리간드-flex/리간드-리간드 에너지 합산 (그리드 제외).
- `model::eval_deriv(p, ig, v, g)`: 그리드-리간드(`ig.eval_deriv`), 리간드 내부, 분자 간, flex 내부, glue 쌍을 모두 합산해 총 에너지를 구하고, `ligands.derivative()`/`flex.derivative()`로 각 자유도의 그래디언트 `g`를 채움 — BFGS 국소 최적화가 호출하는 핵심 함수.
- `model::eval_intramolecular(p, ig, v)`: 그리드-flex 상호작용을 포함한 "분자 내부" 에너지(리간드 내부 + flex-rigid + flex-flex)를 계산.

### RMSD, 검증, 디버그 출력
- `rmsd_lower_bound_asymmetric/rmsd_lower_bound/rmsd_upper_bound/rmsd_ligands_upper_bound`: 원소 종류가 같은 가장 가까운 원자를 찾는 방식(하한) 또는 인덱스 대응(상한)으로 두 모델 간 RMSD 계산.
- `verify_bond_lengths()`, `check_ligand_internal_pairs()`: 결합 길이/상호작용쌍 인덱스 범위에 대한 불변조건 검사(`VINA_CHECK`).
- `about()`, `show_pairs()`, `show_atoms()`, `show_forces()`, `print_stuff()`: 디버깅용 콘솔 출력 함수.
- `pairwise_clash_penalty(r, covalent_r)`, `clash_penalty_aux`, `clash_penalty()`: 매크로사이클 closure 등에서 원자가 지나치게 가까울 때 부과하는 쌍곡선 형태의 페널티 계산.

## 동작 방식

가장 중요한 두 흐름은 (1) **초기화 파이프라인**(`assign_bonds → assign_types → initialize_pairs`, 파싱 직후 1회 호출)과 (2) **평가/미분 파이프라인**(`eval_deriv`, 탐색 루프마다 반복 호출)이다. (1)은 좌표만 가지고 화학 결합을 역으로 추정해야 하므로 거리와 공유결합 반지름 비교에 의존하는 휴리스틱이며, 매크로사이클 closure 더미 원자에 대한 예외 규칙이 다수 섞여 있다. (2)는 `interacting_pairs`로 미리 분류해둔 원자쌍 목록을 순회하며 컷오프 이내 쌍만 `precalculate_byatom`(사전 계산 테이블)로 빠르게 에너지/힘을 조회하는 방식으로, 매 반복마다 전체 원자쌍을 다시 계산하지 않도록 최적화되어 있다.

## 의존성

- `model.h`: 자신이 구현하는 클래스의 선언.
- `file.h`: `ofile`(PDBQT 출력)을 위해 include.
- `curl.h`: `curl()` 함수(에너지 완화)를 위해 include.
- `precalculate.h`: `precalculate_byatom`(사전계산된 원자쌍 에너지 테이블)을 위해 include.
- `<random>`: 표준 라이브러리(직접적인 난수 사용처는 이 파일 내에서 두드러지지 않음 — 정확한 용도는 추가 확인 필요).
- 이 파일을 include하는 다른 파일은 없음(구현 전용 `.cpp`).

## 참고

- [[Lib-model-h]]: 이 구현의 클래스 선언 및 멤버 변수 정의.
- [[Lib-parse_pdbqt-cpp]]: `model::initialize()`를 호출해 파싱 결과를 완성하는 호출부.
- [[Lib-tree-h]]: `set()`, `eval_deriv()`가 의존하는 `set_conf`/`derivative` 트리 메커니즘.
- [[Lib-atom_constants-h]], [[Lib-atom_type-h]]: `assign_types()`가 사용하는 타입 상수/판정 함수.
- `precalculate.h`(본 문서 세트 범위 밖): `eval_fast`/`eval_deriv`의 실제 파라미터 테이블 — 정확한 내부 동작은 추가 확인 필요.
