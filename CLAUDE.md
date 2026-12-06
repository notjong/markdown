# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 현재 상태

앱 코드는 아직 없다. 저장소에는 기획 문서와 디자인 시안만 있다. 첫 구현 작업은 Next.js 스캐폴딩이다(`docs/TRD.md` §10 M1).

| 문서 | 역할 |
|------|------|
| `docs/PRD.md` | 무엇을, 왜 만드는가. 범위와 인수 기준 |
| `docs/TRD.md` | 어떻게 만드는가. 아키텍처, 데이터 계약, 플러그인 인터페이스, 테스트 전략 |
| `docs/requirement.md` | 기능 요구사항 원본(FR/NFR ID). PRD·TRD는 이 ID를 참조한다 |
| `docs/markdown-editor-spec.md` | CommonMark 0.31.2 + GFM 기능별 문법·HTML 기대값. 툴바 동작과 렌더링 테스트의 기준 |
| `docs/design/project/Markdown Editor.dc.html` | Claude Design 시안(에디터 화면). 색·폰트·간격의 기준. 구현 코드로 복사하지 않는다 |

`docs/requirement.md`는 스펙 파일을 `markdown-editor-spec-commonmark.md`로 부르지만 실제 파일은 `docs/markdown-editor-spec.md`다.

## 스택

Next.js 16 (App Router) · React 19 · TypeScript strict · Tailwind CSS 4 · CodeMirror 6 · unified(remark/rehype) · lucide-react · Zustand · IndexedDB(`idb`) · react-resizable-panels · Vitest · Vercel 배포.

서버 API는 없다. 모든 데이터는 브라우저 IndexedDB에 있다. 브라우저 API(CodeMirror, IndexedDB)를 쓰는 컴포넌트는 `'use client'`이고 SSR에서 실행되면 안 된다.

## 명령어 (스캐폴딩 후 `package.json`에 이 이름으로 정의한다)

```bash
npm run dev                         # 개발 서버 (Turbopack)
npm run build                       # 프로덕션 빌드. Vercel이 실행하는 것과 같다
npm run lint                        # ESLint
npm run typecheck                   # tsc --noEmit
npm test                            # vitest run (전체)
npx vitest run src/plugins/bold.test.ts            # 파일 하나
npx vitest run -t "선택 영역을 **로 감싼다"          # 테스트 이름 하나
```

## 아키텍처 핵심

전체 그림은 `docs/TRD.md` §2. 여러 파일을 읽어야 보이는 규칙만 여기 적는다.

- **툴바 버튼 1개 = `src/plugins/` 파일 1개.** 모든 플러그인은 `MarkdownPlugin` 인터페이스를 구현하고 `src/plugins/index.ts` 배열에 등록된다. 툴바는 이 배열만 읽는다. 버튼 추가·제거로 에디터 코어나 `Toolbar.tsx`를 고치면 설계 위반이다.
- **플러그인은 순수 함수다.** `apply({doc, selectionStart, selectionEnd}) → {doc, selectionStart, selectionEnd}`. CodeMirror·React·DOM을 import하지 않는다(아이콘 컴포넌트 참조만 예외). 공통 조작은 `src/plugins/helpers.ts`에만 둔다. 플러그인끼리 import하지 않는다.
- **CodeMirror 연결은 한 곳.** `MarkdownEditor.tsx`가 `EditorChange`를 최소 변경 범위의 트랜잭션 1개로 바꿔 dispatch한다(실행 취소 1회 = 버튼 1회).
- **프리뷰 HTML은 반드시 `rehype-sanitize`를 거친다.** 파이프라인은 `src/lib/markdown/pipeline.ts` 한 곳에서만 만든다.
- **저장소 접근은 `src/lib/storage/`만 한다.** 컴포넌트와 Zustand 스토어는 IndexedDB를 직접 열지 않는다.

## SDD 워크플로 (SpecKit)
- 신규 기능은 spec 먼저 — 코드보다 명세가 앞선다
- /speckit-constitution → 프로젝트 구현 원칙·제약 확정
- /speckit-specify → 요구사항 명세  ·  /speckit-clarify → 모호함 해소
- /speckit-plan → tasks → implement  (구현 전 /speckit-analyze 정합성 점검)
- 산출물 위치: specs/<feature>/{spec,plan,tasks}.md  ·  spec 없는 구현 금지

### Tidy First 접근법

변경을 두 종류로 나누고 한 커밋에 섞지 않는다.

- **구조적 변경**: 행위를 바꾸지 않는 정리(이름 변경, 함수 추출, 코드 이동).
- **행위적 변경**: 기능 추가·수정.

둘 다 필요하면 구조적 변경을 먼저 하고, 전후로 테스트를 돌려 행위가 같음을 확인한다.

### 리팩터링 가이드라인

한 번에 리팩터링 하나만 하고, 정립된 이름을 쓴다(Extract Function, Rename Variable, Introduce Constant 등). 매 단계 뒤 `npm test`. 고칠 것이 없으면 억지로 고치지 않는다.

### 커밋 규율

1. 모든 테스트가 통과하고 경고가 없을 때만 커밋한다.
2. 커밋은 구조적 또는 행위적 중 하나만 담고, 메시지 본문에 `[STRUCTURAL]` 또는 `[BEHAVIORAL]`을 적는다.
3. 작은 커밋을 자주 한다.

## UI 규칙

`.claude/rules/anti-ai-slop.md`가 모든 UI 코드에 적용된다. 그라데이션·컬러 그림자·장식 모션 금지, 무채색 + 액센트 1색, `border-radius` 0~8px, 폰트는 의도적으로 고르고 이유를 밝힌다.

디자인 시안의 토큰(색·폰트)은 `docs/TRD.md` §8에 정리했다. 시안 중 규칙과 충돌하는 부분(큰 그림자, `radius 12px`, 모달 `blur 50px` 그림자)은 규칙을 따른다.
