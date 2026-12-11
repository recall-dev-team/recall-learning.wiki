# Quick Start

> 첫날 30분 안에 개발을 시작할 수 있게 핵심만 모았습니다. 이유와 자세한 방법은 [팀원 온보딩 및 GitHub 협업 가이드](팀원-온보딩-및-GitHub-협업-가이드)를 보세요.
> 이미 해 둔 단계는 건너뛰세요. 명령은 Windows(Git Bash) 기준이며 macOS도 같습니다.

## 1. 계정과 권한 (5분)

- [ ] [recall-dev-team](https://github.com/recall-dev-team) 초대 수락
- [ ] `gh` 설치: Windows `winget install --id GitHub.cli -e` / macOS `brew install gh`
- [ ] 로그인과 Project 권한

```bash
gh auth login                  # GitHub.com → HTTPS → 브라우저 로그인
gh auth refresh -s project     # Projects 권한 (필수)
gh auth status                 # Token scopes에 'project'가 보이면 OK
gh project view 1 --owner recall-dev-team
```

`gh: command not found`면 터미널·IDE를 다시 열거나 `export PATH="$PATH:/c/Program Files/GitHub CLI"`. 토큰은 공유하지 않습니다.

## 2. 저장소와 이메일 (5분)

```bash
gh repo clone recall-dev-team/recall-learning
cd recall-learning
git config user.email "숫자+아이디@users.noreply.github.com"   # GitHub Settings → Emails에서 확인
```

공개 저장소라서 개인 이메일 대신 noreply 주소를 씁니다.

## 3. 로컬 실행 (15분, 첫 실행은 이미지 다운로드)

필요: JDK 21, Docker Desktop(켜 둔 상태), IntelliJ(선택)

명령은 저장소 문서를 그대로 따라 하세요.

- [ ] [`.env` 만들기](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#61-처음-한-번) — `JWT_SECRET`을 빠뜨리면 애플리케이션이 뜨지 않습니다
- [ ] [로컬 MySQL 실행](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#62-로컬-mysql) → `healthy`
- [ ] [애플리케이션 실행](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#63-애플리케이션) → `Tomcat started on port 8080`
- [ ] [빌드와 테스트](https://github.com/recall-dev-team/recall-learning/blob/main/docs/DEVELOPMENT_SETUP.md#64-빌드와-테스트) → `BUILD SUCCESSFUL`

## 4. 매일 일하는 순서

| 순서 | 할 일 | 어디서 |
| --- | --- | --- |
| 1 | 오늘 할 일 확인 | Project **My items** View |
| 2 | Issue 만들기 (AI에게 요청 가능) | Issue 템플릿 ✨기능 / 🐛버그 / 🔧작업 |
| 3 | 착수: Status → **In progress** | Project 또는 AI |
| 4 | 브랜치 `feat/42-짧은-설명` | `git switch -c` |
| 5 | 구현·테스트 → 커밋 `feat: 요약 (#42)` → Push | 로컬 |
| 6 | PR 생성, 본문 `Closes #42`(완료) / `Refs #42`(일부) | AI가 초안, **"고민한 점"과 체크리스트는 내가** |
| 7 | **리뷰어 직접 지정** (자동 지정 없음) | PR 오른쪽 Reviewers |
| 8 | CI `빌드와 테스트` 통과 + 승인 1명 + 대화 해결 | PR Conversation 아래 |
| 9 | **Squash and merge** (사람이) | PR 화면 |

라벨·PR 담당자·Project 등록·Done 이동·Issue 종료·브랜치 삭제는 자동입니다.

## 5. AI에게 이렇게 요청하세요

Claude Code·Codex는 **저장소 루트**에서 실행합니다(`AGENTS.md`를 읽음).

```
오늘 내가 할 작업을 정리해줘. 나에게 배정된 Issue·PR, 리뷰 요청, CI 상태를 Priority 순으로.
```
```
<할 일> Issue를 만들어줘. 담당은 나. 완료 조건: <조건>. 애매한 부분만 질문해.
```
```
이슈 #42 작업을 진행해줘. 명세와 완료 조건을 확인하고, 구현·테스트 후 PR 생성까지 하고 보고해줘.
```
```
PR #50을 리뷰해줘. 완료 조건·API 명세·ARCHITECTURE 규칙 기준으로 근거(파일·줄) 있는 문제만.
```
```
내 PR #50의 리뷰 의견을 정리하고, 반영할 것을 수정·테스트·Push한 뒤 각 대화에 답글을 달아줘.
```

AI는 **승인·병합을 하지 않습니다.** AI가 쓴 코드와 PR 설명도 내가 설명할 수 있어야 합니다.

## 6. 꼭 지킬 것

- `main`에 직접 Push·강제 Push 하지 않기 (Ruleset이 막음)
- 비밀번호·토큰·`.env`·개인 연락처·회의 원문·개인의 발언을 커밋·Issue·PR에 쓰지 않기 (공개 저장소)
- 다른 역할의 패키지는 고치지 말고 Issue 댓글로 협의
- 명세의 [제안]·[미결정] 항목은 혼자 정하지 않기

## 7. 막히면

| 증상 | 먼저 볼 곳 |
| --- | --- |
| `gh` 권한 오류 | `gh auth status`, `gh auth refresh -s project` |
| Docker·테스트 실패 | Docker Desktop 실행 여부 |
| 앱이 시작하다 꺼짐 | `.env`의 `JWT_SECRET`(32바이트 이상)과 DB 값 |
| 병합 버튼 비활성 | PR 아래 체크 목록의 빨간 항목 |
| 그 밖에 | [가이드 12. 문제 해결](팀원-온보딩-및-GitHub-협업-가이드#12-문제-해결-및-주의-사항) |
