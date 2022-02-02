In addition to the wAx user plug-ins included with the system, wAx has a documented API so that programmers can develop their own plug-ins and use them as they would use native wAx tools.

There are two types of plug-in, "Normal" and "List." A Normal-type plug-in does something and then exits. An example of a Normal-type native tool is the Transfer tool. It performs and operation, and then ends. The Assemble tool is also a Normal-type tool. It performs its task, generates a prompt, and ends. Normal-type tools have quite a bit of diversity in their parameters, even though they _usually_ start with a working address.

Examples of List-type native tools include the Disassemble tool and the Memory Display tool. List-type tools always take the same parameters ([from] [to]), and behave in a consistent manner (they start at the Command Pointer when no addresses are provided, they respond to the STOP key, they continue listing with SHIFT engaged, etc.).

When you start designing your plug-in, you'll want to consider which of the two types is most appropriate for the task you wish your plug-in to perform.

## Plug-In Structure

The basic outline of a wAx user plug-in is this:

```wax
@A JMP @S
   : NORMAL | LIST     ; Bit 7 set is List, otherwise Normal
   "TEMPLATE"          ; Usually a one-line reminder of parameters, but can be up to 255 characters
   : 00                ; The template string is $00-terminated
@S ; The plug-in does something
   RTS | JMP NextList  ; Normal-type plug-ins RTS, which will generate a wAx prompt
                       ; List-type plug-ins jump to the list item endpoint to handle the next item
```

The rest of this chapter will deal with "The plug-in does something," but first note that plug-ins are installed with the Plug-In Manager tool, using the address of the plug-in:

```wax
.P [addr] ; The addr above
```

The plug-in is invoked with .U, followed by any parameters it expects. The user may view the template text in two ways:

```wax
.U?
.P
```

If you use the P command by itself, you'll see the current plug-in's address, the plug-in type, and the template. U? only shows the template.

## Getting Parameters

When a plug-in is invoked, the wAx API makes an input buffer available. Since nearly all monitor tools require at least a starting 16-bit address, wAx processes the address automatically and places it in the working address. 