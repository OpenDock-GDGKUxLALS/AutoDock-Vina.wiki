# `src/lib/array3d.h`

## 개요

AutoDock Vina는 결합 부위 주변 공간을 격자(grid)로 나누어 각 격자점에서의 상호작용 에너지를 미리 계산해두는 방식(사전계산 그리드, precalculated grid map)으로 탐색 속도를 높인다. `array3d.h`는 이러한 3차원 격자 데이터를 담는 범용 템플릿 컨테이너 `array3d<T>`를 정의한다. `cache`/`ad4cache`(그리드 기반 점수 계산)와 `szv_grid`(공간 분할 인덱스)가 이 컨테이너를 기반으로 만들어진다.

## 주요 구성요소

| 이름 | 설명 |
|---|---|
| `checked_multiply(sz i, sz j)` / `checked_multiply(sz i, sz j, sz k)` | 정수 오버플로를 검사하며 곱셈을 수행. 오버플로가 발생하면 `std::bad_alloc`을 던져 잘못된 크기의 배열 할당을 방지 |
| `array3d<T>` | 3차원 배열 템플릿 클래스. 내부적으로 `std::vector<T> m_data`에 1차원으로 펼쳐 저장 |
| `array3d()` / `array3d(sz i, sz j, sz k)` | 기본 생성자(크기 0) / 지정 크기로 생성(내부적으로 `checked_multiply`로 안전하게 크기 계산 후 `m_data` 할당) |
| `dim0()`, `dim1()`, `dim2()`, `dim(sz i)` | 각 축의 크기 조회 |
| `resize(sz i, sz j, sz k)` | 크기 재조정(기존 데이터는 보존하지 않음 — "essentially garbled"라고 주석에 명시) |
| `operator()(sz i, sz j, sz k)` (const/non-const) | 3차원 인덱스로 원소 접근. `m_data[i + m_i*(j + m_j*k)]`로 1차원 인덱스 계산 |

## 동작 방식

`array3d<T>`는 3차원 인덱스 `(i, j, k)`를 `i + m_i*(j + m_j*k)` 공식으로 1차원 인덱스에 매핑하는 전형적인 flatten 방식의 다차원 배열이다(첫 번째 축이 가장 빠르게 변하는 열 우선 유사 레이아웃). 크기 계산 시 `checked_multiply`를 사용해 `i*j*k`가 `sz`(size_t) 범위를 넘어 랩어라운드(wrap-around)되는 것을 방지하는데, 이는 매우 큰 격자를 설정했을 때 조용히 잘못된 크기의 배열이 할당되는 사고를 막기 위한 방어적 코딩이다. `boost::serialization`을 지원해 사전계산된 그리드를 파일로 캐시하거나 병렬 프로세스 간 전달하는 데 쓰일 수 있다.

## 의존성

- `common.h`: `sz` 타입, `boost::serialization` 관련 include를 위해 include.
- `<exception>`: `std::bad_alloc`을 던지기 위해 include.
- 이 파일을 include하는 파일: `src/lib/grid.h`, `src/lib/szv_grid.h`.

## 참고

- [[Lib-matrix-h]]: 유사한 목적(다차원 데이터 보관)의 2차원/삼각행렬 컨테이너.
- 실제 사용처인 `grid.h`/`cache.h`(에너지 그리드), `szv_grid.h`(공간 분할 인덱스)는 이번 문서화 대상 범위 밖이라 상세 내용은 추가 확인 필요.
