# MuLiN Runtime — Connecting an AI App

*한국어: [README.ko.md](README.ko.md)*

This lets the chat apps **ChatGPT** and **Claude Desktop** read the state of MuLiN PLC runtimes (PC, top, mio) on your local
network. Ask why a PLC stopped, what a variable is doing, or whether communication is
healthy, and the AI looks it up in the device. Claude Code works too.

- **Reads by default.** With an account that is allowed to, it can also write variables and
  start, stop or restart the PLC — and asks you in the conversation each time.
- **Nothing to set up first.** Give the IP address in the conversation:
  *"Why did the PLC at 192.0.2.10 stop?"*
- Runs on **Windows x64**, in the desktop app only. ChatGPT and Claude in a browser or on a phone
  cannot reach the devices. The PLC can be on any platform.
- Reaches devices on the same local network only.

## The device

Each device needs a MuLiN Runtime that has **AI Access (MCP)** in its device settings. It is
on as shipped, and so is **Allow reading without sign-in** next to it.

While it is on, everyone on the same network who can reach the device can read its variables
and events. What the AI reads is sent to the company that runs the AI app. Turn it off where
that is not acceptable.

## The files

Download them from [Releases](https://github.com/mxon-labs/mulin-ai-plugins/releases). ChatGPT and Claude Code
use `mulin-runtime-<version>.zip`: unpack it to a folder that stays where it is. The source in the
repository does not have the program that makes the connection, so it does not work by itself.

## ChatGPT

Use the ChatGPT app for Windows. Open PowerShell and run these two lines, with the path of the
folder that holds this README:

```powershell
$codex = "$((Get-AppxPackage OpenAI.Codex).InstallLocation)\app\resources\codex.exe"
& $codex plugin marketplace add "<path of this folder>"; & $codex plugin add mulin-runtime@mxon-runtime
```

Quit ChatGPT completely, also from the system tray, and start it again. In a new chat type
`@mulin-runtime` and ask your question.

- **To update**, run the same lines again. ChatGPT keeps its own copy and does not notice a new version.
  If the folder has moved, remove it first; ChatGPT refuses a second folder with the same name.
- **To remove**, quit ChatGPT first, then run `& $codex plugin remove mulin-runtime@mxon-runtime`
  and `& $codex plugin marketplace remove mxon-runtime`.

Depending on its settings, ChatGPT may ask for approval as well before it changes something.

## Claude Desktop

Install two files:

1. `mulin-runtime-<version>.mcpb` makes the connection. Open Settings → Extensions and drop the
   file there.
2. `mulin-runtime-skills-<version>.zip` teaches Claude how to diagnose and what to ask before it
   changes something. Open Customize → Plugins, choose to upload a plugin, and pick the file.

To update, install both files of the new version. An organization can block extensions; ask your
administrator if the file is refused.

## Claude Code

```
/plugin marketplace add "<path of this folder>"
/plugin install mulin-runtime@mxon-runtime
```

Check with `/mcp`: `mulin-runtime` should show as connected. What changed in a new version is in
[CHANGELOG.md](CHANGELOG.md).

## Other MCP clients

Register `connector\mulin-ai-connector.exe` with the argument `serve` as a stdio server. Keep the
DLL files next to it.

## Signing in

If a device does not allow reading without sign-in, a Windows sign-in window opens. Enter an
account that belongs to the **AI group** of the device; the device administrator creates it
in MuLiN Creator. Tick the check box in that window to sign in automatically from then on.

- Never type a password into the conversation. The AI does not need it.
- To change the account, ask the AI to sign in to the device again.
- To remove it, ask the AI to sign out, or to forget the device.

The devices and accounts are remembered per Windows user on this PC. Passwords are kept in
Windows Credential Manager.

The first time you connect to a device, compare the confirmation code with the one the
device shows. If the AI later says that the fingerprint of the device changed, check the
device itself before going on.

## Writing variables and starting or stopping the PLC

This needs an account, even on a device that can be read without one. As shipped, the AI group
can only read. The device administrator gives **Write variables** or **RUN / STOP / Reset** to
the AI group, or to another group of that account, in MuLiN Creator.

- The AI first shows what would happen and asks. Nothing is done until you agree in the
  conversation. Check the device name and the values before you do.
- Machines can move. Make sure that nobody is in the way.
- **It is not an emergency stop.** Stopping takes a question, an answer and some seconds. Use the
  emergency stop of the machine.
- The device records each of these actions with the account name in its event log.
- To rule it out altogether, do not give the permissions. Reading still works.

## When it doesn't work

Open a terminal in the `connector` folder and look at the device directly:

```
mulin-ai-connector.exe probe 192.0.2.10
```

| Result | What to check |
|---|---|
| Name and fingerprint | The connection works |
| Nothing answers | The address, the power of the device, and that this PC is on the same network |
| The Runtime is not running, or AI Access (MCP) is off | The Runtime and its device settings |
| The program itself does not start | Security software, or Windows Smart App Control |

Licenses of the libraries it contains are in `connector\LICENSES.txt`.
