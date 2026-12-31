# MuLiN AI Plugins

*한국어: [README.ko.md](README.ko.md)*

Official plugins that connect AI apps to [MuLiN](https://www.mxon.co.kr), the PLC platform of MXOn Corporation.

| Plugin | What the AI can do | How to get it |
|---|---|---|
| [mulin-creator](mulin-creator) | Operate MuLiN Creator — edit ladder and variables, build, and download to the device | Install it from this repository |
| [mulin-runtime](mulin-runtime) | Read the state of MuLiN PLC runtimes on the local network, and control them after asking | Not released yet |

## Install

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

You get the latest released version. The `main` branch can be ahead of it and may need a MuLiN product that is not released yet. Each plugin has its own README and CHANGELOG; the CHANGELOG names the MuLiN version it needs.

This repository was named `mulin-creator` before. If you registered it under that name, updates keep working.

## Feedback

Report bugs and request features in [Issues](https://github.com/mxon-labs/mulin-ai-plugins/issues). We do not accept pull requests. To report a vulnerability, see [SECURITY.md](SECURITY.md).

## License

Proprietary. Copyright MXOn Corporation.
