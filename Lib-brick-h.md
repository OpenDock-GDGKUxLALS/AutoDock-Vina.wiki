# `src/lib/brick.h`

## 개요
`brick.h`는 축 정렬 직육면체(axis-aligned box, "brick")와 한 점 사이의 최근접점/거리 제곱을 계산하는 짧은 인라인 유틸리티 함수 모음이다. Vina의 공간 분할 자료구조인 `szv_grid`가 각 셀(브릭)과 원자 사이의 거리를 빠르게 판정할 때 사용하며, 근본적으로는 어떤 원자가 특정 그리드 셀의 컷오프 반경 안에 들어오는지 판정하는 데 쓰이는 기하 보조 함수다.

## 주요 구성요소

| 함수 | 시그니처 | 역할 |
|---|---|---|
| `closest_between` | `inline fl closest_between(fl begin, fl end, fl x)` | 1차원 구간 `[begin, end]` 안에서 `x`에 가장 가까운 값을 반환(클램핑) |
| `brick_closest` | `inline vec brick_closest(const vec& begin, const vec& end, const vec& v)` | 3차원 박스 `[begin, end]`에서 점 `v`에 가장 가까운 점을 축별로 계산 |
| `brick_distance_sqr` | `inline fl brick_distance_sqr(const vec& begin, const vec& end, const vec& v)` | 박스와 점 `v` 사이의 유클리드 거리 제곱(박스 내부면 0) |

## 동작 방식
`closest_between`은 단순 클램프 연산(`x`가 `begin`보다 작으면 `begin`, `end`보다 크면 `end`, 아니면 `x` 그대로)이다. `brick_closest`는 이 클램프를 x, y, z 세 축에 각각 적용해 박스 표면(또는 내부)에서 점 `v`에 가장 가까운 점을 얻는다. `brick_distance_sqr`는 그 최근접점과 `v` 사이의 `vec_distance_sqr`(common.h에 정의)를 계산한다. 점이 박스 내부에 있으면 거리는 0이 된다. `szv_grid`의 생성자는 이 함수로 "이 원자가 이 셀의 컷오프 반경 안에 들어올 수 있는가"를 빠르게 걸러내는 pruning에 사용한다(정확한 원자-원자 거리 계산 전에 저렴한 박스-점 거리로 후보를 좁힘).

## 의존성
- include: `common.h` (`fl`, `vec`, `vec_distance_sqr`, `VINA_FOR_IN` 등)
- 이 파일을 포함하는 파일: `src/lib/szv_grid.cpp`

## 참고
- [[Lib-szv_grid-h]] — 이 브릭 거리 함수들을 이용해 공간 분할 그리드를 구축
- 단순 인라인 함수 모음이라 별도의 `.cpp` 구현 파일이 없다.
