# LabVIEW 검사 도구 (lvci)

LabVIEW 프로젝트를 단추 하나로 검사하고, Git 커밋 사이에 바뀐 VI를 이미지로 비교하는 Windows 앱입니다. 이 저장소에는 설치 파일만 올립니다.

**지금은 시험판입니다.** 중요한 프로젝트는 먼저 백업하거나 커밋한 뒤에 써 주세요.

## 할 수 있는 일

- **MassCompile**: 깨진 VI와 찾지 못한 subVI를 찾습니다.
- **VI Analyzer**: 코딩 규칙과 오류 처리 등을 검사합니다.
- **Snapshots**: 프런트 패널과 블록 다이어그램을 이미지로 저장하고, 커밋 2개를 골라 비교합니다.
- **AI에게 묻기(선택)**: 검사 결과의 설명과 고치는 법을 물어봅니다. AI를 쓰지 않아도 검사는 모두 됩니다.

검사는 프로젝트의 복사본에서 하므로 원본 VI를 바꾸지 않습니다.

## 필요한 프로그램

- Windows 11 (64비트)
- LabVIEW 2020 SP1 (**32비트**)와 LabVIEW CLI
- VI Analyzer Toolkit (LabVIEW 2020 32비트용)
- Git for Windows

## 세 가지 버전

같은 앱을 다른 언어로 만든 것입니다. 기능과 쓰는 법이 같으니 하나만 설치하면 됩니다. 비교해 보려고 함께 설치해도 되지만, 한 번에 하나만 켜서 검사해 주세요.

| 버전 | 설치 파일 | 시작 메뉴의 이름 | 앱 폴더 |
|---|---|---|---|
| Python | `lvci-python-setup-<버전>.exe` | LabVIEW 검사 도구 (lvci) | `%LOCALAPPDATA%\Programs\lvci-gui` |
| WPF (C#) | `lvci-csharp-wpf-setup-<버전>.exe` | LabVIEW 검사 도구 (WPF) | `%LOCALAPPDATA%\Programs\lvci-wpf` |
| Qt (C++) | `lvci-qt-setup-<버전>.exe` | LabVIEW 검사 도구 (Qt) | `%LOCALAPPDATA%\Programs\lvci-qt` |

## 설치

1. [Releases](https://github.com/SoloDev13/LVCI_GUI_Release/releases)에서 가장 위에 있는 릴리스를 열어 위 표의 설치 파일 가운데 하나를 받습니다. exe를 받지 못하는 PC에서는 같은 이름의 zip을 받아 압축을 풉니다.
2. 실행해서 설치합니다. 관리자 권한은 필요 없습니다. 서명하지 않은 프로그램이라 Windows가 경고할 수 있습니다.
3. LabVIEW의 **Tools → Options → VI Server**에서 TCP/IP(포트 3363)와 ActiveX를 켜고, Machine Access에 `localhost`와 `127.0.0.1`을 허용한 뒤 LabVIEW를 다시 시작합니다.
4. 시작 메뉴의 **간단 매뉴얼**을 보고 시작합니다. 자세한 내용은 상세 매뉴얼에 있습니다.

받은 파일이 맞는지 확인하려면 PowerShell에서 아래 명령의 결과를 릴리스에 적힌 해시와 견줍니다.

```powershell
Get-FileHash .\<받은 파일>
```

### 설치할 때 PC에서 바뀌는 것

- 위 표의 앱 폴더에 앱과 매뉴얼을 설치합니다.
- `C:\LV\tools\lvci`에 명령줄 도구를 복사하고, 이 폴더를 사용자 PATH에 더합니다.
- Git의 전역 ignore와 attributes가 비어 있으면 LabVIEW용으로 지정합니다. 이미 쓰는 설정은 바꾸지 않습니다.

앱을 제거해도 `C:\LV\tools\lvci`, PATH, Git 설정은 남습니다.

## AI를 쓰면 전송되는 것

앱 자체는 인터넷에 접속하지 않습니다. AI를 골라서 쓰면 PC에 설치된 그 AI 프로그램이 검사 결과, 질문, 프로젝트에서 읽은 파일(다이어그램 이미지 포함)을 그 회사의 서버로 보냅니다. Ollama는 PC 안에서만 처리합니다. 회사 프로젝트라면 보안 정책을 먼저 확인하세요.

## 문제 알리기

[Issues](https://github.com/SoloDev13/LVCI_GUI_Release/issues)에 아래 내용을 적어 주세요.

- 쓴 앱(Python, WPF, Qt)과 버전, Windows 버전
- 무엇을 눌렀고 어떻게 됐는지
- 앱 아래쪽 로그의 오류 부분

**Issues는 누구나 볼 수 있습니다.** 회사 VI나 다이어그램 화면, 프로젝트 이름, 폴더 경로는 지우고 올려 주세요.
