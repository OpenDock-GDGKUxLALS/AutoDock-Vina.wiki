# `src/lib/cache.h`

## 개요
`cache.h`는 Vina/Vinardo 스코어링 함수(XS 원자 타입 체계)를 위한 사전 계산 그리드 캐시인 `cache` 클래스를 선언한다. `igrid` 인터페이스를 구현하여 도킹 탐색 중 반복적으로 필요한 리간드-수용체 에너지/힘 평가를 빠른 3D 격자 조회로 대체한다. AutoDock4 맵을 쓰는 `ad4cache`와 짝을 이루는, "Vina식" 스코어링 전용 그리드 캐시다.

## 주요 구성요소

| 구성요소 | 시그니처 | 역할 |
|---|---|---|
| `struct cache : public igrid` | - | XS 원자 타입별 `grid`를 소유하는 캐시 |
| `cache(fl slope=1e6)` | 생성자 | `m_grids`를 `XS_TYPE_SIZE`개 크기로 초기화 |
| `cache(const grid_dims& gd, fl slope=1e6)` | 생성자 | 그리드 치수를 지정하며 초기화 |
| `eval` | `fl eval(const model& m, fl v) const` | 리간드-수용체 상호작용 에너지 (오버라이드) |
| `eval_intra` | `fl eval_intra(model& m, fl v) const` | flex 잔기-그리드 상호작용 에너지 |
| `eval_deriv` | `fl eval_deriv(model& m, fl v) const` | 에너지 + `m.minus_forces` 설정 |
| `gd()` | `grid_dims gd() const` | 그리드 치수 반환 |
| `corner1()` / `corner2()` | `vec` | 그리드 박스의 두 모서리 좌표 |
| `is_in_grid` | `bool is_in_grid(const model& m, fl margin=0.0001) const` | 모델의 모든 (수소 제외) 원자가 그리드 범위 내에 있는지 확인 |
| `is_atom_type_grid_initialized` / `are_atom_types_grid_initialized` | `bool` | 특정(또는 여러) 원자 타입의 그리드가 채워졌는지 확인 |
| `read` | `void read(const std::string& str)` | AutoDock 형식 `.map` 파일들을 읽어 그리드 채움 |
| `write` | `void write(const std::string& out_prefix, const szv& atom_types, ...)` | 그리드를 `.map` 파일로 저장 |
| `populate` | `void populate(const model& m, const precalculate& p, const szv& atom_types_needed)` | `precalculate`와 `szv_grid`를 이용해 그리드를 직접 계산해 채움(맵 파일 없이) |
| `m_gd`, `m_slope`, `m_grids` | private 멤버 | 그리드 치수, 경계 밖 페널티 기울기, `XS_TYPE_SIZE`개의 `grid` 벡터 |

## 동작 방식
`cache`는 XS 원자 타입(`XS_TYPE_C_H`, `XS_TYPE_N_A` 등) 수만큼의 `grid`를 갖고 있으며, 각 그리드는 해당 타입 원자가 수용체 주변 공간의 각 지점에서 받는 에너지를 담는다. 두 가지 경로로 채워질 수 있다: (1) AutoDock Vina의 `.map` 파일(`read`)을 파싱해서 채우거나, (2) `populate()`로 `precalculate`(원자쌍 포텐셜의 1D 조회 테이블)와 `szv_grid`(공간 분할 인덱스)를 이용해 직접 계산한다. `eval`/`eval_intra`/`eval_deriv`는 각 이동 가능 원자의 XS 타입에 대응하는 `grid`를 골라 `grid::evaluate`를 호출해 보간된 에너지를 합산한다(구현은 `cache.cpp` 참고).

## 의존성
- include: `igrid.h`(구현할 인터페이스), `grid.h`(원자 타입별 그리드 저장), `model.h`, `file.h`, `szv_grid.h`
- 전방 선언: `struct precalculate`, `struct model`
- 이 파일을 포함하는 파일: `src/lib/vina.h`, `src/lib/cache.cpp`

## 참고
- [[Lib-cache-cpp]] — `eval`/`read`/`write`/`populate`의 실제 구현
- [[Lib-igrid-h]] — `cache`가 구현하는 추상 인터페이스
- [[Lib-ad4cache-h]] — AD4 스코어링용 대응 클래스
- [[Lib-grid-h]] — 개별 원자 타입 그리드의 보간 로직
- [[Lib-precalculate-h]] — `populate`가 사용하는 원자쌍 포텐셜 테이블
