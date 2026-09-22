# `.gitignore`

## 개요
Git이 버전 관리에서 제외할 파일 패턴을 정의한다. 대부분 빌드 산출물과 SWIG가 자동 생성하는 래퍼 코드다.

## 주요 내용
```
*.DS_Store
*.o
build/python/vina/autodock_vina_wrap.cpp
build/python/vina/vina_wrapper.py
build/python/vina.egg-info/
build/python/build/
```
- `*.DS_Store`: macOS Finder가 생성하는 메타데이터 파일.
- `*.o`: C++ 컴파일 중간 산출물(오브젝트 파일). `build/linux`, `build/mac` 등에서 `make` 실행 시 생성된다.
- `build/python/vina/autodock_vina_wrap.cpp`, `build/python/vina/vina_wrapper.py`: SWIG가 `.i` 인터페이스 파일([[Python-swig-autodock_vina]], [[Python-swig-vina]])로부터 자동 생성하는 C++ 래퍼 소스와 Python 래퍼 모듈. 빌드할 때마다 재생성되므로 저장소에 커밋하지 않는다.
- `build/python/vina.egg-info/`, `build/python/build/`: Python `setuptools` 빌드/패키징 시 생성되는 임시 디렉터리([[Python-setup]] 참고).

## 의존성
Git 자체의 설정 파일이라 코드 레벨 의존성은 없지만, 여기 나열된 패턴들은 [[Python-swig-vina]], [[Python-swig-autodock_vina]], [[Python-setup]]이 빌드 시점에 실제로 만들어내는 산출물과 직접 대응된다.

## 참고
- SWIG 빌드 파이프라인 전체 흐름은 [[Python-vina]], [[Python-swig-vina]] 참고
