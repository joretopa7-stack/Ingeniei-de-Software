![Logotipo de C](https://upload.wikimedia.org/wikipedia/commons/1/19/C_Logo.png)

# Guía completa de C

**Versión objetivo:** C23 (ISO/IEC 9899:2024)  
**Implementaciones de referencia:** GCC 14, Clang 18, MSVC 19.40  
**Fecha de referencia:** 18 de noviembre de 2026  
**Nivel:** progresivo, desde fundamentos hasta sistemas avanzados  
**Propósito:** material de estudio y consulta técnica para construir, probar y mantener software en C.

> La versión C23 fue publicada como estándar internacional en octubre de 2024. Los compiladores principales (GCC 14+, Clang 18+, MSVC 19.40+) implementan la mayoría de sus características. Si consultas esta guía después de la fecha de referencia, verifica el estado de implementación en tu compilador objetivo [1][2]. La imagen enlazada es el logotipo común de C; al ser un recurso remoto, su visualización depende del visor Markdown.

## Índice

1. [Fundamentos y características del lenguaje C](#1-fundamentos-y-características-del-lenguaje-c)
2. [Instalación, compiladores y herramientario](#2-instalación-compiladores-y-herramientario)
3. [Sintaxis y semántica](#3-sintaxis-y-semántica)
4. [Tipos de datos y sistema de tipos](#4-tipos-de-datos-y-sistema-de-tipos)
5. [Variables, constantes y operadores](#5-variables-constantes-y-operadores)
6. [Control de flujo](#6-control-de-flujo)
7. [Funciones y modularidad](#7-funciones-y-modularidad)
8. [Punteros y aritmética de punteros](#8-punteros-y-aritmética-de-punteros)
9. [Gestión de memoria](#9-gestión-de-memoria)
10. [Estructuras de datos y tipos compuestos](#10-estructuras-de-datos-y-tipos-compuestos)
11. [Entrada/Salida y archivos](#11-entradasalida-y-archivos)
12. [Preprocesador y compilación](#12-preprocesador-y-compilación)
13. [Manejo de errores y depuración](#13-manejo-de-errores-y-depuración)
14. [Concurrencia y hilos (C11/C23)](#14-concurrencia-y-hilos-c11c23)
15. [Seguridad y comportamiento indefinido](#15-seguridad-y-comportamiento-indefinido)
16. [Buenas prácticas y convenciones](#16-buenas-prácticas-y-convenciones)
17. [Herramientas de análisis y calidad](#17-herramientas-de-análisis-y-calidad)
18. [Ejemplos prácticos explicados paso a paso](#18-ejemplos-prácticos-explicados-paso-a-paso)
19. [Mini proyectos](#19-mini-proyectos)
20. [Referencias oficiales y recursos](#20-referencias-oficiales-y-recursos)

---

## 1. Fundamentos y características del lenguaje C

### 1.1 Qué es C y para qué fue creado

C es un lenguaje de programación de propósito general, imperativo y de tipado estático, diseñado en 1972 por **Dennis Ritchie** en los laboratorios Bell (AT&T) para reescribir el sistema operativo **Unix**. Su diseño persigue:

- **Eficiencia**: mapeo cercano a instrucciones de máquina
- **Portabilidad**: mismo código compila en distintas arquitecturas
- **Control bajo nivel**: acceso directo a memoria, registros, E/S
- **Simplicidad**: núcleo pequeño, biblioteca estándar reducida

C no tiene *runtime* pesado, recolector de basura, sistema de objetos nativo ni gestión automática de memoria. El programador decide *qué*, *cuándo* y *cómo* sucede cada operación.

### 1.2 Historia y evolución

| Año | Hito | Importancia |
|-----|------|-------------|
| **1972** | Creación en Bell Labs | Lenguaje para reescribir Unix en PDP-11 |
| **1978** | *The C Programming Language* (K&R) | Primera especificación *de facto*; sintaxis clásica |
| **1989/1990** | **C89/C90** (ANSI X3.159 / ISO 9899:1990) | Primer estándar internacional; base portable durante décadas |
| **1999** | **C99** (ISO 9899:1999) | `inline`, `restrict`, VLA, `<stdint.h>`, `<stdbool.h>`, `//` comentarios, declaraciones mezcladas, literales compuestos |
| **2011** | **C11** (ISO 9899:2011) | Hilos (`<threads.h>`), atómicos (`<stdatomic.h>`), `_Generic`, `_Static_assert`, `_Alignas`, `_Noreturn`, bounds-checking interfaces (Anexo K) |
| **2018** | **C17/C18** (ISO 9899:2018) | Correcciones de defectos; sin nuevas características |
| **2024** | **C23** (ISO 9899:2024) | `typeof`, `constexpr`, atributos `[[...]]`, `nullptr`, `bool`/`true`/`false` como palabras clave, `auto` (inferencia), `#embed`, `u8` prefix, mejoras en `<stdint.h>`, eliminación de funciones obsoletas (`gets`) |

> **Nota:** C23 es el estándar actual. Los compiladores modernos implementan subconjuntos crecientes. GCC 14 y Clang 18 tienen soporte amplio; MSVC 19.40 avanza en conformidad. Usa `-std=c23` (GCC/Clang) o `/std:c23` (MSVC) para habilitarlo.

### 1.3 Características principales

| Característica | Descripción |
|----------------|-------------|
| **Tipado estático** | Tipos conocidos en compilación; comprobación de tipos en asignaciones y llamadas |
| **Memoria manual** | `malloc`/`free`, `calloc`, `realloc`; sin GC; *ownership* explícito |
| **Punteros** | Direcciones de memoria como valores de primera clase; aritmética de punteros |
| **Preprocesador** | `#include`, `#define`, `#if`... compilación condicional, macros |
| **Modelo de compilación** | Unidades de traducción separadas → enlazador; sin módulos nativos (hasta C23 sin módulos formales) |
| **Comportamiento indefinido (UB)** | Ciertas operaciones (desbordamiento signed, uso después de `free`, desreferencia `NULL`) no tienen comportamiento especificado; el compilador puede asumir que no ocurren |
| **Biblioteca estándar pequeña** | `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<math.h>`, `<time.h>`, `<stdint.h>`, `<stdbool.h>`, `<threads.h>`, `<stdatomic.h>`, etc. |

### 1.4 Casos de uso típicos

- **Sistemas operativos**: kernels, drivers, subsistemas (Linux, Windows, *BSD, macOS)
- **Embebidos**: microcontroladores, firmware, *bare metal*, RTOS
- **Infraestructura**: bases de datos (PostgreSQL, SQLite), servidores web (nginx, Apache), compiladores (GCC, LLVM), intérpretes (CPython, Lua)
- **Alto rendimiento**: HPC, computación científica, motores de juegos, criptografía
- **Capa de interoperabilidad**: FFI, bindings, *wrappers* C-API para otros lenguajes

### 1.5 Primer programa

```c
/* hola.c - Programa mínimo en C */
#include <stdio.h>

int main(void) {
    puts("¡Hola, C!");
    return 0;
}
```

**Compilación y ejecución:**

```bash
# GCC
gcc -std=c23 -Wall -Wextra -pedantic -O2 hola.c -o hola
./hola

# Clang
clang -std=c23 -Wall -Wextra -pedantic -O2 hola.c -o hola
./hola

# MSVC
cl /std:c23 /W4 hola.c
hola.exe
```

**Salida:**
```
¡Hola, C!
```

**Explicación:**
- `#include <stdio.h>`: declara `puts` (y `printf`, `getchar`, etc.)
- `int main(void)`: punto de entrada; `void` indica que no toma parámetros
- `puts("...")`: escribe cadena + `\n` en `stdout`; retorna no-negativo si éxito
- `return 0`: código de salida `EXIT_SUCCESS` (definido en `<stdlib.h>`)

---

## 2. Instalación, compiladores y herramientario

### 2.1 Compiladores principales

| Compilador | Plataformas | Estándar C23 | Notas |
|------------|-------------|--------------|-------|
| **GCC** (gnu.org/software/gcc) | Linux, macOS, Windows (MinGW/MSYS2), *BSD | 14+ amplio | Referencia GNU; `-std=c23` |
| **Clang** (clang.llvm.org) | Linux, macOS, Windows, *BSD | 18+ amplio | Diagnósticos excelentes; `-std=c23` |
| **MSVC** (Visual Studio) | Windows | 19.40+ parcial | `/std:c23`; mejor en Windows nativo |
| **TinyCC** (tinycc.org) | Linux, Windows | C99 mayormente | Compilación ultra-rápida, binarios pequeños |
| **Zig CC** (ziglang.org) | Multiplataforma | C11+ | `zig cc`; *cross-compilation* trivial |

### 2.2 Instalación por sistema operativo

#### Linux (Debian/Ubuntu/Fedora/Arch)

```bash
# Debian/Ubuntu
sudo apt update && sudo apt install build-essential gcc-14 clang-18 gdb valgrind

# Fedora
sudo dnf install gcc clang gdb valgrind

# Arch
sudo pacman -S base-devel gcc clang gdb valgrind
```

Verificar:
```bash
gcc --version      # Debe mostrar 14.x
clang --version    # Debe mostrar 18.x
```

#### macOS

```bash
# Xcode Command Line Tools (incluye Clang)
xcode-select --install

# GCC vía Homebrew (más actual)
brew install gcc llvm gdb

# Verificar
clang --version    # Apple Clang (basado en LLVM upstream)
gcc-14 --version   # GCC real desde Homebrew
```

> **Nota:** El `gcc` por defecto en macOS suele ser un symlink a Clang. Usa `gcc-14` para GCC real.

#### Windows

**Opción A: MSVC (Visual Studio / Build Tools)**
- Instala "Desktop development with C++" desde Visual Studio Installer
- Usa "Developer Command Prompt" o "Developer PowerShell"
- `cl /std:c23 /W4 archivo.c`

**Opción B: GCC/Clang vía MSYS2 (recomendado para portabilidad)**
```powershell
# En terminal MSYS2 UCRT64
pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-clang mingw-w64-ucrt-x86_64-gdb mingw-w64-ucrt-x86_64-valgrind
```

**Opción C: WSL2 (Linux real en Windows)**
```bash
# En WSL2 (Ubuntu/Debian)
sudo apt update && sudo apt install build-essential gcc-14 clang-18 gdb valgrind
```

### 2.3 Sistema de construcción: CMake

CMake es el estándar *de facto* para proyectos C multiplataforma.

**`CMakeLists.txt` mínimo:**
```cmake
cmake_minimum_required(VERSION 3.20)
project(mi_proyecto LANGUAGES C)

set(C_STANDARD 23)
set(C_STANDARD_REQUIRED ON)
set(C_EXTENSIONS OFF)

# Opciones de advertencia según compilador
if(MSVC)
    add_compile_options(/W4 /WX)
else()
    add_compile_options(-Wall -Wextra -Wpedantic -Werror=implicit-function-declaration)
endif()

add_executable(mi_app src/main.c)

# Para instalar
install(TARGETS mi_app DESTINATION bin)
```

**Construcción:**
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/mi_app
```

### 2.4 Herramientas esenciales

| Herramienta | Propósito | Instalación |
|-------------|-----------|-------------|
| **GDB** | Depurador interactivo | `gdb` (incluido en build-essential/MSYS2) |
| **Valgrind** | Análisis memoria (leaks, invalid reads, race conditions) | `valgrind` (Linux/macOS/WSL; no Windows nativo) |
| **AddressSanitizer (ASan)** | Detección errores memoria en compilación | `-fsanitize=address -g` (GCC/Clang) |
| **ThreadSanitizer (TSan)** | Data races en hilos | `-fsanitize=thread -g` |
| **UndefinedBehaviorSanitizer (UBSan)** | UB en tiempo de ejecución | `-fsanitize=undefined -g` |
| **cppcheck** | Análisis estático | `cppcheck --enable=all --std=c23 src/` |
| **Clang Static Analyzer** | Análisis estático profundo | `scan-build cmake --build build` |
| **Compile Commands** | Base de datos para LSP/IDE | `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON` |
| **clang-format** | Formateo automático | `clang-format -i archivo.c` |
| **include-what-you-use** | Limpieza de includes | `include-what-you-use archivo.c` |

### 2.5 IDEs y editores recomendados

| Entorno | Soporte C | Configuración clave |
|---------|-----------|---------------------|
| **VS Code** | Excelente (extensión *C/C++* de Microsoft + *clangd*) | `compile_commands.json` + `clangd` LSP |
| **CLion** | Excelente (CMake nativo, analizador propio) | Proyecto CMake directo |
| **Visual Studio** | Nativo MSVC, CMake | "Open Folder" con CMakeLists.txt |
| **Neovim/Vim** | Excelente (LSP *clangd*, *ccls*) | `nvim-lspconfig` + `clangd` |
| **Emacs** | Excelente (LSP *clangd*, *eglot*) | `lsp-mode` + `clangd` |

---

## 3. Sintaxis y semántica

### 3.1 Estructura de un programa C

Un programa C consta de **unidades de traducción** (archivos `.c` + headers incluidos). Cada unidad se compila independientemente a un archivo objeto (`.o` / `.obj`), y el enlazador los une en el ejecutable final.

```c
/* main.c */
#include <stdio.h>      // Inclusión de cabecera estándar
#include "mis_tipos.h"  // Inclusión de cabecera propia (comillas = ruta relativa)

/* Declaraciones globales (variables estáticas, funciones) */
static int contador = 0;  // Linkage interno: solo visible en esta TU

int main(void) {          // Función principal: punto de entrada
    extern void saludar(void);  // Declaración externa (definida en otro .c)
    saludar();
    return 0;
}
```

### 3.2 Léxico: tokens

C reconoce estas categorías de tokens:

| Categoría | Ejemplos |
|-----------|----------|
| **Palabras clave** (C23) | `auto`, `break`, `case`, `const`, `constexpr`, `continue`, `default`, `do`, `double`, `else`, `enum`, `extern`, `false`, `float`, `for`, `goto`, `if`, `inline`, `int`, `long`, `nullptr`, `register`, `restrict`, `return`, `short`, `signed`, `sizeof`, `static`, `struct`, `switch`, `thread_local`, `true`, `typedef`, `typeof`, `typeof_unqual`, `union`, `unsigned`, `void`, `volatile`, `while`, `_Alignas`, `_Alignof`, `_Atomic`, `_BitInt`, `_Bool`, `_Complex`, `_Decimal128`, `_Decimal32`, `_Decimal64`, `_Generic`, `_Imaginary`, `_Noreturn`, `_Static_assert`, `_Thread_local` |
| **Identificadores** | `variable`, `_privado`, `MiTipo`, `funcion1`, `CONSTANTE` |
| **Literales** | `42`, `3.14`, `0xFF`, `'a'`, `"texto"`, `u8"UTF-8"` |
| **Operadores** | `+`, `-`, `*`, `/`, `%`, `++`, `--`, `==`, `!=`, `<`, `>`, `<=`, `>=`, `&&`, `||`, `!`, `&`, `\|`, `^`, `~`, `<<`, `>>`, `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `\|=`, `^=`, `<<=`, `>>=`, `->`, `.`, `,`, `?:`, `sizeof`, `_Alignof` |
| **Puntuación** | `{`, `}`, `[`, `]`, `(`, `)`, `;`, `:`, `...`, `#`, `##` |

### 3.3 Comentarios

```c
// Comentario de línea (C99/C23)

/* Comentario de bloque
   multilínea
   /* NO se anidan en C estándar */ */

/** Comentario de documentación (Doxygen) */
```

### 3.4 Sensibilidad a mayúsculas/minúsculas

C **distingue** mayúsculas y minúsculas: `variable`, `Variable` y `VARIABLE` son identificadores distintos.

### 3.5 Expresiones vs. sentencias

- **Expresión**: produce un valor y puede tener efectos laterales. Ej: `x + y`, `a = 5`, `func()`.
- **Sentencia**: acción que no produce valor (o se descarta). Terminada por `;`. Ej: `x = 5;`, `if (...) ...`, `return 0;`.

```c
x = 5;           // Sentencia de expresión (asignación)
5 + 3;           // Sentencia de expresión (valor descartado)
if (x > 0) ...   // Sentencia de selección
while (x--) ...  // Sentencia de iteración
return x;        // Sentencia de salto
```

### 3.6 Alcance (scope) y enlace (linkage)

| Ámbito | Palabra clave | Visibilidad | Duración |
|--------|---------------|-------------|----------|
| **Bloque** | (ninguna) | Desde declaración hasta `}` del bloque | Automática (stack) |
| **Archivo** | `static` (fuera de funciones) | Toda la unidad de traducción | Estática (programa) |
| **Programa** | `extern` (por defecto en funciones/variables globales) | Todo el programa (todas las TUs) | Estática (programa) |
| **Función** | `static` (dentro de función) | Solo dentro de la función | Estática (programa) |

```c
// archivo1.c
int global = 10;           // Enlace externo (por defecto)
static int solo_este = 20; // Enlace interno

// archivo2.c
extern int global;         // Declaración: usa el global de archivo1.c
// int solo_este;          // ERROR: enlace interno, no visible aquí
```

---

## 4. Tipos de datos y sistema de tipos

### 4.1 Modelo de tipos

C tiene un **sistema de tipos estático, nominal y débil en conversiones implícitas**. No hay herencia, polimorfismo ni genéricos nativos (salvo `_Generic` en C11 y `typeof` en C23).

**Categorías fundamentales:**

1. **Tipos enteros** (signed/unsigned, varias anchuras)
2. **Tipos de punto flotante** (`float`, `double`, `long double`, `_Decimal*`)
3. **Tipos complejos** (`_Complex`, `_Imaginary`)
4. **Tipo booleano** (`bool` / `_Bool` desde C23 como palabra clave)
5. **Tipos derivados**: punteros, arrays, funciones, estructuras, uniones, tipos atómicos
6. **`void`**: tipo incompleto, ausencia de valor

### 4.2 Tipos enteros estándar

| Tipo | Ancho mínimo | Rango típico (2's complement) | Cabecera para ancho exacto |
|------|--------------|-------------------------------|----------------------------|
| `signed char` / `unsigned char` | 8 bits | -128..127 / 0..255 | `<stdint.h>`: `int8_t`, `uint8_t` |
| `short` / `unsigned short` | 16 bits | -32768..32767 / 0..65535 | `int16_t`, `uint16_t` |
| `int` / `unsigned int` | 16 bits | -32768..32767 / 0..65535 | `int32_t`*, `uint32_t`* |
| `long` / `unsigned long` | 32 bits | -2^31..2^31-1 / 0..2^32-1 | `int64_t`†, `uint64_t`† |
| `long long` / `unsigned long long` | 64 bits | -2^63..2^63-1 / 0..2^64-1 | `int64_t`, `uint64_t` |

* En LP64 (Linux/macOS 64-bit): `long` = 64 bits, `int` = 32 bits  
† En LLP64 (Windows 64-bit): `long` = 32 bits, `long long` = 64 bits

> **Regla de oro:** Usa `<stdint.h>` (`int32_t`, `uint64_t`, `intptr_t`, `size_t`, `ptrdiff_t`) para código portable. Evita asumir anchos de `int`/`long`.

### 4.3 Tipos de punto flotante

| Tipo | Precisión típica (IEEE 754) | Rango aprox. |
|------|-----------------------------|--------------|
| `float` | binary32 (24 bits mantisa) | ±1.2e-38 .. ±3.4e38 |
| `double` | binary64 (53 bits mantisa) | ±2.2e-308 .. ±1.8e308 |
| `long double` | binary80 (x86) / binary128 (AArch64/Power) | Extendido |
| `_Decimal32/64/128` | Decimal IEEE 754-2008 | Financiero/exacto |

### 4.4 `bool`, `true`, `false` (C23)

Desde C23, `bool`, `true`, `false` son **palabras clave** (antes macros en `<stdbool.h>`). `_Bool` sigue existiendo como tipo subyacente.

```c
#include <stdbool.h>  // Aún recomendado para compatibilidad

bool activo = true;
bool vacio = false;

if (activo) { ... }
```

### 4.5 `nullptr` (C23)

C23 introduce `nullptr` como palabra clave de tipo `nullptr_t` (definido en `<stddef.h>`), distinguible de `0` y `NULL`.

```c
void *ptr = nullptr;      // Correcto: puntero nulo tipado
int *p = nullptr;         // Correcto
// int x = nullptr;       // ERROR: no es entero
```

`NULL` (macro, típicamente `(void*)0` o `0`) sigue funcionando pero `nullptr` es preferible en código nuevo.

### 4.6 `auto` inferencia de tipo (C23)

`auto` deduce el tipo del inicializador (similar a C++11). **No** deduce referencias ni `const` automáticamente.

```c
auto x = 42;           // int
auto y = 3.14;         // double
auto p = malloc(100);  // void* (implícito)
auto *q = p;           // void* (explícito con *)
// auto z;              // ERROR: requiere inicializador
```

### 4.7 `typeof` y `typeof_unqual` (C23)

Obtiene el tipo de una expresión **en tiempo de compilación**.

```c
int x = 10;
typeof(x) y = 20;              // int
typeof(3.14) z = 2.71;         // double
typeof(x + 1.0) w = 0;         // double (promoción usual)

const int c = 5;
typeof(c) a = 1;               // const int
typeof_unqual(c) b = 2;        // int (sin const)
```

Útil en macros genéricas y código genérico.

### 4.8 `_BitInt(N)` y `_BitInt` (C23)

Enteros de anchura arbitraria (constante en compilación).

```c
_BitInt(24) pequeño = 0xFFFFFF;    // 24 bits signed
unsigned _BitInt(12) flags = 0xFFF; // 12 bits unsigned
_BitInt(65) grande = 1;             // 65 bits (más que long long)
```

### 4.9 Calificadores de tipo

| Calificador | Significado |
|-------------|-------------|
| `const` | Solo lectura tras inicialización (no convierte en constante de compilación salvo `constexpr`) |
| `volatile` | Valor puede cambiar externamente (hardware, señales, hilos); no optimizar accesos |
| `restrict` | (Punteros) El puntero es la única forma de acceder al objeto; habilita optimizaciones agresivas |
| `_Atomic` | (C11) Accesos atómicos; requiere `<stdatomic.h>` |

```c
const int LIMITE = 100;           // Valor fijo
volatile uint32_t *registro = (uint32_t*)0x40001000; // Registro hardware
void copiar(int *restrict dst, const int *restrict src, size_t n); // Sin aliasing
_Atomic int contador = 0;         // Acceso atómico (C11)
```

### 4.10 Conversiones y promociones

C realiza **promociones enteras** y **conversiones usuales** implícitas:

1. **Promoción entera**: `char`, `short`, `_BitInt(N)` → `int` (o `unsigned int` si no cabe)
2. **Promoción flotante**: `float` → `double` en expresiones variádicas y sin prototipo
3. **Conversiones usuales**: en operadores binarios, el tipo "menor" se convierte al "mayor" (rank: `long double` > `double` > `float` > `unsigned long long` > `long long` > `unsigned long` > `long` > `unsigned int` > `int`)

**Casting explícito:** `(tipo)expresión`. Úsalo con precaución; oculta errores de diseño.

```c
int a = 10, b = 3;
double resultado = (double)a / b;  // 3.333... (cast fuerza división flotante)
```

---

## 5. Variables, constantes y operadores

### 5.1 Declaración e inicialización

```c
// Declaración simple
int x;              // Valor indeterminado (basura) si automática
int y = 0;          // Inicialización
int z = { 0 };      // Inicialización con llaves (C23: también para escalares)

// Múltiples
int a = 1, b = 2, c;

// Constantes de compilación (C23)
constexpr int MAX = 100;        // Constante de tiempo de compilación
constexpr double PI = 3.14159;  // Requiere inicializador constante

// Estática local: inicializada una vez, persiste entre llamadas
void contador(void) {
    static int cuenta = 0;  // Inicializado a 0 implícitamente
    printf("%d\n", ++cuenta);
}
```

### 5.2 Variables automáticas vs. estáticas vs. asignadas dinámicamente

| Clase de almacenamiento | Palabra clave | Duración | Ámbito | Inicialización por defecto |
|-------------------------|---------------|----------|--------|----------------------------|
| **Automática** | `auto` (implícito) | Bloque | Bloque | Indeterminada |
| **Estática local** | `static` | Programa | Bloque | Cero/`NULL` |
| **Estática global** | `static` (fuera de fn) | Programa | Archivo | Cero/`NULL` |
| **Externa global** | `extern` (definición) | Programa | Programa | Cero/`NULL` |
| **Dinámica** | `malloc`/`calloc`/`realloc` | Manual (`free`) | Puntero | `malloc`: indeterminada; `calloc`: cero |

### 5.3 Operadores (precedencia y asociatividad)

De mayor a menor precedencia:

| Prec. | Operadores | Asociatividad | Descripción |
|-------|------------|---------------|-------------|
| 1 | `()` `[]` `->` `.` | Izq → Der | Llamada, subíndice, acceso miembro |
| 2 | `++` `--` `+` `-` `!` `~` `*` `&` `sizeof` `_Alignof` `(cast)` | Der → Izq | Post/pre-fijo, unarios, indireccion, dirección, tamaño, cast |
| 3 | `*` `/` `%` | Izq → Der | Multiplicativos |
| 4 | `+` `-` | Izq → Der | Aditivos |
| 5 | `<<` `>>` | Izq → Der | Desplazamiento |
| 6 | `<` `<=` `>` `>=` | Izq → Der | Relacionales |
| 7 | `==` `!=` | Izq → Der | Igualdad |
| 8 | `&` | Izq → Der | AND bit a bit |
| 9 | `^` | Izq → Der | XOR bit a bit |
| 10 | `\|` | Izq → Der | OR bit a bit |
| 11 | `&&` | Izq → Der | AND lógico (cortocircuito) |
| 12 | `\|\|` | Izq → Der | OR lógico (cortocircuito) |
| 13 | `?:` | Der → Izq | Condicional ternario |
| 14 | `=` `+=` `-=` `*=` `/=` `%=` `&=` `\|=` `^=` `<<=` `>>=` | Der → Izq | Asignación |
| 15 | `,` | Izq → Der | Coma (secuencia) |

> **Nota:** `sizeof` y `_Alignof` son operadores unarios de precedencia 2, no funciones. `sizeof tipo` requiere paréntesis: `sizeof(int)`. `sizeof expresión` no los requiere: `sizeof x`.

### 5.4 Operadores bit a bit

```c
uint8_t a = 0b1010;  // 10
uint8_t b = 0b1100;  // 12

a & b   // 0b1000 (8)  - AND
a | b   // 0b1110 (14) - OR
a ^ b   // 0b0110 (6)  - XOR
~a      // 0b0101 (5)  - NOT (en 8 bits)
a << 1  // 0b0100 (4)  - Shift izq (multiplica x2)
a >> 1  // 0b0101 (5)  - Shift der (divide x2, signed = aritmético)
```

**Patrones comunes:**
```c
// Test bit n
#define TEST_BIT(x, n)   ((x) & (1u << (n)))

// Set bit n
#define SET_BIT(x, n)    ((x) |= (1u << (n)))

// Clear bit n
#define CLEAR_BIT(x, n)  ((x) &= ~(1u << (n)))

// Toggle bit n
#define TOGGLE_BIT(x, n) ((x) ^= (1u << (n)))
```

---

## 6. Control de flujo

### 6.1 Selección: `if`, `else`, `switch`

```c
// if-else
if (condicion) {
    // ...
} else if (otra) {
    // ...
} else {
    // ...
}

// switch (C23: case ranges con ... )
switch (valor) {
    case 1:
    case 2:
        // ...
        break;
    case 3 ... 10:   // Rango inclusivo (extensión GNU, C23 no lo estandariza aún)
        // ...
        break;
    default:
        // ...
}

// switch con expresión (C23: no hay pattern matching como Rust)
```

> **Advertencia:** `switch` solo acepta tipos enteros. No hay `switch` sobre strings ni floats.

### 6.2 Iteración: `for`, `while`, `do-while`

```c
// for clásico
for (size_t i = 0; i < n; ++i) {
    // ...
}

// for con declaración en inicializador (C99)
for (int i = 0; i < 10; ++i) { }

// while
while (condicion) {
    // ...
}

// do-while (ejecuta al menos una vez)
do {
    // ...
} while (condicion);

// Bucle infinito idiomático
for (;;) { }
while (1) { }
```

**Control de bucles:**
- `break`: sale del bucle/más interno `switch`
- `continue`: salta a la siguiente iteración
- `goto`: salto incondicional (usar con extrema parsimonia)

### 6.3 `goto` y etiquetas

```c
// Único uso legítimo: salida múltiple anidada / cleanup
int funcion(void) {
    recurso_t *r1 = adquirir();
    if (!r1) return -1;
    
    recurso_t *r2 = adquirir();
    if (!r2) { liberar(r1); return -1; }
    
    if (operacion_risky()) goto error;
    
    liberar(r2);
    liberar(r1);
    return 0;
    
error:
    liberar(r2);
    liberar(r1);
    return -1;
}
```

---

## 7. Funciones y modularidad

### 7.1 Declaración y definición

```c
// Declaración (prototipo) - en header .h
int sumar(int a, int b);

// Definición - en .c
int sumar(int a, int b) {
    return a + b;
}

// Función sin parámetros: usar void
void saludar(void) { puts("Hola"); }

// Función variádica (printf-style)
#include <stdarg.h>
void log_msg(const char *fmt, ...) {
    va_list args;
    va_start(args, fmt);
    vprintf(fmt, args);
    va_end(args);
}
```

### 7.2 Parámetros: paso por valor

**C siempre pasa por valor.** Para modificar el argumento, pasa un puntero.

```c
void duplicar(int x) { x *= 2; }           // No afecta al original
void duplicar_ptr(int *x) { *x *= 2; }     // Afecta al original

int main(void) {
    int a = 5;
    duplicar(a);       // a sigue siendo 5
    duplicar_ptr(&a);  // a ahora es 10
}
```

### 7.3 `restrict` (C99) en parámetros

```c
// Le dice al compilador: src y dst no se solapan
void copiar(int *restrict dst, const int *restrict src, size_t n) {
    for (size_t i = 0; i < n; ++i) dst[i] = src[i];
}
```

### 7.4 `inline` y `static inline`

```c
// En header: static inline evita símbolos duplicados en cada TU
static inline int max(int a, int b) {
    return a > b ? a : b;
}

// inline (sin static): definición en un .c, declaración en header
inline int min(int a, int b);  // Declaración en header
// En un .c:
inline int min(int a, int b) { return a < b ? a : b; }
```

### 7.5 `_Noreturn` (C11) / `[[noreturn]]` (C23)

```c
#include <stdnoreturn.h>

_Noreturn void abortar(const char *msg) {
    fprintf(stderr, "FATAL: %s\n", msg);
    exit(EXIT_FAILURE);
}

// C23 atributo estándar
[[noreturn]] void fallar(const char *msg);
```

### 7.6 `_Generic` (C11): selección por tipo en compilación

```c
#include <stdio.h>

#define IMPRIMIR(x) _Generic((x), \
    int: imprimir_int, \
    double: imprimir_double, \
    const char*: imprimir_str, \
    default: imprimir_desconocido \
)(x)

void imprimir_int(int x) { printf("int: %d\n", x); }
void imprimir_double(double x) { printf("double: %f\n", x); }
void imprimir_str(const char *s) { printf("str: %s\n", s); }
void imprimir_desconocido(void *p) { printf("desconocido: %p\n", p); }

int main(void) {
    IMPRIMIR(42);
    IMPRIMIR(3.14);
    IMPRIMIR("hola");
}
```

---

## 8. Punteros y aritmética de punteros

### 8.1 Fundamentos

Un **puntero** almacena la dirección de memoria de un objeto.

```c
int x = 42;
int *p = &x;      // p apunta a x
*p = 10;          // Desreferencia: modifica x
printf("%d\n", x); // 10
```

### 8.2 Tipos de punteros

| Tipo | Uso |
|------|-----|
| `T *` | Puntero a `T` |
| `void *` | Puntero genérico (sin tipo); convierte implícitamente a/desde cualquier `T*` |
| `const T *` | Puntero a `T` constante (dato no modificable) |
| `T *const` | Puntero constante a `T` (puntero no modificable) |
| `const T *const` | Puntero constante a `T` constante |
| `T **` | Puntero a puntero (matrices dinámicas, salida de funciones) |
| `void (*)(void)` | Puntero a función |

### 8.3 Aritmética de punteros

```c
int arr[5] = {10, 20, 30, 40, 50};
int *p = arr;        // p apunta a arr[0]

p + 1    // Dirección de arr[1] (avanza sizeof(int) bytes)
p[2]     // Equivalente a *(p + 2) = 30
p++      // Avanza al siguiente int
p--      // Retrocede
p2 - p1  // Diferencia en elementos (tipo ptrdiff_t)
```

**Reglas:**
- Solo válida dentro del **mismo array** (o uno pasado al final)
- `p + n` donde `n` es entero
- `p - q` da `ptrdiff_t` (signed)
- Comparación `==`, `!=`, `<`, `>`, `<=`, `>=` solo válida dentro del mismo array

### 8.4 Punteros a funciones

```c
int sumar(int a, int b) { return a + b; }
int restar(int a, int b) { return a - b; }

int (*operacion)(int, int) = sumar;  // Declaración
operacion = restar;                   // Reasignación

int resultado = operacion(10, 5);    // Llamada: 5
```

**Uso típico:** callbacks, tablas de dispatch, máquinas de estados.

```c
typedef int (*operacion_t)(int, int);

operacion_t tabla[] = { sumar, restar, NULL };

for (operacion_t *op = tabla; *op; ++op) {
    printf("%d\n", (*op)(3, 2));
}
```

### 8.5 Punteros y arrays: equivalencias y diferencias

```c
int arr[3] = {1, 2, 3};
int *p = arr;

arr[i]    // *(arr + i)
p[i]      // *(p + i)
&arr[0]   // == arr (en la mayoría de contextos, decae a puntero)
sizeof(arr) // 3 * sizeof(int) = 12 (en este ámbito)
sizeof(p)   // sizeof(int*) = 8 (en 64-bit)
```

**Diferencia clave:** `arr` no es un lvalue modificable; `p` sí lo es.

---

## 9. Gestión de memoria

### 9.1 Modelo de memoria en C

```
+-------------------------+  Direcciones altas
| Stack (automático)      |  Variables locales, frames de llamada
|   ↓ crece hacia abajo   |
|                         |
|   ↑ crece hacia arriba  |
| Heap (dinámico)         |  malloc/free, arena del allocator
+-------------------------+  Direcciones bajas
| BSS / Data (estático)   |  Globales, static
| Text (código)           |  Instrucciones
```

### 9.2 Asignación dinámica: `<stdlib.h>`

| Función | Descripción |
|---------|-------------|
| `void *malloc(size_t size)` | Asigna `size` bytes **sin inicializar** |
| `void *calloc(size_t nmemb, size_t size)` | Asigna `nmemb * size` bytes **inicializados a 0** |
| `void *realloc(void *ptr, size_t size)` | Redimensiona bloque; puede moverlo |
| `void free(void *ptr)` | Libera bloque asignado por malloc/calloc/realloc |
| `void *aligned_alloc(size_t alignment, size_t size)` | (C17) Asigna con alineación específica |

### 9.3 Patrones correctos

```c
// 1. Comprobar retorno SIEMPRE
int *arr = malloc(n * sizeof(int));
if (!arr) { perror("malloc"); return EXIT_FAILURE; }

// 2. calloc para cero-inicialización segura (evita overflow en n*size)
int *arr = calloc(n, sizeof(int));
if (!arr) { /* error */ }

// 3. realloc: usar variable temporal para no perder puntero original
void *tmp = realloc(ptr, nuevo_tamano);
if (!tmp) { /* error: ptr sigue válido */ }
ptr = tmp;

// 4. free: solo punteros devueltos por malloc/calloc/realloc
free(ptr);
ptr = NULL;  // Buena práctica: evita use-after-free

// 5. aligned_alloc para SIMD, hardware, caches
double *buf = aligned_alloc(64, 1024 * sizeof(double)); // 64-byte aligned
```

### 9.4 Errores comunes de memoria

| Error | Descripción | Consecuencia |
|-------|-------------|--------------|
| **Use-after-free** | Acceder a memoria tras `free` | UB, corrupción, crash |
| **Double free** | `free` dos veces el mismo puntero | UB, corrupción heap |
| **Memory leak** | Olvidar `free` | Agotamiento memoria |
| **Buffer overflow** | Escribir fuera de límites asignados | UB, corrupción, seguridad |
| **Use of uninitialized** | Leer `malloc` sin inicializar | Valores basura, UB si puntero |
| **Invalid free** | `free` en puntero no de heap (stack, literal) | UB, crash |

### 9.5 Allocadores personalizados

Para control total, rendimiento o embedded:

```c
// Interfaz genérica
typedef struct {
    void *(*alloc)(void *ctx, size_t size, size_t align);
    void  (*free)(void *ctx, void *ptr);
} allocator_t;

// Arena allocator (bump pointer) - liberación en bloque
typedef struct {
    uint8_t *buffer;
    size_t capacity;
    size_t offset;
} arena_t;

void *arena_alloc(arena_t *a, size_t size, size_t align) {
    size_t aligned = (a->offset + align - 1) & ~(align - 1);
    if (aligned + size > a->capacity) return NULL;
    void *ptr = a->buffer + aligned;
    a->offset = aligned + size;
    return ptr;
}

void arena_free_all(arena_t *a) { a->offset = 0; }
```

---

## 10. Estructuras de datos y tipos compuestos

### 10.1 Estructuras (`struct`)

```c
struct punto {
    int x;
    int y;
};

// Definición + variable
struct punto p1 = {10, 20};
struct punto p2 = {.x = 5, .y = 15};  // Designated initializers (C99)

// Acceso
p1.x = 30;
int dx = p2.x - p1.x;

// Puntero a struct
struct punto *pp = &p1;
pp->y = 40;  // Equivalente a (*pp).y
```

**Layout en memoria:** orden de declaración, sin reordenación (salvo padding por alineación).

```c
struct ejemplo {
    char c;      // 1 byte
    // 3 bytes padding
    int i;       // 4 bytes (alineado a 4)
    double d;    // 8 bytes (alineado a 8)
}; // Tamaño típico: 24 bytes (padding final para alineación de array)
```

**Control de padding:** `_Alignas` (C11) / `[[alignas]]` (C23), `#pragma pack` (extensión), reordenar campos (grandes primero).

### 10.2 Uniones (`union`)

Todos los miembros comparten la misma dirección; tamaño = máximo de sus miembros.

```c
union valor {
    int i;
    float f;
    char bytes[4];
};

union valor v;
v.i = 0x41424344;
printf("%c%c%c%c\n", v.bytes[0], v.bytes[1], v.bytes[2], v.bytes[3]); // DCBA (little-endian)
```

**Uso:** type-punning (con cuidado: UB estricto en C estándar; usar `memcpy` o `union` en GCC/Clang con `-fno-strict-aliasing`), variantes, protocolos binarios.

### 10.3 `typedef` para abstracción

```c
typedef struct { int x, y; } punto_t;
typedef uint32_t u32;
typedef int (*comparador_t)(const void *, const void *);

punto_t p = {1, 2};
u32 n = 42;
```

### 10.4 Enumeraciones (`enum`)

```c
enum estado { INICIO, EJECUTANDO, PAUSADO, FIN };  // Valores 0,1,2,3
enum estado actual = EJECUTANDO;

enum flags { F_READ = 1<<0, F_WRITE = 1<<1, F_EXEC = 1<<2 }; // Bitflags
```

C23: `enum` con tipo subyacente fijo: `enum estado : uint8_t { ... };`

### 10.5 Arrays flexibles (C99) - Flexible Array Member

```c
struct buffer {
    size_t len;
    char data[];  // Último miembro, sin tamaño
};

struct buffer *b = malloc(sizeof(struct buffer) + 100);
b->len = 100;
strcpy(b->data, "hola");
```

### 10.6 Literales compuestos (C99)

```c
// Crear struct/array temporal sin nombre
punto_t p = (punto_t){ .x = 1, .y = 2 };
int *arr = (int[]){ 1, 2, 3, 4, 5 };

// Paso a función
funcion((config_t){ .timeout = 30, .reintentos = 3 });
```

---

## 11. Entrada/Salida y archivos

### 11.1 Streams: `<stdio.h>`

C usa **streams** (flujos) abstraídos: `stdin`, `stdout`, `stderr` (tipo `FILE *`).

| Stream | Descriptor | Uso |
|--------|------------|-----|
| `stdin` | 0 | Entrada estándar |
| `stdout` | 1 | Salida estándar (buffered por líneas si terminal) |
| `stderr` | 2 | Errores (unbuffered) |

### 11.2 Formateo: `printf` / `scanf` familia

```c
// printf: salida formateada
printf("Entero: %d, Hex: %x, Puntero: %p\n", 42, 42, (void*)ptr);

// Especificadores clave
%d, %i    // int signed
%u        // unsigned int
%ld, %lu  // long
%lld, %llu // long long
%zd, %zu  // size_t, ptrdiff_t (z = size)
%td, %tu  // ptrdiff_t
%f, %e, %g // double (float promociona a double)
%c        // char (int promocionado)
%s        // char* (string terminado en nul)
%p        // void* (formato implementación)
%%        // literal %

// Modificadores
%08x      // ancho 8, relleno ceros
%-10s     // alineado izquierda
%.2f      // precisión 2 decimales
%.*s      // ancho/precisión desde argumento
```

**Seguridad:** `scanf` familia es propensa a buffer overflow. **Prefiere `fgets` + `sscanf` / parsing manual.**

```c
// Inseguro: scanf("%s", buffer); // sin límite
// Seguro:
char linea[256];
if (fgets(linea, sizeof linea, stdin)) {
    // parsear con sscanf, strtok, strtol, etc.
}
```

### 11.3 Archivos: `fopen`, `fclose`, `fread`, `fwrite`

```c
FILE *f = fopen("datos.bin", "wb");  // "r", "w", "a", "rb", "wb", "ab", "r+", "w+", "a+"
if (!f) { perror("fopen"); return -1; }

// Escritura binaria
struct registro r = { .id = 1, .valor = 3.14 };
size_t escritos = fwrite(&r, sizeof r, 1, f);
if (escritos != 1) { /* error */ }

// Lectura binaria
struct registro r2;
size_t leidos = fread(&r2, sizeof r2, 1, f);

// Posicionamiento
fseek(f, 0, SEEK_SET);   // Inicio
fseek(f, 0, SEEK_END);   // Final
long pos = ftell(f);     // Posición actual
rewind(f);               // fseek(f, 0, SEEK_SET)

fclose(f);  // Siempre cerrar; flush automático
```

### 11.4 I/O de bajo nivel: `<unistd.h>` / `<fcntl.h>` (POSIX)

```c
int fd = open("archivo", O_RDWR | O_CREAT, 0644);
if (fd < 0) { perror("open"); }

ssize_t n = write(fd, buffer, len);
ssize_t n = read(fd, buffer, len);
off_t pos = lseek(fd, 0, SEEK_SET);
close(fd);
```

> **Nota:** I/O POSIX no está en estándar C; es portable en Unix/Linux/macOS/WSL. En Windows usa `_open`, `_read`, `_write`, `_close` (MSVCRT) o `CreateFile`/`ReadFile`/`WriteFile` (Win32 API).

### 11.5 Serialización: consideraciones

C no tiene serialización nativa. Opciones:

| Enfoque | Librería | Uso |
|---------|----------|-----|
| **Binario manual** | `fwrite`/`fread` | Rápido, frágil (endianness, padding, versiones) |
| **Protocol Buffers** | `protobuf-c` | Esquema, evolución, multi-lenguaje |
| **MessagePack** | `msgpack-c` | Binario compacto, sin esquema |
| **JSON** | `cJSON`, `Jansson`, `simdjson-c` | Texto, legible, lento |
| **CBOR** | `cbor-c` | Binario tipo JSON |
| **FlatBuffers** | `flatcc` | Zero-copy, esquemas |
| **Cap'n Proto** | `capnproto-c` | Zero-copy, RPC |

---

## 12. Preprocesador y compilación

### 12.1 Fases de traducción (resumen)

1. Trigraphs / universal character names → fuente básico
2. Continuación de línea (`\` + newline)
3. Tokenización + comentarios → espacio
4. **Preprocesador** (`#include`, `#define`, `#if`...)
5. Caracteres de escape en literales
6. Concatenación de literales adyacentes
7. **Compilación** (análisis, optimización, generación código)
8. **Enlazado** (resolución símbolos, layout final)

### 12.2 Directivas principales

```c
// Inclusión
#include <stdio.h>      // Busca en rutas del sistema
#include "mis_hdrs.h"   // Busca en directorio actual primero

// Macros objeto
#define PI 3.14159265359
#define NOMBRE "MiApp"
#define MAX(a,b) ((a) > (b) ? (a) : (b))  // ¡Peligroso! Ver abajo

// Macros función
#define CUADRADO(x) ((x)*(x))  // Paréntesis críticos

// Macros variádicas (C99)
#define LOG(fmt, ...) fprintf(stderr, fmt, __VA_ARGS__)
#define LOG2(...) fprintf(stderr, __VA_ARGS__)

// Concatenación y stringificación
#define STR(x) #x
#define CAT(a,b) a##b

// Compilación condicional
#if defined(DEBUG) && DEBUG > 1
#  define DBG(fmt, ...) fprintf(stderr, fmt, __VA_ARGS__)
#else
#  define DBG(fmt, ...) ((void)0)
#endif

#if __STDC_VERSION__ >= 202311L
// Código C23
#endif

// #error, #warning
#error "Compilador no soporta C23"
#warning "Usando fallback para <stdatomic.h>"

// #pragma (específico de compilador)
#pragma once           // Include guard (ampliamente soportado)
#pragma pack(push, 1)  // Packing estructuras (GCC/Clang/MSVC)
struct packed { char c; int i; };
#pragma pack(pop)

// _Pragma (C99) - usable en macros
#define ALIGN(n) _Pragma(#n)
```

### 12.3 Macros seguras vs. inseguras

**Insegura:**
```c
#define MAX(a,b) ((a) > (b) ? (a) : (b))
MAX(x++, y++)  // x++ o y++ evaluado DOS veces
```

**Segura (C23 `typeof` + statement expression GNU / `do { } while(0)`):**
```c
// GCC/Clang: statement expression
#define MAX(a,b) ({ typeof(a) _a = (a); typeof(b) _b = (b); _a > _b ? _a : _b; })

// Portable C23: función inline + _Generic
static inline int max_int(int a, int b) { return a > b ? a : b; }
#define MAX(a,b) _Generic((a), int: max_int)(a, b)  // Limitado a tipos conocidos
```

**Mejor práctica:** usa `static inline` funciones en lugar de macros función cuando sea posible.

### 12.4 Include guards vs `#pragma once`

```c
// mi_header.h
#ifndef MI_HEADER_H
#define MI_HEADER_H

// ... declaraciones ...

#endif

// O (moderno, soportado en todos los compiladores relevantes):
#pragma once
// ... declaraciones ...
```

### 12.5 Compilación: unidades de traducción y enlazado

```
main.c --------> [CC] ---> main.o -----\
                                      +---> [LD] ---> programa
utils.c -------> [CC] ---> utils.o ----/
```

**Símbolos:**
- **Definición**: `int x = 1;` `void f() {}`
- **Declaración**: `extern int x;` `void f();`
- **Definición tentativa**: `int x;` (fuera de funciones, sin inicializador; se resuelve a cero si no hay definición real)

**Visibilidad:**
- `static` (función/var global): oculto al enlazador (interno a TU)
- `extern` (por defecto): visible globalmente
- `-fvisibility=hidden` (GCC/Clang): por defecto oculto; exportar con `__attribute__((visibility("default")))`

### 12.6 Atributos (C23 `[[...]]` + extensiones)

```c
// C23 estándar
[[noreturn]] void abortar(void);
[[deprecated("usa foo2()")]] void foo(void);
[[fallthrough]];  // En switch case intencional
[[maybe_unused]] int x = 0;
[[nodiscard]] int importante(void);
[[alignas(64)]] char cache_line[64];

// GNU/Clang (compatibles con C23 vía [[gnu::...]])
__attribute__((noreturn)) void abortar_gnu(void);
__attribute__((cleanup(liberar))) int *ptr = malloc(...); // Limpieza automática al salir del ámbito
__attribute__((format(printf, 1, 2))) void mi_printf(const char *, ...);
```

---

## 13. Manejo de errores y depuración

### 13.1 Estrategias de error en C

C **no tiene excepciones**. Patrones habituales:

| Patrón | Descripción |
|--------|-------------|
| **Código de retorno** | `int func(out_param *result)` retorna 0=éxito, <0=error (errno o código propio) |
| **`errno` global** | `<errno.h>`: funciones estándar lo setean; thread-local en C11+ |
| **Parámetro de salida** | `bool func(resultado_t *out)` retorna `true`/`false` |
| **`setjmp`/`longjmp`** | Salto no local (tipo exception); **no** llama destructores/cleanup; usar con extrema precaución |
| **Callbacks de error** | `void func(on_error_t cb, void *ctx)` |

### 13.2 `errno` y `<errno.h>`

```c
#include <errno.h>
#include <string.h>

FILE *f = fopen("inexistente", "r");
if (!f) {
    // errno tiene el código (ENOENT, EACCES, etc.)
    fprintf(stderr, "Error abriendo: %s (errno=%d)\n", strerror(errno), errno);
    // o perror("fopen");
}
```

**Códigos comunes:** `ENOENT` (no existe), `EACCES` (permiso), `ENOMEM` (memoria), `EINVAL` (argumento inválido), `ERANGE` (rango), `EAGAIN`/`EWOULDBLOCK` (no bloqueante).

### 13.3 `assert` y `<assert.h>`

```c
#include <assert.h>

void procesar(int *ptr, size_t n) {
    assert(ptr != NULL);        // Debug: aborta si falso
    assert(n > 0);
    // En release (NDEBUG definido): assert se elimina completamente
}
```

> **Regla:** `assert` para **invariantes internas** y precondiciones de programación (bugs). **Nunca** para validar entrada de usuario, E/S, asignación de memoria.

### 13.4 Depuración con GDB

```bash
# Compilar con info de depuración
gcc -g -O0 -std=c23 main.c -o main

# GDB básico
gdb ./main
(gdb) break main
(gdb) run
(gdb) next      # siguiente línea (no entra funciones)
(gdb) step      # siguiente línea (entra funciones)
(gdb) print x   # valor de variable
(gdb) bt        # backtrace (pila)
(gdb) watch *ptr  # watchpoint en memoria
(gdb) continue
(gdb) quit
```

**GDB TUI (interfaz textual):**
```bash
gdb -tui ./main
# Ctrl+X A: toggle TUI
```

### 13.5 Sanitizadores (compilación instrumentada)

```bash
# AddressSanitizer: buffer overflow, use-after-free, leaks
gcc -fsanitize=address -g -O1 -std=c23 main.c -o main_asan
./main_asan

# ThreadSanitizer: data races
gcc -fsanitize=thread -g -O1 -std=c23 main.c -o main_tsan

# UndefinedBehaviorSanitizer: UB (signed overflow, shift, align, etc.)
gcc -fsanitize=undefined -g -O1 -std=c23 main.c -o main_ubsan

# Combinado (asan + ubsan)
gcc -fsanitize=address,undefined -g -O1 -std=c23 main.c -o main_san
```

### 13.6 Valgrind (Linux/WSL/macOS)

```bash
# Memcheck (default): leaks, invalid reads/writes, uninitialized
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./main

# Helgrind: data races
valgrind --tool=helgrind ./main

# Massif: profiling heap
valgrind --tool=massif ./main
ms_print massif.out.xxxx
```

---

## 14. Concurrencia y hilos (C11/C23)

### 14.1 `<threads.h>` (C11)

```c
#include <threads.h>
#include <stdio.h>

int hilo_func(void *arg) {
    int id = *(int*)arg;
    printf("Hilo %d ejecutándose\n", id);
    return id * 2;
}

int main(void) {
    thrd_t t1, t2;
    int arg1 = 1, arg2 = 2;

    thrd_create(&t1, hilo_func, &arg1);
    thrd_create(&t2, hilo_func, &arg2);

    int res1, res2;
    thrd_join(t1, &res1);
    thrd_join(t2, &res2);

    printf("Resultados: %d, %d\n", res1, res2);
    return 0;
}
```

**Funciones clave:**
- `thrd_create(thrd_t *thr, thrd_start_t func, void *arg)`
- `thrd_join(thrd_t thr, int *res)`
- `thrd_detach(thrd_t thr)`
- `thrd_sleep(const struct timespec *, struct timespec *)`
- `thrd_yield(void)`
- `thrd_current(void)`
- `thrd_equal(thrd_t, thrd_t)`

### 14.2 Mutex y condition variables

```c
#include <threads.h>

mtx_t mutex;
cnd_t cond;
int listo = 0;

void productor(void) {
    mtx_lock(&mutex);
    // ... producir ...
    listo = 1;
    cnd_signal(&cond);  // o cnd_broadcast(&cond)
    mtx_unlock(&mutex);
}

void consumidor(void) {
    mtx_lock(&mutex);
    while (!listo) cnd_wait(&cond, &mutex);
    // ... consumir ...
    listo = 0;
    mtx_unlock(&mutex);
}

int main(void) {
    mtx_init(&mutex, mtx_plain);  // mtx_recursive, mtx_timed
    cnd_init(&cond);
    // ...
    mtx_destroy(&mutex);
    cnd_destroy(&cond);
}
```

### 14.3 Atómicos: `<stdatomic.h>` (C11)

```c
#include <stdatomic.h>
#include <threads.h>

atomic_int contador = 0;

int incrementar(void *arg) {
    for (int i = 0; i < 100000; ++i)
        atomic_fetch_add_explicit(&contador, 1, memory_order_relaxed);
    return 0;
}

// Ordenes de memoria:
// memory_order_relaxed     - solo atomicidad
// memory_order_acquire     - load: sincroniza con release
// memory_order_release     - store: sincroniza con acquire
// memory_order_acq_rel     - RMW: acquire + release
// memory_order_seq_cst     - consistencia secuencial (default)
```

### 14.4 `thread_local` (C11) / `[[thread_local]]` (C23)

```c
// Cada hilo tiene su propia copia
_Thread_local int tls_contador = 0;
// C23:
[[thread_local]] int tls_contador2 = 0;
```

### 14.5 Limitaciones y alternativas

| Limitación | Alternativa |
|------------|-------------|
| API básica, sin pools, futures, async/await | `pthreads` (POSIX), `libuv`, `asio` (C++), `dispatch` (Apple) |
| Sin canales / message passing nativo | Implementar colas lock-free o usar bibliotecas |
| Rendimiento de mutex/condvar básico | `pthread_mutex` con atributos, futexes, seqlocks |

> **Nota:** Para concurrencia seria en C, muchos proyectos usan **pthreads** directamente (POSIX) o bibliotecas de terceros (`libuv` para I/O async, `concurrencykit` para lock-free, `rseq` para restartable sequences en Linux).

---

## 15. Seguridad y comportamiento indefinido

### 15.1 Qué es Comportamiento Indefinido (UB)

El estándar C **no especifica** qué ocurre en ciertos casos. El compilador **puede asumir que no ocurren** y optimizar en consecuencia. Resultado: crashes, resultados erróneos, vulnerabilidades de seguridad, comportamientos que cambian con flags de optimización.

### 15.2 Catálogo de UB comunes

| Categoría | Ejemplos |
|-----------|----------|
| **Memoria** | Use-after-free, double-free, buffer overflow/underflow, acceso a `NULL`, acceso fuera de límites de array, desreferencia puntero no alineado |
| **Enteros** | Desbordamiento signed (`INT_MAX + 1`), shift ≥ ancho del tipo (`1 << 32` en 32-bit), shift negativo |
| **Punteros** | Aritmética fuera de array, comparación punteros de arrays distintos, cast a tipo incompatible y desreferencia (strict aliasing) |
| **Funciones** | Llamada a función con firma incompatible, `longjmp` saltando destructores/cleanup |
| **Concurrencia** | Data races (acceso concurrente no atómico, al menos uno escritura) |
| **Otros** | División por cero, `printf` formato no coincide argumentos, `memcpy` solapado (usa `memmove`), `free` puntero no de heap |

### 15.3 Strict Aliasing Rule

```c
// UB: violación strict aliasing
float f = 3.14f;
uint32_t bits = *(uint32_t*)&f;  // UB: accede float como uint32_t

// Correcto: memcpy (optimizado a load/store por compilador)
uint32_t bits;
memcpy(&bits, &f, sizeof bits);

// O union (GCC/Clang extension, no estándar C)
union { float f; uint32_t u; } pun;
pun.f = 3.14f;
bits = pun.u;
```

### 15.4 Herramientas para detectar UB

| Herramienta | Qué detecta |
|-------------|-------------|
| **UBSan** (`-fsanitize=undefined`) | Signed overflow, shift, align, bool, enum, vptr, function pointer, etc. |
| **ASan** (`-fsanitize=address`) | Heap/stack/global buffer overflow, use-after-free, double-free, leaks |
| **MSan** (`-fsanitize=memory`) | Lectura de memoria no inicializada |
| **TSan** (`-fsanitize=thread`) | Data races |
| **Clang Static Analyzer** (`scan-build`) | Rutas de ejecución con UB, leaks, lógica |
| **Cppcheck** | Análisis estático heurístico |
| **Frama-C** | Verificación formal (ACS, WP plugins) |

### 15.5 Hardening de compilación

```bash
# GCC/Clang flags de seguridad
-Wall -Wextra -Wpedantic \
-Wformat=2 -Wformat-security \
-Wnull-dereference -Wstack-protector \
-Wimplicit-fallthrough=3 \
-Wshadow -Wconversion -Wsign-conversion \
-Wstrict-overflow=5 \
-fstack-protector-strong \
-fstack-clash-protection \
-fcf-protection=full \
-D_FORTIFY_SOURCE=3 \
-fsanitize=address,undefined  # Solo debug/testing
```

**Linker hardening:**
```bash
-Wl,-z,relro,-z,now,-z,noexecstack
```

### 15.6 Prácticas de código seguro

```c
// 1. Validar TODAS las entradas externas
bool leer_entero(int *out) {
    char buf[64];
    if (!fgets(buf, sizeof buf, stdin)) return false;
    char *end;
    long val = strtol(buf, &end, 10);
    if (end == buf || *end != '\n' || val < INT_MIN || val > INT_MAX) return false;
    *out = (int)val;
    return true;
}

// 2. Usar funciones con límite de tamaño
// strcpy -> strncpy / strlcpy (BSD) / memcpy con longitud conocida
// strcat -> strncat / strlcat
// sprintf -> snprintf
// gets -> NUNCA (eliminado en C23); usar fgets

// 3. Comprobar overflow en aritmética de tamaño
// MAL: malloc(n * size)  // overflow posible
// BIEN:
if (n > SIZE_MAX / size) return NULL;  // overflow check
void *p = malloc(n * size);

// 4. Inicializar variables
int x = 0;
int *p = NULL;

// 5. Poner NULL tras free
free(ptr);
ptr = NULL;
```

---

## 16. Buenas prácticas y convenciones

### 16.1 Estilo de código (basado en Linux Kernel / Google / MISRA)

| Aspecto | Recomendación |
|---------|---------------|
| **Indentación** | 4 espacios (sin tabs) o 1 tab = 8 cols (kernel) |
| **Llaves** | K&R: `if (cond) {` en misma línea; `else {` en línea propia |
| **Longitud línea** | ≤ 80-100 columnas |
| **Nombrado** | `snake_case` vars/funcs, `UPPER_SNAKE` macros/constantes, `PascalCase` typedefs structs |
| **Prefijos** | Módulo_ para APIs públicas (`lista_crear`, `lista_destruir`) |
| **`const` correcto** | `const` en parámetros puntero de solo lectura; `const` en retornos puntero si no debe modificarse |
| **Un solo return** | Preferible en funciones simples; multiple return ok en guards tempranos |
| **Inicialización** | Siempre inicializar: `int x = 0;`, `*p = NULL;` |
| **Headers** | Auto-contenidos (incluyen lo que necesitan); `#pragma once` o guards |

### 16.2 Diseño de APIs en C

```c
// Principios:
// 1. Opacidad: ocultar definición de struct en .c (opaque pointer)
// 2. Ownership claro: quién alloca, quién libera
// 3. Error handling consistente
// 4. Const-correctness
// 5. Thread-safety documentada

// lista.h (público)
typedef struct lista lista_t;  // Opaque

lista_t *lista_crear(void);
void lista_destruir(lista_t *);
int lista_agregar(lista_t *, void *elemento);
void *lista_obtener(const lista_t *, size_t indice);
size_t lista_tamanio(const lista_t *);

// lista.c (privado)
struct nodo { void *dato; struct nodo *sig; };
struct lista { struct nodo *cab; size_t tam; };

lista_t *lista_crear(void) {
    return calloc(1, sizeof(struct lista));
}
```

### 16.3 Documentación: Doxygen

```c
/**
 * @file lista.h
 * @brief Lista enlazada simple genérica.
 */

/**
 * @brief Crea una nueva lista vacía.
 * @return Puntero a lista, o NULL si falla asignación.
 * @note El llamador es dueño y debe llamar a lista_destruir().
 */
lista_t *lista_crear(void);

/**
 * @brief Agrega elemento al final.
 * @param l Lista no NULL.
 * @param elem Puntero a elemento (no copiado; lifetime gestionado por llamador).
 * @return 0 éxito, -1 error (OOM).
 */
int lista_agregar(lista_t *l, void *elem);
```

Generar: `doxygen Doxyfile` → HTML/LaTeX.

---

## 17. Herramientas de análisis y calidad

### 17.1 Pipeline recomendado

```yaml
# .github/workflows/ci.yml (ejemplo)
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Configure
        run: cmake -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_C_FLAGS="-Wall -Wextra -Wpedantic -Werror"
      - name: Build
        run: cmake --build build
      - name: Static Analysis (cppcheck)
        run: cppcheck --enable=all --std=c23 --inline-suppr --suppress=missingIncludeSystem src/
      - name: Static Analysis (Clang)
        run: scan-build -o analysis cmake --build build
      - name: Tests (con ASan)
        run: |
          cmake -B build_asan -DCMAKE_C_FLAGS="-fsanitize=address,undefined -g"
          cmake --build build_asan
          ctest --test-dir build_asan
      - name: Format check
        run: clang-format --dry-run --Werror src/
```

### 17.2 `clang-format` configuración (`.clang-format`)

```yaml
BasedOnStyle: LLVM
IndentWidth: 4
TabWidth: 4
UseTab: Never
ColumnLimit: 100
BreakBeforeBraces: Linux
AllowShortIfStatementsOnASingleLine: false
AllowShortLoopsOnASingleLine: false
AllowShortFunctionsOnASingleLine: Inline
PointerAlignment: Right
AlignAfterOpenBracket: Align
AlignConsecutiveAssignments: true
AlignConsecutiveDeclarations: true
SortIncludes: true
IncludeCategories:
  - Regex: '^<.*\.h>'
    Priority: 1
    SortPriority: 0
  - Regex: '^".*\.h"'
    Priority: 2
    SortPriority: 0
```

### 17.3 `clang-tidy` checks relevantes para C

```yaml
# .clang-tidy
Checks: >
  -*, 
  bugprone-*, 
  clang-analyzer-*, 
  concurrency-*, 
  cppcoreguidelines-*, 
  misc-*, 
  modernize-*, 
  performance-*, 
  portability-*, 
  readability-*,
  -readability-magic-numbers,
  -modernize-use-nullptr,  # C usa nullptr desde C23 pero clang-tidy puede no reconocerlo
  -cppcoreguidelines-avoid-magic-numbers
WarningsAsErrors: ''
HeaderFilterRegex: '.*'
```

---

## 18. Ejemplos prácticos explicados paso a paso

### 18.1 Ejemplo 1: Calculadora de línea de comandos

**Objetivo:** Parsear argumentos, validar, operar, manejar errores.

```c
/* calc.c - Calculadora simple: ./calc 3 + 4 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <limits.h>

typedef enum { OP_ADD, OP_SUB, OP_MUL, OP_DIV } operador_t;

bool parse_operador(const char *s, operador_t *out) {
    if (strcmp(s, "+") == 0) *out = OP_ADD;
    else if (strcmp(s, "-") == 0) *out = OP_SUB;
    else if (strcmp(s, "*") == 0) *out = OP_MUL;
    else if (strcmp(s, "/") == 0) *out = OP_DIV;
    else return false;
    return true;
}

bool parse_entero(const char *s, long *out) {
    char *end;
    errno = 0;
    long val = strtol(s, &end, 10);
    if (errno == ERANGE || val < INT_MIN || val > INT_MAX) return false;
    if (end == s || *end != '\0') return false;
    *out = val;
    return true;
}

int main(int argc, char *argv[]) {
    if (argc != 4) {
        fprintf(stderr, "Uso: %s <entero> <+|-|*|/> <entero>\n", argv[0]);
        return EXIT_FAILURE;
    }

    long a, b;
    operador_t op;

    if (!parse_entero(argv[1], &a)) {
        fprintf(stderr, "Operando izquierdo inválido: '%s'\n", argv[1]);
        return EXIT_FAILURE;
    }
    if (!parse_operador(argv[2], &op)) {
        fprintf(stderr, "Operador inválido: '%s'\n", argv[2]);
        return EXIT_FAILURE;
    }
    if (!parse_entero(argv[3], &b)) {
        fprintf(stderr, "Operando derecho inválido: '%s'\n", argv[3]);
        return EXIT_FAILURE;
    }

    long resultado;
    switch (op) {
        case OP_ADD: resultado = a + b; break;
        case OP_SUB: resultado = a - b; break;
        case OP_MUL: resultado = a * b; break;
        case OP_DIV:
            if (b == 0) {
                fprintf(stderr, "División por cero\n");
                return EXIT_FAILURE;
            }
            resultado = a / b;
            break;
    }

    printf("%ld\n", resultado);
    return EXIT_SUCCESS;
}
```

**Puntos clave:**
- `argc`/`argv` para argumentos
- Validación estricta con `strtol` (no `atoi`)
- `errno` para detectar overflow
- Códigos de salida `EXIT_SUCCESS`/`EXIT_FAILURE`
- Mensajes de error a `stderr`

---

### 18.2 Ejemplo 2: Lista dinámica genérica (opaque pointer)

**Objetivo:** Estructura de datos reutilizable, ownership claro, API limpia.

**`vector.h`:**
```c
#ifndef VECTOR_H
#define VECTOR_H

#include <stddef.h>
#include <stdbool.h>

typedef struct vector vector_t;

/**
 * @brief Crea vector vacío con capacidad inicial.
 * @param cap_inicial Capacidad inicial (0 = default).
 * @return Vector o NULL si OOM.
 */
vector_t *vector_crear(size_t cap_inicial);

/**
 * @brief Destruye vector y libera memoria.
 * @param v Vector (puede ser NULL).
 * @note No libera los elementos almacenados (punteros void*).
 */
void vector_destruir(vector_t *v);

/**
 * @brief Agrega elemento al final (amortizado O(1)).
 * @param v Vector no NULL.
 * @param elem Puntero a elemento.
 * @return true éxito, false OOM.
 */
bool vector_push(vector_t *v, void *elem);

/**
 * @brief Elimina y retorna último elemento.
 * @param v Vector no NULL.
 * @return Elemento o NULL si vector vacío.
 */
void *vector_pop(vector_t *v);

/**
 * @brief Acceso por índice (sin comprobación).
 * @param v Vector no NULL.
 * @param i Índice < vector_tamanio(v).
 * @return Puntero al elemento.
 */
void *vector_get(const vector_t *v, size_t i);

/**
 * @brief Tamaño actual (número de elementos).
 */
size_t vector_tamanio(const vector_t *v);

/**
 * @brief Capacidad actual (memoria asignada).
 */
size_t vector_capacidad(const vector_t *v);

/**
 * @brief Reserva capacidad mínima.
 * @return true éxito, false OOM.
 */
bool vector_reservar(vector_t *v, size_t nueva_cap);

#endif
```

**`vector.c`:**
```c
#include "vector.h"
#include <stdlib.h>
#include <string.h>

struct vector {
    void **datos;
    size_t tam;
    size_t cap;
};

vector_t *vector_crear(size_t cap_inicial) {
    vector_t *v = malloc(sizeof *v);
    if (!v) return NULL;
    
    v->tam = 0;
    v->cap = cap_inicial ? cap_inicial : 8;
    v->datos = malloc(v->cap * sizeof *v->datos);
    if (!v->datos) {
        free(v);
        return NULL;
    }
    return v;
}

void vector_destruir(vector_t *v) {
    if (!v) return;
    free(v->datos);
    free(v);
}

static bool crecer(vector_t *v) {
    size_t nueva_cap = v->cap * 2;
    if (nueva_cap < 8) nueva_cap = 8;
    
    // Comprobación overflow
    if (nueva_cap > SIZE_MAX / sizeof *v->datos) return false;
    
    void **nuevos = realloc(v->datos, nueva_cap * sizeof *v->datos);
    if (!nuevos) return false;
    
    v->datos = nuevos;
    v->cap = nueva_cap;
    return true;
}

bool vector_push(vector_t *v, void *elem) {
    if (v->tam == v->cap && !crecer(v)) return false;
    v->datos[v->tam++] = elem;
    return true;
}

void *vector_pop(vector_t *v) {
    if (v->tam == 0) return NULL;
    return v->datos[--v->tam];
}

void *vector_get(const vector_t *v, size_t i) {
    return v->datos[i];  // Sin bounds check: contrato del llamador
}

size_t vector_tamanio(const vector_t *v) { return v->tam; }
size_t vector_capacidad(const vector_t *v) { return v->cap; }

bool vector_reservar(vector_t *v, size_t nueva_cap) {
    if (nueva_cap <= v->cap) return true;
    if (nueva_cap > SIZE_MAX / sizeof *v->datos) return false;
    void **nuevos = realloc(v->datos, nueva_cap * sizeof *v->datos);
    if (!nuevos) return false;
    v->datos = nuevos;
    v->cap = nueva_cap;
    return true;
}
```

**Uso (`main.c`):**
```c
#include "vector.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    vector_t *v = vector_crear(0);
    if (!v) return EXIT_FAILURE;

    // Almacenar strings (copias heap)
    const char *nombres[] = { "Ana", "Bob", "Carlos", "Diana" };
    for (size_t i = 0; i < 4; ++i) {
        char *copia = strdup(nombres[i]);
        if (!copia || !vector_push(v, copia)) {
            fprintf(stderr, "Error agregando %s\n", nombres[i]);
            // cleanup...
            return EXIT_FAILURE;
        }
    }

    printf("Tamaño: %zu\n", vector_tamanio(v));
    for (size_t i = 0; i < vector_tamanio(v); ++i) {
        printf("[%zu] %s\n", i, (char*)vector_get(v, i));
    }

    // Cleanup: liberar elementos + vector
    while (vector_tamanio(v) > 0) {
        free(vector_pop(v));
    }
    vector_destruir(v);
    return EXIT_SUCCESS;
}
```

---

### 18.3 Ejemplo 3: Servidor echo concurrente (POSIX threads)

**Objetivo:** Demostrar hilos, mutex, I/O red, cleanup.

```c
/* echo_server.c - Servidor echo TCP concurrente */
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <pthread.h>
#include <signal.h>
#include <errno.h>

#define PUERTO 8080
#define MAX_CLIENTES 128
#define BUF_SIZE 4096

static int servidor_fd = -1;
static pthread_mutex_t mtx_clientes = PTHREAD_MUTEX_INITIALIZER;
static int clientes_activos = 0;

void *manejar_cliente(void *arg) {
    int cliente_fd = *(int*)arg;
    free(arg);  // Liberamos el int asignado en heap
    
    char buf[BUF_SIZE];
    ssize_t n;
    
    while ((n = read(cliente_fd, buf, sizeof buf - 1)) > 0) {
        buf[n] = '\0';
        // Echo de vuelta
        ssize_t escrito = 0;
        while (escrito < n) {
            ssize_t w = write(cliente_fd, buf + escrito, n - escrito);
            if (w < 0) {
                if (errno == EINTR) continue;
                perror("write");
                break;
            }
            escrito += w;
        }
    }
    
    if (n < 0) perror("read");
    
    close(cliente_fd);
    
    pthread_mutex_lock(&mtx_clientes);
    clientes_activos--;
    pthread_mutex_unlock(&mtx_clientes);
    
    return NULL;
}

void señal_int(int sig) {
    (void)sig;
    if (servidor_fd >= 0) close(servidor_fd);
}

int main(void) {
    signal(SIGINT, señal_int);
    signal(SIGTERM, señal_int);
    
    servidor_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (servidor_fd < 0) { perror("socket"); return EXIT_FAILURE; }
    
    int opt = 1;
    setsockopt(servidor_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof opt);
    
    struct sockaddr_in addr = {
        .sin_family = AF_INET,
        .sin_addr.s_addr = INADDR_ANY,
        .sin_port = htons(PUERTO)
    };
    
    if (bind(servidor_fd, (struct sockaddr*)&addr, sizeof addr) < 0) {
        perror("bind"); close(servidor_fd); return EXIT_FAILURE;
    }
    
    if (listen(servidor_fd, SOMAXCONN) < 0) {
        perror("listen"); close(servidor_fd); return EXIT_FAILURE;
    }
    
    printf("Servidor echo en puerto %d\n", PUERTO);
    
    while (1) {
        struct sockaddr_in cli_addr;
        socklen_t cli_len = sizeof cli_addr;
        int cliente_fd = accept(servidor_fd, (struct sockaddr*)&cli_addr, &cli_len);
        if (cliente_fd < 0) {
            if (errno == EINTR) break;  // Señal recibida
            perror("accept"); continue;
        }
        
        pthread_mutex_lock(&mtx_clientes);
        if (clientes_activos >= MAX_CLIENTES) {
            pthread_mutex_unlock(&mtx_clientes);
            fprintf(stderr, "Máximo clientes alcanzado\n");
            close(cliente_fd);
            continue;
        }
        clientes_activos++;
        pthread_mutex_unlock(&mtx_clientes);
        
        int *pfd = malloc(sizeof *pfd);
        if (!pfd) { close(cliente_fd); continue; }
        *pfd = cliente_fd;
        
        pthread_t hilo;
        if (pthread_create(&hilo, NULL, manejar_cliente, pfd) != 0) {
            free(pfd); close(cliente_fd);
            pthread_mutex_lock(&mtx_clientes);
            clientes_activos--;
            pthread_mutex_unlock(&mtx_clientes);
            continue;
        }
        pthread_detach(hilo);  // No necesitamos join
    }
    
    close(servidor_fd);
    printf("\nServidor detenido\n");
    return EXIT_SUCCESS;
}
```

**Compilación:** `gcc -std=c23 -pthread -Wall -Wextra -O2 echo_server.c -o echo_server`

---

## 19. Mini proyectos

### 19.1 Proyecto 1: Intérprete de expresiones aritméticas (Shunting Yard)

**Objetivo:** Parsear y evaluar expresiones infijas con precedencia, paréntesis, variables.

**Especificación:**
- Entrada: `3 + 4 * 2 / (1 - 5) ^ 2`
- Salida: `3.5`
- Operadores: `+ - * / ^` (potencia, asociativa derecha)
- Soporte variables: `x = 10; y = x * 2`

**Estructura sugerida:**
```
calc/
├── CMakeLists.txt
├── include/
│   ├── lexer.h
│   ├── parser.h
│   ├── eval.h
│   └── symbol_table.h
├── src/
│   ├── lexer.c
│   ├── parser.c
│   ├── eval.c
│   ├── symbol_table.c
│   └── main.c
└── tests/
    └── test_calc.c
```

**Conceptos aplicados:** lexer (autómata), parser (precedencia climbing / shunting yard), AST, symbol table (hash map), manejo errores, tests.

---

### 19.2 Proyecto 2: Base de datos clave-valor en disco (LSM-tree simple)

**Objetivo:** Almacenamiento persistente, crash-safe, iteración ordenada.

**Especificación:**
- `kv_open(path)` / `kv_close(db)`
- `kv_put(db, key, value)` / `kv_get(db, key, out_value)` / `kv_del(db, key)`
- `kv_iter(db, callback)` - recorre en orden lexicográfico
- Durabilidad: `fsync` en commit; recuperación tras crash
- Formato: SSTables + WAL (Write-Ahead Log)

**Estructura:**
```
kvdb/
├── include/kvdb.h
├── src/
│   ├── kvdb.c
│   ├── wal.c
│   ├── sstable.c
│   ├── memtable.c (skiplist)
│   └── bloom.c (filtro Bloom opcional)
└── tests/
```

**Conceptos:** I/O archivo, mmap opcional, serialización binaria, checksums (CRC32), hilos (compactación background), atomicidad.

---

### 19.3 Proyecto 3: Raytracer minimalista (CPU, sin dependencias)

**Objetivo:** Renderizar escena 3D simple a PPM/PNG.

**Especificación:**
- Esfera, plano, luz puntual, cámara
- Sombras, reflexiones (recursión limitada)
- Anti-aliasing (supersampling)
- Salida PPM (texto) o PNG (stb_image_write.h)

**Estructura:**
```
raytracer/
├── include/
│   ├── vec3.h
│   ├── ray.h
│   ├── sphere.h
│   ├── scene.h
│   └── camera.h
├── src/
│   ├── vec3.c
│   ├── ray.c
│   ├── sphere.c
│   ├── scene.c
│   ├── camera.c
│   └── main.c
└── stb_image_write.h (single-header)
```

**Conceptos:** Matemáticas vectoriales, geometría analítica, recursión, gestión memoria, rendimiento (loop ordering, cache), PPM/PNG.

---

## 20. Referencias oficiales y recursos

### 20.1 Estándares y documentación oficial

| Recurso | URL | Descripción |
|---------|-----|-------------|
| **ISO/IEC 9899:2024 (C23)** | https://www.iso.org/standard/82075.html | Estándar oficial (pago) |
| **Working Draft N3220** | https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf | Borrador final C23 (gratis, muy cercano al estándar) |
| **C Reference (cppreference)** | https://en.cppreference.com/w/c | Referencia completa, actualizada, excelente |
| **GCC C Dialect Options** | https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html | Flags de estándar, extensiones |
| **Clang Language Extensions** | https://clang.llvm.org/docs/LanguageExtensions.html | Extensiones Clang/GNU |
| **MSVC C Conformance** | https://learn.microsoft.com/en-us/cpp/build/reference/std-specify-language-standard-version | Soporte C en MSVC |

### 20.2 Libros de referencia

| Libro | Autor | Año | Enfoque |
|-------|-------|-----|---------|
| **The C Programming Language** | Kernighan & Ritchie | 1988 (2nd ed) | Clásico K&R C / ANSI C |
| **C: A Reference Manual** | Harbison & Steele | 2002 (5th ed) | Referencia exhaustiva C99 |
| **Modern C** | Jens Gustedt | 2024 (2nd ed) | **C11/C17/C23**, gratuito en línea |
| **Effective C** | Robert Seacord | 2020 | Seguridad, mejores prácticas, C17 |
| **The Practice of Programming** | Kernighan & Pike | 1999 | Estilo, algoritmos, debugging |
| **Expert C Programming** | Peter van der Linden | 1994 | Profundidad, enlazador, memoria |
| **C Interfaces and Implementations** | David Hanson | 1997 | Diseño de APIs, opaque pointers |

### 20.3 Recursos en línea

| Recurso | URL | Tipo |
|---------|-----|------|
| **Modern C (Gustedt)** | https://gustedt.gitlabpages.inria.fr/modern-c/ | Libro web gratuito |
| **C FAQ** | http://c-faq.com/ | Preguntas frecuentes clásicas |
| **SEI CERT C Coding Standard** | https://wiki.sei.cmu.edu/confluence/display/c | Seguridad, reglas |
| **MISRA C:2023** | https://www.misra.org.uk/ | Estándar embebido/seguridad (pago) |
| **Linux Kernel Coding Style** | https://www.kernel.org/doc/html/latest/process/coding-style.html | Estilo kernel |
| **Google C++ Style Guide** (aplicable a C) | https://google.github.io/styleguide/cppguide.html | Estilo corporativo |

### 20.4 Bibliotecas y ecosistema

| Categoría | Proyectos destacados |
|-----------|---------------------|
| **Fundacionales** | glibc, musl, compiler-rt, libc++ |
| **Contenedores/ADTs** | `khash.h` (hash), `kvec.h` (vector), `stb_ds.h` (hash/array), `uthash` |
| **I/O async / red** | `libuv`, `libevent`, `ngtcp2` (QUIC), `mbedTLS` |
| **Serialización** | `protobuf-c`, `flatcc` (FlatBuffers), `cbor-c`, `cJSON`, `Jansson` |
| **Testing** | `Unity`, `CMock`, `Check`, `Criterion`, `greatest` |
| **Build** | CMake, Meson, Bazel, xmake |
| **Análisis** | Clang Static Analyzer, cppcheck, Frama-C, Infer |
| **Math/Ciencia** | BLAS/LAPACK (OpenBLAS, BLIS), FFTW, GSL, SuiteSparse |
| **Gráficos/Vulkan** | Vulkan SDK, SDL3, raylib, bgfx |
| **Embedded** | Zephyr RTOS, FreeRTOS, CMSIS, tinyusb |

---

## Apéndice A: Referencia rápida de sintaxis C23

### Palabras clave (reservadas)
```
alignas          alignof          atomic           auto
bool             break            case             const
constexpr        continue         default          do
double           else             enum             extern
false            float            for              goto
if               inline           int              long
nullptr          register         restrict         return
short            signed           sizeof           static
struct           switch           thread_local     true
typedef          typeof           typeof_unqual    union
unsigned         void             volatile         while
_Bool            _Complex         _Decimal128      _Decimal32
_Decimal64       _Imaginary       _BitInt
```

### Atributos estándar (C23)
```
[[noreturn]]       [[deprecated]]    [[fallthrough]]   [[maybe_unused]]
[[nodiscard]]      [[likely]]        [[unlikely]]      [[assume]]
[[alignas]]        [[deprecated("")]] [[reproducible]]  [[gnu::...]]
```

### Macros predefinidas útiles
```c
__STDC_VERSION__        // 202311L para C23
__STDC_HOSTED__         // 1 = hosted, 0 = freestanding
__FILE__                // Archivo actual
__LINE__                // Línea actual
__func__                // Nombre función actual (C99)
__DATE__ __TIME__       // Compilación
__cplusplus             // Definido en C++ (no en C)
```

### Límites comunes (`<limits.h>`, `<stdint.h>`)
```c
INT_MIN, INT_MAX, UINT_MAX
LONG_MIN, LONG_MAX, ULONG_MAX
LLONG_MIN, LLONG_MAX, ULLONG_MAX
SIZE_MAX, PTRDIFF_MIN, PTRDIFF_MAX
INT8_MIN, INT8_MAX, UINT8_MAX, ...
INTPTR_MIN, INTPTR_MAX, UINTPTR_MAX
```

---

## Apéndice B: Checklist de revisión de código C

- [ ] Compila sin warnings en `-Wall -Wextra -Wpedantic -Werror`
- [ ] Pasa `clang-format` y `clang-tidy`
- [ ] Pasa `cppcheck --enable=all`
- [ ] Pasa tests con ASan/UBSan habilitados
- [ ] Sin memory leaks (Valgrind clean)
- [ ] Sin data races (TSan/Helgrind clean)
- [ ] Todas las asignaciones verificadas (`if (!ptr) ...`)
- [ ] `free` para cada `malloc`/`calloc`/`realloc` (ownership claro)
- [ ] `NULL` tras `free`
- [ ] Sin UB: overflow signed, shifts, aliasing, use-after-free
- [ ] `const` correcto en parámetros y retornos
- [ ] Headers auto-contenidos, guards/`#pragma once`
- [ ] Documentación Doxygen en APIs públicas
- [ ] Nombres consistentes (`modulo_accion`, `MODULO_CONSTANTE`)
- [ ] Sin magic numbers (constantes nombradas)
- [ ] Funciones pequeñas, una responsabilidad
- [ ] Manejo de errores consistente (códigos retorno / errno / out-param)

---

*Fin de la Guía Completa de C*  
**Versión:** 1.0 (noviembre 2026)  
**Estándar objetivo:** C23 (ISO/IEC 9899:2024)  
**Licencia:** Material educativo independiente. Consultar licencias de herramientas y bibliotecas referenciadas.