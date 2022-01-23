wAx adds several additional BASIC error messages, which can occur in both direct mode and during BASIC program execution.

## ?ASSEMBLY ERROR

You'll get an Assembly Error during any invalid assembly operation during the **@** command, including bad syntax, unknown instructions, out-of-range operands, etc.

```wax
Example
@1000 STA #$42
```

## ?MISMATCH ERROR

The Mismatch Error indicates that one or more of the true/false assertions failed during the **=** command. This may indicate that a unit test has failed.

```wax
Example
=C000 42
```

## ?TOO FAR ERROR

The Too Far Error indicates that the relative branch operand is out of range.

```wax
Example
@1800 BCC $4200
```

## ?CAN'T RESOLVE ERROR

The Can't Resolve Error indicates that a forward definition cannot be resolved. The instruction at the forward definition address is either an illegal or immediate mode instruction. Usually this error won't happen unless the code has been changed between the forward definition and the attempted resolution.

```wax
Example
@1800 JSR -D
@1800 INY
@1801 -D
```

## ?SYMBOL ERROR

The Symbol Error is a catch-all error for symbolic assembly issues. It can mean

1. The label is invalid. There's a missing or illegal character after the label sigil (minus sign). Valid labels are digits (0-9), letters (A-Z), the special label -@, and the special forward reference redefinition ->
1. Too many symbols have been defined. Up to 18 labels may be defined, and up to 12 unresolved forward definitions can be stored

```wax
Example
@1000 ORA -#
```