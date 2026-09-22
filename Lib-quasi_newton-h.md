# `src/lib/quasi_newton.h`

## 개요
`quasi_newton.h`는 BFGS 템플릿 알고리즘(`bfgs.h`)을 Vina의 실제 도킹 모델(`model`, `precalculate_byatom`, `igrid`)에 연결하는 얇은 래퍼 구조체 `quasi_newton`을 선언한다. 몬테카를로 탐색 루프(`monte_carlo`)가 임의로 변이(mutate)시킨 컨포메이션을 이 구조체에 넘기면, 내부적으로 BFGS 국소 최적화를 수행해 에너지가 낮은 안정된 포즈로 정밀화한다. 즉 전역 탐색과 국소 최적화 사이의 인터페이스 역할을 한다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `struct quasi_newton` | - | BFGS 국소 최적화 실행기 |
| `max_steps` | `unsigned max_steps` (기본값 1000) | BFGS 반복 최대 스텝 수 |
| `average_required_improvement` | `fl average_required_improvement` (기본값 0.0) | (선언만 존재, 실제 `bfgs()`에 전달되나 내부 로직에서 직접 종료 조건으로 사용되지는 않음 — 정확한 동작은 추가 확인 필요) |
| `operator()` | `void operator()(model& m, const precalculate_byatom& p, const igrid& ig, output_type& out, change& g, const vec& v, int& evalcount) const` | 주어진 컨포메이션 `out.c`를 BFGS로 최적화하고 결과 에너지를 `out.e`에 기록. `g`는 그래디언트 버퍼(호출 전 올바른 크기로 준비되어 있어야 함) |

## 동작 방식
`quasi_newton`은 상태를 거의 갖지 않는(스텝 수 설정값만 보유) 함수 객체이며, 실제 로직은 `quasi_newton.cpp`에 구현되어 있다. 동작 흐름은 다음과 같다: 내부에서 `quasi_newton_aux`라는 보조 함수 객체를 생성해 `model`, `precalculate_byatom`, `igrid`, `vec`(가중치 `v`)를 캡처한 뒤, `bfgs.h`의 `bfgs()` 템플릿 함수에 `(aux, out.c, g, max_steps, average_required_improvement, 10, evalcount)`로 전달한다. `bfgs()`는 `aux`를 목적 함수로 호출하며 에너지·그래디언트를 평가하고 컨포메이션을 갱신한다.

## 의존성
- include: `model.h` — `model`, `precalculate_byatom`, `igrid`, `output_type`, `change`, `vec` 등 도킹 모델 전반의 타입을 제공.
- 사용하는 파일: `grep -rn "quasi_newton.h"` 결과 `src/lib/quasi_newton.cpp`(자기 자신의 구현), `src/lib/monte_carlo.cpp`(전역 탐색 루프에서 국소 최적화 단계로 사용), `src/lib/vina.h`(Vina 최상위 API에서 사용)에서 include된다.

## 참고
- [[Lib-quasi_newton-cpp]] — 이 구조체의 실제 구현.
- [[Lib-bfgs-h]] — 내부에서 호출하는 BFGS 알고리즘 템플릿.
- [[Lib-monte_carlo-cpp]] — 이 구조체를 반복 호출하는 몬테카를로 루프.
