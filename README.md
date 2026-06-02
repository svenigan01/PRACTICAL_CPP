# C++ Development Environment Setup (Windows + VS Code)

## Prerequisites

This guide walks through setting up a complete C++ development environment on Windows using:

* Visual Studio Code (VS Code)
* GCC/G++ Compiler (MinGW-w64 via WinLibs)
* C/C++ Extension
* Code Runner Extension

---

## 1. Install Visual Studio Code

Download and install Visual Studio Code from:

https://code.visualstudio.com/

### Version Used

| Component | Version                                  |
| --------- | ---------------------------------------- |
| VS Code   | 1.122.1 (User Setup)                     |
| Commit    | 8761a5560cfd65fdd19ce7e2bd18dab5c0a4d84e |
| Electron  | 39.8.8                                   |
| Chromium  | 142.0.7444.265                           |
| Node.js   | 22.22.1                                  |
| OS        | Windows 10/11 x64                        |

---

## 2. Install Required VS Code Extensions

Open VS Code and navigate to:

**Extensions Marketplace** (`Ctrl + Shift + X`)

### C/C++ Extension

Install:

* **Name:** C/C++
* **Publisher:** Microsoft

Features:

* IntelliSense
* Syntax highlighting
* Code navigation
* Debugging support
* Build and compile integration

---

### Code Runner Extension

Install:

* **Name:** Code Runner
* **Publisher:** Jun Han

Features:

* Run C/C++ programs directly from VS Code
* Supports multiple programming languages
* Quick execution using the Run button

---

## 3. Install GCC/G++ Compiler

VS Code is only an editor. To compile C++ code, you must install a compiler.

### Download GCC

Visit:

https://winlibs.com/

Download:

**Win64 (without LLVM/Clang/LLD/LLDB) → Zip Archive**

Recommended version:

**GCC 15.2.0 (POSIX threads) + MinGW-w64 14.0.0 (UCRT)**

This version is stable and works well with VS Code.

---

## 4. Extract GCC

Extract the downloaded ZIP file to:

```text
C:\mingw64
```

Verify that the compiler exists:

```text
C:\mingw64\bin\g++.exe
```

---

## 5. Add GCC to Windows PATH

### Open Environment Variables

Press:

```text
Windows + R
```

Type:

```text
sysdm.cpl
```

Press **Enter**.

Navigate to:

```text
Advanced → Environment Variables
```

---

### Update PATH

Under either:

* User Variables
* System Variables

Select:

```text
Path
```

Click:

```text
Edit → New
```

Add:

```text
C:\mingw64\bin
```

Click **OK** to save all changes.

---

## 6. Restart VS Code

Close and reopen:

* VS Code
* PowerShell / Command Prompt terminals

This ensures the updated PATH variable is loaded.

---

## 7. Verify Installation

Open a new terminal and run:

```powershell
g++ --version
```

Expected output:

```text
g++.exe (MinGW-W64 x86_64-ucrt-posix-seh, built by Brecht Sanders, r7) 15.2.0
Copyright (C) 2025 Free Software Foundation, Inc.

This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

---

## 8. Test Your First C++ Program

Create a file named:

```text
hello.cpp
```

Add the following code:

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

Compile:

```powershell
g++ hello.cpp -o hello
```

Run:

```powershell
.\hello
```

Output:

```text
Hello, World!
```

---

## Troubleshooting

### Error: `g++ is not recognized`

Verify:

1. GCC is installed.
2. `g++.exe` exists in:

```text
C:\mingw64\bin
```

3. The following path is added to Environment Variables:

```text
C:\mingw64\bin
```

4. VS Code has been restarted after updating PATH.

---

## Setup Complete

Your Windows machine is now configured for C++ development using:

* Visual Studio Code
* GCC/G++ (MinGW-w64)
* C/C++ Extension
* Code Runner Extension

Happy Coding! 🚀
