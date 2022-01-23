wAx has a vector to a user-defined plug-in program, which can be called with

```wax
.U [parameters]
```

_parameters_ is user-defined, based on the plug-in's requirements.

The vector to the plug-in is at memory locations $0005 and $0006. When wAx is initialized, this vector is pointed at either the Memory Configuration plug-in (for wAxpander), or the Plug-In Manager (see below).

## User Plug-In Manager

wAx has a selection of built-in user plug-ins. A menu may be accessed with

```wax
.P
```

You may choose which plug-in to use by cursoring up to the plug-in and pressing RETURN.

You may install other plug-ins by providing the plug-in's address:

```wax
.P [addr]
```

Where _addr_ is a 16-bit hexadecimal address.