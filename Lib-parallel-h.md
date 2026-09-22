# `src/lib/parallel.h`

## 개요
`parallel.h`는 Vina에서 사용하는 범용 스레드 풀/병렬 반복 템플릿(`parallel_for`, `parallel_iter`)을 제공하는 저수준 동시성 유틸리티 헤더다. 도킹 알고리즘 자체(BFGS, 몬테카를로 변이 등)와는 무관하지만, [[Lib-parallel_mc-cpp]]가 여러 개의 독립 몬테카를로 태스크를 여러 스레드에 분배해 동시에 실행할 때 이 파일의 추상화를 그대로 사용한다.

## 주요 구성요소

| 이름 | 역할 |
|---|---|
| `parallel_for<F, Sync=false>` (일반 템플릿) | 정적 크기 작업(`run(sz size)`)을 `num_threads`개 워커 스레드에 라운드로빈(`i += num_threads`)으로 분배해 처리하는 스레드 풀. `boost::thread_group`을 상속하며 조건변수(`cond`, `busy`)로 동기화 |
| `parallel_for<F, true>` (부분 특수화) | 동기(`Sync=true`) 버전. 작업 인덱스를 하나씩 순차 배분(`get_next()`)하는 방식으로, 스레드가 노는 시간을 줄이는 동적 스케줄링에 가까움 |
| `parallel_iter<F, Container, Input, Sync=false>` | `Container`(예: `boost::ptr_vector`)의 각 원소에 함수 객체 `F`를 적용하는 상위 래퍼. 내부적으로 `parallel_for`를 사용 |
| `parallel_iter::run` | `void run(Container& v)` | 컨테이너 크기만큼 `parallel_for`를 실행하며, 각 인덱스 `i`에 대해 `(*f)(v[i])` 호출 |

## 동작 방식
`parallel_for` 생성자에서 이미 `num_threads`개의 스레드를 생성해 대기시켜 두고(`create_thread`), `run(size)` 호출 시 조건변수로 모든 워커를 깨워 작업을 처리하게 한 뒤, 모든 워커가 끝날 때까지 블로킹 대기한다(스레드 풀 재사용 패턴 — 매 `run()`마다 스레드를 새로 만들지 않음). `parallel_mc.cpp`는 `parallel_iter<parallel_mc_aux, parallel_mc_task_container, parallel_mc_task, true>`를 사용하므로, 동기(`Sync=true`) 버전의 `parallel_for`가 적용되어 태스크들이 동적으로 하나씩 스레드에 배정된다. `parallel_mc_aux::operator()(parallel_mc_task& t)`가 각 태스크에 대해 `monte_carlo`를 실행하는 실제 작업 함수다.

## 의존성
- include: `<vector>`, `common.h`, `<boost/optional.hpp>`, `<boost/thread/thread.hpp>`, `<boost/thread/mutex.hpp>`, `<boost/thread/condition.hpp>`.
- 사용하는 파일: `grep -rn "parallel.h"` 결과 `src/lib/parallel_mc.cpp`에서만 include된다.

## 참고
- [[Lib-parallel_mc-cpp]] — 이 파일의 `parallel_iter`를 사용해 몬테카를로 태스크를 병렬 실행.
- [[Lib-parallel_progress-h]] — 병렬 실행 중 진행률을 스레드-안전하게 집계하는 별도 유틸리티(뮤텍스로 `parallel.h`와 별개로 보호됨).
