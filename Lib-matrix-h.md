# `src/lib/matrix.h`

## 개요

AutoDock Vina는 원자쌍 간 거리 타입(`distance_type_matrix`)이나 원자쌍 상호작용 파라미터처럼, 두 인덱스로 접근하는 대칭/비대칭 행렬 데이터를 여러 곳에서 다룬다. `matrix.h`는 일반 2차원 행렬(`matrix<T>`), 대각선을 포함한 삼각행렬(`triangular_matrix<T>`), 대각선을 제외한 엄격한 삼각행렬(`strictly_triangular_matrix<T>`) 세 가지 템플릿 컨테이너를 제공한다. 이들은 모두 실제로는 1차원 `std::vector<T>`에 데이터를 압축 저장하여 메모리를 절약한다.

## 주요 구성요소

| 이름 | 설명 |
|---|---|
| `VINA_MATRIX_DEFINE_OPERATORS` | `operator()(sz i)`(1차원 접근)와 `operator()(sz i, sz j)`(2차원 접근)를 정의하는 공통 매크로. 세 클래스에서 반복 사용 후 `#undef`로 해제 |
| `matrix<T>` | 일반 `m_i × m_j` 직사각형 행렬. column-major(`i + m_i*j`)로 저장. `resize()`(기존 값 보존하며 확장), `append()`(다른 행렬을 대각선 방향으로 이어붙임) 제공 |
| `triangular_matrix<T>` | `n*(n+1)/2` 크기로 대각선 포함 삼각행렬을 저장. `index(i,j)`는 [[Lib-triangular_matrix_index-h]]의 `triangular_matrix_index()`를 사용 |
| `strictly_triangular_matrix<T>` | `n*(n-1)/2` 크기로 대각선 제외(엄격히 `i < j`) 삼각행렬 저장. `index(i,j) = i + j*(j-1)/2`. `resize()`, `append()`(다른 삼각행렬 또는 직사각형+삼각행렬 조합을 이어붙임) 제공 |
| `index_permissive(i, j)` | `triangular_matrix`/`strictly_triangular_matrix` 공통: `i`, `j` 순서를 신경 쓰지 않고 알아서 정렬해 인덱스 계산 |

## 동작 방식

세 클래스 모두 논리적으로는 2차원(또는 삼각형) 구조지만 물리적으로는 하나의 `std::vector<T>`에 순서대로 채워 넣는 압축 저장 방식을 쓴다. `strictly_triangular_matrix`는 특히 `model.h`의 `distance_type_matrix`(= `strictly_triangular_matrix<distance_type>`)로 쓰여, 원자쌍 `(i,j)` (`i<j`)마다 결합 관계(고정/회전축/가변)를 저장한다. `append()`는 PDBQT 파싱 중 여러 파츠(리간드, 유연 잔기, inflex 등)의 결합성 행렬을 하나로 합칠 때 사용되며(`non_rigid_parsed::mobility_matrix()`), 대각선 밖 블록은 별도의 직사각형 `matrix<T>`(`atoms_inflex_bonds`)로 표현한다.

## 의존성

- `triangular_matrix_index.h`: `triangular_matrix::index()`가 사용하는 인덱스 계산 공식을 위해 include.
- `<vector>`: 내부 저장소.
- 이 파일을 include하는 파일: `src/lib/precalculate.h`, `src/lib/bfgs.h`, `src/lib/model.h`.

## 참고

- [[Lib-triangular_matrix_index-h]]: `triangular_matrix`가 사용하는 인덱스 계산 함수의 정의처.
- [[Lib-model-h]]: `distance_type_matrix`(`strictly_triangular_matrix<distance_type>`)를 사용해 원자 간 이동성(mobility)을 표현.
- [[Lib-parse_pdbqt-cpp]]: `non_rigid_parsed::atoms_atoms_bonds`, `atoms_inflex_bonds` 등에서 `matrix`/`strictly_triangular_matrix`를 조립.
