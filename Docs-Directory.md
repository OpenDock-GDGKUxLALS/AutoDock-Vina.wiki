# `docs/` 디렉터리 — Sphinx 문서

## 개요
`docs/`는 [readthedocs.org](https://autodock-vina.readthedocs.io)에 배포되는 공식 매뉴얼의 소스다. Sphinx(reStructuredText) 기반이며, 빌드 설정은 저장소 루트의 [[Readthedocs-yml]]이 지정한다.

## 주요 구성요소
`docs/source/` 아래 `.rst` 파일들이 실제 매뉴얼 콘텐츠이며 `index.rst`의 `toctree`로 목차가 구성된다.

| 파일 | 내용 |
|---|---|
| `index.rst` | 매뉴얼 첫 페이지. 프로젝트 소개, 설치/기여 방법, 전체 목차(toctree) |
| `introduction.rst` | Vina의 설계 철학 소개 — 사용자가 내부 구현이나 쿼터니언 같은 고급 수학을 몰라도 되게 설계됐고, 멀티코어를 활용해 AutoDock4보다 훨씬 빠르다는 점을 강조 |
| `installation.rst` | pip/conda를 통한 설치 방법 |
| `docking_requirements.rst` | 도킹에 필요한 입력(수용체/리간드 구조, 결합 부위 지정 등) |
| `docking_basic.rst` | 기본 도킹 튜토리얼. `example/basic_docking/`([[Example-Directory]])와 짝 |
| `docking_flexible.rst` | 유연한 수용체 도킹. `example/flexible_docking/`과 짝 |
| `docking_multiple_ligands.rst` | 다중 리간드 도킹. `example/mulitple_ligands_docking/`과 짝 |
| `docking_macrocycle.rst` | 매크로사이클 도킹. `example/docking_with_macrocycles/`와 짝 |
| `docking_hydrated.rst` | 수화 도킹. `example/hydrated_docking/`과 짝 |
| `docking_zinc.rst` | Zn 금속단백질 도킹. `example/docking_with_zinc_metalloproteins/`와 짝, [[Data-Directory]]의 `AD4Zn.dat` 사용 |
| `docking_in_batch.rst` | 배치(대량) 도킹 방법 |
| `docking_python.rst` | Python 바인딩([[Python-vina]]) 사용법. `example/python_scripting/`과 짝 |
| `colab_examples.rst` | Google Colab에서 실행 가능한 예제 링크 |
| `vina.rst` | (Python) API 레퍼런스로 추정 — [[Python-vina]]의 `Vina` 클래스 문서화 |
| `faq.rst` | 자주 묻는 질문 |
| `citations.rst` | 인용 논문 목록 (README.md와 동일 내용) |
| `changes.rst` | 버전별 변경 이력(changelog) |
| `conf.py` | Sphinx 빌드 설정(테마, 확장 모듈 등) |

## 동작 방식
Read the Docs가 [[Readthedocs-yml]] 설정에 따라 `docs/source/conf.py`를 로드해 이 `.rst` 파일들을 HTML(및 기타 포맷)로 빌드하고 `autodock-vina.readthedocs.io`에 배포한다. `docs/requirements.txt`가 빌드에 필요한 Sphinx 및 확장 패키지를 명시한다.

## 의존성
- 빌드 트리거/설정: [[Readthedocs-yml]]
- 콘텐츠가 설명하는 대상: `example/`([[Example-Directory]]), Python 바인딩([[Python-vina]])
- README.md의 문서 배지가 이 빌드 결과를 가리킴 ([[Readme-md]])

## 참고
- 실습용 원본 파일은 [[Example-Directory]]
