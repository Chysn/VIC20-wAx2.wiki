wAx is a "somewhat symbolic assembler." Addresses can be represented as single-character labels prefixed with the minus sign. _A label name may be a digit (0-9) or letter (A-Z). There is also one special label -@, [which is discussed here](https://github.com/Chysn/wAx/wiki/Labels#special-label--)_.

```wax
10 @1800 LDA #"J"
20 @*    LDY #22
30 @* -P JSR $FFD2
40 @*    DEY
50 @*    BNE -P
60 @*    RTS
```

Labels can be used before they are assigned to an address (called a "forward reference"), like this:

```wax
100 @*    LDA $912D
110 @*    AND #%01000000
120 @*    BEQ -2
130 @*    JMP $EABF
140 @* -2 LDY $FA
150 @;    etc...
```

### High and Low Bytes

For instructions that require one-byte operands (immediate, zeropage, and X/Y indirect instructions), you may specify the high or low byte of a symbol's value by placing L or H immediately after its label (with no space):

```wax
10 @900F -C ; SCREEN AND BORDER COLOR
100 *A000
105 @*     SEI
110 @*     LDA #-IL  ; LOW BYTE OF IRQ HANDLER ADDRESS
115 @*     STA $0314
120 @*     LDA #-IH  ; HIGH BYTE OF IRQ HANDLER ADDRESS
125 @*     STA $0315
130 @*     CLI
140 @*     RTS
145 @* -I
150 @*     INC -C
155 @*     JMP $EABF
```

_A label may be placed alone on a line, or with an instruction (or data) immediately after it on the same line._

### Redefinition

wAx allows symbol redefinition without restriction. If a symbol is defined when its label is used as an operand, the operand will always be the symbol's value _at the time the label is used_. Since developers may lose track of multiple definitions, redefinition is discouraged. If you need a useful convention for local loops, see the special label -@, described in the next section.

### Special Label -@

You may use -@ for anything you can use labels for; but it is designed to be a local looping label. -@ can be re-defined and re-used throughout your program as needed, to take the pressure off of symbol table entries:

```wax
5 @FFD2 -O ; DEFINE LABEL FOR CHROUT
10 *1800
15 @*    LDY #11
20 @* -@ LDA -D,Y
25 @*    JSR -O
30 @*    DEY
35 @*    BNE -@
40 @*    RTS
50 @* -D "HELLO WORLD"
```
Unlike other labels, the special label's definition can be cleared during assembly by using the -> label. This allows -@ to be used as a forward reference multiple times:

```wax
@*    BCC -> ; BRANCH TO THE NEXT -@
@*    BRK
@* -@ BEQ -> ; BRANCH TO THE NEXT -@
@*    BRK
@* -@ ORA $FB
@;    etc...
```