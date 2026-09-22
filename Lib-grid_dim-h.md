# `src/lib/grid_dim.h`

## 개요
`grid_dim.h`는 3차원 그리드의 각 축(x, y, z)에 대한 범위와 해상도를 표현하는 작은 값 타입 `grid_dim`과, 세 축을 묶은 배열 타입 `grid_dims`를 정의한다. AutoDock Vina의 그리드 기반 스코어링(`grid`, `cache`, `ad4cache`, `szv_grid`)은 모두 도킹 탐색 공간(박스)을 이 `grid_dims`로 기술하므로, 이 파일은 그리드 관련 모든 코드가 공유하는 가장 기초적인 데이터 구조를 제공한다.

## 주요 구성요소

| 구성요소 | 시그니처 | 역할 |
|---|---|---|
| `struct grid_dim` | 멤버: `fl begin`, `fl end`, `sz n_voxels` | 한 축의 시작/끝 좌표와 복셀(voxel) 개수 |
| `grid_dim::span()` | `fl span() const` | `end - begin`, 즉 축의 전체 길이 반환 |
| `grid_dim::enabled()` | `bool enabled() const` | `n_voxels > 0`인지 확인 |
| `typedef grid_dims` | `boost::array<grid_dim, 3>` | x, y, z 세 축의 `grid_dim`을 묶은 타입 |
| `eq(grid_dim, grid_dim)` / `eq(grid_dims, grid_dims)` | 프리 함수 | 부동소수점 허용 오차를 감안한 비교 |
| `print(grid_dims, ostream)` | 프리 함수 | 디버깅용 출력 |
| `grid_dims_begin` / `grid_dims_end` | `vec` 반환 | 그리드의 시작 모서리/끝 모서리를 `vec`으로 변환 |

## 동작 방식
`grid_dim`은 로직이 거의 없는 순수 데이터 구조다. `n_voxels`는 구간(interval)의 개수를 의미하며, 실제 샘플링 포인트 개수는 `n_voxels + 1`이다(이 관례는 `grid::init`, `cache::read`, `ad4cache::read` 등에서 반복적으로 등장한다). `boost::serialization`을 지원하여 `.map` 파일이나 캐시를 바이너리로 직렬화할 때 사용된다. `grid_dims`는 3축을 담는 고정 크기 배열이며, `szv_grid_dims()`(szv_grid.cpp)처럼 다른 함수들이 이를 바탕으로 축소/변형된 그리드 치수를 생성한다.

## 의존성
- include: `boost/array.hpp` (`boost::array` 사용), `common.h` (`fl`, `sz`, `vec`, `VINA_FOR_IN` 등 기본 타입/매크로)
- 이 파일을 포함하는 파일: `src/lib/szv_grid.h`, `src/lib/grid.h`, `src/lib/model.h`

## 참고
- [[Lib-grid-h]] — `grid_dims`를 받아 실제 3D 격자를 초기화(`grid::init`)
- [[Lib-szv_grid-h]] — `grid_dims`를 3Å 단위로 재구성한 축소 그리드를 사용
- [[Lib-igrid-h]] — `grid_dims`를 사용하는 `cache`/`ad4cache`의 상위 인터페이스
