# `src/lib/conf.h`

## 개요
`conf.h`는 Vina 최적화 엔진이 다루는 "컨포메이션(자유도 벡터)"과 "그 변화량(그래디언트/변위)"을 표현하는 핵심 자료구조들을 정의한다. `bfgs.h`의 `Conf`/`Change` 템플릿 매개변수가 실제로 대입되는 타입이 바로 이 파일의 `conf`와 `change`이며, 몬테카를로의 변이(`mutate_conf`)와 무작위 초기화(`randomize`)도 이 구조체들의 메서드로 구현되어 있다. 즉 이 파일은 최적화 엔진이 조작하는 "상태" 그 자체를 정의하는 파일이다.

## 주요 구성요소

| 이름 | 역할 |
|---|---|
| `struct scale` | 위치/방향/이면각 각각에 대한 스케일 계수(`position`, `orientation`, `torsion`) 묶음 |
| `struct conf_size` | 리간드별/유연잔기별 이면각 개수(`szv ligands`, `szv flex`)를 담고 `num_degrees_of_freedom()`으로 전체 자유도 계산(각 리간드당 위치3+방향3=6 추가) |
| `struct rigid_change` / `rigid_conf` | 강체(리간드 전체)의 위치·방향 변화량/상태. `rigid_conf`는 `increment`, `randomize`, `too_close`, `mutate_position`, `mutate_orientation`, `generate`, `apply`(좌표 변환) 등을 제공 |
| `struct ligand_change` / `ligand_conf` | 리간드 하나의 강체 변화량/상태 + 이면각들(`flv torsions`) |
| `struct residue_change` / `residue_conf` | 유연 잔기 하나의 이면각 변화량/상태 |
| `struct change` | 전체 시스템(모든 리간드 + 유연 잔기)의 그래디언트/변위 벡터. `operator()(sz index)`로 평탄화된 인덱스 접근, `num_floats()`로 전체 실수 성분 개수 반환 |
| `struct conf` | 전체 시스템의 컨포메이션(좌표) 벡터. `increment`, `randomize`, `too_close`류 비교, `generate_internal`/`generate_external` 등 제공 |
| `struct output_type` | 도킹 결과 하나: 컨포메이션 `c`, 에너지 `e`, 상하한(`lb`,`ub`), 세부 에너지 항(`intra`,`inter`,`conf_independent`,`unbound`,`total`), 좌표 `coords` |
| `output_container` | `typedef boost::ptr_vector<output_type>` — 결과 모음, `operator<`로 에너지 오름차순 정렬 지원 |
| 자유 함수들 | `torsions_set_to_null`, `torsions_increment`, `torsions_randomize`, `torsions_too_close`, `torsions_generate` 등 이면각 벡터 조작 유틸 |

## 동작 방식
`change`와 `conf`는 서로 짝을 이루는 구조다: `conf::increment(const change& c, fl factor)`가 BFGS의 `x_new.increment(p, alpha)` 호출(라인 서치에서)과 `bfgs()`의 반복 갱신에 그대로 대응한다. `change::operator()(sz index)`와 `num_floats()`는 `bfgs.h`의 `scalar_product`, `minus_mat_vec_product` 등이 `Change`를 마치 하나의 평탄한 벡터처럼 다룰 수 있게 해주는 인터페이스다(위치 3성분 + 방향 3성분 + 이면각들을 순서대로 이어붙인 형태). `rigid_conf::increment`에서 방향은 `quaternion_increment`로 갱신되며 정규화는 하지 않는다(주석: 반올림 오차가 매우 느리게 누적됨을 테스트로 확인). `conf::randomize`, `rigid_conf::randomize`는 몬테카를로 탐색의 초기 컨포메이션 생성에 쓰인다.

## 의존성
- include: `<boost/ptr_container/ptr_vector.hpp>`(`output_container`), `quaternion.h`(`qt`, `quaternion_increment` 등 방향 표현), `random.h`(`rng`, `random_fl`, `random_in_box` 등 무작위 생성).
- 사용하는 파일: `grep -rn "conf.h"` 결과 `src/lib/coords.h`, `src/lib/vina.h`, `src/lib/tree.h`에서 include된다. 또한 [[Lib-mutate-cpp]], [[Lib-monte_carlo-cpp]], [[Lib-quasi_newton-cpp]] 등이 `model.h`를 통해 간접적으로 `conf`/`change`/`output_type`을 사용한다.

## 참고
- [[Lib-bfgs-h]] — `Conf`/`Change` 템플릿 매개변수 자리에 `conf`/`change`가 대입되어 최적화됨.
- [[Lib-quaternion-h]] — 방향 표현 및 증분 연산.
- [[Lib-mutate-cpp]] — `conf`를 변이시키는 로직.
- [[Lib-monte_carlo-h]] — `output_type`, `output_container`를 탐색 결과로 사용.
