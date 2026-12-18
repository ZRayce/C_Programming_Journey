# Lesson 01 — Introduction to C Programming

![Language](https://img.shields.io/badge/Language-C-blue?style=flat-square&logo=c)
![Standard](https://img.shields.io/badge/Standard-C11-informational?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=flat-square)

> **Status: In progress.** Read, experiment, and complete the exercises. The examples are reference material; understanding must be demonstrated through your own work.

## Learning objectives
- [ ] Describe what C is and where it is used.
- [ ] Explain source code, compiler, diagnostics, and executable.
- [ ] Identify the main parts of a small C program.
- [ ] Explain `#include <stdio.h>`, `main`, `printf`, and `return 0`.
- [ ] Compile and run a program using GCC.
- [ ] Recognize a simple syntax error and repair it.
- [ ] Write a small output-only program without copying the example.

## 1. What is C?
C is a general-purpose, compiled programming language. It lets programmers express operations on data and interact with memory and system resources.

C is commonly used for operating systems and utilities, embedded systems, compilers, device drivers, and performance-sensitive software. It is powerful, but requires careful reasoning about types, memory, and program behavior. We will build those skills gradually.

## 2. From source code to a running program
A C source file is human-readable text, usually saved with a `.c` extension. A compiler such as GCC translates it into machine code and produces an executable with help from the toolchain.

```text
source.c  ->  compiler/toolchain  ->  executable  ->  run
```

| Term | Meaning |
|---|---|
| Source code | C instructions written by a programmer |
| Compiler | Tool that translates and checks source code |
| Diagnostic | A warning or error reported by a development tool |
| Executable | Program file the operating system can run |
| Debugger | Tool for inspecting program execution |

An editor helps write code. An IDE combines an editor with development tools. GCC is the compiler; MSYS2 provides a Windows development environment and package manager.

## 3. The shape of a minimal C program
Open `code/lesson-01/hello_world.c`:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\\n");
    return 0;
}
```

| Part | Meaning |
|---|---|
| `#include <stdio.h>` | Makes declarations for standard I/O functions such as `printf` available. |
| `int main(void)` | Defines the `main` function, where execution of a hosted C program begins. |
| `{` and `}` | Mark the beginning and end of the function body. |
| `printf(...)` | Writes formatted output to standard output. |
| `"Hello, World!\\n"` | String literal; `\\n` moves output to a new line. |
| `;` | Ends this expression statement. |
| `return 0;` | Returns zero from `main`, conventionally indicating success. |

Remember:
- `#include` is a preprocessor directive.
- `main` is a function, not a keyword.
- `printf` is a standard library function declared by `stdio.h`.
- C is case-sensitive: `main`, `Main`, and `MAIN` are different identifiers.
- Many statements end with semicolons. A function definition does not end with a semicolon after its closing brace.

## 4. Compile and run with GCC
From the repository root, navigate to the example folder:

```bash
cd 01-fundamentals/code/lesson-01
```

Compile:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic hello_world.c -o hello_world
```

Run in MSYS2:

```bash
./hello_world
```

Expected output:

```text
Hello, World!
```

| Option | Purpose |
|---|---|
| `-std=c11` | Selects the C11 language standard |
| `-Wall` | Enables many common warnings |
| `-Wextra` | Enables additional warnings |
| `-Wpedantic` | Warns about non-standard extensions |
| `-o hello_world` | Names the output executable |

Read the first useful compiler diagnostic carefully. Exact wording and line numbers can vary by GCC version. A diagnostic is a clue, not a substitute for understanding the code.

## 5. Experiment — multiple messages
Open `multiple_messages.c`. It uses several `printf` calls:

```c
#include <stdio.h>

int main(void)
{
    printf("My C programming journey\\n");
    printf("One line at a time.\\n");
    printf("One concept at a time.\\n");
    return 0;
}
```

Expected output:

```text
My C programming journey
One line at a time.
One concept at a time.
```

Change the text. Remove one newline escape and observe how the output changes.

## 6. Another output function — puts
The standard library also provides `puts`, which writes a string followed by a newline.

```c
#include <stdio.h>

int main(void)
{
    puts("Hello from puts!");
    return 0;
}
```

- `puts("text")` is convenient for a plain line of text.
- `printf("text")` supports formatted output, which we will explore later.

Runnable version: `code/lesson-01/puts_hello.c`.

## 7. Practice exercises
Complete the TODO sections in `exercises/lesson-01/`.

### A — Personal introduction
File: `personal_introduction.c`
Print a name or nickname you choose to share, your current learning goal, and one reason you want to learn C.

### B — ASCII art
File: `ascii_art.c`
Print a small text-based design. Keep the edges aligned and use newline escapes to control the layout.

### C — Multi-line display
File: `multi_line_display.c`
Print at least four lines. Experiment with multiple newline escapes in one string and with separate output calls.

## 8. Debugging experiment — break and repair
Temporarily remove the semicolon after a `printf` statement:

```c
#include <stdio.h>

int main(void)
{
    printf("This line has no semicolon")
    return 0;
}
```

Compile it. GCC should report a syntax error near the following statement, though the exact diagnostic varies. Restore the missing semicolon and compile again.

The lesson: a tiny syntax mistake can affect how the compiler interprets nearby code.

## 9. Final challenge — terminal identity screen
File: `terminal_identity.c`

Create a terminal screen containing a title or alias, a short introduction, an ASCII border, and a line describing what you are learning. Try your own version before looking at the working reference in the code folder.

## 10. Knowledge check
Answer in your own words:
1. What is the difference between C source code and an executable?
2. What job does a compiler perform?
3. Why do these examples include `stdio.h`?
4. What is the role of `main`?
5. What does `printf` do?
6. What does `\\n` represent inside a string?
7. Why does a missing semicolon cause a compilation problem?
8. What does returning zero from `main` conventionally communicate?

## Completion criteria
- [ ] I can explain the structure of the Hello World program.
- [ ] I compiled and ran the examples myself.
- [ ] I completed all three practice exercises.
- [ ] I created my own terminal identity screen.
- [ ] I answered the knowledge check without copying.
- [ ] I can explain and fix the missing-semicolon experiment.

**Do not mark this lesson complete until these criteria are demonstrated.**

## Personal learning notes
- **What I understood:**
- **What confused me:**
- **Mistake I encountered and how I fixed it:**
- **What I want to practice again:**

**Next lesson:** Variables and Data Types — to be created after this foundation is secure.
