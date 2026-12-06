# TRD — 웹 마크다운 에디터 기술 설계

> **상태**: 초안 · **작성일**: 2026-12-07
> **관련 문서**: 제품 범위 [`PRD.md`](./PRD.md) · 요구사항 [`requirement.md`](./requirement.md) · 문법 기준 [`markdown-editor-spec.md`](./markdown-editor-spec.md) · 디자인 시안 [`design/project/Markdown Editor.dc.html`](./design/project/Markdown%20Editor.dc.html)
> 이 문서는 **어떻게** 만드는지 정한다. `requirement.md`와 다른 결정은 §11에 이유와 함께 적는다.

---

## 1. 설계 원칙

1. **서버 없음.** Vercel은 정적 자산과 클라이언트 번들만 서빙한다. API 라우트, 서버 액션, 환경 변수를 쓰지 않는다.
2. **플러그인은 순수 함수.** 텍스트 상태를 받아 새 텍스트 상태를 돌려준다. 에디터 엔진과 분리되어 있어 단위 테스트가 쉽다.
3. **경계마다 한 곳.** CodeMirror 연결은 `MarkdownEditor.tsx`, 렌더 파이프라인은 `pipeline.ts`, IndexedDB는 `lib/storage/`에서만 다룬다.

## 2. 아키텍처

### 2.1 레이어와 의존 방향

```text
app/ (라우트)
  └─> components/ (sidebar, editor, dashboard)
        ├─> plugins/        순수 함수. lucide 아이콘 외 의존 없음
        ├─> lib/markdown/   unified 파이프라인
        ├─> lib/store/      Zustand. lib/storage만 호출
        └─> lib/storage/    IndexedDB(idb). 다른 레이어를 모름
```

| 규칙 | 이유 |
|------|------|
| `plugins/`는 `components/`, `lib/`, `@codemirror/*`, `react`를 import하지 않는다 | 순수 함수 유지, Vitest에서 DOM 없이 테스트 |
| 플러그인끼리 import하지 않는다. 공유 로직은 `plugins/helpers.ts` | FR-6.4 격리 |
| 컴포넌트는 `lib/storage/`를 직접 부르지 않고 스토어 액션을 부른다 | 목록 갱신을 한 곳에서 처리 |
| `lib/storage/`만 `idb`를 import한다 | 저장 방식 교체 시 영향 범위 한정 |

### 2.2 디렉터리

`requirement.md` §8 구조를 따른다. 추가·변경 사항만 적는다.

| 경로 | 변경 |
|------|------|
| `src/plugins/autolink.ts` | 추가 (FR-5 표의 자동 링크 버튼) |
| `src/plugins/*.test.ts` | 플러그인 옆에 테스트를 둔다 |
| `src/lib/markdown/pipeline.test.ts` | 스펙 conformance 테스트 |
| `src/app/new/page.tsx` | 추가. 새 문서 화면(저장 전에는 `docId`가 없음) |
| `src/components/editor/useEditorShortcuts.ts` | 추가. 레지스트리의 `shortcut`을 CodeMirror keymap으로 변환 |

## 3. 라우트와 렌더링

| 경로 | 화면 | 렌더 |
|------|------|------|
| `/` | 대시보드(메뉴바 + 파일 리스트) | 레이아웃은 서버 컴포넌트, 목록은 클라이언트 |
| `/new?folderId={id}` | 새 문서. `folderId`가 있으면 폴더 미리 선택 | 클라이언트 |
| `/editor/[docId]` | 기존 문서 편집 | 클라이언트. 데이터는 IndexedDB에서 로드 |

- `MarkdownEditor`는 `next/dynamic(() => import(...), { ssr: false })`로 불러온다. CodeMirror는 `window`가 필요하다.
- `/editor/[docId]`는 빌드 시 경로를 알 수 없다. 서버는 빈 셸만 내려주고, 클라이언트가 `docId`로 문서를 읽는다. 없으면 "문서를 찾을 수 없음" 상태를 보여주고 대시보드 링크를 준다.
- 공통 레이아웃(`app/layout.tsx`)이 메뉴바를 가진다. 페이지 이동 시 메뉴바 상태(너비, 펼친 폴더)가 유지된다.

## 4. 플러그인 시스템

