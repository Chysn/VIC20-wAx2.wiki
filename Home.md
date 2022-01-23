**Video Manual**: https://www.youtube.com/playlist?list=PLC5d4vp670Nu-dw8KbIhtJjpz7Y0RTM89

## Table of Contents

* [About wAx](https://github.com/Chysn/wAx/wiki/About-wAx)
* [6502 Disassembler](https://github.com/Chysn/wAx/wiki/6502-Disassembler)
* [6502 Assembler](https://github.com/Chysn/wAx/wiki/6502-Assembler)
    * [Comments](https://github.com/Chysn/wAx/wiki/6502-Assembler#comments)
    * [Immediate Mode Operands](https://github.com/Chysn/wAx/wiki/6502-Assembler#immediate-mode-operands)
    * [Accumulator Mode Operand](https://github.com/Chysn/wAx/wiki/6502-Assembler#accumulator-mode-operand)
    * [Entering Data](https://github.com/Chysn/wAx/wiki/6502-Assembler#entering-data)
    * [The Persistent Counter](https://github.com/Chysn/wAx/wiki/6502-Assembler#the-persistent-counter)
* Advanced Assembler Topics
    * [Labels](https://github.com/Chysn/wAx/wiki/Labels)
    * [Symbol Table Manager](https://github.com/Chysn/wAx/wiki/Symbol-Table-Manager)
    * [Multi-Pass Assembly](https://github.com/Chysn/wAx/wiki/Multi-Pass-Assembly)
    * [Undocumented Instruction Support](https://github.com/Chysn/wAx/wiki/Undocumented-Instruction-Support)
* [Memory Dump](https://github.com/Chysn/wAx/wiki/Memory-Dump)
* [Memory Editor](https://github.com/Chysn/wAx/wiki/Memory-Editor)
* [Register Editor](https://github.com/Chysn/wAx/wiki/Register-Editor)
* [Subroutine Execution](https://github.com/Chysn/wAx/wiki/Subroutine-Execution)
* [Breakpoint Manager](https://github.com/Chysn/wAx/wiki/Breakpoint-Manager)
* [Memory Save and Load](https://github.com/Chysn/wAx/wiki/Memory-Save-and-Load)
* [Copy](https://github.com/Chysn/wAx/wiki/Copy-and-Fill)
    * [Pattern Fill](https://github.com/Chysn/wAx/wiki/Copy-and-Fill#pattern-fill)
* [Search](https://github.com/Chysn/wAx/wiki/Search)
    * [Hex Search](https://github.com/Chysn/wAx/wiki/Search#hex-search)
    * [Text Search](https://github.com/Chysn/wAx/wiki/Search#text-search)
    * [Code Search](https://github.com/Chysn/wAx/wiki/Search#code-search)
* [Assertion Tester](https://github.com/Chysn/wAx/wiki/Assertion-Tester)
* [Numeric Conversion](https://github.com/Chysn/wAx/wiki/Numeric-Conversion)
* [Change BASIC Stage](https://github.com/Chysn/wAx/wiki/Change-BASIC-Stage)
* [User Tool](https://github.com/Chysn/wAx/wiki/User-Plug-In)

## Appendices

* [Appendix A: wAx Error Messages](https://github.com/Chysn/wAx/wiki/wAx-Error-Messages)
* [Appendix B: wAx Memory Usage](https://github.com/Chysn/wAx/wiki/wAx-Memory-Usage)
* [Appendix C: Quick Reference](https://github.com/Chysn/wAx/wiki/Quick-Reference)

# Assembling wAx

The wAx source code targets the xa cross assembler (https://www.floodgap.com/retrotech/xa/). Various degrees of modifications may need to be performed to target other assemblers, especially with respect to label redefinition syntax (-loop), data pseudo-ops (.byte, etc), and sometimes (more annoyingly) case for text data.

To assemble wAx, use the following command (Linux and macOS):

```wAx
xa -o wax4k.bin ~/wAx/src/wax4k.asm
```

Then, to add a location header for loading on a VIC-20, use the following command (Linux and macOS):

```wAx
printf "\x00\x60" | cat - wax4k.bin > wax4k
```

Then, transfer the file to your favorite VIC-20 storage medium and LOAD "WAX4K",device,1

# Starting wAx

## From Cartridge

With your VIC-20 turned off, plug the wAx cartridge in, then power up your VIC. Start wAx with

**SYS 6*4096**

## From Disk or SD Card

Load wAx with

**LOAD "WAX4K",8,1**

When it is loaded, start wAx with

**SYS 6*4096**

_wAx is friendly to your BASIC programs. When you start wAx, it will fix the BASIC pointers that are usually corrupted with LOAD,8,1. You may feel free to load wAx with a BASIC program in memory, but you will need to start wAx after the load operation to fix BASIC pointers._
