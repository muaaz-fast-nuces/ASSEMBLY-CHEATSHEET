# Assembly Cheat Sheet - Stack & Procedures

## Runtime Stack Mechanics

```asm
; In 32-bit x86 (Windows/MASM), the stack is LIFO (Last-In, First-Out)
; Grows downward from higher memory addresses toward lower memory addresses
; ESP (Extended Stack Pointer) always points to the last occupied DWORD (top of stack)
; Only 16-bit (WORD) and 32-bit (DWORD) values can be pushed/popped (no 8-bit PUSH/POP)

push src 			; 1. Decrements ESP by TYPE src (4 for DWORD, 2 for WORD)
					; 2. Writes src into memory at [ESP] (in little-endian byte order)
					; src can be r/m16, r/m32, or imm32

pop dest 			; 1. Reads value from memory at [ESP] into dest
					; 2. Increments ESP by TYPE dest (4 for DWORD, 2 for WORD)
					; dest can be r/m16 or r/m32

pushfd				; pushes 32-bit EFLAGS register onto stack and decrements ESP by 4
popfd				; pops 4 bytes from stack into EFLAGS register and increments ESP by 4
pushf 				; pushes lower 16-bit FLAGS register onto stack and decrements ESP by 2
popf 				; pops 2 bytes from stack into FLAGS register and increments ESP by 2

pushad				; decrements ESP by 32 and pushes 32-bit general-purpose registers in order:
					; EAX, ECX, EDX, EBX, ESP, EBP, ESI, EDI
popad 				; pops 32 bytes from stack into 32-bit general-purpose registers in reverse order
					; (Note: saved ESP value on stack is skipped/ignored during POPAD)

pusha 				; pushes 16-bit general-purpose registers (AX, CX, DX, BX, SP, BP, SI, DI)
popa 				; pops 16-bit general-purpose registers in reverse order
```

## Procedure Call & Return Instructions

```asm
call procName		; 1. Pushes offset of next instruction (return address) onto stack (ESP = ESP - 4)
					; 2. Copies starting address of procName into EIP and jumps to it

ret					; Pops 4-byte return address from [ESP] into EIP (ESP = ESP + 4)

ret n				; 1. Pops 4-byte return address from [ESP] into EIP (ESP = ESP + 4)
					; 2. Adds n bytes to ESP (ESP = ESP + n) to clean up caller-pushed arguments
					; Used in STDCALL convention (n = number of DWORD arguments * 4)
```

## Procedure Declaration & Register Preservation

```asm
; Basic Procedure (Manual stack and register management)
myProc PROC
	; procedure body
	ret
myProc ENDP

; Automatic Register Preservation (USES)
; MASM automatically generates PUSH instructions at procedure entry
; and matching POP instructions (in reverse order) right before every RET
myProc PROC USES ebx ecx esi edi
	; modify ebx, ecx, esi, edi freely without corrupting caller's registers
	ret								; MASM automatically inserts: pop edi, pop esi, pop ecx, pop ebx
myProc ENDP

; Forward Declaration & High-Level Call (PROTO / INVOKE)
myProc PROTO, val1:DWORD, ptrArr:PTR DWORD	; Placed before main PROC
invoke myProc, 10, OFFSET arr				; Pushes args right-to-left, calls myProc, cleans stack
```

## Stack Frame Setup & Teardown Methods

### Method 1: Manual Prologue & Epilogue (Standard x86 / C Style)

```asm
myProc PROC
	push ebp						; 1. Save caller's base pointer on stack
	mov ebp, esp					; 2. Anchor EBP to current stack frame
	sub esp, 8						; 3. (Optional) Reserve 8 bytes for 2 local DWORD variables

	mov eax, [ebp + 8]				; Access 1st argument (pushed last by caller)
	mov ebx, [ebp + 12]				; Access 2nd argument (pushed first by caller)
	mov DWORD PTR [ebp - 4], 99		; Access 1st local variable

	mov esp, ebp					; 4. Deallocate local variables (restores ESP to saved EBP)
	pop ebp							; 5. Restore caller's EBP
	ret 8							; 6. Pop return address into EIP and clean 8 bytes (2 DWORD args)
myProc ENDP
```

### Method 2: `ENTER` and `LEAVE` Instructions

```asm
myProc PROC
	enter 8, 0						; Exact hardware equivalent of: push ebp / mov ebp, esp / sub esp, 8
									; 1st operand (8) = bytes reserved for local variables (0 if none)
									; 2nd operand (0) = lexical nesting level (always 0 in flat 32-bit MASM)

	mov eax, [ebp + 8]				; Access 1st argument
	mov DWORD PTR [ebp - 4], 99		; Access 1st local variable

	leave							; Exact hardware equivalent of: mov esp, ebp / pop ebp
	ret 8							; Still requires explicit byte count to clean caller arguments
myProc ENDP
```

### Method 3: MASM Automatic Frame (`PROC param:TYPE` & `LOCAL`)

```asm
; When named parameters or LOCAL directives are used, MASM generates prologue/epilogue automatically
myProc PROC USES esi, val1:DWORD, val2:DWORD
	LOCAL tempSum:DWORD, counter:BYTE	; Allocated at [ebp - 4] and [ebp - 5] (DWORD-aligned)

	mov eax, val1					; MASM translates 'val1' to [ebp + 8]
	add eax, val2					; MASM translates 'val2' to [ebp + 12]
	mov tempSum, eax				; MASM translates 'tempSum' to [ebp - 4]

	ret								; MASM automatically inserts: pop esi / leave / ret 8
myProc ENDP
```

## Stack Frame Memory Layout (`EBP` Reference Map)

```asm
; Assuming caller executes:
;   push arg2
;   push arg1
;   call myProc
; And myProc allocates 1 local DWORD and saves 1 register:

;  Offset from EBP     Stack Contents                    Notes
; ┌─────────────────┬──────────────────────────────────┬────────────────────────────────────┐
; │   [ebp + 12]    │   arg2 (pushed 1st)              │ Caller's 2nd parameter             │
; │   [ebp + 8]     │   arg1 (pushed 2nd)              │ Caller's 1st parameter             │
; │   [ebp + 4]     │   Return Address (EIP)           │ Pushed automatically by CALL       │
; ├─────────────────┼──────────────────────────────────┼────────────────────────────────────┤
; │   [ebp + 0]     │   Caller's Old EBP               │ ◄── EBP points here                │
; ├─────────────────┼──────────────────────────────────┼────────────────────────────────────┤
; │   [ebp - 4]     │   Local Variable 1               │ Reserved via SUB ESP, 4 or LOCAL   │
; │   [ebp - 8]     │   Saved Register (USES / PUSH)   │ ◄── ESP points to last pushed item │
; └─────────────────┴──────────────────────────────────┴────────────────────────────────────┘
```

