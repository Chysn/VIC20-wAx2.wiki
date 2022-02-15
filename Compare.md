To see the addresses of differences and similarities for two regions of memory, use the Compare Tool:

```wax
.C from-r1 to-r1 from-r2
```

where _from-r1_, _to-r1_, and _from-r2_ are valid 16-bit hexadecimal addresses. This will compare the region of memory from _from-r1_ to _to-r1_ against the region of memory from _from-r2_ to (_from-r2_ + _to-r1_ - _from-r1_).

The tool will show a list of addresses in both regions, and the number of consecutive bytes that match (marked as "=" with green text) or differ (marked as "!" with red text) starting at those addresses.