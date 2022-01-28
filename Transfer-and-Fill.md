## Transfer

To copy a block of memory from one location to another, use the Transfer Tool:

```
.T start end target
```

Where _start_, _end_, and _target_ are 16-bit hexadecimal addresses.

## Pattern Fill

To fill a block of memory with a specific byte pattern, use the following two-step process. First, set your pattern once at the beginning of the range. This can be any type of pattern, but the example will use the text editor. Second, copy that pattern to the destination using the Command Pointer (*) as the target address. Subtract the pattern length from the end address to make sure the pattern doesn't extend beyond the desired end address.

```
.A start "pattern"
.T start end-length *
```