# `src/lib/monte_carlo.cpp`

## 개요
`monte_carlo.cpp`는 [[Lib-monte_carlo-h]]에 선언된 `monte_carlo::operator()`의 실제 구현이다. Vina의 전역 탐색 루프 — "무작위 변이 → BFGS 국소 최적화 → Metropolis 기준 수락/거부 → 결과 저장" — 를 한 스레드(단일 실행 경로)에서 수행하며, 몬테카를로 탐색과 국소 최적화가 실제로 맞물리는 지점이다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `monte_carlo::operator()` (단일 반환) | `output_type operator()(...)` | 내부적으로 컨테이너 버전을 호출한 뒤 `tmp.front()` (최저 에너지 결과)를 반환 |
| `metropolis_accept` | `bool metropolis_accept(fl old_f, fl new_f, fl temperature, rng& generator)` | Metropolis 기준: 에너지가 낮아지면 무조건 수락, 아니면 `exp((old_f-new_f)/temperature)` 확률로 수락 |
| `monte_carlo::operator()` (컨테이너 채움) | `void operator()(model& m, output_container& out, ...)` | 실제 탐색 루프 본체 |

## 동작 방식
1. 그래디언트 버퍼 `change g(s)`, 초기 컨포메이션 `output_type tmp(s, 0)`을 만들고 `tmp.c.randomize(corner1, corner2, generator)`로 초기 위치를 무작위 배치한다.
2. `quasi_newton_par.max_steps = local_steps;`로 국소 최적화기를 준비한다.
3. `global_steps`번 반복:
   - `increment_me`가 있으면 진행률을 증가시키고, `max_evals` 초과 시 조기 종료.
   - 현재 후보 `candidate = tmp`를 복사한 뒤 `mutate_conf(candidate.c, m, mutation_amplitude, generator)`로 변이시킨다([[Lib-mutate-cpp]] 참고).
   - `quasi_newton_par(m, p, ig, candidate, g, hunt_cap, evalcount)`로 BFGS 국소 최적화를 수행 (이때는 `hunt_cap`이라는 완화된 가중치를 사용해 계산 비용을 줄임).
   - 첫 스텝이거나 `metropolis_accept`를 통과하면 `tmp = candidate`로 수락.
   - 수락된 후보가 지금까지의 최저 에너지(`best_e`)보다 낮거나 저장소가 아직 다 차지 않았으면, `authentic_v`(사실상 무한대 가중치, 캡 없는 "진짜" 에너지)로 한 번 더 정밀 최적화를 수행하고 `add_to_output_container`로 결과 컨테이너에 추가한다(최소 RMSD `min_rmsd` 이상 차이 나는 포즈만 별도로 저장, 최대 `num_saved_mins`개).
4. 종료 후 `out`이 비어있지 않고 정렬(`out.front().e <= out.back().e`)되어 있음을 검증한다.

`hunt_cap`과 `authentic_v`를 구분해 사용하는 이유는, 탐색 중간 단계에서는 에너지 항을 캡핑해 저렴하게 평가하고, 유망한 후보만 골라 정확한(캡 없는) 에너지로 재평가하는 2단계 전략을 쓰기 때문이다.

## 의존성
- include: `monte_carlo.h`(자기 선언), `coords.h`(좌표 관련 유틸, `add_to_output_container` 등 추정 — 정확한 동작은 추가 확인 필요), `mutate.h`(변이 함수), `quasi_newton.h`(국소 최적화기).
- 사용하는 파일: 이 `.cpp`는 컴파일 단위이며 다른 곳에서 include되지 않는다. `monte_carlo` 구조체를 사용하는 상위 코드는 [[Lib-parallel_mc-cpp]] (`parallel_mc_aux::operator()`에서 `(*mc)(...)` 호출)이다.

## 참고
- [[Lib-monte_carlo-h]] — 구조체 선언 및 파라미터 설명.
- [[Lib-mutate-cpp]] — `mutate_conf`의 구현.
- [[Lib-quasi_newton-cpp]] — 여기서 호출하는 BFGS 국소 최적화.
- [[Lib-parallel_mc-cpp]] — 이 단일 스레드 루프를 여러 태스크로 병렬 실행하는 상위 계층.
