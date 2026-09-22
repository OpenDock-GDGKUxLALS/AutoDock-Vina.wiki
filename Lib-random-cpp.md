# `src/lib/random.cpp`

## 개요
`random.cpp`는 [[Lib-random-h]]에 선언된 난수 유틸리티 함수들의 구현이다. Boost.Random의 분포 어댑터를 이용해 균등/정규분포 실수, 정수, 구 내부/상자 내부 무작위 벡터를 생성하며, Vina의 모든 확률적 탐색(몬테카를로 변이, 초기화, Metropolis 판정, 병렬 시드)이 최종적으로 의존하는 저수준 구현이다.

## 주요 구성요소

| 이름 | 역할 |
|---|---|
| `random_fl` | `boost::uniform_real<fl>` 분포와 `boost::variate_generator`로 `[a,b]` 균등 실수 생성. `assert(a < b)` 및 결과 범위 검증 |
| `random_normal` | `boost::normal_distribution<fl>`로 정규분포 실수 생성 |
| `random_int` | `boost::uniform_int<int>`로 `[a,b]` 균등 정수 생성 |
| `random_sz` | `random_int`를 `int`로 호출한 뒤 `sz`로 캐스팅(사전에 `a`,`b`가 음수 아님을 assert) |
| `random_inside_sphere` | `[-1,1]` 정육면체 내에서 `random_fl` 3회로 점을 뽑고 `sqr(tmp) < 1`일 때까지 반복(거부 샘플링, 평균 약 2회 시도) — 반지름 1인 구 내부 균등 분포 벡터 |
| `random_in_box` | `vec`의 각 성분을 `random_fl(corner1[i], corner2[i], generator)`로 독립 생성 |
| `auto_seed` | `std::random_device`로 OS 엔트로피를 얻어 `std::mt19937_64`를 시드하고, `uniform_int_distribution<unsigned int>`로 최종 시드값 하나를 반환 |

## 동작 방식
`random_fl`, `random_normal`, `random_int`는 모두 동일한 패턴을 따른다: Boost 분포 타입을 정의하고, `variate_generator<rng&, distr>`로 전달받은 `rng&`(호출자가 소유한 Mersenne Twister 상태)와 결합해 값을 뽑는다. 생성기 자체를 복사하지 않고 참조로 사용하므로, 같은 `generator`를 여러 번 사용하면 상태가 이어져 재현 가능한(seed 고정 시) 난수열을 만든다. `random_inside_sphere`의 거부 샘플링(rejection sampling) 방식은 구현이 단순하지만 고차원에서는 비효율적일 수 있는데, 여기서는 3차원 고정이라 문제되지 않는다.

## 의존성
- include: `<ctime>`(시딩용, 실제로는 `auto_seed`에서 `std::random_device`를 사용하므로 직접 쓰이지는 않는 것으로 보임 — 정확한 동작은 추가 확인 필요), `random.h`(자기 선언).
- 사용하는 파일: 이 `.cpp`는 컴파일 단위. 이 파일이 구현하는 함수들은 [[Lib-conf-h]], [[Lib-quaternion-cpp]], [[Lib-mutate-cpp]], [[Lib-monte_carlo-cpp]], [[Lib-parallel_mc-cpp]] 등 탐색 전반에서 광범위하게 사용된다.

## 참고
- [[Lib-random-h]] — 함수 선언.
- [[Lib-mutate-cpp]] — 변이 시 `random_int`, `random_inside_sphere`, `random_fl` 사용.
- [[Lib-quaternion-cpp]] — `random_orientation`이 `random_normal` 사용.
- [[Lib-parallel_mc-cpp]] — 태스크 시드 생성에 `random_int` 사용.
