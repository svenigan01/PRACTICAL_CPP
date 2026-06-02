# PRACTICAL_CPP

Installation

1. Download Visual Studio Code - version 1.122.1

Version: 1.122.1 (user setup)
Commit: 8761a5560cfd65fdd19ce7e2bd18dab5c0a4d84e
Date: 2026-05-29T09:25:37+02:00
Electron: 39.8.8
ElectronBuildId: 13870025
Chromium: 142.0.7444.265
Node.js: 22.22.1
V8: 14.2.231.22-electron.0
OS: Windows_NT x64 10.0.26200

2. visit Extension Marketplace
Add Plugin C/C++ DevTools
Microsoft
microsoft.com
3,792,007
(14)
Enhanced development tools for C++ in VS Code

3. Search code runner plugin and install
Code Runner
Jun Han
40,328,427
(285)
Sponsor
Run C, C++, Java, JS, PHP, Python, Perl, Ruby, Go, Lua, Groovy, PowerShell, CMD, BASH, F#, C#, VBScript, TypeScript, CoffeeScript, Scala, Swift, Julia, Crystal, OCaml, R, AppleScript, Elixir, VB.NET, Clojure, Haxe, Obj-C, Rust, Racket, Scheme, AutoHotkey, AutoIt, Kotlin, Dart, Pascal, Haskell, Nim,

4. Download g++ onto windows
Location: https://winlibs.com/
Win64 (without LLVM/Clang/LLD/LLDB): Zip archive
GCC 15.2.0	✅ stable	BEST choice

5.  Extract to:
C:\mingw64

You should see:
C:\mingw64\bin\g++.exe

6. Open Environment Variables

Press:

Windows Key + R
Type: sysdm.cpl

Press Enter.

Then:
Click Advanced tab
Click Environment Variables...
3. Edit PATH

Under either:
User variables (only for your account), or
System variables (all users)

Select: Path
Click: Edit
Then: New

Add your MinGW bin folder, for example:
C:\mingw64\bin
Click OK on all windows.

PS C:\Windows\system32> g++ --version
g++.exe (MinGW-W64 x86_64-ucrt-posix-seh, built by Brecht Sanders, r7) 15.2.0
Copyright (C) 2025 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

