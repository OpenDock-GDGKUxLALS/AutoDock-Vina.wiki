# `src/lib/non_cache.cpp`

## 개요
`non_cache.cpp`는 그리드 없이 원자쌍을 직접 순회해 에너지를 계산하는 `non_cache`의 구현이다. `eval`, `eval_deriv`, `eval_intra`, `within` 네 함수가 거의 동일한 구조(각 리간드 원자 → `szv_grid`로 후보 원자 조회 → 컷오프 내 원자쌍마다 `precalculate` 조회 → `curl`로 포화 처리 → 경계 밖 페널티 합산)를 공유한다.

## 주요 구성요소

| 함수 | 역할 |
|---|---|
| `non_cache::non_cache(...)` | `sgrid(m, szv_grid_dims(gd_), p_->cutoff_sqr())`로 공간 분할 인덱스 구축 |
| `non_cache::eval` | 에너지만 계산(값 반환) |
| `non_cache::eval_deriv` | 에너지 + 그라디언트 계산, `m.minus_forces`에 기록 |
| `non_cache::eval_intra` | flex 잔기 원자(`m.is_atom_in_ligand(i)`가 false인 것)만 대상 |
| `non_cache::within` | 수소를 제외한 모든 원자가 `gd`(탐색 박스) ± margin 안에 있는지 확인 |

## 동작 방식
각 이동 가능 원자 `i`에 대해:
1. XS 타입을 얻고(`t1 >= n`이면 skip), 매크로사이클용 `_CG0~CG3` 서브타입은 기본 타입(`XS_TYPE_C_H`/`XS_TYPE_C_P`)으로 병합, `XS_TYPE_G0~G3`(glue)는 건너뜀 — `cache`/`ad4cache`와 동일한 타입 정규화 규칙.
2. 원자 좌표가 탐색 박스(`gd`) 밖이면 `adjusted_a_coords`를 박스 경계로 클램프하고, 벗어난 거리만큼 `out_of_bounds_penalty`를 누적한 뒤 `slope`를 곱해 스케일링(`eval_deriv`에서는 대응하는 `out_of_bounds_deriv`도 ±1로 설정 후 `slope` 곱).
3. `sgrid.possibilities(adjusted_a_coords)`로 후보 수용체 원자 인덱스 목록을 얻는다(공간 분할로 컷오프 밖 원자를 대부분 미리 배제).
4. 각 후보 원자 `b`와의 거리 제곱 `r2`가 `cutoff_sqr` 미만이면 `get_type_pair_index(atom_type::XS, a, b)`로 타입쌍 인덱스를 구하고, `p->eval_fast(type_pair_index, r2)`(에너지만) 또는 `p->eval_deriv(...)`(에너지+미분)를 호출해 `this_e`(및 `deriv`)에 누적. `r_ba = adjusted_a_coords - b.coords`를 사용하며, 미분 버전에서는 `deriv += e_dor.second * r_ba`로 힘 방향을 구성한다.
5. `curl(this_e, v)` 또는 `curl(this_e, deriv, v)`로 에너지(및 그라디언트)를 포화 처리한 뒤, 경계 밖 페널티를 더해 최종 원자별 에너지를 합산한다.

이 로직은 `cache::populate`가 그리드를 "구울 때" 쓰는 계산과 본질적으로 같은 수식(`precalculate::eval_fast`)을 매 호출마다 실시간으로 수행하는 셈이다. 그리드 캐싱 없이 정확한 원자간 거리로 계산하므로 정밀하지만, 매 평가마다 비용이 더 든다.

## 의존성
- include: `non_cache.h`, `curl.h`(에너지/그라디언트 포화)
- 이 파일을 포함하는 파일 없음(구현 파일)

## 참고
- [[Lib-non_cache-h]] — 클래스 선언
- [[Lib-szv_grid-h]] — `sgrid.possibilities`로 후보 원자를 빠르게 조회하는 공간 분할 인덱스
- [[Lib-precalculate-h]] — `eval_fast`/`eval_deriv`가 참조하는 원자쌍 포텐셜 테이블
- [[Lib-curl-h]] — 에너지 포화 함수
- [[Lib-cache-cpp]] — 같은 원자쌍 포텐셜을 그리드로 미리 계산해두는 대안 경로(`populate`)
