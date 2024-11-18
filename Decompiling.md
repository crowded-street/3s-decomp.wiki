This article will guide you through the process of decompiling an assembly file into C code.

# Setup

0. Be sure to follow the [build guide](https://github.com/apstygo/sfiii-decomp/wiki/Building) first.
1. Run `make split` to generate the assembly files.
2. Download [decomp-toolkit](https://github.com/encounter/decomp-toolkit) and run `dtk dwarf dump THIRD_U.BIN`. The output of this command contains a lot of useful info, such as function signatures, argument registers, memory addresses and local variables.
3. (Optional) Use `tools/dump_lines.py` to extract line information. This may come in handy if you can't figure something out. For instructions on how to use the tool check the docstring inside the script.

# Choosing a file to decompile

- Right now the project is not set up to allow decompiling single functions (due to the limitations of the MetroWerks toolchain). Because of that smaller files are generally much easier to decompile in one go than bigger ones.
- There is no need to decompile PS2 SDK and GCC files.

# Decompiling a file using `decomp.me`

1. Choose an asm file to decompile.
2. Create a corresponding C file. If needed, create a corresponding header file too.
3. Functions/variables from the file may have already been declared in `include/unknown.h`. If so, move these symbols into the dedicated header and adjust includes in files consuming these symbols accordingly.
4. Create a scratch on `decomp.me`.
    - Use preset `Street Fighter III: 3rd Strike (Anniversary Collection)`.
    - Copy the function into the `Target assembly` field.
    - Run `python3 tools/m2ctx.py <path to C file>` and copy the contents of `ctx.c` into the `Context` field.
5. If there are unrecognised symbols at the top of the decompiled code you'll have to declare them. After declaring all symbols update context, press "Decompile" and copy the code from the right pane to the left pane.
    - If a symbol is a part of the file you are decompiling and is not referenced in other files, forward declare it in the `.c` file.
    - If a symbol is a part of the file you are decompiling and is referenced in other files, declare it in the `.h` file.
    - If a symbol is not a part of the file you are decompiling, declare it in `include/unknown.h`. Be mindful of formatting and order of declarations. Declarations are ordered according to their VRAM offset.
6. Edit the code until you get a 100% match.
7. Repeat steps 4-7 for every function in the file.
8. Copy decompiled functions into the `.c` file.
9. Adjust `splat` config.
    - Change segment type for the file from `asm` to `c`.
    - If the file defines global variables, add `.rodata`, `.data`, `.sdata`, `.bss`, `.sbss` segments as needed.
10. Run `make clean && make split && make build -j` to check if everything matches. If you see ✅, you are done. Great work!

# How to fix mismatches after decompiling a file

TODO

# Decompiling rodata and strings

TODO

# Decompiling functions with jumptables

TODO
