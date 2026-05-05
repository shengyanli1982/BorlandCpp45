# Borland C++ 4.52 — Professional Development System

**Version:** 4.52 (updated from 4.51 with Windows 95 API headers and VBX enhancements)

This is a pre-installed, ready-to-use copy of Borland C++ 4.52. No further extraction or installation is required — just set up the environment variables and start compiling.

## What Is Borland C++ 4.52?

Borland C++ 4.52 is the final update to the 4.5x series of Borland's professional C/C++ development environment for DOS and Windows. Version 4.52 primarily upgrades header files and import libraries to support Windows 95 programming, and includes OWL 2.52 libraries with adjusted structure definitions for the new Win32 headers. Key features inherited from 4.5 include:

- Complete OLE2 encapsulation via ObjectWindows classes and the ObjectComponents Framework (OCF), supporting both 16-bit and 32-bit
- IDE with TargetExpert, AppExpert, and ClassExpert for OLE2 development
- Faster default compiler back-end with optional Pentium scheduler support (`BCC32A.EXE`)
- 32-bit VBX control support
- OpenHelp — enhanced Windows Help search engine
- Turbo Profiler (TPROF / TPROFW) for 16-bit profiling
- WinRun — launch Windows applications from a DOS prompt
- BGI (Borland Graphics Interface) for DOS graphics programming

## Quick Start

1. **Set environment variables** — adapt the paths to match your actual location, then run from a DOS prompt:

    :: Edit the paths below to match your install location, e.g.:
    SET PATH=C:\BORLANDCPP45\BIN;%PATH%
    SET INCLUDE=C:\BORLANDCPP45\INCLUDE
    SET LIB=C:\BORLANDCPP45\LIB
    SET TMP=C:\TMP

2. **Compile a 16-bit DOS program**:

    BCC hello.cpp

3. **Compile a 32-bit Windows program**:

    BCC32 hello.cpp

4. **Launch the IDE**:

    BCW

## Directory Layout

