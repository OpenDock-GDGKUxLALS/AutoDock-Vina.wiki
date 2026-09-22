# `src/lib/atom_base.h`

## 개요

AutoDock Vina의 도킹 계산은 원자의 화학적 성질(원소 종류, 결합 가능 여부, 전하 등)에 따라 점수 함수(scoring function)의 파라미터가 달라지므로, 원자를 "타입"과 "전하"만으로 표현하는 가벼운 기반 계층이 필요하다. `atom_base.h`는 `atom_type`(원자 타입 정보)에 부분 전하(`charge`) 하나만 얹은 중간 계층 구조체 `atom_base`를 정의한다. 이는 좌표나 결합 정보 없이 순수하게 "이 원자가 어떤 종류이고 전하가 얼마인가"만 필요한 문맥(예: 점수 함수 파라미터 룩업)에서 사용되며, 실제 좌표를 가진 `atom`(`atom.h`)의 부모 클래스 역할을 한다.

## 주요 구성요소

| 이름 | 종류 | 설명 |
|---|---|---|
| `atom_base` | struct (`atom_type` 상속) | `fl charge`(부분 전하, 기본값 0) 하나만 추가로 가지는 구조체. 원자 타입 정보(`el`, `ad`, `xs`, `sy`)는 부모 `atom_type`에서 상속 |

멤버 함수는 생성자(`atom_base() : charge(0) {}`)와 `boost::serialization`용 `serialize()` 하나뿐이며, 별도의 로직은 없다.

## 동작 방식

`atom_base`는 상속 체인의 중간 단계로만 존재한다. `serialize()`에서 `boost::serialization::base_object<atom_type>(*this)`를 통해 부모 클래스의 직렬화를 먼저 수행한 뒤 `charge`를 직렬화하는 표준적인 boost 직렬화 패턴을 따른다. 별도의 알고리즘이나 계산 로직은 포함하지 않는다.

## 의존성

- `atom_type.h`: 상속 대상이자 원자 타입 정보(`el`, `ad`, `xs`, `sy`)를 제공하기 위해 include.
- 이 파일을 include하는 파일: `src/lib/atom.h` (grep 결과 기준, 이 파일을 직접 include하는 곳은 `atom.h` 하나뿐이며 이후 `atom.h`를 통해 간접적으로 여러 파일에 전파됨).

## 참고

- [[Lib-atom_type-h]]: `atom_base`가 상속하는 원자 타입 정보 구조체.
- [[Lib-atom-h]]: `atom_base`를 상속하여 좌표와 결합 정보를 추가하는 실제 원자 구조체.
