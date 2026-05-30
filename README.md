# SLG CS Study — Jeong의 게임 클라이언트 C# 학습 자료

Unity / .NET C# 게임 클라이언트 개발자 관점에서 GC, 메모리, 무할당 코딩, 성능 최적화 등을 깊이 공부하는 개인 학습 저장소.

---

## 📚 챕터 목차

| # | 챕터 | 주요 내용 | 상태 |
|---|---|---|---|
| 00 | [GC Foundations](Docs/00_GC_Foundations/) | GC 기본 개념, Unity Boehm GC, Generational GC, Write Barrier, 캐시미스 | ✅ 완료 |
| 01 | [Struct vs Class + Boxing](Docs/01_NoAlloc_StructClass_Boxing/) | 값/참조 타입, 메모리 위치 규칙, Boxing 메커니즘과 회피, Mutable Struct 함정 | ✅ 완료 |
| 02 | [NoAlloc Tools](Docs/02_NoAlloc_Tools/) | Object Pooling, `ref`/`in`/`out`, `ref local`, `ref struct`, `Span<T>`, `stackalloc` | ✅ 완료 |
| 03 | Closure & Async (예정) | 람다 캡처 함정, async/await 무할당 패턴, UniRx/R3 분석 | 🟡 다음 |
| 04 | 심화 GC 이론 (선택) | Tri-color marking, Concurrent GC, .NET Server vs Workstation, ZGC | ⚪ 대기 |

---

## 🧭 사용 가이드

### 학습 흐름
1. **새 세션 시작 시**: `progress.md` 마지막 항목 확인 → 다음 갈 챕터 결정
2. **Claude와 대화 시작 멘트**: 
   > "지난번 Ch.X PDF 끝냈고, Ch.Y 가자" 또는  
   > "questions.md에 적힌 ___ 부분 깊이 파고 싶어"
3. **세션 끝 후**: 
   - PDF 받으면 해당 챕터 폴더에 저장
   - `progress.md`에 세션 로그 추가
   - 새로 생긴 의문/관심사는 `questions.md`에 적재

### 폴더 구조
```
SLG_CS_Study/
├── README.md           # 이 파일
├── progress.md         # 학습 진행 로그
├── questions.md        # 미해결/다시 볼 주제
│
├── Docs/               # 챕터별 정리본 (PDF + 메모)
├── Cheatsheets/        # 한 페이지짜리 빠른 참조
└── CodeSamples/        # 실제 동작 코드 예제
```

### 명명 규칙
- 챕터 폴더: `NN_주제_세부.pdf` (예: `01_NoAlloc_StructClass_Boxing/`)
- PDF: `[주제]_Ch[N].pdf` (예: `무할당코딩_Ch1.pdf`)
- 노트: 마크다운(.md). 실습 메모, 디버깅 기록 등 자유 형식

---

## 🔧 추천 도구

- **Markdown 편집**: JetBrains Rider (기본 지원) 또는 VS Code (Markdown All in One 확장)
- **PDF 뷰어**: Acrobat, Sumatra PDF, 또는 Edge/Chrome
- **버전 관리** (추천): 이 폴더 `git init`해서 학습 히스토리 추적
- **Mermaid 다이어그램**: 마크다운에 직접 작성 가능 (Rider/VS Code에서 미리보기 지원)

---

## ✨ 학습 원칙

1. **이해 못 한 채로 넘어가지 않기** — "흐름은 알겠는데 설명 못 한다"는 신호.
2. **한국어로 정돈해서 말해보기** — 머리에 있는 걸 문장으로 옮기는 게 진짜 이해.
3. **실제 코드로 짜보기** — 글로 읽는 거랑 100배 다름. `CodeSamples/`에 쌓아갈 것.
4. **질문 적재하기** — 당장 못 본 거 그냥 넘어가지 말고 `questions.md`에.

---

마지막 업데이트: 2026-05-30
