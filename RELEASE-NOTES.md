# Markdown Reader Windows 1.0.0 — Release notes

## Features
- Read-only Windows 11 x64 Markdown reader with local rendering, Mermaid diagrams, KaTeX mathematics and supported local PNG, JPEG, GIF and WebP images.
- Find, zoom, color schemes, recent files, reload, printing and PDF export.
- Explorer and command-line opening; offline rendering with installed WebView2 runtime.
- First-launch offline license acceptance.

## Installation and security
Follow [INSTALL.md](INSTALL.md). The application is unsigned; Windows may display publisher or SmartScreen warnings. Verify the official ZIP checksum and extracted manifest. Checksums do not authenticate a publisher. Do not disable security protections. WebView2 Evergreen Runtime is a prerequisite.

## Limitations
No editing or remote image retrieval. Local raster images are subject to resource limits and path isolation. Rendering and print layout may differ from other applications. No formal accessibility certification or guarantee of absence of vulnerabilities. Exact ELK upstream compiler snapshot and corresponding-source completeness have not been independently established. The companion source archive must accompany distribution. Testing did not include a pristine Windows installation.

## Verification
Production CI passed 360 automated checks; owner reported 42 desktop license and acceptance checks across development and production stages. Final packaging CI verified 461 extracted files. These results are not a security or legal certification.
