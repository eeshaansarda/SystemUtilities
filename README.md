# System Utilities

Minimal `ls -n` and `cat` clones in C that talk to the Linux kernel directly through inline-assembly system calls.

## 🎓 About

CS3104 (Operating Systems) practical P1, University of St Andrews. Individual work.

## 🔧 What it does

* **`ls`**: lists a file or directory in the style of `ls -n`: permissions, link count, numeric user and group IDs, size, modification time and name. Directory names are printed in green. It takes one optional path (default `.`).
* **`cat`**: prints the files given, or standard input if no argument is passed.

![Coloured directories in the ls output](./report/color-ls.png)

## 🧠 How it works

* System calls are made with GCC inline `asm("syscall")`, with constraints placing the call number in `rax` and arguments in `rdi`, `rsi` and `rdx` as the x86-64 Linux convention requires. `ls` uses `open`, `stat`, `getdents` and `write`; `cat` uses `open`, `read` and `write`.
* Helpers such as `_strlen`, `print` and `intToString` are written by hand, so output does not go through `printf`.
* For a directory, `ls` opens it, reads entries with `getdents` into `struct linux_dirent`, joins each name to the directory path and `stat`s it to print the details.

## 🚀 Run it

Linux x86-64 only: the code uses Linux system call numbers and x86-64 registers, so it does not build on macOS. (A syntax check on macOS fails to find the Linux `stat` layout.) The steps below come from the Makefile and were not run here.

```bash
cd src
make
./ls            # current directory
./ls /
./cat blah.txt
./test.sh       # runs ls on several paths, press Enter between them
```

## ⚠️ Known limitation

The `total` line comes out after the entries rather than before them as in `ls -n`, since printing it first would need two passes over the directory (see the report's evaluation).

## 📄 Report

[`report/report.pdf`](./report/report.pdf) describes the design and shows sample output (sources: `report/report.org`, `report/report.tex`).
