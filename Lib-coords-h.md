# `src/lib/coords.h`

## 개요

AutoDock Vina의 탐색(search) 알고리즘(몬테카를로 등)은 여러 후보 결합 자세(pose)를 생성하고, 이들이 서로 얼마나 비슷한지(RMSD)를 비교해 결과 목록을 정리(clustering/필터링)해야 한다. `coords.h`는 좌표 집합 간 RMSD 계산과, 탐색 결과를 담는 컨테이너(`output_container`)에 새 결과를 추가할 때 기존 결과와 유사도를 비교해 병합/치환하는 함수들을 선언하는 헤더다. 실제 구현은 [[Lib-coords-cpp]]에 있다.

## 주요 구성요소

| 시그니처 | 설명 |
|---|---|
| `fl rmsd_upper_bound(const vecv& a, const vecv& b)` | 두 좌표 집합 간 RMSD 상한값 계산 (원자 순서가 1:1로 대응한다고 가정) |
| `std::pair<sz, fl> find_closest(const vecv& a, const output_container& b)` | 좌표 집합 `a`와 가장 가까운(RMSD가 가장 작은) 결과를 `output_container b`에서 찾아 그 인덱스와 거리를 반환 |
| `void add_to_output_container(output_container& out, const output_type& t, fl min_rmsd, sz max_size)` | 새로운 결과 `t`를 결과 컨테이너 `out`에 추가. 기존 결과와 유사(`min_rmsd` 이내)하면 더 나은 에너지 값으로 치환하고, 그렇지 않으면 새로 추가하되 `max_size`를 넘지 않도록 관리 |

## 동작 방식

이 헤더는 함수 선언만 담고 있으며, `output_container`/`output_type`은 `conf.h`에서 정의된다(탐색 결과 하나하나가 좌표, 에너지 등을 담은 `output_type`이고, 이들의 정렬된 컨테이너가 `output_container`). Vina의 몬테카를로 탐색이 새 후보를 찾을 때마다 `add_to_output_container()`를 호출해 결과 풀을 유지·정리하는 흐름을 지원한다.

## 의존성

- `conf.h`: `output_container`, `output_type` 등 결과 타입을 사용하기 위해 include.
- `atom.h`: `atomv` 등 원자 벡터 타입을 위해 include(직접 사용은 크지 않지만 좌표-원자 연계를 위해 포함).
- 이 파일을 include하는 파일: `src/lib/vina.h`, `src/lib/monte_carlo.cpp`, `src/lib/coords.cpp`, `src/lib/parallel_mc.cpp`.

## 참고

- [[Lib-coords-cpp]]: 이 헤더에 선언된 함수들의 실제 구현.
- [[Lib-model-h]]: `vecv`(좌표 벡터)를 실제로 보관하는 모델 구조.
