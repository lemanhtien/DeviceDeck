<p align="center">
  <img src="icon.png" width="128" height="128" alt="Device Deck app icon">
</p>

<h1 align="center">Device Deck</h1>

<p align="center">
  See and control iOS Simulators, real iPhones and Android emulators from your Mac,<br>
  and let your coding agent use the same devices through an MCP server.
</p>

<p align="center">
  <a href="https://github.com/lemanhtien/DeviceDeck/releases/latest"><b>Download</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#connect-an-agent">Connect an agent</a> ·
  <a href="#what-works-where">What works where</a>
</p>

Device Deck is a macOS app. It shows a device's screen in a window, lets you click, scroll and type on
it, and keeps the tools you need while building an app next to it. Everything the app can do is also
available to AI coding agents (Claude Code, Codex, Cursor…) as MCP tools.

## Install

1. Download `DeviceDeck.zip` from the [latest release](https://github.com/lemanhtien/DeviceDeck/releases/latest),
   unzip it and move **Device Deck** to Applications. The app is signed and notarized.
2. Open it and pick a device in the sidebar.

Requires macOS 26 on Apple silicon. Simulators need Xcode; Android emulators need the Android SDK.

## Features

### MCP server for coding agents

- **89 tools**: read the screen as an accessibility tree, tap by label instead of by pixel, type, fill
  forms, scroll to an element, wait for text, take screenshots, record the screen, run several steps
  in one call.
- **App and device control**: install, launch and terminate apps, read logs and crash reports, set
  location, appearance and accessibility options, send push notifications, grant or revoke
  permissions, open URLs and deep links.
- **Network**: capture an app's or a whole simulator's HTTP(S) traffic, slow it down or cut it
  (3G, Offline, custom), export HAR.
- **Simulator extras**: create and delete simulators, feed an image or a video to the camera, fold
  an iPhone Duo.
- **You stay in charge on a real iPhone**: risky calls (installing or removing an app, opening a URL,
  touching an app's files, the clipboard…) wait for your OK in the app.

### Manage and control devices

- iOS Simulators, real iPhones and Android emulators in one sidebar.
- Live screen in the device's frame; click to tap, drag to swipe, scroll with the trackpad, type with
  the Mac's keyboard (shortcuts included), paste from the Mac.
- Home, lock, volume, rotate, shake, screenshots and recordings.
- **Several devices at once**: open any simulator or emulator in its own window.
- Boot, shut down, create and delete simulators without opening Xcode.

### Inspect

- **Network**: requests with status, timing, size, headers and bodies, the app that sent each one,
  filters, Copy as cURL, HAR export, network conditions.
- **Logs and crash reports**.
- **Views**: an app's view hierarchy in 3D (apps that include
  [LookinServer](https://github.com/QMUI/LookinServer)), or its accessibility elements.
- **App actions**: push notifications, permissions, keychain reset, saved deep links.

## Connect an agent

```sh
claude mcp add --scope user devicedeck -- "/Applications/Device Deck.app/Contents/Helpers/devicedeck" mcp
```

For any other MCP client:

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

The MCP server is also available on its own, without the app: `devicedeck-mcp-<version>-macos-arm64.zip`
in each release.

## What works where

| | iOS Simulator | Real iPhone | Android emulator |
| --- | --- | --- | --- |
| Screen, screenshots, recording | Yes | Yes | Yes |
| Touch, keyboard, buttons, screen as text | Yes | Yes | Yes |
| Apps, logs, crash reports | Yes | Yes | Yes |
| Network capture and conditions | Yes | No | Yes |
| Push, permissions, camera feed | Yes | No | Permissions only |
| Own window per device | Yes | No | Yes |
| Create / delete | Yes | – | No |

A real iPhone must be paired with the Mac and have Developer Mode on. Real Android phones are not
supported.

## Notes

- Device Deck is young; simulators are the most complete.
- No analytics and no account.
- Releases are binaries only.
