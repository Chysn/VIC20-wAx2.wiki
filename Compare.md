To see the addresses of differences and similarities for two regions of memory, use the Compare Tool:

```wax
.C from1 to1 from2
```

where _from1_, _to1_, and _from2_ are valid 16-bit hexadecimal addresses. This will compare the region of memory from from1 to to1 against the region of memory from _from2_ to (_from2 + _to1_ - _from1_).

The tool will show a list of addresses in both regions, and the number of consecutive bytes that match (green text) or differ (red text) starting at those addresses.