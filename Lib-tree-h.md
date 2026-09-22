# `src/lib/tree.h`

## 개요

AutoDock Vina에서 리간드와 유연한(flexible) 수용체 곁사슬은 단단한 강체 조각(rigid segment)들이 회전 가능한 결합(rotatable bond)으로 트리 구조로 연결된 형태로 모델링된다. `tree.h`는 이 계층적 구조 — 좌표계(frame), 원자 범위(atom_range), 회전축을 가진 세그먼트(segment), 그리고 이들을 재귀적으로 담는 트리(tree/heterotree) — 를 정의하는 핵심 파일이다. 리간드의 형태 변화(torsion 회전, 전체 위치/방향 이동)를 좌표에 반영하고, 반대로 힘(force)을 각 자유도의 미분(gradient)으로 역전파하는 로직이 여기에 있다.

## 주요 구성요소

| 이름 | 설명 |
|---|---|
| `frame` | 원점(`origin`)과 방향(쿼터니언 `orientation_q`, 회전행렬 `orientation_m`)을 가진 국소 좌표계. `local_to_lab()`으로 로컬 좌표를 실험실 좌표로 변환 |
| `atom_range` | `begin`, `end` — 이 노드가 담당하는 원자 인덱스 구간. `transform(F)`로 인덱스 재배치(모델 병합 시 사용) 지원 |
| `atom_frame` (`frame` + `atom_range` 상속) | `set_coords()`: 담당 원자들의 로컬 좌표를 실험실 좌표로 변환해 기록. `sum_force_and_torque()`: 담당 원자들에 가해진 힘을 합산하고 원점 기준 토크를 계산 |
| `rigid_body` (`atom_frame` 상속) | 리간드/유연 잔기 전체의 강체 이동/회전을 담당하는 최상위 노드. `set_conf()`로 위치·방향 설정, `set_derivative()`로 힘·토크를 `rigid_change`에 기록 |
| `axis_frame` (`atom_frame` 상속) | 회전축(`axis`)을 가진 프레임. 부모 좌표계 기준 축 방향을 계산 |
| `segment` (`axis_frame` 상속) | 하나의 회전 가능한 결합(torsion)을 표현. `set_conf()`가 부모 프레임 기준으로 토션 각도를 적용해 쿼터니언을 갱신하고 좌표를 계산 |
| `first_segment` (`axis_frame` 상속) | 리간드/잔기의 첫 번째(뿌리) 세그먼트. 부모가 없어 별도 처리 |
| `tree<T>` (T=segment) | 재귀적 트리 노드: `node`(자기 자신의 segment)와 `children`(하위 `tree<T>` 벡터). `set_conf()`/`derivative()`로 하위 트리 전체를 재귀 처리 |
| `heterotree<Node>` | 루트 노드 타입이 다른(rigid_body 또는 first_segment) 트리. `flexible_body = heterotree<rigid_body>`(리간드 전체), `main_branch = heterotree<first_segment>`(유연 잔기) |
| `branches_set_conf`, `branches_derivative`, `count_torsions` | 자식 브랜치 벡터에 대한 재귀 헬퍼 함수 |
| `vector_mutable<T>` | `flexible_body`/`main_branch`의 벡터(리간드 목록, 잔기 목록)에 대해 일괄 `set_conf()`/`derivative()`/`count_torsions()`를 적용하는 래퍼 |
| `transform_ranges(T&, F)` | 트리 전체의 `atom_range`를 함수 `F`로 변환(모델 병합 시 인덱스 재배치) |

## 동작 방식

`set_conf()` 계열 함수는 트리를 루트에서 리프까지 위상 순서로 순회하며 각 노드의 쿼터니언과 원점을 계산하고, 그 결과로 담당 원자들의 실험실 좌표를 채운다(`rigid_body`는 6자유도, 각 `segment`는 토션 각도 1개). `derivative()`는 반대로 리프에서 루트 방향으로(재귀 호출이 자식을 먼저 처리) 힘을 합산하며 각 자유도에 대한 그래디언트(`rigid_change`/`ligand_change`/`residue_change`)를 채운다. 이 두 함수 쌍(정방향 좌표 설정, 역방향 미분)이 Vina의 BFGS 기반 국소 최적화(`quasi_newton.h`)가 동작하는 핵심 메커니즘이다.

## 의존성

- `conf.h`: `rigid_conf`, `ligand_conf`, `residue_conf`, `rigid_change`, `ligand_change`, `residue_change`, `qt`(쿼터니언) 등 설정/변화량 타입을 위해 include.
- `atom.h`: `atomv`(원자 벡터) 타입을 위해 include.
- 이 파일을 include하는 파일: `src/lib/model.h` (이를 통해 `flexible_body`, `main_branch`, `branch` 등이 모델 전체에서 사용됨).

## 참고

- [[Lib-atom-h]]: `atom_frame::set_coords()`가 참조하는 `atomv` 타입의 정의처.
- [[Lib-model-h]]: `ligand`(`flexible_body` 상속), `residue`(`main_branch` 상속)로 이 트리 구조를 실제 도킹 대상에 적용.
- 쿼터니언 연산(`quaternion_to_r3`, `angle_to_quaternion` 등)의 정확한 동작은 `quaternion.h`/`quaternion.cpp`에 있으며 본 문서 세트의 범위 밖이라 추가 확인 필요.
