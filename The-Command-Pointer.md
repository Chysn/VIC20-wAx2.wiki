wAx keeps track of the address _after_ the last operation for assembly, lists, almost everything. This address, called the Command Pointer, can be inserted into your code with the asterisk (*). This is especially useful when using BASIC programs for assembly. So instead of writing this:

```wax
10 .A 1800 LDA #"J"
20 .A 1802 JSR $FFD2
30 .A 1805 BRK
```
you can write this:

```wax
10 .A 1800 LDA #"J"
20 .A *    JSR $FFD2
30 .A *    BRK
```

This allows you to easily relocate the code by changing its address on the first line.

The * is called the "Command Pointer." You may set the address of the Command Pointer by using the * tool:

```wax
 5 *1800
10 .A * LDA #"J"
20 .A * JSR $FFD2
30 .A * BRK
```

An * is replaced with the Command Pointer address in wAx commands, except for within the * tool itself, and within quoted strings. If, for some reason, you use it as an operand, remember to use $:

```wax
.A 1800 JSR $CB1E
.A 1803 JMP $*
```

## The CP Variable

When the Command Pointer is changed _during execution of a BASIC program_, wAx sets the CP variable. For example

```wax
10 .M 1000 1200
20 PRINT "END:",CP-1
```

Note that CP is set to the _next_ address that would have been used, so CP-1 will be the _last_ address that wAx used.
