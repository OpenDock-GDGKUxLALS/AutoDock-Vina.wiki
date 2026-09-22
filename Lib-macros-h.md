# `src/lib/macros.h`

## 개요

AutoDock Vina의 코드베이스 전반에는 "0부터 n까지 반복", "벡터의 모든 원소 순회" 같은 패턴이 매우 자주 등장한다. `macros.h`는 이런 반복문을 짧고 일관된 형태로 작성할 수 있도록 하는 전처리기 매크로 모음이다. 표준 라이브러리의 반복자 기반 루프 대신 인덱스 기반 매크로를 사용함으로써, 이 프로젝트 전체(원자 순회, 좌표 계산, 파싱 등)에서 코드 스타일이 통일되어 있다.

## 주요 구성요소

| 매크로 | 설명 |
|---|---|
| `VINA_FOR_IN(i, v)` | `for(std::size_t i = 0; i < v.size(); ++i)`와 동등. 벡터/컨테이너 `v`의 전체 인덱스를 순회 |
| `VINA_FOR(i, n)` | `for(std::size_t i = 0; i < n; ++i)`와 동등. 정수 `n`번 반복 |
| `VINA_U_FOR(i, n)` | 위와 동일하되 인덱스 타입이 `unsigned` |
| `VINA_RANGE(i, a, b)` | `for(std::size_t i = a; i < b; ++i)`. `[a, b)` 구간 반복 |
| `VINA_U_RANGE(i, a, b)` | `VINA_RANGE`의 `unsigned` 버전 |
| `VINA_I_RANGE(i, a, b)` | `VINA_RANGE`의 `int` 버전 |
| `VINA_LOOP_CONST(t, i, v)` / `VINA_LOOP(t, i, v)` | 컨테이너 타입 `t`의 반복자 `i`로 `v`를 순회 (const/non-const) |
| `VINA_SHOW(x)`, `VINA_SHOW_FAST(x)`, `VINA_ESHOW(x)` | 디버깅용: 변수명과 값을 `std::cout`/`std::cerr`로 출력 |

## 동작 방식

`VINA_FOR`/`VINA_FOR_IN`류는 매크로 인자로 받은 크기를 임시 변수 `VINA_MACROS_TMP`에 한 번만 평가해 저장한 뒤 비교에 사용하는 방식으로, 매크로 확장 시 `v.size()`가 매 반복마다 재평가되는 비효율(또는 부작용이 있는 표현식의 중복 평가)을 방지한다. 전역 임시 변수명(`VINA_MACROS_TMP`)을 매크로 안에서 재사용하므로, 중첩된 `VINA_FOR`를 같은 스코프에서 쓸 때는 변수 섀도잉에 주의가 필요하다(실제로는 각 `for`문 자체가 새 스코프를 열기 때문에 중첩 사용은 문제없이 동작한다).

## 의존성

- 별도의 include 없음 (순수 전처리기 매크로 정의).
- 이 파일을 include하는 파일: `src/lib/common.h` (이를 통해 `common.h`를 include하는 사실상 모든 파일에 매크로가 전파됨).

## 참고

- [[Lib-common-h]]: 이 매크로들을 include하여 전체 라이브러리에 노출하는 파일.
- 거의 모든 `.cpp`/`.h` 파일에서 `VINA_FOR`, `VINA_FOR_IN`, `VINA_RANGE`가 사용된다(예: [[Lib-model-cpp]], [[Lib-parse_pdbqt-cpp]]).
