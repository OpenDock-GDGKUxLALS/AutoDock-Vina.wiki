# `src/lib/quaternion.cpp`

## 개요
`quaternion.cpp`는 [[Lib-quaternion-h]]에 선언된 사원수 변환·연산 함수들의 구현이다. 리간드의 방향(orientation)을 사원수로 표현하는 Vina 컨포메이션 시스템에서, 회전 벡터↔사원수 변환과 사원수↔회전행렬 변환의 실제 수식이 이 파일에 담겨 있다.

## 주요 구성요소

| 이름 | 역할 |
|---|---|
| `quaternion_is_normalized` | `quaternion_norm_sqr(q) ≈ 1` 이고 `abs(q) ≈ 1`인지 확인 |
| `eq` | 사원수 네 성분을 각각 `eq()`(부동소수 근사 비교, `common.h` 제공 추정)로 비교 |
| `angle_to_quaternion(axis, angle)` | 축이 단위벡터라고 가정하고 `(cos(angle/2), sin(angle/2)*axis)`로 사원수 구성 |
| `angle_to_quaternion(rotation)` | `rotation`의 노름을 각도로, 정규화한 방향을 축으로 사용해 위 함수 호출. 노름이 0에 가까우면 `qt_identity` 반환 |
| `quaternion_to_angle` | `acos`으로 각도를 복원하고 축을 정규화해 회전 벡터로 반환. `c`가 ±1에 매우 가까우면(특이점) `zero_vec` 반환 |
| `quaternion_to_r3` | 사원수 성분(a,b,c,d)의 곱들을 조합해 표준 사원수→회전행렬 공식(Boost 문서 인용)으로 3×3 행렬 계산 |
| `random_orientation` | 4개의 표준정규분포 성분으로 사원수를 만들고 정규화(구면 위 균일 분포에 가까운 무작위 방향). 노름이 거의 0이면(매우 드묾) 재귀 호출로 다시 시도 |
| `quaternion_increment` | `q = angle_to_quaternion(rotation) * q` 후 `quaternion_normalize_approx` 적용 |
| `quaternion_difference` | `tmp = b; tmp /= a;`로 `b * inv(a)`를 계산한 뒤 `quaternion_to_angle`로 회전 벡터화(즉 a→b로 가는 회전) |
| `print` | `quaternion_to_angle(q)`를 각도 형태로 출력 |

## 동작 방식
모든 함수는 순수 수학적 변환이며 상태를 갖지 않는다. 핵심은 "회전 벡터(각도×축)"와 "단위 사원수" 두 표현 사이의 상호 변환이다: 몬테카를로의 무작위 방향 변이(`random_inside_sphere` 기반 회전 벡터)는 `quaternion_increment`를 통해 사원수 방향에 누적되고, BFGS가 계산한 방향 그래디언트도 같은 경로로 `rigid_conf`에 반영된다. `quaternion_to_r3`는 이렇게 얻어진 사원수를 원자 좌표 변환에 쓸 수 있는 회전행렬로 바꿔주는 다리 역할을 한다.

## 의존성
- include: `quaternion.h`(자기 선언, `common.h`/`random.h`를 통해 `fl`, `vec`, `mat`, `epsilon_fl`, `rng`, `random_normal` 등도 간접 사용).
- 사용하는 파일: 이 `.cpp`는 컴파일 단위. 이 파일의 함수들을 호출하는 곳은 [[Lib-conf-h]](`rigid_conf::increment`, `randomize` 등, inline이라 헤더에 정의)과 [[Lib-mutate-cpp]](`quaternion_increment`)이다.

## 참고
- [[Lib-quaternion-h]] — 함수 선언 및 타입 정의.
- [[Lib-conf-h]] — 사원수를 방향 표현으로 사용하는 `rigid_conf`.
- [[Lib-mutate-cpp]] — 방향 변이에 `quaternion_increment` 사용.
- [[Lib-random-h]] — `random_orientation`이 사용하는 정규분포 난수.
