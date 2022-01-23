## Copy

To copy a block of memory from one location to another, use the & tool:

```
&start end target
```

Where _start_, _end_, and _target_ are 16-bit hexadecimal addresses.

## Pattern Fill

To fill a block of memory with a specific byte pattern, use the following two-step process. First, set your pattern once at the beginning of the range. This can be any type of pattern, but the example will use the text editor. Second, copy that pattern to the destination using the persistent counter (*):

```
@start "pattern"
&start end *
```