# Cheatsheet — Compiling, Linking & CMake

Everything from the course on a few pages. The links (→) lead to the chapter with the full explanation.

**Placeholders:** `<file>`, `<dir>`, `<target>`, `<name>`, `<version>`: replace them, including the brackets.

---

## 1. The pipeline → [01](session-1-compile-link/01-build-pipeline.md)

```
 .cpp ──preprocessor──► C++ text ──compiler──► .o ─┐
 .cpp ──preprocessor──► C++ text ──compiler──► .o ─┼──linker──► program / plugin
                              libraries (.a, .dylib/.so) ─┘
```

- **Preprocessor:** `#include` = paste the file in, `#define` = replace text.
- **Compiler:** **one** `.cpp` → **one** `.o`. Knows nothing about the other `.cpp` files.
- **Linker:** puts all `.o` files and libraries together and fills in the "holes" (calls into other files).
- Every `.cpp` is compiled on its own. **Headers are never compiled on their own**, they're only pasted in.

## 2. Compiling by hand → [02](session-1-compile-link/02-compiling.md)

| Command | Does |
|---|---|
| `clang++ <file>.cpp -o <name>` | all steps at once → program `<name>` (without `-o`: `a.out`) |
| `clang++ -E <file>.cpp` | stop after the preprocessor (C++ text with all headers pasted in) |
| `clang++ -S <file>.cpp` | stop after the compiler (assembly) |
| `clang++ -c <file>.cpp -o <file>.o` | compile only → object file |
| `clang++ a.o b.o -o <name>` | link only |
| `clang++ -v …` | show the commands the driver really runs (incl. the linker) |
| `clang++ --version` | which compiler, which version |

| Flag | Meaning | CMake / JUCE |
|---|---|---|
| `-std=c++17` | C++ version | `target_compile_features(… cxx_std_17)` |
| `-Wall -Wextra` | more warnings. Always! | `target_compile_options(…)` |
| `-O0` · `-O2` · `-O3` | optimisation: none → a lot | `CMAKE_BUILD_TYPE` |
| `-g` | debug info (for the debugger) | `CMAKE_BUILD_TYPE=Debug` |
| `-D NAME=value` | `#define NAME value` from outside | `target_compile_definitions(…)` |
| `-DNDEBUG` | switches all `assert`s off | added in Release |
| `-I <dir>` | also look for headers in `<dir>` | `target_include_directories(…)` |
| `-L <dir>` | also look for libraries in `<dir>` | `target_link_libraries(…)` |
| `-l <name>` | link `lib<name>.a` / `.dylib` / `.so` | `target_link_libraries(…)` |

**Realistic:** `clang++ -std=c++17 -Wall -Wextra -O2 -g -I include src/*.cpp -o synth`

## 3. Headers and multiple files → [03](session-1-compile-link/03-headers-multiple-files.md)

| | Declaration (`.h`) | Definition (`.cpp`) |
|---|---|---|
| Says | "this exists" | "this is how it works" |
| Example | `float next();` | `float Oscillator::next() { … }` |
| Needed by | the compiler | the linker |
| How often | as often as you like | **exactly once** in the program |

```cpp
#pragma once                  // first line of every header
#include "oscillator.h"       // own headers: next to this file first, then -I folders
#include <vector>             // system/library headers: -I folders and system folders
```

- `-I third_party` + `#include <notes/notes.h>` → `third_party/notes/notes.h`. JUCE: `-I …/JUCE/modules` + `#include <juce_core/juce_core.h>`.
- Always include your own header in its `.cpp`, and copy signatures from the header.

**What needs to be rebuilt?**

| Changed | Recompile | Then |
|---|---|---|
| a `.cpp` | only that `.o` | relink |
| a `.h` | **every `.cpp` that includes it** (directly or indirectly) | relink |
| a `-D` / compile flag | everything that gets this flag | relink |

## 4. Linking and libraries → [04](session-1-compile-link/04-linking-libraries.md)

