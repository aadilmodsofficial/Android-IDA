# Changelog

## v1.3

- Auto-save every 30 seconds: reopening a library continues where you left off
- Large libraries no longer run out of memory; very large ones open in parts
- Unity method names now show everywhere (IDA View, Pseudocode, headers, xrefs); RVA is used first and a dump for the same game links automatically
- Project IDs (`L-…` / `U-…`) with a copy button, also used by the AI and MCP tools
- MCP: new **Hide game name from AI** switch
- New searchable **How to use** guide in the workspace
- Function sizes in hex; filters stay visible in the search box
- Unity dump viewer: the list no longer jumps when you change a filter
- Cleaner library picker when opening an APK
- Report an issue needs at least 6 words
- Fixed a crash when opening a library (network check)

## v1.2

- Unity dump viewer, AI assistant (cloud and on-device), MCP server (VIP)
- Stronger decompiler, Unity method names for `libil2cpp.so`, sync views, focus-mode search
- Portrait layout, projects grouped by game and version

## v1.0 (first release)

- Disassembler for arm64-v8a and armeabi-v7a (ARM + Thumb-2) ELF libraries
- Functions, names (C++ demangled), strings, relocations, PLT stubs, cross-references, ELF info
- IDA View, Hex View, split view, focus mode, synchronized cursor, back / forward history
- Pseudocode decompiler (VIP) for arm64, ARM and Thumb:
  types, floating point, conditional execution / IT blocks, switch statements from jump tables,
  stack-protector and no-return detection, GOT symbol names
- Modify instruction (VIP) with quick patches, ARM Converter (ARM to hex and back)
- Word / byte highlighting, fast scrollbars
- `.aida` projects: saved analysis, names and position
- Google sign-in, VIP, device access, in-app crash log, report issue / request feature, assistant
