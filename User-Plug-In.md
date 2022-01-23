wAx has a vector to a user-defined plug-in program, which can be called with

```wax
'[parameters]
```

_parameters_ is user-defined, based on the plug-in's requirements.

The vector to the plug-in is at memory locations $0005 and $0006. When wAx is initialized, this vector is pointed at the wAx installation routine (so entering ' will restart wAx).