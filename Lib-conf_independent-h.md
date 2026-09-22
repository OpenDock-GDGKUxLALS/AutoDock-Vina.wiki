# `src/lib/conf_independent.h`

## 개요
`conf_independent.h`는 리간드의 3차원 배치(conformation)와 무관하게 결정되는 분자 특성(회전 가능 결합 수, 중원자 수, 소수성 원자 수 등)을 담는 `conf_independent_inputs`와, 이 값들을 이용해 최종 도킹 에너지를 보정하는 `ConfIndependent` 및 그 파생 클래스들을 선언한다. Vina 스코어링에서 "형태 독립(conformation-independent)" 항은 예를 들어 회전 가능한 결합이 많은 리간드에 엔트로피 페널티를 부여하는 등, 순수 원자간 포텐셜 합만으로는 설명되지 않는 보정을 담당한다.

## 주요 구성요소

| 구성요소 | 시그니처 | 역할 |
|---|---|---|
| `class conf_independent_inputs` | - | 형태 독립적인 리간드 통계치 모음 |
| 멤버: `torsdof`, `num_tors`, `num_rotors`, `num_heavy_atoms`, `num_hydrophobic_atoms`, `ligand_max_num_h_bonds`, `num_ligands`, `ligand_lengths_sum` | `fl` | 각각 PDBQT의 TORSDOF, (가중)회전 결합 수, 로터 수, 중원자 수, 소수성 원자 수, 최대 수소결합 가능 수, 리간드 개수, 리간드 길이 합 |
| `conf_independent_inputs()` / `(const model& m)` | 생성자 | 빈 초기화 또는 모델로부터 실제 값 계산 |
| `operator flv()` | 변환 연산자 | 멤버들을 `flv`(float 벡터)로 직렬화 |
| `get_names()` | `std::vector<std::string>` | 각 입력값의 이름(디버깅/출력용) |
| `num_bonded_heavy_atoms`, `atom_rotors` (private) | - | 특정 원자에 연결된 중원자 수, 회전 가능한 결합 수 계산 헬퍼 |
| `class ConfIndependent` | - | 형태 독립 보정 항의 기반 클래스, `virtual fl eval(const conf_independent_inputs& in, fl x, flv::const_iterator& i)` |
| `num_tors_sqr`, `num_tors_sqrt`, `num_tors_div` | `ConfIndependent` 파생 | 회전 결합 수의 제곱/제곱근/나눗셈 기반 보정(Vina에서는 `num_tors_div` 사용) |
| `ligand_length`, `num_ligands`, `num_heavy_atoms_div`, `num_heavy_atoms`, `num_hydrophobic_atoms` | `ConfIndependent` 파생 | 기타 통계치 기반 보정(현재 스코어링 함수 조합에서는 실제로 사용되지 않음, 확장용) |
| `ad4_tors_add` | `ConfIndependent` 파생 | AD42에서 `torsdof`(TORSDOF)를 가중치만큼 더하는 보정 |

## 동작 방식
`conf_independent_inputs`는 `model`로부터 한 번 계산되는 "형태와 무관한" 리간드 통계 스냅샷이다. 생성자는 모델의 모든 리간드를 순회하며 중원자 각각에 대해 `atom_rotors()`(연결된 회전 가능 결합 수, 단 `CH3`처럼 말단 회전은 카운트에서 가중치를 다르게 줌: `ar > 2`면 무조건 0.5)로 `num_tors`/`num_rotors`를 누적하고, 소수성/수소결합 가능 원자 수, 중원자 수를 센다. `ligand_lengths_sum`은 `model::ligand_length()`의 합이다.

`ConfIndependent::eval(in, x, i)`는 현재 누적 에너지 `x`를 입력으로 받아 변형된 값을 반환하는 함수형 인터페이스다. `i`는 전체 가중치 벡터에서 자신의 몫을 순서대로 읽어가는 이터레이터(`ScoringFunction::conf_independent`가 관리)로, 각 파생 클래스는 `read_iterator(i)`(conf_independent.cpp)로 자신의 가중치를 소비한다. 이 설계 덕분에 여러 보정 항을 리스트로 관리하며 전체 가중치 벡터 하나로 순차 적용할 수 있다.

## 의존성
- include: `atom.h`, `common.h`
- 전방 선언: `struct model`
- 이 파일을 포함하는 파일: `src/lib/scoring_function.h`, `src/lib/conf_independent.cpp`

## 참고
- [[Lib-conf_independent-cpp]] — 각 `eval` 함수의 실제 구현
- [[Lib-scoring_function-h]] — `ScoringFunction::conf_independent`에서 이 클래스들을 순차 적용
- [[Lib-potentials-h]] — 형태 의존적(원자쌍 거리 기반) 포텐셜과 대비되는 개념
