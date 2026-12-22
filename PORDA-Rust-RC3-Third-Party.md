# PORDA Rust RC3 third-party components

macOS uses Swift/AppKit, WKWebView, system ImageIO and libarchive, plus Rust standard library. Windows uses Electron/Chromium/Node.js and the Rust crates listed in the included licenses/rust directory. Electron licenses are included with the Windows runtime as LICENSE.electron.txt and LICENSES.chromium.html. The UI retains Lucide and existing local canvas resources. This release does not bundle Filee CLI, Python, FFmpeg or LibreOffice. Mac converts supported single-frame images to PNG/JPEG/TIFF. Full format conversion parity is not available.

Project-owned binaries are supplied under the included PolyForm Noncommercial License 1.0.0. Third-party components retain their own licenses.

UI component license texts are included under licenses/components (Lucide ISC / Feather MIT, Tailwind MIT, Inter/JetBrains Mono/Space Grotesk OFL) together with Rust standard library notices.

Upstream license sources
- https://github.com/lucide-icons/lucide/blob/1.16.0/LICENSE
- https://github.com/tailwindlabs/tailwindcss/blob/v3.4.17/LICENSE
- https://github.com/rsms/inter/blob/master/LICENSE.txt
- https://github.com/JetBrains/JetBrainsMono/blob/master/OFL.txt
- https://github.com/floriankarsten/space-grotesk/blob/master/OFL.txt
