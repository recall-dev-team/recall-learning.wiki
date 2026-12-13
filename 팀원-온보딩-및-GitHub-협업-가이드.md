# 팀원 온보딩 및 GitHub 협업 가이드

> 처음이라면 [Quick Start](Quick-Start)부터 따라 하고, 막히거나 화면 사용법이 궁금할 때 이 문서를 찾아보세요.

이 문서는 GitHub 화면과 AI 도구를 쓰는 방법을 안내합니다. 규칙은 저장소 문서에 있고, 내용이 다르면 저장소 문서를 따릅니다.

| 저장소 문서 | 내용 |
| --- | --- |
| [README.md](https://github.com/recall-dev-team/recall-learning/blob/main/README.md) | 기술 스택, 역할별 담당, 로컬 실행 |
| [CONVENTIONS.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md) | 협업 규칙(브랜치·커밋·PR, 병합, 라벨, Priority), 코드 규칙 |
| [AGENTS.md](https://github.com/recall-dev-team/recall-learning/blob/main/AGENTS.md) | AI 도구가 따르는 지침 |
| [API_SPEC.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md) · [DOMAIN_RULES.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DOMAIN_RULES.md) · [ERD.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/ERD.md) | API 계약, 비즈니스 규칙, 엔티티 관계와 고유 제약 |

표기: 🙋 사람이 하는 일 · 🤖 AI가 하는 일 · ⚡ 자동으로 되는 일

## 목차

- [어디에서 무엇을 관리하나요](#어디에서-무엇을-관리하나요)
- [작업 흐름](#작업-흐름)
- [개발 환경 준비](#개발-환경-준비)
- [GitHub Projects](#github-projects)
- [Issue](#issue)
- [브랜치와 충돌 해결](#브랜치와-충돌-해결)
- [Pull Request와 코드 리뷰](#pull-request와-코드-리뷰)
- [CI 결과 보기](#ci-결과-보기)
- [AI 도구 사용법](#ai-도구-사용법)
- [문제 해결](#문제-해결)
- [첫날 체크리스트](#첫날-체크리스트)

---

## 어디에서 무엇을 관리하나요

| 공간 | 관리하는 것 | 공개 범위 |
| --- | --- | --- |
| Notion | 서비스 기획, 회의록, 일정 | 팀 내부 |
| [저장소](https://github.com/recall-dev-team/recall-learning) | 소스 코드, 명세(`docs/`), 협업 규칙, AI 지침 | 공개 |
| [Issues](https://github.com/recall-dev-team/recall-learning/issues) | 작업의 목적·범위·완료 조건, 논의와 결정 | 공개 |
| [Pull requests](https://github.com/recall-dev-team/recall-learning/pulls) | 코드 변경, 리뷰, 검증 결과 | 공개 |
| [Projects](https://github.com/orgs/recall-dev-team/projects/1) | 작업 상태, 담당자, 우선순위, 일정 | 팀 내부 |
| Wiki | 이 가이드 같은 사용법 안내 | 공개 |

역할별 담당 패키지와 GitHub 아이디는 [README의 담당](https://github.com/recall-dev-team/recall-learning/blob/main/README.md#담당)에 있습니다. 다른 담당자의 패키지는 고치지 않고, 필요한 기능은 그 도메인의 계약으로 요청합니다([도메인 간 계약](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#도메인-간-계약)).

> ⚠️ 저장소, Issue, PR, Wiki는 누구나 볼 수 있습니다. 비밀번호·토큰, 개인 연락처, Notion 원문, 회의에서 누가 무슨 말을 했는지는 적지 않습니다([민감정보](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#민감정보)).

---

## 작업 흐름

모든 작업은 **Issue → 브랜치 → PR → 리뷰 → Squash merge**를 거칩니다. `main`에 직접 Push할 수 없습니다. 규칙: [작업 흐름](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#작업-흐름), [병합](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#병합)

| 단계 | 🙋 사람 | 🤖 AI (요청받았을 때) | ⚡ 자동 |
| --- | --- | --- | --- |
| Issue 만들기 | 할 일과 완료 조건 요청, 등록된 범위 확인 | 중복 확인, 템플릿 형식으로 작성, Type·담당자·Priority 지정 후 **멈춤** | Project에 추가, Status=Backlog |
| 착수 | 범위를 확인하고 진행 요청 | Status를 In progress로, 브랜치 생성 | |
| 구현·테스트 | 설계 판단, 결과 검토 | 코드 작성, 테스트 실행 후 **커밋 전에 멈춤** | |
| 커밋·PR | 변경 내용 확인 후 진행 요청, "고민한 점" 확인, 체크리스트 체크, 리뷰어 지정 | 커밋·Push, PR 본문 작성, PR 카드를 In review로 | 영역 라벨, 작성자를 담당자로, 연결된 Issue를 In review로, CI 실행 |
| 리뷰 | 리뷰, 승인 | 근거 있는 리뷰 의견 (요청 시) | 새 Push 시 기존 승인 무효화 |
| 병합 | **Squash merge** | 하지 않음 | 조건 미충족 시 병합 차단 |
| 마무리 | Done 확인 | | Issue 종료(`Closes`일 때), Done 이동, 브랜치 삭제, `main` CI 실행 |

- `Closes #12`(완료 조건 모두 충족) 또는 `Refs #12`(일부)로 PR과 Issue를 잇습니다. `Refs`만 쓴 PR은 Issue를 In review로 옮기지 않으므로 직접 옮깁니다.
- Issue와 PR은 같은 Project에 각각 한 장의 카드로 등록됩니다.

---

## 개발 환경 준비

이미 해 둔 항목은 건너뜁니다. 로컬 실행 명령은 [README의 로컬 실행](https://github.com/recall-dev-team/recall-learning/blob/main/README.md#로컬-실행)을 따릅니다.

### Git과 GitHub

1. Git 설치: Windows `winget install --id Git.Git -e`, macOS `xcode-select --install`. Windows에서는 Git Bash를 쓰면 README의 명령을 그대로 쓸 수 있습니다.
2. [recall-dev-team](https://github.com/recall-dev-team) 초대를 수락합니다. [저장소](https://github.com/recall-dev-team/recall-learning)와 [Project](https://github.com/orgs/recall-dev-team/projects/1)가 열리면 됩니다.

### GitHub CLI (`gh`)

설치: Windows `winget install --id GitHub.cli -e`, macOS `brew install gh`

```bash
gh auth login                # GitHub.com → HTTPS → Login with a web browser
gh auth refresh -s project   # Projects를 읽고 쓰는 권한
gh auth status               # Token scopes에 'project'가 있으면 됨
gh project view 1 --owner recall-dev-team
```

- 인증은 각자 합니다. 토큰을 공유하지 않습니다.
- 웹에서는 Project가 보이는데 CLI에서 안 되면 `project` 권한이 빠진 것입니다. 권한이 있는데 Status를 바꾸지 못하면 Project 관리자에게 **Settings → Manage access** 확인을 요청합니다.
- Windows에서 설치 직후 `gh: command not found`가 나오면 터미널·IntelliJ·Claude Code를 모두 닫았다가 다시 엽니다. 그래도 안 되면 Git Bash에서 `export PATH="$PATH:/c/Program Files/GitHub CLI"`.

### 저장소와 커밋 이메일

```bash
gh repo clone recall-dev-team/recall-learning
cd recall-learning
git config user.email "숫자+아이디@users.noreply.github.com"
```

공개 저장소라 커밋에 개인 이메일이 남지 않게 noreply 주소를 씁니다. 주소는 GitHub **Settings → Emails**에서 **Keep my email addresses private**를 켜면 보입니다. 같은 화면의 **Block command line pushes that expose my email**도 켜 두면 실수를 막을 수 있습니다.

### JDK, IntelliJ, Docker

| 항목 | 방법 |
| --- | --- |
| JDK 21 | Temurin 21 등을 설치하거나 IntelliJ **Project Structure → SDK → Download JDK**. `java -version`이 21이면 됩니다 |
| IntelliJ | **File → Open**으로 저장소 폴더를 엽니다. **Settings → Build Tools → Gradle → Gradle JVM**을 21로, **Annotation Processors → Enable annotation processing**을 켭니다 |
| Docker Desktop | 로컬 MySQL과 테스트(Testcontainers)에 필요합니다. 테스트할 때도 켜 둡니다 |

Gradle은 설치하지 않습니다. `./gradlew`가 맞는 버전을 받습니다.

### 포트 충돌

| 증상 | 해결 |
| --- | --- |
| `Port 8080 was already in use` | `./gradlew bootRun --args='--server.port=18080'` |
| MySQL `3306` 충돌 | `.env`에서 `DB_PORT=3307`, `DB_URL=jdbc:mysql://localhost:3307/recall`로 바꾸고 MySQL을 다시 실행 |
| 누가 쓰는지 확인 | Windows `netstat -ano \| findstr :8080` → PID를 작업 관리자에서 확인 / macOS `lsof -i :8080` |

---

## GitHub Projects

[Recall Learning 보드](https://github.com/orgs/recall-dev-team/projects/1)는 Issue와 PR을 모아 보는 작업 보드입니다. 모든 View는 같은 카드를 다른 방식으로 보여 주므로, 한 View에서 Status를 바꾸면 다른 View에도 반영됩니다.

### 어떤 View를 보나요

| View | 보이는 것 | 이럴 때 |
| --- | --- | --- |
| My items | 나에게 배정된 Issue·PR | 오늘 할 일 확인 |
| Issues | Status별 Issue (P0가 위) | 다음에 할 작업 고르기, 막힌 작업 찾기 |
| Pull Requests | Status별 PR | 리뷰할 PR 찾기, 내 PR 상태 확인 |
| Priority board | 우선순위별 Issue·PR | P0가 다 끝나는지 점검 |
| Team items | 전체 목록과 날짜 | 일정 점검, 날짜 입력 |
| Roadmap | 시간 순서로 본 일정 | 일정이 겹치는지 확인 |

### Status

| Status | 뜻 | 바뀌는 때 |
| --- | --- | --- |
| Backlog | 등록만 됨 | Project에 추가될 때 ⚡ |
| Ready | 착수 가능 | 계획할 때 🙋, 닫힌 Issue를 다시 열 때 ⚡ |
| In progress | 작업 중 | 착수할 때 🙋/🤖 |
| In review | 리뷰 중 | Issue는 PR이 연결되면 ⚡, PR 카드는 PR을 만든 뒤 🙋/🤖 |
| Done | 완료 | Issue가 닫히거나 PR이 병합될 때 ⚡ |

> ⚠️ 닫힌 Issue를 다시 열면 몇 초 뒤 자동으로 Ready로 바뀝니다. 그 전에 In progress로 바꾸면 덮어써지니 잠시 기다렸다가 바꾸세요.

### Priority

P0/P1/P2 기준은 [라벨과 Projects](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#라벨과-projects)에 있습니다. Priority는 Issue에만 있고 PR에는 없습니다. AI가 Issue를 만들 때 지정하고 근거를 보고하며, 사람이 정한 값이 우선입니다. Priority를 고를 때 화면에 나오는 설명이 CONVENTIONS와 다르면 CONVENTIONS를 따릅니다.

Size, Estimate, Effort, Milestone 필드는 쓰지 않습니다.

---

## Issue

### Issue Type과 템플릿

| Type | 템플릿 | 쓸 때 |
| --- | --- | --- |
| Feature | ✨ 기능 | 새 API·기능 |
| Bug | 🐛 버그 | 기대와 다르게 동작 |
| Task | 🔧 작업 | 리팩터링, 설정, 문서, 테스트 |

- 템플릿 없이 빈 Issue는 만들 수 없습니다.
- 웹에서 템플릿으로 만들면 Type이 자동으로 지정됩니다. CLI로 만들면 지정되지 않으므로 직접 정하거나 AI에게 맡깁니다.
- 라벨은 PR에만 자동으로 붙습니다. Issue에는 필요할 때 `needs-discussion`, `blocked`만 붙입니다.

### 잘 쓴 Issue

- 제목: 접두사 없이 할 일. `답안 제출 API 구현` (O) / `[feat] 답안 제출` (X)
- 범위: 할 것과 하지 않을 것(다른 담당 영역, 후속 작업)
- 완료 조건: 확인할 수 있는 문장. `같은 문제를 채점 전에 다시 제출하면 400 응답` (O) / `잘 동작함` (X)

### 만든 뒤

1. 범위와 완료 조건이 요청과 맞는지 확인합니다.
2. 착수할 때 Status를 In progress로 바꿉니다(보드에서 카드를 끌거나 AI에게 요청).
3. 질문과 결정은 그 Issue의 댓글로 남깁니다. 메신저에서 정한 것도 결론은 Issue에 적습니다. 상대를 부를 때 `@아이디`.

---

## 브랜치와 충돌 해결

브랜치·커밋·PR 제목 형식은 [브랜치, 커밋, PR](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#브랜치-커밋-pr)에 있습니다. 새 작업은 최신 `main`에서 브랜치를 만들어 시작합니다. 공통 변경 PR은 병합 전에 최신 `main`을 반영합니다([병합](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#병합)).

충돌(Merge Conflict)이 났을 때:

1. `git fetch origin` → `git merge origin/main` (rebase와 강제 Push는 하지 않습니다)
2. 충돌 파일의 `<<<<<<<`~`>>>>>>>` 구간에서 남길 내용을 고릅니다. AI에게 "충돌 원인과 양쪽 변경 의도를 설명해줘"라고 먼저 요청하면 판단이 쉬워집니다.
3. 다른 담당자의 코드가 충돌하면 임의로 고르지 말고 그 담당자에게 묻습니다.
4. 테스트를 돌린 뒤 `git add` → `git commit` → Push

---

## Pull Request와 코드 리뷰

PR 작성 규칙은 [PR과 리뷰](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#pr과-리뷰)에 있습니다.

### PR 템플릿

| 항목 | 누가 | 쓰는 법 |
| --- | --- | --- |
| 관련 이슈 | 🤖 초안, 🙋 확인 | 완료 조건을 모두 충족하면 `Closes #42`, 일부면 `Refs #42` |
| 변경 사항 | 🤖 초안, 🙋 확인 | 실제 diff에 있는 것만 |
| 왜 이렇게 했나요 / 고민한 점 | 🤖 초안, 🙋 반드시 읽고 수정 | 고려한 선택지와 이유. AI의 제안과 사람의 결정을 구분 |
| 테스트 방법 및 실행 결과 | 🤖 초안, 🙋 확인 | 실행한 명령과 결과. 안 한 것은 이유와 함께 |
| 리뷰어에게 | 🙋 (선택) | 특히 봐 줬으면 하는 곳 |
| 체크리스트 | 🙋만 | AI는 체크하지 않음 |

### Draft PR

아직 리뷰받을 단계가 아니면 **Create draft pull request**(초록 버튼 옆 ▼)로 엽니다. Draft에서도 CI와 라벨·담당자 지정이 실행됩니다. 준비되면 **Ready for review**를 누릅니다.

부분 구현 PR은 병합 전에 PR 오른쪽 **Development**에 Issue가 연결돼 있지 않은지 확인합니다. 연결돼 있으면 병합 때 Issue가 닫힙니다.

### 리뷰어 지정과 리뷰 요청 찾기

- 리뷰어는 자동으로 지정되지 않습니다. PR 오른쪽 **Reviewers** 옆 ⚙️를 눌러 직접 지정합니다. 다른 담당자의 계약을 쓰는 PR이면 그 담당자를 넣습니다.
- 나에게 온 리뷰 요청: GitHub 오른쪽 위 **Pull requests → Review requests**, 또는 PR 목록에서 `is:open review-requested:@me`

### PR 화면의 탭

| 탭 | 보는 것 |
| --- | --- |
| Conversation | 본문, 댓글, 리뷰 요약, 아래쪽에 CI 결과와 병합 버튼 |
| Commits | 커밋 목록 |
| Checks | CI와 PR 자동화 실행 로그 |
| Files changed | 바뀐 코드, 줄별 댓글과 리뷰 제출 |

### 리뷰하는 법

1. **Files changed**에서 줄 번호 옆 `+` 버튼을 눌러 줄별 댓글을 씁니다. 여러 줄은 줄 번호를 끌어 선택합니다.
2. 고칠 코드를 제안하려면 댓글 입력창의 **±(Add a suggestion)** 버튼을 누릅니다. 작성자는 **Commit suggestion**으로 바로 반영할 수 있습니다.
3. 다 쓰면 오른쪽 위 **Submit review**(또는 **Review changes**)를 누르고 하나를 고릅니다.

| 선택 | 뜻 |
| --- | --- |
| Comment | 의견만 남김 |
| Approve | 병합해도 됨 (작성자 본인 승인은 인정되지 않음) |
| Request changes | 고쳐야 병합 가능 |

- 리뷰는 한국어로 씁니다. 코드, 경로, 명령, 오류 메시지는 원문 그대로 둡니다.
- 리뷰봇(Codex)이 의견을 달 때도 있습니다. 필요한 승인 1명은 팀원이 합니다.

### 내 PR에 리뷰가 달리면

1. Conversation 탭에서 리뷰를 읽고 반영 여부를 정합니다.
2. 수정해서 Push하면 기존 승인이 무효가 되므로 다시 승인을 받습니다.
3. 대화마다 어떻게 반영했는지 답글을 달고 **Resolve conversation**을 누릅니다. 해결되지 않은 대화가 있으면 병합할 수 없습니다.
4. 리뷰어 이름 옆 🔄(**Re-request review**)로 다시 요청합니다.

### 병합

- 승인 1명, CI `빌드와 테스트` 통과, 모든 대화 해결, 충돌 없음이 갖춰지면 **Squash and merge** 버튼이 열립니다. 커밋 제목은 PR 제목 그대로 둡니다.
- 병합은 사람이 합니다. 병합하면 작업 브랜치가 자동으로 삭제됩니다.
- Organization 관리자에게 보이는 우회 병합은 긴급할 때만 씁니다.

---

## CI 결과 보기

PR Conversation 탭 아래 체크 목록에서 `빌드와 테스트` 옆 **Details**를 누릅니다.

- 실패하면 빨간 ✕ 단계를 펼쳐 로그를 봅니다.
- 테스트 실패면 실행 화면 아래 **Artifacts**의 `test-reports`를 받아 `index.html`을 엽니다.
- 같은 브랜치에 새로 Push하면 이전 실행은 취소(cancelled)됩니다. `main`에 연달아 병합할 때도 앞의 실행이 취소로 보일 수 있습니다.
- `main`의 CI가 실패하면 다른 PR보다 고치는 것이 먼저입니다([병합](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#병합)).

---

## AI 도구 사용법

- Claude Code, Codex 등은 저장소 루트에서 실행합니다. 그래야 `AGENTS.md`(Claude Code는 이를 불러오는 `CLAUDE.md`)를 읽습니다.
- Claude Code는 `.claude/settings.json`이 커밋과 PR의 AI 공동 작성자 표시를 끕니다. 다른 도구는 직접 확인합니다.
- 개인 설정은 `CLAUDE.local.md`, `.claude/settings.local.json`에 둡니다. Git이 무시합니다.

### AI가 멈추는 곳

AI는 요청받은 작업을 하다가 두 번 멈추고 확인을 받습니다([진행 방식](https://github.com/recall-dev-team/recall-learning/blob/main/AGENTS.md#진행-방식)).

1. Issue를 만든 뒤: 링크와 Priority 근거를 보고합니다. 범위를 확인하고 "진행해줘"라고 하면 구현을 시작합니다.
2. 구현한 뒤, 커밋 전: 변경 내용과 테스트 결과를 보고합니다. 확인하고 "커밋하고 PR 만들어줘"라고 하면 이어서 합니다.

"PR까지 한 번에 해줘"라고 요청하면 멈추지 않습니다. AI는 PR을 승인하거나 병합하지 않습니다. AI가 쓴 코드와 PR 설명도 내가 설명할 수 있어야 합니다.

### 바로 쓰는 프롬프트

`#번호`는 바꿔서 쓰세요.

**오늘 할 일**
```
오늘 내가 할 작업을 정리해줘. 나에게 배정된 열린 Issue와 PR, 나에게 온 리뷰 요청, 내 PR의 CI 상태를 Priority 순으로 보여줘.
```

**새 Issue**
```
<할 일> Issue를 만들어줘. 담당은 나. 완료 조건: <조건들>. 범위가 애매한 부분만 질문해.
```

**착수**
```
이슈 #42 작업을 진행해줘. 명세와 완료 조건을 먼저 확인하고, 구현과 테스트가 끝나면 커밋 전에 보고해줘.
```

**관련 작업 확인**
```
learning 도메인과 관련된 다른 팀원의 열린 Issue와 PR을 찾아서, 내가 쓰는 계약에 영향이 있는지 알려줘.
```

**나에게 온 리뷰 요청**
```
나에게 리뷰 요청된 열린 PR 목록과 각 PR의 변경 요약, CI 상태를 보여줘.
```

**코드 리뷰**
```
PR #50을 리뷰해줘. Issue 완료 조건, API_SPEC, DOMAIN_RULES, CONVENTIONS의 코드 규칙 기준으로 근거(파일·줄)가 있는 문제만 골라줘. 댓글은 내가 확인한 것만 남겨줘.
```

**내 PR의 리뷰 의견**
```
내 PR #50에 달린 리뷰 의견을 정리하고, 의견마다 반영 여부와 이유를 제안해줘.
```

**리뷰 반영**
```
PR #50의 리뷰 의견 1, 3번을 반영하고 테스트한 뒤 Push해줘. 대화마다 어떻게 반영했는지 답글을 달아줘.
```

**버그 수정**
```
<현상>이 발생해. 재현 방법: <절차>. 원인을 찾고 버그 Issue를 만든 뒤, 재현 테스트를 먼저 추가하고 고쳐줘.
```

**회의 결정을 문서에 반영**
```
회의에서 <결정 내용>으로 정했어. 관련 docs 문서를 찾아 반영하는 Issue와 PR을 만들어줘. 결정 결과만 쓰고 회의 원문은 넣지 마.
```

**팀 진행 상황**
```
팀 전체 진행 상황을 정리해줘. Project의 Status별 개수, P0 중 끝나지 않은 것, 리뷰 대기 PR, main CI 상태를 보여줘.
```

AI에게 문제를 맡길 때는 하려던 일, 오류 메시지 원문(토큰·비밀번호는 `***`로 가림), 기대한 결과, 관련 Issue·PR 번호, OS와 터미널(Git Bash/PowerShell)을 함께 줍니다.

---

## 문제 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `gh: command not found` | PATH가 반영되지 않음 | 터미널·IDE 재시작, Git Bash는 `export PATH="$PATH:/c/Program Files/GitHub CLI"` |
| `gh` 인증 오류, `HTTP 401` | 로그인 만료, 다른 계정 | `gh auth status` → `gh auth login` |
| Project 조회·수정 실패, `INSUFFICIENT_SCOPES` | 토큰에 `project` 권한 없음 | `gh auth refresh -s project` |
| 권한은 있는데 Status 변경 실패 | Project 접근 권한 부족 | 관리자에게 **Manage access** 확인 요청 |
| Issue·PR이 Project에 없음 | 자동 등록이 안 됨 | Project에서 **+ Add item**으로 추가 |
| PR 라벨·담당자가 안 붙음 | Fork·Bot PR, 또는 Actions 실패 | Checks의 `PR automation` 로그 확인 후 직접 지정 |
| 앱이 시작하다 꺼지고 `JWT_SECRET`, `WeakKeyException`이 보임 | `.env`의 `JWT_SECRET`이 없거나 32바이트보다 짧음 | `openssl rand -base64 48` 값을 넣고 다시 실행 |
| 앱이 `DB_URL` 등을 못 찾음 | `.env` 없음, 프로필이 `local`이 아님, 작업 디렉터리가 다름 | `.env` 확인, IntelliJ Active profiles `local`, Working directory는 프로젝트 루트 |
| `docker compose up` 실패 | Docker Desktop 꺼짐, `.env` 값 누락 | Docker 실행, `.env`의 DB 값 확인 |
| 테스트가 Docker 오류로 실패 | Testcontainers가 Docker를 못 찾음 | Docker Desktop 실행 후 다시 시도 |
| Flyway 체크섬 오류 | 로컬 DB에 적용된 마이그레이션이 바뀜 | `docker compose down -v`로 DB를 새로 만듦 |
| CI 실패 | 컴파일·테스트 실패 | Details 로그 → 로컬에서 `./gradlew build`로 재현 → 고쳐서 Push |
| 병합 버튼이 비활성 | 승인 없음, CI 실패·진행 중, 대화 미해결, 충돌 | Conversation 아래 체크 목록의 빨간 항목 확인 |
| 다른 담당자의 코드를 고쳐야 할 것 같음 | | 고치지 말고 그 담당자의 Issue에 댓글을 남기거나 새 Issue 제안 |
| 비밀값·개인정보를 커밋함 | | 바로 팀에 알리고 그 값을 폐기(교체)합니다. 커밋 삭제만으로는 부족합니다 |

---

## 첫날 체크리스트

**환경**

- [ ] [recall-dev-team](https://github.com/recall-dev-team) 초대 수락, 저장소와 Project가 열림
- [ ] `gh auth status`에 `project` 권한이 있고 `gh project view 1 --owner recall-dev-team` 성공
- [ ] `git config user.email`이 noreply 주소
- [ ] `java -version` 21, `docker info` 정상
- [ ] [README의 로컬 실행](https://github.com/recall-dev-team/recall-learning/blob/main/README.md#로컬-실행)대로 MySQL 실행, `./gradlew bootRun`, `./gradlew build` 성공

**흐름**

- [ ] Project의 My items, Issues, Pull Requests View를 열어 봄
- [ ] Issue 템플릿 3종의 차이, `Closes`와 `Refs`의 차이를 앎
- [ ] PR에서 내가 직접 확인할 항목("고민한 점", 체크리스트)을 앎
- [ ] AI가 Issue 등록 뒤와 커밋 전에 멈춘다는 것을 앎
- [ ] 내 담당 패키지([README](https://github.com/recall-dev-team/recall-learning/blob/main/README.md#담당)), 담당 API([API_SPEC.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md)), 제공·사용하는 계약([CONVENTIONS.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#도메인-간-계약))을 확인함
