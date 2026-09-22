# `src/lib/parallel_mc.cpp`

## 개요
`parallel_mc.cpp`는 [[Lib-parallel_mc-h]]에 선언된 `parallel_mc::operator()`의 구현으로, 여러 개의 독립적인 몬테카를로 탐색 태스크를 만들고 스레드 풀에서 실행한 뒤 결과를 하나로 병합한다. Vina가 실제로 "여러 번 반복 도킹"을 수행해 결과 신뢰도를 높이는 부분이 이 파일에 구현되어 있다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `struct parallel_mc_task` | `parallel_mc_task(const model& m_, int seed)` | 하나의 독립 몬테카를로 태스크 상태: 모델 복사본 `m`, 결과 `out`, 전용 난수 생성기 `generator`(시드로 초기화) |
| `parallel_mc_task_container` | `typedef boost::ptr_vector<parallel_mc_task>` | 태스크들의 컨테이너 |
| `struct parallel_mc_aux` | - | 각 태스크에 대해 `monte_carlo::operator()`를 실행하는 함수 객체. `mc`, `p`, `ig`, `corner1`, `corner2`, `pg`(진행률) 포인터를 보관 |
| `parallel_mc_aux::operator()` | `void operator()(parallel_mc_task& t) const` | `(*mc)(t.m, t.out, *p, *ig, *corner1, *corner2, pg, t.generator)` 호출 |
| `merge_output_containers` (2종 오버로드) | `void merge_output_containers(const output_container& in, output_container& out, fl min_rmsd, sz max_size)` / `(const parallel_mc_task_container& many, ...)` | 여러 태스크의 결과를 하나의 컨테이너로 병합하며 RMSD 기준 중복 제거(`add_to_output_container`) 및 정렬 |
| `parallel_mc::operator()` | (헤더와 동일 시그니처) | 태스크 생성 → 병렬 실행 → 결과 병합 전체 흐름 |

## 동작 방식
1. `parallel_progress pp(progress_callback);`로 진행률 객체를 만들고, `display_progress`가 참이면 이를 사용하도록 `parallel_mc_aux_instance`를 구성.
2. `num_tasks`개의 `parallel_mc_task`를 생성하며, 각 태스크는 `random_int(0, 1000000, generator)`로 얻은 서로 다른 시드를 갖는다(태스크 간 탐색이 상관되지 않도록).
3. `pp.init(num_tasks * mc.global_steps)`로 전체 진행량을 설정.
4. `parallel_iter<parallel_mc_aux, parallel_mc_task_container, parallel_mc_task, true> parallel_iter_instance(&parallel_mc_aux_instance, num_threads);`를 만들고 `run(task_container)`을 호출 — [[Lib-parallel-h]]의 범용 병렬 반복기가 `num_threads`개 스레드로 각 태스크에 `parallel_mc_aux`를 적용한다.
5. 모든 태스크가 끝나면 `merge_output_containers(task_container, out, mc.min_rmsd, mc.num_saved_mins)`로 결과를 합친다. 이때 `min_rmsd`는 태스크 수준에서는 무시하고 `merge_output_containers` 내부에서 `min_rmsd = 2`로 재설정해 병합 시 더 느슨한 기준으로 중복 포즈를 제거한다(주석: "perhaps it's necessary to separate min_rmsd during search and during output?").
6. 마지막으로 `out.sort()`로 에너지 순 정렬.

## 의존성
- include: `parallel.h`(범용 병렬 실행 템플릿), `parallel_mc.h`(자기 선언), `coords.h`, `parallel_progress.h`(진행률 표시).
- 사용하는 파일: 이 `.cpp`는 컴파일 단위. `parallel_mc` 타입을 사용하는 상위 코드는 `vina.h`(Vina 최상위 도킹 API)로 추정된다 — 정확한 호출 지점은 `vina.cpp` 확인 필요(해당 파일은 이번 문서화 범위 밖).

## 참고
- [[Lib-parallel_mc-h]] — 구조체 선언.
- [[Lib-monte_carlo-cpp]] — 각 태스크가 실행하는 단일 스레드 탐색 로직.
- [[Lib-parallel-h]] — `parallel_iter`/`parallel_for` 스레드 풀 구현.
- [[Lib-parallel_progress-h]] — 진행률 집계.
- [[Lib-random-cpp]] — 태스크별 시드를 만드는 `random_int`.
