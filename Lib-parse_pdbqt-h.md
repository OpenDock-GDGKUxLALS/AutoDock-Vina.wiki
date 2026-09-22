# `src/lib/parse_pdbqt.h`

## 개요

AutoDock Vina가 받아들이는 입력 파일 형식은 PDBQT(PDB + 전하(Q) + 원자타입(T))이며, 수용체(rigid/flex)와 리간드 각각을 이 형식으로 읽어 내부 자료구조인 `model`(도킹 대상 전체를 표현하는 핵심 클래스, [[Lib-model-h]])로 변환해야 한다. `parse_pdbqt.h`는 이 변환을 담당하는 세 개의 최상위 진입점 함수를 선언하는 공개 인터페이스 헤더다. 구현은 [[Lib-parse_pdbqt-cpp]]에 있다.

## 주요 구성요소

| 시그니처 | 설명 |
|---|---|
| `model parse_receptor_pdbqt(const std::string& rigid=std::string(), const std::string& flex=std::string(), atom_type::t atype=atom_type::XS)` | 수용체 PDBQT를 파싱해 `model`로 반환. `rigid`(고정 부분 파일 경로)와 `flex`(유연 잔기 파일 경로)를 각각 선택적으로 지정 가능. 파싱 실패 시 `pdbqt_parse_error`를 던질 수 있음 |
| `model parse_ligand_pdbqt_from_file(const std::string& name, atom_type::t atype)` | 파일 경로로 지정된 리간드 PDBQT를 파싱해 `model` 반환 |
| `model parse_ligand_pdbqt_from_string(const std::string& string_name, atom_type::t atype)` | 파일이 아니라 PDBQT 내용을 담은 문자열을 직접 파싱해 `model` 반환 (파이썬 바인딩 등에서 파일 없이 문자열로 리간드를 넘길 때 사용) |

## 동작 방식

이 헤더는 선언만 담고 있으며, 세 함수 모두 내부적으로 `atom_type::t atype` 매개변수로 어떤 원자 타이핑 체계(EL/AD/XS/SY)를 사용할지 지정받는다. 기본값은 `atom_type::XS`(Vina 자체 타이핑)다. 실제 파싱 로직, 트리 구조 조립, `model::initialize()` 호출 등은 모두 `.cpp` 파일에 구현되어 있다.

## 의존성

- `model.h`: 반환 타입 `model`과 `atom_type::t`를 위해 include.
- `<string>`: 매개변수 타입.
- 이 파일을 include하는 파일: `src/lib/vina.h`, `src/lib/parse_pdbqt.cpp`(자기 자신의 선언 확인용).

## 참고

- [[Lib-parse_pdbqt-cpp]]: 이 헤더가 선언한 세 함수의 실제 구현.
- [[Lib-model-h]]: 파싱 결과로 채워지는 핵심 데이터 구조.
- [[Lib-parse_error-h]]: 파싱 실패 시 던져지는 예외 타입.
