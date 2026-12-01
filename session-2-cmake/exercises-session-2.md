# Exercises — Session 2: CMake, and how JUCE uses it

Every exercise tells a small story. Most of them start with a **setup block**: paste it into the terminal and it builds the situation (including the mistake) in its own folder under `~/build-course/`. Paste it again any time to start over.

> **Before you start:**
> - zsh users: run `setopt interactivecomments` so you can paste commands with `# comments`.
> - Check that CMake works: `cmake --version` (at least 3.22). If not, see [05](05-why-cmake.md#try-it-install-cmake).
> - **Read the whole error message** before you change anything. In session 2 there's a new first question: *configure or build?* If it's the build, it's the old question again: *compiler or linker?*

| # | Scenario | After chapter | You'll practise |
|---|---|---|---|
| M1 | From `clang++` to `CMakeLists.txt` | [06](06-cmake-basics.md) | `add_executable`, `target_include_directories`, `--verbose`, what gets rebuilt |
| M2 | "CMake Error at CMakeLists.txt" | [06](06-cmake-basics.md) | configure errors vs build errors |
| M3 | "I linked it, but the header isn't found" | [07](07-targets-libraries.md) | `PUBLIC`/`PRIVATE`, `target_link_libraries`, `add_subdirectory` |
| M4 | "Why is my build so slow, and where did my assert go?" | [08](08-cmake-practical.md) | Debug/Release, the cache |
| M5 | My own code in a JUCE plugin | [09](09-juce-cmake.md) | `target_sources`, `juce::` targets, renaming a plugin |
| M6 | Quiz: who's complaining now? | all | telling configure, compiler, linker and runtime errors apart |

---

## M1 — From `clang++` to `CMakeLists.txt`

*Remember the MIDI-notes project from C2? You built it with a long `clang++` command. Your teammate uses CLion and asks: "Where's the `CMakeLists.txt`?" Time to write one.*

**Setup:**

```bash
rm -rf ~/build-course/m1-notes
mkdir -p ~/build-course/m1-notes/{src,include,third_party/notes}
cd ~/build-course/m1-notes

cat > include/gain.h << 'EOF'
#pragma once
float dbToGain (float db);
EOF

cat > src/gain.cpp << 'EOF'
#include "gain.h"
#include <cmath>

float dbToGain (float db) { return std::pow (10.0f, db / 20.0f); }
EOF

cat > third_party/notes/notes.h << 'EOF'
#pragma once
#include <cmath>

// MIDI note number -> frequency in Hz (A4 = note 69 = 440 Hz)
inline double noteToFrequency (int note) { return 440.0 * std::pow (2.0, (note - 69) / 12.0); }
EOF

cat > src/main.cpp << 'EOF'
#include <iostream>
#include "gain.h"
#include <notes/notes.h>

int main()
{
    std::cout << "Middle C (60): " << noteToFrequency (60) << " Hz\n";
    std::cout << "-6 dB = gain " << dbToGain (-6.0f) << "\n";
    return 0;
}
EOF

ls -R
```

By hand, this was: `clang++ -I include -I third_party src/main.cpp src/gain.cpp -o notes`

**Tasks:**
1. Write a `CMakeLists.txt` with only three commands: `cmake_minimum_required`, `project` and `add_executable` for a program called `notes`. Configure and build. Does it fail while *configuring* or while *building*? Where have you seen this error before?
2. Add what's missing, so that it builds and runs. Expected: `261.626 Hz` and `0.501187`. Do you need to configure again?
3. Add C++17 and the warnings `-Wall -Wextra`. Rebuild everything with `--verbose` and find your `-I` folders and `-Wall` in the compiler commands. Which command is the link step?
4. Predict, then check: what gets recompiled after `touch include/gain.h`? After `touch third_party/notes/notes.h`? After `touch src/gain.cpp`?
5. `notes.h` is a small header-only library. Make it a CMake target of its own (an `INTERFACE` library, see [07](07-targets-libraries.md#interface-libraries-only-instructions-no-code)), and let `notes` use it with `target_link_libraries` instead of a `-I` of its own.

<details>
<summary>Solution</summary>

1. ```cmake
   cmake_minimum_required(VERSION 3.22)
   project(Notes LANGUAGES CXX)

   add_executable(notes src/main.cpp src/gain.cpp)
   ```
   ```bash
   cmake -S . -B build
   cmake --build build
   ```
   Configuring works. The **build** fails with a **compiler** error: `'gain.h' file not found`. That's exactly C2: CMake runs the same `clang++`, and nobody told it about `include/`.

2. ```cmake
   target_include_directories(notes PRIVATE include third_party)
   ```
   Then `cmake --build build && ./build/notes`. No need to configure by hand: `cmake --build` notices that `CMakeLists.txt` changed. And again it's `third_party`, not `third_party/notes` (C2, task 3).

3. ```cmake
   target_compile_features(notes PRIVATE cxx_std_17)
   target_compile_options(notes PRIVATE -Wall -Wextra)
   ```
   ```bash
   cmake --build build --clean-first --verbose
   ```
   Each compile line contains `-I…/m1-notes/include -I…/m1-notes/third_party` and `-Wall -Wextra`. The link step is the last command: no `-c`, it gets both `.o` files and ends in `-o notes`. If you don't see a `-std=…` flag, your compiler already uses C++17 or newer by default ([06](06-cmake-basics.md#the-c-version-target_compile_features)).

4. | You touched… | Recompiled | Why |
   |---|---|---|
   | `include/gain.h` | `main.cpp` and `gain.cpp` | both include it |
   | `third_party/notes/notes.h` | only `main.cpp` | only `main.cpp` includes it |
   | `src/gain.cpp` | only `gain.cpp` | |

   Every time followed by the link step. CMake found these dependencies itself (the `.d` files from [06](06-cmake-basics.md#the-c-version-target_compile_features)).

5. ```cmake
   add_library(notes_lib INTERFACE)
   target_include_directories(notes_lib INTERFACE third_party)

   add_executable(notes src/main.cpp src/gain.cpp)
   target_include_directories(notes PRIVATE include)
   target_link_libraries(notes PRIVATE notes_lib)
   ```
   The target can't be called `notes`, because the program already has that name. `INTERFACE` everywhere, because there's nothing to compile, everything is for the users. The `-I…/third_party` still shows up in `--verbose`. Now it comes from `notes_lib`.

</details>

---

## M2 — "CMake Error at CMakeLists.txt"

*A classmate wrote a `CMakeLists.txt` for the synth in a hurry and sends it to you: "It doesn't even get to compiling."*

**Setup:** paste the setup block from [03](../session-1-compile-link/03-headers-multiple-files.md#our-synth-split-up) first (it creates `~/build-course/03-split`), then:

```bash
rm -rf ~/build-course/m2-errors
mkdir -p ~/build-course/m2-errors/src ~/build-course/m2-errors/include
cp ~/build-course/03-split/*.cpp ~/build-course/m2-errors/src/
cp ~/build-course/03-split/*.h   ~/build-course/m2-errors/include/
cd ~/build-course/m2-errors

cat > CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.22)
project(Synth LANGUAGES CXX)

target_include_directories(synth PRIVATE include)

add_executable(synth
    src/main.cpp
    src/oscilator.cpp
    src/wav_writer.cpp
)

target_compile_feature(synth PRIVATE cxx_std_17)
EOF

ls -R
```

**Tasks:**
1. Configure: `cmake -S . -B build`. Is this a compiler error, a linker error, or something else? What do the file name and line number in the message point to?
2. Fix the errors one at a time, from the top. Configure again after each fix, until the configure step ends with `Build files have been written to …`.
3. For each error you fixed: what was wrong, and what did CMake call it?
4. Now build and run it. Was a single file compiled while there were still configure errors?
5. Remove `#include "wav_writer.h"` from `src/main.cpp` and build. Where does this error come from? Which part of the output is CMake's, and which part is the compiler's? Put the line back.

<details>
<summary>Solution</summary>

1. Something else: a **configure** error. CMake hasn't even started the compiler. `CMake Error at CMakeLists.txt:4 (…)` points to a line in **`CMakeLists.txt`**, not in your C++ code. The end of the output says `Configuring incomplete, errors occurred!`

2. & 3. Three mistakes:

   | Error message | Problem | Fix |
   |---|---|---|
   | `Cannot specify include directories for target "synth" which is not built by this project.` | `target_include_directories` comes **before** `add_executable`. At that point the target doesn't exist yet | move it below `add_executable` |
   | `Unknown CMake command "target_compile_feature".` | typo: it's `target_compile_features` (with `s`). Newer CMake even asks *"Did you mean …?"* | add the `s` |
   | `Cannot find source file: src/oscilator.cpp` (often followed by `No SOURCES given to target: synth`) | typo in the file name: `oscillator` has two `l` | fix the name |

   The fixed file:
   ```cmake
   cmake_minimum_required(VERSION 3.22)
   project(Synth LANGUAGES CXX)

   add_executable(synth
       src/main.cpp
       src/oscillator.cpp
       src/wav_writer.cpp
   )

   target_include_directories(synth PRIVATE include)
   target_compile_features(synth PRIVATE cxx_std_17)
   ```
   CMake reads the file from top to bottom, and some problems (like a missing source file) are only checked at the very end, in the *generate* step. So the order in which you see the errors may differ from the order of the lines.

4. ```bash
   cmake --build build
   ./build/synth
   ```
   No. As long as configuring fails, there are no build files, so nothing can be compiled.

5. A **compiler** error during the **build**, e.g. `src/main.cpp:…: error: use of undeclared identifier 'writeWav'`. Lines like `[ 25%] Building CXX object …` and `make: *** […] Error 1` (or `ninja: build stopped`) are CMake's build tool. The `error:` lines in between come straight from the compiler, the same messages as in session 1.

   **Rule:** `CMake Error at CMakeLists.txt:<line>` → fix `CMakeLists.txt`. `file.cpp:<line>: error:` → fix your code. No line at all, `ld` → the linker (and in CMake usually a missing `target_link_libraries` or file in the target).

</details>

---

## M3 — "I linked it, but the header isn't found"

*You've packed your effects into a little library `fx`, with its own `CMakeLists.txt`, so you can reuse it. The demo program links it, and still nothing works.*

**Setup:**

```bash
rm -rf ~/build-course/m3-fx
mkdir -p ~/build-course/m3-fx/fx/include ~/build-course/m3-fx/fx/src ~/build-course/m3-fx/apps
cd ~/build-course/m3-fx

cat > fx/include/gain.h << 'EOF'
#pragma once
float dbToGain (float db);
EOF

cat > fx/include/clip.h << 'EOF'
#pragma once
// Soft clipper: smoothly limits the signal to the range -1 … 1
float softClip (float sample);
EOF

cat > fx/src/gain.cpp << 'EOF'
#include "gain.h"
#include <cmath>

float dbToGain (float db) { return std::pow (10.0f, db / 20.0f); }
EOF

cat > fx/src/clip.cpp << 'EOF'
#include "clip.h"
#include <cmath>

float softClip (float sample) { return std::tanh (sample); }
EOF

cat > fx/CMakeLists.txt << 'EOF'
add_library(fx STATIC
    src/gain.cpp
)
target_include_directories(fx PRIVATE include)
target_compile_features(fx PUBLIC cxx_std_17)
EOF

cat > apps/demo.cpp << 'EOF'
#include <iostream>
#include "clip.h"
#include "gain.h"

int main()
{
    const float boosted = 0.9f * dbToGain (12.0f);   // way too loud
    std::cout << "boosted: " << boosted << ", clipped: " << softClip (boosted) << "\n";
    return 0;
}
EOF

cat > CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.22)
project(FxTools LANGUAGES CXX)

add_subdirectory(fx)

add_executable(demo apps/demo.cpp)
target_link_libraries(demo PRIVATE fx)
EOF

ls -R
```

**Tasks:**
1. Configure and build. Configure or build? Compiler or linker? Which file fails, and did the library `fx` itself compile?
2. Fix it by changing **one word**. Which word, and why not `INTERFACE`?
3. Build again. A new error: compiler or linker? Answer the two questions from session 1: **what** is missing, and **who** needs it? Fix it.
4. Run `./build/demo` (expected: about `3.58` and `0.998`). Then rebuild with `--clean-first --verbose`: find the `-I…/fx/include` on the line that compiles `demo.cpp`, and `libfx.a` on the link line. Who put them there?
5. Experiment: in the top-level `CMakeLists.txt`, misspell the library as `fxx` in `target_link_libraries`. Predict what happens, then try it. Configure or build? Which error do you get first? Change it back.
6. Add the line `add_library(fx::fx ALIAS fx)` to `fx/CMakeLists.txt` and link `fx::fx` instead of `fx`. Now repeat the typo from task 5 (`fx::fxx`). What's different? Why do you think all JUCE targets are called `juce::…`?

<details>
<summary>Solution</summary>

1. Configuring works. The build fails with a **compiler** error in `apps/demo.cpp`: `'clip.h' file not found`. The library itself compiled fine (`Built target fx`): for its own files, the `PRIVATE` include folder is there. It's just not passed on to `demo`.

2. In `fx/CMakeLists.txt`: `PRIVATE` → `PUBLIC`.
   ```cmake
   target_include_directories(fx PUBLIC include)
   ```
   `fx`'s own `.cpp` files need the folder too (`gain.cpp` includes `"gain.h"`, and it isn't next to it). `INTERFACE` would only give it to the users, and `fx` itself would stop compiling. `PUBLIC` = both.

3. A **linker** error. Missing: `softClip(float)`. Needed by: `main` in `demo.cpp.o`. `clip.cpp` isn't part of the `fx` library. In `fx/CMakeLists.txt`:
   ```cmake
   add_library(fx STATIC
       src/gain.cpp
       src/clip.cpp
   )
   ```
   Same mistake as in C3, task 2, just in CMake: a `.cpp` that's not in the build.

4. Both come from `target_link_libraries(demo PRIVATE fx)`: the include folder because it's `PUBLIC` on `fx`, the library file because `demo` links `fx`. `demo` itself never mentions `fx/include`.

5. Configuring works without a complaint. CMake doesn't know a target `fxx`, so it assumes it's a **system library** called `fxx` (like `-l fxx`). The build then fails with the **compiler** error `'clip.h' file not found`, because a system library carries no include folders. If it got as far as linking, you'd get a **linker** error too: `library 'fxx' not found` (macOS) / `cannot find -lfxx` (Linux).

   Moral: a typo in `target_link_libraries` doesn't look like a typo. It looks like a missing header.

6. Now it's a **configure** error, right away:
   ```
   CMake Error at CMakeLists.txt:… (target_link_libraries):
     Target "demo" links to:
       fx::fxx
     but the target was not found. …
   ```
   A name with `::` must be a CMake target, it can't be a system library, so CMake can check it. That's why JUCE's targets are called `juce::juce_audio_utils` and so on: misspell one, and CMake tells you so with the exact line. Use `::` names for your own libraries too.

</details>

---

## M4 — "Why is my build so slow, and where did my assert go?"

*Two reports from your band's beta testers. One: "the synth is fine on my machine, but yours stutters". The other: "I set the frequency to 30000 and it didn't complain at all". Both are about build types.*

**Setup:** paste the setup block from [08](08-cmake-practical.md#setup). (It needs the one from 03 first, as described there.)

**Tasks:**
1. Build three versions side by side: `build-debug` (Debug), `build-release` (Release) and `build-none` (no `CMAKE_BUILD_TYPE` at all). Run `bench` in all three. Which is fastest? Which two are similar?
2. `touch apps/bench.cpp`, then build each folder with `--verbose`. Which optimisation and debug flags does each one use? Explain the result from task 1.
3. Add a setting for the frequency at the end of the top-level `CMakeLists.txt`:
   ```bash
   cat >> CMakeLists.txt << 'EOF'

   set(SYNTH_FREQUENCY 440 CACHE STRING "Frequency of the tone program in Hz")
   target_compile_definitions(tone PRIVATE FREQUENCY=${SYNTH_FREQUENCY})
   EOF
   ```
   Configure `build-debug` and `build-release` again, both with `-DSYNTH_FREQUENCY=30000` (and **without** `-DCMAKE_BUILD_TYPE`). Predict what `tone` does in each, then build and run both.
4. Did the two folders forget their build type, since you didn't pass it again? Check in `CMakeCache.txt`.
5. Which files were recompiled after you changed `SYNTH_FREQUENCY`? Why not `oscillator.cpp` or `bench.cpp`?
6. Configure `build-debug` once more, **without** any `-D`. Which frequency does `tone` use now? How do you get 440 back?
7. Listen to `tone.wav` from the Release run. 30000 Hz is above what anyone hears, but you hear a tone. Why? (Hint: the sample rate is 44100 Hz.)

<details>
<summary>Solution</summary>

1. ```bash
   cd ~/build-course/08-practical
   cmake -S . -B build-debug   -DCMAKE_BUILD_TYPE=Debug
   cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
   cmake -S . -B build-none
   cmake --build build-debug && cmake --build build-release && cmake --build build-none
   ./build-debug/bench; ./build-release/bench; ./build-none/bench
   ```
   Release is the fastest by far. Debug and "none" are similarly slow.

2. Debug: `-g`. Release: `-O3 -DNDEBUG`. None: **neither**, so no optimisation (like Debug) and no debug info (unlike Debug). The worst of both. Always set the build type.

3. ```bash
   cmake -S . -B build-debug   -DSYNTH_FREQUENCY=30000
   cmake -S . -B build-release -DSYNTH_FREQUENCY=30000
   cmake --build build-debug   && ./build-debug/tone
   cmake --build build-release && ./build-release/tone
   ```
   Debug stops: `Assertion … failed: frequency is above the audible range`. Release writes `tone.wav` without complaint, because `-DNDEBUG` switches every `assert` off. That's the beta tester's report.

4. No. `grep CMAKE_BUILD_TYPE build-*/CMakeCache.txt` still shows `Debug` and `Release`. Everything you pass with `-D` stays in the cache of that folder.

5. Only `apps/tone.cpp` (and then `tone` was relinked). The definition is set with `PRIVATE` on the target `tone`, so only `tone`'s files get a new `-DFREQUENCY=…`. The library and `bench` never see it. In a JUCE project, `target_compile_definitions` on the plugin target recompiles the whole plugin including JUCE, which is why changing them takes so long.

6. Still 30000: the cache wins over the default `440` in `CMakeLists.txt`. Either pass it again (`-DSYNTH_FREQUENCY=440`), or start fresh (`rm -rf build-debug`, or `cmake --fresh …`, then don't forget `-DCMAKE_BUILD_TYPE=Debug`).

7. A digital signal can only represent frequencies up to **half the sample rate** (22050 Hz here). Anything above "folds back" down: 44100 − 30000 = **14100 Hz**, a high but clearly audible tone. That's called *aliasing*, and it's exactly the kind of mistake the `assert` is there to catch while developing.

   And the first beta tester? They stutter because you gave them a Debug build. Check with `grep CMAKE_BUILD_TYPE build/CMakeCache.txt` before you send anything to anyone.

</details>

---

## M5 — My own code in a JUCE plugin

*Your plugin from [09](09-juce-cmake.md) runs. Now you want to add your own DSP code in a file of its own, and give the plugin your own name.*

**Setup:** the project `~/build-course/MyFirstPlugin` from [09](09-juce-cmake.md), built at least once (step 3). Then:

```bash
cd ~/build-course/MyFirstPlugin

cat > Gain.h << 'EOF'
#pragma once
#include <juce_audio_basics/juce_audio_basics.h>

// Changes the volume of every channel in the buffer by "db" decibels
void applyGainDb (juce::AudioBuffer<float>& buffer, float db);
EOF

cat > Gain.cpp << 'EOF'
#include "Gain.h"

void applyGainDb (juce::AudioBuffer<float>& buffer, float db)
{
    buffer.applyGain (juce::Decibels::decibelsToGain (db));
}
EOF
```

Now open `PluginProcessor.cpp`, add `#include "Gain.h"` below the other `#include`, and add this as the **last line inside** `processBlock`:

```cpp
    applyGainDb (buffer, -6.0f);
```

**Tasks:**
1. Build the Standalone target. Configure, compiler or linker? Why did `PluginProcessor.cpp` compile? Fix it.
2. Experiment: in `target_link_libraries`, misspell `juce::juce_audio_utils` as `juce::juce_audio_utlis` and build. Configure, compiler or linker? Compare with M3, task 5. Change it back.
3. Make it yours: the target should be called `MyGain`, the name shown in the DAW `My Gain`, and the codes should be your own. What do you have to change, and where? After the change, list all targets.
4. Commit everything (`.gitignore` should keep `build/` out).
5. "Works on my machine": clone your project into a new folder **without** `--recurse-submodules` and try to configure it. What happens, and how do you fix it? (The fix downloads JUCE again. Skip it on a slow connection, just read the solution.)
6. Set `COPY_PLUGIN_AFTER_BUILD TRUE`, build the VST3 (and on macOS the AU), and load `My Gain` in your DAW. Is it 6 dB quieter?

<details>
<summary>Solution</summary>

1. ```bash
   cmake --build build --target AudioPluginExample_Standalone
   ```
   A **linker** error:
   > **macOS:** `Undefined symbols for architecture arm64: "applyGainDb(juce::AudioBuffer<float>&, float)", referenced from: AudioPluginAudioProcessor::processBlock(…) in PluginProcessor.cpp.o`
   >
   > **Linux:** `undefined reference to 'applyGainDb(juce::AudioBuffer<float>&, float)'`

   `PluginProcessor.cpp` compiles because `Gain.h` is found (it's next to it) and the **declaration** is all the compiler needs. But `Gain.cpp` was never compiled, so there's no **definition**. Every new `.cpp` goes into `target_sources`:
   ```cmake
   target_sources(AudioPluginExample
       PRIVATE
           Gain.cpp
           PluginEditor.cpp
           PluginProcessor.cpp)
   ```

2. A **configure** error: `Target "AudioPluginExample" links to: juce::juce_audio_utlis but the target was not found.` Because of the `::`, CMake knows it must be a target and can check it (M3, task 6). Without the `::`, it would have become a confusing "file not found" in the build.

3. - Every `AudioPluginExample` in `CMakeLists.txt` → `MyGain` (in `juce_add_plugin`, `target_sources`, `target_compile_definitions`, `target_link_libraries`).
   - In `juce_add_plugin`: `PRODUCT_NAME "My Gain"`, your own `PLUGIN_MANUFACTURER_CODE` (4 characters, at least one capital letter) and `PLUGIN_CODE` (4 characters, exactly one capital letter), optionally `COMPANY_NAME`.
   - Optionally `project(MY_GAIN VERSION 0.0.1)`.

   ```bash
   rm -rf build
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
   cmake --build build --target help | grep MyGain
   ```
   You'll see `MyGain`, `MyGain_Standalone`, `MyGain_VST3`, `MyGain_AU` (macOS), …

4. ```bash
   git status            # build/ must not show up
   git add .
   git commit -m "Add gain, rename plugin to My Gain"
   ```

5. ```bash
   git clone ~/build-course/MyFirstPlugin ~/build-course/MyGain-clone
   cd ~/build-course/MyGain-clone
   ls submodules/JUCE                 # empty!
   cmake -S . -B build
   ```
   A **configure** error: `The source directory "…/submodules/JUCE" does not contain a CMakeLists.txt file.` The clone contains only the *pointer* to a JUCE commit, not JUCE itself. Fix:
   ```bash
   git submodule update --init        # downloads exactly the pinned JUCE commit
   cmake -S . -B build
   ```
   Next time: `git clone --recurse-submodules …`. Put that line into your project's README.

6. In `juce_add_plugin`, the line is already there as a comment: change `# COPY_PLUGIN_AFTER_BUILD TRUE/FALSE` to `COPY_PLUGIN_AFTER_BUILD TRUE`. Then:
   ```bash
   cmake --build build --target MyGain_VST3
   cmake --build build --target MyGain_AU     # macOS only
   ```
   JUCE copies the plugin to `~/Library/Audio/Plug-Ins/…` (macOS) or `~/.vst3/` (Linux). Rescan the plugins in your DAW. For a real test, use a Release build ([08](08-cmake-practical.md)).

</details>

---

## M6 — Quiz: who's complaining now?

*No setup, no terminal. For each message: **configure** (CMake), **compiler**, **linker**, or **runtime**? And what would you check first?*

1. `CMake Error at CMakeLists.txt:12 (target_link_libraries): Cannot specify link libraries for target "tone" which is not built by this project.`
2. `apps/chord.cpp:2:10: fatal error: 'oscillator.h' file not found` (in a project where `chord` links `synth`)
3. `CMake Error at CMakeLists.txt:5 (juce_add_plugin): Unknown CMake command "juce_add_plugin".`
4. `Undefined symbols for architecture arm64: "Reverb::process(float*, int)", referenced from: … in PluginProcessor.cpp.o`
5. `CMake Error: The source directory "/Users/kim/MyPlugin/submodules/JUCE" does not contain a CMakeLists.txt file.`
6. `Assertion failed: (FREQUENCY < 20000.0 && "frequency is above the audible range")`
7. `/usr/bin/ld: cannot find -lsynht`
8. `CMake Error at CMakeLists.txt:4 (add_executable): Cannot find source file: src/mian.cpp`
9. Not an error: *"My plugin uses 80 % CPU in the DAW, the same code in my friend's build only 10 %."*

<details>
<summary>Solution</summary>

1. **Configure.** `target_link_libraries(tone …)` comes before `add_executable(tone …)`, or the target name is misspelled.
2. **Compiler.** The include folder isn't passed on: in `synth`'s `CMakeLists.txt`, `target_include_directories` is `PRIVATE` instead of `PUBLIC` (M3). Also check the spelling in `target_link_libraries`.
3. **Configure.** `add_subdirectory(submodules/JUCE)` is missing, commented out, or comes after `juce_add_plugin`.
4. **Linker.** `Reverb.cpp` isn't in `target_sources`, or the definition doesn't match the declaration (C3, M5).
5. **Configure.** The JUCE submodule wasn't downloaded: `git submodule update --init`.
6. **Runtime.** The build was fine. A Debug build, and your own `assert` caught a mistake (M4). In JUCE, `jassert` stops in the debugger right at that line.
7. **Linker.** Something tries to link a library called `synht`: almost certainly a typo for the target `synth` in `target_link_libraries` (M3, task 5).
8. **Configure.** Typo in the file name, or the file is in a different folder (paths are relative to the folder of *this* `CMakeLists.txt`).
9. Not an error at all: you're running a **Debug** build. Check `grep CMAKE_BUILD_TYPE build/CMakeCache.txt` and measure with Release (M4).

</details>
