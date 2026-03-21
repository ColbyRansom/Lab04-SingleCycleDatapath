I encountered a few issues in this lab. I did not know how to split the registers up until I found the splitter tool. I also had several test input and splitters not connect to the wires I had placed them on and had to debug them not recieving any input as a result. 

Converted MIPS code:

Instruction 1: and $t0, $t1, $t2

-opcode = 000000
-rs = $t1 = 9
-rt = $t2 = 10
-rd = $t0 = 8
-funct = 100100 = 0x24

binary: 000000 01001 01010 01000 00000 100100
hex: 012A4024

Instruction 2: addi $t3, $t4, 123

-opcode = 001000 = 0x08
-rs = $t4 = 12
-rt = $t3 = 11
-imm = 123 = 0x007B

hex: 218B007B

Instruction 3: lw $t5, 135($t1)

-opcode = 100011 = 0x23
-rs = $t1 = 9
-rt = $t5 = 13
-imm = 135 = 0x0087

hex: 8D2D0087

Instruction 4: sw $t3, 136($t1)

opcode = 101011 = 0x2B
rs = $t1 = 9
rt = $t3 = 11
imm = 136 = 0x0088

hex: AD2B0088

Instruction 5: beq $t3, $zero, -10

opcode = 000100 = 0x04
rs = $t3 = 11
rt = $zero = 0
imm = -10 → 0xFFF6

hex: 1160FFF6

The AND instruction computes a bitwise AND between registers $t1 and $t2 and stores the result in $t0.
The ADDI instruction adds an immediate value (123) to register $t4 and stores the result in $t3.
The LW instruction loads a word from memory at address $t1 + 135 into $t5.
The SW instruction stores the value of $t3 into memory at address $t1 + 136.
The BEQ instruction compares $t3 with zero and branches backward if they are equal.

Trace:

-- Instruction 1: lw $v0 31($zero)

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0
$a0 = 0
$a1 = 0
$a2 = 0
$a3 = 0

RAM:
31  = 0x00000056
132 = 0x00000000

-- Instruction 2: add $v1 $v0 $v0

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0xAC
$a0 = 0
$a1 = 0
$a2 = 0
$a3 = 0

RAM:
31  = 0x00000056
132 = 0x00000000

-- Instruction 3: sw $v1 132($zero)

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0xAC
$a0 = 0
$a1 = 0
$a2 = 0
$a3 = 0

RAM:
31  = 0x00000056
132 = 0x000000AC

-- Instruction 4: sub $a0 $v1 $v0

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0xAC
$a0 = 0x56
$a1 = 0
$a2 = 0
$a3 = 0

RAM:
31  = 0x00000056
132 = 0x000000AC

-- Instruction 5: addi $a1 $v1 12

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0xAC
$a0 = 0x56
$a1 = 0xB8
$a2 = 0
$a3 = 0

RAM:
31  = 0x00000056
132 = 0x000000AC

-- Instruction 6: and $a2 $a1 $v1

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0xAC
$a0 = 0x56
$a1 = 0xB8
$a2 = 0xA8
$a3 = 0

RAM:
31  = 0x00000056
132 = 0x000000AC

-- Instruction 7: or $a3 $a2 $v0

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0xAC
$a0 = 0x56
$a1 = 0xB8
$a2 = 0xA8
$a3 = 0xFE

RAM:
31  = 0x00000056
132 = 0x000000AC

-- Instruction 8: nor $t0 $a2 $v0

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0xAC
$a0 = 0x56
$a1 = 0xB8
$a2 = 0xA8
$a3 = 0xFE

RAM:
31  = 0x00000056
132 = 0x000000AC

-- Instruction 9: slt $a2 $a1 $a0

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0xAC
$a0 = 0x56
$a1 = 0xB8
$a2 = 0x00
$a3 = 0xFE

RAM:
31  = 0x00000056
132 = 0x000000AC

-- Instruction 10: beq $a2 $zero -16

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0xAC
$a0 = 0x56
$a1 = 0xB8
$a2 = 0x00
$a3 = 0xFE

RAM:
31  = 0x00000056
132 = 0x000000AC

-- Instruction 11: lw $t0 132($zero)

Register File:
$zero = 0
$v0 = 0x56
$v1 = 0xAC
$a0 = 0x56
$a1 = 0xB8
$a2 = 0x00
$a3 = 0xFE

RAM:
31  = 0x00000056
132 = 0x000000AC