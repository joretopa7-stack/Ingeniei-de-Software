![Logotipo de Assembly](https://upload.wikimedia.org/wikipedia/commons/3/3b/Assembly_language_logo.svg)

# Guía completa de Assembly (x86-64)

**Arquitectura objetivo:** x86-64 (AMD64)  
**Sintaxis:** NASM (Intel syntax) / GAS (AT&T syntax)  
**Sistemas objetivo:** Linux (ELF), Windows (PE/COFF), macOS (Mach-O)  
**Fecha de referencia:** 18 de noviembre de 2026  
**Nivel:** progresivo, desde fundamentos hasta programación de sistemas  
**Propósito:** material de estudio y consulta técnica para entender, escribir y depurar código Assembly x86-64 moderno.

> Assembly no es un solo lenguaje: cada arquitectura (x86, ARM, RISC-V, MIPS) tiene su propio. Esta guía cubre **x86-64** (AMD64), la arquitectura dominante en servidores, desktops y laptops. La sintaxis **NASM (Intel)** es la usada en ejemplos principales; se incluye GAS (AT&T) para referencia. La imagen enlazada es un logo genérico de Assembly; su visualización depende del visor Markdown.

## Índice

1. [Fundamentos y arquitectura x86-64](#1-fundamentos-y-arquitectura-x86-64)
2. [Herramientas: ensambladores, enlazadores, depuradores](#2-herramientas-ensambladores-enlazadores-depuradores)
3. [Registros y modelo de memoria](#3-registros-y-modelo-de-memoria)
4. [Instrucciones fundamentales](#4-instrucciones-fundamentales)
5. [Modos de direccionamiento](#5-modos-de-direccionamiento)
6. [Convenciones de llamada (Calling Conventions)](#6-convenciones-de-llamada-calling-conventions)
7. [Pila y frames de pila](#7-pila-y-frames-de-pila)
8. [Control de flujo: saltos, bucles, condicionales](#8-control-de-flujo-saltos-bucles-condicionales)
9. [Funciones: prólogo, epílogo, retorno](#9-funciones-prólogo-epílogo-retorno)
10. [Syscalls: Linux, Windows, macOS](#10-syscalls-linux-windows-macos)
11. [Datos: secciones, directivas, alineación](#11-datos-secciones-directivas-alineación)
12. [FPU/SSE/AVX: punto flotante y SIMD](#12-fpusseavx-punto-flotante-y-simd)
12. [Macros y metaprogramación](#13-macros-y-metaprogramación)
13. [Depuración: GDB, LLDB, objdump, strace](#13-depuración-gdb-lldb-objdump-strace)
14. [Optimización: pipelining, cache, branch prediction](#14-optimización-pipelining-cache-branch-prediction)
15. [Seguridad: mitigaciones, shellcode, ROP](#15-seguridad-mitigaciones-shellcode-rop)
16. [Interoperabilidad: C/C++, Rust, Go](#16-interoperabilidad-cc-rust-go)
17. [Ejemplos prácticos explicados paso a paso](#17-ejemplos-prácticos-explicados-paso-a-paso)
18. [Mini proyectos](#18-mini-proyectos)
19. [Referencias oficiales y recursos](#19-referencias-oficiales-y-recursos)

---

## 1. Fundamentos y arquitectura x86-64

### 1.1 Qué es Assembly

Assembly es un **lenguaje de bajo nivel** con correspondencia 1:1 (aproximada) con instrucciones de máquina. Cada arquitectura tiene su propio Assembly. No es portable: código x86-64 no corre en ARM.

| Nivel | Descripción |
|-------|-------------|
| **Machine code** | Binario (0s y 1s) que ejecuta la CPU |
| **Assembly** | Mnemonics legibles (`mov`, `add`, `jmp`) → 1:1 con machine code |
| **High-level (C, Rust, etc.)** | Abstracciones, compilador genera Assembly |

### 1.2 Arquitectura x86-64 (AMD64)

| Característica | Detalle |
|----------------|---------|
| **Registros de propósito general** | 16 (RAX, RBX, RCX, RDX, RSI, RDI, RBP, RSP, R8-R15) |
| **Registros de 64 bits** | Prefijo `R` (RAX), 32 bits `E` (EAX), 16 bits sin prefijo (AX), 8 bits `L/H` (AL/AH) |
| **Puntero de instrucción** | RIP (Instruction Pointer) |
| **Flags** | RFLAGS (CF, PF, AF, ZF, SF, OF, DF, IF, etc.) |
| **Modos** | Real (16-bit), Protected (32-bit), Long (64-bit), Compatibility |
| **Extensiones** | SSE (128-bit), AVX (256-bit), AVX-512 (512-bit), AES-NI, SHA-NI |
| **Endianness** | Little-endian |

### 1.3 Diferencias clave x86 (32-bit) vs x86-64

| Aspecto | x86 (32-bit) | x86-64 (64-bit) |
|---------|--------------|-----------------|
| **Registros GP** | 8 (EAX, EBX, ECX, EDX, ESI, EDI, EBP, ESP) | 16 (RAX-R15) |
| **Punteros** | 32-bit (4 bytes) | 64-bit (8 bytes) |
| **Direccionamiento** | 32-bit (4 GB) | 48-bit canónico (256 TB) |
| **Calling convention** | cdecl/stdcall (stack) | System V AMD64 / Microsoft x64 (registros) |
| **RIP-relative** | No | Sí (por defecto) |
| **SSE** | Opcional | Garantizado (SSE2 mínimo) |

---

## 2. Herramientas: ensambladores, enlazadores, depuradores

### 2.1 Ensambladores

| Ensamblador | Sintaxis | Plataformas | Uso |
|-------------|----------|-------------|-----|
| **NASM** | Intel | Linux, macOS, Windows, BSD | General purpose, popular |
| **GAS (GNU Assembler)** | AT&T (default) / Intel (`.intel_syntax`) | Linux, macOS, Windows (GCC) | GCC toolchain, kernel |
| **MASM (Microsoft)** | Intel | Windows | Visual Studio, drivers |
| **FASM** | Intel | Linux, Windows, DOS | Ligero, auto-compilable |
| **YASM** | Intel (NASM-compatible) | Multi | Multimedia, x264 |

**NASM (recomendado para aprender):**
```bash
# Linux
sudo apt install nasm
# macOS
brew install nasm
# Windows: descargar de nasm.us

# Compilar
nasm -f elf64 programa.asm -o programa.o
```

**GAS (AT&T syntax default):**
```bash
# Parte de binutils (ya instalado con GCC)
# Compilar
gcc -c programa.s -o programa.o
# O directamente
as programa.s -o programa.o

# Sintaxis Intel en GAS
.intel_syntax noprefix
# ... código ...
.att_syntax prefix
```

### 2.2 Enlazadores

| Enlazador | Uso |
|-----------|-----|
| **ld (GNU ld)** | Tradicional, scripts de enlace complejos |
| **lld (LLVM)** | Rápido, compatible con ld, usado por Clang |
| **link.exe (MSVC)** | Windows native |
| **ld64 (macOS)** | Apple's linker |

```bash
# Enlazar (Linux ELF)
ld programa.o -o programa
# O con gcc (incluye libc, crt)
gcc programa.o -o programa

# Enlazar estático
ld -static programa.o -o programa
gcc -static programa.o -o programa
```

### 2.3 Depuradores

| Depurador | Plataforma | Características |
|-----------|------------|-----------------|
| **GDB** | Linux, macOS, Windows (WSL) | Potente, scripting Python, TUI |
| **LLDB** | macOS, Linux, Windows | LLVM, buena integración IDE |
| **WinDbg** | Windows | Kernel/user mode, extensiones |
| **x64dbg** | Windows | GUI, open source |
| **Radare2 / Cutter** | Multi | RE framework |

```bash
# GDB básico
gdb ./programa
(gdb) break _start
(gdb) run
(gdb) layout asm      # TUI mode
(gdb) info registers
(gdb) x/16x $rsp      # Examinar memoria
(gdb) stepi / nexti   # Paso a paso instrucciones

# LLDB
lldb ./programa
(lldb) breakpoint set -n _start
(lldb) run
(lldb) register read
(lldb) memory read --format x --count 16 $rsp
```

### 2.4 Herramientas auxiliares

```bash
# objdump - desensamblar
objdump -d programa           # Desensamblar todo
objdump -d -M intel programa  # Sintaxis Intel
objdump -h programa           # Secciones
objdump -t programa           # Tabla de símbolos

# readelf - info ELF
readelf -h programa           # Header
readelf -S programa           # Secciones
readelf -s programa           # Símbolos

# nm - símbolos
nm programa

# strace - syscalls
strace ./programa

# ltrace - llamadas a librería
ltrace ./programa

# perf - profiling
perf record ./programa
perf report
```

---

## 3. Registros y modelo de memoria

### 3.1 Registros de propósito general (64-bit)

| 64-bit | 32-bit | 16-bit | 8-bit low | 8-bit high | Uso convencional |
|--------|--------|--------|-----------|------------|------------------|
| **RAX** | EAX | AX | AL | AH | Return value, accumulator |
| **RBX** | EBX | BX | BL | BH | Callee-saved, base pointer |
| **RCX** | ECX | CX | CL | CH | 4th arg (SysV), loop counter |
| **RDX** | EDX | DX | DL | DH | 3rd arg (SysV), I/O |
| **RSI** | ESI | SI | SIL | - | 2nd arg (SysV), source index |
| **RDI** | EDI | DI | DIL | - | 1st arg (SysV), dest index |
| **RBP** | EBP | BP | BPL | - | Frame pointer (callee-saved) |
| **RSP** | ESP | SP | SPL | - | Stack pointer |
| **R8** | R8D | R8W | R8B | - | 5th arg (SysV), caller-saved |
| **R9** | R9D | R9W | R9B | - | 6th arg (SysV), caller-saved |
| **R10** | R10D | R10W | R10B | - | Caller-saved, syscall return |
| **R11** | R11D | R11W | R11B | - | Caller-saved, syscall return |
| **R12** | R12D | R12W | R12B | - | Callee-saved |
| **R13** | R13D | R13W | R13B | - | Callee-saved |
| **R14** | R14D | R14W | R14B | - | Callee-saved |
| **R15** | R15D | R15W | R15B | - | Callee-saved |

### 3.2 Registros especiales

| Registro | Descripción |
|----------|-------------|
| **RIP** | Instruction Pointer (no accesible directamente) |
| **RFLAGS** | Flags: CF, PF, AF, ZF, SF, OF, DF, IF, etc. |
| **CS, DS, ES, FS, GS, SS** | Segment registers (FS/GS para TLS) |

### 3.3 Flags importantes (RFLAGS)

| Flag | Bit | Descripción |
|------|-----|-------------|
| **CF** | 0 | Carry Flag (carry/borrow en aritmética unsigned) |
| **PF** | 2 | Parity Flag (paridad par del resultado) |
| **AF** | 4 | Adjust Flag (carry bit 3 para BCD) |
| **ZF** | 6 | Zero Flag (resultado = 0) |
| **SF** | 7 | Sign Flag (MSB del resultado) |
| **OF** | 11 | Overflow Flag (signed overflow) |
| **DF** | 10 | Direction Flag (dirección string ops) |
| **IF** | 9 | Interrupt Flag (habilita interrupciones) |

### 3.4 Modelo de memoria x86-64

```
+--------------------------+  0xFFFFFFFFFFFFFFFF (2^64-1)
| Kernel Space (canonico)  |
|  (0xFFFF800000000000+)   |
+--------------------------+
|                          |
|         Hole             |  Direcciones no canónicas
|                          |
+--------------------------+  0x00007FFFFFFFFFFF (User space top)
| User Stack (crece ↓)     |
|                          |
| Memory Mappings          |  mmap, shared libs, heap
|                          |
| Heap (crece ↑)           |  malloc, brk
|                          |
| .bss / .data             |  Static data
| .text (código)           |  Instrucciones
+--------------------------+  0x0000000000000000
```

**Direcciones canónicas:** En x86-64, bits 48-63 deben ser copia del bit 47 (sign extension). Direcciones válidas: `0x0000000000000000` a `0x00007FFFFFFFFFFF` (user) y `0xFFFF800000000000` a `0xFFFFFFFFFFFFFFFF` (kernel).

---

## 4. Instrucciones fundamentales

### 4.1 Movimiento de datos

```asm
; MOV - Move (no hay memory-to-memory directo)
mov rax, rbx            ; Registro a registro
mov rax, 42             ; Inmediato a registro
mov rax, [rbx]          ; Memoria a registro (dereferencia)
mov [rbx], rax          ; Registro a memoria
mov [rbx], 42           ; Inmediato a memoria
mov eax, [rbx]          ; 32-bit (cero-extiende a RAX)
mov al, [rbx]           ; 8-bit

; MOVZX / MOVSX - Move with Zero/Sign Extend
movzx rax, byte [rbx]   ; 8-bit -> 64-bit (zero extend)
movsx rax, byte [rbx]   ; 8-bit -> 64-bit (sign extend)
movzx eax, word [rbx]   ; 16-bit -> 32-bit (zero extend)

; XCHG - Exchange
xchg rax, rbx           ; Swap registers
xchg rax, [rbx]         ; Swap reg/mem (atomic con LOCK)

; CMOVcc - Conditional Move (evita branches)
cmovz rax, rbx          ; Move if ZF=1
cmovnz rax, rbx         ; Move if ZF=0
cmova rax, rbx          ; Move if above (CF=0 and ZF=0)
cmovb rax, rbx          ; Move if below (CF=1)

; PUSH / POP - Stack operations
push rax                ; RSP -= 8; [RSP] = RAX
pop rbx                 ; RBX = [RSP]; RSP += 8
pushfq                  ; Push RFLAGS
popfq                   ; Pop RFLAGS
```

### 4.2 Aritmética

```asm
; ADD / SUB
add rax, rbx            ; RAX += RBX
sub rax, 10             ; RAX -= 10
add rax, [rbx]          ; RAX += [RBX]

; INC / DEC (no afecta CF)
inc rax                 ; RAX++
dec rcx                 ; RCX--

; NEG / NOT
neg rax                 ; RAX = -RAX (two's complement)
not rax                 ; RAX = ~RAX (bitwise not)

; MUL / IMUL - Multiplication
mul rbx                 ; Unsigned: RDX:RAX = RAX * RBX
imul rbx                ; Signed: RDX:RAX = RAX * RBX
imul rax, rbx, 5        ; RAX = RBX * 5 (3-operand, no RDX)
imul rax, rbx           ; RAX = RAX * RBX (2-operand)

; DIV / IDIV - Division
div rbx                 ; Unsigned: RAX = RDX:RAX / RBX, RDX = remainder
idiv rbx                ; Signed: RAX = RDX:RAX / RBX, RDX = remainder
; ¡Antes de DIV: RDX debe ser 0 (unsigned) o sign-extended (signed)!
cqo                     ; Sign-extend RAX -> RDX:RAX (para idiv)
xor rdx, rdx            ; Clear RDX (para div)
```

### 4.3 Lógica y bitwise

```asm
; AND / OR / XOR
and rax, rbx            ; RAX &= RBX
or rax, rbx             ; RAX |= RBX
xor rax, rbx            ; RAX ^= RBX
xor rax, rax            ; RAX = 0 (idiomático)

; TEST / BT / BTS / BTR / BTC
test rax, rbx           ; RAX & RBX (sets flags, no modifica)
bt rax, 3               ; Test bit 3 (CF = bit 3)
bts rax, 3              ; Bit test and set (CF = old bit, bit = 1)
btr rax, 3              ; Bit test and reset (CF = old bit, bit = 0)
btc rax, 3              ; Bit test and complement

; SHIFT / ROTATE
shl rax, 3              ; RAX <<= 3 (logical left)
shr rax, 3              ; RAX >>= 3 (logical right)
sal rax, 3              ; Arithmetic left (same as shl)
sar rax, 3              ; Arithmetic right (sign-extended)
rol rax, 3              ; Rotate left
ror rax, 3              ; Rotate right
rcl rax, 3              ; Rotate through carry left
rcr rax, 3              # Rotate through carry right
```

### 4.4 Comparación y saltos

```asm
; CMP - Compare (subtraction, sets flags only)
cmp rax, rbx            ; RAX - RBX (sets flags)
cmp rax, 42
cmp byte [rbx], 0

; TEST - Bitwise AND (sets flags)
test rax, rax           ; Check if zero
test rax, 1             ; Check LSB

; Saltos condicionales (basados en flags)
; Unsigned:
ja  label   ; CF=0 and ZF=0  (above)
jae label   ; CF=0           (above or equal)
jb  label   ; CF=1           (below)
jbe label   ; CF=1 or ZF=1   (below or equal)

; Signed:
jg  label   ; ZF=0 and SF=OF   (greater)
jge label   ; SF=OF           (greater or equal)
jl  label   ; SF!=OF          (less)
jle label   ; ZF=1 or SF!=OF  (less or equal)

; Zero/Not Zero:
jz  label   ; ZF=1  (zero)
jnz label   ; ZF=0  (not zero)

; Other:
jo  label   ; OF=1   (overflow)
jno label   ; OF=0
js  label   ; SF=1   (sign/negative)
jns label   ; SF=0
jp  label   ; PF=1   (parity even)
jnp label   ; PF=0
jcxz label  ; RCX=0 (jecxz para RCX, jrcxz para RCX en 64-bit)
jecxz label ; RCX=0
jrcxz label ; RCX=0

; Unconditional
jmp label
jmp rax           ; Indirect jump
jmp [rax]         ; Memory indirect
```

### 4.5 Strings (operaciones en bloque)

```asm
; Direction Flag (DF): 0=forward (increment), 1=backward (decrement)
cld                   ; Clear DF (forward)
std                   ; Set DF (backward)

; MOVS - Move String
movsb                 ; Move byte [RSI] -> [RDI]; RSI±1, RDI±1
movsw                 ; Move word (2 bytes)
movsd                 ; Move dword (4 bytes)
movsq                 ; Move qword (8 bytes)
rep movsb             ; Repeat RCX times

; STOS - Store String
stosb                 ; [RDI] = AL; RDI±1
stosw                 ; [RDI] = AX
stosd                 ; [RDI] = EAX
stosq                 ; [RDI] = RAX
rep stosq             ; Fill RCX qwords with RAX

; SCAS - Scan String
scasb                 ; Compare AL - [RDI]; RDI±1
repne scasb           ; Find AL in [RDI] (RCX times, until match)
repz scasb            ; Find non-AL

; CMPS - Compare Strings
cmpsb                 ; Compare [RSI] - [RDI]; RSI±1, RDI±1
repe cmpsb            ; Compare while equal
repne cmpsb           ; Compare while not equal

; LODS - Load String
lodsb                 ; AL = [RSI]; RSI±1
lodsq                 ; RAX = [RSI]; RSI+=8
```

---

## 5. Modos de direccionamiento

```asm
; Modos en x86-64 (NASM syntax)

; 1. Register
mov rax, rbx

; 2. Immediate
mov rax, 42
mov rax, 0x123456789ABCDEF

; 3. Direct (absolute address - raro en 64-bit PIE)
mov rax, [0x400000]        ; Absolute address (no recomendado en PIE)

; 4. Register Indirect
mov rax, [rbx]             ; [base]

; 5. Base + Displacement
mov rax, [rbx + 8]         ; [base + disp8]
mov rax, [rbx + 0x100]     ; [base + disp32]

; 6. Indexed
mov rax, [rbx + rcx*8]     ; [base + index*scale]
; Scale: 1, 2, 4, 8

; 7. Base + Index + Displacement
mov rax, [rbx + rcx*8 + 16]  ; [base + index*scale + disp]

; 8. RIP-Relative (default en 64-bit PIE)
mov rax, [rel variable]    ; RIP-relative (default en NASM 64-bit)
mov rax, [rip + variable]  ; Explícito

; 9. No SIB addressing (special cases)
mov rax, [rsp + 8]         ; Stack frame access
mov rax, [rbp - 16]        ; Stack frame (con frame pointer)

; Ejemplos complejos
mov rax, [rbx + rcx*4 + rdx*8 + 0x100]  ; Invalid! Solo 1 index
mov rax, [rbx + rcx*8]      ; OK
mov rax, [rbx + rcx]        ; Scale=1 implícito
```

**Direccionamiento RIP-relativo:** En x86-64 con PIE (Position Independent Executable), el direccionamiento por defecto es relativo a RIP. Permite código posicion-independiente.

```asm
section .data
    mensaje db "Hola", 0

section .text
    global _start
_start:
    ; RIP-relative addressing (NASM default en 64-bit)
    lea rdi, [rel mensaje]    ; Carga dirección de mensaje
    ; Equivale a: lea rdi, [rip + mensaje]
```

---

## 6. Convenciones de llamada (Calling Conventions)

### 6.1 System V AMD64 ABI (Linux, macOS, BSD, *BSD)

| Categoría | Registros |
|-----------|-----------|
| **Caller-saved (volatile)** | RAX, RCX, RDX, RSI, RDI, R8, R9, R10, R11 |
| **Callee-saved (non-volatile)** | RBX, RBP, R12, R13, R14, R15, RSP |
| **Argumentos enteros/punteros** | RDI, RSI, RDX, RCX, R8, R9 (1ro a 6to) |
| **Argumentos flotantes** | XMM0-XMM7 (1ros 8) |
| **Argumentos extra** | Stack (alineado a 16 bytes) |
| **Valor de retorno entero** | RAX (128-bit: RDX:RAX) |
| **Valor de retorno flotante** | XMM0 (XMM1 para 128-bit) |
| **Alineación de pila** | 16-byte antes de CALL |

### 6.2 Microsoft x64 Calling Convention (Windows)

| Categoría | Registros |
|-----------|-----------|
| **Caller-saved** | RAX, RCX, RDX, R8, R9, R10, R11 |
| **Callee-saved** | RBX, RBP, RDI, RSI, R12, R13, R14, R15, RSP |
| **Argumentos enteros/punteros** | RCX, RDX, R8, R9 (1ro a 4to) |
| **Argumentos flotantes** | XMM0-XMM3 (1ros 4) |
| **Argumentos extra** | Stack (shadow space: 32 bytes reservados por caller) |
| **Valor de retorno** | RAX / XMM0 |
| **Shadow space** | 32 bytes (4 slots de 8 bytes) reservados por caller |

### 6.2 Comparación rápida

| Aspecto | System V AMD64 | Microsoft x64 |
|---------|----------------|---------------|
| **1er arg** | RDI | RCX |
| **2do arg** | RSI | RDX |
| **3er arg** | RDX | R8 |
| **4to arg** | RCX | R9 |
| **5to/6to** | R8, R9 | Stack |
| **Shadow space** | No | Sí (32 bytes) |
| **Callee-saved** | RBX, RBP, R12-R15 | RBX, RBP, RDI, RSI, R12-R15 |

### 6.3 Syscall Convention (Linux x86-64)

| Registro | Uso |
|----------|-----|
| **RAX** | Syscall number |
| **RDI** | Arg 1 |
| **RSI** | Arg 2 |
| **RDX** | Arg 3 |
| **R10** | Arg 4 (NOT RCX!) |
| **R8** | Arg 5 |
| **R9** | Arg 6 |
| **Retorno** | RAX (negativo = -errno) |

```asm
; Linux write(1, msg, len)
mov rax, 1          ; sys_write
mov rdi, 1          ; fd = stdout
mov rsi, mensaje    ; buffer
mov rdx, len        ; count
syscall
```

---

## 7. Pila y frames de pila

### 7.1 Pila (Stack)

- **Crece hacia direcciones bajas** (RSP decrementa en push)
- **Alineación:** 16-byte boundary requerido antes de CALL (System V)
- **Red zone:** 128 bytes debajo de RSP (no tocado por signal handlers, solo leaf functions)

### 7.2 Frame de pila típico (con RBP)

```asm
funcion:
    ; Prólogo
    push rbp            ; Guarda RBP del caller
    mov rbp, rsp        ; Establece nuevo frame pointer
    sub rsp, 32         ; Reserva espacio local (alineado 16)

    ; Cuerpo de la función
    ; Variables locales en [rbp - offset]
    ; Argumentos en [rbp + 16] + (caller pushó return address)

    ; Epílogo
    mov rsp, rbp        ; Restaura RSP
    pop rbp             ; Restaura RBP del caller
    ret                 ; Pop RIP, salta
```

### 7.3 Frame sin RBP (optimizado, -fomit-frame-pointer)

```asm
funcion:
    sub rsp, 40         ; Reserva espacio (alineado 16 + red zone)
    
    ; Variables en [rsp + offset]
    ; Argumentos en [rsp + 8] + (return address en [rsp])
    
    add rsp, 40
    ret
```

### 7.3 Acceso a argumentos y locales

```asm
; Con RBP (tradicional)
; Argumentos: [rbp + 16], [rbp + 24], ... (caller pushó RIP en [rbp+8])
; Locales: [rbp - 8], [rbp - 16], ...

; Sin RBP (optimizado)
; Return address en [rsp]
; Argumentos: [rsp + 8], [rsp + 16], ...
; Locales: [rsp + 8] hacia arriba (o negativo si sub rsp)

; Shadow space (Windows) - caller reserva 32 bytes
; caller:
sub rsp, 40           ; 32 shadow + 8 alineación
mov rcx, arg1
mov rdx, arg2
call funcion
add rsp, 40
```

### 7.4 Red Zone (System V)

```asm
; 128 bytes below RSP están garantizados no modificados por signal handlers
; Solo usable en leaf functions (no llaman a otras funciones)
; No requiere ajustar RSP

funcion_leaf:
    ; Usa [rsp - 8] a [rsp - 128] sin tocar RSP
    mov [rsp - 8], rax
    ; ...
    ret
```

---

## 8. Control de flujo: saltos, bucles, condicionales

### 8.1 Estructuras básicas

```asm
; IF-ELSE
cmp rax, 0
jz  es_cero
; else
    mov rax, 1
    jmp fin
es_cero:
    mov rax, 0
fin:

; WHILE (pre-test)
inicio_loop:
    cmp rax, 10
    jge fin_loop
    ; cuerpo
    inc rax
    jmp inicio_loop
fin_loop:

; DO-WHILE (post-test)
inicio_loop:
    ; cuerpo
    inc rax
    cmp rax, 10
    jl inicio_loop

; FOR loop
mov rcx, 0          ; i = 0
inicio_for:
    cmp rcx, 10
    jge fin_for
    ; cuerpo con rcx
    inc rcx
    jmp inicio_for
fin_for:
```

### 8.2 LOOP instructions (legacy, lento)

```asm
mov rcx, 10
loop_start:
    ; cuerpo
    loop loop_start   ; RCX--; jnz loop_start (lento, no usar en código crítico)
```

### 8.3 JCXZ / JECXZ / JRCXZ

```asm
jrcxz skip_loop       ; Salta si RCX == 0
loop_body:
    ; ...
    loop loop_body
skip_loop:
```

### 8.4 Switch/Jump Table

```asm
; Jump table para switch denso
switch_table:
    dq case_0
    dq case_1
    dq case_2
    dq case_3

switch_dispatch:
    cmp rax, 3
    ja default_case
    jmp [switch_table + rax*8]

case_0:
    ; ...
    jmp end_switch
case_1:
    ; ...
    jmp end_switch
; ...
default_case:
    ; ...
end_switch:
```

---

## 9. Funciones: prólogo, epílogo, retorno

### 9.1 Función completa (System V)

```asm
; int sumar(int a, int b, int c, int d, int e, int f)
; Args: RDI, RSI, RDX, RCX, R8, R9
; Return: RAX

global sumar
sumar:
    ; Prólogo
    push rbp
    mov rbp, rsp
    ; RBP+16 = a, RBP+24 = b, RBP+32 = c, RBP+40 = d
    ; e en [rbp+48], f en [rbp+56] (stack)

    ; Cuerpo
    mov rax, rdi        ; a
    add rax, rsi        ; + b
    add rax, rdx        ; + c
    add rax, rcx        ; + d
    add rax, r8         ; + e
    add rax, [rbp+48]   ; + e (5to arg en stack)
    add rax, [rbp+56]   ; + f (6to arg en stack)

    ; Epílogo
    pop rbp
    ret
```

### 9.2 Función leaf (sin llamadas, sin RBP)

```asm
; int cuadrado(int x) -> RAX
global cuadrado
cuadrado:
    ; x en RDI
    mov rax, rdi
    imul rax, rax       ; RAX = RDI * RDI
    ret
```

### 9.3 Función con variables locales

```asm
; int factorial(int n)
global factorial
factorial:
    push rbp
    mov rbp, rsp
    sub rsp, 16         ; Espacio local (alineado 16)

    ; n en [rbp+16]
    cmp dword [rbp+16], 1
    jle .base_case

    ; Recursivo
    mov edi, [rbp+16]
    dec edi
    call factorial
    imul eax, [rbp+16]
    jmp .end

.base_case:
    mov eax, 1

.end:
    leave               ; Equivalente a: mov rsp, rbp; pop rbp
    ret
```

### 9.4 Retorno de valores grandes (structs)

```asm
; System V: caller alloca espacio, pasa puntero oculto en RDI
; struct { int a; int b; } sumar_pares(int a, int b, int c, int d)

global sumar_pares
sumar_pares:
    ; RDI = puntero a struct resultado (hidden arg)
    ; RSI, RDX, RCX, R8 = a, b, c, d
    push rbp
    mov rbp, rsp

    mov eax, esi        ; a
    add eax, edx        ; + b
    mov [rdi], eax      ; resultado.a

    mov eax, ecx        ; c
    add eax, r8d        ; + d
    mov [rdi+4], eax    ; resultado.b

    pop rbp
    ret
```

---

## 10. Syscalls: Linux, Windows, macOS

### 10.1 Linux x86-64 Syscalls

```asm
; Syscall numbers (algunos comunes)
; 0  - read
; 1  - write
; 2  - open
; 3  - close
; 9  - mmap
; 10 - mprotect
; 11 - munmap
; 12 - brk
; 13 - rt_sigaction
; 14 - rt_sigprocmask
; 15 - rt_sigreturn
; 22 - pipe
; 32 - dup
; 33 - dup2
; 34 - pause
; 35 - nanosleep
; 37 - alarm
; 39 - getpid
; 57 - fork
; 58 - vfork
; 59 - execve
; 60 - exit
; 61 - wait4
; 62 - kill
; 62 - kill
; 79 - getcwd
; 85 - chdir
; 86 - fchdir
; 87 - rename
; 88 - mkdir
; 89 - rmdir
; 89 - mkdir
; 90 - unlink
; 92 - chmod
; 95 - umask
; 96 - gettimeofday
; 102 - socket
; 103 - connect
; 104 - accept
; 105 - sendto
; 106 - recvfrom
; 107 - sendmsg
; 108 - recvmsg
; 109 - shutdown
; 110 - bind
; 111 - listen
; 112 - getsockname
; 113 - getpeername
; 114 - socketpair
; 115 - setsockopt
; 116 - getsockopt
; 201 - time
; 202 - futex
; 203 - sched_setaffinity
; 204 - sched_getaffinity
; 231 - exit_group
; 270 - accept4
; 271 - epoll_create1
; 272 - epoll_ctl
; 273 - epoll_wait
; 293 - readlink
; 322 - openat
; 323 - mkdirat
; 324 - mknodat
; 325 - fchownat
; 326 - futimesat
; 327 - fstatat64
; 328 - unlinkat
; 329 - renameat
; 330 - linkat
; 331 - symlinkat
; 332 - readlinkat
; 333 - fchmodat
; 334 - faccessat
; 335 - pselect6
; 336 - pselect6
; 337 - sync_file_range
; 338 - vmsplice
; 339 - move_pages
; 340 - get_robust_list
; 341 - set_robust_list
; 342 - splice
; 343 - sync_file_range2
; 344 - tee
; 345 - vmsplice
; 346 - splice
; 347 - sync_file_range2
; 348 - getdents64
; 349 - fcntl64
; 350 - set_tid_address
; 351 - exit_group
; 352 - exit
; 353 - wait4
; 354 - waitid
; 355 - accept4
; 356 - set_robust_list
; 357 - get_robust_list
; 358 - splice
; 359 - sync_file_range2
; 360 - tee
; 361 - vmsplice
; 362 - move_pages
; 363 - getcpu
; 364 - epoll_pwait
; 365 - utimensat
; 366 - signalfd
; 367 - timerfd_create
; 368 - eventfd
; 369 - fallocate
; 370 - timerfd_settime
; 371 - timerfd_gettime
; 372 - accept4
; 373 - signalfd4
; 374 - eventfd2
; 375 - epoll_create1
; 376 - epoll_ctl
; 377 - epoll_wait
; 378 - dup3
; 378 - dup3
; 379 - pipe2
; 380 - inotify_init1
; 381 - preadv
; 382 - pwritev
; 383 - rt_tgsigqueueinfo
; 384 - perf_event_open
; 385 - recvmmsg
; 386 - fanotify_init
; 387 - fanotify_mark
; 388 - prlimit64
; 389 - name_to_handle_at
; 390 - open_by_handle_at
; 391 - clock_adjtime
; 392 - syncfs
; 393 - sendmmsg
; 394 - setns
; 395 - getdents64
; 396 - kcmp
; 397 - finit_module
; 398 - sched_setattr
; 399 - sched_getattr
; 400 - renameat2
; 401 - seccomp
; 402 - getrandom
; 403 - memfd_create
; 404 - kexec_file_load
; 405 - bpf
; 406 - execveat
; 407 - userfaultfd
; 408 - membarrier
; 409 - mlock2
; 410 - copy_file_range
; 411 - preadv2
; 412 - pwritev2
; 413 - pkey_mget
; 414 - pkey_mprotect
; 415 - pkey_malloc
; 416 - pkey_free
; 417 - statx
; 418 - io_pgetevents
; 419 - rseq
; 420 - pidfd_send_signal
; 421 - io_uring_setup
; 422 - io_uring_enter
; 423 - io_uring_register
; 424 - open_tree
; 425 - move_mount
; 426 - fsopen
; 427 - fsconfig
; 428 - fsmount
; 429 - fspick
; 430 - pidfd_open
; 431 - clone3
; 432 - close_range
; 433 - openat2
; 434 - pidfd_getfd
; 435 - execveat
; 436 - sched_setattr
; 437 - sched_getattr
; 438 - bpf
; 439 - execveat
; 440 - pidfd_send_signal
; 441 - io_uring_setup
; 442 - io_uring_enter
; 443 - io_uring_register
; 444 - open_tree
; 445 - move_mount
; 446 - fsopen
; 446 - fsconfig
; 447 - fsmount
; 448 - fspick
; 449 - pidfd_open
; 450 - clone3
; 451 - close_range
; 452 - openat2
; 453 - pidfd_getfd
; 454 - execveat
; 455 - sched_setattr
; 456 - sched_getattr
; 457 - bpf
; 459 - execveat
; 460 - pidfd_send_signal
; 461 - io_uring_setup
; 462 - io_uring_enter
; 463 - io_uring_register
; 464 - open_tree
; 465 - move_mount
; 466 - fsopen
; 467 - fsconfig
; 468 - fsmount
; 469 - fspick
; 470 - pidfd_open
; 471 - clone3
; 472 - close_range
; 473 - openat2
; 474 - pidfd_getfd
; 475 - execveat
; 476 - sched_setattr
; 477 - sched_getattr
; 478 - bpf
; 479 - io_uring_setup
; 480 - io_uring_enter
; 481 - io_uring_register
; 482 - open_tree
; 483 - move_mount
; 484 - fsopen
; 485 - fsconfig
; 486 - fsmount
; 487 - fspick
; 488 - pidfd_open
; 489 - clone3
; 490 - close_range
; 491 - openat2
; 492 - pidfd_getfd
; 493 - execveat
; 494 - sched_setattr
; 495 - sched_getattr
; 496 - bpf
; 497 - io_uring_setup
; 498 - io_uring_enter
; 499 - io_uring_register
; 500 - open_tree
; 501 - move_mount
; 502 - fsopen
; 503 - fsconfig
; 504 - fsmount
; 505 - fspick
; 506 - pidfd_open
; 507 - clone3
; 508 - close_range
; 509 - openat2
; 510 - pidfd_getfd
; 511 - execveat
```

```asm
; Ejemplo: Hola mundo Linux x86-64
section .data
    msg db "¡Hola, Assembly!", 10
    len equ $ - msg

section .text
    global _start

_start:
    ; write(1, msg, len)
    mov rax, 1          ; sys_write
    mov rdi, 1          ; fd = stdout
    mov rsi, msg        ; buffer
    mov rdx, len        ; count
    syscall

    ; exit(0)
    mov rax, 60         ; sys_exit
    xor rdi, rdi        ; status = 0
    syscall
```

### 10.2 Windows Syscalls (via ntdll.dll / kernel32.dll)

Windows no documenta syscalls directamente; usar APIs de kernel32.dll / ntdll.dll. Ejemplo con `WriteFile` / `ExitProcess`:

```asm
; Windows x64 (NASM) - usando kernel32.dll
extern GetStdHandle
extern WriteFile
extern ExitProcess

section .data
    msg db "¡Hola, Windows!", 10, 0
    len equ $ - msg
    written dq 0

section .text
    global main

main:
    ; GetStdHandle(STD_OUTPUT_HANDLE = -11)
    mov rcx, -11
    call GetStdHandle
    mov r12, rax        ; Save handle

    ; WriteFile(handle, msg, len, &written, NULL)
    mov rcx, r12
    mov rdx, msg
    mov r8, len
    mov r9, written
    push 0              ; lpOverlapped = NULL (shadow space)
    call WriteFile

    ; ExitProcess(0)
    xor rcx, rcx
    call ExitProcess
```

### 10.3 macOS Syscalls (similar a BSD, diferente numbering)

```asm
; macOS x86-64 (syscall numbers diferentes a Linux)
; 0x2000000 + número (Unix class)
; write = 0x2000004
; exit = 0x2000001

section .data
    msg db "¡Hola, macOS!", 10
    len equ $ - msg

section .text
    global start

start:
    ; write(1, msg, len)
    mov rax, 0x2000004      ; sys_write
    mov rdi, 1              ; fd
    mov rsi, msg            ; buffer
    mov rdx, len            ; count
    syscall

    ; exit(0)
    mov rax, 0x2000001      ; sys_exit
    xor rdi, rdi
    syscall
```

---

## 11. Datos: secciones, directivas, alineación

### 11.1 Secciones estándar (ELF)

```asm
section .text       ; Código (RX)
section .data       ; Datos inicializados (RW)
section .bss        ; Datos no inicializados (RW, cero-inicializado)
section .rodata     ; Datos de solo lectura (R)
section .tdata      ; Thread-local data (inicializado)
section .tbss       ; Thread-local bss (no inicializado)
```

### 11.2 Directivas de datos (NASM)

```asm
section .data
    ; Inicializados
    byte_val  db 0x41              ; 1 byte
    word_val  dw 0x1234            ; 2 bytes
    dword_val dd 0x12345678        ; 4 bytes
    qword_val dq 0x123456789ABCDEF0 ; 8 bytes
    float_val dd 3.14              ; 4 bytes (float)
    double_val dq 3.14159          ; 8 bytes (double)
    
    mensaje db "Hola, mundo!", 10, 0  ; String con newline y null-terminator
    ; dup - duplicate
    buffer  db 1024 dup(0)         ; 1024 bytes zeros
    
    ; Alineación
    align 16
    aligned_var dq 0

section .bss
    ; No inicializados (reservan espacio)
    uninit_byte  resb 1
    uninit_word  resw 1
    uninit_dword resd 1
    uninit_qword resq 1
    uninit_array resb 1024
    
    ; Alineación
    alignb 16
    aligned_buffer resb 256
```

### 11.3 Alineación

```asm
; align / alignb (NASM)
align 16          ; Alinea siguiente dato a 16 bytes (rellena con NOP en .text, 0 en .data/.bss)
alignb 32         ; Solo en .bss

; align en código (rellena con NOP - 0x90)
align 16
funcion:
    ; ...

; AT&T/GAS
.align 4          # 2^4 = 16 bytes
.balign 16        # 16 bytes exactos
```

### 11.4 Constantes y expresiones

```asm
; EQU - constante en assembly time
MAX_SIZE equ 1024
PI equ 3.14159265359

; %define - macro textual
%define MAX 1024
%define SQR(x) ((x)*(x))

; %assign - reasignable
%assign contador 0
%rep 10
    %assign contador contador+1
%endrep

; Expresiones
mov rax, 10 + 20 * 3
mov rax, (100 - 50) / 2
mov rax, 1 << 10      ; 1024
```

---

## 12. FPU/SSE/AVX: punto flotante y SIMD

### 12.1 x87 FPU (legacy, stack-based)

```asm
; ST(0) - ST(7) stack registers
fld qword [mem]       ; Push memory to ST(0)
fstp qword [mem]      ; Pop ST(0) to memory
fadd                  ; ST(0) += ST(1); pop
fmul                  ; ST(0) *= ST(1); pop
fdiv                  ; ST(0) /= ST(1); pop
fsqrt                 ; ST(0) = sqrt(ST(0))
fsin                  ; ST(0) = sin(ST(0))
fcos                  ; ST(0) = cos(ST(0))
fcomip                ; Compare ST(0) and ST(1), pop
```

### 12.2 SSE / AVX (XMM/YMM/ZMM registers)

```asm
; XMM: 128-bit (4 floats / 2 doubles)
; YMM: 256-bit (AVX) - 8 floats / 4 doubles
; ZMM: 512-bit (AVX-512) - 16 floats / 8 doubles

; Scalar operations (ss = scalar single, sd = scalar double)
addss xmm0, xmm1      ; float
addsd xmm0, xmm1      ; double
mulss xmm0, xmm1
divss xmm0, xmm1
sqrtss xmm0, xmm0
movss xmm0, [mem]     ; Load scalar float
movsd xmm0, [mem]     ; Load scalar double

; Packed operations (ps = packed single, pd = packed double)
addps xmm0, xmm1      ; 4 floats
addpd xmm0, xmm1      ; 2 doubles
mulps xmm0, xmm1
divps xmm0, xmm1
sqrtps xmm0, xmm0

; AVX (VEX prefix, 3-operand)
vaddps ymm0, ymm1, ymm2    ; ymm0 = ymm1 + ymm2
vaddpd ymm0, ymm1, ymm2
vmulps ymm0, ymm1, ymm2

; Data movement
movaps xmm0, [mem]    ; Aligned packed single (16-byte align)
movups xmm0, [mem]    ; Unaligned
movapd xmm0, [mem]    ; Aligned packed double
movupd xmm0, [mem]    ; Unaligned

movss xmm0, [mem]     ; Scalar single
movsd xmm0, [mem]     ; Scalar double

; Conversion
cvtss2sd xmm0, xmm0   ; float -> double
cvtsd2ss xmm0, xmm0   ; double -> float
cvtsi2ss xmm0, rax    ; int -> float
cvtsi2sd xmm0, rax    ; int -> double
cvttss2si rax, xmm0   ; float -> int (truncate)
cvttsd2si rax, xmm0   ; double -> int (truncate)

; Comparison
cmpps xmm0, xmm1, 0   ; Packed compare (imm8 predicate)
cmpss xmm0, xmm1, 0   ; Scalar compare
; Predicates: 0=EQ, 1=LT, 2=LE, 3=UNORD, 4=NEQ, 5=NLT, 6=NLE, 7=ORD

; Shuffle / Permute
shufps xmm0, xmm1, imm8
vpermilps ymm0, ymm1, imm8

; Horizontal operations
haddps xmm0, xmm1     ; Horizontal add
hsubps xmm0, xmm1

; AVX-512 (ZMM, 512-bit, opmask registers k0-k7)
vaddps zmm0 {k1}, zmm1, zmm2
```

### 12.3 MXCSR (Control/Status SSE)

```asm
; MXCSR controla rounding mode, flush-to-zero, denormals-are-zero, exception masks
stmxcsr [mem]         ; Store MXCSR
ldmxcsr [mem]         ; Load MXCSR

; Bits importantes:
; 15: FZ (Flush to Zero)
; 12: RC (Rounding Control: 00=nearest, 01=down, 10=up, 11=truncate)
; 15: DAZ (Denormals Are Zero)
```

---

## 13. Macros y metaprogramación

### 13.1 Macros NASM

```asm
%macro prologue 1
    push rbp
    mov rbp, rsp
    sub rsp, %1       ; Reservar espacio local (alineado 16)
%endmacro

%macro epilogue 0
    leave
    ret
%endmacro

%macro syscall_write 2
    mov rax, 1
    mov rdi, 1
    mov rsi, %1
    mov rdx, %2
    syscall
%endmacro

; Uso
funcion:
    prologue 32
    ; ...
    syscall_write mensaje, len
    epilogue

; Macro con parámetros variables
%macro push_regs 1-*
    %rep %0
        push %1
        %rotate 1
    %endrep
%endmacro

push_regs rax, rbx, rcx, rdx

; Macro con etiquetas locales
%macro loop_macro 1
    %%inicio:
        ; cuerpo
        dec %1
        jnz %%inicio
%endmacro
```

### 13.2 Conditional Assembly

```asm
%ifdef DEBUG
    %define LOG(x) call debug_print
%else
    %define LOG(x) nop
%endif

%ifidn __OUTPUT_FORMAT__, elf64
    ; Linux-specific
%elifidn __OUTPUT_FORMAT__, macho64
    ; macOS-specific
%elifidn __OUTPUT_FORMAT__, win64
    ; Windows-specific
%endif

%if __BITS__ == 64
    ; 64-bit code
%else
    ; 32-bit code
%endif
```

### 13.3 Repetición

```asm
%rep 10
    nop
%endrep

%assign i 0
%rep 16
    mov byte [buffer + i], i
    %assign i i+1
%endrep
```

---

## 14. Depuración: GDB, LLDB, objdump, strace

### 14.1 GDB para Assembly

```bash
gdb ./programa
(gdb) layout asm           # TUI con Assembly
(gdb) layout regs          # Registros + Assembly
(gdb) break _start
(gdb) run
(gdb) info registers       # Todos los registros
(gdb) info registers rax rbx rcx rdx
(gdb) x/16x $rsp          # Examinar stack (16 qwords hex)
(gdb) x/16i $rip          # Próximas 16 instrucciones
(gdb) stepi               # Paso a paso (entra en calls)
(gdb) nexti               # Paso a paso (sobre calls)
(gdb) continue
(gdb) watch *0x400000     # Watchpoint en memoria
(gdb) info breakpoints
(gdb) info frame
(gdb) bt                  # Backtrace (si hay frames)
```

### 14.2 LLDB

```bash
lldb ./programa
(lldb) breakpoint set -n _start
(lldb) run
(lldb) register read
(lldb) register read -f x  # Hex
(lldb) memory read --format x --count 16 $rsp
(lldb) disassemble --start-address $rip --count 20
(lldb) thread step-inst   # stepi
(lldb) thread step-over   # nexti
```

### 14.3 objdump / readelf

```bash
objdump -d programa                 # Desensamblar
objdump -d -M intel programa        # Sintaxis Intel
objdump -M intel -j .text programa  # Solo .text
objdump -h programa                 # Secciones
objdump -t programa                 # Símbolos

readelf -h programa                 # ELF header
readelf -S programa                 # Secciones
readelf -s programa                 # Símbolos
readelf -l programa                 # Program headers
readelf -r programa                 # Relocations
```

### 14.4 strace / ltrace

```bash
strace ./programa                   # Syscalls
strace -f ./programa                # Follow forks
strace -e trace=write,read ./prog   # Filtrar syscalls
strace -c ./programa                # Resumen estadístico

ltrace ./programa                   # Library calls
ltrace -S ./programa                # Syscalls + library calls
```

---

## 15. Optimización: pipelining, cache, branch prediction

### 15.1 Principios básicos

| Técnica | Descripción |
|---------|-------------|
| **Instruction-level parallelism** | CPU ejecuta múltiples instrucciones simultáneamente si no hay dependencias |
| **Register renaming** | CPU renombra registros internamente para evitar dependencias falsas (WAR, WAW) |
| **Out-of-order execution** | CPU reordena instrucciones para maximizar throughput |
| **Branch prediction** | CPU predice saltos condicionales; misprediction = pipeline flush (~15-20 ciclos) |
| **Cache hierarchy** | L1 (32-64KB, ~4 ciclos), L2 (256KB-1MB, ~12 ciclos), L3 (8-32MB, ~40 ciclos), RAM (~200 ciclos) |
| **Prefetching** | Hardware/software trae datos a cache antes de necesitarse |

### 15.2 Técnicas de optimización

```asm
; 1. Evitar dependencias de datos
; Malo: dependencia en cadena
mov rax, [a]
add rax, [b]
add rax, [c]  ; Cada instrucción espera a la anterior

; Bueno: instrucciones independientes
mov rax, [a]
mov rbx, [b]
mov rcx, [c]
add rax, rbx
add rax, rcx  ; Menos dependencias

; 2. Evitar partial register stalls
; Malo en arquitecturas antiguas
mov al, 5
movzx eax, al     ; Partial register stall

; Bueno: usar registros completos o zero-extend explícito
mov eax, 5        ; Escribe EAX completo (zero-extiende RAX)

; 3. Loop unrolling
; Antes:
mov rcx, 100
loop:
    add rax, [rbx]
    add rbx, 8
    loop loop_start

; Unrolled 4x:
mov rcx, 25
loop_unrolled:
    add rax, [rbx]
    add rax, [rbx+8]
    add rax, [rbx+16]
    add rax, [rbx+24]
    add rbx, 32
    loop loop_start

; 4. Branchless programming (evita misprediction)
; Malo:
cmp rax, 0
jge positive
neg rax
positive:

; Bueno (branchless):
mov rbx, rax
sar rbx, 63           ; RBX = 0 (positive) or -1 (negative)
xor rax, rbx
sub rax, rbx          ; Absolute value sin branch

; 5. Use LEA for arithmetic (no afecta flags, 1 ciclo)
lea rax, [rbx + rcx*4 + 10]  ; rax = rbx + rcx*4 + 10

; 5. Avoid memory operands in hot loops
; Cargar a registro una vez
mov rax, [mem]
loop:
    add rax, rbx
    ; ...
    ; Al final: mov [mem], rax

; 6. Prefetch
prefetcht0 [rdi + 64]   ; Prefetch next cache line
prefetchnta [rsi]       # Non-temporal (streaming)

; 7. Alignment
align 16
movaps xmm0, [rdi]    ; Requiere 16-byte align (fault si no)

; 7. Use SIMD for data-parallel work
; 4 floats per instruction vs 1
```

### 15.3 Instrucciones específicas de optimización

```asm
; LEA - Arithmetic without flags (1 ciclo)
lea rax, [rbx + rbx*2]    ; rax = rbx * 3
lea rax, [rbx + 8]        ; rax = rbx + 8 (mejor que add rax, 8 si necesitas preservar rbx)

; CMOVcc - Conditional move (evita branch)
cmovz rax, rbx    ; if ZF: rax = rbx
cmovnz rax, rbx   ; if not ZF: rax = rbx
cmova rax, rbx    ; if above (unsigned)
cmovg rax, rbx    ; if greater (signed)

; Bit manipulation
tzcnt rax, rbx    ; Trailing zero count (BMI1)
lzcnt rax, rbx    ; Leading zero count (BMI1)
popcnt rax, rbx   ; Population count (POPCNT)
bextr rax, rbx, rcx  ; Bit field extract (BMI2)
pdep rax, rbx, rcx   ; Parallel bits deposit (BMI2)
pext rax, rbx, rcx   ; Parallel bits extract (BMI2)

; Multiplication tricks
imul rax, rbx, 10   ; rax = rbx * 10 (3-operand, no RDX)
; Multiply by constant: use shifts + adds
; x * 10 = (x << 3) + (x << 1)
lea rax, [rbx + rbx*8]  ; x * 9
lea rax, [rbx*8]        ; x * 8
lea rax, [rbx + rbx*2]  ; x * 3

; Division by constant: multiply by magic number
; x / 10 ≈ x * 0xCCCCCCCD >> 35
```

---

## 16. Seguridad: mitigaciones, shellcode, ROP

### 16.1 Mitigaciones modernas

| Mitigación | Descripción |
|------------|-------------|
| **ASLR (Address Space Layout Randomization)** | Randomiza base de stack, heap, librerías, ejecutable (PIE) |
| **NX/DEP (No-eXecute / Data Execution Prevention)** | Páginas de datos no ejecutables (stack, heap, .data no ejecutables) |
| **Stack Canaries / Stack Smashing Protector (SSP)** | Valor aleatorio (canary) entre locals y return address; verificado en epílogo |
| **CET (Control-flow Enforcement Technology)** | Shadow stacks (IBT) + Indirect Branch Tracking (SHSTK/ENDBR) |
| **CFI (Control Flow Integrity)** | Valida targets de indirect branches (Clang CFI, Windows CFG) |
| **PAC (Pointer Authentication Codes - ARM)** | Firma punteros (ARMv8.3+) |
| **KPTI (Kernel Page Table Isolation)** | Aísla page tables kernel/user (Meltdown mitigation) |
| **Retpoline / Retguard** | Mitigación Spectre v2 (indirect branch speculation) |

### 16.2 Stack Canary (SSP)

```asm
; GCC -fstack-protector-strong inserta canary
funcion:
    push rbp
    mov rbp, rsp
    sub rsp, 32
    mov rax, qword [fs:0x28]   ; Load stack canary (x86-64 Linux)
    mov [rbp-8], rax           ; Store canary en stack

    ; ... función ...

    ; Verificar canary antes de retornar
    mov rax, [rbp-8]
    xor rax, qword [fs:0x28]
    jne __stack_chk_fail      ; Llamada a __stack_chk_fail si mismatch
    leave
    ret
```

### 16.3 Shellcode (conceptos básicos)

```asm
; Shellcode típico: position-independent, no null bytes, pequeño
; Ejemplo: execve("/bin/sh", 0, 0) en Linux x86-64

section .text
global _start
_start:
    ; execve("/bin/sh", 0, 0)
    xor rax, rax
    mov al, 59              ; sys_execve = 59
    xor rdi, rdi
    push rdi                ; null terminator
    mov rdi, 0x68732f6e69622f2f  ; "//bin/sh" (little-endian)
    push rdi
    mov rdi, rsp            ; filename = rsp
    xor rsi, rsi            ; argv = 0
    xor rdx, rdx            ; envp = 0
    syscall
```

> **Nota:** Shellcode es para explotación; defender: ASLR, NX, Canaries, CET, seccomp.

### 16.4 ROP (Return-Oriented Programming)

```asm
; ROP usa "gadgets" (instrucciones terminadas en ret) existentes en binario
; Ejemplo gadgets:
; pop rdi; ret
; pop rsi; pop r15; ret
; syscall; ret

; ROP chain para execve("/bin/sh", 0, 0):
; 1. pop rdi; ret -> RDI = addr("/bin/sh")
; 2. pop rsi; pop r15; ret -> RSI = 0
; 3. pop rdx; ret -> RDX = 0
; 4. mov rax, 59; syscall; ret -> execve

; Defensas: CET (IBT/Shadow Stacks), CFI, Stack Canaries, ASLR
```

### 16.4 CET (Control-flow Enforcement Technology)

```asm
; Intel CET (Tiger Lake+): Shadow Stacks + IBT (Indirect Branch Tracking)
; Shadow Stack: pila paralela para return addresses (protegida)
; ENDBR64: instrucción al inicio de funciones válidas para indirect jumps/calls

; Compilador genera:
funcion:
    endbr64             ; Marca entry point válido
    push rbp
    mov rbp, rsp
    ; ...
    ret                 ; Pop de shadow stack verifica match

; Indirect call/jmp:
call rax              ; CPU verifica que target tiene ENDBR64
jmp rax
```

---

## 17. Interoperabilidad: C/C++, Rust, Go

### 17.1 Llamar Assembly desde C

```c
// C declaration
extern int sumar_asm(int a, int b);
extern void imprimir_mensaje(const char* msg);

int main() {
    int r = sumar_asm(10, 20);
    imprimir_mensaje("Hola desde C\n");
    return 0;
}
```

```asm
; Assembly (NASM, Linux x86-64)
global sumar_asm
global imprimir_mensaje

section .text
sumar_asm:
    ; int sumar_asm(int a, int b)
    ; a en RDI, b en RSI
    mov rax, rdi
    add rax, rsi
    ret

imprimir_mensaje:
    ; void imprimir_mensaje(const char* msg)
    ; msg en RDI
    push rbp
    mov rbp, rsp
    sub rsp, 16
    
    ; write(1, msg, strlen)
    mov rax, 1          ; sys_write
    mov rdi, 1          ; stdout
    mov rsi, rdi        ; msg
    ; calcular longitud (hasta null)
    xor rcx, rcx
    mov rdi, rsi        ; string en RDI
    mov rax, -1
    repne scasb         ; busca null
    not rcx             ; longitud en RCX
    dec rcx             ; excluye null
    mov rdx, rcx        ; len
    mov rax, 1          ; sys_write
    mov rdi, 1          ; stdout
    mov rsi, [rbp+16]   ; msg (argumento original)
    syscall
    
    leave
    ret
```

```bash
# Compilar y enlazar
nasm -f elf64 asm_funcs.asm -o asm_funcs.o
gcc main.c asm_funcs.o -o programa
./programa
```

### 17.2 Llamar C desde Assembly

```asm
; Llamar a printf desde Assembly
extern printf

section .data
    fmt db "Resultado: %d", 10, 0

section .text
global main
main:
    push rbp
    mov rbp, rsp
    sub rsp, 32         ; Shadow space (Windows) / alineación
    
    mov rdi, fmt
    mov rsi, 42
    xor rax, rax        ; AL = 0 (no vector args para printf)
    call printf
    
    xor eax, eax
    leave
    ret
```

### 17.3 Rust + Assembly

```rust
// Rust
extern "C" {
    fn sumar_asm(a: i32, b: i32) -> i32;
}

fn main() {
    unsafe {
        let r = sumar_asm(10, 20);
        println!("Resultado: {}", r);
    }
}
```

```asm
; Assembly para Rust (mismo ABI System V)
global sumar_asm
section .text
sumar_asm:
    ; a en RDI, b en RSI
    mov eax, edi
    add eax, esi
    ret
```

```toml
# Cargo.toml
[build-dependencies]
nasm = "0.4"

# build.rs
use std::process::Command;
fn main() {
    Command::new("nasm")
        .args(["-f", "elf64", "src/asm/sumar.asm", "-o", "sumar.o"])
        .status().unwrap();
    println!("cargo:rustc-link-arg=sumar.o");
}
```

### 17.4 Go + Assembly (Plan 9 syntax)

```go
// Go usa sintaxis Plan 9 (similar a AT&T pero diferente)
// Archivo: sumar_amd64.s
// func Sumar(a, b int64) int64

#include "textflag.h"

TEXT ·Sumar(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    ADDQ b+8(FP), AX
    MOVQ AX, ret+16(FP)
    RET
```

```go
// main.go
package main

//go:linkname Sumar
func Sumar(a, b int64) int64

func main() {
    println(Sumar(10, 20))
}
```

```bash
go build -o programa main.go sumar_amd64.s
```

---

## 18. Ejemplos prácticos explicados paso a paso

### 18.1 Ejemplo 1: Hola mundo minimalista (Linux x86-64, NASM)

```asm
; hola.asm - Hola mundo Linux x86-64
; Compilar: nasm -f elf64 hola.asm -o hola.o
# Enlazar: ld hola.o -o hola

section .data
    msg db "¡Hola, Assembly!", 10
    len equ $ - msg

section .text
    global _start

_start:
    ; write(1, msg, len)
    mov rax, 1          ; sys_write = 1
    mov rdi, 1          ; fd = 1 (stdout)
    mov rsi, msg        ; buffer
    mov rdx, len        ; count
    syscall             ; Llamada al kernel

    ; exit(0)
    mov rax, 60         ; sys_exit = 60
    xor rdi, rdi        ; status = 0
    syscall
```

### 18.2 Ejemplo 2: Suma de array (loop optimizado)

```asm
; sum_array.asm - Suma elementos de array de 64-bit ints
; RDI = puntero al array, RSI = cantidad
; Return: RAX = suma

section .text
global sum_array
sum_array:
    test rsi, rsi
    jz .done
    
    xor rax, rax            ; Acumulador = 0
    xor rcx, rcx            ; Índice = 0
    
    ; Loop unrolled 4x
    cmp rsi, 4
    jl .scalar_loop
    
.vector_loop:
    add rax, [rdi + rcx*8]
    add rax, [rdi + rcx*8 + 8]
    add rax, [rdi + rcx*8 + 16]
    add rax, [rdi + rcx*8 + 24]
    add rcx, 4
    sub rsi, 4
    jge .vector_loop
    
.scalar_loop:
    test rsi, rsi
    jz .done
    add rax, [rdi + rcx*8]
    inc rcx
    dec rsi
    jnz .scalar_loop
    
.done:
    ret
```

### 18.3 Ejemplo 3: String length (strlen optimizado)

```asm
; strlen.asm - Calcula longitud de string null-terminated
; RDI = puntero a string
; Return: RAX = longitud

section .text
global strlen
strlen:
    ; Align pointer to 16-byte boundary
    mov rax, rdi
    and rax, 15
    jz .aligned
    
.unaligned_loop:
    cmp byte [rdi], 0
    je .found
    inc rdi
    dec rax
    jnz .unaligned_loop
    
.aligned:
    ; Process 16 bytes at a time with SSE2
    pxor xmm0, xmm0         ; Zero register
    
.loop_16:
    pcmpistri xmm0, [rdi], 0x08  ; Find null (byte mask, equal each)
    jc .found_in_xmm
    add rdi, 16
    jmp .loop_16

.found_in_xmm:
    ; ECX = index of null
    lea rax, [rdi - 16 + rcx]
    sub rax, rdi
    ret

.found:
    sub rax, rdi
    neg rax
    ret
```

### 18.4 Ejemplo 4: Memcpy optimizado (AVX)

```asm
; memcpy_avx.asm - Copia memoria con AVX (256-bit)
; RDI = dst, RSI = src, RDX = count
; Return: RAX = dst original

section .text
global memcpy_avx
memcpy_avx:
    mov rax, rdi            ; Return dst
    
    test rdx, rdx
    jz .done
    
    ; Align destination to 32 bytes
    mov rcx, rdi
    and rcx, 31
    jz .aligned
    
.unaligned_head:
    cmp rdx, 0
    je .done
    mov al, [rsi]
    mov [rdi], al
    inc rdi
    inc rsi
    dec rdx
    inc rcx
    test rcx, 31
    jnz .unaligned_head
    
.aligned:
    ; Main loop: 32 bytes per iteration
    cmp rdx, 32
    jb .tail
    
.loop_32:
    vmovdqa ymm0, [rsi]
    vmovdqa [rdi], ymm0
    add rsi, 32
    add rdi, 32
    sub rdx, 32
    cmp rdx, 32
    jae .loop_32
    
.tail:
    test rdx, rdx
    jz .done
    ; Copy remaining 1-31 bytes
    mov rcx, rdx
    rep movsb
    
.done:
    ret
```

---

## 18. Mini proyectos

### 18.1 Proyecto 1: Bootloader simple (BIOS, 16-bit real mode)

```asm
; boot.asm - Bootloader 512 bytes (MBR)
; Compilar: nasm -f bin boot.asm -o boot.bin
# Escribir a USB: dd if=boot.bin of=/dev/sdX bs=512 count=1

[org 0x7c00]          ; BIOS carga aquí
[bits 16]             ; Real mode 16-bit

start:
    cli               ; Disable interrupts
    xor ax, ax
    mov ds, ax
    mov es, ax
    mov ss, ax
    mov sp, 0x7c00    ; Stack below bootloader
    sti               ; Enable interrupts

    ; Print message
    mov si, msg
    call print_string

    hlt               ; Halt CPU

print_string:
    lodsb             ; AL = [SI], SI++
    or al, al
    jz .done
    mov ah, 0x0e      ; BIOS teletype
    int 0x10
    jmp print_string
.done:
    ret

msg db "¡Hola desde el bootloader!", 13, 10, 0

times 510 - ($ - $$) db 0
dw 0xaa55             ; Boot signature
```

### 18.2 Proyecto 2: Kernel mínimo (32-bit protected mode)

```asm
; kernel.asm - Kernel mínimo 32-bit
; Compilar: nasm -f elf32 kernel.asm -o kernel.o
# Enlazar con linker script: ld -T linker.ld kernel.o -o kernel.elf

[bits 32]

section .multiboot
    align 4
    dd 0x1BADB002          ; Magic
    dd 0x00                ; Flags
    dd - (0x1BADB002 + 0)  ; Checksum

section .text
    global _start
    extern kmain           ; Función C

_start:
    mov esp, stack_top     ; Setup stack
    call kmain             ; Llamar a C
    cli
.hang:
    hlt
    jmp .hang

section .bss
    align 4
    stack_bottom:
    resb 16384             ; 16KB stack
    stack_top:
```

```c
// kernel.c
void kmain() {
    // Kernel code here
    char* video = (char*)0xB8000;
    *video = 'H';
    *(video+1) = 0x0F;
    while(1);
}
```

### 18.3 Proyecto 3: JIT Compiler mínimo

```asm
; jit.asm - Compilador JIT mínimo para expresión aritmética
; Genera código máquina en memoria y lo ejecuta

section .data
    ; Código máquina para: mov rax, 42; ret
    jit_code db 0x48, 0xC7, 0xC0, 0x2A, 0x00, 0x00, 0x00, 0xC3
    ; 48 C7 C0 2A 00 00 00 = mov rax, 42
    ; C3 = ret

section .text
    global _start

_start:
    ; Hacer página ejecutable (mprotect)
    mov rax, 10             ; sys_mprotect
    mov rdi, jit_code
    and rdi, -4096          ; Alinear a página
    mov rsi, 4096           ; Tamaño
    mov rdx, 7              ; PROT_READ | PROT_WRITE | PROT_EXEC
    syscall

    ; Ejecutar código JIT
    call jit_code
    
    ; RAX = 42
    ; Exit
    mov rdi, rax
    mov rax, 60
    syscall
```

---

## 19. Referencias oficiales y recursos

### 19.1 Documentación oficial

| Recurso | URL | Descripción |
|---------|-----|-------------|
| **Intel SDM (Software Developer's Manual)** | https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html | **Referencia definitiva** (Vol 1-4) |
| **AMD64 Architecture Programmer's Manual** | https://www.amd.com/en/developer/amd64-architecture-programmers-manual.html | Especificación AMD64 |
| **NASM Manual** | https://www.nasm.us/doc/ | Documentación NASM |
| **GAS Manual** | https://sourceware.org/binutils/docs/as/ | GNU Assembler |
| **System V AMD64 ABI** | https://github.com/hjl-tools/x86-psABI/wiki/AMD64-ABI | Calling convention Linux/macOS |
| **Microsoft x64 Calling Convention** | https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention | Windows x64 |
| **Linux Syscall Table** | https://github.com/torvalds/linux/blob/master/arch/x86/entry/syscalls/syscall_64.tbl | Syscalls Linux |
| **OSDev Wiki** | https://wiki.osdev.org/ | Desarrollo de OS/kernel |

### 19.2 Libros recomendados

| Libro | Autor | Enfoque |
|-------|-------|---------|
| **Programming from the Ground Up** | Jonathan Bartlett | Gratis, intro Assembly Linux |
| **Assembly Language for x86 Processors** | Kip Irvine | Académico, completo (7th ed) |
| **Modern X86 Assembly Language Programming** | Daniel Kusswurm | SSE/AVX, optimización (2nd ed) |
| **The Art of Assembly Language** | Randall Hyde | HLA (High Level Assembly) |
| **Hacker's Delight** | Henry Warren | Bit tricks, aritmética |
| **Computer Systems: A Programmer's Perspective** | Bryant & O'Hallaron | CS:APP (Assembly en contexto) |

### 19.3 Recursos de aprendizaje

| Recurso | URL | Tipo |
|---------|-----|------|
| **OSDev Wiki** | https://wiki.osdev.org/ | Kernel dev, Assembly |
| **Felix Cloutier's x86 Reference** | https://www.felixcloutier.com/x86/ | Referencia instrucciones |
| **x86-64 Machine Code Reference** | https://www.agner.org/optimize/ | Optimización (Agner Fog) |
| **Compiler Explorer (Godbolt)** | https://godbolt.org/ | C/C++/Rust → Assembly |
| **Shell-Storm Shellcode Database** | http://shell-storm.org/shellcode/ | Shellcode examples |
| **Exploit Database** | https://www.exploit-db.com/ | Exploits, ROP gadgets |

### 19.4 Herramientas de análisis y RE

| Herramienta | URL | Uso |
|-------------|-----|-----|
| **Ghidra** | https://ghidra-sre.org/ | NSA RE framework (Java) |
| **IDA Pro** | https://hex-rays.com/ida-pro/ | Commercial RE (standard) |
| **Binary Ninja** | https://binary.ninja/ | Modern RE platform |
| **Radare2 / Cutter** | https://radare.org/ | Open source RE |
| **objdump / readelf** | GNU binutils | Basic analysis |
| **perf / VTune** | Linux / Intel | Profiling |

---

## Apéndice A: Referencia rápida x86-64 (NASM)

### Instrucciones comunes (one-liners)

```asm
; Data movement
mov dst, src
movzx dst, src    ; zero extend
movsx dst, src    ; sign extend
xchg dst, src
cmovcc dst, src   ; conditional move

; Arithmetic
add dst, src
sub dst, src
inc dst
dec dst
neg dst
imul dst, src     ; signed multiply
mul src           ; unsigned (RAX * src -> RDX:RAX)
idiv src          ; signed divide (RDX:RAX / src)
div src           ; unsigned divide
cqo               ; sign-extend RAX -> RDX:RAX

; Logic
and dst, src
or dst, src
xor dst, src
not dst
test dst, src
bt reg, bit

; Shifts/rotates
shl/sal dst, count
shr dst, count
sar dst, count
rol/ror/rcl/rcr dst, count

; Control flow
jmp label
jcc label         ; conditional jumps
call label
ret
loop label        ; RCX--; jnz
jecxz/jrcxz label ; jump if RCX=0

; Strings
movsb/movsw/movsd/movsq
stosb/stosw/stosd/stosq
scasb/scasw/scasd/scasq
cmpsb/cmpsw/cmpsd/cmpsq
lodsb/lodsw/lodsq
rep/repz/repnz

; FPU/SSE/AVX
addss/addsd/addps/addpd
mulss/mulsd/mulps/mulpd
sqrtss/sqrtsd/sqrtps/sqrtpd
movss/movsd/movaps/movups
cmpps/cmpss
shufps
```

### Syscalls Linux x86-64 (comunes)

```
0  read          1  write         2  open
3  close         9  mmap         10 mprotect
11 munmap        12 brk         13 rt_sigaction
22 pipe          32 dup         33 dup2
57 fork          59 execve      60 exit
61 wait4         62 kill        79 getcwd
85 chdir         89 mkdir       90 unlink
102 socket       103 connect    104 accept
105 sendto       106 recvfrom   107 sendmsg
202 futex        231 exit_group 270 accept4
271 epoll_create 272 epoll_ctl  273 epoll_wait
322 openat       323 mkdirat    324 mknodat
424 pidfd_open   426 move_mount 427 fsopen
```

### Registros (quick ref)

```
RAX RDX RCX RBX RSI RDI RBP RSP
R8  R9  R10 R11 R12 R13 R14 R15
EAX EDX ECX EBX ESI EDI EBP ESP
AX  DX  CX  BX  SI  DI  BP  SP
AL  DL  CL  BL  SIL DIL BPL SPL
AH  DH  CH  BH
RIP RFLAGS
XMM0-XMM15 (128-bit)
YMM0-YMM15 (256-bit, AVX)
ZMM0-ZMM31 (512-bit, AVX-512)
K0-K7 (opmask, AVX-512)
```

---

## Apéndice B: Checklist de código Assembly

- [ ] Sintaxis consistente (NASM Intel / GAS AT&T)
- [ ] Comentarios explicando lógica no obvia
- [ ] Registros preservados según calling convention
- [ ] Pila alineada a 16 bytes antes de CALL
- [ ] Shadow space (Windows) / Red zone (Linux) considerados
- [ ] Registros callee-saved guardados/restaurados (RBX, RBP, R12-R15)
- [ ] RDX limpiado antes de DIV / sign-extendido antes de IDIV (CQO)
- [ ] Instrucciones RIP-relativas para datos (PIE)
- [ ] Alineación de memoria (16/32 bytes para SSE/AVX)
- [ ] No memory-to-memory MOV (usar registro intermedio)
- [ ] Uso de XOR REG, REG para cero (más corto que MOV REG, 0)
- [ ] LEA para aritmética simple (no afecta flags)
- [ ] CMOVcc en lugar de branches simples
- [ ] Loop unrolling en hot paths
- [ ] Prefetch en loops de memoria
- [ ] Instrucciones AVX/SSE con VEX prefix (vex.128/256)
- [ ] VZEROUPPER / VZEROALL tras código AVX antes de código SSE/legacy
- [ ] Syscall numbers correctos para OS/arch
- [ ] Stack canary / CET / CFI si aplica
- [ ] No null bytes en shellcode
- [ ] Position-independent code (PIC/PIE)
- [ ] Metadata DWARF para debugging
- [ ] `.note.GNU-stack` para NX stack
- [ ] Versionado de símbolos si librería compartida

---

*Fin de la Guía Completa de Assembly (x86-64)*  
**Versión:** 1.0 (noviembre 2026)  
**Arquitectura:** x86-64 (AMD64)  
**Sintaxis principal:** NASM (Intel)  
**Licencia:** Material educativo independiente. Consultar manuales de Intel/AMD para especificaciones definitivas.