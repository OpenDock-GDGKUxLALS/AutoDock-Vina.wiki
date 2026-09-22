# `readthedocs.yml`

## 개요
[Read the Docs](https://readthedocs.org/) 서비스가 이 저장소의 문서를 자동으로 빌드/호스팅하도록 설정하는 구성 파일이다(`.readthedocs.yml` v2 스펙). README.md의 "Documentation Status" 배지가 가리키는 `autodock-vina.readthedocs.io` 사이트가 바로 이 설정으로 빌드된다.

## 주요 내용
```yaml
version: 2

sphinx:
   builder: html
   configuration: docs/source/conf.py
   fail_on_warning: false

formats: all

build:
  os: ubuntu-22.04
  tools:
    python: "3.12"

python:
   install:
     - requirements: docs/requirements.txt
```
- **sphinx**: `docs/source/conf.py`([[Docs-Directory]] 참고)를 설정 파일로 사용해 Sphinx로 HTML 문서를 빌드한다. `fail_on_warning: false`라 경고가 있어도 빌드는 계속 진행된다.
- **formats: all**: HTML 외에 PDF 등 추가 포맷도 함께 빌드한다.
- **build**: Ubuntu 22.04, Python 3.12 환경에서 빌드한다.
- **python.install**: `docs/requirements.txt`에 명시된 Python 패키지(Sphinx, 테마 등)를 먼저 설치한다.
- conda 환경(`build/python/environment.yml`)을 쓰는 옵션은 주석 처리되어 있어 현재는 사용하지 않는다.

## 의존성
- `docs/source/conf.py`를 직접 참조 ([[Docs-Directory]])
- `docs/requirements.txt`를 참조
- 이 파일 자체는 Read the Docs 플랫폼이 저장소 루트에서 자동으로 찾아 읽는다(다른 코드가 이 파일을 import하지 않음).

## 참고
- 실제 문서 소스와 목차는 [[Docs-Directory]]
