# Assembly Cheat Sheet 

#### Assembly - Intel (x86 / MASM / Irvine32)


## Arithmetic Operations 

```asm
; dest and src must be same size
; no memory to memory arithmetic
inc dest 			; increase dest by 1
dec dest 			; decrease dest by 1 
add dest, src		; add src to dest and store in dest
adc dest, src 		; dest = dest + src + CF
sub dest, src		; subtract src from dest and store in dest
sbb dest, src 		; subtract both the src operand and CF from dest => dest = dest - src - CF
neg dest 			; negate dest by finding 2's complement of dest

; for mul, imul, div, and idiv no immediate values are permitted 
mul src 			; unsigned multiplication 
					; multiplies 8, 16, or 32-bit operand by AL, AX, or EAX and stores it in AX, DX:AX, EDX:EAX 
					; Carry and Overflow flags are set if upper half of the product is non-zero
imul src 			; signed multiplication
					; preserves the sign of the product by sign-extending it
					; multiplies 8, 16, or 32-bit operand by AL, AX, or EAX and stores it in AX, DX:AX, EDX:EAX 
					; Carry and Overflow flags are set if upper half is not a sign extension of the lower half
div src  			; unsigned division 
					; divides AX, DX:AX, or EDX:EAX by 8, 16, or 32-bit operand
					; stores quotient in AL, AX, or EAX and remainder in AH, DX, or EDX
idiv src 			; signed division
					; signed integers must be sign-extended before division takes place
					; divides AX, DX:AX, or EDX:EAX by 8, 16, or 32-bit operand
					; stores quotient in AL, AX, or EAX and remainder in AH, DX, or EDX
cbw 				; (convert byte to word) sign-extends AL into AH
cwd 				; (convert word to doubleword) sign-extends AX into DX
cdq 				; (convert doubleword to quadword) sign-extends EAX into EDX
```

## Data Transfer

```asm
; No memory to memory
; Destination cannot be EIP or IP
; No immediate value to segment registers
mov dest, src		; copies src value into dest ; src and dest must be same size
movzx dest, src 	; copies src value into dest with zero extension ; dest size > src size ; fills upper bits with 0's 
movsx dest, src 	; copies src value into dest with sign extension ; dest size > src size ; fills upper bits with sign bit 
xchg dest, src 		; exchanges the values of dest and src ; at least one operand must be reg ; same size ; no immediates
lea dest, mem		; Load Effective Address: computes memory address of mem and stores offset in dest
					; useful for pointer math without dereferencing (e.g., lea eax, arr[esi*4])
cmovz dest, src		; Conditional Move if Zero (ZF = 1) ; avoids branch mispredictions (also cmovnz, cmovg, cmovl, etc.)
setc dest			; Set Byte if Carry: sets 8-bit r/m8 dest = 1 if CF = 1, else 0 (also setz, setnz, setg, setl, etc.)
```

## MASM Data Directives & Operators

```asm
; Data Types
BYTE / SBYTE		; 8-bit unsigned / signed integer (1 byte)
WORD / SWORD		; 16-bit unsigned / signed integer (2 bytes)
DWORD / SDWORD		; 32-bit unsigned / signed integer (4 bytes)
DUP					; repeats storage allocation (e.g., arr DWORD 10 DUP(0) -> 10 zeros; DUP(?) -> uninitialized)

; Addressing & Size Operators
OFFSET var			; returns 32-bit memory address (offset) of var from start of data segment
TYPE var			; returns size in bytes of a single element (BYTE=1, WORD=2, DWORD=4)
LENGTHOF arr		; returns number of elements in array arr
SIZEOF arr			; returns total bytes occupied by arr (LENGTHOF arr * TYPE arr)
PTR					; overrides operand size (e.g., mov BYTE PTR [esi], 5 or movzx eax, WORD PTR [esi])
```

## Code Jumping & Procedures

```asm
jmp label 			; unconditional jump to label

; loops
loop label			; decrements ECX and jumps to label until ECX reaches 0 ; does not affect any flags
loope label 		; loop if ECX > 0 and ZF = 1 ; loop if equal ; same as loopz
loopz label 		; loop if ECX > 0 and ZF = 1 ; loop if zero ; same as loope
loopne label 		; loop if ECX > 0 and ZF = 0 ; loop if not equal ; same as loopnz
loopnz label 		; loop if ECX > 0 and ZF = 0 ; loop if not zero ; same as loopne 

; repeat prefixes (used with string primitives)
rep instruction 	; repeats the instruction and decrements ECX by 1 until ECX = 0
repe instruction	; repeat while ECX > 0 and ZF = 1
repz instruction	; same as repe => repeat until ECX = 0 OR ZF = 0
repne instruction	; repeat while ECX > 0 and ZF = 0
repnz instruction	; same as repne => repeat until ECX = 0 OR ZF = 1

; procedures & calling conventions
call proc			; calls proc by:
					; a. Pushing offset of the next instruction (return address) onto the stack
					; b. Copying the address of the procedure into EIP
ret					; exits current proc and returns to caller by popping top of stack into EIP
ret n				; pops return address into EIP, then adds n bytes to ESP (cleans up caller-pushed args; STDCALL)
PROC USES reg1 reg2	; automatically pushes listed registers at proc entry and pops them before RET
LOCAL var:TYPE		; allocates local stack variables inside a PROC (accessed via negative EBP offsets, e.g., [ebp-4])
PROTO / INVOKE		; declares procedure signature and passes arguments cleanly (e.g., invoke myProc, arg1, arg2)
```

