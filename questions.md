# 미해결 / 다시 볼 주제

학습 중 "이거 나중에 더 깊이 파고 싶다" 싶은 주제 적재 장소.

세션 시작 전 훑어보고 그날 다룰 주제 고를 수 있음.

---

## 🟢 다음 챕터 (Ch.2 마무리 또는 Ch.3)

### Ch.2 남은 도구 (선택, 짧음)
- [ ] **`ArrayPool<T>` / `MemoryPool<T>`** — 배열 풀링의 표준 라이브러리 구현. Span<T>과 잘 엮임.

### Ch.3 — Closures & Async
- [ ] **Closure 캡처 깊이 분석** — 람다가 외부 변수 잡을 때 컴파일러가 만드는 숨겨진 class. 캡처 회피 패턴.
- [ ] **async/await에서의 숨은 할당** — `Task`, `Task<T>`, `ValueTask`. `ValueTask`가 무할당인 이유.
- [ ] **UniRx / R3 패턴 분석** — Observable 체인에서 어디서 할당이 일어나는지
- [ ] **Lambda allocation 회피 트릭** — static lambda (C# 9+), 캡처 분리 등

---

## 🟠 GC 심화 (Ch.4, 선택)

- [ ] **Tri-color marking 알고리즘** — Concurrent GC의 핵심
- [ ] **Incremental GC 동작** (Unity 2019+) — 어떻게 GC pause를 여러 프레임에 분산하는지
- [ ] **.NET Server GC vs Workstation GC** — 차이와 선택 기준
- [ ] **ZGC, Shenandoah 같은 low-pause GC** — 어떻게 그렇게 짧은 pause를 달성하는지
- [ ] **메모리 모델 (Memory Model)** — 멀티스레드, volatile, memory barrier 등

---

## 🔵 외부 학습 자료 (찾아볼 것)

- [ ] **Mike Acton의 "Data-Oriented Design" 발표 영상** (CppCon 또는 GDC) — 캐시 친화 설계의 정수
- [ ] **Unity DOTS 공식 자료** — ECS 실전 적용
- [ ] **.NET runtime 소스코드** — `Dictionary<T>`의 실제 구현, `EqualityComparer<T>.Default` 분기 로직
- [ ] **ZLogger** — Unity용 무할당 로깅 라이브러리

---

## 🟣 직접 검증 / 실습해보고 싶은 것

- [ ] **Unity Profiler로 GC alloc 측정 연습** — 풀링 전/후 비교, 박싱 발생 vs 회피 비교
- [ ] **내 코드 점검 체크리스트**:
    - `IEnumerable<T>` 변수 패턴 → `List<T>` 등 구체 타입으로 바꿀 곳 찾기
    - struct 키 Dictionary 사용처 → `IEquatable<T>` 구현 여부 확인
    - `Debug.Log` 직접 호출 → `[Conditional]` 래퍼로 통일
    - mutable struct 있는지 → `readonly struct`로 가능한지 검토
    - 큰 struct 함수 인자 → `in` 적용 가능한 곳 찾기
    - 문자열 파싱 hot path → `Span<T>` 적용 검토
    - 매 프레임 new 하는 class → Object Pool 적용 검토
- [ ] **사용 중인 Unity의 C# 버전 확인** — C# 10+ 지원 여부 (string interpolation 박싱 개선)
- [ ] **`gameObject.tag` 박싱 현황 확인** — 2026년 기준 Unity에서 여전히 그런지

---

## ⚪ 막연한 흥미 (언젠가)

- [ ] **Roslyn 분석기 직접 만들기** — 박싱 패턴 자동 감지하는 분석기
- [ ] **Source Generator** 활용 — 무할당 코드 자동 생성 (예: `IEquatable<T>` 자동 구현)
- [ ] **JIT 코드 직접 들여다보기** — Rider의 disassembly 기능으로 박싱 실제 명령어 확인
- [ ] **`Marshal.SizeOf` vs `sizeof`** — 차이와 사용처
- [ ] **`Span<T>` vs `Memory<T>`** — Memory<T>는 힙에 저장 가능한 버전. 언제 어느 거?

---

<!-- 새 항목 추가 시 ✅ 표시로 완료된 거 별도 섹션으로 옮기기 -->

## ✅ 해결됨

- ~~Unity가 generational GC를 못 쓰는 이유~~ → Ch.0
- ~~Boxing의 메모리 레벨 메커니즘~~ → Ch.1
- ~~Dictionary가 IEquatable<T>를 자동으로 활용하는 메커니즘~~ → Ch.1
- ~~Mutable struct가 왜 위험한지~~ → Ch.1
- ~~Unity 파편화가 영구적인 이유 (non-compacting, native interop)~~ → Ch.2
- ~~Object Pooling의 함정 (state leak, double return, ownership)~~ → Ch.2
- ~~ref/in/out의 차이와 본질 (주소 전달)~~ → Ch.2
- ~~ref local이 class를 대체 못 하는 이유 (지역적)~~ → Ch.2
- ~~ref struct가 왜 필요한지, Span<T>가 왜 ref struct인지~~ → Ch.2
- ~~stackalloc의 위험 (StackOverflow)~~ → Ch.2
