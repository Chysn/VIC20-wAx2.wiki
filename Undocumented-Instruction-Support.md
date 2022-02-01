To view disassembly with 6502 "illegal" instructions, use the Extended Disassembler Tool:

```wax
.E [from] [to]
```

where _from_ and _to_ are 16-bit hexadecimal addresses. Other than the display of undocumented instructions, the Extended Disassember Tool behaves exactly like the [Disassembler Tool](https://github.com/Chysn/VIC20-wax2/wiki/6502-Disassembler).

See Appendix C: [Supported "Illegal" Instructions](https://github.com/Chysn/VIC20-wAx2/wiki/Supported-%22Illegal%22-Instructions)

These instructions may be entered into the assembler alongside the official 6502 instructions, with no special syntax:

```wax
.A 1800 LDY #$42
.A 1802 STY $FA
.A 1804 LAX $FA
.A 1806 BRK
.A 1807
SYS 6144

BRK
--A--X--Y--P--S--PC--
.;42 42 42 30 F4 1808
```

[See here for information about these instructions](http://hitmen.c02.at/files/docs/c64/NoMoreSecrets-NMOS6510UnintendedOpcodes-20162412.pdf) (PDF)
