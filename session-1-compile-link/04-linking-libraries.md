# 04 — Linking and libraries

**Goals:** see what the linker actually does (symbols), recognise and fix the two classic linker errors, and build and use a static and a shared library.

## Setup

This chapter continues with the split synth from [03](03-headers-multiple-files.md). Paste the setup block from 03 first (it creates `~/build-course/03-split`), then:

```bash
rm -rf ~/build-course/04-link
cp -r ~/build-course/03-split ~/build-course/04-link
cd ~/build-course/04-link
ls
```

Compile the three object files:

```bash
clang++ -c main.cpp       -o main.o
clang++ -c oscillator.cpp -o oscillator.o
clang++ -c wav_writer.cpp -o wav_writer.o
```

## What's inside an object file: symbols

Every function (and global variable) has a name, a **symbol**. An object file contains a list of the symbols it **defines** and the ones it **needs** from somewhere else. `nm` shows that list (`-C` turns mangled names back into readable C++):

```bash
nm -C main.o | grep -E "Oscillator|writeWav|main"
nm -C oscillator.o | grep Oscillator
nm -C wav_writer.o | grep writeWav
```

You'll see something like:

```
main.o:          U Oscillator::Oscillator(double, double)
                 U Oscillator::next()
                 U writeWav(std::__cxx11::basic_string<…> const&, std::vector<float, …> const&, int)
                 T main

oscillator.o:    T Oscillator::Oscillator(double, double)
                 T Oscillator::next()

wav_writer.o:    T writeWav(std::__cxx11::basic_string<…> const&, std::vector<float, …> const&, int)
```

(`std::__cxx11::basic_string<…>` is what `std::string` really is. Don't worry if the constructor shows up twice, that's a compiler detail.)

- `U` = **undefined**: "I need this, someone else has it." These are the "holes" from [01](01-build-pipeline.md).
- `T` = defined here ("**t**ext" = code).

The linker's job in one sentence: **match every `U` with exactly one `T`.** Two things can go wrong: no `T` at all, or more than one.

> **macOS:** names have an extra leading underscore (`_main`), and `std::string` shows up as `std::__1::basic_string<…>`. Same meaning.

## Linker error 1: undefined symbol

Forget one object file when linking:

```bash
clang++ main.o oscillator.o -o synth
```

> **macOS:**
> ```
> Undefined symbols for architecture arm64:
>   "writeWav(std::__1::basic_string<…> const&, std::__1::vector<float, …> const&, int)", referenced from:
>       _main in main.o
> ld: symbol(s) not found for architecture arm64
> clang++: error: linker command failed with exit code 1
> ```

> **Linux:**
> ```
> /usr/bin/ld: main.o: in function `main':
> main.cpp:(.text+0x1a2): undefined reference to `writeWav(std::__cxx11::basic_string<…> const&, std::vector<float, …> const&, int)'
> clang++: error: linker command failed with exit code 1
> ```

Read it like this: **who** is missing (`writeWav(…)`), and **who wanted it** (`main` in `main.o`). No useful line number, because nothing is wrong in your code. The *build* is wrong.

Typical causes:

| Cause | Fix |
|---|---|
| a `.cpp`/`.o` isn't part of the build | add it (in CMake: to `add_executable`/`target_sources`) |
| function declared in the `.h`, but never written in the `.cpp` | write the definition |
| declaration and definition don't match (e.g. `int` vs `double` parameter) | make them match. They're two different functions for the linker! |
| a library isn't linked | add it (in CMake: `target_link_libraries`) |

In JUCE, this is almost always the first or the last row.

## Linker error 2: duplicate symbol

Add a little helper to `oscillator.h`. It converts decibels to a gain factor:

```bash
cat >> oscillator.h << 'EOF'

#include <cmath>
float dbToGain (float db) { return std::pow (10.0f, db / 20.0f); }
EOF
```

Compile both files that include `oscillator.h`, then link:

```bash
clang++ -c main.cpp       -o main.o
clang++ -c oscillator.cpp -o oscillator.o
clang++ main.o oscillator.o wav_writer.o -o synth
```

Compiling works fine! Each `.cpp` on its own has exactly one `dbToGain`. Only the linker sees that there are two:

> **macOS:**
> ```
> duplicate symbol 'dbToGain(float)' in:
>     main.o
>     oscillator.o
> ld: 1 duplicate symbols for architecture arm64
> ```

> **Linux:**
> ```
> /usr/bin/ld: oscillator.o: in function `dbToGain(float)':
> oscillator.cpp:(.text+0x0): multiple definition of `dbToGain(float)'; main.o:main.cpp:(.text+0x0): first defined here
> ```

Check with `nm -C main.o oscillator.o | grep dbToGain`: two `T`s.

`#pragma once` doesn't help here. It works *within one* `.cpp`, but every `.cpp` is compiled separately and gets its own copy.

Two fixes:

