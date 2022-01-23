## Symbol Table Limits

The cartridge version of wAx stores the symbol table between $02a2 and $02ff. Each label takes three bytes, and each forward reference record takes three bytes. One additional byte is used to count the number of unresolved forward references since the last Command Pointer set using the * tool. Based on this storage configuration, the symbol table limits are as follows:

* 18 user-defined labels
* 1 special label (@.)
* 12 unresolved forward reference records

## Symbol Behavior

The user-defined labels stay defined until the symbol table is clear. The special label can be cleared (for use as a forward reference) with @. as an operand. The unresolved forward reference records are de-allocated when the the reference is resolved.

## Handling Forward Reference Overflow

### Direct Mode

It's possible that, during the course of assembly, the forward reference table exceeds the allowed unresolved references. If this happens during direct mode assembly, wAx will throw a ?SYMBOL ERROR. This will alert you that you should examine the symbol table and either

* Resolve one or more forward references
* Clear the symbol table
* Use the special label by changing your operand to ->
* Use a literal address

### Multi-Pass Assembly with BASIC

When the forward reference table is exceeded in the course of a BASIC program, wAx does not throw an error. This is because a BASIC program can check for this condition and do a second pass, resulting in successful assembly.

Such a BASIC program would look like this:

```wax
100 .@- ; CLEAR SYMBOL TABLE
105 UR% = 0
110 .* 1800
115 FOR I = 1 TO 25
120 .A * LDA @F
125 NEXT I
135 .A @F BRK
130 IF UR% THEN 105
135 PRINT "DONE!"
```

After 12 iterations of the FOR/NEXT loop, the forward reference table is exceeded, and there's no place to store the 13th-25th references. So wAx increments the BASIC variable UR% (unresolved reference count). Line 130 checks for unresolved references and, if there are any, goes back for a second pass. On the second pass, the value of the label @F is now known, and the assembly may finish.

You won't need to do this check for every program. If you're concerned about the number of forward references, you can check the symbol table after assembly. If the last line of the symbol table has a > value, like this

```wax
.@
 * 194e >02
```

then you have unresolvable references, and you should add the BASIC code to make a second assembler pass.