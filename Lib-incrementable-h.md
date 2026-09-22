# `src/lib/incrementable.h`

## 개요
`incrementable.h`는 진행률 카운터를 위한 최소한의 추상 인터페이스 `incrementable`을 정의하는 아주 작은 헤더다. 몬테카를로/병렬 몬테카를로 탐색이 오래 걸리는 반복 작업이기 때문에, 탐색 루프는 매 스텝마다 이 인터페이스를 통해 "한 스텝 진행했다"는 신호만 보내고, 그 신호를 실제로 어떻게 표시할지(진행 막대, 콜백 등)는 구현체(`parallel_progress`)에 위임한다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `struct incrementable` | `virtual void operator++() = 0;` | 순수 가상 함수 하나만 갖는 추상 베이스 클래스. "증가시킬 수 있는" 무언가를 표현하는 최소 인터페이스 |

## 동작 방식
이 인터페이스 자체에는 로직이 없다. [[Lib-monte_carlo-cpp]]의 탐색 루프에서 `if(increment_me) ++(*increment_me);` 형태로 호출되며, 실제 구현체인 [[Lib-parallel_progress-h]]의 `parallel_progress`가 이를 상속해 스레드-안전하게 진행률을 누적하고 필요하면 콜백을 호출한다. 이런 의존성 역전(탐색 루프는 구체 타입을 모르고 인터페이스만 앎) 덕분에 `monte_carlo`는 진행률 표시 방식과 완전히 분리되어 재사용 가능하다.

## 의존성
- include: 없음(외부 include 없이 순수 인터페이스만 정의).
- 사용하는 파일: `grep -rn "incrementable.h"` 결과 `src/lib/monte_carlo.h`(포인터 매개변수 타입으로 사용), `src/lib/parallel_progress.h`(`parallel_progress`가 상속)에서 include된다.

## 참고
- [[Lib-monte_carlo-h]], [[Lib-monte_carlo-cpp]] — `incrementable*`을 진행률 콜백으로 받아 사용.
- [[Lib-parallel_progress-h]], [[Lib-parallel_progress-cpp]] — 이 인터페이스의 구체 구현체.
