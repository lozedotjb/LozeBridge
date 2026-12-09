# LozeBridge

![LozeBridge](assets/screenshot.png)

had a long time issue ever since transitioning from a windows pc to my macbook where a bunch of my projects were missing plugins that simply were never ported to macos so i figured this would be helpful for other artists

this thing can bridge 32 bits and 64 bits windows plugins and also intel mac plugins to run as native plugins (finally get to run ableton in native without worrying about old vst2s) ; few things i still got to fix but yeah basically you can run any plugin you want now on mac

this is merely a sideproject but i hope it'll be of use for you

and if you want to support me i actually make music: [Spotify](https://open.spotify.com/artist/6h7R6xKqtgFHeFycKIqRlc) · [Instagram](https://www.instagram.com/loze.jb/) · [X](https://x.com/lozedotjb) · [Linktree](https://linktr.ee/loze_)

if you want to help me pay the $99/yr apple dev certificate so macos stops nagging on launch: [Ko-fi](https://ko-fi.com/lozedotjb)

---

**Download:** Grab **`LozeBridge.zip`** from the [latest release](https://github.com/lozedotjb/LozeBridge/releases/latest) · Apple Silicon Mac, macOS 14.4+ · Ableton Live, Logic Pro, GarageBand, Reaper, and other arm64 VST2/VST3/AU hosts.

## Install

1. Unzip `LozeBridge.zip` and move **`LozeBridge.app`** to **Applications**.
2. First launch: macOS blocks unsigned apps — open **System Settings → Privacy & Security**, scroll down, click **Open Anyway** next to LozeBridge, and confirm *(only needed once)*.
3. Rosetta 2 is required for Intel and Windows plug-ins — if it isn't installed yet, LozeBridge shows a 1-click **Install Rosetta 2** banner on launch.

## Intel Mac plug-ins (`VST2` / `VST3` → native `VST2`, `VST3` & `AU`)

- LozeBridge scans your plug-in folders on launch. Tick the ones marked **Ready to bridge**, then click **Bridge & Install**.
- Bridged VST2/VST3 copies go to `~/Library/Audio/Plug-Ins/VST/LozeBridge` and `VST3/LozeBridge`; Audio Units for Logic Pro / GarageBand go to `~/Library/Audio/Plug-Ins/Components`.
- Your originals stay untouched. Run your DAW **natively on Apple Silicon** (not Rosetta) and rescan plug-ins.

## Windows plug-ins (`VST2 .dll` 32/64-bit, `VST3` 64-bit → native `VST2`, `VST3` & `AU`)

- Drop your Windows plug-ins (`.dll` / `.vst3`), their folder, or a **Windows installer (`.exe` / `.msi`)** straight onto LozeBridge — installers run inside your isolated Windows folder and auto-bridge new plug-ins when finished.
- On your first Windows plug-in, LozeBridge asks which folder (or external drive) to keep the Windows runtime in, downloads and SHA-256 verifies it automatically (~206 MB download, ~1 GB unpacked), and bridges your plug-ins right away.
- **What's in the Windows runtime:** a self-contained **Wine** (macOS x86_64 with MSync) + **DXMT** (Direct3D 11 → Metal) + **x87sidecar** (32-bit FPU compatibility) environment — completely isolated in the folder you choose, without modifying macOS system files. See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) for all component sources and licenses.
- Move the Windows folder to another drive anytime via **Settings → Move Location…** (LozeBridge updates all bridged plug-ins automatically). Offline? Use **Settings → Install from File…** with the `.tar.xz` asset from Releases.

## Updates & License

- Check for updates anytime via **LozeBridge → Check for Updates…** (also checks silently on launch).
- Proprietary freeware by Loze — free for personal, studio, and commercial use. See [LICENSE](LICENSE) and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