### 4.1 타입 — `src/plugins/types.ts`

`requirement.md` §7.1 인터페이스를 그대로 쓰고 필드 하나를 추가한다.

```ts
import type { LucideIcon } from "lucide-react";

export interface EditorState {
  doc: string;
  selectionStart: number;
  selectionEnd: number;
}

export type EditorChange = EditorState;

export type PluginGroup = "heading" | "inline" | "list" | "block" | "insert";

export interface MarkdownPlugin {
  id: string;                 // 고유. 파일명과 같게. 예: "bold"
  label: string;              // 툴팁·aria-label (한글)
  icon: LucideIcon;
  group: PluginGroup;         // 툴바 구분선 위치
  shortcut?: string;          // CodeMirror 키 표기. 예: "Mod-b"
  apply(state: EditorState): EditorChange;
  isActive?(state: EditorState): boolean;
}
```

`group`을 `inline | block | special`에서 5개로 늘린 이유: 시안의 툴바가 제목 / 인라인 / 목록 / 블록 / 삽입으로 구분선을 나눈다.

### 4.2 헬퍼 — `src/plugins/helpers.ts`

| 함수 | 동작 | 쓰는 플러그인 |
|------|------|--------------|
| `toggleWrap(state, open, close, placeholder)` | 선택 바깥 또는 안쪽 양끝에 구분자가 있으면 제거, 없으면 추가. 선택이 없으면 `placeholder`를 넣고 그 부분을 선택한다 | bold, italic, strikethrough, code, autolink |
| `toggleLinePrefix(state, prefix, match)` | 선택이 걸친 **모든 줄**에 적용. 모든 줄이 `match`에 맞으면 제거, 아니면 기존 블록 접두(`#`, `>`, 목록 마커)를 지우고 `prefix`를 붙인다 | heading 1~6, quote, bulletList, taskList |
| `numberLines(state)` | 줄마다 `1. 2. 3.` | orderedList |
| `insertBlock(state, text, selectOffset, selectLength)` | 앞뒤 빈 줄을 보장하고 블록을 넣는다(스펙 §3.8 setext 오인 방지) | codeBlock, hr, table |
| `insertInline(state, text, selectOffset, selectLength)` | 커서 위치에 넣고 지정 구간을 선택한다 | link, image, hardBreak |

요구사항 §7.2 예시 코드의 `wrapSelection`은 토글이 없고, `toggleLinePrefix`는 첫 줄만 처리한다. 위 표의 동작으로 바꾼다. 시안 `apply()`의 `wrap`·`lines`·`block` 함수가 같은 동작을 하므로 참고한다.

### 4.3 플러그인 목록

| 파일 | id | 아이콘 | 헬퍼 | 단축키 | 스펙 |
|------|----|--------|------|--------|------|
| `heading.ts` (팩토리 ×6) | `heading-1`~`heading-6` | `Heading1`~`Heading6` | toggleLinePrefix | `Mod-Alt-1`~`6` | §3.1 |
| `bold.ts` | `bold` | `Bold` | toggleWrap `**` | `Mod-b` | §4.1 |
| `italic.ts` | `italic` | `Italic` | toggleWrap `*` | `Mod-i` | §4.2 |
| `strikethrough.ts` | `strikethrough` | `Strikethrough` | toggleWrap `~~` | `Mod-Shift-x` | §7.1 |
| `code.ts` | `code` | `Code` | toggleWrap `` ` `` | `Mod-e` | §4.4 |
| `codeBlock.ts` | `code-block` | `SquareCode` | insertBlock | `Mod-Alt-c` | §3.6 |
| `link.ts` | `link` | `Link` | insertInline | `Mod-k` | §4.5 |
| `image.ts` | `image` | `Image` | insertInline | — | §4.7 |
| `autolink.ts` | `autolink` | `Link2` | toggleWrap `<` `>` | — | §4.8 |
| `quote.ts` | `quote` | `Quote` | toggleLinePrefix | `Mod-Shift-.` | §3.3 |
| `bulletList.ts` | `bullet-list` | `List` | toggleLinePrefix | `Mod-Shift-8` | §3.4 |
| `orderedList.ts` | `ordered-list` | `ListOrdered` | numberLines | `Mod-Shift-7` | §3.5 |
| `taskList.ts` | `task-list` | `ListChecks` | toggleLinePrefix | `Mod-Shift-9` | §7.3 |
| `table.ts` | `table` | `Table` | insertBlock | — | §7.2 |
| `hr.ts` | `hr` | `Minus` | insertBlock | — | §3.8 |
| `hardBreak.ts` | `hard-break` | `WrapText` | insertInline `\`+줄바꿈 | `Shift-Enter` | §4.9 |

플러그인별 세부 규칙:

- **italic**: `**`를 italic 구분자로 오인하지 않는다. `***x***`(굵은 기울임)는 bold와 italic을 차례로 누르면 생긴다. 별도 버튼은 없다.
- **code**: 선택에 백틱이 있으면 더 긴 백틱으로 감싼다(스펙 §4.4).
- **codeBlock**: 선택에 ` ``` `가 있으면 바깥 펜스를 더 길게 만든다. 커서는 info string 자리에 둔다.
- **link / image**: 결과는 `[선택](https://)`. URL 부분을 선택 상태로 둬서 바로 입력하게 한다. 요구사항 FR-5.4의 URL 다이얼로그는 `components/editor/`에 두고, 다이얼로그 결과를 `apply` 전 상태에 반영하지 않는다(플러그인을 순수하게 유지). 다이얼로그는 v1에서 선택 사항으로 둔다(§11 D4).
- **toggleWrap 공통**: 선택이 빈 줄(블록 경계)을 넘으면 아무것도 하지 않는다(스펙 §6: 인라인은 블록 경계를 넘지 않음).

