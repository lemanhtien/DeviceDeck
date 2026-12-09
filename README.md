<p align="center">
  <img src="icon.png" width="128" height="128" alt="Device Deck app icon">
</p>

<h1 align="center">Device Deck</h1>

<p align="center">
  A Mac app for watching and driving iOS Simulators, real iPhones and Android emulators,<br>
  with an MCP server so your coding agent can work on the same devices.
</p>

<p align="center">
  <a href="https://github.com/lemanhtien/DeviceDeck/releases/latest"><b>Download</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#connect-an-agent">Connect an agent</a> ·
  <a href="#what-works-where">What works where</a>
</p>

## Install

1. Download `DeviceDeck.zip` from the [latest release](https://github.com/lemanhtien/DeviceDeck/releases/latest),
   unzip it and move **Device Deck** to Applications. The app is signed and notarized.
2. Open it and pick a device in the sidebar.

Requires macOS 26 on Apple silicon. Simulators need Xcode; Android emulators need the Android SDK.

## Features

- **For coding agents (MCP):** an agent reads the screen as an accessibility tree, taps a control by its
  label, enters text, launches apps, and checks the result with a screenshot or the logs. It can record
  the screen and have the recording checked for hitches, flashes and blank frames.
- **For you:** click, swipe and type on the live device screen from the Mac, with the usual buttons,
  rotation, screenshots and recordings.
- **Canvases:** put several simulators and emulators side by side in one window, all live at once. Drag,
  resize and zoom them, and control each one in place.
- **Simulators without Xcode's UI:** create, start, shut down and delete iOS Simulators from the sidebar.
- **Network:** record an app's HTTP(S) requests, slow the connection down or cut it, export HAR.
- **Safe on a real iPhone:** risky agent actions, such as installing an app, wait for your approval.
- **View inspection:** browse an app's view hierarchy in 3D and edit view properties live. The app
  being inspected must include [LookinServer](https://github.com/QMUI/LookinServer).

## Connect an agent

Device Deck's MCP server works with any MCP client: a stdio server whose command is
`/Applications/Device Deck.app/Contents/Helpers/devicedeck` with the argument `mcp`.

The easiest way is **Settings › Agents › Connect an Agent** in the app (or `devicedeck connect --list`
in Terminal). It shows what it will change before writing anything.

**Claude Code**
```sh
claude mcp add --scope user devicedeck -- "/Applications/Device Deck.app/Contents/Helpers/devicedeck" mcp
```

**Codex** (`~/.codex/config.toml`)
```toml
[mcp_servers.devicedeck]
command = "/Applications/Device Deck.app/Contents/Helpers/devicedeck"
args = ["mcp"]
```

**Cursor** (`~/.cursor/mcp.json`), and most other MCP clients
```json
{
  "mcpServers": {
    "devicedeck": {
      "command": "/Applications/Device Deck.app/Contents/Helpers/devicedeck",
      "args": ["mcp"]
    }
  }
}
```

Gemini CLI, VS Code with GitHub Copilot, Claude Desktop and Zed are set up from the same Settings pane.

### MCP only, without the app

If you don't need the window, install just the MCP server: download
`devicedeck-mcp-<version>-macos-arm64.zip` from the
[latest release](https://github.com/lemanhtien/DeviceDeck/releases/latest), unzip it anywhere, and
point your agent at it:

```sh
/path/to/devicedeck-mcp/bin/devicedeck connect --list
```

It is the same server the app carries, signed and notarized. `bin/devicedeck doctor` checks the setup.
Approvals happen in the app, so without it risky actions on a real iPhone are refused; simulators and
emulators are not affected.

## What works where

| Feature | iOS Simulator | Real iPhone | Android emulator |
| --- | --- | --- | --- |
| Screen control, screenshots and logs | Yes | Yes | Yes |
| Network capture | Yes | No | Yes |
| Separate device window | Yes | No | Yes |

To use a real iPhone, pair it with your Mac and enable Developer Mode.

## Notes

- Simulators need Xcode. Android emulators need the Android SDK (emulator and platform-tools).
- View inspection needs [LookinServer](https://github.com/QMUI/LookinServer) in your app (debug builds).
- Network capture works on simulators and emulators. It installs Device Deck's own local certificate
  authority on the simulator or emulator being captured.
- Real Android phones are not supported.

## Acknowledgements

Device Deck builds on these open-source projects:

- [idevice](https://github.com/jkcoxson/idevice) (MIT): talking to real iPhones.
- [idb](https://github.com/facebook/idb) (MIT): simulator input and accessibility code is adapted from it.
- [AXe](https://github.com/cameroncooke/AXe) (MIT): the iPhone Duo hinge control is adapted from it.
- [scrcpy](https://github.com/Genymobile/scrcpy) (Apache-2.0): its server is bundled for Android screen
  and input.
- [LookinServer](https://github.com/QMUI/LookinServer): Device Deck speaks its protocol for view inspection.
- [Sparkle](https://sparkle-project.org) (MIT): app updates.
- Rust crates including [tokio](https://tokio.rs), [rustls](https://github.com/rustls/rustls) and
  [h2](https://github.com/hyperium/h2).

## Licence

Free to use, for personal or commercial work. Not open source; see [LICENSE.md](LICENSE.md).