| Path | Contents |
|------|----------|
| `BIN\` | Compilers (`BCC.EXE`, `BCC32.EXE`, `BCC32A.EXE`), linker (`TLINK.EXE`, `TLINK32.EXE`), librarian (`TLIB.EXE`), IDE (`BCW.EXE`), Turbo Debugger (`TD.EXE`, `TDW.EXE`, `TD32.EXE`), Turbo Profiler (`TPROF.EXE`, `TPROFW.EXE`), resource tools (`BRCC.EXE`, `BRCC32.EXE`, `BRC.EXE`, `BRC32.EXE`, `WORKSHOP.EXE`), MAKE (`MAKE.EXE`, `MAKER.EXE`), and numerous supporting DLLs/utilities |
| `INCLUDE\` | C/C++ header files: standard library, Windows API (Win16/Win32), OWL, OCF, OSL, CLASSLIB, BIVBX, MAPI, RPC, OpenGL, and more |
| `LIB\` | Static libraries, import libraries (`IMPORT.LIB`, `IMPORT32.LIB`, `MSEXTRA.LIB`), startup objects (`C0*.OBJ`), OWL/OCF/BIDS libraries, BGI/graphics libraries, and VBX support libraries |
| `BGI\` | Borland Graphics Interface drivers and fonts for DOS graphics programming |
| `SOURCE\` | Source code for RTL, OWL, OCF, CLASSLIB, and keyboard drivers |
| `EXAMPLES\` | Sample programs for CLASSLIB, OWL, OCF, DOS, Windows, IDE projects, and Turbo Profiler |
| `DOC\` | Documentation files: compatibility notes, OLE error codes, EasyWin, BIVBX, Turbo Debugger notes, and more |
| `PIPELINE\` | Pipeline-related files |
| `EXPERT\` | AppExpert / ClassExpert templates |
| `ADDONHLP\` | Additional help files |

## Key Tools

| Tool | Purpose |
|------|---------|
| `BCC.EXE` | 16-bit C/C++ command-line compiler |
| `BCC32.EXE` | 32-bit C/C++ command-line compiler (default back-end) |
| `BCC32A.EXE` | 32-bit compiler with Pentium scheduler optimization |
| `BCW.EXE` | IDE (Integrated Development Environment) for Windows |
| `BCWS32.EXE` | 32-bit IDE compiler server (default) |
| `BCWS32A.EXE` | 32-bit IDE compiler server (Pentium-optimized) |
| `TLINK.EXE` | 16-bit linker |
| `TLINK32.EXE` | 32-bit linker |
| `TLIB.EXE` | Library manager |
| `TD.EXE` | Turbo Debugger for DOS |
| `TDW.EXE` | Turbo Debugger for Windows (16-bit) |
| `TD32.EXE` | Turbo Debugger for Win32 |
| `TPROF.EXE` / `TPROFW.EXE` | Turbo Profiler (DOS / Windows) |
| `MAKE.EXE` / `MAKER.EXE` | Make utility (protected-mode / real-mode) |
| `IMPLIB.EXE` | Import library generator |
| `BRCC.EXE` / `BRCC32.EXE` | Resource compiler (16-bit / 32-bit) |
| `WORKSHOP.EXE` | Resource Workshop (visual resource editor) |
| `GREP.COM` | Text search utility |
| `TDUMP.EXE` | Object file dumper / viewer |
| `WINSIGHT.EXE` | Windows message spy tool |
| `OPENHELP.EXE` | Help file search engine |

## Platform & System Requirements

Borland C++ 4.52 is a **Windows 3.x-era** C/C++ development environment. Starting from version 4.0 (1993), Borland dropped the MS-DOS IDE and moved exclusively to a Windows-based IDE (`BCW.EXE`) — a 16-bit Windows application designed for **Windows 3.1 / Windows for Workgroups 3.11**. The command-line compilers (`BCC.EXE`, `BCC32.EXE`) can also run from a DOS prompt.

Version 4.52 (1995) adds **official support for Windows 95** programming — primarily through updated Win32 API header files and import libraries, plus OWL 2.52 with adjusted structure definitions. This enables you to *target* Windows 95, but the IDE itself remains a 16-bit Windows 3.x program that runs under Windows 95 via backward compatibility.

The product also runs on **Windows NT 3.5+** and **OS/2** (with WinOS/2 support), with some limitations noted in `INSTALL.TXT`. Win32s 1.30 is included for 32-bit development on Windows 3.1.

> **Reference:** Wikipedia — "4.52 (1995): Official support for Windows 95, OWL 2.5. Last version [of the 4.x series]."

- 386 or greater microprocessor
- 4 MB RAM (minimum, command-line tools); 8 MB RAM (full installation with IDE and 32-bit tools)
- DOS 4.01 or later; Windows 3.1 or later
- 25–100 MB disk space depending on configuration

## Building 16-bit Applications

BCC hello.cpp

To compile and link separately:

BCC -c hello.cpp
TLINK c0s hello, hello, cs.lib

## Building 32-bit Applications

BCC32 hello.cpp

To compile and link separately:

BCC32 -c hello.cpp
TLINK32 c0x32 hello, hello, import32 cw32

For Pentium-optimized code:

BCC32A -5 hello.cpp

## Compatibility Notes

- Do not install over previous Borland C++ directories from versions 4.5 or earlier — files are not compatible with older tools and libraries.
- If you used Turbo Assembler 4.0, Borland Power Pack for DOS, or CodeGuard with a prior installation, you must reinstall those products after installing Borland C++ 4.52.
- The `NOEHxx` libraries eliminate exception-handling overhead for programs that don't need it. Link them before the standard runtime library.
- 32-bit OLE2 projects must define `INC_OLE2` and set identifier length to 55 (`-i55`).
- When linking OLE2 modules, the OLE2 import library must come before the RTL import library.
- Avoid long file names (more than 8.3 format) when working under Windows NT.
- MASM 5.1 compatibility: use `-K2` compiler option with BC++ 3.1 RTL includes for two-character-type mode.

## Documentation Files

| File | Description |
|------|-------------|
| `README.TXT` | Full release notes, new features, and important information |
| `INSTALL.TXT` | Installation instructions and troubleshooting |
| `DOC\COMPAT.TXT` | Compatibility notes for upgrading from earlier versions |
| `DOC\OLE_ERRS.TXT` | OLE error codes reference |
| `DOC\HELPME.WRI` | Common problems and solutions |
| `DOC\BIVBX.WRI` | VBX support documentation |
| `DOC\OWLDOC.WRI` | ObjectWindows documentation notes |
| `DOC\EASYWIN.TXT` | EasyWin (character-mode Windows apps) notes |
| `DOC\TD_ASM.TXT` | Turbo Debugger assembly-level debugging |
| `DOC\TD_UTILS.TXT` | Turbo Debugger utility notes |

## License

(C) Copyright 1993–1994, Borland International. All rights reserved.

This copy is provided for educational and retro-computing purposes. Borland C++ 4.52 was the final release of the 4.5x series before Borland shifted focus to the 5.x product line.