### 4.4 레지스트리 — `src/plugins/index.ts`

`MarkdownPlugin[]` 배열 하나. 배열 순서 = 툴바 순서. 그룹이 바뀌는 지점에 툴바가 구분선을 그린다. 모듈 로드 시 `id` 중복과 `shortcut` 중복을 검사해 개발 모드에서 오류를 던진다.

### 4.5 CodeMirror 연결 — `MarkdownEditor.tsx`

```text
버튼 클릭 / 단축키
  → state = { doc, selectionStart: sel.from, selectionEnd: sel.to }
  → next = plugin.apply(state)
  → 공통 접두·접미를 잘라 최소 변경 범위 {from, to, insert} 계산
  → view.dispatch({ changes, selection: {anchor, head}, userEvent: "input.toolbar", scrollIntoView: true })
  → view.focus()
```

- 전체 문서를 교체하지 않고 최소 범위만 바꾼다. 히스토리·커서 위치·IME 조합 상태를 보존하기 위해서다.
- dispatch 1회 = 실행 취소 1회.
- 다중 선택은 v1에서 주 선택(`main`)만 처리한다.
- `isActive`는 선택이 바뀔 때마다 모든 플러그인에 대해 계산해 버튼의 `aria-pressed`에 반영한다.

## 5. 데이터 계약

### 5.1 IndexedDB 스키마 — DB 이름 `markdown-editor`, 버전 1

| 스토어 | keyPath | 인덱스 | 필드 |
|--------|---------|--------|------|
| `folders` | `id` | `by-name` (unique) | `id: string`(UUID), `name: string`, `createdAt: number` |
| `documents` | `id` | `by-folder` (`folderId`), `by-folder-title` (`[folderId, title]`, unique), `by-updated` (`updatedAt`) | `id: string`, `folderId: string`, `title: string`, `content: string`, `createdAt: number`, `updatedAt: number` |

- 시각은 `Date.now()` 밀리초.
- `id`는 `crypto.randomUUID()`.
- `folders.parentId`(요구사항 §6)는 v1에서 만들지 않는다. 폴더 중첩이 비목표이고, 나중에 버전 2 마이그레이션으로 추가할 수 있다.
- 스키마 변경은 `openDB`의 `upgrade(db, oldVersion)`에서 버전별 분기로만 한다.

### 5.2 검증 규칙

| 대상 | 규칙 | 위반 시 |
|------|------|--------|
| 폴더명 | 앞뒤 공백 제거 후 1~64자. `/ \ : * ? " < > \|` 금지. 대소문자 무시 중복 금지 | 입력창 아래 오류 문구, 생성 안 함 |
| 문서 제목 | 폴더명과 같은 문자 규칙. 같은 폴더에 같은 제목 금지 | 저장 차단, 오류 문구 |
| 폴더 미선택 | 새 문서 저장 시 `folderId` 필수 | 저장 버튼 비활성 + 이유 툴팁 |

