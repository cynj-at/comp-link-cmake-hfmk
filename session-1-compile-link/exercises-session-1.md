# Exercises — Session 1: compiling and linking

Every exercise tells a small story. Most of them start with a **setup block**: paste it into the terminal and it builds the situation (including the mistake) in its own folder under `~/build-course/`. Paste it again any time to start over.

> **Before you start:**
> - zsh users: run `setopt interactivecomments` so you can paste commands with `# comments`.
> - Check that your compiler works: `clang++ --version`. If not, see [01](01-build-pipeline.md#try-it-is-your-compiler-there).
> - **Read the whole error message**, top to bottom, before you change anything. First question every time: *compiler or linker?*

| # | Scenario | After chapter | You'll practise |
|---|---|---|---|
| C1 | My first build | [02](02-compiling.md) | compiling, flags, `-D` |
| C2 | "file not found" | [03](03-headers-multiple-files.md) | `-I`, include paths |
| C3 | "Undefined symbols" | [04](04-linking-libraries.md) | reading linker errors, `nm` |
| C4 | "duplicate symbol" | [04](04-linking-libraries.md) | definitions in headers, `constexpr`/`inline` |
| C5 | "Do I really have to rebuild everything?" | [03](03-headers-multiple-files.md) | `-c`, dependencies, timestamps |
| C6 | My own synth library | [04](04-linking-libraries.md) | static library, `-I` + `-L` + `-l` |
| C7 | Quiz: who's complaining? | all | telling compiler, linker and loader errors apart |

---

## C1 — My first build

*A friend sends you `synth.cpp` and says "just compile it". Let's find out what that means.*

**Setup:** paste the setup block from [02](02-compiling.md#our-example-a-tiny-synth). It creates `~/build-course/02-synth/synth.cpp`.

**Tasks:**
1. Compile `synth.cpp` into a program called `synth`, run it and listen to `tone.wav`.
2. Build it again, this time with C++17, all warnings and optimisation on. Any warnings?
3. Without changing the code, build three programs: `synth_a` (440 Hz), `synth_c` (523.25 Hz) and `synth_e` (659.26 Hz).
4. Run them one after another and rename each `tone.wav` so they don't overwrite each other (`a.wav`, `c.wav`, `e.wav`). Listen. What chord is it?
5. Make the compiler stop after the compiler step: create `synth.o`. Then link it into a program in a second command.

<details>
<summary>Solution</summary>

```bash
cd ~/build-course/02-synth

# 1
clang++ synth.cpp -o synth
./synth
afplay tone.wav           # macOS
aplay tone.wav            # Linux

# 2
clang++ -std=c++17 -Wall -Wextra -O2 synth.cpp -o synth

# 3
clang++ -DFREQUENCY=440    synth.cpp -o synth_a
clang++ -DFREQUENCY=523.25 synth.cpp -o synth_c
clang++ -DFREQUENCY=659.26 synth.cpp -o synth_e

# 4
./synth_a && mv tone.wav a.wav
./synth_c && mv tone.wav c.wav
./synth_e && mv tone.wav e.wav
```

It's A minor (A, C, E).

```bash
# 5
clang++ -c synth.cpp -o synth.o
clang++ synth.o -o synth
```

Note: for task 3 you had to compile **the whole file three times**, because `-D` changes what the preprocessor produces. In a JUCE project, changing a compile definition in `CMakeLists.txt` also causes a full rebuild.

</details>

---

## C2 — "file not found"

*You downloaded a small helper library for MIDI notes and put it into your project. Now nothing compiles anymore.*

**Setup:**

```bash
rm -rf ~/build-course/c2-headers
mkdir -p ~/build-course/c2-headers/{src,include,third_party/notes}
cd ~/build-course/c2-headers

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

**Tasks:**
1. Try to build it: `clang++ src/main.cpp src/gain.cpp -o notes`. Is it a compiler or a linker error? Which file, which line?
2. Fix the first problem with **one** `-I`. Build again. New error?
3. `main.cpp` says `#include <notes/notes.h>`. Which folder do you have to pass with `-I`: `third_party` or `third_party/notes`? Why?
4. Get it to build and run. Expected: `261.626 Hz` and `0.501187`.
5. Question: `src/gain.cpp` also includes `"gain.h"`. Would it compile without `-I include`?

<details>
<summary>Solution</summary>

1. Compiler (more precisely the preprocessor): `src/main.cpp:2:10: fatal error: 'gain.h' file not found`. With `"…"` the compiler looks next to `main.cpp` (in `src/`) first, and `gain.h` isn't there.

2. ```bash
   clang++ -I include src/main.cpp src/gain.cpp -o notes
   ```
   Next error: `'notes/notes.h' file not found`.

3. `third_party`. The compiler glues the `-I` folder and the include path together: `third_party` + `/` + `notes/notes.h`. With `-I third_party/notes` it would look for `third_party/notes/notes/notes.h`.

   JUCE works exactly like this: `#include <juce_core/juce_core.h>` plus `-I …/JUCE/modules`.

4. ```bash
   clang++ -I include -I third_party src/main.cpp src/gain.cpp -o notes
   ./notes
   ```

5. No. `gain.h` isn't next to `gain.cpp` either. Each `.cpp` is compiled on its own, and each one needs to find its headers.

</details>

---

## C3 — "Undefined symbols"

*A colleague wrote a fade-out function and a small build script. "It worked on my machine", they say.*

**Setup:**

```bash
rm -rf ~/build-course/c3-undefined
mkdir -p ~/build-course/c3-undefined && cd ~/build-course/c3-undefined

cat > envelope.h << 'EOF'
#pragma once

// Linear fade-out: full volume at position 0, silence at position == length
float fadeOut (float sample, int position, int length);
EOF

cat > envelope.cpp << 'EOF'
#include "envelope.h"

float fadeOut (float sample, int position, long length)
{
    return sample * (1.0f - static_cast<float> (position) / static_cast<float> (length));
}
EOF

cat > main.cpp << 'EOF'
#include <iostream>
#include "envelope.h"

int main()
{
    const int length = 8;
    for (int i = 0; i <= length; ++i)
        std::cout << fadeOut (1.0f, i, length) << " ";
    std::cout << "\n";
    return 0;
}
EOF

cat > build.sh << 'EOF'
#!/bin/sh
clang++ -std=c++17 -Wall -Wextra main.cpp -o fade
EOF

ls
```

**Tasks:**
1. Build with `sh build.sh`. Compiler or linker error? Answer two questions from the message: **what** is missing, and **who** needs it?
2. Fix `build.sh` and build again.
3. Still an error?! Compile both files separately with `-c` and compare their symbols with `nm -C`. What's the difference?
4. Fix the bug so the program prints `1 0.875 0.75 … 0`.
5. Think: why didn't the **compiler** complain about the mistake in task 3?

<details>
<summary>Solution</summary>

1. Linker error (`Undefined symbols` / `undefined reference`, `linker command failed`). Missing: `fadeOut(float, int, int)`. Needed by: `main` in `main.o` (here a temporary file like `/tmp/main-c35ade.o`, because compiling and linking happened in one command).

2. `envelope.cpp` was never part of the build. In `build.sh`:
   ```bash
   clang++ -std=c++17 -Wall -Wextra main.cpp envelope.cpp -o fade
   ```

3. ```bash
   clang++ -c main.cpp -o main.o
   clang++ -c envelope.cpp -o envelope.o
   nm -C main.o | grep fadeOut       # U fadeOut(float, int, int)
   nm -C envelope.o | grep fadeOut   # T fadeOut(float, int, long)
   ```
   `main.o` needs a version with `int length`, `envelope.cpp` defines one with `long length`.

4. In `envelope.cpp`, change `long length` to `int length`. Then `sh build.sh && ./fade`.

5. In C++ you can have several functions with the same name and different parameters (*overloading*). So for the compiler, `fadeOut(float, int, long)` is a perfectly valid **new** function, it doesn't have to match the header. Only the linker notices that nobody defined the one that `main` uses.

   Tip: always include your own header in the `.cpp` (as done here) and copy the function signature from the header instead of typing it again.

</details>

---

## C4 — "duplicate symbol"

*You want all global settings in one place, so you create `settings.h`. Everything compiles, but it won't link.*

**Setup:**

```bash
rm -rf ~/build-course/c4-duplicate
mkdir -p ~/build-course/c4-duplicate && cd ~/build-course/c4-duplicate

cat > settings.h << 'EOF'
#pragma once

float masterVolume = 0.8f;
int   sampleRate   = 48000;
EOF

cat > mixer.h << 'EOF'
#pragma once
float mix (float a, float b);
EOF

cat > mixer.cpp << 'EOF'
#include "mixer.h"
#include "settings.h"

float mix (float a, float b) { return (a + b) * 0.5f * masterVolume; }
EOF

cat > main.cpp << 'EOF'
#include <iostream>
#include "mixer.h"
#include "settings.h"

int main()
{
    std::cout << "Sample rate: " << sampleRate << "\n";
    std::cout << "mix(1, 0.5) = " << mix (1.0f, 0.5f) << "\n";
    return 0;
}
EOF
```

**Tasks:**
1. Build: `clang++ main.cpp mixer.cpp -o mixer`. Which symbols are duplicated, and in which object files?
2. Compile both files with `-c` only. Does that work? Why?
3. `settings.h` has `#pragma once`. Why doesn't it help?
4. These are constants. Fix `settings.h` with one keyword per line, so it links. Expected output: `0.6`.
5. What if `masterVolume` should be changeable while the program runs (no constant)? Find a fix for that too.

<details>
<summary>Solution</summary>

1. `masterVolume` and `sampleRate`, in `main.o` and `mixer.o`. Because you compiled and linked in one command, the `.o` files have temporary names like `/tmp/main-ab3d9a.o`.

2. Yes. Each `.cpp` on its own contains exactly one definition. The problem only appears when the linker puts them together.

3. `#pragma once` works only **within one** `.cpp`. `main.cpp` and `mixer.cpp` are compiled separately and each gets its own copy of `settings.h`.

4. ```cpp
   constexpr float masterVolume = 0.8f;
   constexpr int   sampleRate   = 48000;
   ```
   `constexpr` (and `const`) global variables are private to each `.cpp`. Each file gets its own copy, but they don't collide, and since they never change, nobody notices.

5. Two options:
   - `inline float masterVolume = 0.8f;` (C++17): "you'll see this in several files, it's one and the same variable".
   - Classic: in `settings.h` only declare it, `extern float masterVolume;`, and define it in exactly one `.cpp` (e.g. a new `settings.cpp` with `float masterVolume = 0.8f;`). Don't forget to add that file to the build.

</details>

---

## C5 — "Do I really have to rebuild everything?"

*Your project is growing, and every build takes longer. Let's find out how much work is actually necessary.*

**Setup:** paste the setup block from [03](03-headers-multiple-files.md#our-synth-split-up). It creates `~/build-course/03-split` with `main.cpp`, `oscillator.h/.cpp` and `wav_writer.h/.cpp`.

**Tasks:**
1. Compile each `.cpp` into its own `.o`, then link them into `synth`. Run it.
2. Change the default frequency in `main.cpp` from `440.0` to `220.0`. Which files do you need to recompile? Do only that, relink, check the result.
3. Now add a comment to `oscillator.h`. Which `.o` files are out of date now? Draw the "who includes what" diagram from 03 if it helps.
4. Look at `ls -lt --time-style=full-iso *.cpp *.h *.o` (macOS: `ls -lT -t *.cpp *.h *.o`). How could a *program* find out which `.o` files are out of date?
5. Think: what could happen if you change `oscillator.h` (e.g. add a new member variable to the class), but only recompile `oscillator.cpp` and forget `main.cpp`?

<details>
<summary>Solution</summary>

```bash
cd ~/build-course/03-split

# 1
clang++ -c main.cpp       -o main.o
clang++ -c oscillator.cpp -o oscillator.o
clang++ -c wav_writer.cpp -o wav_writer.o
clang++ main.o oscillator.o wav_writer.o -o synth
./synth

# 2: only main.cpp changed
clang++ -c main.cpp -o main.o
clang++ main.o oscillator.o wav_writer.o -o synth
./synth
```

3. `main.o` and `oscillator.o`. Both `.cpp` files include `oscillator.h`. `wav_writer.o` is fine.

4. Compare the times: a `.o` is out of date if it's **older** than its `.cpp` **or any header it includes**. A program just needs to know the list of dependencies and compare timestamps. That's exactly what `make` and `ninja` do, and CMake writes those lists for you. → [05](../session-2-cmake/05-why-cmake.md)

5. `main.o` still has the **old** idea of how big an `Oscillator` is and where its members are. `oscillator.o` has the new one. The linker can't notice (the names still match), so you get a program that links fine and then behaves strangely or crashes. One of the nastiest bugs there is, and the best reason not to do this by hand.

</details>

---

## C6 — My own synth library

*Your oscillator and WAV writer are so useful that you want to use them in other programs without copying the code. Time for a library.*

**Setup:** paste the setup block from [03](03-headers-multiple-files.md#our-synth-split-up), then:

```bash
mkdir -p ~/build-course/c6-chord && cd ~/build-course/c6-chord

cat > chord.cpp << 'EOF'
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
```

**Tasks:**
1. In `~/build-course/03-split`, build a static library `libsynth.a` from `oscillator.cpp` and `wav_writer.cpp`.
2. "Install" it: create `~/build-course/mylibs/synth/include` and `~/build-course/mylibs/synth/lib`, and copy the headers and the library there.
3. In `~/build-course/c6-chord`, build `chord.cpp` against your installed library. You'll need `-I`, `-L` and `-l`. Listen to `chord.wav`.
4. Delete `~/build-course/03-split`. Does `chord` still run? Can you still *build* it?
5. Do the same with a shared library instead. What happens when you delete the library now and run `chord`?

<details>
<summary>Solution</summary>

```bash
# 1
cd ~/build-course/03-split
clang++ -c oscillator.cpp -o oscillator.o
clang++ -c wav_writer.cpp -o wav_writer.o
ar rcs libsynth.a oscillator.o wav_writer.o

# 2
mkdir -p ~/build-course/mylibs/synth/include ~/build-course/mylibs/synth/lib
cp oscillator.h wav_writer.h ~/build-course/mylibs/synth/include/
cp libsynth.a ~/build-course/mylibs/synth/lib/

# 3
cd ~/build-course/c6-chord
clang++ -I ~/build-course/mylibs/synth/include chord.cpp -L ~/build-course/mylibs/synth/lib -l synth -o chord
./chord
```

4. Yes to both: the library code was **copied into** `chord`, and the headers and library are in `mylibs`, which you didn't delete.

5. Build it with `-dynamiclib` (macOS) or `-shared -fPIC` (Linux) as in [04](04-linking-libraries.md#shared-library-dylib--so), and remove `libsynth.a` from `mylibs/synth/lib` first. Now `chord` needs the library **every time it starts**. Delete it, and `chord` won't start anymore (`Library not loaded` / `cannot open shared object file`).

Notice how long the build command in task 3 got. Now imagine JUCE with its dozens of modules. In CMake the same thing will be: `target_link_libraries(chord PRIVATE synth)`.

</details>

---

## C7 — Quiz: who's complaining?

*No setup, no terminal. For each message: compiler, linker or loader (at runtime)? And what would you check first?*

1. `main.cpp:14:5: error: use of undeclared identifier 'osc'`
2. `Undefined symbols for architecture arm64: "Reverb::process(float*, int)", referenced from: PluginProcessor::processBlock(…) in PluginProcessor.o`
3. `PluginProcessor.cpp:89: undefined reference to 'juce::dsp::FFT::FFT(int)'`
4. `duplicate symbol 'tempo' in: PluginProcessor.o PluginEditor.o`
5. `warning: unused parameter 'midiMessages'`
6. `dyld: Library not loaded: @rpath/libfoo.dylib`
7. `main.cpp:20:5: error: no matching function for call to 'writeWav'`

<details>
<summary>Solution</summary>

1. **Compiler.** Typo, or the variable isn't declared in this scope. Look at line 14.
2. **Linker.** `Reverb::process` is declared but has no definition in the build: is `Reverb.cpp` part of the build (in CMake: `target_sources`)? Is `process` actually written there, with exactly the same parameters?
3. **Linker** (the `:89` is only there because of debug info, it's still the linker). The JUCE header was found, but the code of the `juce_dsp` module isn't part of the build. In JUCE this means `juce::juce_dsp` is missing from `target_link_libraries`. Compare with 2: same kind of error, but there it's *your* code that's missing.
4. **Linker.** A global variable `tempo` is defined in a header that both files include. Make it `constexpr`/`inline`, or `extern` + one definition in a `.cpp`.
5. **Compiler**, but only a warning. The program was built. (Very common in JUCE's `processBlock`. Harmless here, but read every warning once.)
6. **Loader**, at runtime. The program was built fine, but the shared library can't be found when it starts.
7. **Compiler.** `writeWav` exists, but you called it with the wrong number or types of arguments. Compare with C3: there the *call* matched the header, but the *definition* didn't, so only the linker noticed.

</details>
