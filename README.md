# Compiling, Linking & CMake — from `clang++` to a JUCE plugin

What actually happens when you press "Build"? This course starts with the compiler and linker called by hand, so that CMake (and JUCE's `CMakeLists.txt`) stop being magic.

Every chapter stands on its own (≈15–20 min, with its own exercise), so you can pick one when there's time. The order below is the suggested one.

### Session 1 — Compiling and linking by hand

| Time | Topic | Material |
|---|---|---|
| 0–10 | What does "building" mean? | [01-build-pipeline.md](session-1-compile-link/01-build-pipeline.md) |
| 10–30 | Compiling a single file | [02-compiling.md](session-1-compile-link/02-compiling.md) |
| 30–50 | Headers and multiple files | [03-headers-multiple-files.md](session-1-compile-link/03-headers-multiple-files.md) |
| 50–80 | Linking and libraries | [04-linking-libraries.md](session-1-compile-link/04-linking-libraries.md) |
| 80–90 | Wrap-up: compiler error or linker error? | |

Exercises: [exercises-session-1.md](session-1-compile-link/exercises-session-1.md)

### Session 2 — CMake, and how JUCE uses it

| Time | Topic | Material |
|---|---|---|
| 0–15 | Why a build system? | [05-why-cmake.md](session-2-cmake/05-why-cmake.md) |
| 15–35 | Your first `CMakeLists.txt` | [06-cmake-basics.md](session-2-cmake/06-cmake-basics.md) |
| 35–55 | Targets and libraries | [07-targets-libraries.md](session-2-cmake/07-targets-libraries.md) |
| 55–70 | Debug and Release | [08-cmake-practical.md](session-2-cmake/08-cmake-practical.md) |
| 70–90 | Reading a JUCE `CMakeLists.txt` | [09-juce-cmake.md](session-2-cmake/09-juce-cmake.md) |

Exercises: [exercises-session-2.md](session-2-cmake/exercises-session-2.md)

## Reference

- [cheatsheet.md](cheatsheet.md) — compiler flags and CMake commands on one page

## How to read the material

- Code blocks are commands for you to type (or paste) into the terminal. Lines that start with `#` are comments that explain things. Don't type them.
- zsh users: run `setopt interactivecomments` once, so you can paste commands that contain `# comments`.
- `<something-in-angle-brackets>` is a placeholder. Replace the whole thing, brackets included.
- Boxes labelled **macOS** or **Linux** apply only to that system. Everything else works on both.
- Solutions are hidden in collapsible blocks. Try it yourself first.
