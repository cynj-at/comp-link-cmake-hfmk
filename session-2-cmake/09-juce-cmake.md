# 09 — JUCE and CMake

**Goals:** set up a JUCE plugin project from scratch with JUCE as a git submodule, build and run the Standalone version, and read a JUCE `CMakeLists.txt` line by line, recognising everything from the earlier chapters.

## Before you start

- **Download time.** JUCE is a big repository (a few hundred MB). If you do this in class, start step 1 first and read on while it downloads.
- **First configure and build time.** The first configure takes a minute or two, because JUCE builds a small helper tool (`juceaide`) for itself. The first build then compiles a large part of JUCE and takes a few more minutes. Later builds are fast. You know why from [07](07-targets-libraries.md#interface-libraries-only-instructions-no-code).

> **macOS:** the Command Line Tools are enough for building with Makefiles or Ninja. For `-G Xcode` you need the full Xcode app.

> **Linux:** JUCE needs a few development packages (ALSA, X11, FreeType, …). The exact list for your distribution is in `submodules/JUCE/docs/Linux Dependencies.md` once you've done step 1.

## Step 1: a new project with JUCE as a submodule

A **submodule** is a git repository inside your git repository. Your project doesn't copy JUCE's files into its own history. It only stores **which commit of JUCE** it uses, like a bookmark.

```bash
mkdir -p ~/build-course/MyFirstPlugin && cd ~/build-course/MyFirstPlugin
git init

git submodule add https://github.com/juce-framework/JUCE.git submodules/JUCE
```

We put JUCE into a folder `submodules/`. That keeps the project folder tidy, and if you add more libraries later (e.g. a DSP library from GitHub), they go right next to it.

Now pin the JUCE version your course uses (list all with `git -C submodules/JUCE tag`):

```bash
git -C submodules/JUCE checkout <version>        # e.g. 9.0.5
```

(`git -C submodules/JUCE …` = "run this git command inside the `submodules/JUCE` folder".)

Look at what happened:

```bash
cat .gitmodules           # where the submodule comes from
git status                # new: .gitmodules and submodules/JUCE
git submodule status      # the exact JUCE commit your project points to
```

Commit it:

```bash
git add .gitmodules submodules/JUCE
git commit -m "Add JUCE as a submodule"
```

Your repository now contains a tiny file `.gitmodules` (the URL) and a pointer to one JUCE commit. Everyone who clones your project gets exactly that JUCE version.

### Cloning a project with submodules

The classic trap. A normal `git clone` leaves the `submodules/JUCE` folder **empty**:

```bash
git clone --recurse-submodules <url>      # right: gets JUCE too

git clone <url>                           # forgot it?
git submodule update --init               # … then this fixes it
```

With an empty `submodules/JUCE` folder, CMake fails with something like *"does not contain a CMakeLists.txt file"*. Now you know why.

### Updating JUCE later

```bash
git -C submodules/JUCE fetch --tags
git -C submodules/JUCE checkout <new-version>
git add submodules/JUCE
git commit -m "Update JUCE to <new-version>"
```

## Step 2: the plugin files

JUCE comes with a minimal example plugin made for exactly this. Copy it into your project:

```bash
cp submodules/JUCE/examples/CMake/AudioPlugin/* .
ls
```

`CMakeLists.txt`, `PluginProcessor.h/.cpp` (the audio part) and `PluginEditor.h/.cpp` (the GUI).

The example's `CMakeLists.txt` doesn't know yet where JUCE is. Open it and find this line:

```cmake
# add_subdirectory(JUCE)                    # If you've put JUCE in a subdirectory called JUCE
```

Remove the `# ` at the start so it becomes active, and change the path to where our JUCE is:

```cmake
add_subdirectory(submodules/JUCE)
```

(Or let `sed` do it: `sed -i.bak 's|^# add_subdirectory(JUCE)|add_subdirectory(submodules/JUCE)|' CMakeLists.txt && rm -f CMakeLists.txt.bak`)

Keep `build/` out of git and commit:

```bash
echo "build*/" > .gitignore
git add .
git commit -m "Add example plugin"
```

## Step 3: build and run the Standalone

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --target AudioPluginExample_Standalone --parallel
```

Configuring prints a few JUCE messages (`Building juceaide` …). The build takes a while the first time. Watch the `Building CXX object` lines: you'll see `submodules/JUCE/modules/juce_core/juce_core.cpp`, `juce_audio_basics.cpp`, … being compiled as part of **your** target. That's the `INTERFACE` trick from [07](07-targets-libraries.md#interface-libraries-only-instructions-no-code) in action. Then start it:

> **macOS:**
> ```bash
> open "build/AudioPluginExample_artefacts/Debug/Standalone/Audio Plugin Example.app"
> ```

> **Linux:**
> ```bash
> "./build/AudioPluginExample_artefacts/Debug/Standalone/Audio Plugin Example"
> ```

A window with "Hello World!". That's your plugin, running as a normal program. 🎉

Build it again: `cmake --build build --target AudioPluginExample_Standalone`. Done in a second, nothing changed. Touch `PluginEditor.cpp` and build again: only that file (and the link step) runs.

## Step 4: reading the `CMakeLists.txt`

The example's `CMakeLists.txt` is full of helpful comments. Without them, it's this (slightly shortened):

```cmake
cmake_minimum_required(VERSION 3.22)
project(AUDIO_PLUGIN_EXAMPLE VERSION 0.0.1)

add_subdirectory(submodules/JUCE)

juce_add_plugin(AudioPluginExample
    PLUGIN_MANUFACTURER_CODE Juce
    PLUGIN_CODE Dem0
    FORMATS AU VST3 Standalone
    PRODUCT_NAME "Audio Plugin Example"
    NEEDS_WEB_BROWSER FALSE
    NEEDS_CURL FALSE)

target_sources(AudioPluginExample
    PRIVATE
        PluginEditor.cpp
        PluginProcessor.cpp)

target_compile_definitions(AudioPluginExample
    PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0)

target_link_libraries(AudioPluginExample
    PRIVATE
        juce::juce_audio_utils
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags)
```

Almost nothing new. Line by line:

| Line | What it does | Seen in |
|---|---|---|
| `cmake_minimum_required`, `project` | as always | [06](06-cmake-basics.md) |
| `add_subdirectory(submodules/JUCE)` | reads `submodules/JUCE/CMakeLists.txt`. That defines all `juce::…` targets and JUCE's own commands like `juce_add_plugin` | [07](07-targets-libraries.md#add_subdirectory-one-cmakeliststxt-per-part) |
| `juce_add_plugin(AudioPluginExample …)` | JUCE's version of `add_executable`/`add_library`: creates the plugin targets (see below) | new |
| `target_sources(… PRIVATE …)` | the `.cpp` files of your plugin, like the file list in `add_executable` | [06](06-cmake-basics.md) |
| `target_compile_definitions(… PUBLIC …)` | `-D` flags. JUCE modules have many `JUCE_…` switches to turn features on and off | [02](../session-1-compile-link/02-compiling.md#try--d-change-the-pitch-without-touching-the-code), [06](06-cmake-basics.md#try-it-change-the-pitch-from-cmake) |
| `target_link_libraries(… PRIVATE juce::juce_audio_utils)` | "my plugin uses this JUCE module" → its include paths, definitions, source files, system frameworks, and all modules **it** depends on | [07](07-targets-libraries.md) |
| `juce::juce_recommended_…_flags` | `INTERFACE` libraries without any code, they only carry flags: optimisation, link-time optimisation, warnings | [07](07-targets-libraries.md#interface-libraries-only-instructions-no-code) |

### What `juce_add_plugin` creates

One call, several targets:

```
                       AudioPluginExample                ← your code + JUCE modules,
                  (static library, "shared code")          compiled ONCE
                 ┌────────────┼────────────────┐
                 ▼            ▼                ▼
   AudioPluginExample_VST3  …_AU (macOS)  AudioPluginExample_Standalone
          .vst3              .component      .app / program
```

- `AudioPluginExample` is a **static library** with all your code and the JUCE code. That's why `target_sources` and `target_link_libraries` go to this target.
- Each format is a small extra target that links that library and adds the format-specific glue. Same idea as `tone` and `chord` linking `synth` in [07](07-targets-libraries.md).
- That's why the definitions are `PUBLIC`: the format targets have to see the same settings as the shared code.

```bash
cmake --build build --target help | grep AudioPluginExample     # list the targets (Makefiles/Ninja)
```

Results end up in `build/AudioPluginExample_artefacts/<build type>/<format>/`.

The other settings in `juce_add_plugin`:

| Setting | Meaning |
|---|---|
| `PRODUCT_NAME` | the name DAWs and Finder show |
| `PLUGIN_MANUFACTURER_CODE` | 4 characters identifying **you**. Pick your own (at least one capital letter) |
| `PLUGIN_CODE` | 4 characters identifying **this plugin** (exactly one capital letter). Two plugins with the same codes confuse DAWs |
| `FORMATS` | which plugin targets to create: `VST3`, `AU`, `AUv3`, `Standalone`, `LV2`, … (AU only exists on macOS) |
| `NEEDS_WEB_BROWSER`, `NEEDS_CURL` | extra system libraries JUCE would need. Off = fewer dependencies |
| optional: `COMPANY_NAME`, `IS_SYNTH`, `NEEDS_MIDI_INPUT`, `COPY_PLUGIN_AFTER_BUILD`, … | see the comments in the file, and `submodules/JUCE/docs/CMake API.md` for everything |

## Step 5: changing things

### Add a JUCE module

You want JUCE's DSP classes (filters, FFT, …). Add this to `PluginProcessor.h`, below the existing `#include`:

```cpp
#include <juce_dsp/juce_dsp.h>
```

And use something from it in `PluginProcessor.cpp`, e.g. at the start of `prepareToPlay`:

```cpp
juce::dsp::FFT fft (10);
juce::ignoreUnused (fft);
```

Build. The compiler is happy! All JUCE modules live in the same folder (`submodules/JUCE/modules/`), and that folder is already an include path because of `juce_audio_utils`. So the **header** is found. But nobody compiled the module's **`.cpp` files**, so the linker complains:

> **macOS:** `Undefined symbols for architecture arm64: "juce::dsp::FFT::FFT(int)", referenced from: …PluginProcessor.cpp.o`
>
> **Linux:** `PluginProcessor.cpp:89: undefined reference to 'juce::dsp::FFT::FFT(int)'`

A linker error, exactly like in [04](../session-1-compile-link/04-linking-libraries.md#linker-error-1-undefined-symbol): declared (in the header), but never defined (the module's code isn't part of the build). (Because it's a Debug build with `-g`, the linker can even tell you the line in your code that uses it.)

The fix, from [07](07-targets-libraries.md#what-cmake-runs-now):

```cmake
target_link_libraries(AudioPluginExample
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    …
```

Build again: the `juce_dsp` code gets compiled, and it links. **Rule for JUCE: every module you use must be in `target_link_libraries`.** If you see *"undefined reference"* or *"Undefined symbols"* for something in `juce::…`, a module is missing.

### Add your own `.cpp` file

Create e.g. `Gain.h` and `Gain.cpp` and use them in `PluginProcessor.cpp`. Forget to add `Gain.cpp` to `target_sources`, and you get the classic from [04](../session-1-compile-link/04-linking-libraries.md#linker-error-1-undefined-symbol): *"Undefined symbols … referenced from PluginProcessor.cpp.o"*. **Every new `.cpp` goes into `target_sources`.**

### Build all formats, try it in a DAW

```bash
cmake --build build --parallel
```

builds every format. To make your DAW find the plugin, either copy it into the plugin folder by hand, or set `COPY_PLUGIN_AFTER_BUILD TRUE` in `juce_add_plugin`, and JUCE copies it after each build:

> **macOS:** `~/Library/Audio/Plug-Ins/VST3/` and `~/Library/Audio/Plug-Ins/Components/` (AU)
>
> **Linux:** `~/.vst3/`

### Make it yours

Rename the target from `AudioPluginExample` to e.g. `MyFirstPlugin` (it appears in every `target_…` call!), set your own `PRODUCT_NAME`, `COMPANY_NAME` and the two codes. Then delete `build/` and configure again. The targets are now `MyFirstPlugin_Standalone`, `MyFirstPlugin_VST3`, …

### Xcode

> **macOS:**
> ```bash
> cmake -S . -B build-xcode -G Xcode
> open build-xcode/AUDIO_PLUGIN_EXAMPLE.xcodeproj
> ```
> Pick the scheme `AudioPluginExample_Standalone` at the top and press Run. The project file is named after `project(…)` in `CMakeLists.txt`.

## When something goes wrong: where to look

| You see… | Most likely | Fix in `CMakeLists.txt` |
|---|---|---|
| CMake: *"does not contain a CMakeLists.txt"* for `submodules/JUCE` | submodule not downloaded | `git submodule update --init` (not in CMake at all) |
| CMake: *"Unknown CMake command juce_add_plugin"* | `add_subdirectory(submodules/JUCE)` missing or still commented out | uncomment it, before `juce_add_plugin` |
| linker: *"Undefined symbols"* / *"undefined reference"* for something in `juce::…` | JUCE module not linked | add `juce::juce_xyz` to `target_link_libraries` |
| linker: *"Undefined symbols"* for one of **your** functions | `.cpp` not in the build, or signature mismatch | add it to `target_sources` / compare `.h` and `.cpp` |
| linker: *"duplicate symbol"* | a function or variable defined in a header | `inline`/`constexpr`, or move it into a `.cpp` |
| plugin crackles, Standalone is slow | Debug build | measure with `-DCMAKE_BUILD_TYPE=Release` ([08](08-cmake-practical.md)) |

## Summary

- `git submodule add <url> submodules/JUCE` + `git -C submodules/JUCE checkout <version>`: your project pins one exact JUCE version. Clone with `--recurse-submodules`.
- `add_subdirectory(submodules/JUCE)` makes the `juce::…` targets and `juce_add_plugin` available.
- `juce_add_plugin(Name …)` creates a shared-code library `Name` and one target per format, `Name_VST3`, `Name_Standalone`, …
- Your `.cpp` files → `target_sources`. JUCE modules → `target_link_libraries`. `JUCE_…` switches → `target_compile_definitions`.
- In the end, it's still `clang++ -c` for every file and one link step per format. You can check with `--verbose`.
