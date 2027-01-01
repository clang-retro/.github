# clang-retro

[![built with clang-retro](https://clang-retro.github.io/assets/brand/badges/built-with.svg)](https://clang-retro.github.io/)
[![maintained by Neo-Desktop](https://raw.githubusercontent.com/Neo-Desktop/Neo-Desktop/main/brand/neo-desktop-tag.svg)](https://github.com/Neo-Desktop)

clang-retro adds 16-bit and 32-bit targets for retro systems to LLVM and clang.
You can compile current C and C++ for DOS, Windows 1.x to Windows 11, Windows CE,
OS/2, CP/M, classic Mac OS, Mac OS X, NeXTSTEP, AmigaOS, Atari TOS, Philips CD-i,
classic UNIX, the Game Boy family, Nintendo DS, the original Xbox and 6502 systems.
Each SDK has a C library, system headers, examples and tests. The tests
run in emulators. You can redistribute all of the SDK files. They do not
use files from the vendor SDKs.

To get started, [install the compiler and an SDK](https://clang-retro.github.io/toolchain/install/).
One command installs them on Linux. The
[clang-retro website](https://clang-retro.github.io/) has all of the
documentation.

## Compiler, linker and C library

| Repository | Description |
| --- | --- |
| [llvm](https://github.com/clang-retro/llvm) | LLVM and clang with 16-bit and 32-bit targets for retro systems: DOS, 16-bit Windows, OS/2, CP/M, classic Mac OS (68k and PowerPC), AmigaOS, Atari TOS, Z80 and more. Its lld links DOS, Windows, OS/2 and VxD binaries. |
| [picolibc](https://github.com/clang-retro/picolibc) | Picolibc C library with system layers for retro targets: DOS, Windows, OS/2, CP/M, AmigaOS, Atari TOS, IRIX, Solaris and BSD. |
| [toolchain](https://github.com/clang-retro/toolchain) | Builds the clang-retro compiler and the full toolchain packages for Linux and Windows, and publishes them each night. |

## SDKs for DOS, Windows, OS/2 and CP/M

| Repository | Description |
| --- | --- |
| [dos-sdk](https://github.com/clang-retro/dos-sdk) | SDK for DOS programs with clang: builds the 8086 DOS sysroot (picolibc and libc++) for all memory models, and the clang-retro toolchain packages. |
| [win16-sdk](https://github.com/clang-retro/win16-sdk) | SDK for 16-bit Windows programs (Windows 1.x to 3.x): Windows 3.1 API headers, import lists and library build scripts for clang. |
| [win32-sdk](https://github.com/clang-retro/win32-sdk) | SDK for 32-bit and 64-bit Windows programs with clang: mingw-w64 sysroots for Win32s, Windows 95 to ME and Windows NT 3.1 to 11, with C++ libraries and tests. |
| [wince-sdk](https://github.com/clang-retro/wince-sdk) | SDK for Windows CE and Windows Mobile programs with clang: clean-room headers, coredll import libraries and start-up code for ARM, x86, MIPS and SuperH. |
| [os2-sdk](https://github.com/clang-retro/os2-sdk) | SDK for OS/2 programs with clang: 16-bit OS/2 1.x (NE) and 32-bit OS/2 2.0 to ArcaOS (LX). Headers, Presentation Manager and DLL tools. |
| [cpm-sdk](https://github.com/clang-retro/cpm-sdk) | SDK for CP/M programs with clang: CP/M-86 on the 8086, and CP/M-80 on the Z80, 8080 and 8085. C library, BDOS calls and an emulator. |

## SDKs for Apple and NeXT systems

| Repository | Description |
| --- | --- |
| [mac-sdk](https://github.com/clang-retro/mac-sdk) | SDK for classic Mac OS applications on 68k and PowerPC (System 0.1 to Mac OS 9): Toolbox headers, libraries and examples for clang. |
| [macosx-sdk](https://github.com/clang-retro/macosx-sdk) | SDK for Mac OS X 10.0 to macOS 10.13 on PowerPC and Intel, and macOS 11 and later, with clang. Programs link with stub libraries. All files are redistributable. |
| [nextstep-sdk](https://github.com/clang-retro/nextstep-sdk) | SDK for NeXTSTEP and OPENSTEP programs with clang on the 68k and i386: C library, Objective-C runtime, Foundation, AppKit and libc++. No files from NeXT or Apple. |

## SDKs for Amiga, Atari and CD-i

| Repository | Description |
| --- | --- |
| [amiga-sdk](https://github.com/clang-retro/amiga-sdk) | SDK for AmigaOS programs (Kickstart 1.3 to 3.x, all 68k CPUs): C library, AmigaOS headers, libamiga and examples for clang. |
| [atari-sdk](https://github.com/clang-retro/atari-sdk) | SDK for Atari ST, STe, TT and Falcon programs (TOS 1.0 to 4.x and EmuTOS): C library, GEMDOS, BIOS and XBIOS calls, and GEM AES and VDI for clang. |
| [cdi-sdk](https://github.com/clang-retro/cdi-sdk) | SDK for Philips CD-i programs with clang: OS-9/68K modules with a C library, all OS-9 system calls, libc++ and libcdi for display, controller, sound and video. |

## SDKs for UNIX systems

| Repository | Description |
| --- | --- |
| [unix-sdk](https://github.com/clang-retro/unix-sdk) | Sysroots, examples and tests for classic UNIX systems with clang: SGI IRIX, Solaris (SPARC and x86), FreeBSD and NetBSD. |
| [sco-sdk](https://github.com/clang-retro/sco-sdk) | SDK for SCO UnixWare and OpenServer programs with clang: sysroot, examples and tests for 32-bit x86. No files from SCO. |
| [aix-sdk](https://github.com/clang-retro/aix-sdk) | SDK for IBM AIX programs with clang: sysroots, examples and tests for AIX 3.2 to 7.2 on PowerPC and AIX PS/2 on x86. No files from IBM. |

## SDKs for consoles and 6502 computers

| Repository | Description |
| --- | --- |
| [mos-sdk](https://github.com/clang-retro/mos-sdk) | SDK for 6502 computers and consoles (Commodore, Apple II, Atari, NES and more). It is the llvm-mos SDK, built with clang-retro. |
| [gb-sdk](https://github.com/clang-retro/gb-sdk) | SDK for Game Boy programs with clang: SM83 start-up code, picolibc and tests in mGBA. |
| [gba-sdk](https://github.com/clang-retro/gba-sdk) | SDK for Game Boy Advance programs with clang: start-up code, hardware library, picolibc, libc++ and a ROM tool. |
| [nds-sdk](https://github.com/clang-retro/nds-sdk) | SDK for Nintendo DS programs with clang: libnds (BlocksDS), picolibc, libc++, a ROM packer and tests in DeSmuME. |
| [xbox-sdk](https://github.com/clang-retro/xbox-sdk) | Clean-room SDK for original Xbox (XBE) programs with clang: picolibc, all kernel exports, an XBE tool and a kernel model for tests. |

## Graphics and user interface libraries

| Repository | Description |
| --- | --- |
| [softgl](https://github.com/clang-retro/softgl) | Software renderer for OpenGL 3.0, OpenGL ES 2.0, GLU 1.3 and IRIS GL, on the design of the Windows NT opengl32.dll. It runs on a 68000 without a floating-point unit. |
| [softgfx](https://github.com/clang-retro/softgfx) | Clean-room implementation of WinG, DirectDraw, Direct3D, DirectInput, DirectSound, DirectPlay and Glide 2.x for Linux, Mac OS X, Windows 3.x and DOS. |
| [consoleui](https://github.com/clang-retro/consoleui) | Full-screen libraries for 16-bit DOS programs made with clang-retro: BGI, Microsoft C graphics, Fastgraph, PDCurses, Character Windows, TCXL and Turbo Vision. |
| [softqd3d](https://github.com/clang-retro/softqd3d) | QuickDraw 3D for the classic Mac OS, from Quesa. It draws with Apple OpenGL on PowerPC and with softgl on 68k Macs. |
| [mfc](https://github.com/clang-retro/mfc) | Independent implementation of the Microsoft Foundation Classes (MFC) API. It builds MFC programs with clang or MinGW-w64, without Visual C++. Supports Linux, Mac OS X, Windows, Haiku and more. |

## Other libraries and templates

| Repository | Description |
| --- | --- |
| [unicows](https://github.com/clang-retro/unicows) | Free replacement for the Microsoft Layer for Unicode (unicows.dll). It lets Unicode programs run on Windows 95, 98 and ME. |
| [JWlink](https://github.com/clang-retro/JWlink) | Archive of the JWlink linker. The lld of clang-retro/llvm now links the DOS, Windows, OS/2 and VxD binaries. |
| [opencow](https://github.com/clang-retro/opencow) | Archive of Opencow, an open-source Microsoft Layer for Unicode. clang-retro/unicows replaces it. |
| [tinygo](https://github.com/clang-retro/tinygo) | TinyGo, the Go compiler for small places, built with clang-retro. It runs Go programs on AmigaOS and 32-bit DOS. |
| [rarkit](https://github.com/clang-retro/rarkit) | Small, portable archiver for RAR 1.5 to 5.0 archives, written in C. |
| [cmake-template](https://github.com/clang-retro/cmake-template) | Blank CMake project for clang-retro. Set the platform, and it builds a program for DOS, Windows, AmigaOS, Atari ST, Mac OS X, AIX and more. |

## Website

The [clang-retro.github.io](https://github.com/clang-retro/clang-retro.github.io)
repository has the source of the [clang-retro website](https://clang-retro.github.io/).
