![Logotipo de Rust](https://www.rust-lang.org/logos/rust-logo-512x512.png)

# Guía completa de Rust

**Versión objetivo:** Rust 1.82 (Edition 2024)  
**Fecha de referencia:** 18 de noviembre de 2026  
**Nivel:** progresivo, desde fundamentos hasta sistemas avanzados  
**Propósito:** material de estudio y consulta técnica para construir, probar y mantener software seguro, concurrente y de alto rendimiento en Rust.

> Rust 1.82 fue liberado en octubre de 2026 como parte del ciclo de 6 semanas. La **Edition 2024** (estabilizada en Rust 1.78, octubre 2024) introduce mejoras en `async`, `try` blocks, `gen` blocks, `#[diagnostic]`, `inline const`, y más. El compilador `rustc` usa LLVM como backend. La imagen enlazada es el logotipo oficial de Rust; su visualización depende del visor Markdown.

## Índice

1. [Fundamentos y características de Rust](#1-fundamentos-y-características-de-rust)
2. [Instalación, toolchain y ecosistema](#2-instalación-toolchain-y-ecosistema)
3. [Sintaxis y semántica](#3-sintaxis-y-semántica)
4. [Sistema de tipos y ownership](#4-sistema-de-tipos-y-ownership)
5. [Variables, mutabilidad y scope](#5-variables-mutabilidad-y-scope)
6. [Control de flujo y pattern matching](#6-control-de-flujo-y-pattern-matching)
7. [Funciones, closures e iteradores](#7-funciones-closures-e-iteradores)
8. [Estructuras de datos: structs, enums, tuples](#8-estructuras-de-datos-structs-enums-tuples)
9. [Generics, traits y bounds](#9-generics-traits-y-bounds)
10. [Lifetimes (tiempos de vida)](#10-lifetimes-tiempos-de-vida)
11. [Manejo de errores: `Result`, `Option`, `?`](#11-manejo-de-errores-result-option-)
12. [Smart pointers y interior mutability](#12-smart-pointers-y-interior-mutability)
13. [Concurrencia: hilos, channels, atomics, `Sync`/`Send`](#13-concurrencia-hilos-channels-atomics-syncsend)
14. [Programación asíncrona: `async`/`await`, `Future`, runtimes](#14-programación-asíncrona-asyncawait-future-runtimes)
15. [Colecciones y algoritmos](#15-colecciones-y-algoritmos)
16. [Entrada/Salida y sistema de archivos](#16-entradasalida-y-sistema-de-archivos)
17. [Macros y metaprogramación](#17-macros-y-metaprogramación)
18. [Testing, benchmarks y fuzzing](#18-testing-benchmarks-y-fuzzing)
19. [Seguridad, `unsafe` y FFI](#19-seguridad-unsafe-y-ffi)
20. [Buenas prácticas y Rust API Guidelines](#20-buenas-prácticas-y-rust-api-guidelines)
21. [Herramientas: `cargo`, `clippy`, `rustfmt`, `miri`, `cargo-audit`](#21-herramientas-cargo-clippy-rustfmt-miri-cargo-audit)
22. [Ejemplos prácticos explicados paso a paso](#22-ejemplos-prácticos-explicados-paso-a-paso)
23. [Mini proyectos](#23-mini-proyectos)
24. [Referencias oficiales y recursos](#24-referencias-oficiales-y-recursos)

---

## 1. Fundamentos y características de Rust

### 1.1 Qué es Rust y filosofía

Rust es un lenguaje de programación de sistemas **multi-paradigma** (imperativo, funcional, concurrente) diseñado por **Graydon Hoare** en Mozilla Research (2006), con versión 1.0 en 2015. Sus pilares:

| Pilar | Descripción |
|-------|-------------|
| **Seguridad de memoria sin GC** | Ownership, borrowing, lifetimes → cero costo en runtime |
| **Concurrencia sin data races** | Sistema de tipos garantiza `Send`/`Sync` en compile-time |
| **Abstracciones de costo cero** | Generics, traits, iteradores, closures → optimizan a código manual |
| **Tooling de primera clase** | `cargo` (build, test, deps, publish), `rustfmt`, `clippy`, `rust-analyzer` |
| **Interop C/C++** | FFI directo, `bindgen`, `cc` crate, `cxx` para C++ seguro |

### 1.2 Historia y ediciones

| Año | Hito |
|-----|------|
| **2010** | Anuncio público; compilador en OCaml → bootstrap en Rust |
| **2015** | **Rust 1.0** - Estabilidad garantizada |
| **2018** | **Edition 2018** - NLL (Non-Lexical Lifetimes), `async`/`await` (2019), `try` blocks, módulos `use` mejorados |
| **2021** | **Edition 2021** - `cargo` features, prelude actualizada, `std::panic` unwind, `OrPatterns` |
| **2024** | **Edition 2024** (Rust 1.78+) - `gen` blocks, `try` blocks estables, `#[diagnostic]`, `inline const`, `#[unsafe_...]` attributes, `cargo check --tests` |

> **Editions** son opt-in por crate (`edition = "2024"` en `Cargo.toml`). No rompen compatibilidad; código Edition 2018/2021 compila en 2024.

### 1.3 Características clave

| Característica | Detalle |
|----------------|---------|
| **Tipado estático fuerte** | Inferencia local (`let x = 5;`), anotaciones en firmas públicas |
| **Algebraic Data Types** | `struct` (product types), `enum` (sum types), pattern matching exhaustivo |
| **Traits** | Interfaces con implementación ad-hoc (type classes), *trait objects* (dyn), *impl trait* |
| **Generics + Monomorphization** | Código generico → código especializado por tipo en compile-time |
| **Ownership & Borrowing** | Cada valor tiene un *owner* único; referencias `&T` (shared) o `&mut T` (exclusive) |
| **Lifetimes** | Anotaciones `'a` que conectan lifetimes de referencias; elided en la mayoría de casos |
| **`Result<T, E>` / `Option<T>`** | Manejo de errores sin excepciones; `?` operator para propagación |
| **`unsafe` controlado** | Bloques `unsafe { }` para operaciones que el compilador no puede verificar |
| **Procedural macros** | `#[derive]`, attribute macros, function-like macros → código que genera código |

### 1.4 Casos de uso

- **Sistemas**: OS kernels (Linux `rust` support), drivers, firmware, bootloaders
- **Infraestructura**: Bases de datos (TiKV, Materialize), message brokers (Redpanda), proxies (Pingora)
- **CLI tools**: `ripgrep`, `fd`, `bat`, `exa`, `tokei`, `cargo` mismo
- **WebAssembly**: `wasm-bindgen`, `yew`, `leptos`, `dioxus` para frontend
- **Async/Network**: `tokio`, `axum`, `hyper`, `tonic` (gRPC), `sqlx`
- **Embedded**: `no_std`, `embassy`, `probe-rs`, `rtic`
- **Blockchain**: Solana, Polkadot (Substrate), Near
- **Game engines**: Bevy, Fyrox, Macroquad

---

## 2. Instalación, toolchain y ecosistema

### 2.1 `rustup`: gestor de toolchains

```bash
# Instalación oficial (Linux/macOS/WSL)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"

# Windows: descargar rustup-init.exe de rustup.rs

# Verificar
rustc --version        # ej: rustc 1.82.0 (2026-10-10)
cargo --version        # ej: cargo 1.82.0
rustup --version
```

### 2.2 Canales y componentes

| Canal | Descripción |
|-------|-------------|
| **stable** | Canal por defecto, cada 6 semanas, garantías de compatibilidad |
| **beta** | Próximo stable, 6 semanas antes |
| **nightly** | Últimas features, inestable, requiere `#![feature(...)]` |

```bash
rustup default stable
rustup update                    # Actualiza todos los toolchains
rustup component add rustfmt clippy rust-analyzer rust-src
rustup target add wasm32-unknown-unknown  # Cross-compilation target
rustup toolchain install nightly --component rustfmt clippy
```

### 2.3 `cargo`: build system y package manager

```bash
# Nuevo proyecto binario
cargo new mi_app
cd mi_app

# Nuevo library
cargo new --lib mi_lib

# Estructura
mi_app/
├── Cargo.toml          # Manifiesto
├── Cargo.lock          # Lockfile (commit en binarios, no en libs)
├── src/
│   └── main.rs         # Entry point (bin) o lib.rs (lib)
└── tests/              # Integration tests (solo bin)

# Comandos esenciales
cargo build              # Debug
cargo build --release    # Optimizado
cargo run                # Build + run
cargo test               # Unit + integration tests
cargo check              # Type-check only (rápido)
cargo doc --open         # Genera y abre docs
cargo clean              # Limpia target/
cargo update             # Actualiza Cargo.lock
cargo tree               # Árbol de dependencias
cargo audit              # Vulnerabilidades (requiere cargo-audit)
cargo outdated           # Dependencias desactualizadas (cargo-outdated)
```

### 2.4 `Cargo.toml` completo

```toml
[package]
name = "mi_proyecto"
version = "1.0.0"
edition = "2024"
description = "Descripción corta"
license = "MIT OR Apache-2.0"
repository = "https://github.com/usuario/mi_proyecto"
readme = "README.md"
keywords = ["cli", "async", "database"]
categories = ["command-line-utilities", "asynchronous"]

# Dependencias
[dependencies]
# Crates.io
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
anyhow = "1.0"
thiserror = "1.0"
tracing = { version = "0.1", features = ["std"] }
tracing-subscriber = "0.3"

# Git dependency
mi_crate = { git = "https://github.com/usuario/mi_crate", branch = "main" }

# Path dependency (local)
otra_crate = { path = "../otra_crate" }

# Platform-specific
[target.'cfg(windows)'.dependencies]
winapi = { version = "0.3", features = ["winuser"] }

# Dev dependencies (solo tests, benches, examples)
[dev-dependencies]
tempfile = "3.0"
proptest = "1.0"
criterion = "0.5"

# Build dependencies (build.rs)
[build-dependencies]
cc = "1.0"

# Features condicionales
[features]
default = ["std"]
std = ["serde/std", "tokio/std"]
async = ["tokio/rt-multi-thread"]
serde_json = ["serde/serde_json"]

# Perfiles de compilación
[profile.release]
opt-level = 3
lto = true           # Link-time optimization
codegen-units = 1    # Mejor optimización, build más lento
panic = "abort"      # Binario menor, sin unwind
strip = true         # Símbolos de debug

[profile.dev]
debug = true
opt-level = 0
overflow-checks = true

# Workspace (monorepo)
[workspace]
members = ["crate_a", "crate_b", "crate_c"]
resolver = "2"       # Cargo 1.51+
```

### 2.5 IDEs y `rust-analyzer`

| Editor | Configuración |
|--------|---------------|
| **VS Code** | Extensión *rust-analyzer* (oficial); desactivar *Rust* legacy |
| **IntelliJ / CLion** | Plugin *Rust* (bundled) o *rust-analyzer* |
| **Neovim** | `nvim-lspconfig` + `rust-analyzer` + `rust-tools.nvim` |
| **Helix** | Soporte nativo LSP |
| **Zed** | Soporte nativo |

`rust-analyzer` usa `Cargo.toml` + `rust-project.json` (generado por `cargo` o `rust-analyzer` mismo).

---

## 3. Sintaxis y semántica

### 3.1 Hola mundo

```rust
// src/main.rs
fn main() {
    println!("¡Hola, Rust!");
}
```

```bash
cargo run
#    Compiling mi_app v0.1.0
#     Running `target/debug/mi_app`
# ¡Hola, Rust!
```

### 3.2 Comentarios

```rust
// Comentario de línea

/* Comentario de bloque
   /* Anidados permitidos */ */

/// Doc comment (outer) - para el item siguiente
//! Doc comment (inner) - para el módulo/crate actual

/// # Examples
/// ```
/// assert_eq!(suma(2, 3), 5);
/// ```
pub fn suma(a: i32, b: i32) -> i32 { a + b }
```

### 3.3 Variables y mutabilidad

```rust
let x = 5;           // Inmutable por defecto
let mut y = 5;       // Mutable
y = 6;               // OK

// Shadowing (redeclarar con let)
let z = 5;
let z = z + 1;       // Nuevo binding, tipo puede cambiar
let z = "hola";      // Ahora &str

// Constantes (evalúan en compile-time, tipo requerido)
const MAX: u32 = 100_000;

// Static (dirección fija, 'static lifetime)
static CONTADOR: std::sync::atomic::AtomicU32 = std::sync::atomic::AtomicU32::new(0);
```

### 3.4 Tipos escalares

| Tipo | Tamaño | Rango / Valores |
|------|--------|-----------------|
| `i8`..`i128` | 8..128 bits | Signed |
| `u8`..`u128` | 8..128 bits | Unsigned |
| `isize`, `usize` | Arch-dependent | Puntero/índice |
| `f32`, `f64` | 32, 64 bits | IEEE 754 |
| `bool` | 1 byte | `true`/`false` |
| `char` | 4 bytes | Unicode scalar value (UCS-4) |

```rust
let entero: i32 = 42;
let flotante = 3.14;          // f64 por defecto
let booleano = true;
let caracter = '🦀';          // Unicode
let byte = b'A';              // u8 (ASCII byte literal)
```

### 3.5 Tuplas y arrays

```rust
// Tupla: tamaño fijo, tipos heterogéneos
let tupla: (i32, f64, char) = (42, 3.14, 'a');
let (x, y, z) = tupla;        // Destructuring
let primer = tupla.0;         // Acceso por índice

// Array: tamaño fijo, mismo tipo, en stack
let arr: [i32; 5] = [1, 2, 3, 4, 5];
let arr2 = [0; 100];          // 100 ceros
let primero = arr[0];         // Bounds checked en runtime (panic si OOB)
```

### 3.6 `match` y pattern matching

```rust
let numero = 7;

match numero {
    1 => println!("uno"),
    2 | 3 | 5 | 7 | 11 => println!("primo"),
    13..=19 => println!("teen"),
    _ => println!("otro"),    // _ = catch-all (obligatorio si no exhaustivo)
}

// Match en expresiones
let resultado = match numero {
    0 => "cero",
    n if n % 2 == 0 => "par",   // Guard
    _ => "impar",
};
```

### 3.7 `if let` / `while let` / `let else` (2021)

```rust
let opcional = Some(42);

// if let
if let Some(x) = opcional {
    println!("Valor: {}", x);
}

// while let (itera hasta que pattern no match)
let mut stack = vec![1, 2, 3];
while let Some(top) = stack.pop() {
    println!("{}", top);
}

// let else (2021): early return si no match
let Some(x) = opcional else {
    return; // o break, continue, panic
};
println!("x = {}", x);
```

---

## 4. Sistema de tipos y ownership

### 4.1 Ownership: reglas fundamentales

1. **Cada valor tiene un owner único** (variable binding)
2. **Cuando el owner sale de scope, el valor se dropea** (destructor `Drop::drop`)
3. **Solo un owner a la vez** (move semantics por defecto)

```rust
let s1 = String::from("hola");
let s2 = s1;        // MOVE: s1 ya no válido
// println!("{}", s1); // ERROR: borrow of moved value

let s3 = s2.clone(); // CLONE: copia profunda (heap)
```

### 4.2 Borrowing (préstamos): referencias

| Referencia | Mutabilidad | Reglas |
|------------|-------------|--------|
| `&T` | Shared (inmutable) | Múltiples `&T` permitidas simultáneamente |
| `&mut T` | Exclusive (mutable) | **Solo una** `&mut T` viva a la vez; **ninguna** `&T` coexistente |

```rust
let mut s = String::from("hola");

let r1 = &s;        // OK: shared borrow
let r2 = &s;        // OK: otra shared borrow
// let r3 = &mut s;  // ERROR: no puede haber mutable mientras existan shared

println!("{} y {}", r1, r2);  // r1, r2 mueren aquí (NLL)

let r3 = &mut s;    // OK: ahora mutable borrow
r3.push_str(" mundo");
// println!("{}", r1); // ERROR: r1 ya no válido
```

### 4.3 Lifetimes (tiempos de vida) básicos

Las referencias **deben** vivir al menos lo que el borrow checker exige.

```rust
// Elided lifetimes (reglas automáticas)
fn primero(s: &str) -> &str {  // fn primero<'a>(s: &'a str) -> &'a str
    &s[..1]
}

// Múltiples inputs, output ligado a uno
fn mas_largo<'a>(s1: &'a str, s2: &'a str) -> &'a str {
    if s1.len() > s2.len() { s1 } else { s2 }
}

// Structs con referencias requieren lifetime explícito
struct Fragmento<'a> {
    datos: &'a str,
}
```

### 4.4 `Copy` vs `Move` semantics

| Trait | Comportamiento | Tipos |
|-------|----------------|-------|
| `Copy` | Bitwise copy, original sigue válido | Primitivos, `&T`, tuples/arrays de `Copy` |
| `!Copy` (Move) | Ownership transferido, original invalidado | `String`, `Vec`, `Box`, `File`, la mayoría structs |

```rust
#[derive(Copy, Clone)]
struct Punto { x: i32, y: i32 }  // Copy: solo campos Copy

let p1 = Punto { x: 1, y: 2 };
let p2 = p1;          // Copy: p1 sigue válido
```

---

## 5. Variables, mutabilidad y scope

### 5.1 Scope y `drop`

```rust
{
    let s = String::from("hola");
    // s válido aquí
} // s sale de scope → drop(s) llamado automáticamente

// Drop explícito (raro)
std::mem::drop(s);  // Fuerza drop temprano
```

### 5.2 Interior mutability pattern

Para mutar a través de `&T` (shared reference): `Cell`, `RefCell`, `Mutex`, `RwLock`, `Atomic*`.

```rust
use std::cell::RefCell;

let data = RefCell::new(vec![1, 2, 3]);
data.borrow_mut().push(4);  // Runtime check: panic si ya hay borrow activo
```

---

## 6. Control de flujo y pattern matching

### 6.1 `if` / `else` como expresión

```rust
let x = if condicion { 5 } else { 10 };  // Requiere mismo tipo en ambas ramas
```

### 6.2 Bucles

```rust
// loop infinito
loop {
    if condicion { break; }
}

// while
while condicion { }

// for (sobre Iterator)
for i in 1..=10 { }           // Range inclusivo
for (i, v) in vec.iter().enumerate() { }

// break/continue con labels
'outer: for i in 0..10 {
    for j in 0..10 {
        if i == j { break 'outer; }
    }
}

// Retorno desde loop
let resultado = loop {
    break 42;  // Expresión de break
};
```

### 6.3 `match` exhaustivo

```rust
enum Color { Rojo, Verde, Azul }

fn imprimir(c: Color) {
    match c {
        Color::Rojo => println!("Rojo"),
        Color::Verde => println!("Verde"),
        Color::Azul => println!("Azul"),
        // Sin _: el compilador verifica exhaustividad
    }
}
```

---

## 7. Funciones, closures e iteradores

### 7.1 Funciones

```rust
// Declaración
fn sumar(a: i32, b: i32) -> i32 {
    a + b  // Expresión final sin ; = retorno implícito
}

// Early return
fn dividir(a: f64, b: f64) -> Option<f64> {
    if b == 0.0 { return None; }
    Some(a / b)
}

// Funciones divergentes (never return)
fn panico() -> ! {
    panic!("Error irrecuperable");
}
```

### 7.2 Closures (anónimas, capturan entorno)

```rust
let suma = |a, b| a + b;           // Inferencia de tipos
let suma_tipada = |a: i32, b: i32| -> i32 { a + b };

// Captura por referencia (por defecto)
let x = 10;
let c = || println!("x = {}", x);  // Captura &x

// Captura por move (ownership)
let v = vec![1, 2, 3];
let c = move || println!("{:?}", v);  // v movido al closure

// Traits de closures
// Fn:      &self  - puede llamarse múltiples veces, captura &T
// FnMut:   &mut self - puede mutar captures, captura &mut T
// FnOnce:  self - consume captures, captura T (move)
fn aplicar<F: FnOnce(i32) -> i32>(f: F, x: i32) -> i32 {
    f(x)
}
```

### 7.3 Iteradores: cero overhead abstractions

```rust
let v = vec![1, 2, 3, 4, 5];

// Métodos consumidores (consumen iterator)
let suma: i32 = v.iter().sum();
let producto: i32 = v.iter().product();
let max = v.iter().max();

// Métodos adaptadores (lazy, devuelven Iterator)
let pares: Vec<_> = v.iter()
    .filter(|x| x % 2 == 0)
    .map(|x| x * 10)
    .collect();  // [20, 40]

// collect: FromIterator trait
let set: std::collections::HashSet<_> = v.iter().cloned().collect();

// Iteradores infinitos
let infinitos = std::iter::repeat(42).take(5);

// Zip, enumerate, windows
for (i, val) in v.iter().enumerate() { }
for (a, b) in v1.iter().zip(v2.iter()) { }
```

### 7.4 `impl Trait` en retorno y argumentos (2018)

```rust
// Argumento: genérico implícito
fn procesar(iter: impl Iterator<Item = i32>) -> i32 {
    iter.sum()
}

// Retorno: tipo concreto oculto (zero-cost)
fn pares_hasta(n: i32) -> impl Iterator<Item = i32> {
    (0..n).filter(|x| x % 2 == 0)
}

// Diferencia: impl Trait en retorno = un tipo concreto; genérico = polimórfico
```

---

## 8. Estructuras de datos: structs, enums, tuples

### 8.1 Structs

```rust
// Classic struct
struct Usuario {
    nombre: String,
    edad: u32,
    activo: bool,
}

// Tuple struct
struct Color(u8, u8, u8);
struct Punto(i32, i32);

// Unit struct (zero-sized)
struct Marcador;

// Instanciación
let u = Usuario { nombre: "Ana".into(), edad: 30, activo: true };
let c = Color(255, 0, 0);
let p = Punto(10, 20);

// Acceso
u.nombre
c.0
p.1

// Struct update syntax
let u2 = Usuario { nombre: "Bob".into(), ..u };  // edad, activo de u
```

### 8.2 Enums (Algebraic Data Types)

```rust
enum Opcion<T> {
    Algun(T),
    Ninguno,
}

enum Resultado<T, E> {
    Ok(T),
    Err(E),
}

// Enum con datos variados
enum Evento {
    TeclaPresionada(char),
    Click { x: i32, y: i32 },
    Movimiento(i32, i32),
    Salir,
}

// Uso
let e = Evento::Click { x: 10, y: 20 };
match e {
    Evento::TeclaPresionada(c) => println!("Tecla: {}", c),
    Evento::Click { x, y } => println!("Click en {}, {}", x, y),
    Evento::Movimiento(dx, dy) => println!("Mov: {}, {}", dx, dy),
    Evento::Salir => println!("Saliendo"),
}
```

### 8.3 `Option<T>` y `Result<T, E>` - La base del manejo de errores

```rust
// Option: valor opcional
let alguno: Option<i32> = Some(42);
let ninguno: Option<i32> = None;

// Métodos clave
alguno.is_some();           // true
alguno.unwrap();            // 42 (panic si None)
alguno.unwrap_or(0);        // 42
alguno.map(|x| x * 2);      // Some(84)
alguno.and_then(|x| Some(x + 1)); // Some(43)

// Result: éxito o error
fn leer_archivo(path: &str) -> Result<String, std::io::Error> {
    std::fs::read_to_string(path)
}

match leer_archivo("a.txt") {
    Ok(contenido) => println!("{}", contenido),
    Err(e) => eprintln!("Error: {}", e),
}
```

---

## 9. Generics, traits y bounds

### 9.1 Generics

```rust
fn maximo<T: PartialOrd>(a: T, b: T) -> T {
    if a > b { a } else { b }
}

struct Contenedor<T> {
    valor: T,
}

impl<T> Contenedor<T> {
    fn nuevo(valor: T) -> Self { Self { valor } }
    fn obtener(&self) -> &T { &self.valor }
}

// Multiple bounds
fn imprimir<T: std::fmt::Display + std::fmt::Debug>(x: T) {
    println!("{} - {:?}", x, x);
}

// Where clause (más legible para bounds complejos)
fn complejo<T, U>(t: T, u: U) -> i32
where
    T: Clone + std::fmt::Debug,
    U: Into<i32>,
{
    u.into()
}
```

### 9.2 Traits: definición e implementación

```rust
// Definición
trait Serializar {
    fn to_bytes(&self) -> Vec<u8>;
    fn from_bytes(bytes: &[u8]) -> Result<Self, Error> where Self: Sized;
}

// Implementación para tipo propio
impl Serializar for Usuario {
    fn to_bytes(&self) -> Vec<u8> {
        bincode::serialize(self).unwrap()
    }
    fn from_bytes(bytes: &[u8]) -> Result<Self, Error> {
        bincode::deserialize(bytes)
    }
}

// Implementación para tipo externo (orphan rule: trait o tipo debe ser local)
// impl Serializar for String { ... } // ERROR: ambos externos
// Solución: newtype wrapper
struct MiString(String);
impl Serializar for MiString { ... }
```

### 9.3 Traits estándar clave

| Trait | Uso |
|-------|-----|
| `Clone` | `clone()` - copia profunda explícita |
| `Copy` | Bitwise copy implícita (marker) |
| `Default` | `default()` - valor por defecto |
| `PartialEq` / `Eq` | `==`, `!=` |
| `PartialOrd` / `Ord` | `<`, `>`, `<=`, `>=` |
| `Hash` | Para `HashMap`/`HashSet` keys |
| `Debug` | `{:?}` formatting |
| `Display` | `{}` formatting |
| `From` / `Into` | Conversiones infalibles |
| `TryFrom` / `TryInto` | Conversiones fallibles |
| `Deref` / `DerefMut` | Smart pointer coercion (`*x`) |
| `Drop` | Destructor (`drop(&mut self)`) |
| `Send` / `Sync` | Thread safety markers (auto) |
| `Sized` / `?Sized` | Tamaño conocido en compile-time |
| `Fn` / `FnMut` / `FnOnce` | Callable traits |

### 9.4 Trait objects (`dyn Trait`) vs `impl Trait`

```rust
// Trait object: dynamic dispatch (vtable), heap allocation usual
let objetos: Vec<Box<dyn Serializar>> = vec![
    Box::new(Usuario::new()),
    Box::new(Otro::new()),
];

// impl Trait: static dispatch, monomorphization
fn procesar_static(item: impl Serializar) { ... }

// dyn Trait en retorno (requiere boxing)
fn crear_dinamico() -> Box<dyn Serializar> {
    Box::new(Usuario::new())
}
```

### 9.5 Associated types vs Generics

```rust
// Associated type: un tipo por implementación
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
}

// Uso: Iterator<Item = i32>

// Generics: múltiples implementaciones por tipo
trait ConvertirA<T> {
    fn convertir(self) -> T;
}
```

---

## 10. Lifetimes (tiempos de vida)

### 10.1 Elided lifetimes (reglas automáticas)

1. Cada parámetro `&`/`&mut` obtiene su propio lifetime
2. Si hay **un solo** input lifetime, se asigna a todos los outputs
3. Si hay `&self`/`&mut self`, su lifetime se asigna a outputs

```rust
// Estas firmas son equivalentes:
fn primero(s: &str) -> &str;
fn primero<'a>(s: &'a str) -> &'a str;

fn mas_largo(s1: &str, s2: &str) -> &str;  // ERROR: ambiguo
fn mas_largo<'a>(s1: &'a str, s2: &'a str) -> &'a str;  // OK

fn get_self(&self) -> &str;  // &'a self -> &'a str
```

### 10.2 Lifetime annotations explícitas

```rust
struct Config<'a> {
    nombre: &'a str,
    valor: &'a str,
}

impl<'a> Config<'a> {
    fn nuevo(nombre: &'a str, valor: &'a str) -> Self {
        Self { nombre, valor }
    }
}

// Static lifetime: vive todo el programa
let s: &'static str = "literal";
const CONST: &'static str = "constante";
```

### 10.3 Higher-Ranked Trait Bounds (HRTB)

```rust
// for<'a> significa "para cualquier lifetime 'a"
fn aplicar<F>(f: F) 
where 
    F: for<'a> Fn(&'a str) -> &'a str 
{
    let s = String::from("hola");
    let r = f(&s);
    println!("{}", r);
}
```

### 10.4 Lifetime subtyping y variance

- `&'long T` puede usarse donde se espera `&'short T` (covariante)
- `&mut T` es **invariante** en `T` y lifetime
- `Box<T>`, `Vec<T>` son covariantes en `T`
- `Cell<T>`, `RefCell<T>` son invariantes en `T`

---

## 11. Manejo de errores: `Result`, `Option`, `?`

### 11.1 El operador `?` (propagación)

```rust
use std::fs::File;
use std::io::{self, Read};

fn leer_archivo(path: &str) -> Result<String, io::Error> {
    let mut archivo = File::open(path)?;      // Retorna Err si falla
    let mut contenido = String::new();
    archivo.read_to_string(&mut contenido)?;  // Retorna Err si falla
    Ok(contenido)
}

// ? en main (main retorna Result)
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let c = leer_archivo("a.txt")?;
    println!("{}", c);
    Ok(())
}
```

### 11.2 `Option` con `?`

```rust
fn primer_caracter(s: &str) -> Option<char> {
    s.chars().next()  // Option<char>
}

fn procesar(s: &str) -> Option<String> {
    let c = primer_caracter(s)?;  // Propaga None
    Some(c.to_uppercase().to_string())
}
```

### 11.3 Combinadores funcionales

```rust
// Option
Some(5).map(|x| x * 2)              // Some(10)
None.map(|x| x * 2)                 // None
Some(5).and_then(|x| Some(x + 1))   // Some(6)
Some(5).or_else(|| Some(10))        // Some(5)
None.or_else(|| Some(10))           // Some(10)

// Result
Ok(5).map(|x| x * 2)                // Ok(10)
Err("err").map(|x| x * 2)           // Err("err")
Ok(5).and_then(|x| Ok(x + 1))       // Ok(6)
Err("e").or_else(|_| Ok(10))        // Ok(10)
```

### 11.4 Crates recomendados para errores

| Crate | Uso |
|-------|-----|
| `anyhow` | `Result<T, anyhow::Error>` - errores ad-hoc con context |
| `thiserror` | `#[derive(Error)]` - errores tipados para librerías |
| `eyre` | Similar a `anyhow` con más features |
| `snafu` | Errores estructurados con macros |

**`anyhow` ejemplo:**
```rust
use anyhow::{Context, Result};

fn procesar() -> Result<()> {
    let contenido = std::fs::read_to_string("config.toml")
        .context("No se pudo leer config.toml")?;
    let config: Config = toml::from_str(&contenido)
        .context("Config TOML inválido")?;
    Ok(())
}
```

**`thiserror` ejemplo:**
```rust
use thiserror::Error;

#[derive(Error, Debug)]
enum MiError {
    #[error("Archivo no encontrado: {0}")]
    NoEncontrado(String),
    #[error("Parse error: {0}")]
    Parse(#[from] toml::de::Error),
    #[error(transparent)]
    Io(#[from] std::io::Error),
}
```

---

## 12. Smart pointers y interior mutability

### 12.1 `Box<T>` - Heap allocation, ownership único

```rust
let b = Box::new(42);           // Box<i32>
let v = Box::new(vec![1,2,3]);  // Box<Vec<i32>>

// Recursividad: enum con Box
enum Lista<T> {
    Nodo(T, Box<Lista<T>>),
    Fin,
}

// Deref coercion: &Box<T> -> &T automáticamente
fn toma_ref(x: &i32) { println!("{}", x); }
toma_ref(&b);  // &Box<i32> -> &i32
```

### 12.2 `Rc<T>` / `Arc<T>` - Reference counting (shared ownership)

| Tipo | Thread-safe | Uso |
|------|-------------|-----|
| `Rc<T>` | No (`!Send`, `!Sync`) | Single-thread, gráficos, caches |
| `Arc<T>` | Sí (`Send` + `Sync` si `T: Send + Sync`) | Multi-thread |

```rust
use std::rc::Rc;
use std::sync::Arc;

let rc = Rc::new(vec![1,2,3]);
let rc2 = Rc::clone(&rc);  // Incrementa strong count
assert_eq!(Rc::strong_count(&rc), 2);

let arc = Arc::new(std::sync::Mutex::new(0));
let arc2 = Arc::clone(&arc);
// Enviar a otro hilo...
```

### 12.3 `Weak<T>` - Referencias débiles (romper ciclos)

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Nodo {
    valor: i32,
    padre: RefCell<Weak<Nodo>>,
    hijos: RefCell<Vec<Rc<Nodo>>>,
}

let raiz = Rc::new(Nodo { valor: 1, padre: RefCell::new(Weak::new()), hijos: RefCell::new(vec![]) });
let hijo = Rc::new(Nodo { valor: 2, padre: RefCell::new(Rc::downgrade(&raiz)), hijos: RefCell::new(vec![]) });
raiz.hijos.borrow_mut().push(Rc::clone(&hijo));
// Sin cycle: padre es Weak
```

### 12.4 Interior mutability: `Cell`, `RefCell`, `Mutex`, `RwLock`, `Atomic*`

| Tipo | Acceso | Thread-safe | Overhead |
|------|--------|-------------|----------|
| `Cell<T>` | `get`/`set` (Copy types) | No | Cero |
| `RefCell<T>` | `borrow`/`borrow_mut` (runtime check) | No | Branch check |
| `Mutex<T>` | `lock()` → `MutexGuard` | Sí | OS mutex |
| `RwLock<T>` | `read()`/`write()` | Sí | OS rwlock |
| `Atomic*` | `load`/`store`/`fetch_add` | Sí | HW atomic |

```rust
use std::cell::RefCell;
use std::sync::{Mutex, Arc};

let data = RefCell::new(vec![1,2,3]);
data.borrow_mut().push(4);  // Panic si ya hay borrow activo

// Thread-safe
let shared = Arc::new(Mutex::new(0));
let shared2 = Arc::clone(&shared);
std::thread::spawn(move || {
    *shared2.lock().unwrap() += 1;
}).join().unwrap();
```

---

## 13. Concurrencia: hilos, channels, atomics, `Sync`/`Send`

### 13.1 Hilos: `std::thread`

```rust
use std::thread;
use std::time::Duration;

let handle = thread::spawn(|| {
    for i in 1..=5 {
        println!("Hilo: {}", i);
        thread::sleep(Duration::from_millis(100));
    }
});

for i in 1..=3 {
    println!("Main: {}", i);
    thread::sleep(Duration::from_millis(100));
}

handle.join().unwrap();  // Espera fin
```

### 13.2 `scoped threads` (2022): prestan datos del stack

```rust
use std::thread;

let mut datos = vec![1, 2, 3];

thread::scope(|s| {
    s.spawn(|| {
        println!("Datos: {:?}", datos);  // &datos prestado
    });
    s.spawn(|| {
        datos.push(4);  // &mut datos prestado (exclusivo)
    });
}); // Todos los hilos terminan aquí; datos sigue válido
```

### 13.3 Channels: `std::sync::mpsc` (multi-producer, single-consumer)

```rust
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel();

thread::spawn(move || {
    let mensajes = vec!["hola", "mundo", "rust"];
    for m in mensajes {
        tx.send(m).unwrap();
        thread::sleep(Duration::from_millis(100));
    }
});

for recibido in rx {
    println!("Recibido: {}", recibido);
}
// rx itera hasta que todos los tx se dropean
```

### 13.4 `crossbeam::channel` (más features: bounded, multi-consumer, select)

```rust
use crossbeam::channel::{bounded, select};

let (tx, rx) = bounded(10);  // Bounded channel

// select! macro para múltiples canales
select! {
    recv(rx) -> msg => println!("Recibido: {:?}", msg),
    default => println!("Nada disponible"),
}
```

### 13.5 Atomics y memory ordering

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::thread;

static CONTADOR: AtomicUsize = AtomicUsize::new(0);

fn incrementar() {
    CONTADOR.fetch_add(1, Ordering::SeqCst);
}

// Ordering:
// Relaxed: solo atomicidad
// Acquire: load - sincroniza con release store
// Release: store - sincroniza con acquire load
// AcqRel: RMW - ambos
// SeqCst: consistencia secuencial global (default)
```

### 13.6 `Send` y `Sync` - Marcadores de thread safety (auto-deducidos)

| Trait | Significado | Tipos que lo implementan |
|-------|-------------|--------------------------|
| `Send` | Seguro transferir ownership a otro hilo | `i32`, `String`, `Vec`, `Box`, `Arc<T>` (si `T: Send`), `Mutex<T>` |
| `!Send` | NO seguro transferir | `Rc<T>`, `RefCell<T>`, `*mut T`, `MutexGuard` |
| `Sync` | Seguro compartir `&T` entre hilos | `i32`, `&T` (si `T: Sync`), `Arc<T>` (si `T: Sync`), `Mutex<T>` |
| `!Sync` | NO seguro compartir | `RefCell<T>`, `Cell<T>`, `UnsafeCell<T>` |

> **Regla:** `T: Sync` ⇔ `&T: Send`. El compilador deduce automáticamente; `unsafe impl Send/Sync` solo para código `unsafe` propio.

### 13.7 `parking_lot` - Mutex/RwLock más rápidos

```rust
use parking_lot::{Mutex, RwLock};

let mutex = Mutex::new(0);
let guard = mutex.lock();  // Más rápido que std::sync::Mutex
*guard += 1;
```

---

## 14. Programación asíncrona: `async`/`await`, `Future`, runtimes

### 14.1 Futures y `async`/`await`

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

// Future trait (simplificado)
trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

// async fn → devuelve impl Future
async fn obtener_datos() -> String {
    // .await suspende hasta que el future esté listo
    let datos = descargar().await;
    procesar(datos).await
}

// .await solo en async fn / async block
async fn main() {
    let resultado = obtener_datos().await;
    println!("{}", resultado);
}
```

### 14.2 Runtimes: `tokio` (estándar de facto)

```toml
# Cargo.toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]  // Inicializa runtime multi-thread
async fn main() {
    let handle = tokio::spawn(async {
        sleep(Duration::from_secs(1)).await;
        println!("Tarea completada");
    });
    
    handle.await.unwrap();
    
    // Paralelismo con join!
    let (a, b) = tokio::join!(
        async { sleep(Duration::from_millis(100)).await; "a" },
        async { sleep(Duration::from_millis(200)).await; "b" },
    );
    println!("{}, {}", a, b);  // a, b (total ~200ms)
}
```

### 14.3 `async` traits y `async_trait` crate

```rust
use async_trait::async_trait;

#[async_trait]
trait Repositorio {
    async fn guardar(&self, dato: String) -> Result<(), Error>;
    async fn obtener(&self, id: u64) -> Result<String, Error>;
}

struct PostgresRepo { pool: sqlx::PgPool }

#[async_trait]
impl Repositorio for PostgresRepo {
    async fn guardar(&self, dato: String) -> Result<(), Error> {
        sqlx::query("INSERT INTO datos (contenido) VALUES ($1)")
            .bind(dato)
            .execute(&self.pool)
            .await?;
        Ok(())
    }
    // ...
}
```

### 14.4 Streams: `futures::stream` / `tokio_stream`

```rust
use futures::stream::{self, StreamExt};
use tokio::time::{interval, Duration};

let mut stream = stream::iter(1..=10)
    .then(|x| async move {
        sleep(Duration::from_millis(10)).await;
        x * 2
    });

while let Some(val) = stream.next().await {
    println!("{}", val);
}

// Interval stream
let mut interval = interval(Duration::from_secs(1));
while interval.next().await.is_some() {
    println!("tick");
}
```

### 14.5 `select!` y `join!` macros

```rust
use tokio::select;

async fn carrera() {
    let tarea1 = async { sleep(Duration::from_secs(1)).await; "lenta" };
    let tarea2 = async { sleep(Duration::from_millis(100)).await; "rápida" };
    
    tokio::select! {
        res = tarea1 => println!("Ganó tarea1: {}", res),
        res = tarea2 => println!("Ganó tarea2: {}", res),
    }
}

// join! espera TODAS
let (r1, r2) = tokio::join!(tarea1, tarea2);
```

### 14.6 Backpressure y bounded channels

```rust
use tokio::sync::mpsc;

let (tx, mut rx) = mpsc::channel(100);  // Bounded: backpressure

tokio::spawn(async move {
    for i in 0..1000 {
        tx.send(i).await.unwrap();  // Bloquea si buffer lleno
    }
});

while let Some(v) = rx.recv().await {
    println!("{}", v);
}
```

### 14.7 `async` drop / `AsyncDrop` (propuesto, no estable aún)

```rust
// Actualmente: usar explicit close/shutdown methods
// Futuro: trait AsyncDrop { async fn drop(&mut self); }
```

---

## 15. Colecciones y algoritmos

### 15.1 `Vec<T>` - Vector dinámico

```rust
let mut v = Vec::new();
v.push(1);
v.extend([2, 3, 4]);

let v = vec![1, 2, 3];  // Macro

// Acceso
v[0]                    // Panic si OOB
v.get(0)                // Option<&T>
v.get_mut(0)            // Option<&mut T>

// Iteración
for x in &v { }         // &T
for x in &mut v { }     // &mut T
for x in v { }          // T (move)

// Capacidad vs longitud
v.len()                 // 3
v.capacity()            // >= 3
v.reserve(100);         // Pre-alloca
v.shrink_to_fit();      // Reduce capacity
```

### 15.2 `HashMap<K, V>` / `HashSet<T>`

```rust
use std::collections::{HashMap, HashSet};

let mut mapa = HashMap::new();
mapa.insert("clave", 42);
mapa.entry("otra").or_insert(0);  // Entry API

// Entry API patrón idiomático
*mapa.entry("contador").or_insert(0) += 1;

// Iteración
for (k, v) in &mapa { }

// HashSet
let mut set = HashSet::new();
set.insert(1);
set.contains(&1);  // true
```

### 15.3 `BTreeMap` / `BTreeSet` - Ordenados

```rust
use std::collections::BTreeMap;

let mut mapa = BTreeMap::new();
mapa.insert(3, "c");
mapa.insert(1, "a");
mapa.insert(2, "b");

// Iteración ordenada por clave
for (k, v) in &mapa { println!("{} -> {}", k, v); }  // 1, 2, 3

// Range queries
for (k, v) in mapa.range(2..=3) { }
```

### 15.4 `VecDeque` - Double-ended queue

```rust
use std::collections::VecDeque;

let mut dq = VecDeque::new();
dq.push_back(1);
dq.push_front(0);
dq.pop_front();  // Some(0)
dq.pop_back();   // Some(1)
```

### 15.5 `BinaryHeap` - Max-heap (priority queue)

```rust
use std::collections::BinaryHeap;

let mut heap = BinaryHeap::new();
heap.push(5);
heap.push(10);
heap.push(1);

while let Some(max) = heap.pop() {
    println!("{}", max);  // 10, 5, 1
}

// Min-heap: invertir Ord o usar Reverse
use std::cmp::Reverse;
let mut min_heap = BinaryHeap::new();
min_heap.push(Reverse(5));
min_heap.push(Reverse(1));
```

---

## 16. Entrada/Salida y sistema de archivos

### 16.1 `std::fs` y `std::io`

```rust
use std::fs;
use std::io::{self, Read, Write, BufReader, BufWriter};
use std::path::Path;

// Lectura completa
let contenido = fs::read_to_string("archivo.txt")?;
let bytes = fs::read("archivo.bin")?;

// Escritura
fs::write("salida.txt", "contenido")?;
fs::write("salida.bin", &[1,2,3])?;

// Streaming (eficiente para archivos grandes)
let mut lector = BufReader::new(fs::File::open("grande.log")?);
let mut linea = String::new();
while lector.read_line(&mut linea)? > 0 {
    procesar(&linea);
    linea.clear();
}

// Path manipulation
let path = Path::new("/home/usuario/documentos/archivo.txt");
path.parent();           // Some("/home/usuario/documentos")
path.file_name();        // Some("archivo.txt")
path.extension();        // Some("txt")
path.join("otro.txt");   // "/home/usuario/documentos/otro.txt"
```

### 16.2 `std::process` - Subprocesos

```rust
use std::process::Command;

let output = Command::new("echo")
    .arg("hola")
    .output()?;  // Captura stdout/stderr

if output.status.success() {
    println!("stdout: {}", String::from_utf8_lossy(&output.stdout));
}

// Piping
use std::process::{Command, Stdio};
let mut child = Command::new("cat")
    .stdin(Stdio::piped())
    .stdout(Stdio::piped())
    .spawn()?;

child.stdin.as_mut().unwrap().write_all(b"input")?;
let output = child.wait_with_output()?;
```

---

## 17. Macros y metaprogramación

### 17.1 `macro_rules!` - Macros declarativas

```rust
macro_rules! vec {
    () => { Vec::new() };
    ($($x:expr),+ $(,)?) => {
        {
            let mut v = Vec::new();
            $(v.push($x);)+
            v
        }
    };
}

let v = vec![1, 2, 3];  // Expande a { let mut v = Vec::new(); v.push(1); v.push(2); v.push(3); v }
```

### 17.2 Procedural macros (crates separados)

| Tipo | Uso | Ejemplo |
|------|-----|---------|
| **Derive** | `#[derive(MiTrait)]` | `serde::Serialize`, `thiserror::Error` |
| **Attribute** | `#[mi_attr]` | `#[tokio::main]`, `#[async_trait]` |
| **Function-like** | `mi_macro!(...)` | `format!`, `html!` (yew) |

**Crear derive macro:**
```bash
cargo new mi_derive --lib
# Cargo.toml: proc-macro = true
# src/lib.rs:
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, DeriveInput};

#[proc_macro_derive(Hola)]
pub fn hola_derive(input: TokenStream) -> TokenStream {
    let ast = parse_macro_input!(input as DeriveInput);
    let name = &ast.ident;
    let gen = quote! {
        impl Hola for #name {
            fn saludar() { println!("Hola desde {}!", stringify!(#name)); }
        }
    };
    gen.into()
}
```

### 17.3 `const` evaluation y `const fn`

```rust
const fn fibonacci(n: u64) -> u64 {
    match n {
        0 => 0,
        1 => 1,
        _ => fibonacci(n - 1) + fibonacci(n - 2),
    }
}

const FIB_10: u64 = fibonacci(10);  // Compile-time: 55

// const generics (2021)
fn repetir<const N: usize>(valor: i32) -> [i32; N] {
    [valor; N]
}
let arr = repetir::<5>(42);  // [42, 42, 42, 42, 42]
```

---

## 18. Testing, benchmarks y fuzzing

### 18.1 Unit tests (en el mismo archivo)

```rust
pub fn sumar(a: i32, b: i32) -> i32 { a + b }

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_sumar() {
        assert_eq!(sumar(2, 3), 5);
    }

    #[test]
    #[should_panic(expected = "división por cero")]
    fn test_dividir_cero() {
        dividir(10, 0);
    }
}
```

```bash
cargo test                    # Corre todos los tests
cargo test test_sumar         # Filtra por nombre
cargo test -- --nocapture     // Muestra stdout/stderr
cargo test -- --test-threads=1
```

### 18.2 Integration tests (`tests/`)

```rust
// tests/api_test.rs
use mi_crate::api;

#[test]
fn test_endpoint() {
    let resp = api::health();
    assert_eq!(resp.status, 200);
}
```

### 18.3 Doc tests (ejemplos en doc comments)

```rust
/// Suma dos números.
/// 
/// # Examples
/// ```
/// assert_eq!(mi_crate::sumar(2, 3), 5);
/// ```
pub fn sumar(a: i32, b: i32) -> i32 { a + b }
```

```bash
cargo test --doc  # Solo doc tests
```

### 18.4 Benchmarks con `criterion`

```toml
# Cargo.toml
[dev-dependencies]
criterion = "0.5"

[[bench]]
name = "mi_bench"
harness = false
```

```rust
// benches/mi_bench.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn bench_sumar(c: &mut Criterion) {
    c.bench_function("sumar", |b| b.iter(|| sumar(black_box(2), black_box(3))));
}

criterion_group!(benches, bench_sumar);
criterion_main!(benches);
```

```bash
cargo bench
```

### 18.5 Fuzzing con `cargo-fuzz` (libFuzzer)

```bash
cargo install cargo-fuzz
cargo fuzz init
# Edita fuzz/fuzz_target_1.rs
cargo fuzz run fuzz_target_1
```

```rust
// fuzz/fuzz_target_1.rs
#![no_main]
use libfuzzer_sys::fuzz_target;
use mi_crate::parsear;

fuzz_target!(|data: &[u8]| {
    if let Ok(s) = std::str::from_utf8(data) {
        let _ = parsear(s);
    }
});
```

### 18.6 Property-based testing con `proptest`

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn suma_conmutativa(a in -1000..1000i32, b in -1000..1000i32) {
        assert_eq!(sumar(a, b), sumar(b, a));
    }
}
```

---

## 19. Seguridad, `unsafe` y FFI

### 19.1 `unsafe` Rust: superpoderes controlados

`unsafe` permite 5 operaciones que el compilador no verifica:

1. **Desreferenciar raw pointers** (`*const T`, `*mut T`)
2. **Llamar funciones `unsafe`** (FFI, intrinsics)
3. **Acceder/mutear `static mut` variables**
4. **Implementar `unsafe traits`** (`Send`, `Sync`)
5. **Acceder a campos de `union`**

```rust
// Raw pointers
let x = 42;
let ptr = &x as *const i32;
let mut y = 10;
let mut_ptr = &mut y as *mut i32;

unsafe {
    println!("{}", *ptr);     // Lectura
    *mut_ptr = 20;            // Escritura
}

// Reglas de seguridad:
// - Raw pointers pueden ser nulos, dangling, unaligned
// - El programador garantiza validez
// - Encapsular unsafe en API segura (safe abstraction)
```

### 19.2 FFI: llamando C desde Rust

```rust
// lib.rs
use std::ffi::{CStr, CString};
use std::os::raw::c_char;

#[link(name = "mi_c_lib")]
extern "C" {
    fn mi_funcion_c(input: *const c_char) -> *mut c_char;
    fn free_string(ptr: *mut c_char);
}

pub fn llamar_c(input: &str) -> Result<String, std::ffi::NulError> {
    let c_input = CString::new(input)?;
    unsafe {
        let c_result = mi_funcion_c(c_input.as_ptr());
        if c_result.is_null() {
            return Err("NULL from C".into());
        }
        let result = CStr::from_ptr(c_result).to_string_lossy().into_owned();
        free_string(c_result);
        Ok(result)
    }
}
```

```c
// mi_c_lib.c
#include <stdlib.h>
#include <string.h>

char* mi_funcion_c(const char* input) {
    char* result = malloc(strlen(input) + 10);
    sprintf(result, "C dice: %s", input);
    return result;
}

void free_string(char* ptr) {
    free(ptr);
}
```

**Compilación con `build.rs`:**
```rust
// build.rs
fn main() {
    cc::Build::new()
        .file("src/mi_c_lib.c")
        .compile("mi_c_lib");
}
```

### 19.3 `bindgen` - Generar bindings automáticamente

```bash
# build.rs
fn main() {
    let bindings = bindgen::Builder::default()
        .header("wrapper.h")
        .generate()
        .expect("bindgen failed");
    
    bindings
        .write_to_file("src/bindings.rs")
        .expect("write failed");
}
```

### 19.4 `cxx` - FFI seguro para C++

```toml
# Cargo.toml
[dependencies]
cxx = "1.0"
cxx-build = "1.0"
```

```rust
// bridge.rs
#[cxx::bridge]
mod ffi {
    unsafe extern "C++" {
        include!("mi_cpp.hpp");
        type MiClaseCpp;
        fn nueva_instancia() -> UniquePtr<MiClaseCpp>;
        fn metodo(&self) -> i32;
    }
}
```

### 19.5 Auditoría de dependencias

```bash
cargo install cargo-audit
cargo audit              # Revisa vulnerabilidades conocidas (RustSec)
cargo audit --fix        # Sugiere actualizaciones
```

---

## 20. Buenas prácticas y Rust API Guidelines

### 20.1 Convenciones de nomenclatura

| Elemento | Convención |
|----------|------------|
| Crates, módulos, variables, funciones, métodos | `snake_case` |
| Tipos (structs, enums, traits, type aliases) | `PascalCase` |
| Constantes, statics | `SCREAMING_SNAKE_CASE` |
| Macros | `snake_case!` |
| Lifetimes | `'a`, `'b`, `'short`, `'long` |
| Genéricos de tipo | `T`, `U`, `V`, `K`, `V`, `E` (Error), `F` (Fn) |
| Features | `snake-case` |

### 20.2 Rust API Guidelines (resumen)

Ver [rust-lang.github.io/api-guidelines](https://rust-lang.github.io/api-guidelines/):

| Guía | Descripción |
|------|-------------|
| **C-NAME** | Crate name: corto, descriptivo, `snake_case` |
| **C-GOOD-NAME** | Nombres claros, evita abreviaciones |
| **C-DOC** | Documenta todos los items públicos con `///` |
| **C-EXAMPLE** | Incluye ejemplos en doc comments (corren como tests) |
| **C-CONV** | Convenciones de naming consistentes |
| **C-FEATURE** | Features aditivas, no mutuamente excluyentes |
| **C-UNSTABLE** | Marca APIs inestables con `#[doc(hidden)]` o feature gate |
| **T-NAME** | Type names: `PascalCase`, sustantivos |
| **M-NAME** | Method names: verbos imperativos (`get`, `set`, `calculate`) |
| **M-SELF** | `&self` para inmutables, `&mut self` para mutables, `self` para consuming |
| **M-ARG** | Argumentos: `snake_case`, preferir `impl Trait` sobre genéricos simples |
| **M-RET** | Retornos: `Result` para fallos, `Option` para ausencia, tuplas para múltiples |
| **G-GENERIC** | Genéricos solo cuando necesario; `impl Trait` en args/retorno |
| **G-TRAIT** | Traits para comportamiento compartido; sealed traits para control |
| **E-ERROR** | Errores: `thiserror` para libs, `anyhow` para binarios |
| **E-RESULT** | `Result<T, E>` donde `E: std::error::Error + Send + Sync + 'static` |
| **S-MUT** | Interior mutability: documentar thread-safety |
| **S-SYNC** | `Send`/`Sync` automáticos; `unsafe impl` solo con justificación |

### 20.3 Clippy lints esenciales

```bash
cargo clippy -- -D warnings  # Trata warnings como errores

# Lints recomendados (ya en default):
# clippy::all, clippy::correctness, clippy::suspicious, clippy::complexity, clippy::perf, clippy::style, clippy::pedantic, clippy::nursery, clippy::cargo

# Permitir algunos pedantic en proyecto:
# clippy::missing_docs_in_private_items
# clippy::module_name_repetitions
```

### 20.4 `rustfmt` - Formateo automático

```bash
cargo fmt              # Formatea todo el proyecto
cargo fmt --check      # Solo verifica (CI)
```

**`rustfmt.toml` personalizado:**
```toml
# rustfmt.toml
edition = "2024"
max_width = 100
tab_spaces = 4
hard_tabs = false
newline_style = "Unix"
use_small_heuristics = "Max"
fn_args_layout = "Tall"
brace_style = "SameLineWhere"
control_brace_style = "AlwaysSameLine"
```

---

## 21. Herramientas: `cargo`, `clippy`, `rustfmt`, `miri`, `cargo-audit`

### 21.1 Resumen de comandos

| Comando | Propósito |
|---------|-----------|
| `cargo build` / `cargo build --release` | Compilar |
| `cargo run` / `cargo run --release` | Compilar y ejecutar |
| `cargo check` | Type-check rápido (sin codegen) |
| `cargo test` / `cargo test --lib` / `cargo test --test name` | Tests |
| `cargo bench` | Benchmarks (criterion) |
| `cargo doc --open` | Genera y abre docs |
| `cargo clippy` / `cargo clippy -- -D warnings` | Lints |
| `cargo fmt` / `cargo fmt --check` | Formateo |
| `cargo clean` | Limpia `target/` |
| `cargo update` | Actualiza `Cargo.lock` |
| `cargo tree` / `cargo tree -d` | Árbol deps / duplicados |
| `cargo audit` | Vulnerabilidades (RustSec) |
| `cargo outdated` | Deps desactualizadas |
| `cargo deny check` | Políticas de licencias, deps, bans |
| `cargo machete` | Deps no usadas |
| `cargo udeps` | Deps no usadas (nightly) |

### 21.2 `miri` - Interpretador para detectar UB

```bash
rustup component add miri
cargo miri setup
cargo miri test           # Corre tests bajo Miri (detecta UB, leaks, data races)
cargo miri run            # Ejecuta binario bajo Miri
```

**Qué detecta Miri:**
- Use-after-free, double-free, memory leaks
- Data races (con `-Zmiri-track-pointer-tag`)
- Invalid memory access (OOB, unaligned, null)
- Violaciones de aliasing (`&mut` vs `&`)
- Comportamiento indefinido en `unsafe`

### 21.3 `cargo-deny` - Políticas de supply chain

```toml
# deny.toml
[licenses]
allow = ["MIT", "Apache-2.0", "BSD-3-Clause", "ISC"]
deny = ["GPL-3.0"]

[bans]
multiple-versions = "warn"
highlight = ["openssl", "ring"]

[advisories]
db = "https://github.com/RustSec/advisory-db"
```

```bash
cargo install cargo-deny
cargo deny check
```

### 21.4 `cargo-expand` - Ver expansión de macros

```bash
cargo install cargo-expand
cargo expand            # Expande macros, derive, etc.
cargo expand --test mi_test
```

### 21.5 `cargo-tarpaulin` - Code coverage

```bash
cargo install cargo-tarpaulin
cargo tarpaulin --out Html
```

---

## 22. Ejemplos prácticos explicados paso a paso

### 22.1 Ejemplo 1: CLI tool con `clap` (derive API) y `anyhow`

**Objetivo:** Procesar archivos CSV, filtrar columnas, exportar JSON.

```toml
# Cargo.toml
[dependencies]
clap = { version = "4", features = ["derive"] }
anyhow = "1.0"
csv = "1.3"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

```rust
// src/main.rs
use clap::Parser;
use anyhow::{Context, Result};
use std::path::PathBuf;

#[derive(Parser, Debug)]
#[command(name = "csv2json", version, about = "Convierte CSV a JSON")]
struct Args {
    /// Archivo CSV de entrada
    #[arg(short, long)]
    input: PathBuf,
    
    /// Archivo JSON de salida (stdout si no se especifica)
    #[arg(short, long)]
    output: Option<PathBuf>,
    
    /// Columnas a incluir (separadas por comas)
    #[arg(short, long, value_delimiter = ',')]
    columns: Option<Vec<String>>,
    
    /// Delimitador CSV
    #[arg(short, long, default_value = ",")]
    delimiter: char,
}

#[derive(serde::Deserialize, serde::Serialize)]
struct Registro {
    #[serde(flatten)]
    campos: std::collections::HashMap<String, String>,
}

fn main() -> Result<()> {
    let args = Args::parse();
    
    let mut rdr = csv::ReaderBuilder::new()
        .delimiter(args.delimiter as u8)
        .from_path(&args.input)
        .with_context(|| format!("No se pudo abrir {}", args.input.display()))?;
    
    let headers = rdr.headers()?.clone();
    let indices: Vec<usize> = if let Some(cols) = &args.columns {
        cols.iter()
            .map(|c| headers.iter().position(|h| h == c)
                .with_context(|| format!("Columna no encontrada: {}", c)))
            .collect::<Result<_>>()?
    } else {
        (0..headers.len()).collect()
    };
    
    let mut registros = Vec::new();
    for result in rdr.deserialize() {
        let mut registro: Registro = result?;
        // Filtrar columnas
        let filtrado: std::collections::HashMap<_, _> = indices.iter()
            .filter_map(|&i| headers.get(i).map(|h| (h.to_string(), registro.campos.remove(h).unwrap_or_default())))
            .collect();
        registro.campos = filtrado;
        registros.push(registro);
    }
    
    let json = serde_json::to_string_pretty(&registros)?;
    
    match args.output {
        Some(path) => fs::write(path, json)?,
        None => println!("{}", json),
    }
    
    Ok(())
}
```

---

### 22.2 Ejemplo 2: Servidor HTTP async con `axum` + `tokio` + `tracing`

```toml
# Cargo.toml
[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }
tracing = { version = "0.1", features = ["std"] }
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
uuid = { version = "1.0", features = ["v4", "serde"] }
anyhow = "1.0"
```

```rust
// src/main.rs
use axum::{
    extract::{Path, State, Json},
    http::StatusCode,
    response::IntoResponse,
    routing::{get, post},
    Router,
};
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;
use tracing::{info, error};
use uuid::Uuid;

#[derive(Debug, Clone, Serialize, Deserialize)]
struct Usuario {
    id: Uuid,
    nombre: String,
    email: String,
}

#[derive(Deserialize)]
struct CrearUsuario {
    nombre: String,
    email: String,
}

type Db = Arc<RwLock<HashMap<Uuid, Usuario>>>;

async fn saludar() -> &'static str {
    "¡Hola, Axum!"
}

async fn listar_usuarios(State(db): State<Db>) -> impl IntoResponse {
    let db = db.read().await;
    Json(db.values().cloned().collect::<Vec<_>>())
}

async fn crear_usuario(
    State(db): State<Db>,
    Json(payload): Json<CrearUsuario>,
) -> Result<impl IntoResponse, (StatusCode, String)> {
    let usuario = Usuario {
        id: Uuid::new_v4(),
        nombre: payload.nombre,
        email: payload.email,
    };
    db.write().await.insert(usuario.id, usuario.clone());
    info!(id = %usuario.id, "Usuario creado");
    Ok((StatusCode::CREATED, Json(usuario)))
}

async fn obtener_usuario(
    State(db): State<Db>,
    Path(id): Path<Uuid>,
) -> Result<Json<Usuario>, (StatusCode, String)> {
    let db = db.read().await;
    db.get(&id)
        .cloned()
        .map(Json)
        .ok_or((StatusCode::NOT_FOUND, "Usuario no encontrado".into()))
}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    tracing_subscriber::fmt()
        .json()
        .with_env_filter("info")
        .init();
    
    let db: Db = Arc::new(RwLock::new(HashMap::new()));
    
    let app = Router::new()
        .route("/", get(saludar))
        .route("/usuarios", get(listar_usuarios).post(crear_usuario))
        .route("/usuarios/:id", get(obtener_usuario))
        .with_state(db);
    
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
    info!("Servidor en http://0.0.0.0:3000");
    axum::serve(listener, app).await?;
    
    Ok(())
}
```

---

### 22.3 Ejemplo 3: Procesamiento paralelo con `rayon` (data parallelism)

```toml
# Cargo.toml
[dependencies]
rayon = "1.10"
anyhow = "1.0"
```

```rust
use rayon::prelude::*;
use anyhow::Result;
use std::time::Instant;

fn procesar_elemento(x: i32) -> i32 {
    // Simula trabajo CPU-intensivo
    let mut r = x;
    for _ in 0..1000 {
        r = r.wrapping_mul(31).wrapping_add(7);
    }
    r
}

fn main() -> Result<()> {
    let datos: Vec<i32> = (0..1_000_000).collect();
    
    // Secuencial
    let inicio = Instant::now();
    let _seq: Vec<_> = datos.iter().map(|&x| procesar_elemento(x)).collect();
    println!("Secuencial: {:?}", inicio.elapsed());
    
    // Paralelo con rayon (cambio de una línea)
    let inicio = Instant::now();
    let _par: Vec<_> = datos.par_iter().map(|&x| procesar_elemento(x)).collect();
    println!("Paralelo: {:?}", inicio.elapsed());
    
    // Reduce paralelo
    let suma: i64 = datos.par_iter().map(|&x| x as i64).sum();
    println!("Suma: {}", suma);
    
    // Búsqueda paralela
    let encontrado = datos.par_iter().find_any(|&&x| x == 42);
    println!("Encontrado 42: {:?}", encontrado);
    
    Ok(())
}
```

---

## 23. Mini proyectos

### 23.1 Proyecto 1: Base de datos key-value embebida (LSM-tree)

**Especificación:**
- `KvStore::open(path) -> Result<KvStore>`
- `set(key: &[u8], value: &[u8]) -> Result<()>`
- `get(key: &[u8]) -> Result<Option<Vec<u8>>>`
- `delete(key: &[u8]) -> Result<()>`
- `scan(prefix: &[u8]) -> impl Iterator<Item = Result<(Vec<u8>, Vec<u8>)>>`
- Persistencia: WAL + SSTables (sorted) + MemTable (skip list)
- Compacción background con `tokio::task::spawn_blocking`
- Crash recovery: replay WAL
- `no_std` compatible opcional para embedded

**Crates sugeridos:** `sled` (referencia), `bincode`, `crc32fast`, `parking_lot`, `crossbeam-skiplist`

---

### 23.2 Proyecto 2: Motor de juego 2D con `bevy` (ECS)

**Especificación:**
- Entidades: jugador, enemigos, proyectiles
- Sistemas: movimiento, colisión, spawn, rendering, input
- Assets: sprites, audio, mapas (Tiled)
- Estados: Menu, Playing, Paused, GameOver
- Networking opcional: `bevy_replicon` para multiplayer

**Conceptos:** ECS (Entity Component System), queries, systems, schedules, assets, input, time, transforms.

---

### 23.3 Proyecto 3: Compilador para lenguaje simple (WASM backend)

**Especificación:**
- Lenguaje: funciones, enteros/flotantes, if/while, arrays, print
- Frontend: `chumsky` (parser combinator) o `lalrpop`
- IR: SSA propio o `cranelift` / `wasmencoder`
- Backend: WebAssembly (`.wasm`) ejecutable en navegador/Wasmtime
- REPL interactivo con `reedline`

**Crates sugeridos:** `chumsky`, `cranelift`, `wasmencoder`, `wat`, `reedline`, `codespan-reporting`

---

## 24. Referencias oficiales y recursos

### 24.1 Documentación oficial

| Recurso | URL | Descripción |
|---------|-----|-------------|
| **The Rust Programming Language** | https://doc.rust-lang.org/book/ | Libro oficial ("The Book") |
| **Rust by Example** | https://doc.rust-lang.org/rust-by-example/ | Ejemplos interactivos |
| **Rust Reference** | https://doc.rust-lang.org/reference/ | Referencia del lenguaje |
| **Standard Library** | https://doc.rust-lang.org/std/ | Docs de `std` |
| **Cargo Book** | https://doc.rust-lang.org/cargo/ | Guía de Cargo |
| **Rustc Book** | https://doc.rust-lang.org/rustc/ | Flags, targets, lint |
| **Edition Guide** | https://doc.rust-lang.org/edition-guide/ | Cambios por edición |
| **API Guidelines** | https://rust-lang.github.io/api-guidelines/ | Diseño de APIs |
| **Rust Blog** | https://blog.rust-lang.org/ | Anuncios de releases |

### 24.2 Libros recomendados

| Libro | Autor | Enfoque |
|-------|-------|---------|
| **Programming Rust** (2nd ed) | Blandy, Orendorff, Tindall | Profundidad, sistemas, 2021 edition |
| **Rust for Rustaceans** | Jon Gjengset | Idiomático, avanzado, patterns |
| **Zero To Production In Rust** | Luca Palmieri | Web backend, testing, observabilidad |
| **Asynchronous Programming in Rust** | Carl Lerche et al. | `async`/`await`, pinning, runtimes |
| **Effective Rust** (próximo) | TBD | Patrones idiomáticos |
| **The Rustonomicon** | Steve Klabnik et al. | `unsafe`, FFI, memoria, UB |

### 24.3 Recursos de aprendizaje

| Recurso | URL | Tipo |
|---------|-----|------|
| **Rustlings** | https://github.com/rust-lang/rustlings | Ejercicios interactivos |
| **Exercism Rust** | https://exercism.org/tracks/rust | Mentored exercises |
| **Rust Playground** | https://play.rust-lang.org/ | Online compiler |
| **Compiler Explorer** | https://godbolt.org/ | Assembly output |
| **This Week in Rust** | https://this-week-in-rust.org/ | Newsletter semanal |
| **Rust Blog (release notes)** | https://blog.rust-lang.org/ | Cada 6 semanas |

### 24.4 Crates esenciales por categoría

| Categoría | Crates |
|-----------|--------|
| **CLI** | `clap`, `argparse`, `console`, `indicatif`, `dialoguer` |
| **Async/Runtime** | `tokio`, `async-std`, `smol`, `futures`, `tokio-util` |
| **Web/HTTP** | `axum`, `actix-web`, `warp`, `hyper`, `reqwest`, `tower` |
| **Serialization** | `serde`, `serde_json`, `bincode`, `rmp-serde`, `toml`, `ron` |
| **Error handling** | `anyhow`, `thiserror`, `eyre`, `snafu` |
| **Logging/Tracing** | `tracing`, `tracing-subscriber`, `tracing-appender`, `tracing-opentelemetry` |
| **Config** | `config`, `figment`, `confy` |
| **Database** | `sqlx`, `diesel`, `sea-orm`, `sled`, `redb`, `rocksdb`, `mongodb` |
| **Testing** | `proptest`, `quickcheck`, `mockall`, `wiremock`, `testcontainers` |
| **Fuzzing** | `cargo-fuzz`, `bolero`, `libfuzzer-sys` |
| **Benchmark** | `criterion`, `iai` (instruction counts) |
| **Async traits** | `async-trait`, `async_fn_in_trait` (Rust 1.75+) |
| **Concurrency** | `crossbeam`, `parking_lot`, `dashmap`, `flume`, `tokio-sync` |
| **Memory** | `bytes`, `byteorder`, `zerocopy`, `mmap` |
| **Math/Geometry** | `nalgebra`, `glam`, `euclid`, `kurbo` |
| **Graphics/Game** | `bevy`, `macroquad`, `fyrox`, `wgpu`, `vulkano`, `ash` |
| **WASM** | `wasm-bindgen`, `web-sys`, `js-sys`, `gloo`, `yew`, `leptos`, `dioxus` |
| **Embedded** | `embassy`, `rtic`, `probe-rs`, `cortex-m`, `stm32` HALs |
| **FFI/Build** | `cc`, `bindgen`, `cxx`, `cxx-build`, `pkg-config` |
| **Observability** | `opentelemetry`, `metrics`, `prometheus`, `tracing-opentelemetry` |

---

## Apéndice A: Referencia rápida Edition 2024

### Cambios clave Edition 2024 (Rust 1.78+)

```rust
// 1. `gen` blocks (generators) - unstable feature
#![feature(gen_blocks)]
let gen = gen {
    yield 1;
    yield 2;
};

// 2. `try` blocks estables
let resultado = try {
    let a = fallible()?;
    let b = fallible2()?;
    a + b
};

// 3. `#[diagnostic]` attributes
#[diagnostic::on_unimplemented(
    message = "tipo `{Self}` no implementa `MiTrait`",
    label = "aquí",
    note = "intenta implementar `MiTrait` para `{Self}`"
)]
trait MiTrait {}

// 4. `inline const` en expresiones
let x = inline const { 1 + 2 };  // Evaluado en compile-time

// 5. `#[unsafe_...]` attributes para documentar unsafe contracts
#[unsafe_no_drop_flag]
struct MiTipo;

// 6. Cargo: `cargo check --tests`, `cargo check --benches`
```

### Feature test macros (cfgs)

```rust
#[cfg(version("1.80"))]          // Versión mínima
#[cfg(feature = "mi_feature")]   // Feature habilitada
#[cfg(target_arch = "x86_64")]   // Arquitectura
#[cfg(target_os = "linux")]      // OS
#[cfg(all(unix, not(target_os = "macos")))]
```

---

## Apéndice B: Checklist de revisión de código Rust

- [ ] `cargo fmt --check` pasa
- [ ] `cargo clippy -- -D warnings` pasa
- [ ] `cargo test` pasa (unit + integration + doc)
- [ ] `cargo miri test` pasa (sin UB)
- [ ] `cargo audit` sin vulnerabilidades
- [ ] `cargo deny check` pasa (licencias, bans, advisories)
- [ ] Documentación `///` en todos los items públicos
- [ ] Ejemplos en doc comments (corren como tests)
- [ ] `Result`/`Option` en lugar de `unwrap`/`expect` en código de producción
- [ ] `anyhow` para binarios, `thiserror` para librerías
- [ ] `Send`/`Sync` correctos (no `unsafe impl` sin justificación)
- [ ] `unsafe` encapsulado, documentado con `// SAFETY:`
- [ ] Lifetimes elided donde posible; explícitos solo cuando necesario
- [ ] `impl Trait` en args/retorno en lugar de genéricos simples
- [ ] `#[must_use]` en tipos que deben usarse (`Result`, `Future`, guards)
- [ ] `const`/`const fn` donde aplique
- [ ] `#[non_exhaustive]` en enums/structs que crecerán
- [ ] `#[derive(Debug, Clone, PartialEq, Eq, Hash)]` apropiadamente
- [ ] `Default` para tipos con valores por defecto sensatos
- [ ] `From`/`Into` para conversiones infalibles; `TryFrom` para fallibles
- [ ] Tests de propiedad (`proptest`) para lógica crítica
- [ ] Benchmarks (`criterion`) para paths calientes
- [ ] `cargo check --tests --benches` compila todo

---

*Fin de la Guía Completa de Rust*  
**Versión:** 1.0 (noviembre 2026)  
**Edition objetivo:** 2024 (Rust 1.78+)  
**Licencia:** Material educativo independiente. Consultar licencias de crates y herramientas referenciadas.