# `src/lib/monte_carlo.h`

## 개요
`monte_carlo.h`는 Vina의 전역 탐색(global search) 알고리즘인 몬테카를로/시뮬레이티드 어닐링 방식 도킹 탐색기 `monte_carlo` 구조체를 선언한다. 이 구조체는 리간드의 컨포메이션 공간(위치, 방향, 이면각)을 확률적으로 변이시키며 후보를 생성하고, 각 후보에 대해 BFGS 국소 최적화(`quasi_newton`)를 적용한 뒤 Metropolis 기준으로 수락/거부를 결정하는, Vina 최적화 엔진의 바깥쪽 절반(전역 탐색)을 담당한다.

## 주요 구성요소

| 이름 | 타입/시그니처 | 역할 |
|---|---|---|
| `max_evals` | `unsigned` (기본 0) | 에너지 평가 횟수 상한 (0이면 무제한) |
| `global_steps` | `unsigned` (기본 2500) | 몬테카를로 반복(변이) 횟수. 주석에 따르면 "50 × 리간드 원자 수" 정도를 기대값으로 설계 |
| `temperature` | `fl` (기본 1.2) | Metropolis 수락 기준 온도. 주석: T=600K, R=2cal/(K·mol) → RT=1.2 |
| `hunt_cap` | `vec` (기본 `(10, 1.5, 10)`) | 국소 최적화 시 사용하는 에너지 항별 가중치(캡) |
| `min_rmsd` | `fl` (기본 0.5) | 결과 저장 시 서로 다른 포즈로 취급할 최소 RMSD |
| `num_saved_mins` | `sz` (기본 50) | 저장할 최소 에너지 포즈(클러스터 대표) 최대 개수 |
| `mutation_amplitude` | `fl` (기본 2) | 변이 강도(위치/방향 이동 폭) |
| `local_steps` | `unsigned` | 각 국소 최적화(quasi_newton)에서 허용할 BFGS 스텝 수 |
| `operator()` (단일 결과 반환) | `output_type operator()(model& m, const precalculate_byatom& p, const igrid& ig, const vec& corner1, const vec& corner2, incrementable* increment_me, rng& generator) const` | 탐색을 실행하고 최상위(최저 에너지) 결과 하나만 반환 |
| `operator()` (컨테이너 채움) | `void operator()(model& m, output_container& out, const precalculate_byatom& p, const igrid& ig, const vec& corner1, const vec& corner2, incrementable* increment_me, rng& generator) const` | 탐색을 실행하고 정렬된 결과 목록 전체를 `out`에 채움 |

## 동작 방식
두 `operator()` 중 실제 알고리즘은 컨테이너를 채우는 버전에 구현되어 있으며, 단일 결과 버전은 내부적으로 그것을 호출하고 맨 앞(최저 에너지) 원소만 반환한다. `corner1`/`corner2`는 탐색 상자(search box)의 대각 꼭짓점으로 초기 랜덤 위치 생성에 쓰이고, `increment_me`는 진행률 콜백(`incrementable`)이다. 구체적 반복 로직은 [[Lib-monte_carlo-cpp]]에서 다룬다.

## 의존성
- include: `incrementable.h` — 진행률 콜백 인터페이스, `model.h` — `model`, `precalculate_byatom`, `igrid`, `output_type`, `output_container`, `vec`, `rng` 등 기본 타입.
- 사용하는 파일: `grep -rn "monte_carlo.h"` 결과 `src/lib/monte_carlo.cpp`(자기 구현), `src/lib/parallel_mc.h`(병렬 몬테카를로가 `monte_carlo` 인스턴스를 멤버로 포함)에서 include된다.

## 참고
- [[Lib-monte_carlo-cpp]] — 실제 탐색 루프 구현(변이 → 국소 최적화 → Metropolis 수락).
- [[Lib-parallel_mc-h]], [[Lib-parallel_mc-cpp]] — 이 구조체를 여러 스레드에서 병렬로 실행하는 상위 계층.
- [[Lib-mutate-h]] — 변이 연산을 제공하는 파일.
- [[Lib-quasi_newton-h]] — 각 후보에 적용되는 국소 최적화.
