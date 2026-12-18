# C Programming Bible

A structured, hands-on record of learning C from the ground up.

This repository combines:
- **Markdown lessons** for explanations, mental models, mistakes, and exercises.
- **Standalone C source files** for runnable examples and practice.
- **Progress records** that reflect demonstrated understanding, not just reading.

## Learning principles
1. Understand before memorizing.
2. Type, compile, run, modify, break, and debug examples.
3. Keep programs small and focused.
4. Do not mark a lesson complete until its ideas can be explained and applied independently.
5. Record mistakes and discoveries honestly.

## Repository map
| Area | Purpose |
|---|---|
| [01-fundamentals](01-fundamentals/README.md) | Program structure, data, I/O, operators, control flow, functions |
| [02-intermediate](02-intermediate/README.md) | Arrays, strings, pointers, structures, files |
| [03-memory-and-systems](03-memory-and-systems/README.md) | Memory, allocation, debugging |
| [04-advanced-c](04-advanced-c/README.md) | Function pointers, bitwise operations, preprocessor, build process |
| [exercises](exercises/README.md) | Cumulative drills |
| [mini-projects](mini-projects/README.md) | Small practical programs |
| [notes](notes/README.md) | Reference notes |
| [learning-log](learning-log/README.md) | Study sessions and reflections |

See [ROADMAP.md](ROADMAP.md) and [PROGRESS.md](PROGRESS.md).

## Toolchain
Current environment: Windows 11, MSYS2, GCC, GDB, and a code editor.

Recommended build command:
```bash
gcc -std=c11 -Wall -Wextra -Wpedantic source.c -o program
```
Run in MSYS2:
```bash
./program
```

Warnings are learning tools. Read and understand them rather than suppressing them.

## Lesson format
Objectives, prerequisites, explanations, annotated examples, standalone source files, expected output, debugging notes, guided experiments, independent exercises, knowledge checks, and personal notes.

## Current position
**Lesson 01 — Introduction to C Programming** is active and not yet complete. Variables and Data Types is next.

## Commit convention
Use one meaningful commit per completed lesson, bundling its documentation, source examples, exercises, and progress update. Example: `Complete Lesson 01: Introduction to C`.

Progress is measured by understanding and practice—not by rushing through a checklist.
