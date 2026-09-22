# `src/lib/atom_constants.h`

## 개요

AutoDock Vina는 여러 세대의 원자 타이핑(atom typing) 체계를 동시에 지원한다. `atom_constants.h`는 이 체계들 각각에 대해 사용 가능한 원자 종류를 정수 상수로 정의하고, 각 타입의 물리화학적 파라미터(반데르발스 반지름, 결합 깊이, 용매화 파라미터, 공유 결합 반지름 등)를 담은 테이블을 제공하는 파일이다. 이 데이터는 도킹 점수 함수(scoring function)가 원자쌍 상호작용 에너지를 계산할 때 사용하는 원천 파라미터이며, PDBQT 파일 파싱 시 원자 이름 문자열을 내부 타입 코드로 변환하는 역할도 겸한다.

## 주요 구성요소

| 이름 | 설명 |
|---|---|
| `EL_TYPE_*` (`EL_TYPE_H` ~ `EL_TYPE_Dummy`, `EL_TYPE_SIZE=14`) | 원소(element) 수준의 단순 타입 |
| `AD_TYPE_*` (`AD_TYPE_C` ~ `AD_TYPE_W`, `AD_TYPE_SIZE=31`) | AutoDock4 형식의 원자 타입 (극성 수소 구분, 금속, 매크로사이클 closure 더미원자 G0~G3/CG0~CG3 등 포함) |
| `XS_TYPE_*` (`XS_TYPE_C_H` ~ `XS_TYPE_W`, `XS_TYPE_SIZE=32`) | X-Score 기반 Vina 고유 타입 (소수성/공여체/수용체 구분) |
| `SY_TYPE_*` (`SY_TYPE_C_3` ~ `SY_TYPE_Met`, `SY_TYPE_SIZE=18`) | DrugScore-CSD 형식 타입 |
| `atom_kind` / `atom_kind_data[]` | 각 AD 타입의 이름, 반지름, 깊이, 수소결합 깊이/반지름, 용매화 파라미터, 부피, 공유결합 반지름을 담은 테이블 |
| `atom_equivalence` / `atom_equivalence_data[]` | 예: `Se → S` 처럼 지원되지 않는 원소를 유사 원소로 치환하는 매핑 |
| `acceptor_kind` / `acceptor_kind_data[]` | 수소결합 수용체(NA, OA, SA)의 최적 길이/깊이 |
| `xs_vdw_radii[]` / `xs_vinardo_vdw_radii[]` | XS 타입별 반데르발스 반지름(기본 Vina force field / Vinardo force field) |
| `ad_is_hydrogen(sz)`, `ad_is_heteroatom(sz)` | AD 타입이 수소/헤테로원자인지 판별 |
| `ad_type_to_el_type(sz)` | AD 타입 → EL 타입 변환 |
| `xs_radius(sz)`, `xs_vinardo_radius(sz)` | XS 타입 → 반데르발스 반지름 조회 |
| `is_non_ad_metal_name(const std::string&)` | AD4에 정의되지 않은 금속(Cu, Fe, Na, K, Hg, Co, U, Cd, Ni)인지 판별 |
| `xs_is_hydrophobic/acceptor/donor(sz)`, `xs_donor_acceptor`, `xs_h_bond_possible` | XS 타입 기반 소수성/공여체/수용체 판정 및 수소결합 가능 여부 판정 |
| `ad_type_property(sz)` | AD 타입 인덱스로 `atom_kind_data`에서 파라미터 조회 |
| `string_to_ad_type(const std::string&)` | PDBQT의 원자명 문자열(예: `"OA"`)을 AD 타입 정수로 변환. 동의어 테이블도 함께 조회 |
| `max_covalent_radius()` | 전체 원자 종류 중 최대 공유결합 반지름 계산 |

## 동작 방식

이 파일은 로직보다 데이터 테이블 위주다. 핵심 흐름은 (1) PDBQT 파싱 시 `string_to_ad_type()`으로 문자열을 AD 타입으로 변환하고, (2) `model::assign_types()`가 AD 타입에서 EL 타입(`ad_type_to_el_type`)과 XS 타입을 유도하며, (3) 점수 함수가 XS 타입별 반지름(`xs_radius`/`xs_vinardo_radius`)과 공여체/수용체 판정 함수들을 이용해 원자쌍 상호작용 에너지를 계산하는 구조다. 매크로사이클 closure를 위한 더미 원자(G0~G3, CG0~CG3)와 결정 수화 리간드용 W 타입도 이 테이블에 포함되어 있다.

## 의존성

- `common.h`: `sz`, `fl`, `VINA_FOR` 등 기본 타입/매크로를 위해 include.
- 이 파일을 include하는 파일: `src/lib/parse_pdbqt.cpp`, `src/lib/atom_type.h` (이를 통해 `atom_type.h`를 include하는 모든 파일에 간접 전파).

## 참고

- [[Lib-atom_type-h]]: 이 파일이 정의한 상수/함수를 사용해 `atom_type::assign_el()`, `covalent_radius()` 등을 구현.
- [[Lib-parse_pdbqt-cpp]]: `string_to_ad_type()`, `is_non_ad_metal_name()`으로 PDBQT 원자 라인을 해석.
- [[Lib-model-cpp]]: `model::assign_types()`가 이 파일의 상수와 함수로 XS 타입을 결정.
