# 01 — What does "building" mean?

**Goals:** know the steps between your `.cpp` files and a program you can run, and know which step produces which kind of error.

## Text in, machine code out

Your CPU can't read C++. It only runs **machine code**: numbers that stand for very simple instructions ("add these two values", "jump there"). Someone has to translate your C++ text into that. This is called **building**.

| | Python | C++ |
|---|---|---|
| Translated… | while the program runs (by the interpreter) | **once, before** it runs (by the compiler) |
| You run… | `python synth.py` | `./synth` (a finished program) |
| Speed | slower | as fast as the hardware allows |

For audio this matters: a plugin has to fill a buffer of e.g. 512 samples within a few milliseconds, every time, or you hear clicks. That's why JUCE (and almost all audio software) is written in C++.

## The pipeline

```
  main.cpp     oscillator.cpp      ← your source files (text)
     │               │
     ▼               ▼
 ┌────────┐     ┌────────┐
 │ prepro-│     │ prepro-│   1. Preprocessor: handles #include, #define …
 │ cessor │     │ cessor │      (pastes header files in, text → text)
 └───┬────┘     └───┬────┘
     ▼               ▼
 ┌────────┐     ┌────────┐
 │compiler│     │compiler│   2. Compiler: C++ → machine code
 └───┬────┘     └───┬────┘      ONE .cpp file at a time
     ▼               ▼
   main.o      oscillator.o    ← object files (machine code, with "holes")
     │               │
     └──────┬────────┘   + libraries (e.g. JUCE, the C++ standard library)
            ▼
       ┌─────────┐
       │ linker  │           3. Linker: glues all pieces together,
       └────┬────┘              fills the "holes"
            ▼
          synth               ← executable (or a plugin: .vst3, .component)
```

1. **Preprocessor:** works on plain text. `#include "oscillator.h"` literally means *"paste the contents of `oscillator.h` here"*.
2. **Compiler:** translates **one** `.cpp` file into an **object file** (`.o`). It knows nothing about your other `.cpp` files. If `main.cpp` calls a function from `oscillator.cpp`, the compiler just leaves a note: *"call `Oscillator::next` here, address unknown"*. This is the "hole".
3. **Linker:** takes all object files and libraries, finds where each function really lives, fills in the holes, and writes the final program.

> In everyday language "compiling" often means the whole process. Strictly, compiling is only step 2. In this course we keep them apart, because the errors are different.

## An analogy: the orchestra

- Every musician practises **their own part** at home → each `.cpp` is **compiled** on its own.
- A part may say *"enter after the oboe solo"*. At home you can't check that there *is* an oboe solo, you just trust it.
- At the first **rehearsal** (the **linker**) everything comes together. If nobody plays the oboe solo, or two people play it, the problem shows up *now*, not at home.

## Two kinds of errors

| | Compiler error | Linker error |
|---|---|---|
| When | while translating one `.cpp` | at the very end, when gluing |
| Typical causes | typo, wrong type, missing `;`, header not found | function declared but never defined, file missing from the build, defined twice |
| Looks like | `main.cpp:12:5: error: …` (file **and line**!) | **macOS:** `Undefined symbols for architecture arm64:` / `duplicate symbol` <br> **Linux:** `undefined reference to …` / `multiple definition of …` |
| Fix it | at that line | in *how you build*: which files, which libraries |

Linker errors usually have **no line number**. That's what makes them confusing at first, and it's exactly what you'll see in JUCE when something is wrong in `CMakeLists.txt`.

**Rule of thumb:** look for `ld:` or `linker command failed` in the message → it's a linker problem, not a typo in your code.

## Try it: is your compiler there?

```bash
clang++ --version
```

> **macOS:** If you get a popup or `command not found`, install Apple's command line tools (you probably have them from Homebrew already):
> ```bash
> xcode-select --install
> ```
> Fun fact: on macOS, `g++` is just another name for `clang++`. Try `g++ --version`.

> **Linux:** Install clang with your package manager, e.g. `sudo apt install clang` (Debian/Ubuntu) or `sudo pacman -S clang` (Arch). `g++` (GCC) works just as well for this course. Error messages look slightly different.

Now build the smallest possible program:

```bash
mkdir -p ~/build-course/01-hello && cd ~/build-course/01-hello

cat > hello.cpp << 'EOF'
#include <iostream>

int main()
{
    std::cout << "Hello from a compiled program!\n";
    return 0;
}
EOF

clang++ hello.cpp -o hello   # all three steps at once
ls -l                        # a new file "hello" appeared
./hello                      # run it
file hello                   # what is it? (machine code for your CPU)
```

`hello.cpp` is text you can read. `hello` is machine code, try `cat hello` (garbage on screen; `reset` if your terminal gets weird).

## Where does this happen in JUCE?

When you press **Build** in Xcode or CLion, or run `cmake --build`, exactly these steps run, for every `.cpp` in your plugin and in the JUCE modules. You'll see this yourself in [06](../session-2-cmake/06-cmake-basics.md) with `--verbose`.

## Summary

- **Preprocessor** → pastes headers in. **Compiler** → one `.cpp` → one `.o`. **Linker** → all `.o` + libraries → program.
- Error with file and line → compiler. Error with `ld`, "undefined symbol", "duplicate symbol" → linker.
