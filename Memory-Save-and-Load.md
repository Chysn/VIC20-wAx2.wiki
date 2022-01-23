## Memory Save

https://youtu.be/kdqou8TXDs0

To save a range of memory to disk, tape, or SD, use:

```wax
>start end+1 ["filename"]
```

where _start_ and _end_ are valid 16-bit hexadecimal addresses, and _filename_ is a quoted string of up to 12 characters in length. The _filename_ may be omitted if you are saving to tape.

The addresses are starting and ending addresses of a memory range. wAx will save the specified memory range to the last-used storage device number. Note that the end address should be the location _after_ the last location you want to save.

**Note**: Memory Save will clear your breakpoint before saving.

## Memory Load

To load from disk, tape, or SD to memory, use:

```wax
<["filename"]
```

Where _filename_ is a quoted string of up to 19 characters in length. The _filename_ may be omitted if you are loading from tape. In this case, the next program on tape will be loaded.

The specified program will be loaded into memory using the program's two-byte header. If you loaded from disk, the start and end addresses of the program will be displayed.

**Note**: Memory Load will clear your breakpoint before starting.

## Selecting the Device

When wAx is started, it defaults to device #8. You can change the device number by either initiating a BASIC LOAD command followed by pressing Stop, or by setting the device address in memory:

```wax
@00BA:01
```