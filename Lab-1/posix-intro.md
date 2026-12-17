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

### A2. Search and redirect output

```bash
grep 'sys' /etc/passwd
grep 'sys' /etc/passwd > test-cli
cat test
grep -n 'sys' /etc/passwd

`/etc/passwd` describes local accounts; these results vary between systems. This task searches for the substring `sys` anywhere on a line, not just in the username. A search with no matches creates an empty redirected file and returns status 1; that is not a broken `grep` installation. Do not modify `/etc/passwd`.

Answer these in a text file in the cli-commands directory:

1. What is the difference between displaying output and redirecting it with `>`?
2. What happens if you repeat a command that redirects with `>` to an existing file?
3. How does `>>` differ from `>`?
4. Why might your output differ from another student's?

### A3. Rename, copy, and inspect permissions

```bash
mv test-cli account
cp account account.backup
chmod u=rw,go= account
ls -l account account.backup
pwd
```

For `account`, the permission characters should be `-rw-------`: the owner can read and write; group members and others have no permissions. `chmod o-rwx account` would remove permissions only from *others*, leaving any group permissions unchanged. Our command intentionally removes both group and other access.

Explain the permission string and the difference between `cp` and `mv`. Do not use `sudo` for this exercise: testing as root does not demonstrate ordinary user's access restrictions.

## 4. Guided sample: process memory and a logic error

A process normally uses several kinds of virtual-memory regions. Executable instructions occupy code mappings; global and static objects have storage lasting for the program's execution; automatic local objects commonly occupy stack frames; dynamically allocated objects come from an allocator, often described as the heap. Actual layouts depend on the compiler, loader, allocator, architecture, and operating system.

Scope and lifetime are different: a local `static` variable has function scope but persists between calls. A pointer variable and the allocation it points to are also separate objects. Address-space layout randomization (ASLR) can change addresses between executions. Do not assume a fixed ordering of objects or that every allocation appears in one contiguous “heap.”

### B1. Create and compile the sample

Save the following as `lab1/src/memory_debug.c`. It contains **one deliberate logic error**: it prints a total of 12 where the intended total is 20. It does not deliberately access invalid memory.

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

static int initialized_global = 354;
static int zero_global;

static int sum_values(const int *values, size_t count)
{
    static unsigned calls;
    int total = 0;
    ++calls;
    printf("sum_values call %u; static object at %p\n",
           calls, (void *)&calls);

    /* Deliberate bug: the final element is skipped. */
    for (size_t i = 0; i + 1 < count; ++i)
    {
        total += values[i];
    }
    return total;
}

int main(void)
{
    int source[] = {2, 4, 6, 8};
    size_t count = sizeof source / sizeof source[0];
    int *copy = malloc(count * sizeof *copy);
    if (copy == NULL)
    {
        perror("malloc");
        return EXIT_FAILURE;
    }

    for (size_t i = 0; i < count; ++i)
    {
        copy[i] = source[i];
    }

    printf("PID: %ld\n", (long)getpid());
    printf("initialized global: %p\n", (void *)&initialized_global);
    printf("zero-initialized global: %p\n", (void *)&zero_global);
    printf("local array: %p\n", (void *)source);
    printf("local pointer object: %p\n", (void *)&copy);
    printf("allocated array: %p\n", (void *)copy);

    int result = sum_values(copy, count);
    printf("Total: %d (expected 20)\n", result);
    free(copy);
    return EXIT_SUCCESS;
}
```

From the workspace root:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -g -O0 memory_debug.c -o ../bin/memory_debug
../lab1/bin/memory_debug
```
`-g` includes debug information; `-O0` disables optimization to make source-level stepping easier. Warning flags help identify suspicious code, but a warning-free build does not establish correctness. `_POSIX_C_SOURCE` requests a POSIX interface set from the headers; it does not change the kernel.

### B2. Configure VS Code to use GDB

Install the Microsoft **C/C++** extension in the container if it is not already installed. Create `.vscode` at the **workspace root**, alongside `lab2`. If either configuration file already exists, merge the task or configuration into its existing array rather than replacing other course settings.

Save this as `.vscode/tasks.json`:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build Lab 2 memory sample",
      "type": "process",
      "command": "/usr/bin/gcc",
      "args": [
        "-std=c11", "-Wall", "-Wextra", "-Wpedantic", "-g", "-O0",
        "${workspaceFolder}/lab2/src/memory_debug.c",
        "-o", "${workspaceFolder}/lab2/bin/memory_debug"
      ],
      "problemMatcher": ["$gcc"],
      "group": {"kind": "build", "isDefault": true}
    }
  ]
}
```

Save this as `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Lab 2: debug memory sample",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/lab2/bin/memory_debug",
      "cwd": "${workspaceFolder}/lab2",
      "args": [],
      "stopAtEntry": false,
      "externalConsole": false,
      "MIMode": "gdb",
      "miDebuggerPath": "/usr/bin/gdb",
      "preLaunchTask": "Build Lab 2 memory sample"
    }
  ]
}
```

The build task compiles the executable before each debug session. The `program` path tells GDB which executable to load.


### B3. Find the bug using evidence

1. Open `memory_debug.c`. Click beside `int result = sum_values(copy, count);` to set a breakpoint.
2. In **Run and Debug**, select **Lab 2: debug memory sample** and start debugging. Execution stops before that statement runs.
3. In **Watch**, add `count`, `copy[0]`, `copy[3]`, `copy`, and `&copy`. Explain the last two expressions.
4. Use **Step Into** to enter `sum_values`. Use **Step Over** to advance through its statements. Watch `i` and `total` while they are in scope. Values outside their scope may be unavailable; that is expected.
5. Set a second breakpoint on `total += values[i];`. Continue between loop iterations and record `i`, `values[i]`, and `total` **before and after** each addition.
6. Confirm which array element is never added. Inspect the loop condition and explain why the loop stops early.
7. Stop debugging, correct the condition to process all `count` elements, and restart. Confirm that the output is now 20.
8. Add a second call to `sum_values` in `main`, before `free(copy)`. Observe how `calls` and `total` behave differently across calls.

## Assignment

### Descending Sort
Write a descending sort algorithm with this function prototype:

```c
static void sort_descending(int values[], size_t count)
```

