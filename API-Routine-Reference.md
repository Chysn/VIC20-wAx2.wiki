_**Note:** wAx is located in Block 5 ($A000) for the wAxpander cartridge, but may alternately be located in Block 3 ($6000). For Block 3 versions of wAx, the call addresses start at $6000 instead of $A000._

* **Addr2CP** _Address to Command Pointer_ $A027
* **CharGet** _Read Character from Input to A_ $A006
* **CharOut** _Add Character in A to Output_ $A009
* **DirectMode** _Set Z If Direct Mode_ $A030
* **Disasm** _Disassemble at Address to Output_ $A036
* **HexGet** _Read Hex Byte from Input to A_ $A003
* **HexOut** _Add Hex Byte in A to Output_ $A00C
* **IncAddr** _Address Value to A, Increment Address_ $A00F
* **IncCP** _Increment Command Pointer_ $A012
* **Install** _Start wAx_ $A000
* **Lookup** _Lookup 6502 Instruction_ $A015
* **NextList** _List-Type Endpoint_ $A02D
* **PrintBuff** _Flush Output Buffer to Screen_ $A018
* **PrintStr** _Print String at A,Y_ $A02A
* **ResetIn** _Reset Input Buffer Index_ $A01B
* **ResetOut** _Reset Output Buffer Index_ $A01E
* **ShowAddr** _Add Address to Output_ $A021
* **ShowCP** _Add Command Pointer to Output_ $A024
* **SizeOf** _Return Size of 6502 Opcode A in X_ $A033
