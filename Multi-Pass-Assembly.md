## Symbol Table Limits

The cartridge version of wAx stores the symbol table between $02a2 and $02ff. Each label takes three bytes, and each forward reference record takes three bytes. One additional byte is used to count the number of unresolved forward references since the last persistent counter set using the * tool. Based on this storage configuration, the symbol table limits are as follows:

* 18 user-defined labels
* 1 special label (-@)
* 12 unresolved forward reference records

## Symbol Behavior

The user-defined labels stay defined until the symbol table is clear. The special label can be cleared (for use as a forward reference) with -> as an operand. The unresolved forward reference records are de-allocated when the the reference is resolved.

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
100 *- ; CLEAR SYMBOL TABLE
105 *1800
110 @* LDA #-0L ; FIRST FORWARD REFERENCE
115 @* LDA #-0H ; SECOND
120 @* LDX -1   ; THIRD...
etc...
199 @* JMP -C   ; THIRTEENTH
200 @* -0 "RESOLVE 1ST&2ND"
201 @* -1       ; RESOLVE THIRD
etc...
299 @* -C       ; RESOLVE THIRTEENTH
300 IF PEEK(767) THEN 105
305 PRINT "DONE!"
```

At line 199, the forward reference table is exceeded, and there's no place to store the 13th reference. So wAx increments memory location $02ff (767). The program proceeds to resolve the forward references from line 200 on. However, the reference at 299 only sets the address of -C without resolving any forward references, because wAx is not aware of that reference.

That's where line 300 comes in. If location 767 is set, then we should go back for another pass. Line 105 resets the persistent counter to $1800, and sets location 767 back to 0. On this pass, when BASIC gets to line 199, the address of -C is known from the first pass, and the operand for the JMP will be set properly. When we get to line 300 again, the value of location 767 should now be 0, and the assembly can finish.

You won't need to do this check for every program. If you're concerned about the number of forward references, you can check the symbol table after assembly. If the last line of the symbol table has a > value, like this

```wax
 * 194e >02
```

then you have unresolvable references, and you should add the BASIC code to make a second assembler pass.