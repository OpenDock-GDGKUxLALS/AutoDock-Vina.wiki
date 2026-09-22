# `src/lib/grid.cpp`

## 개요
`grid.cpp`는 `grid.h`에 선언된 `grid` 클래스의 두 핵심 메서드, `init`과 `evaluate_aux`의 구현을 담는다. 이 파일이 실질적으로 Vina의 "그리드 기반 빠른 스코어링"의 수학적 핵심이다: 도킹 탐색(몬테카를로, BFGS 로컬 최적화)이 반복적으로 호출하는 에너지 평가 경로가 여기서 삼중선형보간으로 수행된다.

## 주요 구성요소

| 함수 | 시그니처 | 역할 |
|---|---|---|
| `grid::init` | `void init(const grid_dims& gd)` | `grid_dims`를 받아 `m_data` 크기, `m_init`, `m_range`, `m_factor`, `m_factor_inv`, `m_dim_fl_minus_1`을 설정 |
| `grid::evaluate_aux` | `fl evaluate_aux(const vec& location, fl slope, fl v, vec* deriv) const` | 좌표 `location`에서 삼중선형보간으로 에너지를 계산하고, `deriv != NULL`이면 그라디언트도 계산 |

## 동작 방식
`init`은 `m_data.resize(n_voxels+1, ...)`로 배열을 잡고, 각 축의 `m_factor[i] = (dim-1) / range[i]`를 계산해 "실좌표 → 격자 인덱스" 변환 계수를 준비한다(`m_factor_inv`는 그 역수로 인덱스→좌표 변환에 쓰임).

`evaluate_aux`는 다음 순서로 진행한다.
1. 좌표를 격자 인덱스 공간 `s`로 변환.
2. 각 축에서 `s`가 `[0, m_dim_fl_minus_1]` 범위를 벗어나면 `region[i]`를 ±1로 표시하고 `miss[i]`에 초과분을 기록한 뒤 `s[i]`를 경계값(0 또는 1)으로 클램프한다(`a[i]`는 보간에 쓰일 하위 격자 인덱스).
3. `penalty = slope * (miss · m_factor_inv)`로 경계를 넘은 만큼 선형 페널티 계산.
4. 감싸는 8개 격자점 값(`f000..f111`)을 읽어 표준 삼중선형보간 공식으로 `f` 계산.
5. `deriv`가 필요하면 각 격자점 가중치의 해석적 미분(`x_g`, `y_g`, `z_g`)으로 그라디언트를 구하고, `curl(f, gradient, v)`로 에너지/그라디언트를 상한 `v`에 맞춰 조정한 뒤, 경계를 벗어난 축에는 그라디언트 대신 `slope * region[i]`를 대입한다(경계를 넘은 원자는 그리드 안쪽으로 끌어당기는 힘이 작용).
6. `deriv`가 없으면 `curl(f, v)`만 적용한다.

이 삼중선형보간 값은 Vina 스코어링 함수의 가우시안(vdW引 인력), 반발(repulsion), 소수성, 방향성 없는 수소결합 등 각 potential이 원자 타입쌍별로 미리 계산되어 채워진 격자에서 조회된다. AD4 스코어링에서는 vdW+HB 항 외에 정전기, 탈수화 항도 별도 `grid`로 저장되어 동일한 보간 로직을 공유한다.

## 의존성
- include: `grid.h` (자기 자신의 선언)
- 이 파일을 포함하는(직접 include하는) 다른 파일 없음(구현 파일이므로 빌드 시 오브젝트로 링크됨)

## 참고
- [[Lib-grid-h]] — `grid` 클래스 선언 및 멤버 설명
- [[Lib-curl-h]] — 여기서 호출하는 `curl()` 함수
- [[Lib-cache-cpp]], [[Lib-ad4cache-cpp]] — 이 그리드를 원자 타입별로 채우고(`populate`/`read`) `evaluate`를 호출하는 상위 로직
