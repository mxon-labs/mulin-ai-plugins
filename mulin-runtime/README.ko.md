# MuLiN Runtime — AI 앱 연결

*English: [README.md](README.md)*

채팅 앱 **ChatGPT** 와 **Claude Desktop** 이 같은 네트워크에 있는 MuLiN PLC 런타임(PC · top · mio)의 상태를 읽게 한다.
PLC 가 왜 멈췄는지, 변수가 어떻게 움직이는지, 통신이 정상인지 물으면 AI 가 장비에서 찾아 답한다. Claude Code 에서도 된다.

- **기본은 읽기다.** 권한이 있는 계정이면 변수 쓰기와 PLC 실행 · 정지 · 재시작도 된다. 그때마다 대화에서 먼저 묻는다.
- **미리 설정할 것이 없다.** 대화에서 IP 주소를 말하면 된다: *"192.0.2.10 PLC 왜 멈췄어?"*
- **Windows x64** 의 데스크톱 앱에서만 된다. 브라우저나 휴대폰의 ChatGPT · Claude 는 장비에 닿지 못한다. PLC 의
  플랫폼은 가리지 않는다.
- 같은 로컬 네트워크의 장비에만 붙는다.

## 장비

장비마다 장치 설정에 **AI 연결(MCP)** 이 있는 MuLiN Runtime 이 필요하다. 출하 때 켜져 있고, 그 옆의
**로그인 없이 읽기 허용** 도 켜져 있다.

켜 두면 같은 네트워크에서 장비에 닿는 사람은 누구나 변수와 이벤트를 읽을 수 있다. AI 가 읽은 내용은 AI 앱을
운영하는 회사로 나간다. 그러면 안 되는 현장에서는 끈다.

## 받는 파일

[Releases](https://github.com/mxon-labs/mulin-ai-plugins/releases) 에서 받는다. ChatGPT 와 Claude Code 는
`mulin-runtime-<버전>.zip` 을 쓴다. 옮기지 않을 폴더에 푼다. 저장소의 소스에는 장비에 연결하는 프로그램이
없어서 그것만으로는 동작하지 않는다.

## ChatGPT

Windows 용 ChatGPT 앱에서 쓴다. PowerShell 을 열고 아래 두 줄을 실행한다. 경로에는 이 README 가 있는 폴더를 적는다.

```powershell
$codex = "$((Get-AppxPackage OpenAI.Codex).InstallLocation)\app\resources\codex.exe"
& $codex plugin marketplace add "<이 폴더의 경로>"; & $codex plugin add mulin-runtime@mxon-runtime
```

ChatGPT 를 트레이에서까지 완전히 끄고 다시 켠다. 새 대화에서 `@mulin-runtime` 을 고르고 묻는다.

- **갱신**할 때는 같은 줄을 다시 실행한다. ChatGPT 는 복사본을 쓰므로 새 버전을 스스로 알아채지 못한다.
  폴더의 위치가 바뀌었으면 먼저 지운다. 이름이 같은 다른 폴더는 받지 않는다.
- **지울** 때는 ChatGPT 를 먼저 끄고 `& $codex plugin remove mulin-runtime@mxon-runtime` 과
  `& $codex plugin marketplace remove mxon-runtime` 을 실행한다.

ChatGPT 의 설정에 따라, 무언가를 바꾸기 전에 ChatGPT 도 따로 허용을 물을 수 있다.

## Claude Desktop

파일 둘을 설치한다.

1. `mulin-runtime-<버전>.mcpb` 는 장비에 연결한다. 설정 → 확장 프로그램을 열어 파일을 끌어다 놓는다.
2. `mulin-runtime-skills-<버전>.zip` 은 진단하는 방법과 바꾸기 전에 물을 것을 Claude 에게 알려 준다.
   사용자 지정 → 플러그인에서 플러그인 업로드를 골라 파일을 넣는다.

갱신할 때는 새 버전의 파일 둘을 다시 설치한다. 조직이 확장을 막아 둘 수 있다. 거절되면 관리자에게 묻는다.

## Claude Code

```
/plugin marketplace add "<이 폴더의 경로>"
/plugin install mulin-runtime@mxon-runtime
```

`/mcp` 에서 `mulin-runtime` 이 연결됨으로 보이면 된다. 버전마다 달라진 것은 [CHANGELOG.ko.md](CHANGELOG.ko.md) 에 있다.

## 그 밖의 MCP 클라이언트

`connector\mulin-ai-connector.exe` 를 인자 `serve` 와 함께 stdio 서버로 등록한다. DLL 은 같은 폴더에 둔다.

## 로그인

장비가 로그인 없이 읽는 것을 허용하지 않으면 Windows 로그인 창이 뜬다. 장비의 **AI 그룹**에 든 계정을 넣는다.
계정은 장비 관리자가 MuLiN Creator 에서 만든다. 창의 체크 상자를 켜면 다음부터 자동으로 로그인한다.

- 대화에 비밀번호를 적지 않는다. AI 에게는 필요 없다.
- 계정을 바꾸려면 AI 에게 그 장비에 다시 로그인하겠다고 말한다.
- 지우려면 로그아웃하거나 장비를 잊으라고 말한다.

장비와 계정은 이 PC 의 Windows 사용자마다 따로 기억한다. 비밀번호는 Windows 자격 증명 관리자에 저장된다.

장비에 처음 붙을 때는 확인 코드를 장비 화면의 것과 견준다. 나중에 AI 가 장비의 지문이 바뀌었다고 하면,
계속하기 전에 장비부터 확인한다.

## 변수 쓰기와 PLC 실행 · 정지

로그인 없이 읽을 수 있는 장비라도 이 일에는 계정이 있어야 한다. 출하 상태의 AI 그룹은 읽기만 된다. 장비 관리자가
MuLiN Creator 에서 AI 그룹이나 그 계정의 다른 그룹에 **변수 쓰기** 또는 **RUN · STOP · 리셋** 권한을 준다.

- AI 가 무슨 일이 생기는지 먼저 보이고 묻는다. 대화에서 동의하기 전에는 아무 일도 하지 않는다. 동의하기 전에 장비
  이름과 값을 확인한다.
- 설비가 움직일 수 있다. 주변에 사람이 없는지 본다.
- **비상정지가 아니다.** 묻고 답하고 멈추기까지 시간이 걸린다. 설비의 비상정지를 쓴다.
- 장비의 이벤트 로그에 한 일과 계정 이름이 남는다.
- 아예 못 하게 하려면 권한을 주지 않는다. 읽기는 그대로 된다.

## 안 될 때

`connector` 폴더에서 터미널을 열고 장비를 직접 확인한다.

```
mulin-ai-connector.exe probe 192.0.2.10
```

| 결과 | 확인할 것 |
|---|---|
| 이름과 지문이 나온다 | 연결은 된다 |
| 답하는 것이 없다 | 주소, 장비 전원, 이 PC 가 같은 네트워크인지 |
| Runtime 이 돌지 않거나 AI 연결이 꺼져 있다 | Runtime 과 그 장치 설정 |
| 프로그램이 아예 뜨지 않는다 | 보안 프로그램, Windows Smart App Control |

들어 있는 라이브러리의 라이선스는 `connector\LICENSES.txt` 에 있다.
