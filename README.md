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
  label, enters text, launches apps, and checks the result with a screenshot or the logs.
- **For you:** click, swipe and type on the live device screen from the Mac, with the usual buttons,
  rotation, screenshots and recordings. Several simulators or emulators can be open side by side.
- **Simulators without Xcode's UI:** create, start, shut down and delete iOS Simulators from the sidebar.
- **Network:** record an app's HTTP(S) requests, slow the connection down or cut it, export HAR.
- **Safe on a real iPhone:** risky agent actions, such as installing an app, wait for your approval.

## Connect an agent

For Claude Code, run

```sh
claude mcp add --scope user devicedeck -- "/Applications/Device Deck.app/Contents/Helpers/devicedeck" mcp
```

For another MCP client, add this configuration.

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

## What works where

| Feature | iOS Simulator | Real iPhone | Android emulator |
| --- | --- | --- | --- |
| Screen control, screenshots and logs | Yes | Yes | Yes |
| Network capture | Yes | No | Yes |
| Separate device window | Yes | No | Yes |

To use a real iPhone, pair it with your Mac and enable Developer Mode.
