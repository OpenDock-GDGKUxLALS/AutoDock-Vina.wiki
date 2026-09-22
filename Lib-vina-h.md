# `src/lib/vina.h`

## 개요
이 헤더 파일은 AutoDock Vina의 핵심 API를 제공하는 `Vina` 클래스와 관련 예외 클래스(`vina_runtime_error`)를 선언한다. 도킹(docking), 스코어링(scoring), 로컬 최적화(local optimization), 친화도 맵(affinity map) 계산/로드/저장 등 Vina의 모든 상위 레벨 기능이 이 클래스의 public 메서드로 노출된다. C++ 커맨드라인 프로그램(`main.cpp`)과 Python SWIG 바인딩(`vina.i` → `vina_wrapper` → `vina.py`)이 모두 이 `Vina` 클래스를 통해 하위 로직(모델 파싱, 스코어링 함수, 몬테카를로 탐색 등)에 접근하므로, 사실상 Vina 라이브러리 전체의 공개 API 계약(contract)을 정의하는 파일이다.

## 주요 구성요소

### `vina_runtime_error` 클래스
`std::exception`을 상속하며, 메시지 앞에 "Vina runtime error: "를 붙여 던지는 커스텀 예외. `what()`으로 메시지를 반환한다.

### `Vina` 클래스 - 주요 public 메서드

| 메서드 | 시그니처 요약 | 역할 |
|---|---|---|
| 생성자 | `Vina(sf_name="vina", cpu=0, seed=0, verbosity=1, no_refine=false, progress_callback=NULL)` | 스코어링 함수 선택(vina/vinardo/ad4), CPU 개수 결정, 시드 생성, 초기 가중치 설정 |
| `cite()` | `void` | 인용 문구 출력 |
| `seed()` | `int` | 사용된 랜덤 시드 반환 |
| `set_receptor()` | `(rigid_name, flex_name)` | 수용체(리지드/플렉시블) PDBQT 로드 |
| `set_ligand_from_string/file()` | 단일/벡터 오버로드 | 리간드 PDBQT 문자열 또는 파일로부터 모델 구성 |
| `set_vina_weights/set_vinardo_weights/set_ad4_weights()` | 각 항별 가중치 인자 | 스코어링 함수 가중치 설정 및 forcefield 재초기화 |
| `grid_dimensions_from_ligand()` | `buffer_size=4` | 리간드 좌표로부터 자동 박스 크기 계산(autobox) |
| `compute_vina_maps()` | 중심 xyz, 크기 xyz, granularity, force_even_voxels | Vina/Vinardo 친화도 그리드 계산 |
| `load_maps()` | `maps` 접두사 | 사전 계산된 AD4/Vina 맵 로드 |
| `randomize()` | `max_steps=10000` | 리간드 초기 좌표를 클래시(clash) 없이 무작위화 |
| `score()` (2가지 오버로드) | `intramolecular_energy` 선택적 | 현재 conformation의 에너지 계산 |
| `optimize()` | `max_steps=0` | 로컬(BFGS 기반) 최적화 |
| `global_search()` | `exhaustiveness, n_poses, min_rmsd, max_evals` | 몬테카를로 기반 전역 도킹 탐색 |
| `get_poses()/get_poses_coordinates()/get_poses_energies()` | `how_many, energy_range` | 결과 포즈를 PDBQT 문자열/좌표/에너지 형태로 추출 |
| `write_pose()/write_poses()` | 파일명, remark 등 | 단일/다중 포즈를 PDBQT 파일로 저장 |
| `write_maps()` | 파일 접두사 등 | 친화도 맵을 디스크에 기록 |
| `show_score()` | `energies` 벡터 | 에너지 성분을 사람이 읽기 좋은 형태로 출력 |

### private 멤버
`m_receptor`, `m_model`(작업용 모델), `m_poses`(도킹 결과 저장), 스코어링 함수 관련 `m_sf_choice`, `m_weights`, `m_scoring_function`, `m_precalculated_byatom`, `m_precalculated_sf`, 그리드 관련 `m_grid`(Vina/Vinardo), `m_ad4grid`(AD4), `m_non_cache`(정밀 재계산용), 그리고 초기화 플래그 `m_receptor_initialized`/`m_ligand_initialized`/`m_map_initialized` 등이 있다. private 메서드로는 `set_forcefield()`, `optimize(output_type&, int)` 오버로드, `generate_seed()`, `remove_redundant()`, `vina_remarks()`가 있다.

## 동작 방식
`Vina` 객체는 상태 기계(state machine)처럼 동작한다. 생성자에서 스코어링 함수와 CPU/시드를 정하고, 이후 `set_receptor` → `set_ligand_from_*` → `compute_vina_maps`(또는 `load_maps`) 순서로 초기화 플래그(`m_receptor_initialized`, `m_ligand_initialized`, `m_map_initialized`)를 하나씩 채워가며, 이 플래그들이 `score()`/`optimize()`/`global_search()` 호출 시 사전 조건 검증에 사용된다. 조건이 충족되지 않으면 `vina_runtime_error`를 던진다. 구체적인 구현 로직은 `vina.cpp`에 있으며, 이 헤더는 인터페이스만 선언한다.

## 의존성
- **include하는 주요 파일**: `parse_pdbqt.h`(PDBQT 파싱), `parallel_mc.h`(병렬 몬테카를로 탐색), `model.h`(분자 모델), `cache.h`/`non_cache.h`/`ad4cache.h`(그리드 캐시), `quasi_newton.h`(BFGS 로컬 최적화), `scoring_function.h`, `precalculate.h`(에너지 사전계산), `coords.h`, `utils.h`, `common.h`, `conf.h`, `file.h`. 이들은 각각 Vina 내부 알고리즘(파싱, 최적화, 스코어링, 좌표 처리)을 담당하는 하위 모듈이다.
- **이 파일을 사용하는 다른 파일들**(grep 결과): `src/lib/vina.cpp`(구현), `src/main/main.cpp`(CLI 진입점), `build/python/vina/vina.i`, `build/python/vina/autodock_vina.i`(SWIG 바인딩 정의).

## 참고
- 구현부는 [[Lib-vina-cpp]] 참고.
- CLI 진입점은 [[Main-cpp]] 참고.
- Python 바인딩 흐름은 [[Python-swig-vina]], [[Python-swig-autodock_vina]], [[Python-vina]] 참고.
- `vina_split` 유틸리티는 이 클래스를 사용하지 않고 별도로 PDBQT 텍스트만 다룬다 ([[Split-cpp]] 참고).