금지 문자는 `.md` 파일로 내보낼 때 OS 파일명으로 그대로 쓰기 위해서다. 대소문자 무시 중복 검사는 `by-name` 인덱스로는 안 되므로, 저장소 함수가 전체 이름을 읽어 비교한다(폴더 수가 적어 비용이 작다).

### 5.3 저장소 API — `src/lib/storage/`

```ts
// folders.ts
listFolders(): Promise<Folder[]>
createFolder(name: string): Promise<Folder>            // 검증 실패 시 ValidationError
renameFolder(id: string, name: string): Promise<void>  // 권장 기능
deleteFolder(id: string): Promise<void>                // 하위 문서도 같은 트랜잭션에서 삭제

// documents.ts
listDocuments(): Promise<DocMeta[]>                    // content 제외, updatedAt 내림차순
getDocument(id: string): Promise<Doc | undefined>
createDocument(input: { folderId: string; title: string; content: string }): Promise<Doc>
updateDocument(id: string, patch: { title?: string; content?: string }): Promise<Doc>
deleteDocument(id: string): Promise<void>
```

- 목록 함수는 `content`를 읽지 않는다. 대시보드가 큰 문서를 모두 메모리에 올리지 않게 한다.
- 오류는 `ValidationError`(사용자에게 보여줄 문구 포함)와 그 외(저장 실패)로 나눈다. 저장 실패 시 에디터 내용은 유지한다.

### 5.4 데이터 보존

- 앱 첫 실행 시 `navigator.storage.persist()`를 요청한다. 브라우저가 저장 공간 부족 시 데이터를 지우지 않도록 하기 위해서다.
- 문서마다 `.md` 다운로드(`Blob` + `<a download>`)를 제공한다. 파일명은 `{title}.md`.
- File System Access API 내보내기·가져오기(FR-7.5)는 선택 기능이다. 지원 브라우저에서만 버튼을 보인다(`'showDirectoryPicker' in window`).

## 6. 렌더링 파이프라인 — `src/lib/markdown/pipeline.ts`

```text
remark-parse → remark-gfm → remark-rehype → rehype-sanitize → rehype-highlight → rehype-stringify
```

| 결정 | 내용 |
|------|------|
| 순서 | `rehype-sanitize`가 하이라이트보다 **먼저**다. 하이라이트가 만드는 `class`는 신뢰된 출력이라 정제 대상이 아니다 |
| sanitize 스키마 | `defaultSchema`(GitHub 기준)를 그대로 쓴다. `code`의 `language-*` 클래스와 작업 목록 `input[type=checkbox]`가 살아남는지 테스트로 확인하고, 빠지면 그 속성만 스키마에 추가한다 |
| `allowDangerousHtml` | 쓰지 않는다. 원시 HTML은 sanitize가 제거·정제한다 |
| 프로세서 | 모듈 스코프에서 한 번 만들고 재사용한다(`unified().use(...).freeze()`) |
| 호출 | 에디터 입력 → 150ms 디바운스 → `processSync` → `Preview`가 `dangerouslySetInnerHTML`로 출력. 정제된 HTML만 이 경로로 들어온다 |
| 수식 | `rehype-katex`는 v1에서 넣지 않는다(요구사항에서 "선택"). 넣을 때는 sanitize 뒤에 둔다 |

`react-markdown`을 쓰지 않는 이유: conformance 테스트가 HTML 문자열을 비교하므로 문자열을 내는 파이프라인 하나를 테스트와 화면이 함께 쓴다.

## 7. 상태 관리 — `src/lib/store/useAppStore.ts`

| 상태 | 타입 | 영속 |
|------|------|------|
| `folders` | `Folder[]` | IndexedDB (스토어는 캐시) |
| `documents` | `DocMeta[]` | IndexedDB |
| `expandedFolderIds` | `Set<string>` | `localStorage` |
| `sidebarWidth` | `number` (180~480, 기본 260) | `localStorage` |
| `dirty` | `boolean` | 메모리 |

