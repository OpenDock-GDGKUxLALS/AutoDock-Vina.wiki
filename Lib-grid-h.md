# `src/lib/grid.h`

## 개요
`grid.h`는 단일 원자 타입에 대한 3차원 사전 계산(precomputed) 에너지 그리드를 표현하는 `grid` 클래스를 정의한다. AutoDock Vina/Vinardo/AD4 스코어링 함수 모두, 리간드-수용체 상호작용 에너지를 매 원자쌍마다 직접 계산하는 대신 격자점(grid point)에 미리 계산해 둔 값을 삼중선형보간(trilinear interpolation)으로 조회함으로써 탐색 속도를 크게 높인다. `grid`는 이 격자 하나(특정 원자 타입, 예: 탄소-소수성)에 대한 3D 배열과 좌표 변환, 보간·미분 계산 로직을 캡슐화한 최소 단위다.

## 주요 구성요소

| 구성요소 | 시그니처 | 역할 |
|---|---|---|
| `class grid` | - | 하나의 원자 타입에 대한 3D 에너지 그리드 |
| `m_init`, `m_range`, `m_factor_inv` | `vec` 멤버 | 그리드 시작 좌표, 각 축의 전체 범위, 격자 간격의 역수 |
| `m_data` | `array3d<fl>` | 실제 격자점 에너지 값 저장소 |
| `grid()` / `grid(const grid_dims&)` | 생성자 | 기본 초기화 또는 `grid_dims`로 즉시 `init` 호출 |
| `init` | `void init(const grid_dims& gd)` | 치수(`grid_dims`)에 맞춰 `m_data`를 리사이즈하고 좌표 변환 계수 계산 |
| `index_to_argument` | `vec index_to_argument(sz x, sz y, sz z) const` | 격자 인덱스 → 실제 공간 좌표 변환 |
| `initialized` | `bool initialized() const` | 그리드가 실제로 채워졌는지(치수 > 0) 확인 |
| `evaluate` (2종 오버로드) | `fl evaluate(const vec& location, fl slope, fl c) const` / `..., vec& deriv) const` | 임의 좌표에서 보간된 에너지(및 옵션으로 그라디언트) 반환 |
| `evaluate_aux` (private) | `fl evaluate_aux(const vec& location, fl slope, fl v, vec* deriv) const` | 실제 삼중선형보간과 경계 밖 페널티 계산을 담당하는 내부 구현 |
| `serialize` (private, boost) | 템플릿 | 그리드를 바이너리로 (역)직렬화(`.map`이 아닌 캐시 파일용) |

## 동작 방식
`init()`은 `grid_dims`의 각 축에서 `n_voxels + 1`개의 샘플 포인트로 `m_data`를 리사이즈하고, 실제 공간 좌표와 격자 인덱스 간 스케일 계수(`m_factor`, `m_factor_inv`)를 계산한다. `evaluate_aux`가 핵심 로직으로, 주어진 좌표 `location`을 격자 인덱스 공간으로 변환(`s = (location - m_init) * m_factor`)한 뒤:
1. 좌표가 그리드 범위를 벗어나면(`s[i] < 0` 또는 `>= m_dim_fl_minus_1[i]`) 벗어난 정도(`miss`)를 기록하고 `slope * miss`만큼 선형 페널티를 더한다(경계를 넘어간 원자를 그리드 안으로 끌어당기는 효과).
2. 좌표를 감싸는 8개 격자점(`f000`~`f111`)의 값을 읽어 표준 삼중선형보간으로 에너지 `f`를 계산한다.
3. `deriv`가 요청되면 보간 함수의 해석적 편미분으로 그라디언트를 계산하고, `curl()`(`curl.h`)로 에너지 상한 `v`에 맞춰 그라디언트를 함께 스케일링한다.
4. 최종적으로 `curl(f, v)`(또는 그라디언트 버전)을 적용한 값에 경계 페널티를 더해 반환한다.

이 그리드 자체는 Vina/AD4 어느 스코어링 함수인지 알지 못하며, `cache`(Vina/Vinardo용 XS 원자 타입별)와 `ad4cache`(AD4용 AD 원자 타입별 + 정전기/탈수화)가 `std::vector<grid>`로 여러 개를 소유하며 원자 타입마다 하나씩 매핑해 사용한다.

## 의존성
- include: `array3d.h`(3D 배열 컨테이너), `grid_dim.h`(`grid_dims` 타입), `curl.h`(에너지 포화 처리), `file.h`
- 이 파일을 포함하는 파일: `src/lib/cache.h`, `src/lib/ad4cache.h`

## 참고
- [[Lib-grid-cpp]] — `init`/`evaluate_aux`의 실제 구현
- [[Lib-cache-h]], [[Lib-ad4cache-h]] — `grid`를 원자 타입별로 여러 개 소유하는 상위 클래스
- [[Lib-grid_dim-h]] — `grid_dims` 정의
- [[Lib-curl-h]] — 에너지/그라디언트 포화 처리 함수
