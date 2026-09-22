# `src/lib/atom.h`

## 개요

AutoDock Vina는 단백질(수용체)과 리간드 사이의 결합 자세를 탐색하고 점수를 매기는 도킹 프로그램이다. `atom.h`는 이 프로그램에서 다루는 개별 원자를 실제 3차원 좌표와 결합(bond) 정보까지 포함한 완전한 객체로 정의하는 파일이다. `atom_base.h`가 정의하는 "원자 속성"(타입, 전하)에 공간 좌표와 인접 원자 목록을 더해, 모델(`model`)이 실제로 보관하고 다루는 원자 단위를 완성한다.

## 주요 구성요소

| 이름 | 종류 | 설명 |
|---|---|---|
| `atom_index` | struct | 원자를 가리키는 인덱스. `sz i`(배열 인덱스)와 `bool in_grid`(그리드/수용체 쪽 원자인지, 아니면 movable 원자 배열인지)로 구성. 기본값은 `i=max_sz, in_grid=false` |
| `operator==(const atom_index&, const atom_index&)` | 함수 | 두 `atom_index`가 같은 원자를 가리키는지 비교 |
| `bond` | struct | 한 원자에서 다른 원자로의 결합 정보. `connected_atom_index`(상대 원자), `length`(결합 길이), `rotatable`(회전 가능 여부, 즉 rotor인지) 보관 |
| `atom` | struct (`atom_base` 상속) | 실제 원자 객체. `vec coords`(공간 좌표, 기본값 `max_vec`)와 `std::vector<bond> bonds`(연결된 결합 목록)를 추가로 가짐 |
| `atomv` | typedef | `std::vector<atom>` |

## 동작 방식

`atom`은 `atom_base`(타입+전하)를 상속하여 좌표와 결합 리스트만 추가하는 얇은 구조체다. 결합 정보(`bonds`)는 파싱 단계에서 직접 채워지는 것이 아니라, `model::assign_bonds()`(`model.cpp`)가 원자 간 거리와 공유결합 반지름을 비교해 사후에 계산하여 채운다. `atom_index`는 원자가 "그리드(고정된 수용체) 쪽"에 있는지 "가변(movable) 원자 배열" 쪽에 있는지를 구분해야 하므로, 단순 배열 인덱스만으로는 원자를 특정할 수 없는 Vina의 이중 배열 구조(`model::grid_atoms`, `model::atoms`)를 반영한 것이다. 모든 구조체는 `boost::serialization`을 지원하여 직렬화(체크포인트 등)에 사용될 수 있다.

## 의존성

- `atom_base.h`: `atom`이 상속하는 기반 구조체(원자 타입 + 전하)를 제공하기 위해 include.
- 이 파일을 include하는 파일: `src/lib/scoring_function.h`, `src/lib/coords.h`, `src/lib/tree.h`, `src/lib/conf_independent.h`, `src/lib/potentials.h` (grep 결과, `model.h`는 `tree.h`를 통해 간접적으로 `atom.h`를 사용).

## 참고

- [[Lib-atom_base-h]]: `atom`이 상속하는 기반 클래스.
- [[Lib-model-h]]: `atomv`(`atom` 벡터)를 실제로 보관하는 최상위 자료구조.
- [[Lib-tree-h]]: `atom_frame`이 `atomv`를 참조하여 좌표를 회전/이동시킨다.
