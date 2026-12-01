# 03 — Headers and multiple files

**Goals:** split a program into several files, understand the difference between a *declaration* and a *definition*, know what `#include` and `#pragma once` really do, and use `-I` to tell the compiler where headers are.

## Why split at all?

One file works for 70 lines. A real plugin has thousands. Splitting helps because:

- you find things again (`oscillator.cpp` instead of line 1423 of `everything.cpp`),
- several people can work on different files (and get fewer git conflicts),
- **only changed files need to be recompiled.** With JUCE that's the difference between 5 seconds and 5 minutes.

A fresh JUCE plugin already comes split: `PluginProcessor.h/.cpp` (the audio) and `PluginEditor.h/.cpp` (the GUI).

## Declaration vs definition

| | Declaration | Definition |
|---|---|---|
| Says | "this exists, and this is how you call it" | "this is how it works" |
| Example | `float next();` | `float Oscillator::next() { … }` |
| Who needs it | the **compiler**, to compile a call | the **linker**, to fill in the "hole" |
| How often | as often as you like | **exactly once** in the whole program |

A **header** (`.h`) is a file full of declarations. Every `.cpp` that wants to use something `#include`s its header. The definitions go into exactly one `.cpp`.

Back to the orchestra: the header is the line in your part that says *"oboe solo here"*. The definition is the oboist actually playing it.

## Our synth, split up

**Setup** (paste the whole block; paste again to start over):

```bash
rm -rf ~/build-course/03-split
mkdir -p ~/build-course/03-split && cd ~/build-course/03-split

cat > oscillator.h << 'EOF'
#pragma once

class Oscillator
{
public:
    Oscillator (double frequency, double sampleRate);
    float next();

private:
    double phase = 0.0;
    double phaseIncrement;
};
EOF

cat > oscillator.cpp << 'EOF'
#include "oscillator.h"
#include <cmath>

constexpr double twoPi = 6.283185307179586;

Oscillator::Oscillator (double frequency, double sampleRate)
    : phaseIncrement (twoPi * frequency / sampleRate) {}

float Oscillator::next()
{
    float value = static_cast<float> (std::sin (phase));
    phase += phaseIncrement;
    if (phase >= twoPi)
        phase -= twoPi;
    return value;
}
EOF

cat > wav_writer.h << 'EOF'
#pragma once
#include <string>
#include <vector>

// Writes 16 bit mono WAV. Assumes a little-endian CPU.
void writeWav (const std::string& path, const std::vector<float>& samples, int sampleRate);
EOF

cat > wav_writer.cpp << 'EOF'
#include "wav_writer.h"
#include <cstdint>
#include <fstream>

void writeWav (const std::string& path, const std::vector<float>& samples, int sampleRate)
{
    std::ofstream file (path, std::ios::binary);
    auto write32 = [&] (uint32_t v) { file.write (reinterpret_cast<const char*> (&v), 4); };
    auto write16 = [&] (uint16_t v) { file.write (reinterpret_cast<const char*> (&v), 2); };

    const auto dataSize = static_cast<uint32_t> (samples.size() * 2);

    file.write ("RIFF", 4); write32 (36 + dataSize); file.write ("WAVE", 4);
    file.write ("fmt ", 4); write32 (16);
    write16 (1);
    write16 (1);
    write32 (static_cast<uint32_t> (sampleRate));
    write32 (static_cast<uint32_t> (sampleRate * 2));
    write16 (2);
    write16 (16);
    file.write ("data", 4); write32 (dataSize);

    for (float s : samples)
        write16 (static_cast<uint16_t> (static_cast<int16_t> (s * 32767.0f)));
}
EOF

cat > main.cpp << 'EOF'
#include <iostream>
#include <vector>
#include "oscillator.h"
#include "wav_writer.h"

#ifndef FREQUENCY
#define FREQUENCY 440.0
#endif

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

ls
```

Look at the files (`cat oscillator.h`, …). Who includes what?

```
   oscillator.h            wav_writer.h          ← declarations
     ▲      ▲                ▲       ▲
     │      └──────┐  ┌──────┘       │
     │             │  │              │
oscillator.cpp    main.cpp      wav_writer.cpp    ← definitions / usage
```

`main.cpp` only sees the **declarations**. It knows that `Oscillator::next()` exists and returns a `float`. That's enough to compile it. *How* `next()` works is none of its business.

## Building it

All at once:

```bash
clang++ main.cpp oscillator.cpp wav_writer.cpp -o synth
./synth
```

