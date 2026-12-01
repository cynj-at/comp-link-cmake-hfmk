# 07 — Targets and libraries

**Goals:** build a library and two programs that use it, understand `target_link_libraries` and what `PUBLIC`, `PRIVATE` and `INTERFACE` mean, and split a project with `add_subdirectory`. After this chapter, a JUCE `CMakeLists.txt` uses nothing you haven't seen.

## Setup

The same situation as exercise C6 in session 1: a `synth` library (oscillator + WAV writer) and two programs that use it, `tone` and `chord`. This time with CMake.

Paste the setup block from [03](../session-1-compile-link/03-headers-multiple-files.md#our-synth-split-up) first (it creates `~/build-course/03-split`), then:

```bash
rm -rf ~/build-course/07-targets
mkdir -p ~/build-course/07-targets/synth/include ~/build-course/07-targets/synth/src ~/build-course/07-targets/apps
cd ~/build-course/07-targets

cp ~/build-course/03-split/oscillator.h ~/build-course/03-split/wav_writer.h     synth/include/
cp ~/build-course/03-split/oscillator.cpp ~/build-course/03-split/wav_writer.cpp synth/src/
cp ~/build-course/03-split/main.cpp apps/tone.cpp

cat > apps/chord.cpp << 'EOF'
#include <vector>
#include "oscillator.h"
#include "wav_writer.h"

int main()
{
    const int sampleRate = 44100;
    Oscillator a (220.0, sampleRate), c (261.63, sampleRate), e (329.63, sampleRate);

    std::vector<float> samples;
    for (int i = 0; i < sampleRate * 3; ++i)
        samples.push_back (0.25f * (a.next() + c.next() + e.next()));

    writeWav ("chord.wav", samples, sampleRate);
    return 0;
}
EOF

ls -R
```

```
07-targets/
├── synth/                ← the library
│   ├── include/          oscillator.h, wav_writer.h
│   └── src/              oscillator.cpp, wav_writer.cpp
└── apps/                 ← the programs
    ├── tone.cpp
    └── chord.cpp
```

## A library target

```bash
cat > CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.22)
project(SynthTools LANGUAGES CXX)

# ---- the library -----------------------------------------------------
add_library(synth STATIC
    synth/src/oscillator.cpp
    synth/src/wav_writer.cpp
)
target_include_directories(synth PRIVATE synth/include)
target_compile_features(synth PUBLIC cxx_std_17)

# ---- the programs ----------------------------------------------------
add_executable(tone apps/tone.cpp)
add_executable(chord apps/chord.cpp)
EOF
```

`add_library(synth STATIC …)` is `add_executable`'s sibling: "build a **static library** called `synth` from these files". Remember `ar rcs libsynth.a …` from session 1? That's this line.

```bash
cmake -S . -B build
cmake --build build
```

The library builds (`Linking CXX static library libsynth.a`), then `tone.cpp` fails:

```
fatal error: 'oscillator.h' file not found
```

Of course: `tone` doesn't know anything about `synth` yet.

## `target_link_libraries`: "I use that"

Add at the end:

```bash
cat >> CMakeLists.txt << 'EOF'

target_link_libraries(tone  PRIVATE synth)
target_link_libraries(chord PRIVATE synth)
EOF
```

Build again:

```bash
cmake --build build
```

Still `'oscillator.h' file not found`! We said "`tone` uses `synth`", but the include folder is set as `PRIVATE` on `synth`.

## `PUBLIC`, `PRIVATE`, `INTERFACE`

Every `target_…` property says **who** it's for:

| Keyword | Used when building **this** target | Passed on to targets that **link** it |
|---|---|---|
| `PRIVATE` | ✅ | ❌ |
| `INTERFACE` | ❌ | ✅ |
| `PUBLIC` | ✅ | ✅ |

The "passed on" part is what makes CMake powerful: a library carries **instructions for its users** (CMake calls them *usage requirements*). Whoever links `synth` automatically gets its include folder, its C++ version, its compile definitions, and the library file itself for the linker.

How to decide: **does a user of the library need it too?**

- `synth/include`: yes, `tone.cpp` includes `oscillator.h` → `PUBLIC`.
- `cxx_std_17`: yes. `tone.cpp` includes the library's headers, so it's compiled with those headers inside (remember: `#include` is copy-paste). If the headers use C++17 features, `tone.cpp` must be compiled as C++17 too → `PUBLIC`. Even if a user of `synth` never wrote `target_compile_features` itself, it gets at least C++17. (`synth`'s headers happen not to need C++17 right now, but a library should promise its users the version it's written for.)
- `-Wall -Wextra` for the library's own code: no, that's the library's business → `PRIVATE`.

Fix the include line in `CMakeLists.txt`:

```cmake
target_include_directories(synth PUBLIC synth/include)
```

```bash
cmake --build build
./build/tone
./build/chord
```

Both work. Listen to `chord.wav`.

## What CMake runs now

```bash
cmake --build build --clean-first --verbose
```

Look for:

- `ar … libsynth.a … oscillator.cpp.o … wav_writer.cpp.o` → the static library, like in C6.
- `-I…/synth/include` when compiling **`tone.cpp` and `chord.cpp`** → passed on from `synth` (`PUBLIC`).
- `… tone.cpp.o -o tone libsynth.a` in the link step → the library, **after** the files that use it (remember the Linux order rule from [04](../session-1-compile-link/04-linking-libraries.md#static-library-a)? CMake gets it right).

One line, `target_link_libraries(chord PRIVATE synth)`, replaced `-I`, `-L` and `-l` from C6.

**This is the most important idea for JUCE:** `target_link_libraries(MyPlugin PRIVATE juce::juce_audio_utils)` doesn't just link something. It also brings the module's code, the JUCE include folders, compile definitions and system frameworks. So when something from JUCE is missing (a header, or a function the linker can't find), the fix is usually a missing `target_link_libraries`, not a hand-written include folder or library path. You'll see a real example in [09](09-juce-cmake.md#add-a-juce-module).

### It's transitive

If `synth` itself linked another library `PUBLIC`ly, `tone` would get that one too, automatically. JUCE modules are built like this: `juce_audio_utils` uses `juce_audio_processors`, which uses `juce_audio_basics` and `juce_gui_basics`, which use `juce_core`… You link the top one, and the whole chain comes along.

## `INTERFACE` libraries: only instructions, no code

Remember `notes.h` from exercise C2? A header-only library: nothing to compile, users only need its include folder. In CMake:

```cmake
add_library(notes INTERFACE)
target_include_directories(notes INTERFACE third_party)
```

`INTERFACE` everywhere: there's nothing to build, everything is for the users.

**JUCE modules are `INTERFACE` libraries too**, with a twist: they also pass on their `.cpp` files. So the JUCE code is compiled **as part of your plugin**, with your settings. That's why your first JUCE build takes so long, and why it all ends up in one plugin file (no shared libraries a DAW would have to find, see [04](../session-1-compile-link/04-linking-libraries.md#static-or-shared)).

## Building a single target

```bash
cmake --build build --target chord
```

Builds `chord` and everything it needs (`synth`), nothing else. You'll use this with JUCE, where one plugin creates several targets (VST3, AU, Standalone).

## `add_subdirectory`: one `CMakeLists.txt` per part

In bigger projects every part gets its own `CMakeLists.txt`. Move the library part into `synth/`:

```bash
cat > synth/CMakeLists.txt << 'EOF'
add_library(synth STATIC
    src/oscillator.cpp
    src/wav_writer.cpp
)
target_include_directories(synth PUBLIC include)
target_compile_features(synth PUBLIC cxx_std_17)
target_compile_options(synth PRIVATE -Wall -Wextra)
EOF

cat > CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.22)
project(SynthTools LANGUAGES CXX)

add_subdirectory(synth)

add_executable(tone apps/tone.cpp)
target_link_libraries(tone PRIVATE synth)

add_executable(chord apps/chord.cpp)
target_link_libraries(chord PRIVATE synth)
EOF

cmake --build build
```

- `add_subdirectory(synth)` → "read `synth/CMakeLists.txt` too". Its targets can be used everywhere afterwards.
- Paths in `synth/CMakeLists.txt` are relative to **its own** folder (`src/…`, not `synth/src/…`).
- The library is now self-contained: copy the `synth/` folder into another project, add one `add_subdirectory`, done.

**JUCE works exactly like this:** the JUCE folder has its own `CMakeLists.txt`, and your project says `add_subdirectory(submodules/JUCE)`. That defines all the `juce::…` targets and the `juce_add_plugin` command. → [09](09-juce-cmake.md)

## ⭐ Static → shared with one word

Change `STATIC` to `SHARED` in `synth/CMakeLists.txt`, build, and run it from another folder:

```bash
cmake --build build
cd ..
./07-targets/build/chord
cd 07-targets
```

Remember the *"Library not loaded"* / *"cannot open shared object file"* error from [04](../session-1-compile-link/04-linking-libraries.md#shared-library-dylib--so)? Not here: CMake stores the library's location in the program (the *rpath*). Check with `otool -L build/chord` (macOS) or `ldd build/chord` (Linux). Change it back to `STATIC` afterwards.

## Summary

| Session 1 (C6) | CMake |
|---|---|
| `clang++ -c …` + `ar rcs libsynth.a …` | `add_library(synth STATIC …)` |
| `-I …/include` for every user | `target_include_directories(synth PUBLIC include)` |
| `-L … -l synth` (in the right order) | `target_link_libraries(chord PRIVATE synth)` |
| `-shared`, rpath, `LD_LIBRARY_PATH` | `add_library(synth SHARED …)` |
| nothing like it | `add_subdirectory(synth)` |

- `target_link_libraries(A PRIVATE B)`: A uses B. A gets B's library file **and** B's `PUBLIC`/`INTERFACE` properties.
- `PRIVATE` = only for me, `INTERFACE` = only for my users, `PUBLIC` = both.
- *"file not found"* in a CMake project → first check `target_link_libraries`, then `PUBLIC`/`PRIVATE`.
- `add_subdirectory(<dir>)` reads another `CMakeLists.txt`. That's how JUCE gets into your project.
