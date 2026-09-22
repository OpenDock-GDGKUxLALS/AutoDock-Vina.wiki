# `src/lib/mutate.cpp`

## 개요
`mutate.cpp`는 [[Lib-mutate-h]]에 선언된 `mutate_conf`의 구현이다. 리간드(및 유연 잔기)의 자유도(위치, 방향, 각 이면각) 중 하나를 균등한 확률로 골라 무작위로 변형시켜, 몬테카를로 탐색이 매 스텝마다 사용할 새로운 후보 컨포메이션을 만든다.

## 주요 구성요소

| 이름 | 시그니처 | 역할 |
|---|---|---|
| `count_mutable_entities` | `sz count_mutable_entities(const conf& c)` | 변이 가능한 "항목" 총 개수를 센다. 리간드마다 위치(1) + 방향(1) + 이면각 개수, 유연 잔기마다 이면각 개수를 합산 |
| `mutate_conf` | `void mutate_conf(conf& c, const model& m, fl amplitude, rng& generator)` | `count_mutable_entities`로 전체 항목 수를 구하고 그중 하나를 균등하게 무작위 선택해 해당 항목만 변이 |

## 동작 방식
1. `count_mutable_entities`로 전체 변이 가능 항목 수(`mutable_entities_num`)를 계산. 0이면 즉시 반환(변이할 게 없음).
2. `random_int(0, mutable_entities_num-1, generator)`로 어떤 항목을 변이할지 인덱스 `which`를 뽑는다.
3. 리간드들을 순회하며 `which`를 줄여나가는(선형 탐색) 방식으로 대상 항목을 찾는다.
   - `which == 0`: 리간드의 강체 위치(`rigid.position`)에 `amplitude * random_inside_sphere(generator)`를 더함(위치 변이, 반경 `amplitude`인 구 내부 무작위 이동).
   - 그다음 `which == 0`: 방향 변이. 자이레이션 반지름 `gr = m.gyration_radius(i)`로 스케일링한 회전 벡터를 `quaternion_increment`로 방향에 반영(반지름이 매우 작으면 변이를 건너뜀).
   - 그다음 `which < torsions.size()`: 해당 이면각을 `random_fl(-pi, pi, generator)`로 완전히 재설정(이면각은 점진적 변화가 아니라 통째로 재추출).
4. 리간드 순회 후에도 대상을 못 찾았으면 유연 잔기(`c.flex`)의 이면각을 동일한 방식으로 재설정.

위치·방향 변이는 `amplitude`에 비례한 "작은 이동"이지만, 이면각 변이는 `[-pi, pi]` 전체 범위에서 다시 뽑는 "큰 점프"라는 점이 특징이다. 이는 몬테카를로 탐색이 국소적 미세조정과 전역적 재배열을 동시에 시도하도록 설계된 부분이다.

## 의존성
- include: `mutate.h`(자기 선언). 내부적으로 `random_int`, `random_inside_sphere`, `random_fl`([[Lib-random-h]]), `quaternion_increment`([[Lib-quaternion-h]]), `model::gyration_radius` 사용.
- 사용하는 파일: 이 `.cpp`는 컴파일 단위. `mutate_conf`를 호출하는 곳은 [[Lib-monte_carlo-cpp]] (`monte_carlo::operator()` 내부)뿐이다.

## 참고
- [[Lib-mutate-h]] — 함수 선언.
- [[Lib-monte_carlo-cpp]] — 매 몬테카를로 스텝마다 `mutate_conf`를 호출하는 곳.
- [[Lib-random-h]], [[Lib-random-cpp]] — 무작위성 생성 유틸리티.
- [[Lib-quaternion-h]], [[Lib-quaternion-cpp]] — 방향 변이에 사용되는 사원수 증분 연산.
- [[Lib-conf-h]] — 변이 대상 자료구조(`conf`, `ligand_conf` 등).
