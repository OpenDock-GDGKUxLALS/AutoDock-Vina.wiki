# `src/lib/szv_grid.h`

## 개요
`szv_grid.h`는 3D 공간을 균일한 셀(브릭)로 나누고 각 셀에 "이 셀의 컷오프 반경 내에 있을 수 있는 수용체 원자 인덱스 목록"을 미리 계산해 두는 공간 분할(spatial partitioning) 자료구조 `szv_grid`를 선언한다. Vina 스코어링에서 모든 원자쌍 거리를 매번 전수 계산(O(N*M))하면 느리므로, `cache::populate`와 `non_cache::eval*`가 공통으로 이 자료구조를 이용해 컷오프 밖 원자를 미리 걸러내고 인접 후보만 순회하도록 최적화한다.

## 주요 구성요소

| 구성요소 | 시그니처 | 역할 |
|---|---|---|
| `struct szv_grid` | - | 공간을 셀로 나눈 인덱스 구조 |
| `szv_grid()` | 기본 생성자 | 빈 객체 |
| `szv_grid(const model& m, const grid_dims& gd, fl cutoff_sqr)` | 생성자 | 모델의 격자 원자들을 셀에 배치 |
| `possibilities` | `const szv& possibilities(const vec& coords) const` | 주어진 좌표가 속한 셀의 원자 인덱스 후보 목록 반환 |
| `average_num_possibilities` | `fl average_num_possibilities() const` | 셀당 평균 후보 원자 수(디버깅/성능 확인용) |
| `m_data` | `array3d<szv>` (private) | 각 셀마다 원자 인덱스 벡터(`szv`)를 저장하는 3D 배열 |
| `m_init`, `m_range` | `vec` (private) | 그리드 시작 좌표, 전체 범위 |
| `index_to_coord` | `vec index_to_coord(sz i, sz j, sz k) const` (private) | 셀 인덱스 → 실공간 좌표 변환 |
| `szv_grid_dims(const grid_dims& gd)` | 프리 함수 | 원래 탐색 박스 치수를 셀 크기 약 3Å 단위로 축소한 `grid_dims` 생성 |

## 동작 방식
생성자는 우선 `brick_distance_sqr`(brick.h)로 그리드 전체 박스와의 거리가 `cutoff_sqr` 미만인 수용체 원자만 `relevant_indexes`로 추려낸다. 이후 모든 셀 `(x,y,z)`를 순회하며, 각 관련 원자에 대해 해당 셀의 박스와 원자 사이 거리가 `cutoff_sqr` 미만이면 그 원자 인덱스를 셀의 `szv`(원자 인덱스 벡터)에 추가한다. 이렇게 한 원자가 여러 인접 셀에 중복 등록될 수 있다(컷오프 반경이 셀 크기보다 크기 때문).

`possibilities(coords)`는 좌표를 셀 인덱스로 변환한 뒤 해당 셀의 미리 계산된 후보 목록을 그대로 반환한다 — 실행 시점에는 순수 조회(O(1))만 수행한다.

`szv_grid_dims`는 원래 탐색 박스를 "약 3Å" 크기의 셀로 나누도록 `n_voxels`를 계산하는 헬퍼로, `cache::populate`와 `non_cache` 생성자 모두 이 함수로 셀 그리드 치수를 얻는다.

## 의존성
- include: `model.h`(원자/그리드 원자 접근), `grid_dim.h`(`grid_dims` 타입), `array3d.h`(3D 배열 컨테이너)
- 이 파일을 포함하는 파일: `src/lib/szv_grid.cpp`, `src/lib/cache.h`, `src/lib/non_cache.h`, `src/lib/ad4cache.h`

## 참고
- [[Lib-szv_grid-cpp]] — 생성자와 `possibilities`의 실제 구현
- [[Lib-brick-h]] — 셀-원자 거리 계산에 쓰이는 기하 유틸리티
- [[Lib-cache-cpp]] — `populate`에서 이 구조를 이용해 그리드를 채움
- [[Lib-non_cache-cpp]] — `eval*`에서 이 구조로 인접 원자 후보를 조회
