# 02 — Compiling a single file

**Goals:** compile and run a small synth, look at each step of the pipeline on its own, and know the compiler flags you'll meet again in CMake and JUCE.

## Our example: a tiny synth

For the rest of session 1 we work on one small program. It generates a sine tone and writes it to `tone.wav`, a file you can listen to. No JUCE yet, just plain C++.

**Setup** (paste the whole block; paste again to start over):

```bash
mkdir -p ~/build-course/02-synth && cd ~/build-course/02-synth

cat > synth.cpp << 'EOF'
#include <cmath>
#include <cstdint>
#include <fstream>
#include <iostream>
#include <string>
#include <vector>

#ifndef FREQUENCY
#define FREQUENCY 440.0   // can be changed from the command line, see below
#endif

constexpr double twoPi = 6.283185307179586;

// ---- Oscillator: produces one sine sample per call ---------------------
class Oscillator
{
public:
    Oscillator (double frequency, double sampleRate)
        : phaseIncrement (twoPi * frequency / sampleRate) {}

    float next()
    {
        float value = static_cast<float> (std::sin (phase));
        phase += phaseIncrement;
        if (phase >= twoPi)
            phase -= twoPi;
        return value;
    }

private:
    double phase = 0.0;
    double phaseIncrement;
};

// ---- WAV writer: 16 bit, mono (assumes a little-endian CPU) -------------
void writeWav (const std::string& path, const std::vector<float>& samples, int sampleRate)
{
    std::ofstream file (path, std::ios::binary);
    auto write32 = [&] (uint32_t v) { file.write (reinterpret_cast<const char*> (&v), 4); };
    auto write16 = [&] (uint16_t v) { file.write (reinterpret_cast<const char*> (&v), 2); };

    const auto dataSize = static_cast<uint32_t> (samples.size() * 2);

    file.write ("RIFF", 4); write32 (36 + dataSize); file.write ("WAVE", 4);
    file.write ("fmt ", 4); write32 (16);
    write16 (1);                                    // format: PCM
    write16 (1);                                    // channels: mono
    write32 (static_cast<uint32_t> (sampleRate));
    write32 (static_cast<uint32_t> (sampleRate * 2)); // bytes per second
    write16 (2);                                    // bytes per sample frame
    write16 (16);                                   // bits per sample
    file.write ("data", 4); write32 (dataSize);

    for (float s : samples)
        write16 (static_cast<uint16_t> (static_cast<int16_t> (s * 32767.0f)));
}

// ---- main ------------------------------------------------------------
int main()
{
    const int sampleRate = 44100;
    const double seconds = 2.0;

    Oscillator osc (FREQUENCY, sampleRate);
    std::vector<float> samples;

    for (int i = 0; i < static_cast<int> (sampleRate * seconds); ++i)
        samples.push_back (0.5f * osc.next());

    writeWav ("tone.wav", samples, sampleRate);
    std::cout << "Wrote tone.wav (" << seconds << " s, " << FREQUENCY << " Hz)\n";
    return 0;
}
EOF
```

## Compile, run, listen

```bash
clang++ synth.cpp -o synth
./synth
```

> **macOS:** `afplay tone.wav`
>
> **Linux:** `aplay tone.wav` (or `pw-play tone.wav` with PipeWire), or open it in any audio player.

**Anatomy of the command:**

```
clang++   synth.cpp   -o synth
   │          │          │
compiler   input      output name (without -o you get a file called a.out)
```

## Looking inside the pipeline

`clang++ synth.cpp -o synth` ran all steps from [01](01-build-pipeline.md) at once and threw away the intermediate files. With a flag you can **stop after a step** and look at the result:

| Flag | Stops after | Output |
|---|---|---|
| `-E` | preprocessor | C++ text with all headers pasted in |
| `-S` | compiler | assembly (human-readable machine code) |
| `-c` | compiler + assembler | object file `.o` |
| *(none)* | linker | finished program |

### `-E`: what the compiler really sees

