# `data/` 디렉터리

## 개요
`data/`에는 **AutoDock4(AD4) 스코어링 함수**가 사용하는 원자 파라미터 데이터 파일 2개가 들어 있다. Vina 자체 스코어링 함수는 파라미터를 코드에 내장하지만([[Lib-atom_constants-h]] 참고), AD4 스코어링 함수를 쓸 때는(`--scoring ad4` 옵션) 이 파일들에서 반데르발스 반지름, 결합 에너지 well-depth 같은 힘장(force field) 파라미터를 읽어온다.

## 주요 구성요소
| 파일 | 역할 |
|---|---|
| `AD4_parameters.dat` | AutoDock4 힘장의 기본 원자 타입별 파라미터(반데르발스 반지름 Rii, well depth epsilon, 용매화(solvation) 파라미터 등) |
| `AD4Zn.dat` | 아연(Zn) 금속이온 결합 부위를 다루기 위한 확장 파라미터. 금속단백질(zinc metalloprotein) 도킹에 쓰인다 |

## 동작 방식
[[Lib-ad4cache-h]]/[[Lib-ad4cache-cpp]]가 AD4 스코어링 함수를 위한 그리드 캐시를 만들 때, 또는 [[Lib-vina-cpp]]의 AD4 관련 초기화 경로에서 이 데이터 파일들의 파라미터를 참조해 원자쌍 상호작용 에너지를 계산한다. 정확한 로딩 지점(하드코딩된 상대경로인지, 설치 시점에 지정하는지)은 `src/lib` 코드에서 추가 확인이 필요하다.

이 데이터는 `example/docking_with_zinc_metalloproteins/`([[Example-Directory]])처럼 아연 함유 단백질을 AD4 스코어링으로 도킹하는 예제와 직접 연결된다.

## 의존성
- AD4 스코어링 경로([[Lib-ad4cache-h]], [[Lib-ad4cache-cpp]], [[Lib-scoring_function-h]])에서 참조
- `example/docking_with_zinc_metalloproteins/`의 워크플로에서 사용

## 참고
- Vina 자체 스코어링 함수(기본값)는 이 파일들을 쓰지 않고 파라미터가 코드에 내장돼 있다 — [[Lib-atom_constants-h]], [[Lib-potentials-h]] 참고
- 아연 도킹 예제는 [[Example-Directory]]
