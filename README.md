# LOFI Maker Pro

Instant vintage vibe – bitcrushing, tape saturation and vinyl noise in one lean plugin.

<img src="docs/screenshot.webp" alt="LOFI Maker Pro plugin window" width="640">

Free VST3 effect for Windows by [n-f.pro](https://n-f.pro/tools/lofi-maker-pro/). Requirements: Windows 10 or later; 64-bit DAW with VST3 support; At least 4 GB RAM.

## Download

| Version | Date | Files |
|---|---|---|
| [1.0.2](https://github.com/niobiumface/lofi-maker-pro-vst/releases/tag/v1.0.2) (latest) | 2026-02-11 | [LofiMaker-1.0.2.vst3](https://github.com/niobiumface/lofi-maker-pro-vst/releases/download/v1.0.2/LofiMaker-1.0.2.vst3) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/lofi-maker-pro/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

```powershell
Copy-Item .\LofiMaker.vst3 "C:\Program Files\Common Files\VST3\"
```

PowerShell as administrator, in the folder with the downloaded file. Then rescan plugins in your DAW.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## License

Freeware – see [LICENSE](LICENSE).