Notice: **headers are never passed to the compiler.** They only get pulled in by `#include`. You compile `.cpp` files.

Now step by step, like the pipeline in [01](01-build-pipeline.md) shows it:

```bash
clang++ -c main.cpp       -o main.o
clang++ -c oscillator.cpp -o oscillator.o
clang++ -c wav_writer.cpp -o wav_writer.o
ls *.o

clang++ main.o oscillator.o wav_writer.o -o synth
./synth
```

Three independent compile steps, one link step. The compile steps could even run **at the same time**. That's what your build system does on a multi-core machine.

## What needs to be rebuilt?

| You changed… | Recompile | Then |
|---|---|---|
| `oscillator.cpp` | only `oscillator.o` | relink |
| `main.cpp` | only `main.o` | relink |
| `oscillator.h` | **every `.cpp` that includes it** (`main.o` *and* `oscillator.o`) | relink |

Changing a header is expensive. In JUCE, touching a header that everything includes means rebuilding almost everything. Doing this bookkeeping by hand gets old fast. That's the job of a build system ([05](../session-2-cmake/05-why-cmake.md)).

## `#include` is copy-paste

Remember `-E` from [02](02-compiling.md)? Look at what the compiler gets for `main.cpp`:

```bash
clang++ -E main.cpp | grep -A 10 "class Oscillator"
```

The contents of `oscillator.h` were pasted right in.

`"…"` vs `<…>`:

- `#include "oscillator.h"`: your own headers. Searched first **next to the current file**, then in the `-I` folders.
- `#include <vector>`: system and library headers. Searched only in the `-I` folders and the system folders.

### `#pragma once`: paste only once

What if a header gets included twice? In bigger projects this happens all the time, indirectly: `main.cpp` includes `a.h` and `b.h`, and both of them include `oscillator.h`.

Try it: delete the `#pragma once` line from `oscillator.h`, and add a second `#include "oscillator.h"` to `main.cpp`. Then:

```bash
clang++ -c main.cpp -o main.o
```

```
error: redefinition of 'Oscillator'
```

The class got pasted in twice, and a class may only be defined once per `.cpp`. `#pragma once` at the top of a header tells the preprocessor: *"if you've pasted me in already, skip me."* Put it back and the error is gone.

**Every header starts with `#pragma once`.** Check `PluginProcessor.h` in any JUCE project.

> In older code you'll see the classic version of the same thing, called an *include guard*:
> ```cpp
> #ifndef OSCILLATOR_H
> #define OSCILLATOR_H
> // … the header …
> #endif
> ```

## `-I`: where are the headers?

Real projects keep headers and sources in separate folders. Let's do that:

```bash
mkdir -p include src
mv *.h include/
mv *.cpp src/
rm -f *.o synth
ls -R
```

Build again:

```bash
clang++ src/main.cpp src/oscillator.cpp src/wav_writer.cpp -o synth
```

```
src/main.cpp:3:10: fatal error: 'oscillator.h' file not found
```

> **Linux with `g++`:** `fatal error: oscillator.h: No such file or directory`

This is a **compiler** error (file and line!). The compiler looked next to `main.cpp`, in `src/`, and found nothing. Tell it where else to look with `-I`:

```bash
clang++ -I include src/main.cpp src/oscillator.cpp src/wav_writer.cpp -o synth
./synth
```

You can pass `-I` several times. In CMake this becomes `target_include_directories(... include)`.

**And JUCE?** `#include <juce_audio_processors/juce_audio_processors.h>` only works because the build adds `-I path/to/JUCE/modules`. You'll never type that `-I` yourself: CMake adds it when your plugin uses JUCE. More in [09](../session-2-cmake/09-juce-cmake.md).

Curious where `<vector>` comes from? This prints the system search folders:

```bash
clang++ -E -v -x c++ /dev/null 2>&1 | sed -n '/search starts here/,/End of search/p'
```

## Clean up

```bash
rm -f synth tone.wav
```

## Summary

- **Declaration** (in the `.h`): "this exists". **Definition** (in one `.cpp`): "this is how it works".
- `#include` pastes text. `#pragma once` makes sure it's pasted only once.
- Compile each `.cpp` to a `.o`, then link all `.o` files. Headers are never compiled on their own.
- Changed a `.cpp`? Rebuild that one. Changed a `.h`? Rebuild everything that includes it.
- *"file not found"* for a header → compiler error → a `-I` is missing.
