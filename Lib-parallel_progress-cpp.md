# `src/lib/parallel_progress.cpp`

## 개요
`parallel_progress.cpp`는 [[Lib-parallel_progress-h]]의 구현 파일이다. 하지만 실제 내용은 `#include "parallel_progress.h"`와 주석(`// FIXME rm`, 이전 include에 대한 주석)뿐이며, `parallel_progress` 클래스의 모든 멤버 함수(`init`, `operator++`, 생성자/소멸자)는 헤더에 inline으로 이미 정의되어 있다. 즉 이 `.cpp` 파일은 헤더가 컴파일 단위로 최소 한 번 인스턴스화되도록 하는 자리 표시자(placeholder) 역할만 한다.

## 주요 구성요소
이 파일 자체에는 함수나 클래스 정의가 없다. 전체 내용은 다음과 같다:

```cpp
#include "parallel_progress.h"

//#include <boost/thread/condition.hpp> // FIXME do we need this?

// FIXME rm
```

## 동작 방식
빌드 시스템이 `parallel_progress.h`가 실제로 문법적/의미적으로 문제없이 컴파일되는지 확인하는 용도 외에는 특별한 로직이 없다. 실질적인 동작(뮤텍스 잠금, 카운터 증가, 콜백 호출 등)은 모두 [[Lib-parallel_progress-h]]에 inline으로 정의되어 있으므로 그쪽 문서를 참고해야 한다. 주석에 남은 `FIXME rm`은 원저자가 이 파일을 정리 대상으로 표시해 둔 것으로 보이며, 실제로 제거해도 기능상 문제는 없을 가능성이 있다(단, 빌드 스크립트가 이 `.cpp`를 소스 목록에 명시하고 있다면 빌드 설정도 함께 수정해야 함 — 정확한 동작은 추가 확인 필요).

## 의존성
- include: `parallel_progress.h`뿐.
- 사용하는 파일: 이 `.cpp`는 컴파일 단위이므로 다른 파일에서 include되지 않는다.

## 참고
- [[Lib-parallel_progress-h]] — 실제 클래스 정의와 로직이 담긴 헤더. 이 파일을 이해하려면 반드시 헤더 문서를 함께 봐야 한다.
- [[Lib-incrementable-h]] — `parallel_progress`가 구현하는 인터페이스.
