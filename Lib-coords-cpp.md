# `src/lib/coords.cpp`

## 개요

[[Lib-coords-h]]에서 선언한 RMSD 계산 및 결과 컨테이너 관리 함수들의 실제 구현이다. AutoDock Vina의 탐색 루프는 무작위로 생성한 후보 자세들을 반복적으로 평가하는데, 서로 거의 같은 자세가 결과 목록에 중복으로 쌓이지 않도록 이 파일의 로직이 유사도 기준으로 결과를 걸러내고 에너지가 더 낮은(더 좋은) 쪽을 남긴다.

## 주요 구성요소

| 시그니처 | 설명 |
|---|---|
| `fl rmsd_upper_bound(const vecv& a, const vecv& b)` | `a[i]`와 `b[i]`의 거리 제곱 합을 원자 수로 나눈 뒤 제곱근을 취해 RMSD를 계산. `a.size() == b.size()`를 `VINA_CHECK`로 강제 |
| `std::pair<sz, fl> find_closest(const vecv& a, const output_container& b)` | `b`의 모든 원소에 대해 `rmsd_upper_bound(a, b[i].coords)`를 계산하여 최솟값과 그 인덱스를 반환. `b`가 비어 있으면 `(b.size(), max_fl)` 반환 |
| `void add_to_output_container(output_container& out, const output_type& t, fl min_rmsd, sz max_size)` | 아래 "동작 방식" 참고 |

## 동작 방식

`add_to_output_container()`의 핵심 로직:
1. `find_closest()`로 기존 결과 중 `t`와 가장 가까운 것을 찾는다.
2. 그 거리(`closest_rmsd.second`)가 `min_rmsd`보다 작으면 "사실상 같은 자세"로 간주하고, `t`의 에너지가 더 낮으면(`t.e < out[...].e`) 그 자리를 `t`로 교체한다.
3. 비슷한 결과가 없으면, 컨테이너가 아직 `max_size`보다 작을 때는 새로 추가(`push_back`)하고, 이미 가득 찼으면 가장 에너지가 나쁜 마지막 원소(`out.back()`)보다 `t`가 더 좋을 때만 교체한다.
4. 마지막으로 `out.sort()`를 호출해 에너지 기준으로 정렬 상태를 유지한다.

이 방식은 사실상 "에너지 기준 정렬 + 유사 자세 중복 제거"를 겸하는 간단한 grid-free 클러스터링이다.

## 의존성

- `coords.h`: 이 파일이 구현하는 함수들의 선언을 가져오기 위해 include (이를 통해 `conf.h`, `atom.h`도 간접 포함).
- 이 파일을 include하는 다른 파일은 없음(구현 전용 `.cpp`이므로 컴파일 단위로만 사용됨).

## 참고

- [[Lib-coords-h]]: 이 구현의 선언부.
- 정확한 `output_type`/`output_container`의 내부 구조는 `conf.h`에 있으며, 본 문서 세트의 문서화 대상이 아니므로 추가 확인 필요.
