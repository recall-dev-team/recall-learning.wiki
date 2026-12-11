# 팀원 온보딩 및 GitHub 협업 가이드

> 기준일 2026-12-11 · 기준 커밋 `main` 6fe69db
> 처음이라면 [Quick Start](Quick-Start)부터 따라 하고, 막히거나 이유가 궁금할 때 이 문서를 찾아보세요.

이 문서는 **설명서**입니다. 규칙의 정본은 저장소 문서이고, 이 문서는 규칙을 다시 적지 않고 링크합니다. 규칙이 서로 다르면 저장소 문서를 따릅니다. 자주 바뀌는 내용(진행 상황, 미결정 목록, 테스트 구성)은 여기에 적지 않고 저장소 문서와 Projects로 링크합니다.

| 정본 문서 | 내용 |
| --- | --- |
| [CONVENTIONS.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md) | 작업 흐름, 브랜치·커밋·PR 규칙, 라벨, 병합 정책, Projects |
| [AGENTS.md](https://github.com/recall-dev-team/recall-learning/blob/main/AGENTS.md) | AI 도구가 따르는 공통 지침 (사람도 읽어 두기) |
| [DEVELOPMENT_SETUP.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md) | 기술 스택, 환경 변수, 실행 방법, CI |
| [API_SPEC.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md) · [ARCHITECTURE.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/ARCHITECTURE.md) · [CODE_CONVENTIONS.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CODE_CONVENTIONS.md) · [ERD.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/ERD.md) | 개발 명세 |

**상태 표기** (이 문서 전체에서 같은 뜻)

| 표기 | 뜻 |
| --- | --- |
| ✅ 검증됨 | 실제 Issue·PR·실행 기록으로 동작을 확인함 |
| ⚙️ 설정됨 | 설정은 조회했지만 실제 동작은 아직 확인하지 못함 |
| ❓ 미확인 | API로 조회할 수 없어 화면에서 확인해야 함 |
| ❌ 없음 | 설정되어 있지 않음 |
| 🔜 후속 작업 | 다른 팀원의 작업이나 팀 결정이 끝나야 함 |
| 🙋 사람 / 🤖 AI / ⚡ 자동 | 그 일을 누가 하는지 |

**언제 읽나요**

| 구분 | 읽을 곳 |
| --- | --- |
| 최초 한 번 | [03 개인별 개발 환경](#03-개인별-개발-환경-초기-설정), [04 로컬 실행](#04-로컬-애플리케이션-실행-방법), [13 첫날 체크리스트](#13-팀원-첫날-체크리스트) |
| 매일 | [05 Projects View](#05-github-projects-상세-사용법)의 "언제 어떤 View", [10 AI 프롬프트](#10-3-바로-쓰는-프롬프트) 1·6·8·12 |
| 작업할 때마다 | [02 협업 흐름](#02-전체-개발-협업-흐름), [06 Issue](#06-issue-사용법), [07 Branch](#07-branch-commit-push), [08 PR](#08-pull-request-및-코드-리뷰) |
| 문제가 생겼을 때 | [12 문제 해결](#12-문제-해결-및-주의-사항) |

## 목차

1. [프로젝트 및 협업 환경 소개](#01-프로젝트-및-협업-환경-소개)
2. [전체 개발 협업 흐름](#02-전체-개발-협업-흐름)
3. [개인별 개발 환경 초기 설정](#03-개인별-개발-환경-초기-설정)
4. [로컬 애플리케이션 실행 방법](#04-로컬-애플리케이션-실행-방법)
5. [GitHub Projects 상세 사용법](#05-github-projects-상세-사용법)
6. [Issue 사용법](#06-issue-사용법)
7. [Branch, Commit, Push](#07-branch-commit-push)
8. [Pull Request 및 코드 리뷰](#08-pull-request-및-코드-리뷰)
9. [GitHub 자동화 및 CI](#09-github-자동화-및-ci)
10. [AI 개발 도구 사용법](#10-ai-개발-도구-사용법)
11. [실제 개발 업무 예시](#11-실제-개발-업무-예시)
12. [문제 해결 및 주의 사항](#12-문제-해결-및-주의-사항)
13. [팀원 첫날 체크리스트](#13-팀원-첫날-체크리스트)
14. [부록: 아직 정해지지 않은 것](#부록-아직-정해지지-않은-것)

---

## 01. 프로젝트 및 협업 환경 소개

### 서비스와 일정

| 항목 | 내용 |
| --- | --- |
| 서비스 | 복습과 스터디 모임을 연결하는 인출 학습 서비스 |
| 개발 기간 | 2026.12.09 ~ 2026.12.17 (개발 착수 12/11) |
| 팀 | 백엔드 개발자 3명 |
| 목표 | API 명세의 P0 API를 구현하고 테스트로 검증 ([API_SPEC.md §1](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md#1-전체-목록)) |

### 역할과 담당 도메인

역할은 A·B·C로 부릅니다. 누가 어느 역할인지는 Notion "팀원 및 역할 분담"에 있습니다.

| 역할 | 패키지 | 소유 데이터 |
| --- | --- | --- |
| A. 회원 및 문제집 | `user`, `problemset`, `global`의 공통 예외·`SecurityConfig`·JWT 필터 | 회원, 인증·인가, 문제집과 문제 |
| B. 개인 학습 및 복습 | `learning` | 풀이 기록, 채점, 복습 상태 |
| C. 스터디 및 모임 | `study`, `meeting`, Flyway 마이그레이션, `global`의 `BaseEntity`·`JpaAuditingConfig` | 스터디·구성원, 모임, 학습 범위, 안건·토론 결과 |

다른 역할의 패키지는 고치지 않습니다. 필요한 기능은 상대 도메인의 **계약**(application 계층의 `*Reader`·`*Writer`)으로 요청합니다 ([ARCHITECTURE.md §6](https://github.com/recall-dev-team/recall-learning/blob/main/docs/ARCHITECTURE.md#6-의존-방향과-도메인-간-계약)).

### 기술 스택

Java 21 · Spring Boot 4.1.2 · Gradle 9.9.3 (Kotlin DSL) · Spring Data JPA · MySQL 8.4 · Flyway · Spring Security (OAuth 2.0 + JWT) · JUnit · Testcontainers · GitHub Actions. 프론트엔드는 React(아직 코드 없음). 상세: [DEVELOPMENT_SETUP.md §1](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#1-기술-스택)

### 어디에서 무엇을 관리하나요

같은 정보를 두 곳에 적지 않습니다. 아래 표의 위치가 그 정보의 정본입니다.

| 공간 | 관리하는 것 | 공개 범위 | 링크 |
| --- | --- | --- | --- |
| Notion | 서비스 기획, 회의록, 의사결정, 팀원과 역할, 일정 | 팀 내부 | (Notion 공유 페이지) |
| GitHub Repository | 확정된 개발 명세(`docs/`), 소스 코드, 협업 규칙, AI 지침 | **공개** | [recall-learning](https://github.com/recall-dev-team/recall-learning) |
| GitHub Wiki | 이 온보딩 가이드처럼 설명·안내 문서 | 공개 | [Wiki](https://github.com/recall-dev-team/recall-learning/wiki) |
| Issues | 작업 단위: 목적, 범위, 완료 조건, 논의 댓글 | 공개 | [Issues](https://github.com/recall-dev-team/recall-learning/issues) |
| Projects | 작업 상태, 담당자, 우선순위, 일정 | 팀 내부 (비공개 Project) | [Recall Learning #1](https://github.com/orgs/recall-dev-team/projects/1) |
| Pull Requests | 코드 변경, 리뷰, 검증 결과 | 공개 | [Pull requests](https://github.com/recall-dev-team/recall-learning/pulls) |
| Actions | CI(빌드·테스트)와 PR 자동화 실행 기록 | 공개 | [Actions](https://github.com/recall-dev-team/recall-learning/actions) |

> ⚠️ 저장소, Issue, PR, Wiki는 **누구나 볼 수 있습니다.** Notion 원문, 회의록 원문, 회의에서 누가 무슨 말을 했는지, 개인 연락처, 비밀번호·토큰은 적지 않습니다. 회의에서 정한 내용은 무엇을 정했는지, 기술적인 이유, 결정한 역할(A/B/C)만 요약해 Issue·PR에 적을 수 있습니다 ([CONVENTIONS.md §7](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#7-민감정보)).

---

## 02. 전체 개발 협업 흐름

모든 코드 변경은 **Issue → 브랜치 → PR → 리뷰 → Squash merge**를 거칩니다. `main`에 직접 Push할 수 없습니다(Ruleset이 막음, 실제 적용 확인).

```mermaid
flowchart TD
    A[팀 요구사항 · 공식 명세<br/>Notion, docs/] --> B[Issue 생성<br/>🙋 요청 · 🤖 작성]
    B --> C[Projects 자동 등록<br/>⚡ Status=Backlog]
    C --> D[작업 계획<br/>🙋 Priority·담당 확인, Ready]
    D --> E[개발 착수<br/>🙋/🤖 Status=In progress]
    E --> F[작업 브랜치 생성<br/>feat/12-...]
    F --> G[구현 · 테스트<br/>🤖 구현 · 🙋 검토]
    G --> H[Commit · Push]
    H --> I[PR 생성<br/>🤖 본문 · ⚡ 라벨 · 담당자]
    I --> J{CI · 팀원 리뷰}
    J -- 실패 또는 수정 요청 --> K[리뷰 의견 반영<br/>🤖 수정 · 🙋 판단]
    K --> H
    J -- CI 통과 + 승인 1명 --> L[Squash merge<br/>🙋 사람만]
    L --> M[⚡ Issue 종료 · Done<br/>⚡ 브랜치 삭제]
```

### 단계별로 누가 무엇을 하나요

| 단계 | 🙋 사람 | 🤖 AI (요청받았을 때) | ⚡ GitHub 자동 |
| --- | --- | --- | --- |
| 1. 요구사항 확인 | 명세·회의 결정 확인, 할 일 결정 | 명세에서 관련 API·규칙 찾기 | |
| 2. Issue 생성 | 할 일과 완료 조건 요청, 결과 확인 | 중복 확인, 템플릿 형식 작성, Issue Type·담당자·Priority 지정 후 조회로 확인 | |
| 3. Projects 등록 | Priority·일정 확인, 필요하면 Ready로 | | Issue를 Project에 추가하고 Status=Backlog ✅ |
| 4. 개발 착수 | 착수 결정 | Status를 In progress로 | |
| 5. 브랜치 | | `<type>/<이슈번호>-<설명>` 브랜치 생성 | |
| 6. 구현·테스트 | 설계 판단, 결과 검토, 책임 | 코드 작성, 테스트 실행, 결과 기록 | |
| 7. Commit·Push | | 규칙에 맞게 커밋, 작업 브랜치에 Push | |
| 8. PR 생성 | "고민한 점" 확인·수정, 체크리스트 체크, 리뷰어 지정 | 템플릿 작성, `Closes`/`Refs` 판단, PR 카드를 In review로 | 영역 라벨 ✅, 작성자를 담당자로 ✅, PR을 Project에 추가 ✅, 연결된 Issue를 In review로 ✅ |
| 9. CI·리뷰 | 리뷰·승인 | 독립 코드 리뷰와 근거 있는 댓글 (요청 시) | Backend CI 실행 ✅ |
| 10. 리뷰 반영 | 반영 여부 판단 | 수정, 재검증, Push, 답글 | 새 Push 시 기존 승인 무효화 ⚙️ |
| 11. 병합 | **승인과 Squash merge** | 하지 않음 | 조건(승인·CI·대화 해결) 미충족 시 병합 차단 ✅ |
| 12. 마무리 | Done 확인 | | Issue 종료 ✅, Issue·PR Done ✅, 브랜치 삭제 ✅, main CI 실행 ✅ |

### Issue, PR, Projects는 어떻게 이어지나요

- **Issue ↔ PR**: PR 본문의 `Closes #12`(완료) 또는 `Refs #12`(부분 구현)로 연결합니다. `Closes`로 연결된 PR이 병합되면 Issue가 자동으로 닫힙니다 ✅.
- **Issue·PR ↔ Projects**: 둘 다 같은 Project에 **각각 한 장의 카드**로 등록됩니다. View가 `is:issue`, `is:pr`로 나눠 보여 줍니다.
- **PR ↔ Issue 상태**: PR이 Issue에 연결되면 Issue 카드가 자동으로 In review로 갑니다 ✅. PR 카드 자체는 Backlog로 들어오므로 In review로 옮겨 줍니다(AI가 PR 생성 후 처리).
- Issue의 **Development** 영역에 연결된 PR이 보이고, Project의 **Linked pull requests** 필드에도 같은 정보가 나옵니다.

---

## 03. 개인별 개발 환경 초기 설정

이미 설치·설정한 항목은 건너뜁니다. 각 단계 끝의 "확인" 명령이 통과하면 다음으로 넘어가세요.

> **알아 둘 것**
> - GitHub CLI 인증과 Project 쓰기 권한은 **각자** 설정합니다. 다른 사람의 토큰·인증 정보를 공유하지 않습니다.
> - Organization 멤버인 것과 CLI 토큰의 권한(scope)은 **별개**입니다. 웹에서 보이는데 CLI에서 안 되면 scope 문제입니다.
> - 로컬 LLM과 AI 도구는 팀원끼리 통일하지 않습니다. 각자 편한 도구를 쓰되 [AGENTS.md](https://github.com/recall-dev-team/recall-learning/blob/main/AGENTS.md)를 따릅니다.
> - 공개 저장소이므로 커밋에 개인 이메일이 남지 않게 noreply 이메일을 씁니다 (3-4).

### 3-1. Git

| OS | 설치 | 확인 |
| --- | --- | --- |
| Windows | `winget install --id Git.Git -e` 또는 [git-scm.com](https://git-scm.com) | `git --version` |
| macOS | `xcode-select --install` 또는 `brew install git` | `git --version` |

Windows에서는 설치 후 **Git Bash**를 쓰면 문서의 명령(`./gradlew`, `cp`)을 그대로 쓸 수 있습니다.

### 3-2. GitHub 계정과 Organization

1. GitHub에 로그인하고 [recall-dev-team](https://github.com/recall-dev-team) 초대를 수락합니다 (메일 또는 Organization 페이지 상단 배너).
2. 확인: [저장소](https://github.com/recall-dev-team/recall-learning)와 [Project](https://github.com/orgs/recall-dev-team/projects/1)가 열리면 됩니다. Project는 비공개라 멤버만 보입니다.

### 3-3. GitHub CLI (`gh`)

| OS | 설치 |
| --- | --- |
| Windows | `winget install --id GitHub.cli -e` |
| macOS | `brew install gh` |

```bash
gh auth login                # GitHub.com → HTTPS → Login with a web browser
gh auth refresh -s project   # Projects를 읽고 쓰는 권한 추가 (필수)
gh auth status               # 확인
```

`gh auth status` 결과에 다음이 보여야 합니다.

```
✓ Logged in to github.com account <내 계정>
- Token scopes: 'gist', 'project', 'read:org', 'repo'
```

`project`가 없으면 Projects 조회·수정(Status 변경 등)이 실패합니다. 그 이상의 권한(`admin:org` 등)은 추가하지 않습니다.

**Project 권한 확인**

```bash
gh project view 1 --owner recall-dev-team                  # 읽기: 제목과 필드가 나오면 OK
gh project item-list 1 --owner recall-dev-team --limit 5
```

쓰기 권한은 **CLI scope(`project`)** 와 **Project 자체의 접근 권한** 두 가지가 모두 있어야 합니다. Project 접근 권한은 Project 화면 오른쪽 위 **⋯ → Settings → Manage access**에서 관리자가 정합니다. 현재 팀원별 Project 역할은 API로 조회하지 못했습니다 ❓. 첫 Status 변경이 실패하면 관리자에게 Manage access 확인을 요청하세요.

**PATH 문제 (Windows)**: 설치 직후 `gh: command not found`가 나오면

1. 터미널·IntelliJ·Claude Code를 **완전히 종료했다가** 다시 엽니다 (설치가 PATH를 바꾸지만 이미 열린 프로그램은 모름).
2. 그래도 안 되면 Git Bash에서 임시로:
   ```bash
   export PATH="$PATH:/c/Program Files/GitHub CLI"
   ```
3. 설치 위치 확인: PowerShell에서 `Get-Command gh`, 또는 `C:\Program Files\GitHub CLI\gh.exe`가 있는지 확인.

### 3-4. 저장소 Clone과 Git 사용자 정보

```bash
gh repo clone recall-dev-team/recall-learning
cd recall-learning
```

커밋 작성자에 개인 이메일이 남지 않도록 **noreply 이메일**을 씁니다.

1. GitHub → 오른쪽 위 프로필 → **Settings → Emails**
2. **Keep my email addresses private**를 켭니다. 아래에 `숫자+아이디@users.noreply.github.com` 형식의 주소가 보입니다.
3. (권장) 같은 화면의 **Block command line pushes that expose my email**도 켭니다.
4. 저장소에서 설정합니다:
   ```bash
   git config user.name "GitHub 아이디 또는 이름"
   git config user.email "숫자+아이디@users.noreply.github.com"
   git config user.email   # 확인
   ```
   모든 저장소에 쓰려면 `--global`을 붙입니다.

### 3-5. Java 21과 IntelliJ IDEA

| 항목 | 방법 | 확인 |
| --- | --- | --- |
| JDK 21 | Temurin 21 등 설치, 또는 IntelliJ의 **Project Structure → SDK → Download JDK** | `java -version`이 21 |
| 프로젝트 열기 | IntelliJ **File → Open** → 저장소 폴더(`build.gradle.kts`가 있는 곳) | 오른쪽 Gradle 창에 `recall-learning` |
| Gradle JVM | **Settings → Build, Execution, Deployment → Build Tools → Gradle → Gradle JVM**을 21로 | Gradle 동기화 성공 |
| Lombok | **Settings → Plugins**에서 Lombok 확인, **Build → Compiler → Annotation Processors → Enable annotation processing** 켜기 | |

Gradle은 따로 설치하지 않습니다. 저장소의 `./gradlew`(Wrapper)가 9.9.3을 내려받습니다.

### 3-6. Docker

| OS | 설치 | 확인 |
| --- | --- | --- |
| Windows | Docker Desktop (WSL 2 사용) | `docker info`가 오류 없이 나옴 |
| macOS | Docker Desktop (Apple Silicon·Intel 맞는 버전) | `docker info` |

Docker는 로컬 MySQL과 **테스트(Testcontainers)** 둘 다에 필요합니다. 테스트를 돌릴 때도 Docker Desktop이 켜져 있어야 합니다.

### 3-7. AI 도구 실행 위치

- Claude Code, Codex 등은 **저장소 루트**(`recall-learning/`)에서 실행합니다. 그래야 `AGENTS.md`(공통 지침)와 `CLAUDE.md`(Claude Code용, AGENTS.md를 불러옴)를 읽습니다.
- Claude Code는 저장소의 `.claude/settings.json`이 커밋 메시지의 AI 공동 작성자 표시·홍보 문구·세션 링크를 자동으로 끕니다. 다른 도구는 이 설정이 없으므로 같은 규칙을 직접 지킵니다 ([AGENTS.md §4](https://github.com/recall-dev-team/recall-learning/blob/main/AGENTS.md#브랜치와-커밋)).
- 개인 설정은 `CLAUDE.local.md`, `.claude/settings.local.json`에 두며 Git이 무시합니다(`.gitignore`).

---

## 04. 로컬 애플리케이션 실행 방법

정본: [DEVELOPMENT_SETUP.md §5~§6](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#6-실행-방법). 아래 명령은 **Windows 11 + Git Bash + Docker Desktop**에서 실제로 실행해 확인했습니다(2026-12-10). macOS·Linux는 같은 명령이지만 아직 실행해 보지 않았습니다 ❓.

| 버전 | 값 |
| --- | --- |
| Java | 21 (Gradle toolchain) |
| Spring Boot | 4.1.2 |
| Gradle | 9.9.3 (Wrapper) |
| MySQL | 8.4 (Docker 이미지 `mysql:8.4`) |

### 4-1. 환경 변수 (최초 한 번)

```bash
cp .env.example .env            # PowerShell: Copy-Item .env.example .env
```

`.env`를 열어 값이 빈 항목 중 아래 네 개를 채웁니다. 값은 각자 정하며 공유·커밋하지 않습니다(`.env`는 Git이 무시).

| 변수 | 채울 값 |
| --- | --- |
| `DB_USERNAME` | 로컬 DB 사용자 이름 (`root` 제외, 예: `recall`) |
| `DB_PASSWORD` | 로컬 DB 비밀번호 |
| `MYSQL_ROOT_PASSWORD` | 로컬 MySQL root 비밀번호 |
| `JWT_SECRET` | JWT 서명 키. **32바이트 이상**의 임의 문자열. Git Bash에서 `openssl rand -base64 48`을 실행해 나온 값을 넣음 |

- `JWT_SECRET`이 없거나 짧으면 **애플리케이션이 뜨지 않습니다.** 예전에 만든 `.env`를 쓰고 있다면 이 값을 추가하세요.
- `GOOGLE_*`, `NAVER_*`, `KAKAO_*`는 소셜 로그인이 구현될 때까지 비워 둡니다 🔜. 변수별 설명과 지금 읽는 곳: [DEVELOPMENT_SETUP.md §5](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#5-환경-변수)

### 4-2. MySQL 실행과 확인

```bash
docker compose up -d --wait     # healthy가 될 때까지 기다림
docker compose ps               # STATUS에 (healthy)
```

기대 결과: `recall-learning-mysql-1 ... Up ... (healthy)`

### 4-3. Spring Boot 실행

```bash
./gradlew bootRun               # Windows PowerShell: .\gradlew bootRun
```

정상이면 로그에 다음이 나옵니다.

```
The following 1 profile is active: "local"
Successfully validated ... migration(s)
Tomcat started on port 8080
```

**기대 응답**: 로그인이 필요한 주소를 토큰 없이 부르면 `401`과 `{ code, message, details }` 형식의 오류 응답이 옵니다. 정상입니다.

```bash
curl -i http://localhost:8080/   # HTTP/1.1 401
```

- 테이블은 앱이 시작할 때 Flyway가 `src/main/resources/db/migration/`의 파일로 만듭니다. 마이그레이션을 추가할 때의 파일 이름 규칙: [DEVELOPMENT_SETUP.md §6.5](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#65-flyway-마이그레이션)
- **IntelliJ에서 실행**: `RecallLearningApplication` 실행 구성 → **Modify options → Active profiles**에 `local`, **Working directory**는 저장소 루트(그래야 `.env`를 읽음). ❓ IntelliJ 실행은 아직 직접 확인하지 않음.
- MySQL 없이 띄우기: `./gradlew bootTestRun` (Testcontainers의 임시 MySQL, 종료하면 데이터 사라짐) ❓ 아직 실행해 보지 않음.

### 4-4. 빌드와 테스트

```bash
./gradlew build                 # 컴파일 + 테스트 + jar
./gradlew test                  # 테스트만
```

- 테스트는 Testcontainers가 `mysql:8.4` 컨테이너를 직접 띄웁니다. **Docker만 켜져 있으면** 되고 4-2의 MySQL은 필요 없습니다. 첫 실행은 이미지를 받느라 1분 정도 걸립니다.
- 성공하면 마지막에 `BUILD SUCCESSFUL`이 나옵니다. 테스트 파일 목록: [DEVELOPMENT_SETUP.md §4](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#4-저장소-구조-초기-설정안)
- 실패 보고서: `build/reports/tests/test/index.html`

### 4-5. 종료와 정리

```bash
# bootRun 터미널에서 Ctrl+C
docker compose down             # MySQL 중지 (데이터 유지)
docker compose down -v          # 데이터까지 삭제 (DB를 새로 만들 때)
```

### 4-6. 포트 충돌

| 증상 | 해결 |
| --- | --- |
| `Port 8080 was already in use` | 다른 프로그램이 8080 사용 중. `./gradlew bootRun --args='--server.port=18080'` |
| MySQL `3306` 충돌 | 로컬에 설치된 MySQL이 사용 중. `.env`에서 `DB_PORT=3307`, `DB_URL=jdbc:mysql://localhost:3307/recall`로 바꾸고 `docker compose up -d --wait` |
| 누가 쓰는지 확인 | Windows: `netstat -ano \| findstr :8080` → PID로 작업 관리자 확인 / macOS: `lsof -i :8080` |

### 4-7. 다른 작업이 끝나야 하는 부분 🔜

로컬에서 API를 부를 때 필요한 토큰은 개발용 로그인 `POST /dev/login`으로 받습니다(`local` 프로필 전용). 사용자 id 확인과 요청 방법: [DEVELOPMENT_SETUP.md §6.3](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#63-애플리케이션)

| 부분 | 필요한 작업 |
| --- | --- |
| 소셜 로그인 | A의 OAuth 로그인 구현. 정해진 로그인 흐름은 [API_SPEC.md §2](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md#2-회원-oauth-로그인) |
| 프론트엔드 | `frontend/` 생성. 정해진 연결 방식은 [API_SPEC.md §0.3](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md#03-프론트엔드-연결) |

지금 어디까지 됐는지는 [Project](https://github.com/orgs/recall-dev-team/projects/1)의 Issues View에서 확인합니다.
---

## 05. GitHub Projects 상세 사용법

[Recall Learning #1](https://github.com/orgs/recall-dev-team/projects/1)은 Issue와 PR을 모아 보는 **작업 보드**입니다. 모든 View는 **같은 카드들**을 다른 방식(필터·그룹·레이아웃)으로 보여 줍니다. 한 View에서 Status를 바꾸면 다른 View에도 바로 반영됩니다.

### 5-1. View 6개 (API로 조회한 실제 설정)

| View | Layout | 필터 | 그룹 / 열 | 정렬 | 표시 필드 |
| --- | --- | --- | --- | --- | --- |
| Issues | Board | `is:issue` | 열: Status | Priority 오름차순 | Title, Assignees, Status, Linked pull requests, Sub-issues progress, Priority, Size, Estimate |
| Priority board | Board | 없음 (Issue+PR) | 행: Priority, 열: Status | 없음 | Title, Assignees, Status, Linked pull requests, Sub-issues progress, Size, Estimate |
| Team items | Table | 없음 | 그룹: Status | 없음 | Title, Status, Linked pull requests, Sub-issues progress, Priority, Size, Estimate, Start date, Target date |
| Roadmap | Roadmap | 없음 | 없음 | 없음 | Title, Assignees, Status (막대에 쓰는 날짜 필드 ❓) |
| My items | Table | `assignee:@me` | 없음 | 없음 | Title, Linked pull requests, Sub-issues progress, Priority, Size, Estimate |
| Pull Requests | Board | `is:pr` | 열: Status | 없음 | Title, Assignees, Status, Linked pull requests, Sub-issues progress |

View별 사용법:

| View | 쓰는 목적 | 이럴 때 | 예시 |
| --- | --- | --- | --- |
| **My items** | 내게 배정된 Issue·PR만 | 아침에 오늘 할 일 확인 | Status가 In progress인 내 Issue부터 이어서 |
| **Issues** | 작업 흐름 한눈에 (P0가 위로) | 다음에 잡을 작업 고르기, 막힌 작업 찾기 | Ready 열 맨 위의 P0 카드를 In progress로 끌기 |
| **Pull Requests** | 리뷰 대기 PR | 리뷰할 PR 찾기, 내 PR 상태 확인 | In review 열에서 내가 리뷰어인 PR 열기 |
| **Priority board** | 우선순위별 진행 상황 | 팀 회의에서 P0가 다 끝나는지 점검 | P0 행에 Backlog 카드가 남아 있으면 담당 논의 |
| **Team items** | 전체 목록과 일정 | 회의·일정 점검, 날짜 입력 | Target date가 지난 In progress 항목 찾기 |
| **Roadmap** | 시간 축 | 일정 겹침 확인 | 날짜가 입력된 항목만 막대로 보임 |

| 상황 | 주로 쓰는 View |
| --- | --- |
| 매일 개발 | My items → Issues |
| 코드 리뷰 | Pull Requests |
| 팀 회의 | Priority board, Team items, Roadmap |

### 5-2. 필드

| 필드 | 뜻 | 누가 / 언제 |
| --- | --- | --- |
| **Status** | 진행 단계 (아래 5-3) | 자동 + 사람·AI |
| **Assignees** | 담당자. Issue는 작업하는 사람, PR은 작성자 | Issue: 생성 시 🙋/🤖, PR: ⚡ 작성자 자동 |
| **Priority** | P0/P1/P2 (아래 5-4). Organization **Issue field**라서 Issue에만 있고 PR에는 없음 | Issue 생성 시 🤖 판단 또는 🙋 지정 |
| **Type** | Issue Type: Feature / Bug / Task. 현재 View의 표시 필드에는 들어 있지 않음 | 템플릿 또는 🤖 |
| **Labels** | 영역(backend 등)과 상태(needs-discussion, blocked) | PR: ⚡ labeler, 그 외 🙋/🤖 |
| **Start date / Target date** | 시작일·목표일. Team items·Roadmap에서 사용 | 🙋 (입력 규칙은 아직 없음) |
| **Linked pull requests** | 이 Issue에 연결된 PR | ⚡ (`Closes`/Development 연결) |
| Size, Estimate, Effort, Milestone | 존재하지만 팀 규칙에서 쓰지 않음 | — |

> 참고: Start date·Target date는 Organization Issue field와 Project 필드에 같은 이름으로 둘 다 있습니다. 어느 쪽에 입력할지는 아직 정하지 않았습니다 ❓.

### 5-3. Status

| Status | 뜻 | 들어가는 시점 |
| --- | --- | --- |
| **Backlog** | 등록만 됨 | Issue·PR이 Project에 추가될 때 ⚡ ✅ |
| **Ready** | 착수 가능 (범위·완료 조건·선행 작업 확인됨) | 🙋 계획 시 / 닫힌 Issue를 다시 열 때 ⚡ ✅ |
| **In progress** | 작업 중 | 착수할 때 🙋/🤖 |
| **In review** | PR 리뷰 중 | Issue: PR이 연결되면 ⚡ ✅ / PR 카드: PR 생성 후 🤖 또는 🙋 |
| **Done** | 완료 | Issue가 닫히거나 PR이 병합될 때 ⚡ ✅ |

> ⚠️ 닫힌 Issue를 다시 열면 자동화가 몇 초 뒤 **Ready로 바꿉니다.** 그 사이에 In progress로 바꾸면 덮어써질 수 있으니, 다시 연 뒤 잠시 기다렸다가 바꾸세요 (실제로 겪은 일).

### 5-4. Priority

판단 기준의 정본은 [CONVENTIONS.md §6](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#6-github-projects)입니다.

| Priority | 기준 | 예 |
| --- | --- | --- |
| **P0** | MVP 필수 기능, 다른 작업이 기다리는 선행 작업 | API 명세 §1에서 P0인 API, 공통 오류 응답, 마이그레이션, 도메인 간 계약 |
| **P1** | 중요하지만 핵심 개발 흐름을 막지 않는 작업 | API 명세 §1에서 P1인 API, 문서 보완 |
| **P2** | 추가 기능, 개선 작업 | 리팩터링, 편의 기능 |

- AI로 Issue를 만들면 AI가 MVP 범위·일정·선행 관계를 보고 지정하고 근거를 보고합니다. 요청에 Priority를 적으면 그 값이 우선입니다. 팀원이 정한 값은 AI가 바꾸지 않습니다.
- ⚠️ Organization의 Priority 옵션 설명(P1 "핵심 기능 완료 이후 진행", P2 "일정에 여유가 있을 경우 진행")은 CONVENTIONS의 기준과 표현이 조금 다릅니다. 판단은 CONVENTIONS를 따릅니다 (Organization 설정 정리는 관리자 몫).

---

## 06. Issue 사용법

### 6-1. 왜 Issue부터 만드나요

- 작업의 **목적·범위·완료 조건**을 먼저 합의해 두면, 리뷰할 때 "무엇을 기준으로 볼지"가 생깁니다.
- 브랜치·커밋·PR이 Issue 번호로 이어져서, 나중에 "이 코드는 왜 바뀌었나"를 추적할 수 있습니다.
- Projects 보드에 자동으로 올라가 팀이 진행 상황을 봅니다.

### 6-2. Issue Type: Feature / Bug / Task

작업 **종류**는 라벨이 아니라 Issue Type으로 구분합니다.

| Type | 템플릿 | 쓸 때 | 필수 항목 |
| --- | --- | --- | --- |
| Feature | ✨ 기능 | 새 API·기능 | 배경/목적, 작업 범위, 완료 조건 (+ 제외 범위, 참고 자료) |
| Bug | 🐛 버그 | 기대와 다르게 동작 | 현상, 재현 여부, 재현 방법, 기대 결과, 실행 환경 (+ 로그) |
| Task | 🔧 작업 | 리팩터링, 설정, 문서, 테스트 | 작업 종류, 목적, 완료 조건 |

- 빈 Issue는 만들 수 없습니다(템플릿 필수, `blank_issues_enabled: false`).
- 웹에서 템플릿으로 만들면 Type이 템플릿에 따라 지정되는 설정입니다 ⚙️(아직 웹 생성으로 확인한 적 없음). CLI·AI로 만들면 자동 지정되지 않아 AI가 같은 Type을 지정합니다 ✅.

### 6-3. 라벨

라벨은 **영역**과 **상태**만 나타냅니다. 정본: [CONVENTIONS.md §5](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#5-issue-type과-라벨)

| 라벨 | 뜻 | 붙이는 주체 |
| --- | --- | --- |
| `backend` | `src/main/**`, Gradle 파일 변경 | ⚡ PR labeler |
| `frontend` | `frontend/**` 변경 | ⚡ PR labeler |
| `test` | `src/test/**` 변경 | ⚡ PR labeler |
| `docs` | `docs/**`, `*.md` 변경 | ⚡ PR labeler |
| `infra` | `.github/**`, `.claude/**`, `scripts/**`, Compose·Dockerfile 변경 | ⚡ PR labeler |
| `needs-discussion` | 팀 논의 필요 (협업 규칙·빌드·의존성·API 계약 등 변경 포함) | 🙋/🤖 |
| `blocked` | 다른 작업 때문에 진행 불가 | 🙋/🤖 |

저장소에는 GitHub 기본 라벨(`documentation`, `enhancement`, `question`, `good first issue` 등)도 남아 있지만 팀 규칙에서는 쓰지 않습니다. 영역 라벨은 **PR에만** 자동으로 붙습니다(Issue에는 붙지 않음).

### 6-4. 잘 쓴 Issue

- **제목**: 접두사 없이 할 일. `답안 제출 API 구현` (O) / `[feat] 답안 제출` (X)
- **목적**: 왜 필요한지 한두 문장 + 명세 위치(`API_SPEC.md §6`).
- **범위**: 할 것과 **하지 않을 것**(다른 역할 영역, 후속 작업).
- **완료 조건**: 확인할 수 있는 문장 체크리스트. `400 ATTEMPT_IN_PROGRESS 응답 테스트 통과` (O) / `잘 동작함` (X)
- **담당자·Priority**: 담당자는 작업할 사람. Priority는 5-4 기준.

### 6-5. 생성 후 흐름

1. Project에 자동 등록, Status=Backlog ✅
2. 착수할 때 Status를 **In progress**로 (보드에서 카드를 끌거나, AI에게 "착수해줘")
3. 다른 팀원 Issue 보기: Issues 탭에서 `is:open assignee:아이디`, 또는 Project의 Issues View
4. 질문·협의는 **그 Issue의 댓글**로 남깁니다. 메신저에서 정한 것도 결론은 Issue에 적어야 기록이 남습니다. 상대를 부를 때 `@아이디`.

### 6-6. AI에게 Issue 생성 맡기기

```
학습 도메인 답안 제출 API(POST /api/learning/questions/{questionId}/attempts) Issue를 만들어줘.
담당은 나. 완료 조건: 201 응답, 채점 전 재제출 400 ATTEMPT_IN_PROGRESS, 동시 제출 시 첫 풀이 1개, 테스트 통과.
범위나 완료 조건이 애매해서 결과가 달라지는 부분만 질문해.
```

AI가 하는 일: 중복 Issue 검색 → 템플릿 형식으로 작성 → Type·담당자·Priority 지정 → 실제 값 조회로 확인 → 링크와 Priority 근거 보고. 결과의 범위·완료 조건이 요청과 맞는지는 사람이 확인합니다.

---

## 07. Branch, Commit, Push

정본: [CONVENTIONS.md §2](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#2-브랜치와-커밋)

| 대상 | 형식 | 예시 |
| --- | --- | --- |
| 브랜치 | `<type>/<이슈번호>-<짧은-설명>` (영어 소문자와 `-`) | `feat/42-submit-attempt` |
| 커밋 | `<type>: <요약> (#<이슈번호>)` | `feat: 답안 제출 API 추가 (#42)` |
| PR 제목 | 커밋과 같음 | `feat: 답안 제출 API 추가 (#42)` |

type: `feat` 기능 · `fix` 버그 · `refactor` 구조 개선 · `test` 테스트 · `docs` 문서 · `chore` 빌드·설정·CI

**Issue 번호를 붙이는 이유**: 커밋·PR에서 번호를 누르면 Issue로 이동하고, Squash merge 후 `main`의 커밋 제목에도 `(#42)`가 남아 변경 이유를 찾을 수 있습니다.

### 7-1. 작업 시작

```bash
git switch main
git pull                        # 최신 main
git switch -c feat/42-submit-attempt
```

Issue의 완료 조건을 이 PR 하나로 **모두** 끝낼 때는 Issue 화면의 **Development → Create a branch**로 만들어도 됩니다(PR이 Issue에 자동 연결). 일부만 할 때는 위처럼 `git switch -c`로 만듭니다.

### 7-2. 커밋과 Push

```bash
git add <파일>
git commit -m "feat: 답안 제출 API 추가 (#42)"
git push -u origin feat/42-submit-attempt
```

- `main`에는 Push할 수 없습니다 (Ruleset: PR 필수, 강제 Push·삭제 금지).
- 강제 Push(`--force`)와 이력 재작성(rebase 후 강제 Push)은 하지 않습니다.

### 7-3. 다른 팀원의 변경 반영과 충돌

```bash
git fetch origin
git merge origin/main           # rebase 대신 merge
```

또는 PR 화면 아래의 **Update branch** 버튼(저장소에서 허용됨).

- **반드시 반영해야 할 때**: 공통 코드(`global/`, `build.gradle.kts`, `application*.yml`), 도메인 간 계약, API 명세의 요청·응답·오류 코드, DB 마이그레이션을 바꾸는 PR은 병합 전에 최신 `main`을 반영하고 CI를 다시 통과시킵니다 ([CONVENTIONS.md §4 병합 전후 확인](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#병합-전후-확인)).
- **충돌(Merge Conflict)이 나면**: 충돌 파일의 `<<<<<<<`~`>>>>>>>` 구간에서 남길 내용을 고르고, 테스트를 돌린 뒤 `git add` → `git commit`. 다른 역할의 코드가 충돌하면 임의로 고르지 말고 그 담당자에게 묻습니다. AI에게 "충돌 원인과 양쪽 변경 의도를 설명해줘"라고 먼저 요청하면 판단이 쉬워집니다.

### 7-4. AI 공동 작성자 표시

커밋 메시지에 `Co-authored-by: Claude ...`, 홍보 문구, AI 세션 링크를 넣지 않습니다. Claude Code는 저장소 설정(`.claude/settings.json`의 `attribution`)이 자동으로 막습니다 ✅. 다른 도구는 직접 확인하세요.

> 명령을 외우지 않아도 됩니다. "이슈 #42 작업 브랜치 만들고 착수해줘", "main 최신 반영해줘"처럼 AI에게 요청하면 위 규칙대로 실행합니다. 다만 결과(브랜치 이름, 커밋 메시지)는 확인하세요.

---

## 08. Pull Request 및 코드 리뷰

### 8-1. PR의 목적

PR은 "이 변경을 `main`에 넣어도 되는가"를 **다른 사람이 확인하는 자리**입니다. 리뷰어는 Issue의 완료 조건, 명세, 테스트 결과를 기준으로 봅니다. 승인 1명과 CI 통과 없이는 병합 버튼이 막혀 있습니다 ✅.

### 8-2. PR 템플릿 작성법

| 항목 | 누가 | 쓰는 법 |
| --- | --- | --- |
| 관련 이슈 | 🤖 초안, 🙋 확인 | 완료 조건 전부 → `Closes #42`, 일부 → `Refs #42` |
| 변경 사항 | 🤖 초안, 🙋 확인 | 실제 diff에 있는 것만 |
| 왜 이렇게 했나요 / 고민한 점 | 🤖 초안, **🙋 반드시 읽고 수정** | 고려한 선택지와 근거. 본인이 설명할 수 있어야 함. AI의 제안과 사람의 결정을 구분해서 적음 ([CONVENTIONS.md §8 기록](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#8-기록)) |
| 테스트 방법 및 실행 결과 | 🤖 초안, 🙋 확인 | 실제 실행한 명령과 결과. 안 한 것은 "미실행 + 이유" |
| 리뷰어에게 | 🙋 (선택) | 특히 봐 줬으면 하는 곳, 질문 |
| 체크리스트 | **🙋만** | AI는 체크하지 않음 |

### 8-3. Draft PR과 Ready for review

- 아직 리뷰받을 단계가 아니면 **Create draft pull request**(초록 버튼 옆 ▼)로 엽니다. 중간 결과 공유·CI 확인용입니다.
- 준비되면 PR 화면 아래의 **Ready for review**를 누릅니다.
- Draft에서도 CI와 PR 자동화가 실행되는 설정입니다 ⚙️(Draft PR로 아직 확인한 적 없음).

### 8-4. `Refs`와 `Closes`

| 키워드 | 병합하면 | 쓸 때 |
| --- | --- | --- |
| `Closes #42` | Issue #42가 자동으로 닫히고 Done ✅ | 완료 조건을 **모두** 충족 |
| `Refs #42` | Issue는 열린 채 유지 | 일부만 구현 (후속 PR이 있음) |

부분 구현 PR은 병합 전에 PR 오른쪽 **Development**에 Issue가 연결돼 있지 않은지 확인합니다. 연결돼 있으면 병합 때 Issue가 닫힙니다. `Refs`만 쓴 PR은 Issue를 In review로 **옮기지 않으므로** 직접 옮깁니다 ✅.

### 8-5. 리뷰어 지정과 리뷰 요청 확인

- **리뷰어 자동 지정은 설정되어 있지 않습니다** ❌ (CODEOWNERS·팀 자동 배정 없음). PR 오른쪽 **Reviewers** 옆 ⚙️를 눌러 직접 지정합니다. 다른 역할의 계약을 쓰는 PR이면 그 담당자를 꼭 넣습니다.
- 나에게 온 리뷰 요청: GitHub 오른쪽 위 **Pull requests → Review requests** 탭, 또는 저장소 PR 목록에서 `is:open review-requested:@me`.
- 다른 팀원 PR: PR 목록 또는 Project의 **Pull Requests** View.

### 8-6. PR 화면의 탭

| 탭 | 보는 것 |
| --- | --- |
| **Conversation** | 본문, 댓글, 리뷰 요약, 아래쪽에 CI 결과와 병합 버튼 |
| **Commits** | 커밋 목록 |
| **Checks** | CI(`빌드와 테스트`)와 PR 자동화 실행 로그. 실패하면 여기서 원인 확인 |
| **Files changed** | 바뀐 코드. 줄별 댓글과 리뷰 제출 |

### 8-7. 리뷰하는 법

1. **Files changed** 탭에서 줄 번호 옆 `+` 버튼을 눌러 줄별 댓글을 씁니다. 여러 줄은 줄 번호를 끌어 선택합니다.
2. 고칠 코드를 직접 제안하려면 댓글 입력창의 **±(Add a suggestion)** 버튼을 누르면 아래 블록이 생깁니다. 작성자는 **Commit suggestion**으로 바로 반영할 수 있습니다.
   ````
   ```suggestion
   바뀐 코드
   ```
   ````
3. 댓글을 다 쓰면 오른쪽 위 **Submit review**(화면에 따라 **Review changes**)를 누르고 셋 중 하나를 고릅니다.

| 선택 | 뜻 |
| --- | --- |
| Comment | 의견만, 승인도 반대도 아님 |
| Approve | 병합해도 됨 (작성자 본인 승인은 인정 안 됨) |
| Request changes | 고쳐야 병합 가능 |

PR 전체에 대한 의견은 **Conversation** 탭 맨 아래 댓글 창에 씁니다.

- 리뷰 의견과 요약은 **한국어**로 씁니다. 코드, 파일 경로, 명령, 오류 메시지는 원문 그대로 둡니다 ([AGENTS.md §5](https://github.com/recall-dev-team/recall-learning/blob/main/AGENTS.md#5-pr-작성과-코드-리뷰)).
- 리뷰봇(Codex)이 PR에 의견을 달 때도 있습니다. 봇의 의견은 참고용이고 필수 승인 1명은 팀원이 합니다.

### 8-8. 내 PR에 리뷰가 달리면

1. Conversation 탭에서 리뷰를 읽습니다. 반영 여부는 작성자가 판단합니다.
2. 수정해서 Push하면 **기존 승인은 무효화**되므로 다시 승인을 받아야 합니다 (Ruleset 설정).
3. 각 대화에 어떻게 반영했는지 답글을 달고 **Resolve conversation**을 누릅니다. 해결되지 않은 대화가 있으면 병합이 막힙니다.
4. 리뷰어 이름 옆 🔄(**Re-request review**)로 재검토를 요청합니다.

### 8-9. 병합

- 조건: 작성자 외 1명 승인 + `빌드와 테스트` 통과 + 모든 대화 해결 + 충돌 없음. 최신 `main` 반영 자체는 강제하지 않습니다(공통 변경만 사람이 반영).
- 병합 버튼은 **Squash and merge** 하나만 있습니다. 커밋 제목은 PR 제목, 본문은 비워 둡니다. 병합 후 작업 브랜치는 자동 삭제됩니다 ✅.
- **병합은 사람이 합니다.** AI는 병합하거나 자동 병합을 설정하지 않습니다.
- Organization 관리자에게는 병합 버튼 근처에 규칙을 우회해 병합하는 선택지가 보입니다. 긴급한 경우가 아니면 쓰지 않습니다 ([CONVENTIONS.md §4](https://github.com/recall-dev-team/recall-learning/blob/main/docs/CONVENTIONS.md#4-병합-정책과-강제-수준)).

---

## 09. GitHub 자동화 및 CI

### 9-1. 자동화 전체 표

"누가 실행하나"를 구분하세요. **AI 지침**은 누군가 AI에게 작업을 요청했을 때만 실행되며, 상시 자동화가 아닙니다.

| 자동화 | 실행 주체 | 발생 조건 | 결과 | 예외·주의 | 상태 |
| --- | --- | --- | --- | --- | --- |
| Project 자동 추가 | Projects 워크플로 (Auto-add to project) | 저장소에 Issue·PR 생성 | Project에 카드 추가 | 필터 조건 상세 ❓ | ✅ |
| 초기 Status | Projects 워크플로 (Item added to project) | 카드 추가 | Status=Backlog | | ✅ |
| Issue Type | Issue 템플릿 | 웹에서 템플릿으로 생성 | Type 지정 | CLI 생성은 지정 안 됨 → AI가 지정 | ⚙️ |
| Priority | AI 지침 | AI가 Issue를 만들 때 | P0/P1/P2 지정 후 조회 확인 | 사람이 정한 값 우선 | ✅ |
| 영역 라벨 | GitHub Actions (`PR automation` / 영역 라벨 자동 부착) | PR opened·synchronize·reopened | 경로별 라벨, 해당 없으면 제거 | Fork·Bot PR 제외 | ✅ |
| PR 담당자 | GitHub Actions (작성자를 담당자로 지정) | 담당자 없는 PR | 작성자를 담당자로 | 담당자가 있으면 건너뜀 | ✅ |
| PR 리뷰어 | — | — | — | 직접 지정 | ❌ |
| Draft PR | (위 Actions·CI가 같은 조건으로 실행) | Draft로 열기 | 라벨·담당자·CI 실행 | | ⚙️ |
| Issue–PR 연결 | GitHub | `Closes #n`, Development 연결 | Linked pull requests 표시 | `Refs`는 종료 연결이 아니고 Issue 상태도 바꾸지 않음 | ✅ |
| Issue → In review | Projects 워크플로 (Pull request linked to issue) | PR이 Issue에 연결 | Issue Status=In review | PR 카드는 Backlog 그대로 → 🤖/🙋가 In review로 | ✅ |
| Issue 자동 종료 | GitHub (closing keyword) | `Closes`가 있는 PR 병합 | Issue closed | | ✅ |
| Done 전환 | Projects 워크플로 (Item closed, Pull request merged) | Issue 종료, PR 병합 | Status=Done | | ✅ |
| Issue 재개 | Projects 워크플로 (Item reopened) | 닫힌 Issue 다시 열기 | Status=Ready | 직후 수동 변경이 덮어써질 수 있음 | ✅ |
| Done이면 Issue 닫기 | Projects 워크플로 (Auto-close issue) | Status를 Done으로 바꿀 때 | Issue 닫힘 | | ⚙️ |
| 하위 Issue 자동 추가 | Projects 워크플로 (Auto-add sub-issues) | 하위 Issue 생성 | Project에 추가 | | ⚙️ |
| 브랜치 자동 삭제 | 저장소 설정 | PR 병합 | 원격 작업 브랜치 삭제 | | ✅ |
| 병합 조건 강제 | Ruleset "Protect main" | `main` 대상 | 아래 9-3 | 관리자 우회 가능 | ✅ |
| AI 공동 작성자 표시 끄기 | `.claude/settings.json` | Claude Code 커밋·PR | 표시 없음 | 다른 AI 도구는 해당 없음 | ✅ |

### 9-2. Backend CI

| 항목 | 내용 |
| --- | --- |
| 왜 필요한가 | 내 PC에서만 되는 코드를 막고, 리뷰어가 "테스트가 통과했다"를 기록으로 확인 |
| 파일 | [`.github/workflows/backend-ci.yml`](https://github.com/recall-dev-team/recall-learning/blob/main/.github/workflows/backend-ci.yml) |
| 실행 조건 | 모든 PR(열기·새 Push), `main` Push(병합 후) ✅ |
| 체크 이름 | `빌드와 테스트` (워크플로 이름 `Backend CI`) |
| 하는 일 | JDK 21 설치 → Gradle 캐시 → Wrapper jar 체크섬 검증 → `./gradlew build`(테스트 포함) |
| 테스트 DB | GitHub 러너의 Docker로 Testcontainers `mysql:8.4`. 비밀값 없음 |
| 실행 시간 | 보통 1분 안팎 |
| 같은 PR에 새 Push | 이전 실행 취소, 새로 실행. `main`도 같아서 연달아 병합하면 앞의 실행이 취소(cancelled)로 보일 수 있음 |

**결과 확인**: PR Conversation 탭 아래 체크 목록 → `빌드와 테스트` 옆 **Details**. 실패하면 실패한 단계(빨간 ✕)를 펼쳐 로그를 보고, 테스트 실패면 실행 화면 아래 **Artifacts**의 `test-reports`를 받아 `index.html`을 엽니다.

**`main`의 CI가 실패하면**: 다른 PR 병합보다 수정이 먼저입니다. 원인 PR 작성자가 수정 PR 또는 되돌리기(revert) PR을 올리고, `main`이 다시 통과할 때까지 다른 PR은 병합하지 않습니다.

### 9-3. 병합 규칙 (Ruleset "Protect main", 실제 적용 확인)

Ruleset이 Active일 뿐 아니라 **`main`에 실제로 적용되는지** 조회해 확인했습니다(대상 `~DEFAULT_BRANCH`, 적용 규칙 5개).

| 규칙 | 설정 |
| --- | --- |
| PR 필수, 승인 1명 | 작성자 본인 승인 불인정, 새 Push 시 기존 승인 무효화, 대화 모두 해결 |
| 필수 상태 검사 | `빌드와 테스트` (GitHub Actions). 최신 브랜치 강제는 끔 |
| 병합 방식 | Squash만, 선형 이력 |
| 금지 | `main` 강제 Push, 삭제 |
| 우회 | Organization 관리자 (PR 화면에서만) |

---

## 10. AI 개발 도구 사용법

### 10-1. AGENTS.md와 CLAUDE.md

| 파일 | 역할 |
| --- | --- |
| [AGENTS.md](https://github.com/recall-dev-team/recall-learning/blob/main/AGENTS.md) | 모든 AI 도구 공통 지침의 **정본**: 문서 우선순위, AI가 해도 되는 일과 사람이 판단할 일, PR·테스트·민감정보 규칙 |
| `CLAUDE.md` | Claude Code용. `@AGENTS.md` 한 줄로 같은 규칙을 불러옴 |
| `CLAUDE.local.md`, `.claude/settings.local.json` | 개인용, 커밋하지 않음 |

### 10-2. 원칙

- **요청이 곧 승인**: 구체적으로 요청한 범위 안에서는 AI가 Issue·브랜치·커밋·Push·PR까지 이어서 진행합니다. 매 단계 다시 묻지 않습니다.
- **명세 기준**: AI는 `docs/`의 정해진 내용을 따르고 [제안]·[미결정]은 임의로 정하지 않습니다. 필요하면 선택지를 보여 주고 사람에게 묻습니다.
- **사람이 판단**: 범위·정책 변경, API 계약·DB 스키마 변경, 다른 팀원 영역, 권한·비용, **리뷰 승인과 병합**.
- **책임은 담당 개발자**: AI가 쓴 코드와 PR 설명도 내가 설명할 수 있어야 합니다. 이해하지 못한 부분은 리뷰 요청 전에 AI에게 설명을 요구하세요.

AI가 이어서 하는 GitHub 작업: Issue 생성·수정, Type·담당자·Priority·라벨 보완, Status 이동(In progress, In review), 브랜치·커밋·Push, PR 생성과 본문, 리뷰 댓글 작성(요청 시), 리뷰 반영 후 Push와 답글. **하지 않는 것**: 승인, 병합, 자동 병합 설정, `main` Push, 강제 Push, 저장소·Ruleset·Project 설정 변경.

### 10-3. 바로 쓰는 프롬프트

`#번호`, 이름은 바꿔서 쓰세요.

**1. 오늘 할 일**
```
오늘 내가 할 작업을 정리해줘. 나에게 배정된 열린 Issue와 PR, 나에게 온 리뷰 요청, 내 PR의 CI 상태를 Priority 순으로 보여줘.
```

**2. 새 Issue**
```
<할 일> Issue를 만들어줘. 담당은 나. 완료 조건: <조건들>. 범위가 애매한 부분만 질문해.
```

**3. Issue 기준 개발 착수**
```
이슈 #42 작업을 진행해줘. 명세와 완료 조건을 먼저 확인하고, 구현·테스트 후 PR 생성까지 하고 결과를 보고해줘.
```

**4. 관련 팀원 작업 확인**
```
learning 도메인과 관련된 다른 팀원의 열린 Issue와 PR을 찾아서, 내가 쓰는 계약(StudyAccessReader, OpenRangeReader)에 영향이 있는지 알려줘.
```

**5. 계약 협의 댓글**
```
이슈 #45에 StudyAccessReader.activeMemberIds의 반환 형식을 묻는 댓글 초안을 써줘. 내가 확인한 뒤 올릴게.
```

**6. 나에게 온 리뷰 요청**
```
나에게 리뷰 요청된 열린 PR 목록과 각 PR의 변경 요약, CI 상태를 보여줘.
```

**7. 독립 AI 코드 리뷰**
```
PR #50을 리뷰해줘. Issue 완료 조건, API 명세, ARCHITECTURE의 계층·의존 규칙 기준으로 근거(파일·줄)가 있는 문제만 골라줘. 내가 확인한 것만 PR에 줄별 댓글로 남겨줘. 승인은 내가 할게.
```

**8. 내 PR의 리뷰 의견**
```
내 PR #50에 달린 리뷰 의견을 정리해줘. 각 의견마다 반영 필요 여부와 이유를 제안해줘.
```

**9. 리뷰 반영**
```
PR #50의 리뷰 의견 1, 3번을 반영하고 테스트 후 Push해줘. 각 대화에 어떻게 반영했는지 답글을 달아줘.
```

**10. 버그 수정**
```
<현상>이 발생해. 재현 방법: <절차>. 원인을 찾고 버그 Issue를 만든 뒤, 재현 테스트를 먼저 추가하고 수정해서 PR까지 해줘.
```

**11. 공식 문서 갱신**
```
회의에서 <결정 내용>으로 정했어. 관련 docs 문서를 찾아 반영하는 Issue와 PR을 만들어줘. 결정 결과만 쓰고 회의 원문은 넣지 마.
```

**12. 팀 진행 상황**
```
팀 전체 진행 상황을 정리해줘. Project의 Status별 개수, P0 중 끝나지 않은 것, 리뷰 대기 PR, main CI 상태를 보여줘.
```

---

## 11. 실제 개발 업무 예시

> **가상 사례**입니다. Issue #42, PR #50 같은 번호는 예시이며 실제로 만들지 않았습니다. 실제 진행 상황과 다를 수 있습니다.

B가 [답안 제출 API](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md#6-개인-학습-기획서-65-66-67) `POST /api/learning/questions/{questionId}/attempts`(P0)를 구현합니다.

| # | 단계 | 화면 / 위치 | AI 요청 예시 | 자동 처리 | 🙋 확인할 것 |
| --- | --- | --- | --- | --- | --- |
| 1 | 명세 확인 | `docs/API_SPEC.md §6`, `ERD.md §5` | "답안 제출 API 명세와 관련 제약을 요약해줘" | | 201 응답 필드, 400 `ATTEMPT_IN_PROGRESS`, `first_flag`·`open_flag` 고유 제약 |
| 2 | Issue 생성 | Claude Code | [6-6](#6-6-ai에게-issue-생성-맡기기)의 프롬프트 | | 범위·완료 조건이 요청과 같은지 |
| 3 | Type·Priority 등 | Issue #42 오른쪽 사이드바 | | Project 추가, Backlog | Type=Feature, 담당=나, Priority=P0(API 명세 §1 P0), 라벨 없음 |
| 4 | Projects 확인 | My items / Issues View | | | 카드가 Backlog에 있음 |
| 5 | 착수 | Claude Code | "이슈 #42 착수해줘" | | Status=In progress |
| 6 | 브랜치·구현 | 로컬 | (3번 프롬프트로 이어서) | | 브랜치 `feat/42-submit-attempt`, 다른 도메인은 계약으로만 호출, `Clock` 주입 |
| 7 | 테스트 | 로컬 | "동시 제출 테스트도 넣어줘" | | `./gradlew test` 실제 결과, 동시 제출 시 첫 풀이 1개 |
| 8 | Commit·Push | | | | 커밋 `feat: 답안 제출 API 추가 (#42)`, AI 공동 작성자 표시 없음 |
| 9 | PR 생성 | PR #50 | | | `Closes #42`, "고민한 점" 직접 읽고 수정, 체크리스트 직접 체크 |
| 10 | 라벨·담당자·리뷰어 | PR #50 사이드바 | | 라벨 `backend`·`test`, 담당자=나, Issue #42 → In review | 리뷰어 **직접 지정**(C: meeting이 learning의 통계를 씀), PR 카드 In review |
| 11 | 팀원 리뷰 | C의 Claude Code → PR #50 Files changed | [10-3](#10-3-바로-쓰는-프롬프트)의 7번 | | 리뷰어(C)가 AI 결과를 확인한 뒤 댓글, Request changes 또는 Approve |
| 12 | 리뷰 반영 | B의 Claude Code | 10-3의 9번 | 새 Push → 기존 승인 무효화, CI 재실행 | 대화마다 답글, Resolve, Re-request review |
| 13 | CI 확인 | PR Checks 탭 | | `빌드와 테스트` 성공 | 실패면 로그·test-reports 확인 |
| 14 | 승인·병합 | PR #50 Conversation | (AI에게 시키지 않음) | 조건 미충족이면 버튼 비활성 | C가 Approve → B가 **Squash and merge** |
| 15 | 마무리 | Project | | Issue #42 closed, Issue·PR Done, 브랜치 삭제, main CI 실행 | Done 확인, main CI 성공 확인 |

---

## 12. 문제 해결 및 주의 사항

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `gh: command not found` | PATH 미반영 | 터미널·IDE·Claude Code 재시작, Git Bash는 `export PATH="$PATH:/c/Program Files/GitHub CLI"` |
| `gh` 인증 오류, `HTTP 401` | 로그인 만료·다른 계정 | `gh auth status` → `gh auth login` |
| Project 조회·수정 실패, `INSUFFICIENT_SCOPES` | 토큰에 `project` 없음 | `gh auth refresh -s project` |
| scope는 있는데 Status 변경 실패 | Project 접근 권한 부족 | 관리자에게 Project **Manage access** 확인 요청 |
| Issue·PR이 Project에 없음 | Auto-add 필터 조건 ❓ | Project에서 **+ Add item**으로 수동 추가, 관리자에게 알림 |
| PR 라벨·담당자가 안 붙음 | Fork·Bot PR, 또는 Actions 실패 | Checks의 `PR automation` 로그 확인, 수동 지정 후 팀에 알림 |
| 리뷰어가 없음 | 자동 지정 없음 | Reviewers에서 직접 지정 |
| CI 실패 | 컴파일·테스트 실패, Docker 이미지 받기 실패 | Details 로그 → 로컬에서 `./gradlew build` 재현 → 수정 Push |
| 병합 버튼 비활성 | 승인 없음, CI 실패·진행 중, 대화 미해결, 충돌 | Conversation 아래 체크 목록에서 빨간 항목 확인 |
| Merge Conflict | 같은 파일을 다른 PR이 먼저 바꿈 | `git merge origin/main` 후 해결 (7-3), 다른 역할 코드는 담당자와 협의 |
| `docker compose up` 실패 | Docker Desktop 꺼짐, `.env` 값 누락 | Docker 실행, `.env`의 `DB_USERNAME`·`DB_PASSWORD`·`MYSQL_ROOT_PASSWORD` 확인 |
| 테스트가 Docker 오류로 실패 | Testcontainers가 Docker를 못 찾음 | Docker Desktop 실행 후 재시도 |
| 앱이 시작하다 꺼지고 로그에 `JWT_SECRET`, `jwt.secret`, `WeakKeyException`이 보임 | `.env`의 `JWT_SECRET`이 없거나 32바이트보다 짧음 | `openssl rand -base64 48` 값을 `.env`에 넣고 다시 실행 (4-1) |
| 앱 시작 시 `DB_URL` 등 placeholder를 못 찾음 | `.env` 없음, 프로필이 local 아님, 작업 디렉터리 다름 | `.env` 확인, IntelliJ Active profiles=`local`, Working directory=저장소 루트 |
| `Port 8080 was already in use` | 다른 프로그램 | 4-6 |
| 다른 역할의 코드를 고쳐야 할 것 같음 | | 고치지 말고 그 담당자의 Issue에 댓글, 또는 새 Issue 제안 |
| 비밀값·개인정보를 커밋함 | | **즉시 팀에 알리고 그 값을 폐기(교체)**. 커밋 삭제만으로는 부족 (공개 저장소) |

**AI에게 문제를 맡길 때 함께 줄 정보**

- 무엇을 하려다 (명령·화면), 어떤 결과가 나왔는지 (오류 메시지 원문, 토큰·비밀번호는 `***`로 가림)
- 기대한 결과, 관련 Issue·PR 번호, OS와 도구 (Windows/macOS, Git Bash/PowerShell)
- 예: `./gradlew test가 "Could not find a valid Docker environment"로 실패해. Windows, Docker Desktop은 켜져 있어. 원인과 해결 방법을 찾아줘.`

---

## 13. 팀원 첫날 체크리스트

**최초 한 번**

- [ ] [recall-dev-team](https://github.com/recall-dev-team) 초대 수락, 저장소와 Project가 열림
- [ ] `gh auth status`에 `project` scope 있음
- [ ] `gh project view 1 --owner recall-dev-team` 성공
- [ ] `gh repo clone recall-dev-team/recall-learning`
- [ ] `git config user.email`이 noreply 주소
- [ ] `java -version` 21, `docker info` 정상
- [ ] `.env` 작성 (DB 값 3개와 `JWT_SECRET`)
- [ ] `docker compose up -d --wait` → healthy
- [ ] `./gradlew bootRun` → `curl -i localhost:8080/`이 401
- [ ] `./gradlew build` 성공 (`BUILD SUCCESSFUL`)

**이해했는지**

- [ ] Project의 My items, Issues, Pull Requests View를 열어 봄
- [ ] Status 5단계와 Priority P0/P1/P2 기준을 설명할 수 있음
- [ ] Issue 템플릿 3종의 차이, `Closes`와 `Refs`의 차이를 앎
- [ ] PR 템플릿에서 내가 직접 확인할 항목("고민한 점", 체크리스트)을 앎
- [ ] AI에게 Issue 생성, 착수, 리뷰를 요청하는 프롬프트를 써 봄 (실제 Issue는 만들지 않아도 됨)
- [ ] 내 역할의 패키지, 담당 API([API_SPEC.md §1](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md#1-전체-목록)), 소유 테이블([ERD.md](https://github.com/recall-dev-team/recall-learning/blob/main/docs/ERD.md)), 제공·사용하는 계약([ARCHITECTURE.md §6](https://github.com/recall-dev-team/recall-learning/blob/main/docs/ARCHITECTURE.md#6-의존-방향과-도메인-간-계약))을 확인함
- [ ] [DEVELOPMENT_SETUP.md §8.4 역할별 시작점](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#84-역할별-시작점)을 읽음

---

## 부록: 아직 정해지지 않은 것

목록은 저장소 문서에서 관리합니다. 결정될 때마다 바뀌므로 여기에 옮겨 적지 않습니다. 작업에 필요한 항목이 미결정이면 혼자 정하지 말고 Issue에서 협의합니다.

| 무엇이 미결정인지 | 보는 곳 |
| --- | --- |
| API와 서비스 동작 | [API_SPEC.md §10 정할 것](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md#10-정할-것) |
| 명세의 누락·불일치 | [API_SPEC.md §11 확인 사항](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md#11-문서-정리-중-발견한-확인-사항) |
| 버전, 라이브러리, 도구 (**[초기 설정안]** 표시) | [DEVELOPMENT_SETUP.md §2~§3](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#2-결정-상태-요약) |

이미 정해진 것 중 자주 찾는 내용: [Entity 방식](https://github.com/recall-dev-team/recall-learning/blob/main/docs/ARCHITECTURE.md#5-entity-방식) · [도메인 간 계약](https://github.com/recall-dev-team/recall-learning/blob/main/docs/ARCHITECTURE.md#6-의존-방향과-도메인-간-계약) · [역할별 담당](https://github.com/recall-dev-team/recall-learning/blob/main/docs/ARCHITECTURE.md#3-역할별-소유-데이터) · [토큰](https://github.com/recall-dev-team/recall-learning/blob/main/docs/API_SPEC.md#02-토큰) · [마이그레이션 번호 규칙](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#65-flyway-마이그레이션)

Projects 운영에서 아직 정하지 않은 것: Start/Target date를 어느 필드에 입력할지(5-2), Organization Priority 옵션 설명 문구(5-4).
