# Citrus

This is a chess engine that I made for my Honors Capstone Project.
It is compatible with most GUIs that support UCI.

## Status

Citrus is on hiatus while I finish my capstone report.

Here are some planned additions for the future, in no particular order:
- [x] Iterative deepening and transposition table
- [x] Quiescence search
- [ ] Mate search
- [ ] Magic bitboards
- [ ] Time managing
- [ ] Opening book
- [ ] Improved UCI Support

## Usage

Downloadable releases of Citrus can be found here: https://github.com/SpiralSunset/Citrus/releases

Citrus does not come with a GUI. You will need to use an additional program to do this.
I personally recommend Cute Chess, since it is what I use for development.

### System Specific Installation

#### Windows

Download and extract Citrus-v*-windows_x86_64.zip.

#### Linux

Download and extract Citrus-v*-linux-x86_64.zip.
This is compiled with musl, so it should work for most distributions.

#### MacOS

Check what kind of CPU you have.
If it is made by Apple, you should download and extract Citrus-v*-macos-arm64.zip.
If it is made by Intel, you should download and extract Citrus-v*-macos-x86_64.zip.

This program is not signed, so it will likely be blocked from running.
You can bypass this by selecting "run anyway" in your system settings after the initial launch.

### Build Instructions

Alternatively, you can build Citrus from the source code.
Download the source code and run the following from the project root directory:

```bash
cmake -S . -B build
cmake --build build
```

This will require installing cmake.
If you are doing this on a system other than Linux, you will likely need to install a C compiler as well.

## Documentation

Citrus uses Doxygen to generate documentation.
You can find the current documentation here: https://spiralsunset.github.io/Citrus/

To build the html documentation from the source code, run this:

```bash
cmake --build build --target docs
```
