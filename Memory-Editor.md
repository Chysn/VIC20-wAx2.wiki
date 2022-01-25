wAx offers three kinds of memory editors in addition to the Assembler: A hex editor that can update up to four values per line, a text editor that can update up to sixteen characters per line, and a binary editor that can update one binary byte.

## Hex Editor

To edit memory locations as hexadecimal values, use

```wax
.A addr :nn [nn] [nn] [nn]
```

Where _addr_ is a valid 16-bit hexadecimal address, and each _nn_ is a valid 8-bit hexadecimal number. You may enter up to four values on each line in direct mode, and up to eight values in a BASIC program.

wAx will update the memory at the specified address. If the values were updated in direct mode, wAx will provide a prompt for the next address after the value list. You may enter additional values, or press RETURN. At each prompt, you may choose Hex Editor or Text Editor.

## Text Editor

To edit memory locations as a string, use

```wax
.A addr "string"
```

Where _addr_ is a valid 16-bit hexadecimal address, and _string_ is a PETSCII string up to sixteen characters in length, between double quotes.

wAx will update the memory at the specified address. If the string was updated in direct mode, wAx will provide a prompt for the next address after the end of the string. You may enter additional values, or press RETURN. At each prompt, you may choose Hex Editor or Text Editor.

### About Quotation Marks

If you want to use quotation marks within text, you may do so. A quotation mark ends a string only when nothing follows the quotation mark. So, you may do something like this:

```wax
. A 1800 "I SAID, "HEY!""
```

The closing quotation mark is, in fact, optional. However, you may wish to use a closing quotation mark for aesthetic reasons, or if your text ends in a quotation mark (as above), or to preserve trailing spaces:

```wax
.A 1800 "HI SCORE:    "
```

### Using Screen Codes

wAx will convert PETSCII values to screen code values if you put a slash (/) before the opening quotation mark:

```wax
.A 1800 /"SCREEN CODES"
```

_Note that the M and I tools display PETSCII characters and not screen codes, so you may not see the expected text when using screen codes._

## Binary Editor

To edit a memory location as a binary number, use

```wax
.A addr %bbbbbbbb
```

Where _addr_ is a valid 16-bit hexadecimal address, and each _b_ is a bit value 0 or 1.