## Stack Operations

```asm
push src 			; decrements ESP by TYPE src (2 or 4) and writes src to stack[ESP] ; src can be r/m16, r/m32, or imm32
pop dest 			; reads value at stack[ESP] into dest and increments ESP by TYPE dest ; dest can be r/m16 or r/m32
pushfd				; pushes the 32-bit EFLAGS register onto the stack and decrements ESP by 4
popfd				; pops 4 bytes from the stack into EFLAGS register and increments ESP by 4
pushf 				; pushes the lower 16-bit FLAGS register onto the stack and decrements ESP by 2
popf 				; pops 2 bytes from the stack into FLAGS register and increments ESP by 2

pushad				; decrements ESP by 32 and pushes 32-bit general-purpose registers in order:
					; EAX, ECX, EDX, EBX, ESP, EBP, ESI, EDI
popad 				; pops 32 bytes from stack into 32-bit general-purpose registers in reverse order
pusha 				; pushes 16-bit general-purpose registers (AX, CX, DX, BX, SP, BP, SI, DI)
popa 				; pops 16-bit general-purpose registers in reverse order

enter bytes, level 	; creates stack frame for a called procedure:
					; pushes EBP, sets EBP = ESP, and reserves 'bytes' for local variables
leave 				; terminates stack frame for a procedure (equivalent to: mov esp, ebp followed by pop ebp)
```

## Flags Control

```asm
stc 				; set carry flag (CF = 1)
clc					; clear carry flag (CF = 0)
std 				; set direction flag (DF = 1 -> string ops decrement ESI/EDI)
cld					; clear direction flag (DF = 0 -> string ops increment ESI/EDI)
```

## Boolean & Bit Manipulation Instructions

```asm
and dest, src 		; performs bitwise AND between each pair of bits in dest and src 
or dest, src 		; performs bitwise OR between each pair of bits in dest and src 
xor dest, src 		; performs bitwise XOR between each pair of bits in dest and src 
not dest 	 		; performs bitwise NOT on dest (1's complement) ; does not affect any flags

```

## Comparison Instructions

```asm
test dest, src 		; performs bitwise AND between dest and src without modifying dest ; updates ZF, SF, PF (clears CF, OF)
					; ZF = 1 if (dest AND src) == 0 (no matching 1 bits), else ZF = 0
cmp dest, src 		; performs (dest - src) without modifying dest and updates flags:
					; if dest == src => ZF = 1
					; if dest < src  => unsigned: CF = 1      | signed: SF != OF
					; if dest > src  => unsigned: ZF=0, CF=0  | signed: SF == OF
```

## Conditional Jumps

```asm
; Jcond label -> jump to label if condition is true

; jumps based on flags
jz label 			; jump if zero (ZF = 1)
jnz label 			; jump if not zero (ZF = 0)
jc label 			; jump if carry (CF = 1)
jnc label 			; jump if not carry (CF = 0)
jo label 			; jump if overflow (OF = 1)
jno label 			; jump if not overflow (OF = 0)
js label 			; jump if sign / negative (SF = 1)
jns label 			; jump if not sign / non-negative (SF = 0)
jp label 			; jump if parity even (PF = 1)
jnp label 			; jump if parity odd (PF = 0)
je label 			; jump if equal (ZF = 1)
jne label 			; jump if not equal (ZF = 0)
jcxz label 			; jump if CX = 0 
jecxz label 		; jump if ECX = 0

; jumps based on unsigned comparisons
ja label 			; jump if above (CF = 0 and ZF = 0)
jae label 			; jump if above or equal (CF = 0)
jna label 			; jump if not above (same as jbe)
jnae label 			; jump if not above or equal (same as jb)

jb label 			; jump if below (CF = 1)
jbe label 			; jump if below or equal (CF = 1 or ZF = 1)
jnb label 			; jump if not below (same as jae)
jnbe label 			; jump if not below or equal (same as ja)

; jumps based on signed comparisons
jg label 			; jump if greater (ZF = 0 and SF = OF)
jng label 			; jump if not greater (same as jle)
jge label 			; jump if greater or equal (SF = OF ; same as jnl)
jnge label 			; jump if not greater or equal (same as jl)

jl label 			; jump if less (SF != OF)
jnl label 			; jump if not less (same as jge)
jle label			; jump if less or equal (ZF = 1 or SF != OF)
jnle label 			; jump if not less or equal (same as jg)
```

## Shifting

