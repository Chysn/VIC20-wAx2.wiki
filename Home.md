_This is the wiki for wAx2. For the original wAx's wiki, please see https://github.com/Chysn/VIC20-wAx/wiki_

## Table of Contents

* [About wAx](https://github.com/Chysn/VIC20-wax2/wiki/About-wAx)
* [About wAxpander](https://github.com/Chysn/VIC20-wAx2/wiki/About-wAxpander)
* [wAx2 Tutorial](https://github.com/Chysn/VIC20-wAx2/wiki/wAx2-Tutorial)
* [6502 Disassembler](https://github.com/Chysn/VIC20-wax2/wiki/6502-Disassembler)
* [6502 Assembler](https://github.com/Chysn/VIC20-wax2/wiki/6502-Assembler)
    * [Comments](https://github.com/Chysn/VIC20-wax2/wiki/6502-Assembler#comments)
    * [Immediate Mode Operands](https://github.com/Chysn/VIC20-wax2/wiki/6502-Assembler#immediate-mode-operands)
    * [Accumulator Mode Operand](https://github.com/Chysn/VIC20-wax2/wiki/6502-Assembler#accumulator-mode-operand)
    * [Arithmetic](https://github.com/Chysn/VIC20-wax2/wiki/6502-Assembler#arithmetic)
    * [Entering Data](https://github.com/Chysn/VIC20-wax2/wiki/6502-Assembler#entering-data)
    * [Advanced Assembler Topics](https://github.com/Chysn/VIC20-wAx2/wiki/6502-Assembler#advanced-assembler-topics)
        * [Symbols](https://github.com/Chysn/VIC20-wax2/wiki/Symbols)
        * [Symbol Table Manager](https://github.com/Chysn/VIC20-wax2/wiki/Symbol-Table-Manager)
        * [Multi-Pass Assembly](https://github.com/Chysn/VIC20-wax2/wiki/Multi-Pass-Assembly)
        * [Undocumented Instruction Support](https://github.com/Chysn/VIC20-wax2/wiki/Undocumented-Instruction-Support)
* [The Command Pointer](https://github.com/Chysn/VIC20-wAx2/wiki/The-Command-Pointer)
* [BASIC Variable Interpolation](https://github.com/Chysn/VIC20-wAx2/wiki/BASIC-Variable-Interpolation)
* [Memory Display](https://github.com/Chysn/VIC20-wax2/wiki/Memory-Display)
* [Memory Editor](https://github.com/Chysn/VIC20-wax2/wiki/Memory-Editor)
* [Register Editor](https://github.com/Chysn/VIC20-wax2/wiki/Register-Editor)
* [Go](https://github.com/Chysn/VIC20-wax2/wiki/Go)
* [Breakpoint Manager](https://github.com/Chysn/VIC20-wax2/wiki/Breakpoint-Manager)
* [Disk/Tape/SD Storage](https://github.com/Chysn/VIC20-wAx2/wiki/Disk-Tape-SD-Storage)
* [Transfer and Fill](https://github.com/Chysn/VIC20-wax2/wiki/Transfer-and-Fill)
    * [Transfer](https://github.com/Chysn/VIC20-wax2/wiki/Transfer-and-Fill#transfer)
    * [Pattern Fill](https://github.com/Chysn/VIC20-wax2/wiki/Transfer-and-Fill#pattern-fill)
* [Search](https://github.com/Chysn/VIC20-wax2/wiki/Search)
    * [Hex Search](https://github.com/Chysn/VIC20-wax2/wiki/Search#hex-search)
    * [Text Search](https://github.com/Chysn/VIC20-wax2/wiki/Search#text-search)
    * [Code Search](https://github.com/Chysn/VIC20-wax2/wiki/Search#code-search)
* [Compare](https://github.com/Chysn/VIC20-wAx2/wiki/Compare)
* [Assertion Tester](https://github.com/Chysn/VIC20-wax2/wiki/Assertion-Tester)
* [Numeric Conversion](https://github.com/Chysn/VIC20-wax2/wiki/Numeric-Conversion)
* [User Tool](https://github.com/Chysn/VIC20-wax2/wiki/User-Plug-In)
* [Change BASIC Stage](https://github.com/Chysn/VIC20-wax2/wiki/Change-BASIC-Stage)

## Appendices

* [Appendix A: wAx Error Messages](https://github.com/Chysn/VIC20-wax2/wiki/wAx-Error-Messages)
* [Appendix B: wAx Memory Usage](https://github.com/Chysn/VIC20-wax2/wiki/wAx-Memory-Usage)
* [Appendix C: Supported "Illegal" Instructions](https://github.com/Chysn/VIC20-wAx2/wiki/Supported-%22Illegal%22-Instructions)
* [Appendex D: API Routine Reference](https://github.com/Chysn/VIC20-wAx2/wiki/API-Routine-Reference)
* [Appendix E: Quick Reference](https://github.com/Chysn/VIC20-wax2/wiki/Quick-Reference)

## Assembling wAx

The wAx source code targets the xa cross assembler (https://www.floodgap.com/retrotech/xa/). Various degrees of modifications may need to be performed to target other assemblers, especially with respect to label redefinition syntax (-loop), data pseudo-ops (.byte, etc), and sometimes (more annoyingly) case for text data.

To assemble wAx, use the following command (Linux and macOS):

```wAx
xa -o wax2.bin ~/wAx2/src/wax.asm
```

Then, to add a location header for loading on a VIC-20, use the following command (Linux and macOS):

```wAx
printf "\x00\xa0" | cat - wax2.bin > wax.prg
```

Then, transfer the file to your favorite VIC-20 storage medium and LOAD "WAX",device,1

## Starting wAx

### From Cartridge

With your VIC-20 turned off, plug the wAx cartridge in, then power up your VIC. Start wAx with

**SYS 40960**

### From Disk or SD Card

Load wAx with

**LOAD "WAX.PRG",8,1**

When it is loaded, start wAx with

**SYS 40960**

_wAx is friendly to your BASIC programs. When you start wAx, it will fix the BASIC pointers that are usually corrupted with LOAD,8,1. You may feel free to load wAx with a BASIC program in memory, but you will need to start wAx after the load operation to fix BASIC pointers._
