# `src/lib/bfgs.h`

## 개요
`bfgs.h`는 AutoDock Vina의 국소 최적화(local optimization) 엔진인 BFGS(Broyden–Fletcher–Goldfarb–Shanno) 유사-뉴턴 알고리즘을 템플릿 함수로 구현한 헤더 전용(header-only) 파일이다. Vina의 도킹 과정은 크게 두 단계로 나뉘는데, 몬테카를로 탐색(`monte_carlo`, `parallel_mc`)이 넓은 컨포메이션 공간을 확률적으로 탐색하고, 그 각 단계마다 `bfgs.h`의 BFGS 루틴이 현재 위치에서 에너지가 가장 낮은 방향으로 그래디언트 기반 국소 최적화를 수행한다. 즉 이 파일은 "전역 탐색은 몬테카를로, 그 지점의 정밀화는 BFGS"라는 Vina 최적화 구조의 안쪽 절반을 담당한다.

## 주요 구성요소
모든 함수는 `F`(목적 함수 객체), `Conf`(좌표/자유도 표현), `Change`(그래디언트/변화량 표현)를 템플릿 매개변수로 받는다. Vina 본체에서는 각각 `quasi_newton_aux`, `conf`, `change` 타입이 대입된다.

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `minus_mat_vec_product` | `void minus_mat_vec_product(const flmat& m, const Change& in, Change& out)` | 역헤시안 근사 행렬 `m`과 벡터 `in`의 곱에 음수를 취해 `out`에 저장 (탐색 방향 계산용) |
| `scalar_product` | `fl scalar_product(const Change& a, const Change& b, sz n)` | 두 `Change` 객체의 내적 |
| `bfgs_update` | `bool bfgs_update(flmat& h, const Change& p, const Change& y, const fl alpha)` | BFGS 공식으로 역헤시안 근사 `h`를 갱신 (곡률 조건 `alpha*yp < epsilon_fl`이면 갱신하지 않고 `false` 반환) |
| `line_search` | `fl line_search(F& f, sz n, const Conf& x, const Change& g, const fl f0, const Change& p, Conf& x_new, Change& g_new, fl& f1, int& evalcount)` | Armijo 조건(`c0=0.0001`) 기반 백트래킹 라인 서치. 최대 10회 시도, 매 시도마다 스텝 크기를 절반(`multiplier=0.5`)으로 축소 |
| `set_diagonal` | `void set_diagonal(flmat& m, fl x)` | 행렬 대각선을 `x`로 설정 (초기 역헤시안을 단위행렬로 설정할 때 사용) |
| `subtract_change` | `void subtract_change(Change& b, const Change& a, sz n)` | `b -= a` |
| `bfgs` (메인 함수) | `fl bfgs(F& f, Conf& x, Change& g, const unsigned max_steps, const fl average_required_improvement, const sz over, int& evalcount)` | BFGS 반복 최적화 본체. `x`(컨포메이션)와 `g`(그래디언트)를 입출력으로 받아 최적화된 에너지 값을 반환 |

`typedef triangular_matrix<fl> flmat;` 은 역헤시안 근사를 저장하는 대칭(상삼각) 행렬 타입이다.

## 동작 방식
`bfgs()`는 다음 순서로 진행한다.
1. 역헤시안 근사 `h`를 단위행렬로 초기화.
2. 매 스텝마다 `minus_mat_vec_product`로 탐색 방향 `p = -h*g`를 계산.
3. `line_search`로 Armijo 조건을 만족하는 스텝 크기 `alpha`를 찾고 `x`를 갱신.
4. 그래디언트 변화량 `y = g_new - g`를 구하고, 첫 스텝에서는 `y`, `p`를 이용해 `h`의 스케일을 보정.
5. `bfgs_update`로 `h`를 갱신(곡률 조건 실패 시 갱신 생략).
6. 그래디언트 노름이 `1e-5` 미만이면 조기 종료(수렴 또는 NaN 방지).
7. 최종적으로 최적화 후 에너지가 초기값보다 개선되지 않았다면(NaN 포함) 원래 `x`, `g`, `f0`로 되돌린다.

이 파일은 클래스가 아니라 템플릿 함수 모음이며, 컴파일 시점에 `F`/`Conf`/`Change` 구체 타입으로 인스턴스화된다. 실제 목적 함수 평가(`F::operator()`)는 `quasi_newton.cpp`의 `quasi_newton_aux`가 제공하며, 내부적으로 `model::eval_deriv`를 호출해 에너지와 그래디언트를 동시에 계산한다.

## 의존성
- include: `matrix.h` — `triangular_matrix<fl>` (역헤시안 저장), `fl`, `epsilon_fl` 등 기본 타입/상수 제공.
- 사용하는 파일: `grep -rn "bfgs.h"` 결과 `src/lib/quasi_newton.cpp` 한 곳에서만 직접 include된다. `bfgs()` 템플릿 함수는 그 안에서 `quasi_newton::operator()`를 통해 호출된다.

## 참고
- [[Lib-quasi_newton-h]], [[Lib-quasi_newton-cpp]] — 이 템플릿을 실제 모델에 적용하는 래퍼.
- [[Lib-monte_carlo-cpp]] — BFGS 국소 최적화를 반복 호출하는 상위 탐색 루프.
- 템플릿 헤더이므로 `.cpp` 파일이 없으며, 컴파일 오류나 세부 수치 안정성 이슈는 인스턴스화 지점(`quasi_newton.cpp`)에서 나타난다.
