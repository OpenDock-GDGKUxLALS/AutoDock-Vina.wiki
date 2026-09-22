# `src/lib/non_cache.h`

## 개요
`non_cache.h`는 그리드를 사전 계산하지 않고 원자쌍을 직접 순회하며 에너지를 평가하는 `non_cache` 클래스를 선언한다. `cache`/`ad4cache`가 3D 격자에 값을 미리 구워두고 보간으로 조회하는 반면, `non_cache`는 매 평가마다 공간 분할 자료구조(`szv_grid`)로 인접 수용체 원자를 찾아 `precalculate`의 1D 조회 테이블로 실제 원자쌍 거리 기반 에너지를 계산한다. 격자를 만들 필요가 없어 메모리/초기화 비용이 적고, 특히 로컬 최적화(refine) 등 그리드 해상도 오차가 문제될 수 있는 상황에서 사용된다.

## 주요 구성요소

| 구성요소 | 시그니처 | 역할 |
|---|---|---|
| `struct non_cache : public igrid` | - | 그리드 없이 직접 원자쌍 포텐셜을 평가하는 스코어링 백엔드 |
| `non_cache()` | 기본 생성자 | 빈 객체 생성 |
| `non_cache(const model& m, const grid_dims& gd_, const precalculate* p_, fl slope_)` | 생성자 | 모델, 탐색 박스 치수, 사전 계산 포텐셜, 경계 밖 페널티 기울기로 초기화 |
| `eval` | `virtual fl eval(const model& m, fl v) const` | 리간드-수용체 에너지 |
| `eval_intra` | `virtual fl eval_intra(model& m, fl v) const` | flex 잔기-리간드 내부 상호작용 에너지 |
| `eval_deriv` | `virtual fl eval_deriv(model& m, fl v) const` | 에너지 + `m.minus_forces` 계산 |
| `within` | `bool within(const model& m, fl margin = 0.0001) const` | 모든 원자가 탐색 박스 범위 내에 있는지 확인 |
| `slope` | `fl` (public) | 박스 경계를 벗어난 원자에 대한 페널티 기울기 |
| `sgrid` | `szv_grid` (private) | 공간 분할 인덱스(브릭 그리드) |
| `gd` | `grid_dims` (private) | 탐색 박스 치수 |
| `p` | `const precalculate*` (private) | 원자쌍 타입별 포텐셜 조회 테이블 |

## 동작 방식
생성자에서 `sgrid`를 `szv_grid_dims(gd_)`(3Å 단위로 축소된 치수)와 `p_->cutoff_sqr()`로 초기화해, 이후 각 리간드 원자 주변에서 컷오프 반경 내 후보 수용체 원자를 빠르게 조회할 수 있게 한다. 실제 에너지 계산 로직(원자쌍 순회, 경계 페널티, curl 적용)은 `non_cache.cpp`에 있다. `virtual` 키워드가 붙어 있지만 `igrid`의 순수 가상 함수를 오버라이드하는 것이며, `non_cache` 자체를 다시 상속하는 클래스는 이 코드베이스에 없다.

## 의존성
- include: `igrid.h`(구현할 인터페이스), `szv_grid.h`(공간 분할 인덱스), `precalculate.h`(원자쌍 포텐셜 조회)
- 이 파일을 포함하는 파일: `src/lib/vina.h`, `src/lib/non_cache.cpp`

## 참고
- [[Lib-non_cache-cpp]] — `eval`/`eval_deriv`/`eval_intra`/`within`의 실제 구현
- [[Lib-igrid-h]] — 구현하는 추상 인터페이스
- [[Lib-cache-h]], [[Lib-ad4cache-h]] — 그리드 기반 대안 구현
- [[Lib-szv_grid-h]] — 공간 분할 인접 원자 조회
- [[Lib-precalculate-h]] — 원자쌍 포텐셜의 1D 조회 테이블
