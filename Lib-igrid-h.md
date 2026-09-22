# `src/lib/igrid.h`

## 개요
`igrid.h`는 AutoDock Vina의 스코어링/그리드 계산 계층 전체가 따르는 순수 추상 인터페이스(`igrid`)를 정의한다. Vina는 리간드-수용체 상호작용 에너지를 계산할 때 두 가지 방식(사전 계산된 그리드를 참조하는 방식, 원자쌍을 직접 순회하는 방식)을 모두 지원하는데, 이 서로 다른 구현체들이 동일한 호출 규약을 갖도록 강제하는 역할을 한다. 이를 통해 `model`이나 몬테카를로 탐색 코드는 실제 구현이 `cache`, `ad4cache`, `non_cache` 중 무엇인지 몰라도 동일한 방식으로 에너지와 힘(force)을 계산할 수 있다.

## 주요 구성요소

| 구성요소 | 시그니처 | 역할 |
|---|---|---|
| `struct model` | 전방 선언 | 순환 include를 피하기 위한 forward declaration |
| `struct igrid` | 순수 가상 클래스 | 그리드/비그리드 스코어링 구현체들의 공통 인터페이스 |
| `igrid::eval` | `virtual fl eval(const model& m, fl v) const = 0` | 리간드-수용체 간 상호작용 에너지를 계산 (m.coords 필요) |
| `igrid::eval_intra` | `virtual fl eval_intra(model& m, fl v) const = 0` | flex 잔기(수용체 측 유연 영역)와 그리드 간 상호작용만 계산 |
| `igrid::eval_deriv` | `virtual fl eval_deriv(model& m, fl v) const = 0` | 에너지와 함께 힘(그라디언트)을 계산하여 `m.minus_forces`에 기록 |

`v`는 소위 "curl" 파라미터로, 에너지가 너무 커질 때 부드럽게 상한을 씌우는 데 쓰인다(각 구현체의 `curl()` 호출 참고).

## 동작 방식
`igrid`는 순수 가상 함수 3개만 선언하고 어떤 로직도 담지 않는다. 실제 동작은 이 인터페이스를 상속하는 세 구현체에 있다:
- `cache` — Vina/Vinardo 스코어링 함수용 사전 계산 그리드
- `ad4cache` — AutoDock4(AD42) 스코어링 함수용 사전 계산 그리드
- `non_cache` — 그리드를 만들지 않고 `szv_grid`로 인접 원자만 찾아 직접 쌍별 포텐셜을 평가하는 방식

이 세 클래스 중 어느 것을 쓰든 호출부(`model`, `quasi_newton`, `monte_carlo` 등)는 `igrid&` 또는 `igrid*` 타입으로만 다루므로 다형성을 통해 스코어링 백엔드를 교체할 수 있다.

## 의존성
- include: `common.h` (기본 타입 `fl`, `sz` 등)
- 이 파일을 포함하는 파일: `src/lib/cache.h`, `src/lib/non_cache.h`, `src/lib/ad4cache.h` (모두 `igrid`를 상속), `src/lib/model.h` (모델이 `igrid&`를 참조하기 위해)

## 참고
- [[Lib-cache-h]], [[Lib-ad4cache-h]], [[Lib-non_cache-h]] — 이 인터페이스의 세 구현체
- 구현체가 세 개뿐이므로 새로운 스코어링 백엔드를 추가하려면 이 인터페이스의 3개 메서드를 모두 구현해야 한다.
