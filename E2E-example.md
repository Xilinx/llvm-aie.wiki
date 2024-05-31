This is a minimal guide to executing an E2E test of `llvm-aie` on an AIE2 device (all environment specifics will be described below).

# Prereqs

1. Working AIE2 device with a driver and runtime installed (more info at https://github.com/amd/xdna-driver);
   * This doc was written against the following system configuration:
     ```
     System Configuration
       OS Name              : Linux
       Release              : 6.8.8
       Version              : #2 SMP PREEMPT_DYNAMIC Fri May  3 14:13:56 CDT 2024
       Machine              : x86_64
       CPU Cores            : 16
       Memory               : 94278 MB
       Distribution         : Ubuntu 22.04.3 LTS
       GLIBC                : 2.35
       Model                : F7BSC
       BIOS vendor          : American Megatrends International, LLC.
       BIOS version         : 1.04

     XRT
       Version              : 2.18.0
       Branch               : HEAD
       Hash                 : c678a9469f9b20fcb9a04bbedb5c51f8473faec0
       Hash Date            : 2024-05-24 18:16:53
       XOCL                 : unknown, unknown
       XCLMGMT              : unknown, unknown
     WARNING: xclmgmt version is unknown. Is xclmgmt driver loaded? Or is MSD/MPD running?
       AMDXDNA              : 2.18.0_20240524, 4ef6d95ad37a2de0aa22264c950dec8ec1bd9f52
       Firmware Version     : N/A

     Devices present
     BDF             :  Name
     ---------------------------------
     [0000:c5:00.1]  :  RyzenAI-npu1
     ```
2. Distro install of `llvm-aie` (test on commit [70703e80a6ecf8f8cf3fa724191dd1f36951dea3](https://github.com/Xilinx/llvm-aie/commit/70703e80a6ecf8f8cf3fa724191dd1f36951dea3));
   * Here is a plausible CMake configure:
     ```
     -C $LLVM_AIE_REPO_ROOT/clang/cmake/caches/Peano-AIE.cmake \
     -DCMAKE_INSTALL_PREFIX=$LLVM_AIE_REPO_ROOT/install
     ```
3. A python environment with [`xaiepy`](https://github.com/nod-ai/prototype-aie-toolchain) installed;
   * A one-liner: `pip install xaiepy==0.0.1 -f https://github.com/nod-ai/prototype-aie-toolchain/releases/expanded_assets/release`

# The Example Program

The example program is very simple and does exactly one thing: 

```cpp
#include "aiev2_locks.h"

#define ACQ_LOCK 48
#define REL_LOCK 49

extern float _anonymous0[1];

int main() {
  acquire_greater_equal(ACQ_LOCK, 1);
  _anonymous0[0] = 5 * 3.14159;
  release(REL_LOCK, 1);
  return 0;
}
```

i.e., it stores `5 * 3.14159 == 15.70795` to a global array. To go along with this brilliant program you will need the following linker script:

```
MEMORY
{
   program (RX) : ORIGIN = 0, LENGTH = 0x0020000
   data (!RX) : ORIGIN = 0x70404, LENGTH = 0xFBFC
}
ENTRY(_main_init)
SECTIONS
{
  . = 0x0;
  .text : {
     *me_basic.o(.text)
     . = 0x200;
     _ctors_start = .;
     _init_array_start = .;
     KEEP(SORT(*.init_array))
     _ctors_end = .;
     _init_array_end = .;
     _dtors_start = .;
     _dtors_end = .;
     *(.text)
  } > program
  .data : {
     *(.data*);
     *(.rodata*)
  } > data
. = 0x70000;
_sp_start_value_DM_stack = .;
. += 0x400; /* stack */
. = 0x40000;
. += 0x10000;
. = 0x50000;
. += 0x10000;
. = 0x70400;
_anonymous0 = .;
. += 0x4;
  .bss : { *(.bss) } > data
  .bss.DMb.4 : { *(.bss.DMb.4) } > data
}
PROVIDE(_main = main);
```

Writing this is beyond the scope of this intro.

# Building

Get all of your ducks in line (turn the above code into a `main.cpp`, find Peano and set `PEANO_INSTALL_DIR=...`) and then incant the following magical incantations:

```shell

me@mydesk: $PEANO_INSTALL_DIR/bin/clang -O2 -I$PEANO_INSTALL_DIR/lib/clang/18/include \
             -S --target=aie2-none-unknown-elf main.cpp -emit-llvm
me@mydesk: $PEANO_INSTALL_DIR/bin/clang -O2 --target=aie2-none-unknown-elf main.ll \
             -ccc-install-dir $PEANO_INSTALL_DIR/bin -Wl,-T $PWD/main.ld.script \ 
             -o fivepi.elf && $PEANO_INSTALL_DIR/bin/llvm-readelf -Ss fivepi.elf
```

If everything went according to plan you will see roughly the following as verification that your elf file is fully baked:

```
There are 8 section headers, starting at offset 0x1544:

Section Headers:
  [Nr] Name              Type            Address  Off    Size   ES Flg Lk Inf Al
  [ 0]                   NULL            00000000 000000 000000 00      0   0  0
  [ 1] .text             PROGBITS        00000000 001000 000260 00  AX  0   0 16
  [ 2] .text._Exit       PROGBITS        00000260 001260 000020 00  AX  0   0 16
  [ 3] .text._main_init  PROGBITS        00000280 001280 000050 00  AX  0   0 16
  [ 4] .comment          PROGBITS        00000000 0012d0 00007f 01  MS  0   0  1
  [ 5] .symtab           SYMTAB          00000000 001350 000100 10      7   3  4
  [ 6] .shstrtab         STRTAB          00000000 001450 000047 00      0   0  1
  [ 7] .strtab           STRTAB          00000000 001497 0000ad 00      0   0  1

Symbol table '.symtab' contains 16 entries:
   Num:    Value  Size Type    Bind   Vis       Ndx Name
     0: 00000000     0 NOTYPE  LOCAL  DEFAULT   UND 
     1: 00000000     0 FILE    LOCAL  DEFAULT   ABS main.cpp
     2: 00000000     0 FILE    LOCAL  DEFAULT   ABS crt1.cc
     3: 00000200    64 FUNC    GLOBAL DEFAULT     1 main
     4: 00070400     0 NOTYPE  GLOBAL DEFAULT     1 _anonymous0
     5: 00000240     0 FUNC    GLOBAL DEFAULT     1 __start
     6: 00070000     0 NOTYPE  GLOBAL DEFAULT     1 _sp_start_value_DM_stack
     7: 00000280    80 FUNC    GLOBAL DEFAULT     3 _main_init
     8: 00000260    32 FUNC    GLOBAL DEFAULT     2 _Exit
     9: 00000200     0 FUNC    GLOBAL DEFAULT     1 _main
    10: 00000200     0 NOTYPE  GLOBAL DEFAULT     1 _ctors_start
    11: 00000200     0 NOTYPE  GLOBAL DEFAULT     1 _init_array_start
    12: 00000200     0 NOTYPE  GLOBAL DEFAULT     1 _ctors_end
    13: 00000200     0 NOTYPE  GLOBAL DEFAULT     1 _init_array_end
    14: 00000200     0 NOTYPE  GLOBAL DEFAULT     1 _dtors_start
    15: 00000200     0 NOTYPE  GLOBAL DEFAULT     1 _dtors_end
```

# Running

There are two example scripts in `xaiepy` that demonstrate how to configure the Phoenix device and run the program using XRT APIs:

1. [`gen_example.py`](https://github.com/nod-ai/prototype-aie-toolchain/blob/b133dc4c27bd9c73c8757d6b48a30b88656f961e/examples/gen_example.py#L182), which generates an `.xclbin` that can be loaded/run by XRT
2. [`xrt.py`](https://github.com/nod-ai/prototype-aie-toolchain/blob/b133dc4c27bd9c73c8757d6b48a30b88656f961e/examples/xrt.py#L54), which loads and runs the aforementioned `.xclbin`.

Run both of these et voila you should see something resembling `15.70795`.

In the next episode we'll explain what all of these things actually do...