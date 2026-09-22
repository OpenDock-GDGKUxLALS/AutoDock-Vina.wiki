# AutoDock Vina — 소스코드 기술 문서 Wiki

이 Wiki는 [OpenDock-GDGKUxLALS/AutoDock-Vina](https://github.com/OpenDock-GDGKUxLALS/AutoDock-Vina) 저장소(원본: [ccsb-scripps/AutoDock-Vina](https://github.com/ccsb-scripps/AutoDock-Vina))의 소스코드를 파일 단위로 분석한 한국어 기술 문서다. AutoDock Vina는 단백질-리간드 결합 포즈를 예측하는 오픈소스 분자 도킹 프로그램이며, 이 문서는 그 소스코드가 어떻게 구성되어 있고 각 파일이 어떤 역할을 하는지 설명한다.

**먼저 볼 것**: 전체 구조를 빠르게 파악하려면 → [[Architecture]]

## 핵심 C++ 소스 (`src/lib/`)

### 구조 파싱 & 데이터 모델
[[Lib-atom-h]] · [[Lib-atom_base-h]] · [[Lib-atom_constants-h]] · [[Lib-atom_type-h]] · [[Lib-common-h]] · [[Lib-coords-h]] · [[Lib-coords-cpp]] · [[Lib-file-h]] · [[Lib-macros-h]] · [[Lib-parse_error-h]] · [[Lib-convert_substring-h]] · [[Lib-parse_pdbqt-h]] · [[Lib-parse_pdbqt-cpp]] · [[Lib-model-h]] · [[Lib-model-cpp]] · [[Lib-tree-h]] · [[Lib-array3d-h]] · [[Lib-matrix-h]] · [[Lib-triangular_matrix_index-h]]

### 스코어링 함수 & 그리드
[[Lib-ad4cache-h]] · [[Lib-ad4cache-cpp]] · [[Lib-cache-h]] · [[Lib-cache-cpp]] · [[Lib-non_cache-h]] · [[Lib-non_cache-cpp]] · [[Lib-grid-h]] · [[Lib-grid-cpp]] · [[Lib-grid_dim-h]] · [[Lib-igrid-h]] · [[Lib-brick-h]] · [[Lib-szv_grid-h]] · [[Lib-szv_grid-cpp]] · [[Lib-precalculate-h]] · [[Lib-potentials-h]] · [[Lib-scoring_function-h]] · [[Lib-conf_independent-h]] · [[Lib-conf_independent-cpp]] · [[Lib-curl-h]]

### 최적화 & 탐색
[[Lib-bfgs-h]] · [[Lib-quasi_newton-h]] · [[Lib-quasi_newton-cpp]] · [[Lib-monte_carlo-h]] · [[Lib-monte_carlo-cpp]] · [[Lib-parallel_mc-h]] · [[Lib-parallel_mc-cpp]] · [[Lib-mutate-h]] · [[Lib-mutate-cpp]] · [[Lib-conf-h]] · [[Lib-quaternion-h]] · [[Lib-quaternion-cpp]] · [[Lib-incrementable-h]] · [[Lib-int_pow-h]] · [[Lib-random-h]] · [[Lib-random-cpp]] · [[Lib-parallel-h]] · [[Lib-parallel_progress-h]] · [[Lib-parallel_progress-cpp]] · [[Lib-utils-h]] · [[Lib-utils-cpp]]

### 최상위 API & 진입점
[[Lib-vina-h]] · [[Lib-vina-cpp]] · [[Main-cpp]] · [[Split-cpp]]

## Python 바인딩 (`build/python/`)
[[Python-init]] · [[Python-vina]] · [[Python-utils]] · [[Python-swig-vina]] · [[Python-swig-autodock_vina]] · [[Python-setup]]

## 빌드 · 배포 · 문서
[[Build-System]] · [[CI-Workflows]] · [[Docs-Directory]] · [[Example-Directory]] · [[Data-Directory]]

## 저장소 메타 파일
[[Readme-md]] · [[License]] · [[Readthedocs-yml]] · [[Gitignore]]

---
*이 문서는 저장소 소스코드를 직접 읽고 분석해 작성됐다. 각 페이지 작성 시점의 코드 기준이며, 이후 저장소가 업데이트되면 내용이 달라질 수 있다.*
