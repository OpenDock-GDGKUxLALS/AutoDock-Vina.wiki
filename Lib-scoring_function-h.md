# `src/lib/scoring_function.h`

## 개요
`scoring_function.h`는 개별 포텐셜(`potentials.h`)과 형태 독립 보정 항(`conf_independent.h`)을 조합해 Vina, Vinardo, AD42 세 가지 완전한 스코어링 함수를 구성하는 `ScoringFunction` 클래스를 정의한다. 이 클래스는 "어떤 potential들을 어떤 가중치로 더할 것인가"를 결정하는 조립 지점으로, `precalculate`가 거리별 값을 샘플링하고, `cache`/`ad4cache`/`non_cache`가 최종적으로 이를 이용해 도킹 에너지를 계산한다.

## 주요 구성요소

| 구성요소 | 시그니처 | 역할 |
|---|---|---|
| `enum scoring_function_choice` | `{SF_VINA, SF_AD42, SF_VINARDO}` | 사용할 스코어링 함수 종류 |
| `class ScoringFunction` | - | 포텐셜 목록 + 가중치를 보유하고 최종 에너지를 계산 |
| `ScoringFunction()` | 기본 생성자 | 빈 객체 |
| `ScoringFunction(scoring_function_choice sf_choice, const flv& weights)` | 생성자 | 선택에 따라 `m_potentials`, `m_conf_independents`를 구성하고 원자 타입/컷오프 설정 |
| `Destroy()` / `~ScoringFunction()` | - | `new`로 만든 `Potential*`/`ConfIndependent*`들을 `delete` |
| `eval(atom&, atom&, fl r) const` | `fl` | 실제 원자 쌍(전하 등 포함)에 대해 모든 potential을 가중합 |
| `eval(sz t1, sz t2, fl r) const` | `fl` | 원자 **타입** 쌍에 대해 가중합(전하 무관 항만 유효) |
| `conf_independent(const model&, fl e) const` | `fl` | 형태와 무관한 보정 항들을 순차 적용해 최종 에너지 조정 |
| `get_cutoff()`, `get_max_cutoff()` | `fl` | 유효/최대 상호작용 거리 |
| `get_atom_typing()`, `get_atom_types()`, `get_num_atom_types()` | - | 사용 중인 원자 타입 체계(XS 또는 AD) 및 타입 목록 |
| `get_weights()` | `flv` | 전체 가중치 벡터 반환 |
| `m_potentials`, `m_conf_independents`, `m_weights`, `m_cutoff`, `m_max_cutoff`, `m_atom_typing` | private 멤버 | 포텐셜/보정항 포인터 목록, 가중치, 거리 컷오프, 원자 타입 체계 |

## 동작 방식
생성자는 `sf_choice`에 따라 세 가지 조합 중 하나를 구성한다:
- **`SF_VINA`**: `vina_gaussian(0,0.5,8)` + `vina_gaussian(3,2.0,8)`(2종 가우시안) + `vina_repulsion` + `vina_hydrophobic` + `vina_non_dir_h_bond` + `linearattraction(20)`, 형태 독립 항으로 `num_tors_div`. `atom_typing = XS`, `cutoff=8`, `max_cutoff=20`.
- **`SF_VINARDO`**: 위와 유사하지만 `vinardo_*` 클래스 사용(가우시안 1개, 다른 파라미터), 나머지 구조는 동일.
- **`SF_AD42`**: `ad4_vdw` + `ad4_hb` + `ad4_electrostatic` + `ad4_solvation` + `linearattraction(20)`, 형태 독립 항으로 `ad4_tors_add`. `atom_typing = AD`, `cutoff = max_cutoff = 20.48`.

`eval()`은 `m_potentials`를 순회하며 `m_weights[i] * potential->eval(...)`을 누적한다. 가중치 벡터 `m_weights`는 potential 개수만큼의 항 뒤에 `conf_independent` 개수만큼의 항이 이어붙은 하나의 배열이며, `conf_independent()`가 `m_weights.begin() + m_num_potentials`부터 이터레이터로 순차 소비한다(`ConfIndependent::eval`이 `flv::const_iterator&`를 받아 자신의 가중치를 읽고 전진시키는 구조). `conf_independent()`는 에너지를 누적하지 않고 각 항이 이전 값을 변형(주로 나누기/더하기)하는 방식으로 적용된다 — 예: `num_tors_div`는 회전 가능 결합 수에 비례해 에너지를 나눠 정규화한다.

`get_cutoff()`/`get_max_cutoff()`는 `precalculate`가 조회 테이블 범위를 정하는 데 쓰이며, Vina/Vinardo는 `cutoff(8) < max_cutoff(20)`으로 `linearattraction`(매크로사이클용, 20Å까지)만 더 먼 거리를 갖는 반면, AD42는 두 값이 동일(20.48)하다.

## 의존성
- include: `atom.h`, `conf_independent.h`(형태 독립 보정 항), `potentials.h`(개별 포텐셜 클래스), `common.h`
- 전방 선언: `struct model`
- 이 파일을 포함하는 파일: `src/lib/vina.cpp`, `src/lib/vina.h`, `src/lib/precalculate.h`, `src/main/main.cpp`

## 참고
- [[Lib-potentials-h]] — 여기서 조합하는 개별 포텐셜 클래스들
- [[Lib-conf_independent-h]] — 형태 독립 보정 항(`num_tors_div`, `ad4_tors_add` 등)
- [[Lib-precalculate-h]] — `ScoringFunction::eval`을 거리별로 샘플링해 조회 테이블 생성
