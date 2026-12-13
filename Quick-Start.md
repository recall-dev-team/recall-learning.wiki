# Quick Start

> 첫날 개발을 시작하는 데 필요한 것만 모았습니다. 자세한 방법은 [팀원 온보딩 및 GitHub 협업 가이드](팀원-온보딩-및-GitHub-협업-가이드)를 보세요. 이미 해 둔 단계는 건너뜁니다.

## 1. 계정과 권한

- [ ] [recall-dev-team](https://github.com/recall-dev-team) 초대 수락
- [ ] `gh` 설치: Windows `winget install --id GitHub.cli -e` / macOS `brew install gh`
- [ ] 로그인과 Project 권한

```bash
gh auth login                  # GitHub.com → HTTPS → 브라우저 로그인
gh auth refresh -s project     # Projects 권한
gh project view 1 --owner recall-dev-team
```

`gh: command not found`면 터미널·IDE를 다시 엽니다. 토큰은 공유하지 않습니다.

## 2. 저장소와 이메일

```bash
gh repo clone recall-dev-team/recall-learning
cd recall-learning
git config user.email "숫자+아이디@users.noreply.github.com"   # GitHub Settings → Emails에서 확인
```

공개 저장소라서 개인 이메일 대신 noreply 주소를 씁니다.

## 3. 로컬 실행

JDK 21과 Docker Desktop을 켠 상태에서 [README의 로컬 실행](https://github.com/recall-dev-team/recall-learning/blob/main/README.md#로컬-실행)을 따라 합니다.

- `.env`의 `JWT_SECRET`을 빠뜨리면 애플리케이션이 뜨지 않습니다.
- API를 직접 불러 보려면 개발용 로그인 `POST /dev/login`으로 토큰을 받습니다.

## 4. 매일 일하는 순서

| 순서 | 할 일 | 어디서 |
| --- | --- | --- |
| 1 | 오늘 할 일 확인 | Project **My items** View |
| 2 | Issue 만들기 (AI에게 요청 가능) | Issue 템플릿 ✨기능 / 🐛버그 / 🔧작업 |
| 3 | 등록된 범위 확인 후 착수: Status → In progress | Project 또는 AI |
| 4 | 브랜치 `feat/42-짧은-설명` | `git switch -c` |
| 5 | 구현·테스트 → 결과 확인 → 커밋 `feat: 요약 (#42)` → Push | 로컬 |
| 6 | PR 생성, 본문 `Closes #42`(완료) / `Refs #42`(일부) | AI가 초안, "고민한 점"과 체크리스트는 내가 |
| 7 | 리뷰어 직접 지정 | PR 오른쪽 Reviewers |
| 8 | CI `빌드와 테스트` 통과 + 승인 1명 + 대화 해결 | PR Conversation 아래 |
| 9 | Squash and merge (사람이) | PR 화면 |

라벨, PR 담당자, Project 등록, Done 이동, Issue 종료, 브랜치 삭제는 자동입니다.

## 5. AI에게 이렇게 요청하세요

Claude Code·Codex는 저장소 루트에서 실행합니다. AI는 Issue를 만든 뒤와 커밋하기 전에 멈추고 확인을 받습니다.

```
<할 일> Issue를 만들어줘. 담당은 나. 완료 조건: <조건>. 애매한 부분만 질문해.
```
```
이슈 #42 작업을 진행해줘. 명세와 완료 조건을 확인하고, 구현과 테스트가 끝나면 커밋 전에 보고해줘.
```
```
확인했어. 커밋하고 PR 만들어줘.
```
```
PR #50을 리뷰해줘. 완료 조건·API_SPEC·DOMAIN_RULES·CONVENTIONS 기준으로 근거(파일·줄) 있는 문제만.
```

AI는 승인·병합을 하지 않습니다. AI가 쓴 코드와 PR 설명도 내가 설명할 수 있어야 합니다. 더 많은 예: [바로 쓰는 프롬프트](팀원-온보딩-및-GitHub-협업-가이드#바로-쓰는-프롬프트)

## 6. 꼭 지킬 것

- `main`에 직접 Push하거나 강제 Push하지 않기
- 비밀번호·토큰·`.env`·개인 연락처·회의 원문을 커밋·Issue·PR에 쓰지 않기 (공개 저장소)
- 다른 담당자의 패키지는 고치지 말고 Issue 댓글로 협의
- 문서와 코드에 없는 규칙은 혼자 정하지 말고 Issue에서 동의받기

## 7. 막히면

| 증상 | 먼저 볼 곳 |
| --- | --- |
| `gh` 권한 오류 | `gh auth status`, `gh auth refresh -s project` |
| 앱이 시작하다 꺼짐 | `.env`의 `JWT_SECRET`(32바이트 이상)과 DB 값 |
| Docker·테스트 실패 | Docker Desktop 실행 여부 |
| 병합 버튼 비활성 | PR 아래 체크 목록의 빨간 항목 |
| 그 밖에 | [문제 해결](팀원-온보딩-및-GitHub-협업-가이드#문제-해결) |