- 에디터 본문은 스토어에 두지 않는다. CodeMirror가 원본이고, 저장 시점에만 읽는다. 매 입력마다 전역 상태를 바꿔 메뉴바까지 다시 그리는 것을 막는다.
- 스토어 액션(`createFolder`, `saveDocument` 등)이 저장소 함수를 부르고, 성공하면 목록 상태를 갱신한다.
- `dirty`가 `true`면 `beforeunload`와 라우트 이동 전 확인을 건다(FR-7.7). 확인 대화상자 문구는 시안을 따른다.

## 8. UI 구현

### 8.1 디자인 토큰 (시안 기준)

Tailwind 4의 `@theme`에 CSS 변수로 둔다.

| 토큰 | 값 | 용도 |
|------|----|------|
| `--color-canvas` | `#ebe6dd` | 앱 바깥 배경 |
| `--color-surface` | `#f8f5ef` | 에디터 배경 |
| `--color-surface-alt` | `#f3efe7` | 툴바·하단 바 |
| `--color-paper` | `#fcfaf6` | 프리뷰 배경 |
| `--color-border` | `#e2dacd` | 구획선 |
| `--color-border-strong` | `#dcd4c7` | 외곽선, 툴바 구분선 |
| `--color-hover` | `#e6dfd3` | 버튼 hover 배경 |
| `--color-ink` | `#2b2723` | 본문 |
| `--color-ink-soft` | `#4a433b` | 아이콘·보조 텍스트 |
| `--color-muted` | `#7a7064` | 상태 문구 |
| `--color-label` | `#9a8f81` | 패널 라벨 |
| `--color-accent` | `oklch(0.5 0.11 45)` | 저장 버튼, 링크, 선택 상태 (액센트 1색) |
| `--color-dirty` | `oklch(0.62 0.13 50)` | 저장 안 됨 표시 |
| `--color-saved` | `#9cb38f` | 저장됨 표시 |

### 8.2 폰트

| 용도 | 폰트 | 이유 |
|------|------|------|
| UI | IBM Plex Sans KR | 한글·라틴 굵기 차이가 작아 짧은 라벨이 고르게 읽힌다 |
| 에디터·코드 | JetBrains Mono | `* _ \``처럼 마크다운 구분자 모양이 분명하다 |
| 프리뷰 본문·제목 | Noto Serif KR | 편집 화면(산세리프·모노)과 결과 화면을 구분하고, 긴 글을 읽기 쉽다 |

`next/font/google`로 불러와 레이아웃 이동을 막는다.

### 8.3 시안과 규칙의 충돌 처리

`.claude/rules/anti-ai-slop.md`가 우선한다.

| 시안 | 구현 |
|------|------|
| 외곽 카드 `border-radius:12px`, 모달 12px | 8px |
| `box-shadow: … 0 8px 28px …`, 토스트·모달 큰 그림자 | `0 1px 2px rgba(0,0,0,.06)` 하나만, 또는 테두리만 |
| 툴바의 직접 그린 SVG 아이콘, `B/I/S` 글자 버튼 | lucide 아이콘 (요구사항) |
| 이미지 자리표시자의 `repeating-linear-gradient` 빗금 | 점선 테두리만 |
| 분할/편집/미리보기 모드 전환 | 요구사항에 없음. v1에서 넣지 않는다 |

### 8.4 레이아웃

- 메뉴바 | 컨텐츠: `react-resizable-panels`. 메뉴바 180~480px, 키보드로 조절 가능. 너비는 `localStorage`에 저장.
- 에디터 | 프리뷰: 같은 라이브러리, 기본 50:50, 각 30~70%.
- 툴바 버튼 34×34px, 아이콘 18px, 버튼 사이 2px, 그룹 사이 1px 구분선(시안 값).
- 모든 툴바 버튼에 `aria-label`(= `label`), 툴팁에 단축키 표시(`⌘B` / `Ctrl+B`).

## 9. 테스트 전략

