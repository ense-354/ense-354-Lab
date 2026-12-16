## ENSE 354 - Operating Systems and Real Time - Laboratory

# Lab 1: POSIX - UNIX - Linux

### University of Regina
### Faculty of Engineering and Applied Science - Software Systems Engineering

### Lab Instructor: [Trevor Douglas](mailto:trevor.douglas@uregina.ca)

## 1. POSIX, UNIX, and Linux
**UNIX** began as an operating system and developed into a family of systems with a common style of tools and programming interfaces. The UNIX name is also associated with conformance and certification against the Single UNIX Specification. A system being *UNIX-like* does not by itself establish certification. UNIX began at AT&T. Its source was licensed to universities and companies, so it wasn’t always “closed” in the sense of being unavailable, but it was subject to licensing restrictions. Different UNIX variants developed differences that made moving software between them difficult.

**POSIX** means *Portable Operating System Interface*. It is a family of standards describing interfaces that applications can use across operating systems. Its scope includes C interfaces, shell behavior, and command-line utilities. It specifies observable behavior rather than requiring a particular kernel implementation. For example, portable software can use documented file operations instead of depending on the internal design of a filesystem. POSIX standardized a common set of UNIX-style programming interfaces, shell behavior, and utilities. Developers could write applications against that standard instead of a particular vendor’s system. 

- See the [IEEE POSIX overview](https://standards.ieee.org/ieee/9945/12489/) and - - [Single UNIX Specification introduction](https://www.unix.org/overview.html).

**Linux** is a UNIX-like kernel. A distribution such as Debian combines that kernel with libraries, a shell, utilities, and a package manager. Many interfaces used by Linux applications follow POSIX, while Linux also provides extensions. Compatibility should be checked for the interfaces a program uses; it is not a claim that every distribution is certified UNIX. The [Linux standards manual](https://man7.org/linux/man-pages/man7/standards.7.html) explains the relevant standards.

| Term | What it describes | Example in this lab |
|---|---|---|
| UNIX | An operating-system heritage and a certified system specification | The command-line conventions behind the exercises |
| POSIX | Standard interfaces and behavior | Commands such as `grep` and interfaces such as `getpid()` |
| Linux | The kernel used by our development environment | Process execution, virtual memory, and filesystem access |
| Debian | A Linux distribution | The container's libraries, GCC, GDB, Bash, and APT |

### C versus POSIX

Standard C provides language features and library functions such as `printf()`, `malloc()`, and `rand()`. POSIX adds operating-system interfaces such as `getpid()`, `read()`, and `write()`. A POSIX function is not necessarily a direct kernel system call: libraries can implement interfaces or wrap kernel services.

POSIX portability is primarily about source interfaces and behavior. It does not mean a compiled ARM64 executable runs unchanged on an AMD64 computer. It also does not guarantee identical memory addresses or pseudorandom sequences on different systems.

## 2. Prepare the development environment

Use the course's Debian Dev Container in VS Code. Open it using **Dev Containers: Reopen in Container**, then choose **Terminal > New Terminal**. All commands below run **inside the Linux container**, not in a macOS or Windows host terminal.

Run:

```bash
pwd
uname -s
uname -m
whoami
gcc --version
gdb --version
make --version
```

`uname -s` should report `Linux`. `uname -m` may report `aarch64` or `x86_64`; both are suitable. If GCC or GDB is missing, check that VS Code is connected to the course container.

Create your work under the folder currently opened as the VS Code workspace, so source files remain on the host when the container is rebuilt:

First you will need to clone your working Repository from GitHub and you will create the following folders.

```bash
mkdir -p lab1/src lab1/bin lab1/evidence lab1/cli-commands
```

## 3. Exercise A: command-line operations

### A1. Read the manual 
```bash
cd lab1/cli-commands
pwd
man grep
```

In `man`, use `/pattern` to search, `n` for the next match, and `q` to quit.

