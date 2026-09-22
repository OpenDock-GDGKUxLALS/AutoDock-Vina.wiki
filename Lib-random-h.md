# `src/lib/random.h`

## 개요
`random.h`는 Vina 전체에서 사용하는 난수 생성 유틸리티 함수들과 난수 생성기 타입 `rng`를 선언한다. 몬테카를로 탐색의 초기 컨포메이션 무작위 배치, 변이(`mutate_conf`), Metropolis 수락 판정, 병렬 태스크별 시드 생성 등 확률적 탐색의 모든 "무작위성"이 이 파일이 선언하는 함수들을 거쳐간다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `rng` | `typedef boost::mt19937 rng` | Mersenne Twister 기반 난수 생성기 타입 별칭 |
| `random_fl` | `fl random_fl(fl a, fl b, rng& generator)` | `[a, b]` 구간 균등분포 실수 난수 |
| `random_normal` | `fl random_normal(fl mean, fl sigma, rng& generator)` | 정규분포(평균 `mean`, 표준편차 `sigma`) 난수 |
| `random_int` | `int random_int(int a, int b, rng& generator)` | `[a, b]` 구간 균등분포 정수 난수 |
| `random_sz` | `sz random_sz(sz a, sz b, rng& generator)` | `[a, b]` 구간 균등분포 `sz`(부호없는 크기 타입) 난수 |
| `random_inside_sphere` | `vec random_inside_sphere(rng& generator)` | 반지름 1 구 내부의 균등 무작위 벡터(위치/방향 변이 폭 계산에 사용) |
| `random_in_box` | `vec random_in_box(const vec& corner1, const vec& corner2, rng& generator)` | 두 꼭짓점으로 정의된 상자 내부의 균등 무작위 위치(초기 컨포메이션 배치에 사용) |
| `auto_seed` | `int auto_seed()` | OS 엔트로피(`std::random_device`)와 Mersenne Twister 64비트 생성기를 이용해 자동 시드 생성 |

## 동작 방식
모든 함수는 상태를 갖지 않는 자유 함수이며, 호출자가 넘긴 `rng&`(참조로 전달되는 난수 생성기 상태)를 소비해 다음 난수를 만든다. 구현은 [[Lib-random-cpp]]에서 Boost.Random의 분포 어댑터(`boost::uniform_real`, `boost::normal_distribution`, `boost::uniform_int`)를 이용한다.

## 의존성
- include: `<random>`, `<boost/random.hpp>`, `common.h`(`fl`, `sz`, `vec` 등 기본 타입).
- 사용하는 파일: `grep -rn "random.h"` 결과 `src/lib/random.cpp`(자기 구현), `src/lib/conf.h`(컨포메이션 무작위화), `src/lib/quaternion.h`(방향 관련 난수)에서 include된다. 실질적으로는 [[Lib-mutate-cpp]], [[Lib-monte_carlo-cpp]], [[Lib-parallel_mc-cpp]] 등 탐색 관련 코드 대부분이 `conf.h`/`quaternion.h`를 통해 간접적으로 이 함수들을 사용한다.

## 참고
- [[Lib-random-cpp]] — 구현부.
- [[Lib-conf-h]] — `random_in_box`(초기 위치), `random_fl`(이면각) 등을 사용.
- [[Lib-quaternion-h]] — `random_normal`을 이용한 `random_orientation`.
- [[Lib-mutate-cpp]] — `random_int`, `random_inside_sphere`, `random_fl`을 변이에 사용.
- [[Lib-parallel_mc-cpp]] — `random_int`로 태스크별 시드 생성.
