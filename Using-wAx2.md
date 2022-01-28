With most native VIC-20 machine language monitors, you're either running the monitor or you aren't. wAx, on the other hand, is a system of tools bound together by a common interface that runs as a BASIC extension. It integrates seamlessly into the VIC-20's native environment, provided a great deal of flexibility.

If you've used wAx before, there are some important changes in wAx2. If you've used other native VIC-20 assemblers, much will be familiar. So whether you're a new wAx user, or upgrading to wAx2, the following tutorial will get you up to speed.

## Invoking wAx Tools

All wAx tools start with a period (.). The tool's command comes after the period (actually, after any number of periods). In most cases, parameters follow the command, depending on what the tool does. Once you've started wAx, try the following:

```wax
.?
```

This is the Help Tool. It displays a list of all wAx tools. Each of these can be invoked by entering a period, the command, and usually one or more parameters. Let's invoke a simple tool:

```wax
.R
```

This shows the register display, and the cursor is now flashing after a period, the wAx prompt. Most tools will finish by showing some kind of prompt. This prompt is there for convenience. It doesn't mean that you're "in" wAx. You never left the VIC-20's BASIC environment. Now enter this:

```wax
.D EABF
```

You might recognize this bit of code as part of the VIC-20's interrupt handler. You'll notice that, in addition to the wAx prompt, the cursor is flashing over the D command. D with only a starting address will display 16 lines of code and then pause. Now press RETURN. You'll see _the next_ 16 lines of code. Press D again, and hold down the SHIFT key once the code starts rolling. The disassembly will continue until you release SHIFT. You may also disassemble a range of code:

```wax
.D 0073 008A
```

How do you get out of wAx? Well, you were never "in" wAx to begin with, remember. But you can dismiss the wAx prompt in several ways:

* Press X and then RETURN (the Exit Tool)
* Press DEL until the wAx prompt is gone
* Press the CRSR Down key to go the next line
* Press STOP/RESTORE
* etc.

## Assembly

This is what you're here for, right? Try entering this:

```wax
.A 1800 LDA #$2A
```

Once you press RETURN, wAx displays a new kind of prompt. It automatically generates the next A command and populates the next memory address, 1802. Continue entering code:

```wax
.A 1802 LDY #$10
.A 1804 JSR $FFD2
.A 1807 DEY
.A 1808 BNE $1804
.A 180A RTS
.A 180B {press RETURN}
```

At the .A 180B prompt, just press RETURN. You'll go back to the normal wAx prompt. Now execute this program with the Go Tool:

```wax
.G 1800
****************
```

After returning from the program, wAx shows the register display, and a new wAx prompt.

## BASIC Assembly

All wAx commands can be used in BASIC programs. Dismiss the wAx prompt (with X or DEL), and enter the following BASIC program:

```wax
NEW
10 S = 6400
20 .A 'S   INC $900F
30 .A * @@ LDA $A2
40 .A *    BNE @@
50 .A *    JMP 'S
60 .D 'S *
```wax

Now SAVE this program to disk, SD card, or tape, and then RUN it. This program demonstrates a little of wAx's assembly features:

* On line 10, you're setting the BASIC variable S, which is to be the start address of the machine language code
* On line 20, 'S tells wAx to insert the value of S as the assembly address
* On line 30, 