1. **Declaration in the `.h`, definition in a `.cpp`.** The clean, standard way.
2. Mark it **`inline`**: `inline float dbToGain (float db) { … }`. That tells the linker *"you'll see this several times, they're all the same, keep one"*. Fine for small functions.

Functions written **inside a class body** are automatically `inline`. That's why a header full of class code (like many in JUCE) doesn't cause this error.

Pick one fix, rebuild all three steps, and make sure it links.

## Libraries: many object files in one package

JUCE, the C++ standard library, CoreAudio: all of these are just **a lot of object files**, packed into a library so you don't have to list hundreds of `.o` files. There are two kinds.

### Static library (`.a`)

A static library is simply an archive (like a zip) of `.o` files:

```bash
ar rcs libsynth.a oscillator.o wav_writer.o
ar t libsynth.a
```

Link against it:

```bash
clang++ main.o -L . -l synth -o synth
./synth
```

- `-L .` → "also look for libraries in this folder"
- `-l synth` → "link `libsynth.a`" (the `lib` prefix and the extension are added automatically)

The linker copies only the needed object files **into** your program. `synth` works on its own, you could delete `libsynth.a` now.

> **Linux: order matters.** GNU `ld` reads from left to right and only takes from a library what's *already* needed. `clang++ -L . -l synth main.o -o synth` fails with *undefined reference*, because when it reads `libsynth.a`, nothing needs it yet. Rule: **libraries after the files that use them.** (macOS doesn't care. CMake gets this right for you.)

### Shared library (`.dylib` / `.so`)

A shared (or *dynamic*) library is **not** copied into your program. The program only remembers its name, and the system loads it **every time the program starts**.

Remove the static library first (otherwise the linker would pick that one):

```bash
rm -f libsynth.a
```

> **macOS:**
> ```bash
> clang++ -dynamiclib oscillator.cpp wav_writer.cpp -o libsynth.dylib
> clang++ main.o -L . -l synth -o synth_shared
> otool -L synth_shared      # which libraries does it need?
> ```

> **Linux:**
> ```bash
> clang++ -shared -fPIC oscillator.cpp wav_writer.cpp -o libsynth.so
> clang++ main.o -L . -l synth -o synth_shared
> ldd synth_shared           # which libraries does it need?
> ```

Now run it **from another folder**:

```bash
cd ..
./04-link/synth_shared
```

It links fine, but it doesn't **start**: the system can't find the library.

> **macOS:** `dyld: Library not loaded: libsynth.dylib`
>
> **Linux:** `error while loading shared libraries: libsynth.so: cannot open shared object file` (on Linux this even happens inside `04-link`)

A third kind of error, at **runtime**. For a quick fix, tell the loader where to look:

> **macOS:** `DYLD_LIBRARY_PATH=04-link ./04-link/synth_shared`
>
> **Linux:** `LD_LIBRARY_PATH=04-link ./04-link/synth_shared`

Real programs store a search path (the *rpath*) inside the program instead. CMake handles that.

### Static or shared?

| | Static (`.a`) | Shared (`.dylib`, `.so`) |
|---|---|---|
| Code ends up | inside your program | in a separate file |
| Program size | bigger | smaller |
| Update the library | rebuild the program | swap the file |
| At startup | nothing to find | the library must be found, or it won't start |

**For plugins:** a DAW loads your plugin, and it won't go looking for your private `.dylib`. That's why JUCE compiles everything into the plugin itself. The only shared libraries a plugin uses are the ones the system provides. Try `otool -L` (macOS) or `ldd` (Linux) on any program or plugin to see them.

### Libraries you link without noticing

`clang++` always adds the C++ standard library (`libc++` on macOS, `libstdc++` on Linux). That's where `std::vector` and `std::cout` live. You can see it in `otool -L synth` / `ldd synth`.

> **macOS:** system libraries come as *frameworks*: `-framework CoreAudio`, `-framework Cocoa`. JUCE adds the ones it needs automatically.

## Clean up

```bash
rm -rf ~/build-course/04-link
```

## Summary

- An object file **defines** symbols (`T`) and **needs** symbols (`U`). The linker matches every `U` with exactly one `T`. `nm -C` shows them.
- **Undefined symbol / undefined reference** → a definition is missing: file not in the build, function not written, signatures don't match, library not linked.
- **Duplicate symbol / multiple definition** → defined twice, usually a non-`inline` function in a header.
- Static library: `ar rcs libX.a *.o`, link with `-L <dir> -l X`, gets copied into the program.
- Shared library: loaded at startup, has to be found at runtime.

### Compiler error or linker error?

| You see… | It's the… | Look at… |
|---|---|---|
| `file.cpp:12:5: error: …` | compiler | that line |
| `file not found` (a header) | compiler | `-I` / include directories |
| `Undefined symbols` / `undefined reference` | linker | which files and libraries are in the build |
| `duplicate symbol` / `multiple definition` | linker | definitions in headers |
| `Library not loaded` / `cannot open shared object file` | loader (at runtime) | where the shared library is |
