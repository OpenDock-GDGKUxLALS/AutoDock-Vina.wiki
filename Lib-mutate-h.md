# `src/lib/mutate.h`

## 개요
`mutate.h`는 몬테카를로 탐색에서 새 후보 컨포메이션을 생성하기 위한 변이(mutation) 연산 `mutate_conf`를 선언하는 아주 작은 헤더다. 몬테카를로가 매 스텝마다 "현재 포즈를 살짝 흔들어 새 후보를 만드는" 부분을 담당하며, 그 결과가 BFGS 국소 최적화로 다듬어지고 Metropolis 기준으로 채택 여부가 결정된다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `mutate_conf` | `void mutate_conf(conf& c, const model& m, fl amplitude, rng& generator)` | 컨포메이션 `c`의 위치/방향/이면각 중 하나를 무작위로 골라 `amplitude` 크기로 변이시킨다. 주석에 명시된 대로 "does not set model" — 모델 상태 자체는 갱신하지 않는다 |

## 동작 방식
선언만 담고 있으며 실제 구현은 [[Lib-mutate-cpp]]에 있다. 함수 시그니처의 `const model& m`은 리간드의 자이레이션 반지름(gyration radius) 등 모델 정보를 참조하기 위해 필요하다(방향 변이 폭 계산에 사용).

## 의존성
- include: `model.h` — `conf`, `model`, `fl`, `rng` 타입 제공.
- 사용하는 파일: `grep -rn "mutate.h"` 결과 `src/lib/mutate.cpp`(자기 구현), `src/lib/monte_carlo.cpp`(몬테카를로 루프에서 `mutate_conf` 호출)에서 include된다.

## 참고
- [[Lib-mutate-cpp]] — `mutate_conf`의 실제 구현.
- [[Lib-monte_carlo-cpp]] — 이 함수를 호출하는 상위 탐색 루프.
- [[Lib-conf-h]] — 변이 대상인 `conf`/`change` 자료구조.
