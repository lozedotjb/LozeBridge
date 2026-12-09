# Third-Party Licenses & Components

LozeBridge uses and redistributes the following third-party open-source components. Each component remains the property of its respective authors and is governed by its own license.

## What's inside the Windows Runtime?

When you bridge a Windows plug-in, LozeBridge downloads and SHA-256 verifies a self-contained Windows compatibility runtime (`LozeBridge-Windows-Runtime-*.tar.xz`, ~206 MB download / ~1 GB unpacked) into the folder you choose. It contains:

- **Wine** (macOS x86_64 build with MSync support) — runs Windows `.dll` / `.vst3` binaries in an isolated prefix without touching your system.
- **DXMT** (`winemetal.so`, `d3d11.dll`, `dxgi.dll`, `d3d10core.dll`, `winemetal.dll`) — translates Direct3D 11 / DXGI plug-in GUIs to Apple Metal.
- **x87sidecar** (`v1.9.1`) — restores 80-bit x87 FPU compatibility for older 32-bit Windows plug-ins running under Rosetta 2.

*(Intel Mac plug-ins do not download or use the Windows runtime — they bridge directly via macOS Rosetta 2.)*

---

## 1. Wine
- **License:** GNU Lesser General Public License v2.1 or later (LGPL-2.1-or-later)
- **Source:** https://gitlab.winehq.org/wine/wine
- **License text:** https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html (also bundled inside the Windows runtime archive)

Wine is free software; you can redistribute it and/or modify it under the terms of the GNU Lesser General Public License as published by the Free Software Foundation; either version 2.1 of the License, or (at your option) any later version.

---

## 2. DXMT
- **License:** GNU Lesser General Public License v2.1 or later (LGPL-2.1-or-later)
- **Copyright:** Copyright (c) 2023-2026 Feifan He for CodeWeavers
- **Source:** https://github.com/3Shain/dxmt/tree/3b252590cb0290e36fca6f088b5255b871d2d95a
- **License text:** https://github.com/3Shain/dxmt/blob/3b252590cb0290e36fca6f088b5255b871d2d95a/COPYING.LIB

DXMT is free software; you can redistribute it and/or modify it under the terms of the GNU Lesser General Public License as published by the Free Software Foundation; either version 2.1 of the License, or (at your option) any later version.

---

## 3. x87sidecar (v1.9.1)
- **License:** MIT License
- **Copyright:** Copyright (c) 2025 Lifeisawful
- **Source:** https://github.com/athei/x87sidecar/tree/03581e1b5e8465c9e78cea7c20652736a0e02f0a

```text
MIT License

Copyright (c) 2025 Lifeisawful

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 4. Steinberg VST3 SDK Interface Headers
- **License:** MIT License
- **Copyright:** Copyright (c) 2025 Steinberg Media Technologies GmbH
- **Source:** https://github.com/steinbergmedia/vst3sdk

```text
MIT License

Copyright (c) 2025, Steinberg Media Technologies GmbH

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 5. Xaymar / vst2sdk (Clean-Room VST2 Headers)
- **License:** BSD 3-Clause License
- **Copyright:** Copyright 2020 Michael Fabian 'Xaymar' Dirks <info@xaymar.com>
- **Source:** https://github.com/Xaymar/vst2sdk

```text
Copyright 2020 Michael Fabian 'Xaymar' Dirks <info@xaymar.com>

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from this software without
   specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