| Command | Does |
|---|---|
| `nm -C <file>.o` | symbols: `T` = defined here, `U` = needed from somewhere else |
| `nm -C <file>.o \| grep <name>` | find one symbol |
| `ar rcs lib<name>.a a.o b.o` | static library = archive of `.o` files |
| `ar t lib<name>.a` | what's inside |
| `clang++ main.o -L <dir> -l <name> -o <prog>` | link against `<dir>/lib<name>.a` (Linux: **libraries after** the files that use them) |
| `clang++ -dynamiclib a.cpp b.cpp -o lib<name>.dylib` | shared library (macOS) |
| `clang++ -shared -fPIC a.cpp b.cpp -o lib<name>.so` | shared library (Linux) |
| `otool -L <prog>` (macOS) · `ldd <prog>` (Linux) | which shared libraries does it need at startup? |
| `DYLD_LIBRARY_PATH=<dir> ./<prog>` (macOS) · `LD_LIBRARY_PATH=<dir> ./<prog>` (Linux) | quick fix: where to look for shared libraries |

The linker's job: **match every `U` with exactly one `T`.**

| | Static (`.a`) | Shared (`.dylib`, `.so`) |
|---|---|---|
| Code ends up | inside the program | in a separate file |
| At startup | nothing to find | must be found, or it won't start |
| Plugins | ✅ JUCE compiles everything into the plugin | only for system libraries |

**Defined in a header without problems:** classes (and functions written inside the class body), templates, `inline` functions and variables, `constexpr`/`const` variables.
**Not:** normal functions and normal global variables → `duplicate symbol`. Fix: `inline`, or declaration in `.h` + definition in one `.cpp` (`extern` for variables).

## 5. CMake: the commands → [05](session-2-cmake/05-why-cmake.md), [06](session-2-cmake/06-cmake-basics.md), [08](session-2-cmake/08-cmake-practical.md)

| Command | Does |
|---|---|
| `cmake -S . -B build` | **configure**: read `CMakeLists.txt`, write build files into `build/` |
| `cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug` | … with a build type (`Debug`, `Release`, `RelWithDebInfo`, `MinSizeRel`) |
| `cmake -S . -B build -G Ninja` · `-G Xcode` | … with another generator (new folder per generator) |
| `cmake -S . -B build -D<NAME>=<value>` | set a cache variable (remembered in `build/CMakeCache.txt`!) |
| `cmake --build build` | **build**: compile and link what's out of date |
| `cmake --build build --parallel` | … on all CPU cores |
| `cmake --build build --target <target>` | only this target (and what it needs) |
| `cmake --build build --target help` | list all targets (Makefiles/Ninja) |
| `cmake --build build --verbose` | show the real compiler and linker commands |
| `cmake --build build --clean-first` | rebuild everything |
| `cmake --build build --target clean` | delete compiled files, keep the configuration |
| `cmake --build build-xcode --config Release` | build type for Xcode (chosen when building, not configuring) |
| `cmake --fresh -S . -B build` · `rm -rf build` | start over: forgets **all** settings, incl. `CMAKE_BUILD_TYPE` |
| `cmake -LH build` | list cache variables with descriptions |
| `cmake … -DCMAKE_EXPORT_COMPILE_COMMANDS=ON` | write `compile_commands.json` (for clangd / editors) |

- **Configure** once, and when `CMakeLists.txt` changes (`cmake --build` usually does it for you). **Build** after every code change.
- Everything generated lives in `build/`. Delete it any time. Never commit it: `echo "build*/" >> .gitignore`.
- One build folder = one build type (except Xcode). Not set at all = **no** optimisation and **no** debug info.

## 6. `CMakeLists.txt` → [06](session-2-cmake/06-cmake-basics.md), [07](session-2-cmake/07-targets-libraries.md)

```cmake
cmake_minimum_required(VERSION 3.22)                     # always first
project(SynthTools VERSION 1.0 LANGUAGES CXX)

add_subdirectory(synth)                                  # read synth/CMakeLists.txt too

add_executable(tone apps/tone.cpp)                       # a program (only .cpp files)
target_link_libraries(tone PRIVATE synth)                # tone uses synth
target_compile_definitions(tone PRIVATE FREQUENCY=880)   # -DFREQUENCY=880
target_compile_options(tone PRIVATE -Wall -Wextra)       # any other flag
```

