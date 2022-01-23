wAx offers three kinds of memory editors: A hex editor that can update up to four values per line, a text editor that can update up to sixteen characters per line, and a binary editor that can update one binary byte.

## Hex Editor

https://youtu.be/DzlqB6zdi0c

To edit memory locations as hexadecimal values, use

```wax
@addr :nn [nn] [nn] [nn]
```

Where _addr_ is a valid 16-bit hexadecimal address, and each _nn_ is a valid 8-bit hexadecimal number. You may enter up to four values on each line in direct mode, and up to eight values in a BASIC program.

wAx will update the memory at the specified address. If the values were updated in direct mode, wAx will provide a prompt for the next address after the value list. You may enter additional values, or press RETURN. At each prompt, you may choose Hex Editor or Text Editor.

## Text Editor

https://youtu.be/dipC7AuE9HY

To edit memory locations as a string, use

```wax
@addr "string"
```

Where _addr_ is a valid 16-bit hexadecimal address, and _string_ is a PETSCII string up to sixteen characters in length, between double quotes.

wAx will update the memory at the specified address. If the string was updated in direct mode, wAx will provide a prompt for the next address after the end of the string. You may enter additional values, or press RETURN. At each prompt, you may choose Hex Editor or Text Editor.

## Binary Editor

To edit a memory location as a binary number, use

```wax
@addr %bbbbbbbb
```

Where _addr_ is a valid 16-bit hexadecimal address, and each _b_ is a bit value 0 or 1.