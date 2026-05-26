# 학습 진행 로그

세션별 학습 내용, 핵심 인사이트, 다음 계획을 기록.

새 세션 시작 전 마지막 항목 읽으면 어디까지 했는지 1분 안에 파악 가능.

---

## 📅 2026-05-26 — Session #1 & #2 (GC + 무할당 Ch.1)

**소요 시간**: 1일 (집중적으로)  
**커버리지**: GC 기본 ~ 무할당 코딩 Chapter 1 완료

### Session #1: GC Foundations
**산출물**: `Docs/00_GC_Foundations/GC_학습정리.pdf` (6 페이지)

**핵심 학습**:
- Unity는 **Boehm-Demers-Weiser GC** 사용 (Generational 아님!) - 1988년산 알고리즘
- Generational GC가 빠른 이유: minor collection + Write Barrier + Card Table
- Reference Counting을 .NET이 안 쓰는 이유: 순환 참조 + 멀티스레드 비용
- Unity가 Generational 못 쓰는 두 가지 기술적 문제:
    1. **객체 이동 시 native 포인터 깨짐** (C++ 엔진이 C# wrapper 주소 들고 있음)
    2. **Write Barrier가 C++ 코드에 삽입 불가** (C++ 컴파일러는 .NET 내부 구조 모름)
- 캐시미스, Cache Line, ECS/DOTS의 SoA 패턴

**가장 인상 깊었던 부분**: Unity가 왜 generational GC를 못 쓰는지의 진짜 이유 (대부분의 자료는 단순히 "Boehm GC 쓴다"고만 함).

---

### Session #2: 무할당 코딩 Chapter 1 — Struct vs Class + Boxing
**산출물**: `Docs/01_NoAlloc_StructClass_Boxing/무할당코딩_Ch1.pdf` (13 페이지)

**핵심 학습**:

#### Struct vs Class
- 본질: **값 복사** vs **참조 복사**
- "struct = 스택" 단순화 틀림. 정확한 룰: **"struct는 자기를 담은 곳에 산다"**
- 클래스 안 struct 필드 = **인라인 임베딩** (캐시 친화성의 핵심)
- 판단 룰 5가지: Identity > Transient > 공유+수정 > 크기 > 참조필드+가변
- Unity Collision은 class지만 object pool로 alloc 회피

#### Boxing
- **본질**: 참조 타입 자리(8B 주소 슬롯)에 값 타입 넣으려고 할 때, 힙에 박스 만들어 우회
- 박스 구조: 16B 헤더 + 값 복사 = ~24B (원본 8B 대비 3배)
- 4가지 케이스: object 대입, string concat (`Concat(object, object)`), interface 대입, IEnumerable foreach
- 비용: GC 압박 + 메모리 3배 + 캐시 깨기 + 슬로우 패스

#### 회피 기술 4가지
1. **구체 타입 쓰기** (`List<T>` > `IEnumerable<T>`)
2. **`IEquatable<T>` 구현** + `EqualityComparer<T>.Default`의 자동 분기
3. **제네릭 제약** `where T : IComparable<T>` (vs `IComparable`)
4. **`[Conditional("UNITY_EDITOR")]`** 로 Debug.Log 컴파일 시점 제거

#### Mutable Struct 함정
- `list[0].Increment()` — 복사본 수정해서 원본 안 바뀜 (모던 C#은 컴파일 에러)
- Boxing이랑 결합되면 세 개의 독립 복사본 발생 (원본/박스/언박싱)
- 해결: **`readonly struct`** + 변경 시 새 인스턴스 반환 패턴

**가장 인상 깊었던 부분**: Dictionary가 `IEquatable<T>` 자동으로 체크해서 빠른 경로 선택하는 메커니즘. 이거 모르면 struct를 키로 쓸 때 매 호출 박싱 폭탄.

---

### 다음 세션 계획
**Chapter 2: NoAlloc Tools — 실무 무기상자**

- Object Pooling 패턴 (Unity Collision이 했던 것)
- `ref` / `in` / `out` 키워드로 struct 복사 비용 회피
- `Span<T>` / `stackalloc` — 모던 C# 스택 기반 무할당 도구
- `ArrayPool<T>` — 배열 풀링
- (선택) Closure 함정 깊이 파기 — async/await, UniRx 패턴

**예상 시간**: 1-2 세션

---

<!-- 다음 세션 추가 시 아래 템플릿 사용 -->
<!--
## 📅 YYYY-MM-DD — Session #N (주제)

**소요 시간**: X시간  
**산출물**: 경로

### 핵심 학습
- 

### 가장 인상 깊었던 부분
- 

### 다음 세션 계획
- 
-->
