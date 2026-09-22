# `README.md`

## 개요
저장소 최상위의 `README.md`는 AutoDock Vina 프로젝트의 대표 소개 문서다. GitHub 저장소 첫 화면에 표시되는 내용으로, 프로젝트가 무엇인지, 어떤 기능을 제공하는지, 라이선스와 문서/인용 정보가 어디 있는지를 요약한다.

## 주요 내용
- **프로젝트 소개**: AutoDock Vina를 "가장 빠르고 널리 쓰이는 오픈소스 도킹 엔진" 중 하나로 소개한다. 단순한 스코어링 함수와 그래디언트 기반 빠른 컨포메이션 탐색을 사용하는 턴키(turnkey) 도킹 프로그램이라고 설명한다. 원 저자는 Oleg Trott 박사(Molecular Graphics Lab)이며, 현재는 Scripps 연구소의 Forli Lab이 유지보수한다.
- **배지(badge)**: 라이선스(Apache 2.0), PyPI 버전, ReadTheDocs 문서 빌드 상태, 다운로드 수를 뱃지로 표시한다.
- **주요 기능 목록**:
  - AutoDock4.2 및 Vina 스코어링 함수 지원
  - 다중 리간드 동시 도킹 및 가상 스크리닝을 위한 배치 모드
  - 매크로사이클(macrocycle) 분자 지원
  - 수화 도킹(hydrated docking) 프로토콜
  - 외부 AutoDock map 파일 읽기/쓰기
  - Linux/Mac용 Python 3 바인딩
- **문서 링크**: 설치 방법, 문서, 튜토리얼은 [readthedocs.org](https://autodock-vina.readthedocs.io/en/latest/)에 있다고 안내한다. 실제 문서 소스는 저장소의 `docs/source/` 아래에 있다 ([[Docs-Directory]] 참고).
- **인용(Citations)**: 이 소프트웨어를 사용할 때 인용해야 할 두 편의 논문을 명시한다.
  - Eberhardt et al. (2021), *AutoDock Vina 1.2.0: New Docking Methods, Expanded Force Field, and Python Bindings*, J. Chem. Inf. Model.
  - Trott & Olson (2010), *AutoDock Vina: improving the speed and accuracy of docking...*, J. Comput. Chem.
- **라이선스**: Apache License 2.0 ([[License]] 참고).

## 의존성
README.md는 코드에서 include/import되지 않는 순수 문서 파일이다. 대신 배지에서 `docs/`(ReadTheDocs 빌드), PyPI 패키지(빌드는 `build/python/`), 라이선스 파일([[License]])을 참조한다.

## 참고
- 실제 상세 설치/사용법 문서는 [[Docs-Directory]]
- 라이선스 원문은 [[License]]
- 프로젝트 전체 구조 개요는 [[Home]], [[Architecture]]
