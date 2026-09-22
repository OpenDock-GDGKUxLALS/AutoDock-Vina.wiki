# `.github/workflows/` — CI/CD 파이프라인

## 개요
GitHub Actions 워크플로 2개가 정의되어 있다. 둘 다 `master`/`develop` 브랜치로의 push, PR, 그리고 GitHub Release 발행 시 트리거되며, `example/**`, `docs/**`, `data/**` 경로만 바뀐 커밋은 빌드를 건너뛴다(`paths-ignore`) — 즉 코드가 바뀌었을 때만 빌드가 돈다.

## 주요 구성요소

### `compile-binaries.yaml`
네이티브 `vina`/`vina_split` 바이너리를 여러 플랫폼에서 컴파일한다. 매트릭스 빌드 대상:
| OS | 아키텍처 |
|---|---|
| ubuntu-latest | x86_64, aarch64 |
| macos-latest | x86_64, aarch64 |
| windows-2019 | x64 |

각 조합에서 [[Build-System]]의 플랫폼별 Makefile/Visual Studio 프로젝트를 사용해 빌드하고, Release 발행 시에는 그 결과물을 GitHub Release 자산(`vina_1.2.7_<os>_<arch>` 형식)으로 업로드하는 것으로 추정된다 — 이 자산 이름 패턴이 바로 이 노트북 프로젝트의 Cell 1이 `platform.system()`/`platform.machine()`으로 감지해 내려받는 대상이다.

### `pypi-build.yml`
Python 바인딩([[Python-setup]], [[Python-vina]])을 sdist/wheel로 빌드해 PyPI에 업로드한다. 매트릭스:
| OS | 아키텍처 |
|---|---|
| ubuntu-latest | x86_64 |
| macos-latest | x86_64 |
| macos-latest | arm64 |

`actions/checkout@v4`으로 소스를 받은 뒤, [[Python-setup]]의 `setup.py`를 통해 SWIG 래퍼([[Python-swig-vina]], [[Python-swig-autodock_vina]])를 생성하고 패키징한다. Linux는 `manylinux` 휠을 만들기 위해 별도 스크립트(`build/python/build-linux-wheels.sh`)를 쓰는 것으로 보인다.

## 동작 방식
1. 코드에 변경이 생기면(문서/예제/데이터 제외) 두 워크플로가 병렬로 트리거된다.
2. `compile-binaries.yaml`은 5개 OS/아키텍처 조합에서 네이티브 바이너리를 컴파일해 검증한다.
3. `pypi-build.yml`은 3개 OS/아키텍처 조합에서 Python 휠을 빌드한다.
4. GitHub Release가 발행되면 두 워크플로 모두 산출물을 공개 배포 채널(GitHub Release 자산, PyPI)에 업로드한다.

## 의존성
- `compile-binaries.yaml`은 [[Build-System]]의 Makefile/vcxproj를 실행
- `pypi-build.yml`은 [[Python-setup]]을 실행

## 참고
- 실제 빌드 규칙 상세는 [[Build-System]]
- Python 패키징 상세는 [[Python-setup]]
