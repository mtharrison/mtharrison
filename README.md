# Matt Harrison

AI Solutions Architect & systems engineer in Manchester, UK — currently at NearForm × McKinsey, with an MS in Computer Science (ML) from Georgia Tech. I build fast developer tools, hardware-adjacent software in Rust and TypeScript, and practical AI systems.

[matt-harrison.com](https://matt-harrison.com) · [LinkedIn](https://www.linkedin.com/in/mtharrison/) · [Stack Overflow](https://stackoverflow.com/users/1402929/matt-harrison) · [edgewiselogic.dev](https://edgewiselogic.dev/)

---

## Currently Building

<table>
  <tr>
    <td width="64" valign="middle" align="center">
      <a href="https://github.com/mtharrison/edgewise">
        <img src="https://raw.githubusercontent.com/mtharrison/edgewise/main/docs/logo.svg" width="52" height="52" alt="Edgewise logo">
      </a>
    </td>
    <td valign="middle">
      <strong><a href="https://github.com/mtharrison/edgewise">Edgewise</a></strong> — Open-source logic analyzer &amp; modern PulseView alternative (MIT)<br>
      <a href="https://edgewiselogic.dev/">Website</a> ·
      <a href="https://edgewiselogic.dev/viewer/">Try in Browser (WebAssembly)</a> ·
      <a href="https://github.com/mtharrison/edgewise">Source</a> ·
      <a href="https://github.com/mtharrison/edgewise/releases">Releases</a>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/mtharrison/edgewise">
    <img src="https://raw.githubusercontent.com/mtharrison/edgewise/main/docs/media/hero-glide.gif" alt="Edgewise 60 fps glide-zoom demo diving from a full mixed-signal capture into decoded UART, I²C, SPI, and PWM frames with synchronized analog voltage tracks">
  </a>
</p>

- **60 fps Rust core + zero-upload Web Viewer** — Per-chunk 32-ary mipmap summary trees for smooth glide-zoom across up to 64 digital channels and synchronized analog tracks, powering both the Electron/React desktop app and a local-only [WebAssembly viewer](https://edgewiselogic.dev/viewer/).
- **Plug-and-play hardware** — Native USB drivers for `$5` FX2 boards (bundled `fx2lafw` + automated Windows WinUSB), genuine Saleae Logic 8, Raspberry Pi Pico, and Sipeed SLogic (up to 800 MS/s), plus `sigrok-cli` fallback.
- **Protocols & RTL simulation** — 9 built-in Rust decoders, live-reload custom JS decoders, and an MIT-safe out-of-process Python host for sigrok's 130+ stacked decoders; opens `.sr`, `.csv`, `.fst`, `.vcd`, and `.ghw` captures.
- **Verification & automation** — One-click Signal Intelligence auto-detect, Cross-Capture Diff, Declarative Timing Contracts, Multi-Bus Pipeline Tracer, and a standalone Rust CLI for CI and HIL bench testing.

---

## Selected Projects

| Project | Stack | Description |
| :--- | :--- | :--- |
| [**nickle**](https://github.com/mtharrison/nickle) | Rust · napi-rs · Node.js | Memory-mapped binary format that opens huge JS object caches lazily in ~1 ms without `JSON.parse` overhead. |
| [**loupe**](https://github.com/mtharrison/loupe) | TypeScript · LLM | Lightweight local-only tracing dashboard for LLM applications and agent systems — no database or containers. |
| [**pkg-profiler**](https://github.com/mtharrison/pkg-profiler) | TypeScript · Node.js | Zero-dependency sampling profiler that breaks down Node.js wall time by npm package, with async task tracking. |
| [**multibuild-designer**](https://github.com/mtharrison/multibuild-designer) | TypeScript · 3D | Local-first 2D/3D MultiBoard + MultiBin wall layout designer with custom STL/3MF import and live BOM ([live app](https://mtharrison.github.io/multibuild-designer/)). |
| [**SpaceMouseHID**](https://github.com/mtharrison/SpaceMouseHID) | Python · macOS IOKit | Fusion add-in driving the viewport from a 3Dconnexion SpaceMouse directly over USB HID without the vendor driver. |
| [**wasmbooth**](https://github.com/mtharrison/wasmbooth) | Rust · WebAssembly | Real-time WebAssembly video filter booth written in Rust ([live demo](https://mtharrison.github.io/wasmbooth/)). |

---

## Writing & Background

- **Book**: Author of [*hapi.js in Action*](https://www.manning.com/books/hapi-js-in-action) (Manning Publications) — companion code in [`hapi.js-in-action`](https://github.com/mtharrison/hapi.js-in-action).
- **Blog**: Occasional deep dives on systems, Rust, WebAssembly, and macOS debugging at [matt-harrison.com](https://matt-harrison.com).
- **Core tools**: Rust, TypeScript, Python, WebAssembly, Node.js, Electron, USB/HID & embedded tooling, and LLM evaluation/agent systems.
