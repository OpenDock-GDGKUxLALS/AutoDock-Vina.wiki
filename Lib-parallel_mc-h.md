# `src/lib/parallel_mc.h`

## 개요
`parallel_mc.h`는 [[Lib-monte_carlo-h]]의 단일 스레드 몬테카를로 탐색을 여러 개의 독립적인 탐색("태스크")으로 병렬 실행하는 `parallel_mc` 구조체를 선언한다. Vina는 하나의 리간드에 대해 여러 번(기본 8회) 독립적인 몬테카를로 탐색을 수행해 국소 최솟값에 갇히는 문제를 완화하는데, 이 파일은 그 여러 실행을 스레드로 나누어 처리하는 상위 오케스트레이션 계층이다.

## 주요 구성요소

| 이름 | 타입/시그니처 | 역할 |
|---|---|---|
| `struct parallel_mc` | - | 병렬 몬테카를로 실행기 |
| `mc` | `monte_carlo` | 각 태스크가 실행할 단일 몬테카를로 탐색 설정(파라미터 포함) |
| `num_tasks` | `sz` (기본 8) | 독립적으로 실행할 몬테카를로 탐색 횟수 |
| `num_threads` | `sz` (기본 1) | 실제 사용할 워커 스레드 수 |
| `display_progress` | `bool` (기본 true) | 진행률 표시 여부 |
| `operator()` | `void operator()(const model& m, output_container& out, const precalculate_byatom& p, const igrid& ig, const vec& corner1, const vec& corner2, rng& generator, std::function<void(double)>* progress_callback) const` | `num_tasks`개의 독립 몬테카를로 태스크를 생성해 `num_threads`개 스레드로 실행하고, 결과를 하나의 `output_container`로 병합 |

## 동작 방식
구체적인 태스크 생성, 스레드 분배, 결과 병합 로직은 [[Lib-parallel_mc-cpp]]에 구현되어 있다. 이 헤더는 인터페이스만 정의하며, 각 태스크가 서로 다른 시드(`generator`에서 파생된 난수)로 독립적인 `model` 복사본에 대해 `monte_carlo`를 실행하도록 설계되어 있다.

## 의존성
- include: `monte_carlo.h` — `monte_carlo`, `output_container`, `precalculate_byatom`, `igrid`, `vec`, `rng` 등.
- 사용하는 파일: `grep -rn "parallel_mc.h"` 결과 `src/lib/vina.h`(Vina 최상위 API가 도킹 실행 시 사용), `src/lib/parallel_mc.cpp`(자기 구현)에서 include된다.

## 참고
- [[Lib-parallel_mc-cpp]] — 실제 스레드 분배 및 결과 병합 구현.
- [[Lib-monte_carlo-h]] — 각 태스크가 실행하는 단일 몬테카를로 탐색.
- [[Lib-parallel-h]] — 범용 병렬 반복 유틸리티(`parallel_iter`, `parallel_for`)를 제공하며 이 구조체가 내부적으로 사용.
- [[Lib-parallel_progress-h]] — 다중 스레드 진행률 집계에 사용.
