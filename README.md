# Blood Notepad

A simple, modern native Windows Notepad app built in [Blood](https://github.com/anomalyco/blood) using Blood's GPU-accelerated `ui` package (Win32, Direct3D 12, DirectWrite, and DirectComposition).

## Quick Launch

From the project directory in PowerShell:

### Option 1: Run directly with Blood

```powershell
blood run
```

To open a specific file on startup:

```powershell
blood run -- path\to\file.txt
```

### Option 2: Build and launch the standalone `.exe`

```powershell
blood build blood_notepad.main -o blood-notepad.exe
.\blood-notepad.exe
```

You can also pass a file path to the compiled executable:

```powershell
.\blood-notepad.exe path\to\file.txt
```

## Prerequisites (Windows)

1. **Blood toolchain** (installs `blood.exe` and `std-store` into `%LOCALAPPDATA%\Programs\Blood`):
   Download, inspect, and run `https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.ps1` in PowerShell, then reopen your terminal.
2. **LLVM** (`clang.exe`, `lld-link.exe`, `LLVM-C.dll`):
   ```powershell
   winget install LLVM.LLVM
   ```
3. **Windows 11 SDK** (`kernel32.lib`, `ucrt.lib`):
   ```powershell
   winget install Microsoft.WindowsSDK.10.0.26100
   ```
4. **Packages:** Dependencies are locked in `package.lock`. Blood fetches `ui` and `ui.tokens` automatically on first run/build.

> **Note:** You can edit and run this project directly in **Visual Studio Code** (the full Visual Studio IDE is not required).

## Features

- **Dark & Light ("Paper") themes** with matching native Windows titlebar chrome
- **In-app Open / Save As file browser** backed by `std.sys.Fs` (`Home`, `Documents`, `Desktop`, `Up`, folder browsing, and path/filename input)
- **Inline Find bar** with live match count and highlighting (`Prev` / `Next`)
- **Line numbers gutter** (toggleable), **Mono / Sans** font toggle, and **10–28 pt zoom**
- **Selection & history:** Click, double-click word select, shift-click, drag select, Windows clipboard, and 128-step undo/redo
- **Status bar:** Live feedback plus `Ln X, Col Y · N words · N chars · UTF-8`
- **Unsaved indicator:** Amber `Unsaved` badge and `●` title marker when modified

> **Implementation note:** Blood `0.0.26`'s native MSVC x86 linker refuses `ui.desktop` (`win/desktop_win.c` pulls in `__asm__` through Windows headers), so this app uses a themed in-app Open / Save As modal instead of the OS file picker.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+N` | New document |
| `Ctrl+O` | Open file dialog |
| `Ctrl+S` | Save file |
| `Ctrl+Shift+S` | Save As dialog |
| `Ctrl+F` | Toggle Find bar |
| `Ctrl+A` | Select all |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / Cut / Paste |
| `Ctrl+Z` / `Ctrl+Y` (or `Ctrl+Shift+Z`) | Undo / Redo |
| `Ctrl+L` | Toggle line numbers |
| `Ctrl+Shift+T` | Toggle Dark / Light theme |
| `Ctrl+=` / `Ctrl+-` | Zoom in / out |
| `Esc` | Close Find bar or file dialog |

## Development Checks

```powershell
blood check
blood lint
blood test
```