```bash
clang++ -E synth.cpp -o synth.ii
wc -l synth.cpp synth.ii     # count lines
tail -20 synth.ii            # your own code is at the very end
```

Your ~70 lines became **tens of thousands**, because `#include <iostream>` and friends were pasted in, along with everything *they* include. This is why C++ compiles slowly and why a JUCE build takes minutes: every `.cpp` pulls in big headers.

Also look for `FREQUENCY` in the `.ii` file: `grep -n FREQUENCY synth.ii`. It's gone, the preprocessor replaced it with `440.0`.

### `-S`: assembly

```bash
clang++ -S synth.cpp -o synth.s
grep -n "Oscillator" synth.s | head
```

You don't need to read assembly. But notice the weird names like `_ZN10Oscillator4nextEv`. That's `Oscillator::next()` with its **mangled name**: C++ encodes class, function name and parameter types into one symbol name. You'll see these names again in linker errors.

> **macOS:** names have an extra leading underscore: `__ZN10Oscillator4nextEv`.

### `-c`: object file, then link separately

```bash
clang++ -c synth.cpp -o synth.o   # compile only
file synth.o                      # "object file", not executable
./synth.o                         # doesn't run: it's not a program yet

clang++ synth.o -o synth          # link it
./synth                           # works
```

That's the key idea for the next chapters: **compiling and linking are two separate steps.** `clang++` is actually a *driver*: given `.cpp` files it compiles, given `.o` files it calls the linker (`ld`). Want to see the real linker call? `clang++ -v synth.o -o synth` (look at the last, very long line).

## Flags you should know

These are the ones CMake and JUCE set for you later. Now you know what they mean.

| Flag | Meaning | Why you care |
|---|---|---|
| `-std=c++17` | which C++ version | JUCE needs at least C++17 |
| `-Wall -Wextra` | turn on (more) warnings | warnings catch real bugs. Read them! |
| `-O0` / `-O2` / `-O3` | optimisation level (none → a lot) | **Debug** builds use `-O0`, **Release** `-O2`/`-O3`. For audio the difference can be dramatic |
| `-g` | include debug info | needed to step through code in Xcode/lldb |
| `-D NAME=value` | `#define` from the command line | JUCE uses this a lot, e.g. `JUCE_WEB_BROWSER=0` |
| `-I <dir>` | another folder to search for headers | → [03](03-headers-multiple-files.md) |

### Try `-D`: change the pitch without touching the code

```bash
clang++ -DFREQUENCY=880 synth.cpp -o synth
./synth        # now an octave higher
```

`#ifndef FREQUENCY` in the code means "only use 440 if nobody defined it already". In [09](../session-2-cmake/09-juce-cmake.md) you'll see the CMake way of doing this: `target_compile_definitions`.

### Try warnings

A classic audio bug: a gain that was never given a value. In `main`, make two changes:

1. Add `float gain;` as the first line (no value!).
2. In the loop, replace `0.5f * osc.next()` with `gain * osc.next()`.

Then:

```bash
clang++ synth.cpp -o synth                 # silent
clang++ -Wall -Wextra synth.cpp -o synth   # warning: variable 'gain' is uninitialized when used here
```

> **Linux with `g++`:** the wording is slightly different: `'gain' is used uninitialized`.

Without warnings, the program builds fine, but `gain` holds whatever was in memory. **Turn your volume down** and listen: maybe silence, maybe loud noise. In a plugin, that's the click you can't explain. Fix it with `float gain = 0.5f;`.

A warning still produces a program. An error doesn't. **Always build with `-Wall -Wextra`.**

### A realistic command

```bash
clang++ -std=c++17 -Wall -Wextra -O2 -g synth.cpp -o synth
```

## Clean up

```bash
rm -f synth synth.o synth.s synth.ii tone.wav
```

## Summary

- `clang++ file.cpp -o name` does everything. `-E`, `-S`, `-c` stop after one step.
- `-c` makes an object file. Linking is a separate step: `clang++ file.o -o name`.
- Important flags: `-std=`, `-Wall -Wextra`, `-O`, `-g`, `-D`, `-I`.
