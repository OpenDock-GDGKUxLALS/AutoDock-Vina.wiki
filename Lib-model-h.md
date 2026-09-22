# `src/lib/model.h`

## 개요

`model.h`는 AutoDock Vina 전체에서 가장 핵심적인 데이터 구조인 `model` 클래스를 정의한다. `model`은 도킹 대상이 되는 모든 것 — 고정된 수용체 원자(grid_atoms), 움직일 수 있는 원자(리간드 및 유연 수용체 잔기), 이들 사이의 상호작용 쌍(pairs), 그리고 원자들의 현재 3차원 좌표 — 를 하나로 묶은 "도킹 시스템의 스냅샷"이다. 파싱([[Lib-parse_pdbqt-cpp]])이 이 구조를 채우고, 탐색 알고리즘(몬테카를로, BFGS)이 `model::set()`으로 형태(conformation)를 바꾸며, 점수 함수가 `model::eval*()` 계열 메서드로 에너지를 계산한다. 구현은 [[Lib-model-cpp]] 참고.

## 주요 구성요소

### 관련 구조체

| 이름 | 설명 |
|---|---|
| `interacting_pair` | 상호작용을 평가할 원자 쌍. `type_pair_index`(파라미터 테이블 인덱스), `a`, `b`(원자 인덱스) |
| `interacting_pairs` | `std::vector<interacting_pair>` |
| `parsed_line` / `context` | `parsed_line = std::pair<std::string, boost::optional<sz>>`(원본 PDBQT 줄 + 좌표 슬롯 인덱스), `context = std::vector<parsed_line>`. 결과를 다시 PDBQT로 출력할 때 원본 서식을 보존하기 위해 사용 |
| `ligand` (`flexible_body`, `atom_range` 상속) | 리간드 하나. `degrees_of_freedom`(자유도 수), `pairs`(리간드 내부 1-4 상호작용쌍), `cont`(원본 PDBQT 컨텍스트). `set_range()`로 담당 원자 구간을 계산 |
| `residue` (`main_branch` 상속) | 유연 수용체 잔기 하나 |
| `distance_type` / `distance_type_matrix` | `enum {DISTANCE_FIXED, DISTANCE_ROTOR, DISTANCE_VARIABLE}` — 두 원자가 서로에 대해 고정/회전축 관계/자유(움직임 무관) 인지 표현. `strictly_triangular_matrix<distance_type>`로 전체 원자쌍에 대해 저장 |

### `model` 클래스 공개 인터페이스 (일부)

| 시그니처 | 설명 |
|---|---|
| `model()` / `model(atom_type::t atype)` | 기본 생성자(XS 타이핑) / 타이핑 체계 지정 생성자 |
| `void append(const model& m)` | 다른 `model`(예: 유연 잔기 모델)을 현재 모델에 병합 |
| `bool is_atom_in_ligand(sz a) const`, `bool is_movable_atom(sz a) const` | 원자 인덱스가 리간드에 속하는지/가변 원자인지 판정 |
| `sz find_ligand(sz a) const` | 원자가 속한 리간드 번호 조회 |
| `sz num_atoms/num_movable_atoms/num_ligands/num_flex() const` | 각종 개수 조회 |
| `conf_size get_size() const`, `conf get_initial_conf() const` | 현재 모델의 자유도 구조와 초기 형태(conf) 생성 |
| `void write_structure/write_model/write_ligand/write_flex(...)` | 현재 좌표를 반영해 PDBQT 형식으로 출력 |
| `void set(const conf& c)` | 주어진 형태(conf)를 적용해 모든 원자의 실제 좌표를 갱신 (내부적으로 [[Lib-tree-h]]의 `set_conf` 호출) |
| `fl evalo/evali/eval_inter(...) const`, `fl eval_deriv(...)`, `fl eval_intramolecular(...)` | 각각 flex-flex, 리간드 내부, 리간드-flex/리간드-리간드, (그리드 포함) 미분 포함 평가, 분자 내부 에너지를 계산하는 점수 함수 진입점 |
| `fl rmsd_lower_bound/rmsd_upper_bound/rmsd_ligands_upper_bound(const model&) const` | 다른 모델과의 RMSD 계산 |
| `fl clash_penalty() const` | 매크로사이클 closure 등에서 발생하는 겹침(clash)에 대한 페널티 |
| `const atom& get_atom(const atom_index&) const/non-const` | `atom_index`(그리드/가변 여부 포함)로 원자 조회 |