```asm
; shl/shr/sal/sar dest, count
; dest can be register or memory ; count can only be imm8 or register CL

shl dest, count 		; Shift Logical Left: shifts dest left by count ; fills lowest bits with 0's ; last bit shifted out -> CF
						; shifting left by n multiplies unsigned operand by 2^n
shr dest, count 		; Shift Logical Right: shifts dest right by count ; fills highest bits with 0's ; last bit shifted out -> CF
						; shifting right by n divides unsigned operand by 2^n
sal dest, count 		; Shift Arithmetic Left: identical to SHL
sar dest, count 		; Shift Arithmetic Right: shifts dest right by count ; fills highest bits with sign bit (sign-extending)
						; divides signed operand by 2^n while preserving sign
shld dest, src, count 	; Shift Left Double: shifts dest left by count ; fills rightmost bits of dest with leftmost bits of src
shrd dest, src, count 	; Shift Right Double: shifts dest right by count ; fills leftmost bits of dest with rightmost bits of src
```

## Rotating

```asm
; rol/ror/rcl/rcr dest, count
; dest can be register or memory ; count can only be imm8 or register CL

rol dest, count		; Rotate Left: rotates bits left by count ; MSB is copied into both CF and LSB
ror dest, count		; Rotate Right: rotates bits right by count ; LSB is copied into both CF and MSB
rcl dest, count		; Rotate Carry Left: rotates bits left through CF (9/17/33-bit rotation)
					; old CF -> LSB, old MSB -> CF
rcr dest, count 	; Rotate Carry Right: rotates bits right through CF (9/17/33-bit rotation)
					; old CF -> MSB, old LSB -> CF
```

## String Primitive Instructions

```asm
; ESI and EDI are automatically incremented or decremented based on the Direction Flag (DF):
; DF = 0 (CLD) : increments ESI and EDI => forward
; DF = 1 (STD) : decrements ESI and EDI => backward
```

- ### Data Transfer

  ```asm
  movsb				; copies byte from [ESI] to [EDI] 		; updates ESI/EDI by 1
  movsw				; copies word from [ESI] to [EDI] 		; updates ESI/EDI by 2
  movsd				; copies dword from [ESI] to [EDI] 		; updates ESI/EDI by 4
  ```

- ### Comparisons

  ```asm
  ; compares memory at [ESI] with memory at [EDI]
  cmpsb				; compares bytes			; updates ESI/EDI by 1
  cmpsw				; compares words 			; updates ESI/EDI by 2
  cmpsd				; compares double-words 	; updates ESI/EDI by 4

  ; compares AL/AX/EAX against value in memory addressed by [EDI]
  scasb				; compares AL with [EDI] 	; updates EDI by 1
  scasw				; compares AX with [EDI] 	; updates EDI by 2
  scasd				; compares EAX with [EDI]  	; updates EDI by 4
  ```

- ### Storing

  ```asm
  ; stores register value into memory at [EDI]
  stosb				; stores AL in [EDI] 		; updates EDI by 1
  stosw				; stores AX in [EDI] 		; updates EDI by 2
  stosd				; stores EAX in [EDI]		; updates EDI by 4
  ```

- ### Loading

  ```asm
  ; loads memory value from [ESI] into register
  lodsb				; loads byte from [ESI] into AL 		; updates ESI by 1
  lodsw				; loads word from [ESI] into AX			; updates ESI by 2
  lodsd				; loads double-word from [ESI] into EAX ; updates ESI by 4
  ```

## Irvine32 I/O & Utility Procedures

- ### Input (Read)

  ```asm
  call ReadChar		; reads a single character from keyboard into AL (does not echo)
  call ReadString 	; reads string into buffer at EDX (max chars + 1 in ECX) ; returns char count in EAX
  call ReadDec		; reads 32-bit unsigned decimal integer into EAX
  call ReadInt		; reads 32-bit signed decimal integer into EAX
  call ReadHex		; reads 32-bit hexadecimal integer into EAX 
  ```

- ### Output (Write)

  ```asm
  call WriteChar 		; writes single character stored in AL to console
  call WriteString	; writes null-terminated string whose offset is stored in EDX
  call WriteDec		; writes 32-bit unsigned decimal integer stored in EAX
  call WriteInt		; writes 32-bit signed decimal integer stored in EAX
  call WriteHex		; writes 32-bit hex integer stored in EAX
  call WriteHexB		; writes hex value of EAX using byte size in EBX (EBX=1 for 2 digits, 2 for 4 digits)
  call WriteBin		; writes EAX to console as 32-bit binary
  call WriteBinB		; writes binary value of EAX using byte size in EBX (EBX=1 for 8-bit, 2 for 16-bit, 4 for 32-bit)
  call Crlf			; prints newline (CR/LF) to console
  call DumpMem		; displays memory block in hex starting at ESI, count in ECX, item size in EBX
  call DumpRegs		; displays all 32-bit registers (EAX..EDI, EIP, EFL) and status flags
  ```

- ### Random Utility

  ```asm
  call Randomize		; seeds random number generator using system clock (call once at start of main)
  call RandomRange	; generates random unsigned integer in [0, EAX - 1] and stores in EAX
  call Random32		; generates 32-bit random unsigned integer in EAX
  ```
