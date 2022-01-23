### Disassemble from Address

```wax
.addr ; Official 6502 instructions
,addr ; Plus Undocumented instructions
```
### Assemble at Address

```wax
@addr mne [operand]
@addr "string"
@addr:nn [nn] [nn] [nn]
@addr%bbbbbbbb
```

### Symbol Management

```wax
*addr ; Set persistent counter
*     ; Show symbol table
*-    ; Clear symbol table
```

### Memory Dump

```wax
:addr ; Hex
%addr ; Binary
```
### Register Management

```wax
;    ; Display registers
;ac [xr] [yr] [pr]
```

### Execute Subroutine

```wax
<-addr ; Left-arrow
<-     ; Continue after BRK
```
**Note** <- means the left-pointing arrow on the VIC-20's keyboard, the one in the upper left-hand corner. 

### Breakpoint Management

```wax
!addr        ; Set breakpoint, enable BRK trapping
!            ; Clear breakpoint, enable BRK trapping
Stop/Restore ; Disable BRK trapping
```

### Memory Save/Load

```wax
>start end+1 ["filename"] ; Save
<["filename"]             ; Load
```

### Copy and Pattern Fill

```wax
&start end target ; Copy
@start "pattern"  ; Pattern Fill
&start end *      ; ,,
```

### Search

```wax
/addr:nn [nn] [nn] [nn] [nn] [nn] [nn] [nn]
/addr "string" ; Up to 16 characters
/addr mne [operand]
```

### Assertion Tester

```wax
=addr nn [nn] [nn] [nn] [nn] [nn] [nn] [nn]
```

### Numeric Conversion

```wax
$hh[hh]  ; Hex to base-10
#number  ; Base-10 to Hex
```

### BASIC Stage

```wax
^start-page [end-page] [NEW]  ; Set stage address
^                             ; Show stage address
```

**Note** ^ means the up-pointing arrow on the VIC-20's keyboard.