# `build/python/vina/vina.py`

## 개요
Python에서 AutoDock Vina를 사용하기 위한 고수준(high-level) `Vina` 클래스를 정의한다. SWIG가 생성한 저수준 확장 모듈 `vina_wrapper`(C++ `Vina` 클래스를 그대로 감싼 것)를 `self._vina`로 감싸고, 그 위에 입력 검증(파일 존재/확장자 확인), 상태 정보 보관(`self._rigid_receptor`, `self._center` 등), numpy 배열 변환, 에러 메시지 개선 등 파이썬다운(Pythonic) 편의 기능을 추가한 래퍼(wrapper) 계층이다. `pip install vina`로 배포되는 패키지의 실질적인 공개 API가 바로 이 클래스다.

## 주요 구성요소

| 메서드 | 시그니처 | 역할 |
|---|---|---|
| `__init__` | `(sf_name='vina', cpu=0, seed=0, no_refine=False, verbosity=1)` | `sf_name` 검증(vina/vinardo/ad4) 후 `_Vina(sf_name, cpu, seed, verbosity, no_refine)` 생성. 스코어링 함수별 기본 가중치를 파이썬 튜플로 저장 |
| `__str__` | — | 현재 도킹 설정(수용체, 리간드, 가중치, 박스 등)을 사람이 읽기 좋은 문자열로 출력 |
| `cite()` | — | `self._vina.cite()` 위임 |
| `info()` | — | 현재 설정을 dict로 반환 |
| `set_receptor(rigid, flex=None)` | 파일 존재/확장자(`.pdbqt`) 검증 후 `self._vina.set_receptor(...)` 위임 |
| `set_ligand_from_file(pdbqt_filename)` | 단일/리스트 파일명 검증 후 C++ `set_ligand_from_file` 위임 |
| `set_ligand_from_string(pdbqt_string)` | 문자열 타입 검증 후 C++ `set_ligand_from_string` 위임 |
| `set_weights(weights)` | 스코어링 함수별 요구 가중치 개수(vina=7, ad4/vinardo=6) 검증 후 해당 `set_*_weights()` 위임 |
| `compute_vina_maps(center, box_size, spacing=0.375, force_even_voxels=False)` | 박스 인자 검증 후 C++ `compute_vina_maps(x,y,z,a,b,c,...)` 위임, voxel 개수 계산 |
| `load_maps(map_prefix_filename)` | 맵 파일 존재 여부(glob)를 먼저 확인한 뒤 위임 |
| `write_maps(...)` | 기존 맵 덮어쓰기 방지, voxel 홀짝 검증 후 위임 |
| `write_pose(pdbqt_filename, remarks='', overwrite=False)` | 쓰기 가능 여부/덮어쓰기 검증 후 위임 |
| `write_poses(pdbqt_filename, n_poses=9, energy_range=3.0, overwrite=False)` | 동일 패턴의 검증 후 위임 |
| `poses(n_poses=9, energy_range=3.0, coordinates_only=False)` | `coordinates_only=True`면 `get_poses_coordinates()` 결과를 `(n_poses, n_atoms, 3)` numpy 배열로 reshape, 아니면 PDBQT 문자열 반환 |
| `energies(n_poses=9, energy_range=3.0)` | `get_poses_energies()` 결과를 numpy 배열(소수점 3자리 반올림)로 반환 |
| `randomize(max_steps=10000)` | 위임 |
| `score(unbound_energy=None)` | 인자 유무에 따라 `score()`/`score(unbound_energy)` 분기 위임, numpy 반올림 |
| `optimize(max_steps=0)` | `max_steps` 검증 후 위임, numpy 반올림 |
| `dock(exhaustiveness=8, n_poses=20, min_rmsd=1.0, max_evals=0)` | 인자 검증 후 `self._vina.global_search(...)` 위임 — **전역 도킹 탐색의 Python 진입점** |

## 동작 방식
표준 Python 사용 흐름은 C++ CLI와 동일한 순서를 따른다: `Vina()` 생성 → `set_receptor()` → `set_ligand_from_file()`/`set_ligand_from_string()` → `compute_vina_maps()`(또는 `load_maps()`) → `dock()`(전역 탐색) 또는 `score()`/`optimize()` → `poses()`/`write_poses()`로 결과 추출. 각 메서드는 실제 계산 직전에 파이썬 레벨에서 입력을 검증(파일 존재 여부, 확장자, 값 범위)해 C++ 레벨의 불명확한 오류 대신 명확한 `ValueError`/`RuntimeError`/`TypeError`를 던진다.

### C++ Vina 클래스 ↔ SWIG 바인딩 ↔ 이 클래스의 연결
1. `from .vina_wrapper import Vina as _Vina` — `vina_wrapper`는 `setup.py`가 `vina.i`/`autodock_vina.i`(SWIG 인터페이스, [[Python-swig-vina]] 참고)를 통해 `src/lib/vina.cpp`를 컴파일해 생성한 확장 모듈이며, C++ `Vina` 클래스의 거의 모든 public 메서드가 동일한 이름으로 노출된다.
2. 이 파일의 `Vina.__init__`는 내부적으로 `self._vina = _Vina(...)`로 C++ 객체를 생성해 보관한다.
3. 이후 거의 모든 public 메서드(`set_receptor`, `compute_vina_maps`, `score`, `optimize`, `dock`→`global_search` 등)는 파이썬 측 검증 로직 후 `self._vina.<동일 또는 대응 메서드>`를 그대로 호출한다. 예: `dock()`은 C++ 쪽 이름이 `global_search`이므로 이름이 다르게 매핑된 유일한 예다.
4. 즉 최종 실행 순서는 `사용자 코드` → `vina.py Vina 클래스`(검증/변환) → `_vina_wrapper`(SWIG C 확장) → `vina.cpp의 Vina::method`(실제 C++ 도킹 로직)이다.

## 의존성
- **import하는 주요 파일**: `.vina_wrapper`(SWIG가 생성하는 확장 모듈 — 소스 저장소에는 직접 존재하지 않고 빌드 시 생성됨, 정의는 [[Python-swig-vina]]/[[Python-swig-autodock_vina]]), `.utils`(`check_file_writable`, [[Python-utils]] 참고), `numpy`(좌표/에너지 배열 변환).
- **이 파일을 사용하는 다른 파일**(grep 결과): `build/python/vina/__init__.py`(`from .vina import Vina`로 재노출), `build/python/README.md`(사용 예시).

## 참고
- C++ 원본 API는 [[Lib-vina-h]], [[Lib-vina-cpp]] 참고.
- SWIG 인터페이스 정의는 [[Python-swig-vina]], [[Python-swig-autodock_vina]] 참고.
- CLI(`vina` 실행 파일)와 동일한 워크플로우를 파이썬으로 재현한 것이 이 클래스이며, CLI 흐름은 [[Main-cpp]] 참고.
