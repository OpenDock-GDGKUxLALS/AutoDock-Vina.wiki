# `example/` 디렉터리

## 개요
`example/`은 Vina의 다양한 사용 시나리오를 실습할 수 있는 튜토리얼 모음이다. 각 하위 디렉터리는 독립된 튜토리얼이며, 보통 `data/`(입력 파일)와 `solution/`(완성된 결과물: 그리드 맵, 도킹 결과 등) 하위 구조를 가진다.

## 주요 구성요소

| 디렉터리 | 다루는 기능 |
|---|---|
| `basic_docking/` | 가장 기본적인 단백질-리간드 도킹. 수용체(1IEP)와 리간드를 받아 Vina/AD4 스코어링으로 도킹하는 전 과정(그리드 맵 생성 `.gpf`/`.glg`/`.fld`/`.map`, 도킹 박스 `.box.pdb`/`.box.txt`, 결과 `*_vina_out.pdbqt`/`*_ad4_out.pdbqt`) |
| `flexible_docking/` | 수용체 곁사슬(side chain) 일부를 유연하게 다루는 도킹 |
| `mulitple_ligands_docking/` | 여러 리간드를 한 번에 배치 도킹 (원문 디렉터리명에 오탈자 "mulitple"가 있음 — 저장소 원본 그대로) |
| `docking_with_macrocycles/` | 고리형(macrocycle) 분자의 유연한 도킹 |
| `hydrated_docking/` | 결합부위 물 분자를 명시적으로 고려하는 수화 도킹 프로토콜 |
| `docking_with_zinc_metalloproteins/` | Zn 금속단백질 도킹. `data/AD4Zn.dat`([[Data-Directory]]) 파라미터 사용 |
| `docking_in_batch` 관련 | 다수의 리간드를 스크립트로 순회하며 배치 도킹 (문서는 `docs/source/docking_in_batch.rst`) |
| `python_scripting/` | Python 바인딩([[Python-vina]])을 이용한 스크립팅 예제 |
| `autodock_scripts/` | AutoDockTools류 보조 스크립트(리간드/수용체 전처리 등으로 추정) |

## 동작 방식
`basic_docking/data/`에는 입력 파일(`1iep_receptorH.pdb`, `1iep_ligand.sdf`)만 있고, `basic_docking/solution/`에는 전체 파이프라인을 실행한 뒤의 산출물이 모두 들어 있다 — 즉 사용자가 튜토리얼을 따라 하다 막히면 정답을 확인할 수 있는 구조다. 이 패턴(`data/` = 입력, `solution/` = 정답)은 대부분의 하위 튜토리얼에서 반복된다.

각 튜토리얼은 `docs/source/`의 대응하는 `.rst` 문서([[Docs-Directory]])와 1:1로 연결된다 (예: `basic_docking/` ↔ `docking_basic.rst`).

## 의존성
- 각 튜토리얼은 `vina`/`vina_split` 실행 파일([[Main-cpp]], [[Split-cpp]]) 또는 Python 바인딩([[Python-vina]])을 사용
- Zn 튜토리얼은 [[Data-Directory]]의 `AD4Zn.dat`에 의존
- 문서화는 [[Docs-Directory]]와 짝을 이룸

## 참고
- 이 노트북 프로젝트(OpenDock)의 3PTB 재도킹 워크플로도 `basic_docking/`과 유사한 구조(수용체/리간드 준비 → 박스 계산 → 도킹 → 결과 확인)를 따른다.
