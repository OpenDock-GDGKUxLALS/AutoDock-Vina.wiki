# `src/lib/common.h`

## 개요

`common.h`는 AutoDock Vina 전체 코드베이스에서 공통으로 쓰이는 기본 타입(`fl`, `sz`), 3차원 벡터/행렬 타입(`vec`, `mat`), 그리고 각종 유틸리티 함수(각도 정규화, 문자열 변환, 벡터 연산 등)를 정의하는 핵심 헤더다. 도킹 계산은 좌표계·에너지·회전 등을 끊임없이 다루므로, 이 파일이 제공하는 `vec`/`mat` 타입과 수치 유틸리티가 사실상 모든 소스 파일에서 기반 타입으로 사용된다.

## 주요 구성요소

| 이름 | 설명 |
|---|---|
| `fl` | `double`의 typedef. 모든 부동소수점 계산에 사용하는 기본 실수 타입 |
| `sz` | `std::size_t`의 typedef. 인덱스/크기 표현용 |
| `vec` | 3원소 배열 기반 구조체. `operator[]`, 내적(`operator*`), `+=`, `-=`, `norm()`, `norm_sqr()`, `assign()` 등을 제공하는 3D 벡터 타입 |
| `mat` | 9원소(3x3, column-major) 행렬 구조체. `operator()(i,j)`로 접근, `vec`과의 곱셈(회전 변환) 지원 |
| `cross_product`, `elementwise_product` | `vec`에 대한 외적/원소별 곱 |
| `vecv`, `flv`, `szv`, `prv` | 각각 `vec`, `fl`, `sz`, `pr`의 `std::vector` typedef |
| `internal_error` / `VINA_CHECK(P)` | 내부 불변조건 검사 매크로. `NDEBUG` 정의 시 예외를 던지고, 아니면 `assert` 사용 |
| `fl_to_sz(fl, sz)` | 실수를 `[0, max_sz]` 범위의 정수 인덱스로 안전 변환 |
| `eq(a,b)` | `fl_tolerance`(0.001) 이내 근사 비교 (스칼라/`vec`/벡터 오버로드) |
| `normalize_angle(fl&)` / `normalized_angle(fl)` | 각도를 `[-pi, pi]` 범위로 정규화 |
| `to_string<T>()` | 값을 문자열로 변환 (너비/채움문자 옵션) |
| `sum<T>()` | 벡터 합계 |
| `pK_to_energy(fl)` | pK 값을 kcal/mol 자유에너지로 환산 |
| `print()`/`printnl()` | 디버깅용 출력 함수군 |
| `starts_with`, `has<T>()` | 문자열 접두사 검사, 벡터 내 원소 존재 검사 |
| `max_fl`, `max_sz`, `epsilon_fl`, `zero_vec`, `max_vec`, `pi` | 자주 쓰이는 상수들 |

## 동작 방식

이 파일은 알고리즘이라기보다 기반 라이브러리 역할을 한다. `vec`/`mat`은 디버그 빌드에서 초기화되지 않은 값을 `not_a_num`(NaN)으로 채워 미초기화 사용을 조기에 발견하도록 설계되어 있다. `VINA_CHECK`는 릴리즈(`NDEBUG`)와 디버그 빌드에서 서로 다른 방식(예외 vs assert)으로 불변조건을 검사하여, 전체 코드베이스가 이 매크로 하나로 일관되게 오류를 처리하게 한다. `normalize_angle`은 토션(torsion) 각도를 다룰 때 반복적으로 호출되는 함수로, 큰 각도 값을 재귀적으로 `2*pi`씩 빼거나 더해 `[-pi, pi]`로 접어 넣는다.

## 의존성

- `macros.h`: `VINA_FOR`, `VINA_FOR_IN` 등 반복 매크로를 include.
- 표준 라이브러리(`<cassert>`, `<vector>`, `<cmath>` 등)와 `boost::serialization`, `boost::filesystem::path`.
- 이 파일을 include하는 파일: `src/lib/igrid.h`, `src/lib/scoring_function.h`, `src/lib/convert_substring.h`, `src/lib/parse_error.h`, `src/lib/grid_dim.h`, `src/lib/file.h`, `src/lib/vina.h`, `src/lib/quaternion.h`, `src/lib/atom_constants.h`, `src/lib/int_pow.h`, `src/lib/triangular_matrix_index.h`, `src/lib/brick.h`, `src/lib/curl.h`, `src/lib/conf_independent.h`, `src/lib/array3d.h`, `src/lib/ad4cache.h`, `src/lib/parallel.h`, `src/lib/random.h` 등 사실상 라이브러리 전역.

## 참고

- [[Lib-macros-h]]: 이 파일이 사용하는 반복문 매크로의 정의처.
- [[Lib-triangular_matrix_index-h]], [[Lib-array3d-h]], [[Lib-matrix-h]]: 모두 `common.h`의 `sz`, `fl`을 기반으로 구축됨.
