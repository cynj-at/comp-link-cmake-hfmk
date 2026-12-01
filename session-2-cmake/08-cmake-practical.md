# 08 — Debug and Release

**Goals:** build the same project in Debug and Release side by side, and know why the difference matters for audio. *Optional:* settings with `option()`, cleaning up, and editor integration in the [advanced section](#-advanced-settings-cleaning-editors).

## Setup

The project from [07](07-targets-libraries.md), plus a small benchmark. Paste the setup block from [03](../session-1-compile-link/03-headers-multiple-files.md#our-synth-split-up) first (it creates `~/build-course/03-split`), then:

```bash
rm -rf ~/build-course/08-practical
mkdir -p ~/build-course/08-practical/synth/include ~/build-course/08-practical/synth/src ~/build-course/08-practical/apps
cd ~/build-course/08-practical

cp ~/build-course/03-split/oscillator.h ~/build-course/03-split/wav_writer.h     synth/include/
cp ~/build-course/03-split/oscillator.cpp ~/build-course/03-split/wav_writer.cpp synth/src/

cat > synth/CMakeLists.txt << 'EOF'
add_library(synth STATIC
    src/oscillator.cpp
    src/wav_writer.cpp
)
target_include_directories(synth PUBLIC include)
target_compile_features(synth PUBLIC cxx_std_17)
target_compile_options(synth PRIVATE -Wall -Wextra)
EOF

cat > apps/tone.cpp << 'EOF'
#include <cassert>
#include <iostream>
#include <vector>
#include "oscillator.h"
#include "wav_writer.h"

#ifndef FREQUENCY
#define FREQUENCY 440.0
#endif

int main()
{
    // Nobody hears above 20 kHz. Catch that mistake while developing:
    assert (FREQUENCY < 20000.0 && "frequency is above the audible range");

    const int sampleRate = 44100;
    Oscillator osc (FREQUENCY, sampleRate);

    std::vector<float> samples;
    for (int i = 0; i < sampleRate * 2; ++i)
        samples.push_back (0.5f * osc.next());

    writeWav ("tone.wav", samples, sampleRate);
    std::cout << "Wrote tone.wav (" << FREQUENCY << " Hz)\n";
    return 0;
}
EOF

cat > apps/bench.cpp << 'EOF'
#include <chrono>
#include <iostream>
#include <vector>
#include "oscillator.h"

int main()
{
    const int sampleRate = 44100;
    Oscillator osc (440.0, sampleRate);

    std::vector<float> buffer;
    for (int i = 0; i < sampleRate * 10; ++i)      // 10 seconds of audio
        buffer.push_back (osc.next());

    auto start = std::chrono::steady_clock::now();

    for (int pass = 0; pass < 200; ++pass)         // 200 x a simple low-pass filter
    {
        float state = 0.0f;
        for (std::size_t i = 0; i < buffer.size(); ++i)
        {
            state += 0.1f * (buffer[i] - state);
            buffer[i] = state;
        }
    }

    auto end = std::chrono::steady_clock::now();
    auto ms = std::chrono::duration_cast<std::chrono::milliseconds> (end - start).count();
    std::cout << "Filtered 200 x 10 s of audio in " << ms << " ms\n";
    return 0;
}
EOF

cat > CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.22)
project(SynthTools LANGUAGES CXX)

add_subdirectory(synth)

add_executable(tone apps/tone.cpp)
target_link_libraries(tone PRIVATE synth)

add_executable(bench apps/bench.cpp)
target_link_libraries(bench PRIVATE synth)
EOF

ls -R
```

## Debug and Release

In [02](../session-1-compile-link/02-compiling.md#flags-you-should-know) you met `-O0`/`-O2` and `-g`. CMake bundles them into **build types**. The two you need:

| Build type | Flags (clang/GCC) | For |
|---|---|---|
| `Debug` | `-g` (no optimisation) | developing, stepping through code in the debugger |
| `Release` | `-O3 -DNDEBUG` | the version you ship, and the one you measure |

You choose the build type when you **configure**, and one build folder holds one build type. So use two folders, side by side:

```bash
cmake -S . -B build-debug   -DCMAKE_BUILD_TYPE=Debug
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-debug
cmake --build build-release
```

Both come from the same source files. Check the flags with `--verbose` (e.g. `touch apps/bench.cpp`, then `cmake --build build-release --verbose`).

> **Careful:** if you don't set `CMAKE_BUILD_TYPE` at all, you get **neither**: no optimisation and no debug info. Always set it.

### Why it matters for audio

```bash
./build-debug/bench
./build-release/bench
```

The same code, several times faster in Release. In a plugin, `processBlock` has a few milliseconds per buffer. A Debug build can crackle where the Release build runs fine. So: **develop in Debug, judge performance only in Release.**

### `assert`: only in Debug

`tone.cpp` checks with `assert` that the frequency is audible. Break that rule: in `apps/tone.cpp`, change `#define FREQUENCY 440.0` to `#define FREQUENCY 30000.0`. Then:

```bash
cmake --build build-debug && ./build-debug/tone
cmake --build build-release && ./build-release/tone
```

- Debug: the program stops with `Assertion … failed: frequency is above the audible range`.
- Release: `-DNDEBUG` ("no debug") switches all `assert`s off, it runs without complaint.

JUCE has its own version, `jassert`, which works the same way and also stops the debugger right at the line. Asserts are for **catching your own mistakes during development**, not for checking user input.

Change the frequency back to `440.0`.

### Xcode: all build types in one folder

> **macOS:** Xcode keeps Debug **and** Release in one build folder. There you choose when you **build**, not when you configure:
> ```bash
> cmake -S . -B build-xcode -G Xcode
> cmake --build build-xcode --config Release
> ./build-xcode/Release/bench
> ```
> In the Xcode app: *Product → Scheme → Edit Scheme… → Run → Build Configuration*. `CMAKE_BUILD_TYPE` is ignored there.

### When things get weird

Deleting a build folder is always safe, it's all generated. If CMake behaves strangely, start over (and pass the build type again):

```bash
rm -rf build-debug
cmake -S . -B build-debug -DCMAKE_BUILD_TYPE=Debug
```

## Summary

```bash
cmake -S . -B build-debug   -DCMAKE_BUILD_TYPE=Debug
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release

cmake --build build-xcode --config Release      # macOS, Xcode generator
```

- **Debug** to develop (`-g`, asserts on), **Release** to measure and ship (`-O3 -DNDEBUG`).
- One build folder per build type (except Xcode, which has both).
- Something weird? Delete the build folder and configure again.

---

## ⭐ Advanced: settings, cleaning, editors

*Optional. Useful once you work on your own projects.*

### More build types

| Build type | Flags | For |
|---|---|---|
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` | fast, but still debuggable (e.g. to find a crash that only happens in Release) |
| `MinSizeRel` | `-Os -DNDEBUG` | small binaries |

### Settings from outside: cache variables

Everything you pass with `cmake -D…` is stored in `build/CMakeCache.txt` and **stays there** for later runs:

```bash
grep CMAKE_BUILD_TYPE build-release/CMakeCache.txt
cmake -LH build-release | head -20        # list the cache with descriptions
```

> Two different `-D`s! `cmake -DNAME=value` sets a **CMake** variable. `clang++ -DNAME=value` defines a **preprocessor** macro. Same letter, different tool.

You can declare your own settings. Add this at the **end** of the top-level `CMakeLists.txt` (after `add_executable(tone …)`, because it changes that target):

```cmake
set(SYNTH_FREQUENCY 440 CACHE STRING "Frequency of the tone program in Hz")
target_compile_definitions(tone PRIVATE FREQUENCY=${SYNTH_FREQUENCY})

option(SYNTH_BUILD_BENCH "Also build the benchmark" ON)
message(STATUS "Tone frequency: ${SYNTH_FREQUENCY} Hz, benchmark: ${SYNTH_BUILD_BENCH}")
```

- `set(… CACHE STRING "…")` creates a setting with a default value and a description.
- `${NAME}` inserts a variable's value.
- `option(NAME "description" ON)` is a shortcut for an `ON`/`OFF` setting.
- `message(STATUS …)` prints during configure. Your best friend for finding out what CMake is doing.

The option doesn't do anything yet. Replace the two `bench` lines with an `if`:

```cmake
if(SYNTH_BUILD_BENCH)
    add_executable(bench apps/bench.cpp)
    target_link_libraries(bench PRIVATE synth)
endif()
```

Now set them from outside:

```bash
cmake -S . -B build-debug -DSYNTH_FREQUENCY=880 -DSYNTH_BUILD_BENCH=OFF
cmake --build build-debug
./build-debug/tone
```

That's the clean way of doing the `-DFREQUENCY=…` trick: the compiler flag is set by the **target**, the value comes from a **setting**. JUCE plugins use the same pattern, e.g. to switch plugin formats on and off.

> **The cache remembers.** Run `cmake -S . -B build-debug` again without `-D…`: still 880 Hz, still no benchmark. The cache wins over the default in `CMakeLists.txt`. To get the defaults back, set them again or start fresh.

### Cleaning up

| Situation | Do |
|---|---|
| rebuild everything once | `cmake --build build --clean-first` |
| remove compiled files, keep the configuration | `cmake --build build --target clean` |
| old cache values in the way, changed compiler or generator | `cmake --fresh -S . -B build` (CMake ≥ 3.24) or `rm -rf build` |

`--fresh` and `rm -rf` forget **every** setting, `CMAKE_BUILD_TYPE` included, so pass it again.

### Editors and IDEs

All of these read the same `CMakeLists.txt`.

**CLion:** open the project folder, done. CLion runs CMake itself, with one build folder per *profile* (`cmake-build-debug`; add a Release profile under *Settings → Build, Execution, Deployment → CMake*). Targets show up in the run configurations at the top.

**VS Code:** install the extensions **CMake Tools** and **clangd** (or Microsoft's C/C++). CMake Tools adds a bar at the bottom to pick the build type, configure, build and run targets.

For code completion, the editor needs to know the **exact compiler command** for every file: which `-I`, which `-D`, which `-std`. CMake can write those down:

```bash
cmake -S . -B build-debug -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
head -20 build-debug/compile_commands.json
```

Look familiar? It's the list of compiler commands from session 1, one per `.cpp`. `clangd` reads it and then understands your code exactly like the compiler does. (CMake Tools sets this for you. If clangd still doesn't find it: `ln -s build-debug/compile_commands.json .`)

**Xcode (macOS):**

```bash
cmake -S . -B build-xcode -G Xcode
open build-xcode/SynthTools.xcodeproj
```

- Pick the target (`tone`, `bench`, …) in the scheme menu at the top, then Run.
- `ALL_BUILD` builds everything. `ZERO_CHECK` re-runs CMake when `CMakeLists.txt` changed.
- **Never edit the Xcode project itself.** It's generated: change `CMakeLists.txt` instead. The next CMake run overwrites everything you changed in Xcode.
