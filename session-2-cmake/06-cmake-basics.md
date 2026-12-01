# 06 — Your first `CMakeLists.txt`

**Goals:** build the synth from session 1 with CMake, understand every line of a minimal `CMakeLists.txt`, and see with your own eyes that CMake runs the same compiler commands you typed by hand.

## Setup

We use the split synth from [03](../session-1-compile-link/03-headers-multiple-files.md), in the usual `src/` + `include/` layout. Paste the setup block from 03 first (it creates `~/build-course/03-split`), then:

```bash
rm -rf ~/build-course/06-cmake
mkdir -p ~/build-course/06-cmake/src ~/build-course/06-cmake/include
cp ~/build-course/03-split/*.cpp ~/build-course/06-cmake/src/
cp ~/build-course/03-split/*.h   ~/build-course/06-cmake/include/
cd ~/build-course/06-cmake
ls -R
```

## A first attempt

Create `CMakeLists.txt` in the project folder (next to `src/` and `include/`). The name is fixed, with exactly this spelling:

```bash
cat > CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.22)

project(Synth VERSION 1.0 LANGUAGES CXX)

add_executable(synth
    src/main.cpp
    src/oscillator.cpp
    src/wav_writer.cpp
)
EOF
```

Line by line:

| Line | Meaning |
|---|---|
| `cmake_minimum_required(VERSION 3.22)` | "this file needs at least CMake 3.22". Always the first line |
| `project(Synth VERSION 1.0 LANGUAGES CXX)` | name and version of the project. `CXX` = C++ (CMake's name for it) |
| `add_executable(synth …)` | "build a **program** called `synth` from these `.cpp` files". This is a **target** |

Notice: only `.cpp` files, like in session 1. (You *may* list headers too, then IDEs like Xcode show them in the project tree, but they're not compiled.)

### Configure

```bash
cmake -S . -B build
```

- `-S .` → the **s**ource folder (where `CMakeLists.txt` is) is the current folder
- `-B build` → put everything generated into the **b**uild folder `build/`

CMake prints which compiler it found and checks that it works. Then look at what it generated:

```bash
ls build
```

`Makefile`, `CMakeCache.txt` (all settings CMake found out, e.g. the path to the compiler), `CMakeFiles/` (internal stuff). No program yet, configuring doesn't compile anything.

### Build

```bash
cmake --build build
```

```
[ 25%] Building CXX object CMakeFiles/synth.dir/src/main.cpp.o
src/main.cpp:3:10: fatal error: 'oscillator.h' file not found
```

> **Linux:** CMake picks the system's default compiler `c++`, which is usually GCC. So the message looks like GCC's: `fatal error: oscillator.h: No such file or directory`. To use clang instead, configure with `cmake -S . -B build -DCMAKE_CXX_COMPILER=clang++` (in a fresh `build/` folder).

Seen that before? It's the **same compiler error** as in [03](../session-1-compile-link/03-headers-multiple-files.md#-i-where-are-the-headers): the headers are in `include/`, and nobody told the compiler. CMake doesn't magically guess it.

## Fixing it: target properties

Add two lines at the end of `CMakeLists.txt`:

```bash
cat >> CMakeLists.txt << 'EOF'

target_include_directories(synth PRIVATE include)
target_compile_features(synth PRIVATE cxx_std_17)
EOF
```

- `target_include_directories(synth PRIVATE include)` → when compiling `synth`, add `-I include`.
- `target_compile_features(synth PRIVATE cxx_std_17)` → compile `synth` with **at least** C++17. More on this [below](#the-c-version-target_compile_features).
- `PRIVATE` → "only for this target". What else there is → [07](07-targets-libraries.md).

Every `target_…` command starts with the **name of the target** it changes. That's the pattern for almost everything in CMake.

Build again. You don't need to configure again by hand: `cmake --build` notices that `CMakeLists.txt` changed and re-runs the configure step first.

```bash
cmake --build build
./build/synth
```

The program ends up in `build/`, and `tone.wav` in the folder you ran it from.

## The "aha": what does CMake actually run?

```bash
cmake --build build --clean-first --verbose
```

(`--clean-first` deletes the old results first, so everything is built again.)

Between CMake's own messages you'll find lines like these (shortened):

```
/usr/bin/c++ -I…/06-cmake/include -MD -MT … -MF ….o.d -o CMakeFiles/synth.dir/src/main.cpp.o -c …/src/main.cpp
/usr/bin/c++ -I…/06-cmake/include … -o CMakeFiles/synth.dir/src/oscillator.cpp.o -c …/src/oscillator.cpp
/usr/bin/c++ -I…/06-cmake/include … -o CMakeFiles/synth.dir/src/wav_writer.cpp.o -c …/src/wav_writer.cpp
/usr/bin/c++ … CMakeFiles/synth.dir/src/main.cpp.o CMakeFiles/synth.dir/src/oscillator.cpp.o CMakeFiles/synth.dir/src/wav_writer.cpp.o -o synth
```

Those are **your commands from session 1**: three times `-c` into a `.o`, then one link step. Find them:

- `-I…/include` ← `target_include_directories`
- `-c … -o ….o` ← compile only
- the last line ← the linker

And where is C++17? If your compiler uses C++17 or newer **by default** (recent clang and GCC do), CMake sees that `cxx_std_17` is already satisfied and adds nothing. With an older compiler you'll see `-std=gnu++17` (C++17 plus a few compiler extensions). The next section explains why.

### The C++ version: `target_compile_features`

C++ comes in versions: C++11, 14, 17, 20, 23. Each adds features (e.g. `std::optional` in C++17), and each compiler has a **default** it uses when you don't say anything. That default differs between compilers and versions. Check yours:

```bash
echo | clang++ -dM -E -x c++ - | grep __cplusplus
```

`201703L` means C++17, `202002L` C++20. (On Linux, also try `g++` instead of `clang++`. Recent GCC defaults to C++20.)

`target_compile_features(synth PRIVATE cxx_std_17)` doesn't mean "add `-std=c++17`". It's a **requirement**: *"`synth` needs a compiler mode of C++17 or newer."* CMake then decides what to do:

| Situation | What CMake adds |
|---|---|
| compiler default is already C++17 or newer | nothing |
| compiler default is older | `-std=gnu++17` (clang/GCC) |
| a library this target links requires `cxx_std_20` ([07](07-targets-libraries.md)) | the higher one wins: `-std=gnu++20` (if the default is lower) |
| a compiler with different flags (e.g. Microsoft's on Windows) | its own flag (`/std:c++17`) |

**Try it:** change `cxx_std_17` to `cxx_std_23` and build with `--verbose`. Now `-std=gnu++23` shows up, because no compiler uses C++23 by default (yet). Change it back afterwards.

**Why not just `target_compile_options(synth PRIVATE -std=c++17)`?** That works with clang and GCC, but CMake doesn't know what it means. It can't pass it on to other targets ([07](07-targets-libraries.md)), can't resolve "this one needs 17, that one 20", and it breaks with compilers that spell the flag differently. Use CMake's own commands for things CMake knows about. `target_compile_options` is for everything else, like `-Wall`.

**The other way you'll often see:** global variables at the top of `CMakeLists.txt`, before any target:

```cmake
set(CMAKE_CXX_STANDARD 17)            # use C++17 …
set(CMAKE_CXX_STANDARD_REQUIRED ON)   # … and fail if the compiler can't
set(CMAKE_CXX_EXTENSIONS OFF)         # -std=c++17 instead of -std=gnu++17
```

| | `target_compile_features(… cxx_std_17)` | `set(CMAKE_CXX_STANDARD 17)` |
|---|---|---|
| applies to | one target (and its users, if `PUBLIC`) | all targets created after this line |
| means | **at least** C++17 | **exactly** C++17 (the flag is always added) |
| passed on to users | yes, with `PUBLIC`/`INTERFACE` | no |

Both are fine. Modern CMake prefers the per-target version, because the requirement travels with the library. JUCE does this: its modules require C++17 themselves, so every plugin that links them gets at least C++17 automatically.

> **macOS:** the compiler shows up as `/usr/bin/c++` or `/Library/Developer/CommandLineTools/usr/bin/c++`, which is Apple's clang. You'll also see `-isysroot …/MacOSX.sdk` (where the system headers are) and `-arch arm64`.

And the mysterious `-MD -MT -MF ….o.d`? That makes the compiler write down **which headers it included** into a `.d` file, while it compiles. That's how CMake knows the header dependencies from C5 without you ever listing them:

```bash
cat build/CMakeFiles/synth.dir/src/main.cpp.o.d
```

## Only rebuild what changed

Watch the `Building CXX object …` lines:

```bash
cmake --build build                       # nothing to do
touch src/wav_writer.cpp
cmake --build build                       # only wav_writer.cpp, then link
touch include/oscillator.h
cmake --build build                       # main.cpp and oscillator.cpp, then link
```

(`touch` updates a file's timestamp, as if you had changed it.)

That's the table from [03](../session-1-compile-link/03-headers-multiple-files.md#what-needs-to-be-rebuilt), done automatically. To use all your CPU cores: `cmake --build build --parallel`.

## Try it: change the pitch from CMake

In session 1 you used `-DFREQUENCY=880`. In CMake, add this to `CMakeLists.txt`:

```cmake
target_compile_definitions(synth PRIVATE FREQUENCY=880)
```

Build, run, listen. Then check with `--verbose`: where does `-DFREQUENCY=880` appear? Which files got recompiled, and why all of them?

And warnings, like `-Wall -Wextra`:

```cmake
target_compile_options(synth PRIVATE -Wall -Wextra)
```

## Other generators: Ninja and Xcode

By default CMake generates `Makefile`s on macOS and Linux. With `-G` you pick another generator. A build folder is tied to its generator, so use a new folder:

```bash
cmake -S . -B build-ninja -G Ninja
cmake --build build-ninja
```

Same commands for you, `ninja` does the work (and uses all cores automatically).

> **macOS:** generate an Xcode project:
> ```bash
> cmake -S . -B build-xcode -G Xcode
> open build-xcode/Synth.xcodeproj
> ```
> Press Build in Xcode: same compiler calls, now in the Xcode log. Xcode puts the program into `build-xcode/Debug/synth`.

## `build/` and git

Everything in `build/` is generated. If something seems broken: `rm -rf build` and configure again. And it never goes into git:

```bash
echo "build*/" >> .gitignore
```

## Summary

```bash
cmake -S . -B build          # configure: CMakeLists.txt → build files
cmake --build build          # build: compile + link what changed
cmake --build build --verbose   # show the real compiler commands
```

```cmake
cmake_minimum_required(VERSION 3.22)
project(Synth VERSION 1.0 LANGUAGES CXX)

add_executable(synth src/main.cpp src/oscillator.cpp src/wav_writer.cpp)

target_include_directories(synth PRIVATE include)        # -I include
target_compile_features(synth PRIVATE cxx_std_17)        # -std=c++17
target_compile_definitions(synth PRIVATE FREQUENCY=880)  # -DFREQUENCY=880
target_compile_options(synth PRIVATE -Wall -Wextra)      # -Wall -Wextra
```

- `add_executable` creates a target. `target_…(<target> PRIVATE …)` sets its properties.
- CMake runs the same compiler and linker as in session 1, and the same errors come out.
- Header dependencies are found automatically (`.d` files).
