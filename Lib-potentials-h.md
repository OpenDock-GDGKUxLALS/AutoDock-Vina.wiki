# `src/lib/potentials.h`

## 개요
`potentials.h`는 AutoDock Vina, Vinardo, AutoDock4(AD42) 세 스코어링 함수가 사용하는 개별 물리 포텐셜(가우시안 vdW 인력, 반발, 소수성, 수소결합, 정전기, 탈수화 등)을 각각 하나의 `Potential` 파생 클래스로 구현한 파일이다. `scoring_function.h`의 `ScoringFunction`이 이 클래스들을 조합(가중합)해 최종 에너지 함수를 구성하므로, 여기가 Vina 도킹 스코어의 실제 수학 공식이 정의된 곳이다.

## 주요 구성요소

| 구성요소 | 역할 |
|---|---|
| `slope_step(fl x_bad, fl x_good, fl x)` | 두 값 사이를 선형으로 0→1(또는 반대로) 전이시키는 헬퍼(소수성/수소결합 항에 사용) |
| `is_glue_type`, `optimal_distance`, `optimal_distance_vinardo` | XS 타입의 "glue"(매크로사이클 연결점) 여부 판정 및 두 원자의 반데르발스 반경 합(최적 거리) 계산 |
| `smooth_div` | 0 나누기를 안전하게 처리하는 나눗셈 |
| `smoothen`, `ad4_hb_eps`, `ad4_hb_radius`, `ad4_vdw_eps`, `ad4_vdw_radius` | AD4 포텐셜에서 쓰는 거리 스무딩 및 AD 타입 속성(깊이/반경) 조회 |
| `is_glued` | 매크로사이클 결합 쌍(G0~G3 ↔ CG0~CG3) 판정 |
| `class Potential` | 모든 포텐셜의 기반 클래스. `eval(atom,atom,r)`, `eval(t1,t2,r)`, `get_cutoff()` 가상 함수 |
| `vina_gaussian`, `vina_repulsion`, `vina_hydrophobic`, `vina_non_dir_h_bond` | **Vina** 스코어링의 4대 항: 가우시안(짧은/긴 폭 2종 조합), 반발, 소수성, 방향성 없는 수소결합 |
| `vinardo_gaussian`, `vinardo_repulsion`, `vinardo_hydrophobic`, `vinardo_non_dir_h_bond` | **Vinardo** 스코어링의 대응 항(반경/파라미터가 다름) |
| `ad4_electrostatic`, `ad4_solvation`, `ad4_vdw`, `ad4_hb` | **AD4** 스코어링의 정전기, 탈수화(용매화), 12-6 vdW, 12-10 수소결합 항 |
| `linearattraction` | 매크로사이클 글루(G/CG) 원자쌍을 서로 끌어당기는 선형 포텐셜(Vina/AD4 공통) |

## 동작 방식
모든 클래스는 `Potential`을 상속해 `eval()`을 오버라이드하며, 자신의 `cutoff`보다 먼 거리에서는 0을 반환한다.

- **`vina_gaussian`**: `exp(-((r - optimal_distance - offset)/width)^2)` — 두 원자의 최적 거리에서 가장 큰 값을 갖는 가우시안. Vina는 폭이 다른(`0.5`, `2.0`) 두 개의 가우시안을 동시에 사용해 넓은 인력 우물을 표현한다.
- **`vina_repulsion`**: 최적 거리보다 가까울 때만(`d = r - optimal - offset <= 0`) `d^2`의 이차 반발 페널티.
- **`vina_hydrophobic`**: 두 원자가 모두 소수성(`xs_is_hydrophobic`)일 때만 `slope_step(bad, good, r-optimal)`로 거리 구간에 따라 0~1 사이 인력 계산.
- **`vina_non_dir_h_bond`**: `xs_h_bond_possible(a,b)`일 때만 방향성을 고려하지 않는 수소결합 포텐셜(역시 `slope_step` 기반).
- **`vinardo_*`**: Vina와 동일한 함수형이지만 `optimal_distance_vinardo`(다른 반경 테이블)와 다른 파라미터(가우시안 1개, `width=0.8` 등)를 사용하는 단순화된 버전.
- **`ad4_electrostatic`**: 거리 의존 유전율(distance-dependent dielectric) 모델로 쿨롱 정전기력을 계산, 캡(`cap`)으로 근거리 발산을 제한.
- **`ad4_solvation`**: 두 원자의 원자 부피(`volume`)와 용매화 파라미터(`solvation_parameter`)를 이용해 가우시안 감쇠로 탈수화 에너지를 계산, `charge_dependent`이면 전하 기여분(`solvation_q`)도 더함.
- **`ad4_vdw`**: `smoothen()`으로 평탄화한 거리에서 12-6 Lennard-Jones형 포텐셜(`c12/r^12 - c6/r^6`), 단 `hb_depth < 0`(즉 수소결합 쌍)이면 0을 반환해 vdW/HB를 상호 배타적으로 분리.
- **`ad4_hb`**: 반대로 `hb_depth >= 0`이면 0(즉 vdW 쌍)이고, 아니면 12-10 포텐셜로 수소결합 계산.
- **`linearattraction`**: `is_glued()` 쌍에 대해 거리 `r`을 그대로 반환하는 선형 인력으로, 매크로사이클을 여는 절단점(glue)이 다시 붙도록 유도.

이 포텐셜들의 가중합은 `scoring_function.h`의 `ScoringFunction::eval`에서 이루어지며, `precalculate`가 이 값을 거리별로 샘플링해 조회 테이블을 만든다.

## 의존성
- include: `atom.h`(`atom`, `atom_type`, `xs_radius` 등 원자 속성), `int_pow.h`(정수 거듭제곱, `ad4_vdw`/`ad4_hb`의 r^12, r^10 계산)
- 이 파일을 포함하는 파일: `src/lib/scoring_function.h`

## 참고
- [[Lib-scoring_function-h]] — 이 포텐셜들을 조합해 `SF_VINA`/`SF_VINARDO`/`SF_AD42`를 구성
- [[Lib-precalculate-h]] — 이 포텐셜을 거리별로 샘플링해 조회 테이블로 변환
- [[Lib-conf_independent-h]] — 포텐셜과 별개로 전체 에너지에 더해지는 형태 독립(conformation-independent) 보정 항
