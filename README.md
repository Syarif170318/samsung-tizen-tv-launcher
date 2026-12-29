# Samsung Tizen TV Launcher

A Tizen web app that runs the hotel IPTV display on Samsung Hospitality TVs.

## What it does
- Shows the console display in full screen, with remote control handling
- Native IPTV player with HTML5 fallback, ambient sound, alerts and banners
- Real-time updates over WebSocket
- Opens external apps such as YouTube and Netflix
- Blocks keys that would let guests leave the hotel screen
- Each TV registers itself on first connection

## Overview
```mermaid
flowchart LR
  C[Console server] -- display and WebSocket --> T[Samsung Tizen TV]
  R[Remote control] --> T
```

## How it works

```mermaid
sequenceDiagram
  participant TV as Samsung TV
  participant C as Console server
  TV->>C: Send TV ID and register
  C-->>TV: WebSocket settings
  TV->>C: Load room display
  C-->>TV: Real time notifications and alerts
  TV->>TV: Play IPTV channel or open app
```

## What is inside

| Module | Responsibility |
| :--- | :--- |
| Player | IPTV playback with HTML5 fallback |
| Remote control | Key handling and navigation |
| Guest lock | Blocks keys that would leave the hotel screen |
| Network | Connection handling and notifications |
| Settings | Password protected server setup |

## Engineering details

- Build and publish scripts for TV server installation
- Signed with a Samsung certificate

**Stack:** JavaScript, Tizen Web APIs, PowerShell build scripts

---

## 🔒 Source code

The **full source code of this project exists and is kept in a private repository**. This page is the public overview. I can show the code and a live demo during an interview.
