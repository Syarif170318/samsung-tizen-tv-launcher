# Samsung Tizen TV Launcher

A Tizen web app that runs the hotel IPTV display on Samsung Hospitality TVs.

## What it does
- Shows the console display in full screen, with remote control handling
- Native IPTV player with HTML5 fallback, ambient sound, alerts and banners
- Real-time updates over WebSocket
- Opens external apps such as YouTube and Netflix
- Blocks keys that would let guests leave the hotel screen
- Each TV registers itself on first connection

## Flow
```mermaid
flowchart LR
  C[Console server] -- display and WebSocket --> T[Samsung Tizen TV]
  R[Remote control] --> T
```

**Stack:** JavaScript, Tizen Web APIs, PowerShell build scripts

---

*Portfolio showcase. The source code is private and is not distributed. A demo and technical discussion are available on request.*
