<img  width="128" height="128" src="https://cdn.jsdelivr.net/npm/simple-icons/icons/javascript.svg" align="right">

# Awesome Desktop JS with stars

A curated list of awesome packages and frameworks for implementing JavaScript applications on the desktop.

## Contents

* [GUI Frameworks](#gui-frameworks)
* [System Tray](#system-tray)
* [Packaging](#packaging)

## GUI Frameworks

### Chrome

* [Electron](https://github.com/electron/electron) ⭐ 124,251 | 🐛 824 | 🌐 C++ | 📅 2026-12-02 - a Node.js and Chromium runtime to build cross platform desktop apps
* [nw.js](https://github.com/nwjs/nw.js) ⭐ 41,138 | 🐛 914 | 🌐 JavaScript | 📅 2026-11-28 - a Node.js and Chromium runtime to build cross platform desktop apps

### Web

* [carlo](https://github.com/GoogleChromeLabs/carlo) ⚠️ Archived - a runtime to build desktop apps using the system's installed version of Google Chrome
* [Neutralino](https://github.com/neutralinojs/neutralinojs) ⭐ 8,700 | 🐛 144 | 🌐 C | 📅 2026-12-02 - a runtime to build desktop apps using the system's own web browser (Windows, macOS, Linux)
* [zero-native](https://github.com/vercel-labs/zero-native) ⭐ 7,869 | 🐛 238 | 🌐 Zig | 📅 2026-12-02 - a runtime for small apps (less than 1MB) that use the system WebView or bundle Chromium via CEF (macOS, Linux)
* [Tauri](https://tauri.app/) - a runtime using the system's native [webview](https://github.com/tauri-apps/wry) ⭐ 5,082 | 🐛 208 | 🌐 Rust | 📅 2026-12-01 with Rust backend (Windows, macOS, Linux)
* [Ultralight](https://github.com/ultralight-ux/Ultralight) ⭐ 5,036 | 🐛 281 | 🌐 CMake | 📅 2024-04-22 - lightweight, cross-platform, pure-GPU, HTML rendering engine for desktop apps and games. (macOS Sierra or later, Windows 7+ and Ubuntu or Debian 9.5+)
* [Electrino](https://github.com/pojala/electrino) ⭐ 4,392 | 🐛 21 | 🌐 C# | 📅 2022-12-07 - a runtime to build desktop apps using the system's own web browser (macOS only)
* [DeskGap](https://github.com/patr0nus/DeskGap) ⚠️ Archived - a runtime to build desktop apps using Node.js and the system's own web browser (macOS 10.10+, Windows 1809+ and Ubuntu 16.04+)
* [deno\_webview](https://github.com/eliassjogreen/deno_webview) ⭐ 1,589 | 🐛 43 | 🌐 TypeScript | 📅 2025-02-25 - This project provides [deno](https://github.com/denoland/deno) ⭐ 109,096 | 🐛 1,778 | 🌐 Rust | 📅 2026-12-01 bindings for
  [webview](https://github.com/zserge/webview) ⭐ 14,351 | 🐛 216 | 🌐 C++ | 📅 2026-10-22 using the
  [webview rust bindings](https://github.com/Boscop/web-view) ⭐ 1,948 | 🐛 117 | 🌐 JavaScript | 📅 2024-05-09. Currently supports Linux & Windows.
* [tinyjs](https://github.com/tarwin/tinyjsapp) ⭐ 1,473 | 🐛 13 | 🌐 C | 📅 2026-12-01 - a runtime to build desktop apps using txiki.js and the system's own webview (macOS, Windows, Linux) around 6MB
* [graffiti](https://github.com/cztomsik/graffiti) ⭐ 933 | 🐛 2 | 🌐 Zig | 📅 2023-11-08 - build desktop apps with react-native API, render them on GPU using [Servo  WebRender](https://github.com/servo/webrender) ⭐ 3,382 | 🐛 193 | 🌐 Rust | 📅 2026-11-29 (Linux, macOS, and Windows)
* [Quark Shell](https://github.com/HackPlan/quark-shell-mac) ⭐ 909 | 🐛 13 | 🌐 Objective-C | 📅 2020-04-15 - a runtime to build desktop apps using the system's own web browser (macOS only)
* [azula](https://github.com/maierfelix/azula) ⭐ 316 | 🐛 4 | 🌐 C | 📅 2019-10-20 - a GPU accelerated HTML GUI for native JavaScript applications (Windows only, based on Ultralight)
* [Quark](https://github.com/jscherer92/Quark) ⭐ 271 | 🐛 6 | 🌐 C++ | 📅 2020-01-07 - a runtime to build desktop apps using the system's own web browser (Windows only)
* [Kraken](https://openkraken.com/en-US) - a web rendering engine, built on Flutter.
* [Socket Runtime](https://sockets.sh) - a runtime using the system's native webview for creating native cross-platform software on mobile and desktop. It also exposes primitives needed for building peer-to-peer and local-first applications, such as Bluetooth, UDP and File I/O.
* [Lynx](https://lynxjs.org) - an alternative to React Native that powers TikTok (Android, iOS, macOS)
* [Electrobun](https://blackboard.sh/electrobun/docs/) - a runtime to build desktop apps using Bun and the system's own web browser (Windows, macOS, Linux) around 14MB

### LibUI

* [vuido](https://github.com/mimecorg/vuido) ⭐ 6,037 | 🐛 28 | 🌐 JavaScript | 📅 2023-03-01 - a Vue.js environment to build cross platform native desktop apps
* [libui-node](https://github.com/parro-it/libui-node) ⭐ 1,873 | 🐛 41 | 🌐 C++ | 📅 2021-07-22 - Node.js native desktop GUI framework to build cross-platform (Windows, macOS, Linux) apps.

### Qt

* [proton-native](https://github.com/kusti8/proton-native) ⭐ 10,865 | 🐛 89 | 🌐 TypeScript | 📅 2023-01-07 a React.js environment to build cross platform native desktop apps
* [NodeGUI](https://github.com/nodegui/nodegui) ⭐ 9,234 | 🐛 100 | 🌐 C++ | 📅 2026-05-03 - a library powered by Qt5 for building cross-platform native desktop applications with JavaScript and CSS
* [Brig](https://github.com/BrigJS/brig) ⭐ 312 | 🐛 10 | 🌐 C++ | 📅 2017-10-02 - a user interface toolkit based on Qt to build cross-platform apps
* [Quark](https://github.com/freemountain/quark/) ⭐ 19 | 🐛 4 | 🌐 C++ | 📅 2019-04-10 - create cross platform desktop apps with Node.js and QML

### Flexbox

* [Yoga](https://github.com/facebook/yoga) ⭐ 18,972 | 🐛 236 | 🌐 C++ | 📅 2026-12-02 - a layout engine which implements Flexbox to build cross-platform (node, browser asm, and standalone) apps
* [Yue](https://github.com/yue/yue) ⭐ 3,614 | 🐛 13 | 🌐 C++ | 📅 2025-01-24 - create cross platform desktop apps with Node.js and flexbox (via yoga)

## System Tray

* [menubar](https://github.com/maxogden/menubar) ⭐ 6,783 | 🐛 73 | 🌐 TypeScript | 📅 2026-07-30 - easily create a menubar Electron app (macOS only)
* [trayballoon](https://github.com/sindresorhus/trayballoon) ⭐ 161 | 🐛 0 | 🌐 JavaScript | 📅 2021-08-17 - a system tray balloon on Windows
* [positron-bar](https://github.com/ElessarWebb/positron-bar) ⭐ 57 | 🐛 4 | 🌐 JavaScript | 📅 2016-04-09 - Electron bar for (Linux only)
* [systray2](https://github.com/felixhao28/node-systray) ⭐ 40 | 🐛 4 | 🌐 TypeScript | 📅 2023-05-16 - a system tray icon and menu (Windows, macOS, Linux)
* [xtray](https://github.com/tetsuo/xtray) - create a native menubar app via a node.js ⇆ Swift bridge using objc runtime (macOS only)

## Packaging

* [pkg](https://github.com/vercel/pkg) ⚠️ Archived - a cli which compiles your Node.js app into a single executable
* [nexe](https://github.com/nexe/nexe) ⭐ 13,570 | 🐛 163 | 🌐 TypeScript | 📅 2026-03-05 - a cli which compiles your Node.js app into a single executable
* [nectarjs](https://github.com/NectarJS/nectarjs) ⭐ 3,598 | 🐛 16 | 🌐 C++ | 📅 2023-01-25 - a cli which compiles your Node.js app into a single executable (Linux, Windows, WebAssembly, Arduino)
* [node-packer](https://github.com/pmq20/node-packer) ⭐ 3,060 | 🐛 100 | 🌐 C++ | 📅 2023-01-07 - a cli which compiles your Node.js app into a single executable
* [enclose](https://github.com/igorklopov/enclose) ⭐ 933 | 🐛 11 | 🌐 JavaScript | 📅 2017-08-24  - a cli which compiles your Node.js app into a single executable
* [caxa](https://github.com/leafac/caxa) ⚠️ Archived - a cli (and API) which compiles your Node.js app into a single executable
* [boxednode](https://github.com/mongodb-js/boxednode) ⭐ 658 | 🐛 5 | 🌐 TypeScript | 📅 2026-07-08 - a cli (and API) which compiles your Node.js file into a single executable
* [nbin](https://github.com/cdr/nbin) ⚠️ Archived - a cli which compiles your Node.js app into a single executable
* [launchui-packager](https://github.com/mimecorg/launchui-packager) ⭐ 71 | 🐛 5 | 🌐 JavaScript | 📅 2018-09-24 - an API which packages GUI Node.js applications (Linux, Windows, macOS)
* [lone](https://github.com/imlucas/lone) ⭐ 50 | 🐛 0 | 🌐 JavaScript | 📅 2017-04-20 - a cli which compiles your Node.js app into a single executable

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, styfle has waived all copyright and related or neighboring rights to this work.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-02._
