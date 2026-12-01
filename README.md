<a href="https://amirsrad.ir">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Amirsalar Saberi: C++ engineer who builds platforms, not just features" src="assets/banner-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://www.linkedin.com/in/amirsrad"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-amirsrad-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://amirsrad.ir"><img alt="Website" src="https://img.shields.io/badge/Website-amirsrad.ir-111827?style=flat-square&logo=googlechrome&logoColor=white"></a>
</p>

I build the tools other engineers build on. Most of my work is in **banking and payments**, from the software inside ATMs and kiosks to the switch that answers them.

At GSS I built, alone, a **C++ platform** (engine, visual editor, hardware layer) that now runs at **Sina, Mehr, Karafarin and Melli** banks on **thousands of devices**. A new product went from **months to days**.

> **Now:** Senior Software Engineer at **ISC**, on banking switch software: ISO 8583 acquirer and issuer flows, NDC and the ATM host.

## Apps & tools people use

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/Nexdrop"><img src="assets/cards/nexdrop.jpg" alt="Nexdrop download manager" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/Nexdrop">Nexdrop</a></b> <sub>· 119 downloads</sub>
      <br>Download manager for Windows: multi-connection, exact resume, streams and torrents. ~9 MB.
      <br><sub><code>Rust</code> <code>Tokio</code> <code>Tauri</code> <code>React</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/ClipVault"><img src="assets/cards/clipvault.jpg" alt="ClipVault clipboard history" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/ClipVault">ClipVault</a></b> <sub>· 111 downloads</sub>
      <br>Clipboard history that remembers everything and keeps it encrypted, with local OCR.
      <br><sub><code>Rust</code> <code>Tauri</code> <code>SQLCipher</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/SyncPlay"><img src="assets/cards/syncplay.jpg" alt="SyncPlay watch-party player" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/SyncPlay">SyncPlay</a></b> <sub>· + <a href="https://github.com/AMIRSRAD/SyncPlayAndroid">Android</a></sub>
      <br>Watch-party player: local files or streams kept in sync with friends, with chat, reactions and voice.
      <br><sub><code>C++</code> <code>Win32</code> <code>libmpv</code> <code>ImGui</code> <code>Kotlin</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/Legion-Y540-Keyboard-Fix"><img src="assets/cards/legion.jpg" alt="Legion Y540 keyboard firmware fix diagram" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/Legion-Y540-Keyboard-Fix">Legion Y540 Keyboard Fix</a></b> <sub>· ★ 5</sub>
      <br>Reverse-engineered the keyboard firmware and bootloader to fix a bug Lenovo never fixed, plus a safe open-source updater.
      <br><sub><code>C</code> <code>Python</code> <code>Ghidra</code> <code>Firmware</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/RouteFinder"><img src="assets/cards/routefinder.jpg" alt="RouteFinder per-app VPN routing" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/RouteFinder">RouteFinder</a></b> <sub>· 62 downloads</sub>
      <br>Pick, app by app, what goes through the VPN and what stays on the normal connection.
      <br><sub><code>C#</code> <code>WinUI 3</code> <code>WFP</code> <code>WireGuard</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/BufferX"><img src="assets/cards/bufferx.jpg" alt="BufferX ISO 8583 workbench" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/BufferX">BufferX</a></b>
      <br>ISO 8583 workbench: decode, edit and rebuild buffers. MAC, PIN blocks, TLV, crypto tools.
      <br><sub><code>C++</code> <code>WebAssembly</code> <code>Tauri</code> <code>React</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/Fragments"><img src="assets/cards/fragments.jpg" alt="Fragments private journal" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/Fragments">Fragments</a></b>
      <br>A private, password-protected journal for stories, photos and the people in them.
      <br><sub><code>Rust</code> <code>Tauri</code> <code>React</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/TypeShift"><img src="assets/cards/typeshift.jpg" alt="TypeShift image converter" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/TypeShift">TypeShift</a></b>
      <br>Offline media converter that gets images right: HEIC, HDR JPEG with gain maps, WebP.
      <br><sub><code>Rust</code> <code>Tauri</code> <code>libheif</code></sub>
    </td>
  </tr>
</table>

**Also:** [**CLearn**](https://github.com/AMIRSRAD/CLearn): offline C++ course, from first lesson to performance engineering. `C#`

## The platform

*Three pieces, one idea: business logic lives in visual flows, not in engine code.*

**Runtime** (C++20, private) runs the flows, headed on ATMs or headless as a switch service. **FlowCraft** draws them. **HwBridge** drives the hardware.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/FlowCraft-ShowCase"><img src="assets/cards/flowcraft.jpg" alt="FlowCraft visual flow editor" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/FlowCraft-ShowCase">FlowCraft</a></b>
      <br>Visual editor for banking flows: screen designer, live debugging against the engine, flow tests.
      <br><sub><code>C#</code> <code>WPF</code> <code>WebView2</code> <code>React</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/HwBridge-ShowCase"><img src="assets/cards/hwbridge.jpg" alt="HwBridge device console" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/HwBridge-ShowCase">HwBridge</a></b>
      <br>One command interface over every ATM/kiosk device. Each vendor SDK runs in its own worker process.
      <br><sub><code>C++17</code> <code>CEN/XFS</code> <code>Named pipes</code> <code>ImGui</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/PulseTMS-ShowCase"><img src="assets/cards/pulsetms.jpg" alt="PulseTMS fleet map" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/PulseTMS-ShowCase">PulseTMS</a></b>
      <br>Self-hosted management for POS terminal fleets: staged OTA with auto-rollback, fleet map, audit log.
      <br><sub><code>.NET 10</code> <code>React</code> <code>PostgreSQL</code> <code>MQTT</code> <code>Rust</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AMIRSRAD/StateCraft-ShowCase"><img src="assets/cards/statecraft.jpg" alt="StateCraft flow editor" width="100%"></a>
      <br><b><a href="https://github.com/AMIRSRAD/StateCraft-ShowCase">StateCraft</a></b>
      <br>FlowCraft rebuilt from scratch, plus whole-flow static analysis and Git-native flow merging.
      <br><sub><code>TypeScript</code> <code>Tauri</code> <code>Rust</code></sub>
    </td>
  </tr>
</table>

<sub>Work projects are private. The showcase repos have screenshots and feature tours, no source.</sub>

## Stack

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-lang-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/stack-lang-light.svg">
    <img src="assets/stack-lang-light.svg" alt="C++, C, C#, .NET, TypeScript, React, Rust, Tauri, Kotlin, Python, PowerShell" height="44">
  </picture>
  <br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-tools-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/stack-tools-light.svg">
    <img src="assets/stack-tools-light.svg" alt="Qt, CMake, Visual Studio, Git, GitHub Actions, PostgreSQL, SQLite, Docker, Windows, Linux" height="44">
  </picture>
</p>

**Banking:** ISO 8583 · NDC · CEN/XFS · MAC (X9.19, ISO 9797-1) · PIN blocks ISO-0/1/3/4 · OTA rollouts with PKI
<br>**Windows:** Win32 · MFC · WPF · WinUI 3 · WebView2 · WFP · kiosk lockdown
