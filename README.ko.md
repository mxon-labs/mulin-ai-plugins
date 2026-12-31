# MuLiN AI 플러그인

*English: [README.md](README.md)*

AI 앱을 MXOn 의 PLC 플랫폼 [MuLiN](https://www.mxon.co.kr) 에 잇는 공식 플러그인입니다.

| 플러그인 | AI 가 할 수 있는 일 | 받는 길 |
|---|---|---|
| [mulin-creator](mulin-creator) | MuLiN Creator 를 조작합니다 — 래더와 변수 편집, 빌드, 장치에 다운로드 | 이 저장소에서 설치합니다 |
| [mulin-runtime](mulin-runtime) | 로컬 네트워크의 MuLiN PLC 상태를 읽고, 물어본 뒤 제어합니다 | 아직 출시하지 않았습니다 |

## 설치

Claude Code:

```
/plugin marketplace add mxon-labs/mulin-ai-plugins
/plugin install mulin-creator@mxon
```

Codex:

```
codex plugin marketplace add mxon-labs/mulin-ai-plugins
codex plugin add mulin-creator@mxon
```

가장 최근에 출시한 버전이 설치됩니다. `main` 브랜치는 그보다 앞서 있을 수 있고, 아직 출시하지 않은 MuLiN 제품이 필요할 수 있습니다. 플러그인마다 README 와 CHANGELOG 가 있으며, 필요한 MuLiN 버전은 CHANGELOG 에 있습니다.

이 저장소의 옛 이름은 `mulin-creator` 입니다. 옛 이름으로 등록했어도 계속 갱신됩니다.

## 의견

버그와 기능 요청은 [Issues](https://github.com/mxon-labs/mulin-ai-plugins/issues) 에 남겨 주십시오. Pull request 는 받지 않습니다. 보안 취약점은 [SECURITY.md](SECURITY.md) 를 보십시오.

## 라이선스

Proprietary. 저작권은 MXOn Corporation 에 있습니다.
