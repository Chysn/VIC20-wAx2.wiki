To see the addresses of differences and similarities for two regions of memory, use the Compare Tool:

```wax
.C start1 end1 start2
```

where _start1_, _end1_, and _start2_ are valid 16-bit hexadecimal addresses. This will compare the region of memory from start1 to end1 to the region of memory from _start2_ to (_start2 + _end1_ - _start1_).

The tool will show a list of addresses in both regions, and the number of consecutive bytes that match (green text) or differ (red text) starting at those addresses.