```cmake
# synth/CMakeLists.txt (paths relative to THIS folder)
add_library(synth STATIC src/oscillator.cpp src/wav_writer.cpp)   # or SHARED
add_library(synth::synth ALIAS synth)                    # optional: a name CMake can check
target_include_directories(synth PUBLIC include)         # -I for synth AND its users
target_compile_features(synth PUBLIC cxx_std_17)         # at least C++17, for users too
```

```cmake
add_library(notes INTERFACE)                             # header-only: nothing to compile
target_include_directories(notes INTERFACE third_party)
```

| By hand | CMake |
|---|---|
| list of `.cpp` files → program | `add_executable(<target> a.cpp b.cpp)` |
| `ar rcs lib<name>.a …` | `add_library(<target> STATIC …)` |
| `-shared` / `-dynamiclib` | `add_library(<target> SHARED …)` |
| more `.cpp` files for a target | `target_sources(<target> PRIVATE c.cpp)` |
| `-I <dir>` | `target_include_directories(<target> … <dir>)` |
| `-L … -l …`, `-framework …` | `target_link_libraries(<target> … <other>)` |
| `-D NAME=value` | `target_compile_definitions(<target> … NAME=value)` |
| `-std=c++17` | `target_compile_features(<target> … cxx_std_17)` |
| `-Wall`, other flags | `target_compile_options(<target> … -Wall)` |
| `-O0 -g` / `-O3 -DNDEBUG` | `-DCMAKE_BUILD_TYPE=Debug` / `Release` |

**Rules:** every `target_…` command starts with the target name, and comes **after** the target was created. Paths are relative to the folder of the `CMakeLists.txt`.

### `PUBLIC`, `PRIVATE`, `INTERFACE` → [07](session-2-cmake/07-targets-libraries.md#public-private-interface)

| Keyword | For this target | Passed on to targets that link it |
|---|---|---|
| `PRIVATE` | ✅ | ❌ |
| `INTERFACE` | ❌ | ✅ |
| `PUBLIC` | ✅ | ✅ |

Ask: **does a user of the library need it too?** Include folder of its headers → `PUBLIC`. Its own warnings → `PRIVATE`. `target_link_libraries(A PRIVATE B)` gives A the library file of B **and** everything B has as `PUBLIC`/`INTERFACE`, transitively.

### Variables and settings → [08](session-2-cmake/08-cmake-practical.md#settings-from-outside-cache-variables)

```cmake
set(SYNTH_FREQUENCY 440 CACHE STRING "Frequency in Hz")   # setting with a default, -DSYNTH_FREQUENCY=880
option(SYNTH_BUILD_BENCH "Build the benchmark" ON)        # ON/OFF setting
message(STATUS "Frequency: ${SYNTH_FREQUENCY}")           # print while configuring
if(SYNTH_BUILD_BENCH)
    add_executable(bench apps/bench.cpp)
endif()
```

`cmake -DNAME=value` = CMake variable. `clang++ -DNAME=value` = preprocessor macro. The cache **remembers**: values stay until you set them again or start fresh.

## 7. Debug and Release → [08](session-2-cmake/08-cmake-practical.md)

| Build type | Flags (clang/GCC) | For |
|---|---|---|
| `Debug` | `-g` | developing, debugger, `assert`/`jassert` on |
| `Release` | `-O3 -DNDEBUG` | measuring and shipping |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` | a crash that only happens in Release |
| `MinSizeRel` | `-Os -DNDEBUG` | small binaries |
| *(none)* | *nothing* | ⚠️ slow **and** not debuggable: always set one |

```bash
cmake -S . -B build-debug   -DCMAKE_BUILD_TYPE=Debug
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
grep CMAKE_BUILD_TYPE build-*/CMakeCache.txt      # which folder is which?
```

**Develop in Debug, judge performance only in Release.**

## 8. JUCE → [09](session-2-cmake/09-juce-cmake.md)

```bash
git submodule add https://github.com/juce-framework/JUCE.git submodules/JUCE
git -C submodules/JUCE checkout <version>          # pin a version
git add .gitmodules submodules/JUCE && git commit -m "Add JUCE as a submodule"

