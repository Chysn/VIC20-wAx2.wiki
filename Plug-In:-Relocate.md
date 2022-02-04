The Relocate plug-in updates addresses within a specified range to values appropriate for another range.

```wax
Installation
.P "RE"

Usage:
.U source_start source_end dest_from [dest_to [offset_override]]
```

where _source_start_, _source_end_, _dest_from_, and _dest_to_ are 16-bit hexadecimal addresses. _offset_override_ is a 16-bit hexadecimal value.

Starting at _dest_from_, find 3-byte instructions whose operands are between _source_start_ and _source_end_, and offset them by the difference between _dest_from_ and _source_start_.

Usually, this tool will be used after a transfer operation. For example, to relocate $16 bytes of code from $1800 to $1400, use these two commands:

```wax
.T 1800 1816 1400
.U 1800 1816 1400
```

You can optionally provide a "destination to" address, which can constrict or expand the range of the code being modified. If you do this, you can also optionally provide an "offset override" value, which will be used in place of the _dest_start_ minus _source_from_ default.