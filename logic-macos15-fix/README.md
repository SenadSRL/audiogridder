# AGridder (inst) missing in Logic on macOS 15 — fix

**Problem:** on macOS 15 (Sequoia), Logic Pro shows *AGridder (inst)* as validated in the Plug-in Manager, but it never appears under AU Instruments → e47. The FX and MIDI versions work.

**Fix:** the instrument reported a wildcard channel config (`0 in / up to 64 out`) that Logic on macOS 15 no longer accepts. This patch makes it report plain Stereo and Mono configs. After the fix the instrument shows up in Logic with Mono, Stereo and Multi-Output entries.

Tested on a MacBook Pro M1 Pro, macOS 15, Logic Pro, AudioGridder 1.2.0 server. Apple silicon only (the script builds arm64).

## What you need
- AudioGridder 1.2.0 plugin already installed (this replaces only the AU instrument)
- Xcode Command Line Tools (the script starts the install if they're missing)
- CMake: either Homebrew (`brew install cmake`, the script does it if Homebrew is there) or CMake.app from https://cmake.org/download/ in /Applications

## How to use
1. Unzip, open Terminal, drag `build-ag-inst.sh` into it, press Enter.
2. It downloads the AudioGridder source and prebuilt dependencies to `~/AG-build`, applies `ag-logic-inst-fix.patch`, builds only the AU instrument (about 10 minutes the first time) and asks for your Mac password to install it.
3. Your original `AudioGridderInst.component` is backed up to the Desktop first. The script prints the command to restore it.
4. In Logic: Plug-in Manager → e47 → AGridder (inst) → Reset & Rescan Selection, then load it from AU Instruments → e47.

VST3 (Cubase etc.) and the server are not touched. If you reinstall or update the AudioGridder plugin package, run the script again.

Multi-output routing in Logic hasn't been tested in depth yet.
