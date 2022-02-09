## Disassembler

```wax
.D [from] [to] ; Official 6502 instructions
.E [from] [to] ; Plus "illegal" instructions
```
## Assembler/Memory Editor

```wax
.A addr mne [operand] [;comment]
.A addr "string"
.A addr :nn [nn] [nn] [nn]
.A addr %bbbbbbbb
```

## Symbol Management

```wax
.* addr      ; Set Command Pointer
.@           ; Show symbol table
.@-          ; Clear symbol table
.@name value ; Set symbol value (8- or 16-bit)
```

## Memory Display

```wax
.M [from] [to] ; Hex
.% [from] [to] ; Binary
.I [from] [to] ; Text
```
## Register Management

```wax
.R    ; Display registers
;ac [xr] [yr] [pr]
```

## Go

```wax
.G addr ; Left-arrow
.G      ; Continue after BRK
```

## Breakpoint Management

```wax
.B addr        ; Set breakpoint, enable wAx BRK trapping
.B-            ; Clear breakpoint, enable wAx BRK trapping
.B             ; Show breakpoint
STOP/RESTORE   ; Disable wAx BRK trapping
```

## Disk/Tape/SD Storage

```wax
.S from to+1 ["filename"]   ; Save
.L ["filename"]             ; Load
.F                          ; Show all files
.F ["partial filename"]     ; Show selected files
.A:00BA device              ; Set device number (as hex)
```

## Transfer and Pattern Fill

```wax
.T from to target    ; Copy
.A from "pattern"    ; Pattern Fill
.T from to *         ; ,,
```

## Compare
```
.C from-r1 to-r1 from-r2
```

## Search

```wax
.H addr:nn [nn] [nn] [nn] [nn] [nn] [nn] [nn]
.H addr "string" ; Up to 16 characters
.H addr mne [operand]
```

## Assertion Tester

```wax
.= addr nn [nn] [nn] [nn] [nn] [nn] [nn] [nn]
```

## Numeric Conversion

```wax
.$ hh[hh]  ; Hex to base-10
.# number  ; Base-10 to Hex
```

## BASIC Stage

```wax
.↑ start-page [end-page] [NEW]  ; Set stage address
.↑                              ; Show stage address range (in pages)
```

## User Plug-Ins
```wax
.U [varies]     ; Invoke Plug-in
.U?             ; Show parameter template
.P              ; Show plug-in Menu and Info
.P "name"       ; Install built-in plug-in
.P addr         ; Install plug-in by address
```
