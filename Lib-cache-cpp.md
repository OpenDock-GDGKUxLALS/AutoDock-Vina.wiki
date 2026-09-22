# `src/lib/cache.cpp`

## 개요
`cache.cpp`는 `cache.h`에 선언된 XS 원자 타입 기반 그리드 캐시의 구현이다. Vina/Vinardo 스코어링 함수가 실제로 에너지를 계산하는 경로(`eval`, `eval_intra`, `eval_deriv`), `.map` 파일 입출력(`read`, `write`), 그리고 맵 파일 없이 그리드를 직접 채우는 `populate`를 담고 있다.

## 주요 구성요소

| 함수 | 역할 |
|---|---|
| `convert_XS_to_string(sz t)` | XS 원자 타입 열거값을 `"C_H"`, `"N_A"` 등 문자열로 변환(맵 파일명에 사용) |
| `cache::eval` | 리간드 원자마다 XS 타입에 맞는 `grid`를 골라 `grid::evaluate`로 에너지 누적 |
| `cache::eval_intra` | flex 잔기 원자(`!m.is_atom_in_ligand(i)`)만 대상으로 동일한 평가 수행 |
| `cache::eval_deriv` | 위와 같되 그라디언트도 계산하여 `m.minus_forces[i]`에 저장 |
| `cache::is_in_grid` | 수소 제외 모든 이동 원자가 그리드 경계(±margin) 안에 있는지 확인 |
| `cache::are_atom_types_grid_initialized` | 요청된 원자 타입들의 그리드가 초기화됐는지 검사, 누락 시 표준 에러 출력 |
| `read_vina_map` | AutoDock/Vina `.map` 텍스트 포맷 파서(SPACING/NELEMENTS/CENTER 헤더 + 값 목록) |
| `cache::read` | 각 XS 타입별 `.map` 파일 존재 시 `read_vina_map` 호출로 그리드 채움 |
| `cache::write` | 각 그리드를 `.map` 포맷으로 파일에 기록 |
| `cache::populate` | `precalculate`와 `szv_grid`를 이용해 그리드 값을 직접 계산 |

## 동작 방식
**타입 병합**: XS 타입에는 매크로사이클 결합용 `_CG0`~`_CG3` 접미사가 붙은 서브타입이 있는데, `eval`류 함수들은 이를 모두 기본 타입(`XS_TYPE_C_H`, `XS_TYPE_C_P`)으로 매핑해 같은 그리드를 재사용한다. `XS_TYPE_G0~G3`("glue" 타입)는 상호작용 계산에서 완전히 제외(`continue`)된다.

**읽기**: `read_vina_map`은 AutoDock 맵 포맷의 4~6번째 줄(SPACING, NELEMENTS, CENTER)을 파싱해 `grid_dims`를 만들고, 7번째 줄부터 x→y→z 순으로 값을 채운다. `n_voxels`가 홀수면(샘플 포인트 수가 짝수가 되어 오류) 에러 종료한다.

**직접 계산(populate)**: 맵 파일이 없을 때 사용되는 핵심 경로다. 필요한 각 XS 타입에 대해 그리드를 `m_gd`로 `init`한 뒤, `szv_grid_dims(m_gd)`로 3Å 단위 축소 그리드 치수를 만들고 `szv_grid`로 컷오프 반경 내 수용체 원자를 빠르게 조회한다. 각 격자점(probe 좌표)마다 `szv_grid::possibilities`로 주변 원자 후보를 얻고, `cutoff_sqr` 이내 거리인 원자에 대해 `precalculate::eval_fast(type_pair_index, r2)`를 호출해 각 필요 타입의 에너지를 누적, 최종적으로 `m_data(x,y,z)`에 저장한다. 이는 1D 조회 테이블(`precalculate`)을 3D 그리드로 "굽는(bake)" 과정이라 할 수 있다.

## 의존성
- include: `cache.h`, `model.h`, `precalculate.h`
- 이 파일을 포함하는 파일 없음(구현 파일)

## 참고
- [[Lib-cache-h]] — 클래스 선언
- [[Lib-precalculate-h]] — `populate`가 사용하는 `eval_fast`/`cutoff_sqr`
- [[Lib-szv_grid-h]] — `populate`가 사용하는 공간 분할 인덱스
- [[Lib-grid-cpp]] — 삼중선형보간(`evaluate`) 실제 구현
