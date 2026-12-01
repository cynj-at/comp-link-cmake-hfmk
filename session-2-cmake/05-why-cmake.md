# 05 — Why a build system?

**Goals:** understand which problems a build system solves, what CMake does (and what it doesn't), and the two phases *configure* and *build*.

## What we did by hand

In session 1 you typed commands like these:

```bash
clang++ -std=c++17 -Wall -Wextra -I include -c src/main.cpp       -o main.o
clang++ -std=c++17 -Wall -Wextra -I include -c src/oscillator.cpp -o oscillator.o
clang++ -std=c++17 -Wall -Wextra -I include -c src/wav_writer.cpp -o wav_writer.o
clang++ main.o oscillator.o wav_writer.o -o synth
```

That's for **3 files**. A small JUCE plugin compiles your files **plus** the JUCE modules, with dozens of flags, include paths and system frameworks. Problems:

1. **Typing.** Nobody wants to write that by hand. A shell script (like `build.sh` in C3) helps, but it always rebuilds *everything*.
2. **What needs rebuilding?** Remember C5: changed a header → rebuild every `.cpp` that includes it. Forget one and you get strange bugs.
3. **Different systems.** macOS: `.dylib`, `-framework CoreAudio`, Xcode. Linux: `.so`, ALSA, a different linker. Windows: completely different compiler flags.
4. **Different tools.** One person uses Xcode, another CLion, another VS Code with the terminal. They all need to know how to build the project.

## Step 1: `make`, a "recipe" file

`make` is a tool from the 1970s, still everywhere. You write a `Makefile` with rules:

```make
# target: what it depends on
#     command to create it

synth: main.o oscillator.o wav_writer.o
	clang++ main.o oscillator.o wav_writer.o -o synth

main.o: main.cpp oscillator.h wav_writer.h
	clang++ -c main.cpp -o main.o

oscillator.o: oscillator.cpp oscillator.h
	clang++ -c oscillator.cpp -o oscillator.o

wav_writer.o: wav_writer.cpp wav_writer.h
	clang++ -c wav_writer.cpp -o wav_writer.o
```

Type `make` and it compares **timestamps**: if a target is older than one of the files it depends on, it runs the command. Change `oscillator.h` → `main.o` and `oscillator.o` get rebuilt, `wav_writer.o` doesn't. That's exactly the table from [03](../session-1-compile-link/03-headers-multiple-files.md#what-needs-to-be-rebuilt), written down once.

`ninja` is a modern, faster alternative to `make`, with the same idea.

But: you still write all compiler commands and **all header dependencies** by hand. Forget `oscillator.h` in one line and you're back at the C5 bug. And a `Makefile` doesn't help the Xcode user.

## Step 2: CMake, a generator

CMake goes one level higher. **You describe *what* you want** (a program called `synth` from these files, with this include folder, linked against that library). **CMake figures out *how***, and writes the build files for whatever tool you use.

```
                CMakeLists.txt         ← you write this (what)
                      │
     ┌────────────────┴──────────────┐
     │  1. CONFIGURE                 │   cmake -S . -B build
     │  find compiler, check system, │   (once, and when CMakeLists.txt changes)
     │  generate build files         │
     └────────────────┬──────────────┘
                      ▼
      build/   Makefile │ build.ninja │ synth.xcodeproj    ← generated (how)
                      │
     ┌────────────────┴──────────────┐
     │  2. BUILD                     │   cmake --build build
     │  make / ninja / xcodebuild    │   (every time you changed code)
     │  calls clang++ for you        │
     └────────────────┬──────────────┘
                      ▼
               synth  (or MyPlugin.vst3, .component, …)
```

**Important:** CMake doesn't compile anything itself. In the end, the same `clang++` commands from session 1 run. CMake just writes them for you, and gets the header dependencies right automatically.

### The two phases

| | Configure | Build |
|---|---|---|
| Command | `cmake -S . -B build` | `cmake --build build` |
| Does | reads `CMakeLists.txt`, finds the compiler, writes `build/` | compiles and links what's out of date |
| When | first time, and after changing `CMakeLists.txt` (`cmake --build` usually notices that and re-runs it) | after every code change |
| Errors here mean | something wrong in `CMakeLists.txt`, or something not installed | compiler or linker errors, like in session 1 |

### Out-of-source builds: everything in `build/`

All generated files (build files, `.o` files, the program) go into **one folder**, usually `build/`. Your source folder stays clean.

- Something weird going on? **Delete `build/` and configure again.** You lose nothing, it's all generated.
- `build/` never goes into git. Put it in your `.gitignore`.
- You can have several: `build-debug/`, `build-release/`, `build-xcode/`.

## What you'll describe in CMake

Everything from session 1 has a CMake counterpart. CMake thinks in **targets** (a program or a library) and their properties:

| Session 1 (by hand) | CMake |
|---|---|
| list of `.cpp` files → program | `add_executable(synth main.cpp oscillator.cpp …)` |
| `ar rcs libsynth.a …` | `add_library(synth STATIC …)` |
| `-I include` | `target_include_directories(…)` |
| `-L … -l synth`, `-framework …` | `target_link_libraries(…)` |
| `-D FREQUENCY=880` | `target_compile_definitions(…)` |
| `-std=c++17` | `target_compile_features(… cxx_std_17)` |
| `-O0 -g` / `-O2` | `CMAKE_BUILD_TYPE` = `Debug` / `Release` |
| knowing what to rebuild | automatic |

Keep this table in mind. You'll fill in the right column in [06](06-cmake-basics.md) and [07](07-targets-libraries.md).

## Why JUCE uses CMake

- It's the **standard** for C++ projects. Most libraries you'd want to use come with a `CMakeLists.txt`.
- **One project description for every IDE:** CLion and VS Code open CMake projects directly, and `cmake -G Xcode` generates an Xcode project.
- JUCE's alternative, the **Projucer**, generates IDE projects from a `.jucer` file. It works, but only for JUCE, and is harder to combine with other libraries. New JUCE projects mostly use CMake.

## Try it: install CMake

> **macOS:**
> ```bash
> brew install cmake ninja
> ```

> **Linux:** e.g. `sudo apt install cmake ninja-build` (Debian/Ubuntu) or `sudo pacman -S cmake ninja` (Arch).

```bash
cmake --version     # JUCE needs at least 3.22
ninja --version     # optional, but builds faster than make
```

## Summary

- A build system knows what depends on what and **rebuilds only what's out of date**.
- `make`/`ninja` run the commands. **CMake generates** the files for them (or for Xcode).
- Two phases: **configure** (`cmake -S . -B build`) and **build** (`cmake --build build`).
- Everything generated lives in `build/`. Delete it any time, never commit it.
- CMake thinks in **targets** with properties. Each one maps to something you did by hand in session 1.
