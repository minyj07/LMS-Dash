# LMS Dash — 순천향대 e-class 비공식 대시보드

순천향대 e-class(Canvas LMS + LearningX)의 **마감 임박 과제, 봐야 할 강의 동영상, 공지**를 한눈에 보여주는 앱입니다.
**Windows · macOS · Android · iPhone** 앱이 있습니다. LearningX 앱이 불편해서 만든 개인 프로젝트이며, 학교 공식 앱이 아닙니다.

<p>
<img src="screenshots/desktop-dashboard.png" width="560" alt="Windows 대시보드">
<img src="screenshots/mobile-home.png" width="200" alt="Android 홈">
</p>

## 다운로드

**[기기별 다운로드와 Android 비공개 테스트](https://lms.dhthsehths.app/#download)**

| 기기 | 파일 | 설명 |
| --- | --- | --- |
| Windows | `LMSDash-Setup-<버전>.exe` | 설치판 (권장). 알림·자동 실행·자동 업데이트가 가장 잘 동작 |
| Windows | `LMSDash-<버전>-portable.exe` | 설치 없이 바로 실행 |
| macOS (Apple 칩) | `LMSDash-<버전>-mac-arm64.dmg` | Apple 메뉴 → 이 Mac에 관하여에 "칩: Apple M…" 이라고 나오는 맥 (2020년 말 이후 대부분) |
| macOS (Intel) | `LMSDash-<버전>-mac-x64.dmg` | "프로세서: Intel …" 이라고 나오는 맥 (Apple 칩 맥에서도 실행은 됨) |
| Android | Google Play 비공개 테스트 | [그룹 가입](https://groups.google.com/g/sch-lms-dash-beta/about) → [테스트 참여](https://play.google.com/apps/testing/io.github.minyj07.lmsdash) → [Play 스토어에서 설치](https://play.google.com/store/apps/details?id=io.github.minyj07.lmsdash) |
| iPhone·iPad | App Store | [App Store에서 설치](https://apps.apple.com/kr/app/lms-dash/id6850060911) — 대한민국, iOS·iPadOS 16.4 이상 |

- **Windows**: 코드 서명이 없어서 처음 실행할 때 "Windows의 PC 보호" 창이 뜰 수 있습니다 → **추가 정보 → 실행**
- **macOS**: dmg 를 열고 LMS Dash 를 Applications 폴더로 끌어 놓습니다. Apple 개발자 서명이 없어서 처음 열 때 "확인되지 않은 개발자" 경고가 뜹니다.
  - **시스템 설정 → 개인정보 보호 및 보안** 맨 아래의 **"그래도 열기"** 를 누른 뒤 다시 열면 됩니다 (처음 한 번만).
  - 자동 로그인을 켜면 키체인 접근을 묻는 창이 뜰 수 있어요 → **"항상 허용"**
- **Android**는 대한민국에서 비공개 테스트에 참여할 수 있습니다. 휴대폰의 Play 스토어와 같은 Google 계정으로 그룹에 가입하고 테스트 참여 페이지에서 ‘테스터 되기’를 누르세요. 가입 직후 앱이 보이지 않으면 [참여 안내](https://lms.dhthsehths.app/#beta-guide)를 확인하세요.
- 기존 APK를 계속 쓰려면 앱 안에서 업데이트를 확인하세요. [앱 서명](https://developer.android.com/google/play/app-updates?hl=ko)이 달라 Play 설치가 막히면 같은 계정으로 테스트에 참여해 설치 페이지가 보이는지 확인하고, 필요한 파일과 작성 중인 내용을 따로 저장하세요. 그 뒤 기존 앱을 삭제하고 Play에서 다시 설치할 수 있습니다. 학교에 제출한 기록은 남지만 기기의 로그인 정보·설정과 앱 전용 파일은 사라질 수 있습니다. [전환 안내](https://lms.dhthsehths.app/#faq-apk)
- **iPhone·iPad**는 대한민국 [App Store](https://apps.apple.com/kr/app/lms-dash/id6850060911)에서 무료로 설치합니다. PC의 Sideloadly·AltStore로 시험판을 설치해 쓰고 있다면 필요한 파일을 따로 저장한 뒤 시험판을 지우고 App Store에서 설치하세요. 학교에 제출한 기록은 남지만 기기의 로그인 정보·설정과 앱 전용 파일은 사라질 수 있습니다.
- 설치한 뒤에는 앱이 알아서 업데이트합니다 (Windows·macOS 는 창을 숨겨 두었거나 자리를 비웠을 때, Android Play 버전은 Google Play, iPhone·iPad 는 App Store에서 업데이트).
- 릴리스 페이지의 "Source code" 파일은 GitHub 이 자동으로 붙이는 것으로, 이 안내 문서만 들어 있습니다.

## 데스크톱 1.15.2 업데이트

[다운로드 페이지](https://lms.dhthsehths.app/#download)에서 Windows 설치판·포터블 또는 Mac용 앱을 받으세요. 기존 사용자는 **설정 → 업데이트**에서 [1.15.2 버전](https://github.com/minyj07/LMS-Dash/releases/tag/v1.15.2)을 받을 수 있습니다.

- 1.15.2에서 이름이 한글인 첨부파일을 받거나, 받다가 취소할 때 오류 창이 뜨고 멈추던 문제를 고쳤습니다. 종합정보에서 활동보고서 사진을 열거나 사진·증빙 파일을 올릴 때 늘 실패로 나오던 문제도 고쳤습니다.
- 1.15.1에서 설치 파일이 Windows와 Mac 모두 20MB 넘게 작아졌습니다. Windows의 AI 연결 프로그램은 설치 파일에서 빼고 처음 연결할 때만 앱이 받습니다. 이미 연결한 AI 앱은 앱이 자동으로 옮기며, 알림이 뜨면 AI 앱을 다시 실행하세요.
- 강의자료실에서 PDF가 아닌 파일(py·csv·docx 등)을 받지 못하던 문제를 고쳤습니다. 교수님이 보기만 허용한 영상은 받을 수 없다고 안내하며, 학교 플레이어의 **보기**로 시청하세요.
- 사이드바에 LMS 쪽지와 학교 웹메일을 나란히 두었고, 종합정보 첫 화면에서 메뉴를 검색할 수 있습니다. 외박 신청은 **지난 신청 그대로 쓰기**로 지난 내용을 채운 뒤 직접 확인하고 보내세요.
- Mac에서 AI 연결을 설치한 뒤 앱을 눌러도 창이 뜨지 않거나 Dock에 LMS Dash가 하나 더 보이던 문제는 1.14.2에서 고쳤습니다.
- **설정 → AI 연결**에서 Claude Desktop, Codex, Antigravity 중 원하는 앱 옆의 **설치**를 누른 뒤 해당 앱을 다시 실행하세요. ‘미설치’는 그 앱에 LMS Dash 연결이 아직 없다는 뜻입니다.
- 연결한 앱은 과목별 할 일 수와 과제·강의의 기한, 완료 상태를 확인할 수 있습니다. 1.15.0부터는 공지·강의자료실 글과 LMS Dash로 받은 강의자료 파일(PDF·Word·PowerPoint·Excel·한글 hwpx·텍스트)의 글자도 읽을 수 있습니다. 종합정보 자료는 공유하지 않습니다. 이미 연결한 앱은 한 번 다시 실행하세요. 읽기 전용이며 **설정 → AI 연결 → 해제**에서 앱별로 접근을 중지할 수 있습니다.
- 사이드바에서 **종합정보**를 누르면 현재 로그인한 e-class 계정으로 접속합니다. 비밀번호를 저장하지 않아도 직접 로그인한 세션에서 사용할 수 있습니다. 비밀번호를 사용할 수 없으면 학교 포털 세션(SSO)을 사용합니다. 학교가 요청할 때만 문자 인증번호를 입력하세요.
- 수강신청 확인서와 시간표에서 정규학기를 먼저 제안합니다. 계절학기를 수강했다면 학기를 바꾸세요. OZ 문서는 열기 직전에 계정과 대상을 다시 확인합니다.

## 기존 모바일 업데이트

- 모바일 0.9.3은 로그인 입력칸이 키보드에 가려지는 문제와 종합정보 문서 열기를 수정한 무선 업데이트입니다. 0.9.0~0.9.2 설치본에서 인터넷에 연결해 앱을 연 뒤 다운로드가 끝나면 다시 실행하세요. 앱 안의 코드 버전과 기기 설정에 표시되는 설치 버전은 다를 수 있습니다.

## 주요 기능

- **앱 자체 로그인** (학번·비밀번호, 자동 로그인) — 비밀번호는 기기에만 암호화해 저장
  - 다른 Canvas LMS 학교도 사용 가능 (학교 로그인 페이지에서 직접 로그인)
- **대시보드**: 24시간 내 마감, 이번 주 마감, 봐야 할 동영상, 미제출 과제를 한눈에
- **할 일**: 오늘 / 내일 / 이번 주 / 다음 주로 묶은 목록, 필터와 검색, 지각 제출 가능 항목 표시
- **동영상 출석 현황**: 출석 인정 기간, 진도율, 출석/지각/결석 상태. 아직 열리지 않은 주차는 "○월 ○일 열림"으로 표시
- **과목 메뉴를 앱 화면으로**: 공지·과제·시험·수업 계획서·토론·성적·파일·주차 학습·출결·강의자료실을 LMS 웹 화면 없이 바로
- **공지사항을 앱 안에서 읽기** (LMS 에도 읽음 표시), 첨부파일 받기
- **강의자료 모아보기**와 받기 — 자료 이름 그대로 과목별 폴더에 저장, "모두 받기"
- **마감 알림**: 아직 안 한 항목의 마감 하루 전·3시간 전 (시간 선택 가능)
- **쪽지**: LMS 받은 편지함 읽기·답장, 과목 화면에서 교수님께 바로 쪽지
- **휴대폰 캘린더 연동** (Android·iPhone): 삼성 캘린더·iPhone 캘린더에 마감 일정 넣기
- **자동 업데이트**: 새 버전을 알아서 받아 방해되지 않을 때 설치
- 동영상 시청·과제 제출은 앱 안의 LMS 화면에서 로그인된 상태로 (출석 정상 기록)
- 주간 캘린더, 과목별 화면, 완료 표시·숨기기, 라이트/다크 테마

<p>
<img src="screenshots/mobile-todo.png" width="200" alt="Android 할 일">
<img src="screenshots/mobile-course.png" width="200" alt="Android 과목 메뉴">
<img src="screenshots/mobile-resources.png" width="200" alt="Android 강의자료">
<img src="screenshots/mobile-notices.png" width="200" alt="Android 공지">
</p>

## 개인정보

개발자 서버는 앱 업데이트 파일과 설치 파일을 내려 주는 일만 하며, 학번·비밀번호·LMS 정보는 받지 않습니다. 학교 로그인 정보는 학교 서버에서만 확인합니다. PC에서 직접 연결한 AI 앱이 읽은 할 일은 해당 서비스로 전송될 수 있습니다.
앱에는 사용 통계·광고·추적 기능이 없습니다 (서버에는 일반 웹사이트처럼 접속 기록이 남을 수 있고, 홈페이지 방문 통계는 쿠키 없는 Cloudflare Web Analytics 로 봅니다). 자세한 내용은 **[개인정보 처리방침](PRIVACY.md)** 을 보세요.

## 이용 약관

무료로 설치해 쓸 수 있는 비공개 소스 소프트웨어입니다. 수정·재배포·판매는 할 수 없습니다. → **[이용 약관 (라이선스)](LICENSE.md)**

과제 마감·출석 정보가 항상 정확하다는 보장은 없으니, 중요한 일정은 학교 LMS 에서도 꼭 확인하세요.

## 문의

버그 제보, 건의, 개인정보 관련 문의: **[minyj07@sch.ac.kr](mailto:minyj07@sch.ac.kr)**
보안 취약점은 공개 이슈 대신 메일로 알려 주세요 → **[SECURITY.md](SECURITY.md)**
