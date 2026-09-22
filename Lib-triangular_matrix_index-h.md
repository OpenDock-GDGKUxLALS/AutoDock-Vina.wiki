# `src/lib/triangular_matrix_index.h`

## 개요

AutoDock Vina는 원자쌍 타입 파라미터, 원자 간 결합 관계 등을 대칭 관계(순서 `(i,j)`와 `(j,i)`가 같은 의미)로 다루는 경우가 많아, 이를 절반만 저장하는 삼각행렬(triangular matrix) 형태로 압축해 메모리를 아낀다. `triangular_matrix_index.h`는 2차원 인덱스 `(i, j)`(단, `i <= j`)를 1차원 배열 인덱스로 변환하는 계산식을 제공하는 아주 작은 유틸리티 파일이다. [[Lib-matrix-h]]의 `triangular_matrix<T>`와 [[Lib-atom_type-h]]의 `get_type_pair_index()`가 이 함수를 기반으로 동작한다.

## 주요 구성요소

| 시그니처 | 설명 |
|---|---|
| `inline sz triangular_matrix_index(sz n, sz i, sz j)` | `n`은 전체 차원 크기, `i <= j < n`을 만족해야 함(`assert`로 검사). `i + j*(j+1)/2` 공식으로 대각선을 포함한 삼각행렬의 1차원 인덱스를 계산 |
| `inline sz triangular_matrix_index_permissive(sz n, sz i, sz j)` | `i`, `j`의 대소 관계를 신경 쓰지 않고 자동으로 작은 값을 먼저 넣어 `triangular_matrix_index()`를 호출하는 편의 함수 |

## 동작 방식

`i + j*(j+1)/2`는 0행부터 `j-1`행까지의 누적 원소 개수(`j*(j+1)/2`)에 현재 행의 오프셋 `i`를 더하는 전형적인 "대각선 포함 하삼각행렬 1차원화" 공식이다. `n`은 함수 계산 자체에는 쓰이지 않고 `assert(j < n)` 검증에만 사용된다. `_permissive` 버전은 호출자가 `i`, `j`의 순서를 미리 정렬할 필요 없이 아무 순서로나 넘길 수 있게 해준다.

## 의존성

- `common.h`: `sz` 타입을 위해 include.
- 이 파일을 include하는 파일: `src/lib/matrix.h`, `src/lib/atom_type.h`.

## 참고

- [[Lib-matrix-h]]: `triangular_matrix<T>::index()`가 이 함수를 그대로 사용.
- [[Lib-atom_type-h]]: `get_type_pair_index()`가 원자 타입 쌍의 점수 함수 파라미터 인덱스를 구할 때 사용.
- [[Lib-model-cpp]]: `initialize_pairs()`/`append()`에서 `triangular_matrix_index_permissive()`로 원자쌍 파라미터 인덱스를 계산.
