# `src/lib/ad4cache.cpp`

## 개요
`ad4cache.cpp`는 AutoDock4 스코어링 함수를 위한 그리드 캐시의 구현으로, AD 원자 타입별 vdW/수소결합 그리드에 더해 정전기(electrostatic)·탈수화(desolvation) 그리드까지 함께 평가하는 로직을 담고 있다. `cache.cpp`와 구조가 매우 유사하지만, 매 원자마다 3종류의 그리드(타입별, 정전기, 탈수화)를 조합해 에너지를 합산한다는 점이 다르다.

## 주요 구성요소

| 함수 | 역할 |
|---|---|
| `get_adtype_str(sz& t)` | AD 원자 타입 열거값을 `"C"`, `"OA"`, `"HD"` 등 문자열로 변환(맵 파일명용) |
| `ad4cache::eval` | 리간드 원자마다 (a) 타입별 grid의 vdW+HB, (b) 정전기 grid 값 × `a.charge`, (c) 탈수화 grid 값 × `|a.charge|`를 합산 |
| `ad4cache::eval_intra` | flex 잔기 원자에 대해서만 동일한 계산 수행 |
| `ad4cache::eval_deriv` | 위와 동일하되 세 그라디언트 기여분을 합쳐 `m.minus_forces[i]`에 저장 |
| `ad4cache::is_in_grid` | 그리드 경계 확인 |
| `ad4cache::are_atom_types_grid_initialized` | 필요한 모든 타입, 정전기, 탈수화 맵이 로드됐는지 확인 |
| `read_ad4_map` | AutoGrid `.map` 포맷(4~6번째 줄: SPACING/NELEMENTS/CENTER) 파서 |
| `ad4cache::read` | 원자 타입별 `.map`, `.e.map`(정전기), `.d.map`(탈수화) 파일을 모두 읽어 채움 |
| `ad4cache::write` | 그리드를 AD4 `.map` 포맷으로 저장 |

## 동작 방식
**타입 병합**: AD 타입 중 `AD_TYPE_G0~G3`(glue)은 상호작용에서 제외되고, `AD_TYPE_CG0~CG3`(매크로사이클용 탄소 서브타입)는 모두 `AD_TYPE_C`로 매핑되어 동일한 탄소 그리드를 공유한다.

**에너지 합산**: `eval`은 각 리간드 원자에 대해 세 항을 더한다 — `g.evaluate(...)` (원자 타입에 대응하는 vdW+HB 그리드), `ge.evaluate(...) * a.charge` (정전기 그리드 × 전하), `gd.evaluate(...) * std::abs(a.charge)` (탈수화 그리드 × 전하 절댓값). 이는 AD4 스코어링 함수가 정전기·탈수화 항을 원자 전하에 의존하는 방식으로 스케일링하는 것을 그리드 조회 단계에서 재현한 것이다. `eval_deriv`도 동일한 구조로 세 그라디언트를 각각 전하로 스케일링한 뒤 합산한다.

**맵 읽기/쓰기**: `read_ad4_map`은 헤더에서 SPACING(간격), NELEMENTS(짝수여야 함, 실제 샘플 수는 +1), CENTER(중심 좌표)를 파싱해 `grid_dims`를 만들고 `g.init(gd)` 후 데이터 값을 채운다. `read()`는 모든 AD 타입을 순회하며 `<prefix>.<타입>.map`을 찾아 읽고, 마지막에 `<prefix>.e.map`(정전기), `<prefix>.d.map`(탈수화)을 별도로 읽는다. `write()`는 역으로 헤더와 데이터를 `.map` 포맷으로 출력한다.

## 의존성
- include: `ad4cache.h`
- 이 파일을 포함하는 파일 없음(구현 파일)

## 참고
- [[Lib-ad4cache-h]] — 클래스 선언
- [[Lib-cache-cpp]] — Vina/Vinardo용 대응 구현(XS 타입, `populate` 지원)
- [[Lib-grid-cpp]] — `grid::evaluate`의 삼중선형보간 구현
- [[Lib-potentials-h]] — AD4 vdW/HB/정전기/탈수화 포텐셜 수식(맵 생성 시 AutoGrid가 사용, `ad4_vdw`/`ad4_hb`/`ad4_electrostatic`/`ad4_solvation` 참고)
