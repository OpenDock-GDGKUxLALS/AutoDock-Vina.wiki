# `src/lib/vina.cpp`

## 개요
`vina.h`에 선언된 `Vina` 클래스의 구현부로, AutoDock Vina의 최상위 API 로직이 실제로 담겨 있는 파일이다. 수용체/리간드 파싱 위임, 친화도 맵 계산/로드, 스코어링, 로컬 최적화(BFGS), 몬테카를로 기반 전역 도킹 탐색, 결과 포즈 출력까지 Vina 워크플로우 전 과정을 구현한다. C++ CLI(`main.cpp`)와 Python 바인딩(`vina.py`, SWIG를 통해)이 모두 이 구현을 그대로 호출하므로, 이 파일이 사실상 Vina의 "엔진"이다.

## 주요 구성요소
헤더에 선언된 메서드들의 실제 구현이며, 표는 [[Lib-vina-h]] 참고. 여기서는 구현상 핵심 내부 로직만 정리한다.

| 메서드 | 핵심 동작 |
|---|---|
| `set_receptor()` | rigid/flex 조합에 대한 7가지 조건(AD4/Vina, rigid/flex 유무)을 검사한 뒤 `parse_receptor_pdbqt()`로 모델 구성. 이후 리간드/맵 초기화 플래그를 리셋 |
| `set_ligand_from_string/file()` | 수용체 모델을 복사한 뒤 `parse_ligand_pdbqt_from_string()`으로 리간드를 append. `precalculate_byatom`으로 원자 간 상호작용을 미리 계산하고, 맵이 이미 있으면 원자 타입이 그리드에 존재하는지 검증 |
| `compute_vina_maps()` | AD4에서는 예외 발생. 박스 크기 검사(27000 Å³ 초과 시 경고) 후 `grid_dims` 계산, `precalculate` 스코어링 함수 생성, `cache::populate()`로 Vina 그리드 채움. `no_refine`이 아니면 `non_cache`(정밀 재계산용)도 별도 생성 |
| `load_maps()` | 스코어링 함수 선택에 따라 `cache`(Vina/Vinardo) 또는 `ad4cache`(AD4) 객체로 맵 파일을 읽음 |
| `randomize()` | 리간드/맵이 초기화되지 않으면 예외. `max_steps`회 무작위 conformation을 생성해 클래시 패널티(`clash_penalty()`)가 최소인 conformation을 채택 |
| `score()`/`score(intramolecular_energy)` | 그리드(또는 `non_cache`) 평가 + 원자쌍(pairwise) 평가를 합산해 inter/intra 에너지 산출. Vina/Vinardo와 AD4의 계산식이 분기됨. `conf_independent()`로 토션 패널티 등 conf-독립항을 더함 |
| `optimize()` | `quasi_newton`(BFGS 유사 준뉴턴법)으로 최대 5회 시도하며 그리드 밖으로 벗어나지 않을 때까지 반복. `max_steps`가 0이면 `(25+num_movable_atoms)/3`으로 자동 결정 |
| `global_search()` | `parallel_mc`(병렬 몬테카를로)를 이용해 `exhaustiveness`개의 독립 실행을 병렬 수행. 결과 포즈를 `remove_redundant()`로 RMSD 기준 중복 제거 후, `no_refine`이 아니면 `non_cache`로 재정밀화(refine), 최종적으로 `score()`를 재호출해 에너지 성분을 채우고 RMSD(lb/ub)를 계산해 `m_poses`에 저장 |
| `get_poses()/get_poses_coordinates()/get_poses_energies()` | `m_poses`를 에너지 기준(`best_energy + energy_range`) 및 개수 제한으로 필터링해 각각 PDBQT 텍스트/좌표/에너지 벡터로 변환 |
| `write_pose()/write_poses()` | 단일 conformation 또는 다중 포즈를 PDBQT 파일로 기록 |

## 동작 방식
Vina의 표준 도킹 워크플로우는 다음 순서로 호출이 이어진다:

1. **생성자**(`vina.h`에 inline 구현)에서 스코어링 함수(vina/vinardo/ad4) 선택과 기본 가중치 설정, CPU/시드 결정.
2. **`set_receptor(rigid, flex)`** — PDBQT 파싱, `m_receptor_initialized = true`, 이후 리간드/맵 플래그 리셋.
3. **`set_ligand_from_file()`/`set_ligand_from_string()`** — 수용체 모델을 복사해 리간드를 추가하고 `m_ligand_initialized = true`. 원자쌍 에너지 사전계산(`precalculate_byatom`) 수행.
4. **`compute_vina_maps()`**(또는 기존 맵을 쓰는 경우 `load_maps()`) — 탐색 박스에 대한 친화도 그리드를 계산해 `m_map_initialized = true`.
5. 이후 목적에 따라 분기:
   - **`score()`**: 현재 좌표의 에너지만 계산 (score_only 모드에 대응).
   - **`optimize()`**: 로컬 BFGS 최적화만 수행 (local_only 모드).
   - **`global_search()`**: 몬테카를로 전역 탐색으로 여러 포즈를 생성하고 정밀화·재점수화까지 수행 (기본 도킹 모드). 결과는 `m_poses`에 저장된다.
6. **`get_poses()`/`write_poses()`** 등으로 `m_poses`에서 결과를 꺼내 PDBQT로 출력.

각 단계는 이전 단계의 초기화 플래그(`m_receptor_initialized`, `m_ligand_initialized`, `m_map_initialized`)에 의존하며, 순서를 지키지 않으면 `vina_runtime_error`가 던져진다(예: 리간드 없이 `score()` 호출 시 "Ligand(s) was(ere) not initialized" 예외). 이 순서 강제는 `main.cpp`와 `vina.py` 양쪽 모두에서 동일하게 지켜진다.

### C++ ↔ SWIG ↔ Python의 연결 흐름
1. **C++ 레벨**: `Vina` 클래스(`vina.h`/`vina.cpp`)가 도킹 로직 전체를 구현.
2. **SWIG 레벨**: `build/python/vina/vina.i`가 `%include "vina.h"`로 클래스 선언을 그대로 가져오고, `build/python/vina/autodock_vina.i`가 SWIG 모듈(`vina_wrapper`)을 정의하며 예외 매핑(`pdbqt_parse_error`→`TypeError`, `vina_runtime_error`→`RuntimeError`)과 STL 컨테이너 템플릿(`vector<double>` 등)을 설정한다. `setup.py`가 이 `.i` 파일과 `vina.cpp` 등 소스를 SWIG로 컴파일해 `_vina_wrapper` 확장 모듈과 `vina_wrapper.py`(자동 생성)를 만든다.
3. **Python 레벨**: `vina/vina.py`의 `Vina` 클래스가 `from .vina_wrapper import Vina as _Vina`로 C++ 클래스를 그대로 감싸고, `self._vina = _Vina(...)`를 통해 매 메서드 호출(`set_receptor`, `compute_vina_maps`, `dock`→`global_search`, `score`, `optimize` 등)을 C++ 구현에 위임한다. Python 래퍼는 입력 검증(파일 존재 여부, 확장자, 인자 개수)과 numpy 변환 등 편의 기능만 추가한다.

즉 호출 흐름은 `vina.py`(Python) → `_vina_wrapper`(SWIG 생성 바인딩) → `Vina::method`(vina.cpp, C++ 실제 로직) 순서로 이어진다.

## 의존성
- **include하는 주요 파일**: `vina.h`(자신의 선언, 위 모든 타입/멤버 포함), `scoring_function.h`(스코어링 함수 팩토리 및 가중치 처리), `precalculate.h`(원자 간 상호작용 사전계산). `vina.h`를 통해 `parse_pdbqt.h`, `parallel_mc.h`, `model.h`, `cache.h`, `non_cache.h`, `ad4cache.h`, `quasi_newton.h` 등도 간접적으로 사용한다.
- **이 파일(및 헤더)을 사용하는 다른 파일**(grep 결과): `src/main/main.cpp`(CLI), `build/python/vina/vina.i`/`autodock_vina.i`(SWIG), `build/python/setup.py`(빌드 시 `src/lib/vina.cpp`를 SWIG 확장 소스 목록에 포함), `build/mac`/`build/linux`/`build/windows`의 Makefile·vcxproj(정적/동적 빌드 시 `vina.o`/`vina.cpp`를 `LIBOBJ`에 포함).

## 참고
- 클래스 선언 및 메서드 시그니처는 [[Lib-vina-h]].
- CLI에서의 실제 호출 순서는 [[Main-cpp]].
- Python 고수준 래퍼는 [[Python-vina]], SWIG 바인딩 정의는 [[Python-swig-vina]], [[Python-swig-autodock_vina]] 참고.
- 정확한 몬테카를로 파라미터 휴리스틱(예: `global_steps` 계산식)의 물리적 근거는 원 논문(Trott & Olson, 2010) 참고가 필요하며, 이 문서에서는 코드에 나타난 계산식만 서술했다.
