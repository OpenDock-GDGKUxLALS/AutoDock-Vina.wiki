# `src/lib/precalculate.h`

## 개요
`precalculate.h`는 원자 타입쌍(또는 원자쌍) 별 상호작용 에너지를 거리 `r`에 대한 1차원 조회 테이블로 미리 계산해 두는 `precalculate_element`, `precalculate`, `precalculate_byatom` 세 클래스를 정의한다. `ScoringFunction::eval`을 매 원자쌍마다 직접 호출하면(가우시안, 반발, 소수성 등 여러 potential의 합) 비용이 크므로, 거리 제곱 `r2`를 균일 간격으로 이산화한 테이블에서 값을 보간해 조회하는 방식으로 속도를 높인다. `cache::populate`(그리드를 굽는 과정)와 `non_cache`(실시간 평가) 양쪽 모두 이 클래스를 통해 스코어링 함수 값을 얻는다.

## 주요 구성요소

| 구성요소 | 시그니처 | 역할 |
|---|---|---|
| `class precalculate_element` | - | 한 원자(타입)쌍에 대한 1D 에너지/미분 조회 테이블 |
| `precalculate_element(sz n, fl factor_)` | 생성자 | 테이블 크기 `n`, 스케일 계수 `factor`로 초기화 |
| `eval_fast(fl r2) const` | `fl` | `fast[]` 배열에서 가장 가까운 구간의 평균 에너지 반환(미분 불필요한 고속 경로) |
| `eval_deriv(fl r2) const` | `pr`(에너지, dE/dr 쌍) | `smooth[]`을 선형보간해 에너지와 그 미분(정확히는 dor = d(E)/(dr·r)) 반환 |
| `init_from_smooth_fst` | `void(const flv& rs)` | `smooth[].first`(에너지)로부터 `dor`(미분)와 `fast[]`를 계산 |
| `min_smooth_fst`, `widen_smooth_fst`, `widen` | - | 스코어링 함수를 "넓히는"(smoothing 폭 조정) 후처리 |
| `class precalculate` | - | 원자 **타입** 쌍(삼각행렬)별 `precalculate_element`를 보유 |
| `precalculate(const ScoringFunction& sf, fl v=max_fl, fl factor=32)` | 생성자 | 스코어링 함수를 원자 타입 조합마다 샘플링해 테이블 생성 |
| `eval_fast`, `eval_deriv`, `cutoff_sqr`, `max_cutoff_sqr`, `widen` | - | 조회/설정 API |
| `class precalculate_byatom` | - | 원자 **타입**이 아닌 개별 **원자쌍**(삼각행렬, 원자 수 × 원자 수) 별 테이블 |
| `precalculate_byatom(const ScoringFunction& sf, const model& model, fl v=max_fl, fl factor=32)` | 생성자 | 특정 모델의 원자쌍 각각에 대해 개별 테이블 생성(AD4처럼 원자별 전하가 다른 경우 필요) |

## 동작 방식
`precalculate::precalculate`는 `sf.get_cutoff()`/`get_max_cutoff()`로 유효 거리 범위를 정하고, `m_n = factor * max_cutoff_sqr + 3`개의 이산 구간을 만든다. `triangular_matrix<precalculate_element>`(삼각행렬, `t1 <= t2`만 저장)에 원자 타입 쌍마다 하나씩 `precalculate_element`를 두고, 각 구간의 거리 `rs[i] = sqrt(i/factor)`에서 `sf.eval(t1, t2, rs[i])`를 호출해 `smooth[i].first`(에너지)를 채운다. 이후 `init_from_smooth_fst`가 인접 점들로부터 미분(`dor`)과, `eval_fast`용 평균값(`fast[i] = (smooth[i]+smooth[i+1])/2`)을 계산한다.

`eval_fast(r2)`는 `r2 * factor`를 정수 인덱스로 변환해 `fast[]`를 그대로 반환(가장 저렴한 경로, `non_cache::eval`과 `cache::populate`가 힘 계산이 필요 없을 때 사용). `eval_deriv(r2)`는 인접한 두 `smooth[]` 항목을 선형보간해 에너지와 미분을 함께 반환(BFGS 등 그라디언트 기반 최적화에 필요).

`precalculate_byatom`은 원자 **타입**이 아니라 모델의 개별 **원자**끼리 테이블을 만든다는 점만 다르다(AD4 스코어링의 정전기/탈수화 항처럼 원자별 전하·부피가 달라 타입만으로는 부족한 경우 대비). `sf.eval(atoms[i], atoms[j], rs[k])` 오버로드를 사용한다.

`widen`/`widen_smooth_fst`는 스코어링 함수의 최적 거리 근방을 좌우로 늘려 부드럽게 만드는 후처리로, `min_smooth_fst()`(에너지가 최소인 지점)를 기준으로 `left`/`right` 만큼 구간을 옮기고 재보간한다.

## 의존성
- include: `scoring_function.h`(`ScoringFunction` 클래스, `eval` 호출), `matrix.h`(`triangular_matrix`)
- 전방 선언: `struct model`
- 이 파일을 포함하는 파일: `src/lib/vina.cpp`, `src/lib/vina.h`, `src/lib/cache.cpp`, `src/lib/non_cache.h`, `src/lib/model.cpp`

## 참고
- [[Lib-scoring_function-h]] — 여기서 샘플링하는 `ScoringFunction::eval`
- [[Lib-cache-cpp]] — `populate`에서 `eval_fast` 사용
- [[Lib-non_cache-h]] — `non_cache`가 `precalculate*`를 보유하고 `eval_fast`/`eval_deriv` 호출
