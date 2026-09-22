# 아키텍처 개요

AutoDock Vina는 크게 4단계 파이프라인으로 동작하는 C++ 프로그램이다: **입력 파싱 → 스코어링 함수 준비(그리드/캐시) → 전역+국소 최적화 탐색 → 결과 출력**. 이 페이지는 소스 파일들이 이 파이프라인에서 어떤 역할을 맡는지 지도 역할을 한다. 각 파일의 상세 설명은 링크된 개별 Wiki 페이지를 참고.

## 전체 흐름

```
[커맨드라인]                [Python]
main.cpp                    vina.py (Python-vina)
   |                            |
   |  파싱된 인자                |  SWIG 바인딩
   v                            v
        ---- Vina 클래스 (lib/vina.h, lib/vina.cpp) ----
        이 파이프라인 전체를 오케스트레이션하는 최상위 API
                       |
      +----------------+----------------+
      |                |                |
      v                v                v
 [1] 구조 파싱      [2] 스코어링 준비    [3] 탐색/최적화
 parse_pdbqt.*      cache.* / ad4cache.* monte_carlo.*
 model.*            non_cache.* / grid.* parallel_mc.*
 atom*.h             precalculate.h      bfgs.h
 coords.*            scoring_function.h  quasi_newton.*
                      potentials.h        mutate.*
                      szv_grid.* / brick.h conf.h / quaternion.*
                                            random.*
      |                |                |
      +----------------+----------------+
                       v
                [4] 결과 출력
           model.cpp (write) / split.cpp (vina_split)
```

## 단계별 설명

### 1. 구조 파싱 — 입력을 메모리 모델로
- [[Lib-parse_pdbqt-h]] / [[Lib-parse_pdbqt-cpp]]: PDBQT 파일(수용체/리간드)을 읽어 원자 좌표, 타입, 회전 가능한 결합(torsion tree) 구조로 변환
- [[Lib-model-h]] / [[Lib-model-cpp]]: 파싱 결과를 담는 핵심 데이터 구조. 리간드 + (선택적 유연) 수용체의 원자, 트리 구조, 좌표를 표현
- [[Lib-atom-h]], [[Lib-atom_base-h]], [[Lib-atom_type-h]], [[Lib-atom_constants-h]]: 원자 표현과 원자 타입 체계(Vina/AD4 타입) 정의
- [[Lib-tree-h]]: 회전 가능한 결합을 트리 구조로 표현해 컨포메이션 변화를 다룸
- [[Lib-coords-h]] / [[Lib-coords-cpp]]: 좌표 변환 유틸리티

### 2. 스코어링 함수 준비 — 결합 친화도를 계산할 그리드/캐시
- [[Lib-igrid-h]]: 스코어링 백엔드의 공통 추상 인터페이스
- [[Lib-cache-h]] / [[Lib-cache-cpp]]: Vina 스코어링 함수용 그리드 캐시 (`igrid` 구현체)
- [[Lib-ad4cache-h]] / [[Lib-ad4cache-cpp]]: AutoDock4 스코어링 함수용 그리드 캐시 (`igrid` 구현체, [[Data-Directory]]의 파라미터 사용)
- [[Lib-non_cache-h]] / [[Lib-non_cache-cpp]]: 그리드를 미리 계산하지 않고 직접 원자쌍 상호작용을 계산하는 경로 (`igrid` 구현체)
- [[Lib-precalculate-h]]: 원자쌍 거리별 에너지를 미리 표(lookup table)로 계산해 반복 계산 비용을 줄임
- [[Lib-potentials-h]] / [[Lib-scoring_function-h]]: 반데르발스, 정전기, 수소결합 등 에너지 항과 이를 조합하는 스코어링 함수 정의
- [[Lib-szv_grid-h]] / [[Lib-szv_grid-cpp]], [[Lib-brick-h]], [[Lib-grid-h]] / [[Lib-grid-cpp]], [[Lib-grid_dim-h]]: 공간을 그리드/브릭으로 나눠 인접 원자를 빠르게 찾기 위한 자료구조

### 3. 탐색/최적화 — 결합 포즈 찾기
- [[Lib-monte_carlo-h]] / [[Lib-monte_carlo-cpp]]: 전역 탐색(무작위 컨포메이션 생성 + 국소 최적화 반복)의 메인 루프
- [[Lib-parallel_mc-h]] / [[Lib-parallel_mc-cpp]]: 여러 몬테카를로 탐색을 병렬(멀티코어)로 실행해 `exhaustiveness`를 구현
- [[Lib-mutate-h]] / [[Lib-mutate-cpp]]: 컨포메이션을 무작위로 변형(돌연변이)시키는 연산
- [[Lib-conf-h]]: 컨포메이션(위치/방향/torsion 각도) 표현
- [[Lib-quaternion-h]] / [[Lib-quaternion-cpp]]: 분자의 3D 회전을 표현하는 쿼터니언 연산
- [[Lib-bfgs-h]]: BFGS 유사-뉴턴 국소 최적화 (헤더 전용 템플릿)
- [[Lib-quasi_newton-h]] / [[Lib-quasi_newton-cpp]]: BFGS를 스코어링 함수에 적용하는 래퍼
- [[Lib-random-h]] / [[Lib-random-cpp]]: 난수 생성 (재현성을 위한 seed 처리 포함)
- [[Lib-parallel-h]], [[Lib-parallel_progress-h]] / [[Lib-parallel_progress-cpp]]: 스레드 풀/진행률 관리

### 4. 오케스트레이션 & 진입점
- [[Lib-vina-h]] / [[Lib-vina-cpp]]: 위 모든 단계를 하나의 API로 묶는 `Vina` 클래스 (수용체/리간드 설정 → 맵 계산 → 도킹 → 결과 저장)
- [[Main-cpp]]: CLI 진입점, 인자 파싱 후 `Vina` 클래스 호출
- [[Split-cpp]]: 도킹 결과 PDBQT를 개별 포즈 파일로 분리하는 `vina_split` 유틸리티
- [[Python-vina]] + [[Python-swig-vina]] / [[Python-swig-autodock_vina]]: SWIG로 `Vina` 클래스를 Python에 노출

## 빌드/배포 관점
- 네이티브 빌드: [[Build-System]] (Linux/Mac Makefile, Windows vcxproj)
- Python 패키징: [[Python-setup]]
- CI/CD: [[CI-Workflows]]
- 문서: [[Docs-Directory]], 튜토리얼: [[Example-Directory]]

이 프로젝트(OpenDock)의 `notebooks/01_redocking_3ptb.ipynb`가 다운로드해서 쓰는 `vina` 바이너리가 바로 이 파이프라인 전체를 CLI로 감싼 [[Main-cpp]]의 산출물이다.
