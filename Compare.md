To see the addresses of differences and similarities for two regions of memory, use the Compare Tool:

```wax
.C from-1 to-1 from-2
```

where _from-1_, _to-1_, and _from-2_ are valid 16-bit hexadecimal addresses. This will compare the region of memory from _from-1_ to _to-1_ against the region of memory from _from-2_ to (_from-2_ + _to-1_ - _from-1_).

The tool will show a list of addresses in both regions, and the number of consecutive bytes that match (green text) or differ (red text) starting at those addresses.