### private 멤버 (핵심 데이터)

| 멤버 | 설명 |
|---|---|
| `vecv coords` | 모든 원자(움직이는 원자 + inflex)의 현재 실험실 좌표 |
| `vecv minus_forces` | 각 원자에 가해진 힘(음의 그래디언트) |
| `atomv grid_atoms` | 고정된 수용체 원자(격자/그리드 쪽) |
| `atomv atoms` | 가변 원자 + inflex 원자(유연 잔기 중 움직이지 않는 부분) |
| `vector_mutable<ligand> ligands` | 모든 리간드 |
| `vector_mutable<residue> flex` | 모든 유연 잔기 |
| `interacting_pairs other_pairs / inter_pairs / glue_pairs` | 각각 flex-flex(분자 내), 리간드-flex/리간드-리간드(분자 간), 매크로사이클 glue 원자쌍(분자 내) |
| `sz m_num_movable_atoms` | `atoms` 중 실제로 움직이는(최적화 대상) 원자 개수 — `atoms` 배열의 앞부분이 movable, 뒷부분이 inflex |
| `atom_type::t m_atom_typing_used` | 이 모델이 사용하는 원자 타이핑 체계 |

## 동작 방식

`model`은 원자를 두 개의 배열(`grid_atoms`=완전히 고정, `atoms`=가변+inflex)로 나누어 보관하고, `atom_index{i, in_grid}`로 어느 배열의 몇 번째 원자인지를 구분한다. `atoms` 배열 내부는 다시 앞쪽 `m_num_movable_atoms`개가 실제 최적화 대상(리간드/유연 곁사슬 회전 부분)이고 뒷부분이 inflex(유연 잔기 중 뼈대처럼 고정된 부분)로 나뉘는 이중 레이아웃이다. 좌표(`coords`)는 `set(conf)`를 호출할 때마다 [[Lib-tree-h]]의 트리 구조(`ligands`, `flex`)를 통해 전체가 재계산된다. 초기화는 `initialize(mobility)` (private, [[Lib-model-cpp]] 참고)가 담당하며, 이는 결합 판정 → 타입 할당 → 상호작용쌍 계산의 3단계로 이루어진다. `friend struct cache/non_cache/ad4cache/szv_grid/appender_info/pdbqt_initializer` 선언은 private 멤버(원자 배열, coords 등)에 직접 접근해야 하는 그리드 평가/파싱 로직을 위한 것이다.

## 의존성

- `file.h`: `ofile`을 사용한 PDBQT 출력을 위해 include.
- `tree.h`: `flexible_body`, `main_branch`, `vector_mutable` 등 리간드/잔기 트리 구조를 위해 include (`ligand`, `residue`가 이를 상속).
- `matrix.h`: `strictly_triangular_matrix`(`distance_type_matrix`) 정의를 위해 include.
- `igrid.h`, `grid_dim.h`: 그리드 기반 평가(`eval_deriv` 등에서 사용하는 `igrid`) 인터페이스를 위해 include.
- 이 파일을 include하는 파일: `src/lib/vina.h`, `src/lib/mutate.h`, `src/lib/parse_pdbqt.cpp`, `src/lib/conf_independent.cpp`, `src/lib/cache.h`, `src/lib/szv_grid.h`, `src/lib/parse_pdbqt.h`, `src/lib/quasi_newton.h`, `src/lib/cache.cpp`, `src/lib/monte_carlo.h`, `src/lib/model.cpp`, `src/lib/ad4cache.h`.

## 참고

- [[Lib-model-cpp]]: 이 클래스의 모든 메서드 구현.
- [[Lib-tree-h]]: `ligand`/`residue`가 상속하는 트리 구조와 `set_conf`/`derivative` 메커니즘.
- [[Lib-parse_pdbqt-cpp]]: `model`을 실제로 채워 넣는 파싱 로직.
- [[Lib-matrix-h]]: `distance_type_matrix`의 기반 컨테이너.
- [[Lib-atom-h]], [[Lib-atom_type-h]]: `model`이 보관하는 `atom`/`atom_type` 정의.