git clone --recurse-submodules <url>               # clone a project with submodules
git submodule update --init                        # forgot --recurse-submodules?

cp submodules/JUCE/examples/CMake/AudioPlugin/* .  # example plugin to start from
```

```cmake
cmake_minimum_required(VERSION 3.22)
project(MY_PLUGIN VERSION 0.0.1)

add_subdirectory(submodules/JUCE)                  # defines juce::… and juce_add_plugin

juce_add_plugin(MyPlugin
    COMPANY_NAME "Me"
    PLUGIN_MANUFACTURER_CODE Mymy                  # 4 chars, ≥ 1 capital letter
    PLUGIN_CODE Plg1                               # 4 chars, exactly 1 capital letter
    FORMATS AU VST3 Standalone
    PRODUCT_NAME "My Plugin"
    COPY_PLUGIN_AFTER_BUILD TRUE)

target_sources(MyPlugin PRIVATE                    # EVERY .cpp of yours
    PluginEditor.cpp
    PluginProcessor.cpp)

target_compile_definitions(MyPlugin PUBLIC         # JUCE_… switches
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0)

target_link_libraries(MyPlugin
    PRIVATE
        juce::juce_audio_utils                     # EVERY JUCE module you use
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags)
```

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --target MyPlugin_Standalone --parallel
cmake --build build --parallel                     # all formats
```

- `juce_add_plugin(MyPlugin …)` creates the shared code library `MyPlugin` plus `MyPlugin_VST3`, `MyPlugin_AU`, `MyPlugin_Standalone`, …
- Results: `build/MyPlugin_artefacts/<build type>/<format>/`.
- Plugin folders: macOS `~/Library/Audio/Plug-Ins/VST3/` and `…/Components/` (AU) · Linux `~/.vst3/`.
- macOS Xcode: `cmake -S . -B build-xcode -G Xcode`, pick the scheme `MyPlugin_Standalone`. Never edit the generated Xcode project.

## 9. Error messages → fix

**First question:** configure (`CMake Error at CMakeLists.txt:…`), compiler (`file.cpp:<line>: error:`), linker (`ld`, no line), or at runtime?

| You see… | It's the… | Fix |
|---|---|---|
| `CMake Error at CMakeLists.txt:<line>` | configure | that line in `CMakeLists.txt` |
| `Unknown CMake command "…"` | configure | typo, or (JUCE) `add_subdirectory(submodules/JUCE)` missing / too late |
| `Cannot specify … for target "x" which is not built by this project` | configure | `target_…` before `add_…`, or the name is misspelled |
| `Cannot find source file: …` | configure | typo, or path not relative to this `CMakeLists.txt` |
| `… links to: juce::… but the target was not found` | configure | misspelled `::` target name |
| `does not contain a CMakeLists.txt file` (`submodules/JUCE`) | configure | `git submodule update --init` |
| `file.cpp:12:5: error: …` | compiler | that line |
| `'x.h' file not found` | compiler | by hand: `-I`. CMake: `target_link_libraries` missing or misspelled, or include folder `PRIVATE` instead of `PUBLIC` |
| `warning: …` | compiler | the program was built, but read it. Often a real bug |
| `Undefined symbols` / `undefined reference` to **your** function | linker | `.cpp` missing from `add_executable`/`add_library`/`target_sources`, or `.h` and `.cpp` signatures differ (`nm -C`) |
| `Undefined symbols` / `undefined reference` to `juce::…` | linker | JUCE module missing in `target_link_libraries` |
| `duplicate symbol` / `multiple definition` | linker | function or variable defined in a header → `inline`/`constexpr`, or move to a `.cpp` |
| `library 'x' not found` / `cannot find -lx` | linker | library missing or (CMake) misspelled target name |
| `Library not loaded` / `cannot open shared object file` | runtime (loader) | shared library not found → static library, or rpath / `…LIBRARY_PATH` |
| `Assertion failed: …` | runtime | your own check caught a bug (Debug build) |
| slow, crackling audio | not an error | Debug build → measure in Release |
| strange behaviour after changing a header | build | something wasn't rebuilt: `--clean-first` or delete `build/` |
