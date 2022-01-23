https://youtu.be/ej9Uhqg6QYg

To test memory-based assertions, use

```wax
=addr nn [nn] [nn] [nn] [nn] [nn] [nn] [nn]
```

where _addr_ is a valid 16-bit address, followed by between 1 and 8 test bytes.

If any of the bytes does not match the byte at the corresponding address, the = command will return a ?MISMATCH ERROR.

The Assertion Tester can be used to generate unit tests in BASIC programs.