| 층 | 도구 | 대상 | 위치 |
|----|------|------|------|
| 플러그인 | Vitest | 각 플러그인 `apply`: 적용, 토글 해제, 선택 없음, 여러 줄, 문서 시작·끝 | `src/plugins/*.test.ts` |
| 헬퍼 | Vitest | §4.2 헬퍼의 경계 조건 | `src/plugins/helpers.test.ts` |
| 렌더 conformance | Vitest | `markdown-editor-spec.md`의 모든 문법 → HTML 쌍 | `src/lib/markdown/pipeline.test.ts` |
| 보안 | Vitest | `<script>`, `<img onerror>`, `[x](javascript:…)` 제거 | 같은 파일 |
| 저장소 | Vitest + `fake-indexeddb` | 생성·중복 검증·목록 정렬·폴더 삭제 시 하위 문서 삭제 | `src/lib/storage/*.test.ts` |
| E2E | Playwright (선택) | PRD §4 흐름 전체 | `e2e/` |

- 렌더 기대값은 스펙의 HTML과 공백·줄바꿈까지 비교하지 않는다. 양쪽을 같은 방식으로 정규화(태그 사이 공백 제거)한 뒤 비교한다. remark와 cmark의 줄바꿈 출력이 다를 수 있기 때문이다.
- 스펙 §10의 ⚠️ 항목(#13 이미지, #14 이메일 autolink, #15 GFM 출력)은 기대값을 CommonMark dingus와 GFM Spec으로 확인한 뒤 테스트에 넣는다.
- TDD 진행 방식은 `CLAUDE.md` "개발 프로세스"를 따른다.

## 10. 마일스톤

`requirement.md` §12를 따르되 순서를 바꾼다. 순수 로직(플러그인·파이프라인·저장소)을 먼저 테스트로 굳히고 UI를 붙인다.

| 단계 | 범위 | 완료 조건 |
|------|------|----------|
| M1 | 스캐폴딩: `create-next-app` (TS, Tailwind, ESLint, App Router, `src/`), Vitest 설정, Vercel 연결 | `npm run build`, `npm test` 통과. 빈 페이지 배포 |
| M2 | `plugins/types.ts`, `helpers.ts`, 전체 플러그인 | §9 플러그인·헬퍼 테스트 통과 |
| M3 | `lib/markdown/pipeline.ts` | conformance·보안 테스트 통과 |
| M4 | `lib/storage/`, `lib/store/` | 저장소 테스트 통과 |
| M5 | 레이아웃: 메뉴바 + 컨텐츠, 리사이즈, 폴더 생성 | 수동 확인 + 리사이즈 너비 복원 |
| M6 | 에디터·프리뷰·툴바 연결 | 모든 버튼·단축키 동작, 실행 취소 1회로 복구 |
| M7 | 저장·대시보드·네비게이션, dirty 확인, 토스트 | PRD §7 인수 기준 |

## 11. 결정 기록

| # | 결정 | 요구사항과의 차이 | 이유 |
|---|------|------------------|------|
| D1 | 제목 단축키 `Mod-Alt-1`~`6` | 요구사항 §7.4는 `Mod-1`~`6` | `Cmd/Ctrl+1~9`는 브라우저 탭 전환이라 웹 페이지가 가로챌 수 없다 |
| D2 | `PluginGroup` 5종 | 요구사항은 3종 | 시안 툴바의 구분선 위치와 맞춘다 |
| D3 | 헬퍼를 토글·여러 줄 지원으로 확장 | 요구사항 §7.2 예시는 미지원 | FR-5.3 토글, 스펙 §2 "선택된 여러 줄" |
| D4 | 링크·이미지는 URL 자리 선택으로 시작, 다이얼로그는 후순위 | FR-5.4 다이얼로그 "필수" | 플러그인 순수성 유지. 다이얼로그를 넣을 때는 결과를 `insertInline` 입력으로 넘기는 래퍼를 컴포넌트에 둔다. **v1 범위 확정 필요** |
| D5 | `folders.parentId` 미생성 | 요구사항 §6에 있음 | 폴더 중첩이 비목표. 필요 시 스키마 v2 |
| D6 | 중복 제목은 저장 차단 | FR-3.4는 "경고 또는 `-1` 접미사" | 사용자가 모르는 이름 변경을 막는다 |
| D7 | 렌더 결과는 HTML 문자열 | 요구사항 §9는 `react-markdown`도 허용 | 테스트와 화면이 같은 파이프라인을 쓴다 |
| D8 | 시안과 anti-ai-slop 충돌 시 규칙 우선 | — | §8.3 |
