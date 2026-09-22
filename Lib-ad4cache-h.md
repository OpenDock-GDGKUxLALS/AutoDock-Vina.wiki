# `src/lib/ad4cache.h`

## 개요
`ad4cache.h`는 AutoDock4(AD42) 스코어링 함수를 위한 그리드 캐시 `ad4cache`를 선언한다. `cache`(Vina/Vinardo용)와 거의 동일한 역할을 하지만, AD 원자 타입 체계와 AutoDock4의 `.map` 포맷(정전기 맵 `.e.map`, 탈수화 맵 `.d.map` 포함)을 다룬다는 점이 다르다. 이 클래스 역시 `igrid`를 구현해 도킹 탐색이 그리드 기반 빠른 평가를 사용할 수 있게 한다.

## 주요 구성요소

| 구성요소 | 시그니처 | 역할 |
|---|---|---|
| `struct ad4cache : public igrid` | - | AD 원자 타입 + 정전기/탈수화 그리드를 소유하는 캐시 |
| `ad4cache(fl slope=1e6)` | 생성자 | `m_grids`를 `AD_TYPE_SIZE + 2`개(원자 타입 + 정전기 + 탈수화)로 초기화 |
| `eval` / `eval_intra` / `eval_deriv` | `fl(...) const` | 리간드-수용체 에너지/flex-그리드 에너지/에너지+힘 계산 (igrid 오버라이드) |
| `gd()`, `corner1()`, `corner2()` | - | 그리드 치수 및 모서리 좌표 |
| `is_in_grid` | `bool is_in_grid(const model& m, fl margin=0.0001) const` | 원자들이 그리드 범위 안에 있는지 확인 |
| `is_atom_type_grid_initialized` / `are_atom_types_grid_initialized` | `bool` | 특정/여러 원자 타입(및 정전기, 탈수화) 그리드 초기화 여부 확인 |
| `read` | `void read(const std::string& str)` | AD4 맵 프리픽스로부터 `.map` 파일들 로드 |
| `write` | `void write(const std::string& out_prefix, const szv& atom_types, ...)` | 그리드를 AD4 `.map` 포맷으로 저장 |
| `m_gd`, `m_slope`, `m_grids` | private 멤버 | 그리드 치수, 경계 밖 페널티 기울기, `AD_TYPE_SIZE+2`개 `grid` 벡터 (마지막 2개는 각각 정전기·탈수화용) |

## 동작 방식
`m_grids`의 인덱스 `0..AD_TYPE_SIZE-1`은 원자 타입별(vdW+수소결합 결합) 그리드이고, `AD_TYPE_SIZE`는 정전기(electrostatic) 그리드, `AD_TYPE_SIZE+1`은 탈수화(desolvation) 그리드로 예약되어 있다. 이 구조는 AD4 스코어링 함수가 vdW/HB, 정전기, 탈수화를 서로 다른 물리량(전하 의존 여부 등)으로 계산하기 때문이다. `cache`와 달리 `ad4cache`는 `populate()` 메서드가 없어, AutoDock4가 미리 생성한 `.map` 파일(`AutoGrid` 출력)을 읽는 것을 전제로 한다.

## 의존성
- include: `igrid.h`, `grid.h`, `model.h`, `file.h`, `szv_grid.h`, `common.h`
- 이 파일을 포함하는 파일: `src/lib/vina.h`, `src/lib/ad4cache.cpp`

## 참고
- [[Lib-ad4cache-cpp]] — `eval`/`read`/`write`의 실제 구현
- [[Lib-cache-h]] — Vina/Vinardo용 대응 클래스(XS 타입, `populate` 지원)
- [[Lib-igrid-h]] — 구현하는 추상 인터페이스
- [[Lib-grid-h]] — 개별 그리드의 보간 로직
