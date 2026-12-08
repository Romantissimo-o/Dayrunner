# Romantissimo Dayrunner

게임 개발 팀을 위한 Windows용 무료 일감·회의록 도구입니다. 회의록을 쓰면 AI가 일감 후보를 뽑아 주고, 앱을 켜면 오늘 내 일감만 보이고, 끝나면 "해결" 하나를 누릅니다.

- **일감·버그**: 일감 보드, 담당자·마감, 버그 재현 조건과 기대 동작.
- **캘린더·마일스톤**: 일정과 마감을 달력과 마일스톤으로 봅니다.
- **회의록**: 팀원이 같은 회의록을 동시에 고칩니다. **AI 정리**를 누르면 내 PC의 AI 도구(Claude Code·Codex CLI·Gemini CLI)가 결정·논의·미결과 일감 후보를 정리합니다.
- **기획서**: 팀 폴더의 Word·PowerPoint·Excel 기획서를 모아 보고, 바뀐 곳을 일감과 잇습니다.
- **서버가 없습니다.** 팀이 이미 쓰는 클라우드 드라이브(구글 드라이브·OneDrive)의 폴더 하나를 같이 씁니다. 데이터는 그 폴더와 내 PC에만 있습니다.

## 시작하기

자세한 순서는 [사용법](사용법.md)에 있습니다.

1. **팀 폴더 준비(한 사람)**: 구글 드라이브의 공유 드라이브나, 팀원에게 공유한 폴더를 하나 정합니다. 팀원 모두 [Google Drive 데스크톱](https://www.google.com/drive/download/)(또는 OneDrive)으로 이 폴더가 PC에 보여야 합니다.
2. **설치(모두)**: [최신 릴리스](https://github.com/Romantissimo-o/Dayrunner/releases/latest)에서 `Romantissimo-Dayrunner_<버전>_x64-setup.exe`를 받아 실행합니다.
   - 처음 실행하면 Windows SmartScreen이 "Windows의 PC 보호" 창을 띄울 수 있습니다. 코드 서명 인증서가 없는 무료 배포판이라서 나오는 경고입니다. **추가 정보 → 실행**을 누르십시오.
   - 설치는 내 사용자 계정에만 되며(관리자 권한 필요 없음), 시작 메뉴에 Romantissimo Dayrunner가 생깁니다.
3. **팀 만들기(한 사람)**: 앱에서 팀 폴더를 고르고 **여기에 새 팀 만들기**를 누릅니다.
4. **합류(나머지)**: 앱에서 같은 폴더를 고르고 **목록에 내 이름이 없어요**로 합류합니다.

**업데이트**: 새 버전이 나오면 앱 위쪽에 **새 버전이 있습니다 · 업데이트하고 다시 열기**가 뜹니다. 누르면 받아서 설치하고 다시 켜집니다. 업데이트 파일은 서명돼 있어서 앱은 서명이 맞는 파일만 설치합니다.

**제거**: Windows 설정 → 앱 → 설치된 앱 → Romantissimo Dayrunner → 제거. 팀 폴더의 데이터는 지워지지 않습니다.

### 요구 사항

- Windows 10 또는 11 (64비트)
- Microsoft Edge WebView2 런타임. Windows 11에는 기본으로 들어 있고, 없으면 설치 파일이 받아서 설치합니다.
- 팀이 같이 쓰는 클라우드 드라이브 폴더(구글 드라이브 또는 OneDrive)
- AI 정리를 쓰는 사람만: Claude Code·Codex CLI·Gemini CLI 중 하나(각자 자기 계정·구독)

## 버그 신고·건의

[Issues](https://github.com/Romantissimo-o/Dayrunner/issues)에 남겨 주십시오. 버전(설치된 앱 목록), Windows 버전, 드라이브 종류(구글 드라이브·OneDrive), 재현 순서를 적어 주시면 도움이 됩니다.
무료로 배포하는 소프트웨어라 답변이나 수정 시점은 보장하지 않습니다.

## 라이선스

Romantissimo Dayrunner는 Romantissimo Inc.가 만든 **무료 소프트웨어(프리웨어)** 입니다. 소스 코드는 공개하지 않습니다.
개인 용도와 상업 용도 모두 무료로 쓸 수 있고, 앱으로 만든 기록의 권리는 팀에 있습니다.
판매와 다른 곳에 올려 재배포하는 것은 허락하지 않습니다. 자세한 내용은 [EULA.txt](EULA.txt)를 보십시오.

들어 있는 오픈소스 구성 요소와 그 라이선스는 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)에 있습니다.

---

## English

Romantissimo Dayrunner is a free Windows task and meeting-notes tool for game development teams. There is no server: the team shares one folder on the cloud drive it already uses (Google Drive or OneDrive). Meeting notes can be edited together live, and **AI 정리** (AI summary) runs your own AI tool (Claude Code, Codex CLI or Gemini CLI) to turn a meeting into task suggestions.

- **Install:** download `Romantissimo-Dayrunner_<version>_x64-setup.exe` from the [latest release](https://github.com/Romantissimo-o/Dayrunner/releases/latest) and run it. If SmartScreen warns about an unknown publisher (the build is not code-signed), click **More info → Run anyway**.
- **Team:** one person picks a shared drive folder and creates the team; the others pick the same folder and join.
- **Updates:** the app shows **새 버전이 있습니다 · 업데이트하고 다시 열기** (a new version is available · update and reopen) when a release is out; updates are signature-checked.
- **Requirements:** Windows 10/11 x64, WebView2 runtime, a shared Google Drive or OneDrive folder.
- **License:** proprietary freeware by Romantissimo Inc., free for personal and commercial use; see [EULA.txt](EULA.txt) and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). The UI is Korean only.
- **Issues:** [GitHub Issues](https://github.com/Romantissimo-o/Dayrunner/issues).
