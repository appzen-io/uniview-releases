# UniView

휴대폰이나 다른 컴퓨터의 브라우저에서 PC 화면을 보고 마우스와 키보드로 조작하는 원격제어 프로그램입니다.

**[Windows용 받기](https://github.com/appzen-io/uniview-releases/releases/latest/download/UniView-Windows-Setup.exe)** (Windows 10 이상, 64비트) · **[Mac용 받기](https://github.com/appzen-io/uniview-releases/releases/latest/download/UniView-Mac.dmg)** (macOS 12 이상)

> **시험판입니다.** 제대로 동작하지 않을 수 있습니다. 무료이고, 한 사람이 PC 한 대를 등록할 수 있습니다.

## 설치하기 전에

설치하고 계정에 추가하면 **그 계정의 주인이 이 PC의 화면을 보고 조작할 수 있습니다.** 지우기 전까지는 PC가 켜져 있는 동안 언제든 접속할 수 있습니다. PC 주인이 허락한 경우에만 설치하세요.

## 설치

**Windows**: 받은 파일을 두 번 누르고 **설치**를 누릅니다. 아직 Microsoft의 개발자 인증을 받지 않아 “Windows의 PC 보호” 창이 나올 수 있습니다. **추가 정보**를 누르고 **실행**을 누릅니다. 백신이 막으면 끄거나 예외로 넣기 전에 [알려 주세요](https://github.com/appzen-io/uniview-releases/issues). 막은 백신의 이름과 표시된 진단명이 있으면 해당 회사에 신고할 수 있습니다.

**Mac**: 받은 파일을 열고 UniView를 **Applications**로 끌어 놓은 뒤 엽니다. 아직 Apple의 확인(공증)을 받지 않아 처음에는 열리지 않습니다. 경고 창을 닫고 **시스템 설정 → 개인정보 보호 및 보안**을 아래로 내려 UniView 옆의 **그래도 열기**를 누르세요. macOS가 물으면 **화면 및 시스템 오디오 녹화**와 **손쉬운 사용**(macOS 27은 **기기 제어 및 데이터 접근**)에서 UniView를 켭니다.

## 시작하기

1. 브라우저가 열리면 **카카오 로그인**을 누르고, 약관에 동의한 뒤 **추가**를 누릅니다.
2. 휴대폰이나 패드에서는 이어서 나오는 QR을 카메라로 찍고 **같은 카카오 계정**으로 로그인합니다. 다른 PC에서는 [uniview.appzen.io/console](https://uniview.appzen.io/console)을 열어 로그인합니다.
3. PC 목록에서 이 PC에 **연결**합니다. 처음 연결하는 기기에서는 이 PC에 나온 6자리 연결 코드를 입력합니다. 알림창이 안 보이면 UniView 아이콘을 누르면 나옵니다.

**전에 패스키로 가입했다면** 카카오 로그인을 바로 누르지 마세요. 새 계정이 만들어져 등록한 PC가 보이지 않습니다. **패스키로 로그인**을 눌러 들어간 뒤 콘솔의 **로그인과 보안**에서 카카오를 연결하면, 그다음부터 카카오로도 로그인할 수 있습니다.

아이콘은 Windows는 오른쪽 아래 트레이(안 보이면 **^**), Mac은 화면 위 메뉴 막대에 있습니다. 누가 조작 중이면 초록색으로 바뀝니다. 로그인할 때마다 저절로 켜지고, 새 버전은 아무도 조작하지 않을 때 저절로 설치됩니다.

## 끊기와 지우기

- **지금 바로 끊기**: 아이콘 → **원격 연결 끊기**
- **잠시 끄기**: 아이콘 → **UniView 끝내기** (다음에 로그인하면 다시 켜집니다)
- **완전히 지우기**: Windows는 **설정 → 앱 → 설치된 앱**에서 UniView를 제거합니다. Mac은 터미널에서 `/Applications/UniView.app/Contents/MacOS/uniview-agent uninstall`을 실행합니다.

## 아직 안 되는 것

Windows에서 잠금 화면, 관리자 확인 창(UAC), 관리자 권한으로 켠 프로그램은 조작할 수 없습니다.

오픈 소스 라이선스는 설치된 폴더의 `licenses.txt`(Mac은 앱 안의 `Contents/Resources`)에 있습니다. 함께 들어 있는 ffmpeg와 x264의 소스는 릴리스의 `ffmpeg-mac-source.tar.xz`, `ffmpeg-windows-source.tar`입니다.
