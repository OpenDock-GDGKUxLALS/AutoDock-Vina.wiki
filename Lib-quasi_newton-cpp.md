# `src/lib/quasi_newton.cpp`

## 개요
`quasi_newton.cpp`는 [[Lib-quasi_newton-h]]에서 선언된 `quasi_newton::operator()`의 구현과, BFGS가 목적 함수로 요구하는 함수 객체 `quasi_newton_aux`를 정의한다. Vina의 최적화 엔진에서 "모델 상태 갱신 + 에너지/그래디언트 평가"와 "BFGS 반복"을 연결하는 접착 코드로, 몬테카를로가 제안한 각 후보 컨포메이션을 실제로 국소 최적화하는 지점이다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `struct quasi_newton_aux` | - | BFGS의 목적 함수 `F` 역할을 하는 함수 객체. `model*`, `precalculate_byatom*`, `igrid*`, `vec v`(항별 가중치)를 보관 |
| `quasi_newton_aux::operator()` | `fl operator()(const conf& c, change& g)` | 주어진 컨포메이션 `c`로 모델을 갱신(`m->set(c)`)한 뒤 `m->eval_deriv(*p, *ig, v, g)`로 에너지를 계산하고 그래디언트를 `g`에 채워 반환 |
| `quasi_newton::operator()` | `void operator()(model& m, const precalculate_byatom& p, const igrid& ig, output_type& out, change& g, const vec& v, int& evalcount) const` | `quasi_newton_aux`를 생성해 `bfgs()`에 넘기고, 최적화가 끝나면 모델을 최종 컨포메이션으로 한 번 더 갱신하고 결과 에너지를 `out.e`에 저장 |

## 동작 방식
1. `quasi_newton_aux aux(&m, &p, &ig, v);`로 목적 함수 객체를 생성한다.
2. `fl res = bfgs(aux, out.c, g, max_steps, average_required_improvement, 10, evalcount);`를 호출해 `bfgs.h`의 템플릿 알고리즘을 실행한다. 이 과정에서 `aux(c, g)`가 반복 호출되며 매번 `model::set()`으로 좌표를 갱신하고 `model::eval_deriv()`로 에너지·그래디언트를 계산한다.
3. BFGS가 끝나면 `m.set(out.c)`로 모델을 최종 컨포메이션 상태로 한 번 더 맞추고, `out.e = res`로 결과 에너지를 기록한다.

이 파일은 몬테카를로의 "제안(mutate) → 국소 최적화(quasi_newton) → 수락/거부(Metropolis)" 사이클에서 가운데 단계를 정확히 수행하는 부분이다.

## 의존성
- include: `quasi_newton.h`(자기 선언), `bfgs.h`(BFGS 템플릿 알고리즘).
- 간접 의존: `model.h`(quasi_newton.h를 통해) — `model::set`, `model::eval_deriv`, `conf`, `change`, `output_type` 사용.
- 사용하는 파일: 이 `.cpp`는 컴파일 단위이므로 다른 파일에서 include되지 않는다(빌드 시스템에서 `.o`로 링크). 상위에서 `quasi_newton` 타입을 사용하는 곳은 [[Lib-monte_carlo-cpp]].

## 참고
- [[Lib-quasi_newton-h]] — 구조체 선언 및 멤버 설명.
- [[Lib-bfgs-h]] — 실제 BFGS 반복 로직.
- [[Lib-monte_carlo-cpp]] — 이 구조체를 호출하는 상위 몬테카를로 루프.
