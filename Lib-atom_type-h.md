# `src/lib/atom_type.h`

## 개요

AutoDock Vina는 하나의 원자에 대해 여러 타이핑 체계(EL, AD, XS, SY)의 코드를 동시에 보관해야 한다. 서로 다른 계산 단계(파싱, 결합 판정, 점수 함수 평가)가 각기 다른 타이핑 체계를 참조하기 때문이다. `atom_type.h`는 이 네 가지 타입 코드를 한데 묶은 `atom_type` 구조체와, 두 원자 타입 쌍에 대한 파라미터 테이블 인덱스를 계산하는 함수를 정의한다. 사실상 모든 원자 관련 클래스(`atom_base`, `atom`)의 최상위 기반 클래스다.

## 주요 구성요소

| 이름 | 종류 | 설명 |
|---|---|---|
| `atom_type` | struct | `enum t {EL, AD, XS, SY}`로 네 체계를 구분하고, `sz el, ad, xs, sy` 네 멤버에 각각의 타입 코드를 저장. 기본값은 모두 대응하는 `*_TYPE_SIZE`(미할당 표시) |
| `atom_type::get(t)` | 메서드 | 지정한 타이핑 체계의 코드값 반환 |
| `atom_type::is_hydrogen()` | 메서드 | `ad_is_hydrogen(ad)` 위임 |
| `atom_type::is_heteroatom()` | 메서드 | `ad_is_heteroatom(ad)` 이거나 금속 공여체(`XS_TYPE_Met_D`)인지 판정 |
| `atom_type::acceptable_type()` | 메서드 | AD 타입이 유효 범위이거나 금속 공여체인지(파싱 성공 여부 판단에 사용) |
| `atom_type::assign_el()` | 메서드 | `ad`로부터 `el`을 자동 유도 (`ad_type_to_el_type`), 단 `Met_D`이면 `EL_TYPE_Met`으로 보정 |
| `atom_type::same_element(const atom_type&)` | 메서드 | `el` 값만 비교 (금속/미할당은 구분 안 함) |
| `atom_type::covalent_radius()` | 메서드 | `ad`가 유효하면 `ad_type_property(ad).covalent_radius`, 금속 공여체면 `metal_covalent_radius` 반환 |
| `atom_type::optimal_covalent_bond_length(const atom_type&)` | 메서드 | 두 원자의 공유결합 반지름 합 (결합 길이 판정 기준) |
| `num_atom_types(atom_type::t)` | 함수 | 해당 타이핑 체계의 전체 종류 개수 반환 |
| `get_type_pair_index(atom_type::t, a, b)` | 함수 | 두 원자 타입 쌍을 삼각행렬(`triangular_matrix_index`) 인덱스로 변환. 두 원자 모두 유효한 타입이어야 하며 그렇지 않으면 `VINA_CHECK`로 예외 발생 |

## 동작 방식

`atom_type`은 순수 데이터 보관 구조체이며, 실제 값 채우기(`ad`)는 PDBQT 파싱 단계(`string_to_ad_type`)에서, `el`/`xs`는 이후 `model::assign_types()`에서 채워진다. `get_type_pair_index()`는 두 원자의 타입 인덱스 `i, j`를 정렬한 뒤 `triangular_matrix_index()`로 매핑하여, 점수 함수 파라미터를 대칭 삼각행렬 형태로 저장/조회할 수 있게 한다(예: `precalculate` 테이블 인덱싱).

## 의존성

- `atom_constants.h`: `EL_TYPE_SIZE`, `AD_TYPE_SIZE` 등 상수와 `ad_is_hydrogen`, `ad_type_to_el_type`, `ad_type_property` 등 함수를 사용하기 위해 include.
- `triangular_matrix_index.h`: `get_type_pair_index()`가 삼각행렬 인덱스를 계산하기 위해 include.
- 이 파일을 include하는 파일: `src/lib/atom_base.h` (이를 통해 `atom.h` 등으로 간접 전파).

## 참고

- [[Lib-atom_constants-h]]: `atom_type`이 사용하는 타입 상수/테이블의 원천.
- [[Lib-atom_base-h]]: `atom_type`을 상속하여 `charge`를 추가.
- [[Lib-triangular_matrix_index-h]]: 원자쌍 인덱스 계산 공식 제공.
