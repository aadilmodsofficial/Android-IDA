<img src="https://raw.githubusercontent.com/aadilmodsofficial/Android-IDA/main/assets/icon.png" alt="Android IDA" width="96" height="96">

## Android IDA v1.3

Faster, safer projects: auto-save, huge libraries that always open, and Unity names everywhere.

### Download
**`Android_IDA_v1.3_Official.apk`** (28.22 MB) below, then install it on an ARM phone running Android 7.0 or newer.

### New in v1.3

**Projects**
- Auto-save every 30 seconds: reopen a library and continue exactly where you stopped
- Large libraries no longer run out of memory; very large ones open in parts so they always load
- Every project has an ID (`L-…` for libraries, `U-…` for Unity dumps) with a copy button

**Unity**
- Unity method names now show in the IDA View, Pseudocode, function headers and xrefs
- RVA is used first, so names match even when the dumper wrote the RVA as the offset
- A dump for the same game is linked automatically
- The dump viewer list no longer jumps when you change a filter

**AI & MCP**
- New **Hide game name from AI** switch: the AI sees only the project ID and version
- AI and MCP tools accept project IDs

**Workspace**
- New searchable **How to use** guide (tap **?**)
- Function sizes in hex (`size 0x1A4`)
- A restored search is always shown in the search box
- Cleaner library picker when opening an APK

**Fixes**
- Fixed a crash when opening a library
- Report an issue now needs at least 6 words

### Added in v1.2
- Unity dump viewer, AI assistant (cloud and on-device) and MCP server (VIP)
- Stronger decompiler, sync views, focus-mode search, portrait layout

### Already in v1.0
- arm64-v8a and armeabi-v7a (ARM + Thumb-2) libraries
- IDA View, Hex View, Strings, Names, Relocations, ELF Info
- Pseudocode decompiler with types, floating point and switch statements (VIP)
- Modify instruction and ARM Converter
- Saved projects (`.aida`)

See the [README](https://github.com/aadilmodsofficial/Android-IDA#readme) for all features, the [AI & MCP guide](https://app.aadilmods.com/aida/ai), or visit [app.aadilmods.com/aida](https://app.aadilmods.com/aida/).
