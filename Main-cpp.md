# `src/main/main.cpp`

## 개요
AutoDock Vina 커맨드라인 실행 파일(`vina`)의 진입점(`main()`)이다. `boost::program_options`로 커맨드라인 인자와 설정 파일을 파싱하고, 파싱된 값으로 `Vina` 클래스(`vina.h`/`vina.cpp`)를 초기화한 뒤 receptor/ligand 설정 → 맵 계산/로드 → score/local_only/randomize/global_search 중 하나의 모드 실행 → 결과 저장까지 전체 CLI 워크플로우를 조립한다. 단일 리간드 모드와 배치(batch) 모드를 모두 지원한다.

## 주요 구성요소

| 구성요소 | 역할 |
|---|---|
| `usage_error`, `options_occurrence` 구조체, `get_occurrence()`/`check_occurrence()` 함수 | 옵션 파싱 보조 유틸 (일부는 현재 사용 안 되는 레거시 코드로 보임) |
| `options_description` 그룹들 (`inputs`, `search_area`, `outputs`, `advanced`, `misc`, `config`, `info`) | 옵션 카테고리별로 `--receptor`, `--ligand`, `--batch`, `--center_x/y/z`, `--size_x/y/z`, `--maps`, `--out`, `--dir`, `--score_only`, `--local_only`, `--randomize_only`, `--exhaustiveness`, `--num_modes`, `--seed`, `--cpu`, `--scoring`, 각종 `--weight_*` 등을 정의 |
| `main(int argc, char* argv[])` | 실제 진입점. 옵션 파싱 → 검증 → `Vina` 객체 생성 및 실행 → 예외 처리 |

주요 커맨드라인 옵션(발췌): `--receptor`, `--flex`, `--ligand`, `--batch`, `--scoring`(vina/vinardo/ad4), `--maps`, `--center_x/y/z`, `--size_x/y/z`, `--autobox`, `--out`, `--dir`, `--write_maps`, `--score_only`, `--local_only`, `--no_refine`, `--force_even_voxels`, `--randomize_only`, `--exhaustiveness`, `--num_modes`, `--min_rmsd`, `--energy_range`, `--spacing`, `--cpu`, `--seed`, `--verbosity`, `--config`, `--help`/`--help_advanced`, `--version`.

## 동작 방식
1. **옵션 정의 및 파싱**: `command_line_parser`로 `argv`를 파싱해 `variables_map vm`에 저장. `--config` 옵션이 있으면 설정 파일도 추가로 파싱(`parse_config_file`).
2. **`--help`/`--help_advanced`/`--version`** 처리 후 조기 종료.
3. **입력 검증**: `--receptor`와 `--maps` 동시 지정 금지, 스코어링 함수별 필수 옵션 확인(vina/vinardo는 receptor 또는 maps 필요, ad4는 maps 필수·receptor 금지), `--ligand`와 `--batch` 동시 지정 금지, batch 모드는 `--dir` 필수 등.
4. **출력 파일명 결정**: `score_only`가 아니고 리간드가 1개면 `default_output()`으로 자동 생성, 여러 개면 `--out` 필수.
5. **`Vina v(sf_name, cpu, seed, verbosity, no_refine)`** 객체 생성.
6. **`v.set_receptor(rigid_name, flex_name)`** (receptor 또는 flex 지정 시).
7. **가중치 설정**: 스코어링 함수에 맞는 `set_vina_weights()`/`set_vinardo_weights()`/`set_ad4_weights()` 호출(기본값이라도 명시적으로 재적용). AD4의 경우 이 시점에 `v.load_maps(maps)`도 호출.
8. **리간드 모드 분기**:
   - `--ligand` 지정 시: `v.set_ligand_from_file(ligand_names)` → 맵이 있으면 `load_maps()`, 없으면 `compute_vina_maps()`(autobox 옵션이면 `grid_dimensions_from_ligand()`로 박스 자동 계산) → `--randomize_only`/`--score_only`/`--local_only`/기본(전역 탐색) 중 하나 실행.
   - `--batch` 지정 시: 디렉터리라면 내부 `.pdbqt` 파일을 모두 수집, 중복 파일명은 `_instance<n>_out.pdbqt` 접미사로 구분, 각 리간드에 대해 동일한 모드 분기를 반복 실행.
9. **모드별 Vina 호출**: `randomize_only`→`v.randomize()` + `v.write_pose()`; `score_only`→`v.score()`(또는 `unbound_energy` 지정 시 `v.score(unbound_energy)`) + `v.show_score()`; `local_only`→`v.optimize()` + `v.write_pose()` + `v.show_score()`; 기본 모드→`v.global_search(exhaustiveness, num_modes, min_rmsd, max_evals)` + `v.write_poses()`.
10. **예외 처리**: `pdbqt_parse_error`, `file_error`, `boost::filesystem::filesystem_error`, `usage_error`, `std::bad_alloc`, `internal_error`, 일반 `std::exception`, `catch(...)`까지 계층적으로 처리하며 각각 종료 코드 1과 사용자 안내 메시지를 출력.

## 의존성
- **include하는 주요 파일**: `vina.h`(`Vina` 클래스 — 이 파일의 핵심 의존성), `parse_error.h`(`pdbqt_parse_error` 등 예외), `utils.h`(`default_output`, `VINA_FOR_IN`/`VINA_RANGE` 매크로 등), `scoring_function.h`, `boost/program_options.hpp`(CLI 파싱), `boost/filesystem.hpp`(배치 모드 디렉터리 순회).
- **이 파일을 사용하는 다른 파일**(grep 결과): `build/makefile_common`(`MAINOBJ = main.o`로 `vina` 실행 파일 빌드에 사용), `build/windows/vina.vcxproj`, `build/windows/vina.vcxproj.filters`(Windows 빌드 프로젝트 파일).

## 참고
- 호출하는 `Vina` API의 상세 동작은 [[Lib-vina-h]], [[Lib-vina-cpp]] 참고.
- 동일한 워크플로우(순서)를 Python에서 재현한 것이 [[Python-vina]]이다.
- 옵션 이름과 기본값(예: `exhaustiveness=8`, `num_modes=9`, `min_rmsd=1.0`, `energy_range=3.0`, `spacing=0.375`)은 코드에 하드코딩된 값을 그대로 반영했다.
