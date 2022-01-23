wAx has a vector to a user-defined plug-in program, which can be called with

```wax
.U [parameters]
```

_parameters_ is user-defined, based on the plug-in's requirements.

The vector to the plug-in is at memory locations $0005 and $0006. When wAx is initialized, this vector is pointed at the wAx installation routine (so entering ' will restart wAx).

## User Plug-In Menu

wAx has a selection of built-in user plug-ins. A menu may be accessed with

```
.P
```

You may choose which plug-in to use by cursoring up to the plug-in and pressing RETURN. Or, you may enter .P and first two letters of the plug-in name.