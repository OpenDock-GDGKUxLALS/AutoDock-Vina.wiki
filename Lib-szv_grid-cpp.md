# `src/lib/szv_grid.cpp`

## 개요
`szv_grid.cpp`는 공간 분할 인덱스 `szv_grid`의 생성자, 조회 함수(`possibilities`), 축소 그리드 치수 계산 함수(`szv_grid_dims`)의 실제 구현이다. Vina가 컷오프 반경 내 원자쌍만 골라 계산하도록 지원하는, 성능에 직결되는 전처리 단계를 담당한다.

## 주요 구성요소

| 함수 | 역할 |
|---|---|
| `szv_grid::szv_grid(const model& m, const grid_dims& gd, fl cutoff_sqr)` | 셀별 원자 후보 목록 구축 |
| `szv_grid::average_num_possibilities` | 모든 셀의 후보 원자 수 평균 계산 |
| `szv_grid::possibilities` | 좌표를 셀 인덱스로 변환해 해당 셀의 후보 목록 반환 |
| `szv_grid::index_to_coord` | 셀 인덱스 → 실공간 좌표 |
| `szv_grid_dims(const grid_dims& gd)` | 탐색 박스를 약 3Å 셀 단위로 나눈 `grid_dims` 생성 |

## 동작 방식
생성자는 먼저 `m_init`/`m_range`를 `gd`로부터 설정하고, `m.atom_typing_used()`(현재 스코어링 함수의 원자 타입 체계)에 해당하는 원자 타입 수(`nat`) 미만의 타입을 가진 격자 원자 중 `brick_distance_sqr(m_init, end, a.coords) < cutoff_sqr`인 것만 `relevant_indexes`로 추려 불필요한 원자를 조기에 제외한다.

이후 3중 루프로 모든 셀 `(x,y,z)`를 돌며, 각 관련 원자에 대해 그 셀의 박스(`index_to_coord(x,y,z)` ~ `index_to_coord(x+1,y+1,z+1)`)와 원자 사이 거리가 `cutoff_sqr` 미만이면 `m_data(x,y,z).push_back(i)`로 등록한다. 이는 O(셀 수 × 관련 원자 수)로, 전체 원자 수가 많아도 `relevant_indexes`로 먼저 줄여둔 덕에 비용이 제한된다.

`possibilities(coords)`는 `coords`를 `(coords - m_init) * dim / range`로 셀 인덱스로 변환(`fl_to_sz`로 정수화 및 범위 클램프)한 뒤 해당 셀의 `szv`(원자 인덱스 벡터)를 상수 참조로 반환한다. `assert`로 좌표가 그리드 범위(± `epsilon_fl`) 안에 있는지 검증한다.

`szv_grid_dims`는 각 축의 길이를 3(Å)으로 나눠 셀 개수를 정하되 최소 1개는 되도록 한다(`n_int < 1 ? 1 : n_int`). 이 "3Å 셀" 크기는 코드 주석에 "3A preferred size"로 명시된 경험적 선택값이다.

## 의존성
- include: `szv_grid.h`, `brick.h`(셀-원자 거리 계산)
- 이 파일을 포함하는 파일 없음(구현 파일)

## 참고
- [[Lib-szv_grid-h]] — 클래스 선언
- [[Lib-brick-h]] — `brick_distance_sqr` 정의
- [[Lib-cache-cpp]], [[Lib-non_cache-cpp]] — 이 구조를 사용하는 상위 스코어링 로직
- [[Lib-grid_dim-h]] — `grid_dims` 타입
