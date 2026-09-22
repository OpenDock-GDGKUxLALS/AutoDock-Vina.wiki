# `src/lib/quaternion.h`

## 개요
`quaternion.h`는 리간드의 강체 회전(방향)을 사원수(quaternion)로 표현하고 조작하기 위한 함수들을 선언한다. Vina의 컨포메이션(`conf.h`의 `rigid_conf`)은 방향을 3×3 회전행렬이 아니라 사원수 `qt`로 저장하는데, 이는 짐벌락 없이 안정적으로 회전을 누적·보간할 수 있기 때문이다. 몬테카를로의 방향 변이(`mutate_conf`)와 BFGS의 방향 그래디언트 적용(`rigid_conf::increment`) 양쪽 모두 이 파일의 함수에 의존한다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `qt` | `typedef boost::math::quaternion<fl> qt` | 사원수 타입 별칭 |
| `qt_identity` | `const qt qt_identity(1, 0, 0, 0)` | 항등 회전(무회전) 상수 |
| `eq` | `bool eq(const qt& a, const qt& b)` | 성분별 근사 동등 비교(회전으로서 동치인지는 보장 안 함) |
| `angle_to_quaternion` (2종) | `qt angle_to_quaternion(const vec& axis, fl angle)` / `qt angle_to_quaternion(const vec& rotation)` | 축-각 표현 → 사원수 변환(두 번째는 `rotation`의 크기를 각도로, 방향을 축으로 사용) |
| `quaternion_to_angle` | `vec quaternion_to_angle(const qt& q)` | 사원수 → 축×각 벡터(회전 벡터) 변환 |
| `quaternion_to_r3` | `mat quaternion_to_r3(const qt& q)` | 사원수 → 3×3 회전행렬 변환 |
| `quaternion_is_normalized` | `bool quaternion_is_normalized(const qt& q)` | 정규화 여부 확인(assert용) |
| `quaternion_norm_sqr` / `quaternion_normalize` / `quaternion_normalize_approx` | inline 함수 | 노름 제곱 계산, 정규화, 근사 정규화(허용오차 내면 생략해 성능 절약) |
| `random_orientation` | `qt random_orientation(rng& generator)` | 균일 분포에 가까운 무작위 방향 생성 |
| `quaternion_increment` | `void quaternion_increment(qt& q, const vec& rotation)` | 회전 벡터만큼 `q`에 회전을 누적(좌측 곱) |
| `quaternion_difference` | `vec quaternion_difference(const qt& b, const qt& a)` | `a`를 `b`로 만드는 데 필요한 회전(벡터) 계산 |
| `print` | `void print(const qt& q, std::ostream& out = std::cout)` | 각도 형태로 출력 |
| Boost serialization | `save`/`load` 특수화 | `qt`의 4성분을 개별 `fl`로 직렬화(`BOOST_SERIALIZATION_SPLIT_FREE(qt)`) |

## 동작 방식
회전은 "회전 벡터"(방향=축, 크기=각도) 표현과 사원수 표현 사이를 오가며 다뤄진다. `angle_to_quaternion`이 회전 벡터를 사원수로, `quaternion_to_angle`이 그 역변환을 수행한다. `quaternion_increment(q, rotation)`은 `q = angle_to_quaternion(rotation) * q`로 좌측 곱셈을 통해 회전을 누적한 뒤 근사 정규화를 적용한다 — 이는 [[Lib-conf-h]]의 `rigid_conf::increment`(BFGS 갱신 시)와 `mutate_conf`(변이 시) 양쪽에서 사용된다. `quaternion_to_r3`는 실제 원자 좌표에 회전을 적용할 때(`rigid_conf::apply`) 필요한 회전행렬을 만든다.

## 의존성
- include: `<boost/math/quaternion.hpp>`(사원수 타입), `<boost/serialization/split_free.hpp>`(직렬화), `common.h`(`fl`, `vec`, `mat`, `epsilon_fl` 등), `random.h`(`rng`, `random_normal` — `random_orientation`에서 사용).
- 사용하는 파일: `grep -rn "quaternion.h"` 결과 `src/lib/conf.h`, `src/lib/quaternion.cpp`(자기 구현)에서 include된다.

## 참고
- [[Lib-quaternion-cpp]] — 이 헤더에서 선언된 비-inline 함수들의 구현.
- [[Lib-conf-h]] — `rigid_conf`가 `qt`를 방향 표현으로 사용.
- [[Lib-mutate-cpp]] — `quaternion_increment`를 이용한 방향 변이.
