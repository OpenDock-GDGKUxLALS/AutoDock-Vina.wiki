# `src/lib/curl.h`

## 개요
`curl.h`는 스코어링 함수가 반환하는 에너지 값이 지나치게 커지는 것을 막기 위한 "curl"(완만한 포화, saturating) 처리를 제공하는 템플릿 함수 모음이다. Vina 스코어링에서 두 원자가 매우 가까워지면 반발(vdW repulsion) 항이 무한히 커질 수 있는데, 이를 그대로 최적화에 사용하면 몬테카를로/BFGS 탐색이 불안정해진다. `curl`은 에너지 상한 `v`를 기준으로 값이 부드럽게 수렴하도록 눌러주는 역할을 한다. `grid`, `cache`, `non_cache` 등 거의 모든 에너지 평가 경로 끝에서 호출된다.

## 주요 구성요소

| 함수 | 시그니처 | 역할 |
|---|---|---|
| `curl` (템플릿, 그라디언트 포함) | `template<typename T> void curl(fl& e, T& deriv, fl v)` | 에너지 `e`와 그라디언트 `deriv`(`fl` 또는 `vec`)를 상한 `v` 기준으로 함께 스케일링 |
| `curl` (에너지만) | `inline void curl(fl& e, fl v)` | 그라디언트 없이 에너지 `e`만 스케일링(힘 계산이 필요 없는 경로용) |

두 함수 모두 `#if 1` 블록 아래에 있는 "완만한(soft) curl" 버전이 실제로 컴파일되며, `#else` 아래의 "hard curl"(단순 클리핑) 버전은 비활성화되어 있다.

## 동작 방식
활성화된 구현은 `e > 0 && not_max(v)`일 때만 동작한다(즉 에너지가 양수이고 `v`가 "무한대"가 아닐 때만 curl을 적용). 스케일 계수 `tmp = v / (v + e)`를 계산해 `e *= tmp`로 에너지를 줄이고, 그라디언트가 있는 버전은 `deriv *= tmp^2`로 함께 축소한다. `v`가 0에 가까우면(`< epsilon_fl`) `tmp = 0`으로 처리해 에너지를 0으로 만든다. 이 방식은 `e`가 커질수록 `tmp`가 0에 가까워져 최종 에너지가 `v` 근처로 asymptotic하게 수렴하는, 미분 가능한 포화 함수 역할을 한다. `non_cache::eval`/`eval_deriv`/`eval_intra`와 `grid::evaluate_aux`가 각 원자쌍(또는 그리드 포인트) 에너지 계산 직후 이 함수를 호출해 상한 `v`(보통 `max_fl` 또는 특정 임계값)로 결과를 다듬는다.

## 의존성
- include: `common.h` (`fl`, `not_max`, `epsilon_fl`, `sqr` 등)
- 이 파일을 포함하는 파일: `src/lib/grid.h`, `src/lib/non_cache.cpp`, `src/lib/model.cpp`

## 참고
- [[Lib-grid-h]] — `evaluate_aux`에서 curl 적용
- [[Lib-non_cache-cpp]] — `eval`/`eval_deriv`/`eval_intra`에서 원자쌍마다 curl 적용
- 순수 헤더 전용(inline/template) 유틸리티로 별도의 `.cpp`가 없다.
