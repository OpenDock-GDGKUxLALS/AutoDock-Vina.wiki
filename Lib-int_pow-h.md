# `src/lib/int_pow.h`

## 개요
`int_pow.h`는 컴파일 타임에 지수가 고정된 정수 거듭제곱을 계산하는 템플릿 함수 `int_pow<n>`을 제공하는 작은 유틸리티 헤더다. Vina 최적화 엔진 자체(BFGS/몬테카를로)에서 직접 쓰이기보다는, 에너지 함수(potentials) 계산에서 거리의 거듭제곱(예: 반발항의 제곱 등)을 `std::pow`보다 빠르게 계산하기 위한 저수준 도구로 쓰인다. 이 그룹 문서에 포함된 이유는 최적화 루프가 반복적으로 호출하는 에너지/그래디언트 평가(`eval_deriv`)의 성능에 영향을 주는 하부 유틸리티이기 때문이다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `int_pow<n>` (일반) | `template<unsigned n> inline fl int_pow(fl x)` | `int_pow<n-1>(x) * x`로 재귀적으로 정의된 컴파일 타임 거듭제곱 |
| `int_pow<0>` (특수화) | `template<> inline fl int_pow<0>(fl x)` | 재귀 종료 조건, `1` 반환 |

## 동작 방식
템플릿 재귀와 명시적 특수화(`int_pow<0>`)만으로 구성되어 있다. `n`이 컴파일 타임 상수이므로 컴파일러가 `int_pow<3>(x)`를 `x*x*x`처럼 완전히 인라인 전개할 수 있어, 런타임 분기나 `std::pow`의 일반적인 부동소수 지수 계산 오버헤드 없이 거듭제곱을 계산한다. 주석에도 "tests seem to suggest that even for largish n's this optimizes well"이라고 명시되어 있다.

## 의존성
- include: `common.h` — `fl`(부동소수 타입 별칭) 제공.
- 사용하는 파일: `grep -rn "int_pow.h"` 결과 `src/lib/potentials.h`에서만 include된다. BFGS/몬테카를로/quasi_newton 등 이번 문서화 대상 파일들에서는 직접 사용되지 않으며, `potentials.h`가 정의하는 에너지 항(`igrid`/`precalculate_byatom`을 통해 `model::eval_deriv`가 호출하는 함수들) 내부에서 사용되는 것으로 추정된다 — 정확한 호출 지점은 추가 확인 필요.

## 참고
- 이 파일은 최적화 엔진(`bfgs.h`, `monte_carlo.*`, `quasi_newton.*`)과 직접적인 include 관계는 없으며, 에너지 평가 경로를 통해 간접적으로만 연결된다.
- [[Lib-quasi_newton-cpp]] — `int_pow`가 쓰이는 에너지 평가(`model::eval_deriv`)를 호출하는 지점.
