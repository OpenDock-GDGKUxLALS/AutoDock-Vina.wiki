# `src/lib/parallel_progress.h`

## 개요
`parallel_progress.h`는 [[Lib-incrementable-h]]의 `incrementable` 인터페이스를 구현하는 스레드-안전 진행률 표시기 `parallel_progress`를 정의한다. [[Lib-parallel_mc-cpp]]가 여러 스레드에서 동시에 여러 몬테카를로 태스크를 실행할 때, 각 태스크의 진행 상황(`++(*increment_me)` 호출)을 하나의 카운터로 안전하게 합산하고 콘솔에 진행 막대를 표시하거나 외부 콜백(예: 퍼센트 진행률 보고)을 호출하는 역할을 한다.

## 주요 구성요소

| 이름 | 역할 |
|---|---|
| `boost_progress` | Boost 버전에 따라 `boost::progress_display`(구버전, `<boost/progress.hpp>`) 또는 `boost::timer::progress_display`(BOOST_VERSION ≥ 107200, `<boost/timer/progress_display.hpp>`)로 조건부 정의되는 타입 별칭 |
| `struct parallel_progress : public incrementable` | 진행률 표시기 본체 |
| 생성자 | `parallel_progress(std::function<void(double)>* c = NULL)` | 외부 콜백 포인터(`callback`)를 선택적으로 받음 |
| `init` | `void init(unsigned long n)` | 전체 작업량 `count`를 설정하고 `boost_progress` 객체를 새로 생성 |
| `operator++` | `void operator++()` | 뮤텍스로 보호된 채 내부 카운터를 1 증가시키고, 콜백이 있으면 `value/count`(진행 비율)로 호출 |
| 소멸자 | `virtual ~parallel_progress()` | 동적 할당한 `boost_progress` 객체 해제 |

## 동작 방식
`operator++()`는 `boost::mutex::scoped_lock`으로 `self` 뮤텍스를 잠근 뒤 `++(*p)`(Boost의 진행률 표시 객체 증가, 콘솔 출력 겸함)를 호출하고, 콜백이 등록되어 있으면 `(double)value/count`를 인자로 넘겨 호출한다. 여러 스레드가 동시에 `++`를 호출해도 뮤텍스 덕분에 카운터가 꼬이지 않는다. [[Lib-parallel_mc-cpp]]에서는 `display_progress`가 참일 때만 `pg`(이 클래스의 인스턴스) 포인터를 `parallel_mc_aux`에 전달하고, `pp.init(num_tasks * mc.global_steps)`로 전체 스텝 수를 미리 알려준다.

## 의존성
- include: `<boost/version.hpp>`(버전 분기), `<boost/progress.hpp>` 또는 `<boost/timer/progress_display.hpp>`(버전에 따라), `<boost/thread/mutex.hpp>`, `<functional>`, `incrementable.h`(상속 대상 인터페이스).
- 사용하는 파일: `grep -rn "parallel_progress.h"` 결과 `src/lib/parallel_progress.cpp`(자기 구현), `src/lib/parallel_mc.cpp`(병렬 몬테카를로에서 진행률 표시에 사용)에서 include된다.

## 참고
- [[Lib-incrementable-h]] — 이 클래스가 구현하는 추상 인터페이스.
- [[Lib-parallel_progress-cpp]] — 구현 파일(현재는 거의 비어 있음, 아래 문서 참고).
- [[Lib-parallel_mc-cpp]] — 이 클래스를 진행률 콜백으로 사용하는 상위 코드.
