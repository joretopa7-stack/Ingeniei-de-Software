![Logotipo de C++](https://upload.wikimedia.org/wikipedia/commons/1/18/ISO_C%2B%2B_Logo.svg)

# Guía completa de C++

**Versión objetivo:** C++23 (ISO/IEC 14882:2024)  
**Compiladores de referencia:** GCC 14, Clang 18, MSVC 19.40  
**Fecha de referencia:** 18 de noviembre de 2026  
**Nivel:** progresivo, desde fundamentos hasta sistemas avanzados  
**Propósito:** material de estudio y consulta técnica para construir, probar y mantener software moderno en C++.

> El estándar C++23 fue publicado en octubre de 2024. Los compiladores principales implementan la mayoría de sus características: módulos, `std::print`, `std::expected`, `std::mdspan`, `std::flat_map`, `std::generator`, `std::ranges` mejoras, deducing `this`, `if consteval`, `#embed`, atributos `[[assume]]`, etc. Usa `-std=c++23` (GCC/Clang) o `/std:c++23` (MSVC). La imagen enlazada es el logotipo oficial ISO C++; su visualización depende del visor Markdown.

## Índice

1. [Fundamentos y características de C++](#1-fundamentos-y-características-de-c)
2. [Instalación, compiladores y herramientario](#2-instalación-compiladores-y-herramientario)
3. [Sintaxis y semántica modernas](#3-sintaxis-y-semántica-modernas)
4. [Sistema de tipos y deduction](#4-sistema-de-tipos-y-deduction)
5. [Gestión de memoria y ownership](#5-gestión-de-memoria-y-ownership)
6. [Plantillas (templates) y metaprogramación](#6-plantillas-templates-y-metaprogramación)
7. [Conceptos (C++20) y constraints](#7-conceptos-c20-y-constraints)
8. [Módulos (C++20)](#8-módulos-c20)
9. [Corrutinas (C++20) y `std::generator` (C++23)](#9-corrutinas-c20-y-stdgenerator-c23)
10. [Biblioteca estándar: contenedores, algoritmos, rangos](#10-biblioteca-estándar-contenedores-algoritmos-rangos)
11. [Programación funcional: `std::optional`, `std::expected`, `std::variant`](#11-programación-funcional-stdoptional-stdexpected-stdvariant)
12. [Concurrencia y paralelismo](#12-concurrencia-y-paralelismo)
13. [Entrada/Salida: `std::print`, `std::format`, streams](#13-entradasalida-stdprint-stdformat-streams)
14. [Manejo de errores y depuración](#14-manejo-de-errores-y-depuración)
15. [Seguridad y hardening](#15-seguridad-y-hardening)
16. [Buenas prácticas y Core Guidelines](#16-buenas-prácticas-y-core-guidelines)
17. [Herramientas de análisis y calidad](#17-herramientas-de-análisis-y-calidad)
18. [Ejemplos prácticos explicados paso a paso](#18-ejemplos-prácticos-explicados-paso-a-paso)
19. [Mini proyectos](#19-mini-proyectos)
20. [Referencias oficiales y recursos](#20-referencias-oficiales-y-recursos)

---

## 1. Fundamentos y características de C++

### 1.1 Qué es C++ y filosofía de diseño

C++ es un lenguaje de programación **multi-paradigma** (imperativo, OO, genérico, funcional) diseñado por **Bjarne Stroustrup** a partir de 1979 en Bell Labs como "C con clases". Sus principios rectores:

| Principio | Descripción |
|-----------|-------------|
| **Zero-overhead abstraction** | Lo que no usas, no pagas; lo que usas, no podrías escribirlo mejor a mano |
| **Compatibilidad con C** | C++ compite con C en rendimiento y se interopera directamente |
| **Tipado estático fuerte** | Errores en compilación, no en ejecución |
| **Gestión de recursos determinista** | RAII: adquisición en constructor, liberación en destructor |
| **Genéricos en compilación** | Templates: código parametrizado por tipos/valores, instanciado en compilación |
| **Evolución controlada** | Estándar cada ~3 años; retrocompatibilidad alta |

### 1.2 Historia y evolución

| Año | Estándar | Características clave |
|-----|----------|----------------------|
| **1998** | C++98 | Plantillas, STL, excepciones, RTTI, namespaces, `bool` |
| **2003** | C++03 | Correcciones técnicas |
| **2011** | **C++11** | *Revolución*: `auto`, lambdas, move semantics, `unique_ptr`/`shared_ptr`, `nullptr`, `constexpr`, `decltype`, `static_assert`, `thread`, `atomic`, `chrono`, `regex`, range-for, initializer lists, variadic templates |
| **2014** | C++14 | `auto` retorno, lambdas genéricas, `make_unique`, `shared_mutex`, variables template, binary literals, digit separators |
| **2017** | **C++17** | *Madurez*: structured bindings, `if constexpr`, `inline` variables, `std::optional`/`variant`/`any`/`string_view`/`filesystem`, parallel algorithms, `std::apply`, fold expressions, class template argument deduction (CTAD) |
| **2020** | **C++20** | *Otra revolución*: **Módulos**, **Conceptos**, **Corrutinas**, **Ranges**, `std::format`, `std::span`, `std::source_location`, three-way comparison (`<=>`), `constexpr` todo, `std::atomic_ref`, `std::jthread`, `std::stop_token`, feature test macros |
| **2023** | **C++23** | `std::print`/`println`, `std::expected`, `std::mdspan`, `std::flat_map`/`flat_set`, `std::generator`, `std::ranges::to`, `std::views::zip`/`slide`/`stride`/`cartesian_product`, deducing `this`, `if consteval`, `#embed`, `[[assume]]`, `std::byteswap`, `std::is_constant_evaluated` mejorado, `std::stacktrace` |

> **Versión recomendada para nuevos proyectos:** **C++20** (amplio soporte) o **C++23** (si compilador lo soporta). C++17 es base mínima aceptable en 2026.

### 1.3 Características principales modernas

| Área | C++17 | C++20 | C++23 |
|------|-------|-------|-------|
| **Módulos** | ❌ | ✅ `import`/`export` | ✅ mejorado |
| **Conceptos** | ❌ | ✅ `concept`/`requires` | ✅ abreviado |
| **Corrutinas** | ❌ | ✅ `co_await`/`co_yield` | ✅ `std::generator` |
| **Ranges/Views** | ❌ | ✅ `std::views` | ✅ `zip`, `slide`, `to<>` |
| **Formateo** | `iostreams` | `std::format` | `std::print` |
| **Manejo errores** | Excepciones / códigos | `std::expected` (C++23) | ✅ |
| **Memoria** | `unique_ptr`/`shared_ptr` | `std::span`, `std::atomic_ref` | `std::mdspan` |
| **Comparación** | `operator==`/`<` | `operator<=>` (spaceship) | ✅ |
| **Constexpr** | Limitado | Casi todo | `if consteval` |

### 1.4 Primer programa moderno (C++23)

```cpp
// hola.cpp
import std;

int main() {
    std::println("¡Hola, C++23!");
    return 0;
}
```

**Compilación:**
```bash
# GCC 14+ (módulos experimental: -fmodules-ts)
g++ -std=c++23 -fmodules-ts hola.cpp -o hola

# Clang 18+ (módulos experimental)
clang++ -std=c++23 -fmodules-ts --precompile -x c++-module std.modulemap  # Requiere configuración

# MSVC 19.40+ (soporte nativo módulos)
cl /std:c++23 /experimental:module hola.cpp

# Sin módulos (portable hoy):
#include <print>
int main() { std::println("¡Hola, C++23!"); }
```

---

## 2. Instalación, compiladores y herramientario

### 2.1 Compiladores: estado C++23 (nov 2026)

| Característica | GCC 14 | Clang 18 | MSVC 19.40 |
|----------------|--------|----------|------------|
| Módulos | `-fmodules-ts` | `-fmodules-ts` | `/experimental:module` / nativo |
| Conceptos | ✅ | ✅ | ✅ |
| Corrutinas | ✅ | ✅ | ✅ |
| Ranges | ✅ | ✅ | ✅ |
| `std::format`/`print` | ✅ (libstdc++) | ✅ (libc++) | ✅ (STL) |
| `std::expected` | ✅ | ✅ | ✅ |
| `std::mdspan` | ✅ | ✅ | ✅ |
| `std::generator` | ✅ | ✅ | ✅ |
| Deducing `this` | ✅ | ✅ | ✅ |
| `if consteval` | ✅ | ✅ | ✅ |
| `#embed` | ✅ | ✅ | ✅ |

### 2.2 Instalación por SO

#### Linux
```bash
# Ubuntu 24.04 / Debian 12
sudo apt update && sudo apt install g++-14 clang-18 libc++-18-dev libc++abi-18-dev cmake ninja-build gdb lldb valgrind

# Fedora 40+
sudo dnf install gcc-c++ clang clang-tools-extra libcxx-devel cmake ninja-build gdb lldb valgrind

# Arch
sudo pacman -S gcc clang libc++ cmake ninja gdb lldb valgrind
```

#### macOS
```bash
# Xcode Command Line Tools (Clang Apple)
xcode-select --install

# LLVM/Clang upstream + libc++ via Homebrew (más actual)
brew install llvm gcc cmake ninja

# Usar Clang de Homebrew:
export CC=/opt/homebrew/opt/llvm/bin/clang
export CXX=/opt/homebrew/opt/llvm/bin/clang++
export LDFLAGS="-L/opt/homebrew/opt/llvm/lib"
export CPPFLAGS="-I/opt/homebrew/opt/llvm/include"
```

#### Windows
- **Visual Studio 2022 17.10+**: workload "Desktop development with C++" → MSVC + CMake + vcpkg
- **MSYS2 UCRT64**: `pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-clang mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja`
- **WSL2**: Ubuntu en Windows → mismo procedimiento Linux

### 2.3 CMake moderno (3.25+)

**`CMakeLists.txt` para C++23 con módulos:**
```cmake
cmake_minimum_required(VERSION 3.28)
project(mi_proyecto LANGUAGES CXX)

set(CXX_STANDARD 23)
set(CXX_STANDARD_REQUIRED ON)
set(CXX_EXTENSIONS OFF)

# Opciones de advertencia
if(MSVC)
    add_compile_options(/W4 /WX /permissive- /EHsc)
else()
    add_compile_options(-Wall -Wextra -Wpedantic -Werror -Wconversion -Wsign-conversion -Wshadow -Wnull-dereference)
endif()

# Sanitizers (solo Debug)
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    if(NOT MSVC)
        add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer)
        add_link_options(-fsanitize=address,undefined)
    endif()
endif()

# Módulos C++20 (soporte experimental en CMake 3.28+)
set(CMAKE_CXX_SCAN_DEPENDENCY_TYPE ON)  # Para módulos

add_executable(mi_app src/main.cpp)

# Para instalar
install(TARGETS mi_app DESTINATION bin)

# Testing
enable_testing()
add_subdirectory(tests)
```

**`tests/CMakeLists.txt`:**
```cmake
find_package(GTest REQUIRED)
add_executable(test_app test_main.cpp)
target_link_libraries(test_app GTest::GTest GTest::Main mi_app)
add_test(NAME unit_tests COMMAND test_app)
```

### 2.4 Gestión de dependencias

| Herramienta | Descripción | Uso típico |
|-------------|-------------|------------|
| **vcpkg** | Microsoft, >2000 ports, integra con CMake | `vcpkg install fmt spdlog range-v3` |
| **Conan** | Python, repositorio central, multi-config | `conan install . --build=missing` |
| **FetchContent** | CMake nativo, descarga en configure | `FetchContent_Declare(googletest ...)` |
| **CPM.cmake** | Wrapper FetchContent, más simple | `CPMAddPackage("gh:fmtlib/fmt")` |

**Ejemplo `vcpkg.json`:**
```json
{
  "name": "mi-proyecto",
  "version": "1.0.0",
  "dependencies": [
    "fmt",
    "spdlog",
    "range-v3",
    "doctest",
    "expected-lite"
  ],
  "builtin-baseline": "2024.11.15"
}
```

### 2.5 Herramientas esenciales

| Herramienta | Propósito | Instalación |
|-------------|-----------|-------------|
| **GDB/LLDB** | Depurador | Incluido en toolchains |
| **AddressSanitizer (ASan)** | Memory errors | `-fsanitize=address` |
| **ThreadSanitizer (TSan)** | Data races | `-fsanitize=thread` |
| **UBSan** | UB detection | `-fsanitize=undefined` |
| **clang-tidy** | Static analysis | `clang-tidy -checks=* file.cpp -- -std=c++23` |
| **clang-format** | Formateo | `clang-format -i file.cpp` |
| **cppcheck** | Static analysis | `cppcheck --enable=all --std=c++23 src/` |
| **include-what-you-use** | Limpieza includes | `iwyu file.cpp -- -std=c++23` |
| **CMake Presets** | Config builds | `CMakePresets.json` / `CMakeUserPresets.json` |
| **compile_commands.json** | LSP/IDE | `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON` |

### 2.6 IDEs y editores

| Entorno | Soporte C++20/23 | Configuración clave |
|---------|------------------|---------------------|
| **VS Code** | Excelente (clangd LSP) | `compile_commands.json` + extensión *C/C++* + *clangd* |
| **CLion** | Excelente (parser propio + clangd) | CMake nativo |
| **Visual Studio** | Excelente (MSVC, CMake) | "Open Folder" con CMakeLists.txt |
| **Neovim/Vim** | Excelente (LSP clangd) | `nvim-lspconfig` + `clangd` |
| **Qt Creator** | Bueno (CMake, QMake) | Proyectos Qt/CMake |

---

## 3. Sintaxis y semántica modernas

### 3.1 Inicialización uniforme (C++11)

```cpp
int x{42};           // Direct-list-initialization
int y = {42};        // Copy-list-initialization
std::vector<int> v{1, 2, 3, 4};  // initializer_list
std::map<std::string, int> m{{"a", 1}, {"b", 2}};

struct Punto { int x, y; };
Punto p{10, 20};     // Aggregate initialization

// Ventaja: evita "most vexing parse" y narrowing conversions
int a(1.5);          // OK (warning narrowing)
int b{1.5};          // ERROR: narrowing
```

### 3.2 `auto` y deduction

```cpp
auto x = 42;              // int
auto y = 3.14;            // double
auto p = std::make_unique<Foo>();  // std::unique_ptr<Foo>
auto [a, b] = pair;       // Structured binding (C++17)
auto &ref = x;            // int&
auto *ptr = &x;           // int*
const auto &cref = x;     // const int&

// Lambdas genéricas (C++14)
auto suma = [](auto a, auto b) { return a + b; };
suma(1, 2);       // int
suma(1.5, 2.5);   // double

// Deducing this (C++23)
struct S {
    void foo(this auto &&self) { /* self es S&, const S&, S&&, const S&& */ }
};
```

### 3.3 Structured bindings (C++17)

```cpp
auto [x, y] = funcion_que_devuelve_pair();  // Desempaqueta
auto &[ref_x, ref_y] = tupla;               // Referencias
const auto &[cx, cy] = tupla;               // Const referencias

// En range-for (C++20)
for (auto [clave, valor] : mapa) { ... }
for (auto [idx, elem] : std::views::enumerate(vec)) { ... }  // C++23
```

### 3.4 `constexpr` y `consteval` (C++20/23)

```cpp
// constexpr: puede evaluarse en compile-time, pero no obligatorio
constexpr int factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}
constexpr int f5 = factorial(5);  // Compile-time

// consteval: OBLIGATORIO compile-time (C++20)
consteval int solo_compile_time(int n) { return n * 2; }
const int v = solo_compile_time(10);  // OK
// int v2 = solo_compile_time(runtime_val);  // ERROR

// if consteval (C++23): rama en compile vs runtime
constexpr auto obtener_valor() {
    if consteval { return 42; }        // En compile-time
    else { return calcular_en_runtime(); }  // En runtime
}
```

### 3.5 Three-way comparison (C++20) `<=>`

```cpp
#include <compare>

struct Punto {
    int x, y;
    // Genera ==, !=, <, <=, >, >= automáticamente
    auto operator<=>(const Punto&) const = default;
    // O personalizado:
    // std::strong_ordering operator<=>(const Punto&) const = default;
};

struct Complejo {
    double re, im;
    std::partial_ordering operator<=>(const Complejo&) const = default;
    // partial_ordering: NaN no comparable
};

void demo() {
    Punto a{1,2}, b{1,3};
    (a < b);      // true
    (a <=> b);    // std::strong_ordering::less
}
```

### 3.6 Atributos modernos

```cpp
[[nodiscard]] int importante();           // Warn si se ignora retorno
[[deprecated("usa foo2()")]] void foo();  // Warn en uso
[[maybe_unused]] int x = 0;               // No warn si no usado
[[fallthrough]];                          // En switch case intencional
[[likely]] if (cond) { }                  // Hint optimización
[[unlikely]] if (raro) { }                // Hint optimización
[[assume(cond)]]                          // C++23: asume true (UB si falso)
[[noreturn]] void abortar();              // No retorna
[[gnu::always_inline]] inline void rapido();  // Extensión
```

### 3.7 `std::source_location` (C++20)

```cpp
#include <source_location>
#include <iostream>

void log(const char *msg, 
         std::source_location loc = std::source_location::current()) {
    std::cout << loc.file_name() << ':' << loc.line() 
              << ':' << loc.function_name() << " - " << msg << '\n';
}

void foo() { log("entrada"); }  // Captura automáticamente ubicación de llamada
```

---

## 4. Sistema de tipos y deduction

### 4.1 Categorías de tipos

| Categoría | Ejemplos |
|-----------|----------|
| **Fundamentales** | `bool`, `char`, `char8_t`/`char16_t`/`char32_t` (C++20), `wchar_t`, `short`, `int`, `long`, `long long`, `float`, `double`, `long double` |
| **Enteros de ancho fijo** | `<cstdint>`: `int8_t`..`int64_t`, `uint8_t`..`uint64_t`, `intptr_t`, `uintptr_t`, `size_t`, `ptrdiff_t` |
| **Compuestos** | Punteros, referencias, arrays, funciones, punteros a miembro, `enum`/`enum class` |
| **Clases** | `struct`, `class`, `union` |
| **Plantillas** | `template<T>`, `template<auto>`, `template<template<>>` |
| **Especiales** | `void`, `nullptr_t`, `std::nullptr_t` |

### 4.2 `enum class` (scoped enums)

```cpp
enum class Color : uint8_t { Rojo, Verde, Azul };  // Tipo subyacente explícito
enum class Flags { None = 0, Read = 1, Write = 2, Exec = 4 };

Color c = Color::Rojo;
// int i = c;  // ERROR: no conversión implícita
int i = static_cast<int>(c);  // OK

// Operadores bit a bit para flags (C++20: usando std::to_underlying)
Flags f = Flags::Read | Flags::Write;
bool tiene_lectura = (f & Flags::Read) != Flags::None;
```

### 4.3 `decltype` y `decltype(auto)`

```cpp
int x = 0;
decltype(x) y = 1;           // int
decltype((x)) z = y;         // int& (expresión entre paréntesis → lvalue reference)

int &&f();
decltype(f()) a;             // int&&
decltype(auto) b = f();      // int&& (deduce tipo exacto de retorno)
```

### 4.4 `std::type_identity` / `std::remove_cvref` (C++20)

```cpp
template<typename T>
void func(T&& t) {
    using Clean = std::remove_cvref_t<T>;
    // Clean es T sin referencias ni cv-qualifiers
}
```

---

## 5. Gestión de memoria y ownership

### 5.1 RAII: principio fundamental

**Resource Acquisition Is Initialization**: adquirir recurso en constructor, liberar en destructor. Garantiza limpieza ante excepciones.

```cpp
class Archivo {
    FILE *fp_;
public:
    explicit Archivo(const char *ruta, const char *modo) 
        : fp_(std::fopen(ruta, modo)) {
        if (!fp_) throw std::runtime_error("No se pudo abrir");
    }
    ~Archivo() { if (fp_) std::fclose(fp_); }
    
    // No copiable (ownership único)
    Archivo(const Archivo&) = delete;
    Archivo& operator=(const Archivo&) = delete;
    
    // Movible
    Archivo(Archivo&& other) noexcept : fp_(other.fp_) { other.fp_ = nullptr; }
    Archivo& operator=(Archivo&& other) noexcept {
        if (this != &other) { if (fp_) std::fclose(fp_); fp_ = other.fp_; other.fp_ = nullptr; }
        return *this;
    }
    
    FILE* get() const { return fp_; }
};
```

### 5.2 Smart pointers: `<memory>`

| Tipo | Ownership | Uso | Overhead |
|------|-----------|-----|----------|
| `std::unique_ptr<T>` | Único | Default para ownership exclusivo | Cero (equivale a puntero crudo) |
| `std::shared_ptr<T>` | Compartido (ref-count) | Cuando múltiples dueños necesitan compartir | 2 punteros + control block (atomic refcount) |
| `std::weak_ptr<T>` | No-ownership (observador) | Romper ciclos `shared_ptr`, caches | 1 puntero + control block |
| `std::owner_less<>`, `std::enable_shared_from_this` | Utilidades | | |

```cpp
// unique_ptr: factory
auto p = std::make_unique<MiClase>(args...);
std::unique_ptr<int[]> arr = std::make_unique<int[]>(100);

// shared_ptr: factory (single allocation para objeto + control block)
auto sp = std::make_shared<MiClase>(args...);

// weak_ptr: romper ciclos
struct Nodo {
    std::shared_ptr<Nodo> siguiente;
    std::weak_ptr<Nodo> anterior;  // No incrementa refcount
};

// Custom deleter
auto fp = std::unique_ptr<FILE, decltype(&std::fclose)>(std::fopen("a.txt","r"), &std::fclose);
```

### 5.3 `std::span` (C++20): vista no-owning sobre array contiguo

```cpp
#include <span>
#include <vector>
#include <array>

void procesar(std::span<const int> datos) {  // Acepta vector, array, ptr+size, initializer_list
    for (int x : datos) { ... }
}

std::vector<int> v = {1,2,3};
std::array<int, 3> a = {4,5,6};
int arr[] = {7,8,9};

procesar(v);
procesar(a);
procesar(arr);
procesar({10, 11, 12});

// span con tamaño fijo en compile-time
void procesar_fijo(std::span<const int, 3> datos) { ... }
```

### 5.4 `std::mdspan` (C++23): vista multidimensional

```cpp
#include <mdspan>
#include <vector>

void kernel(std::mdspan<double, std::extents<size_t, 3, 4>> matriz) {
    for (size_t i = 0; i < 3; ++i)
        for (size_t j = 0; j < 4; ++j)
            matriz[i, j] *= 2.0;
}

std::vector<double> datos(12);
std::mdspan m(datos.data(), 3, 4);
kernel(m);  // Layout por defecto: row-major (C-style)
```

### 5.5 `std::pmr` (C++17): polymorphic memory resources

```cpp
#include <memory_resource>
#include <vector>
#include <string>

std::pmr::monotonic_buffer_resource pool(1024 * 1024);  // 1MB pool
std::pmr::polymorphic_allocator<> alloc(&pool);

std::pmr::vector<int> v(alloc);
v.push_back(1); v.push_back(2);  // Asigna del pool, no heap global

std::pmr::string s("hola", alloc);  // String con allocador personalizado
```

---

## 6. Plantillas (templates) y metaprogramación

### 6.1 Fundamentos

```cpp
// Function template
template<typename T>
T max(T a, T b) { return a > b ? a : b; }

// Class template
template<typename T, size_t N>
class Array {
    T data_[N];
public:
    T& operator[](size_t i) { return data_[i]; }
    size_t size() const { return N; }
};

// Variable template (C++14)
template<typename T>
constexpr T pi = T(3.1415926535897932385);

// Alias template
template<typename T>
using Vec = std::vector<T>;
```

### 6.2 Parámetros no-tipo (NTTP)

```cpp
template<int N>
struct Factorial {
    static constexpr int value = N * Factorial<N-1>::value;
};
template<>
struct Factorial<0> { static constexpr int value = 1; };

// C++20: NTTP con tipos de clase (structural types)
struct Config { int x; bool y; };
template<Config C>
void usar_config() { }

// C++23: NTTP con `auto` (deduction)
template<auto Valor>
void f() { }

// Lambda como NTTP (C++20)
template<auto F>
void invocar() { F(); }
invocar<[](){ std::println("hola"); }>();
```

### 6.3 Variadic templates

```cpp
// Pack expansion
template<typename... Args>
void imprimir(Args&&... args) {
    (std::cout << ... << args) << '\n';  // Fold expression (C++17)
}

// Pack indexing (C++26 propuesto; hoy: std::get o recursión)
// std::tuple_size, std::tuple_element

// Perfect forwarding
template<typename F, typename... Args>
decltype(auto) invocar(F&& f, Args&&... args) {
    return std::forward<F>(f)(std::forward<Args>(args)...);
}
```

### 6.4 Fold expressions (C++17)

```cpp
template<typename... Args>
auto suma(Args... args) {
    return (args + ...);            // Unary right fold: (a1 + (a2 + a3))
    return (args + ... + 0);        // Binary right fold con init
    return (0 + ... + args);        // Binary left fold
    return (args * ...);            // Producto
    return (... && args);           // AND lógico (cortocircuito)
    return (std::cout << ... << args);  // Coma/stream
}
```

### 6.5 SFINAE y `std::enable_if` (pre-Concepts)

```cpp
// SFINAE: Substitution Failure Is Not An Error
template<typename T>
auto procesar(T x) -> std::enable_if_t<std::is_integral_v<T>, int> {
    return x * 2;
}

template<typename T>
auto procesar(T x) -> std::enable_if_t<std::is_floating_point_v<T>, double> {
    return x * 1.5;
}

// C++20: usa Concepts en su lugar (más legible)
```

### 6.6 CRTP (Curiously Recurring Template Pattern)

```cpp
template<typename Derivado>
class Base {
public:
    void interfaz() { static_cast<Derivado*>(this)->implementacion(); }
};

class Hijo : public Base<Hijo> {
    friend class Base<Hijo>;
    void implementacion() { std::println("Hijo"); }
};
```

---

## 7. Conceptos (C++20) y constraints

### 7.1 ¿Por qué Conceptos?

- Constraints en plantillas legibles y con mensajes de error claros
- Sobrecarga por conceptos (no SFINAE)
- Refinamiento de conceptos (herencia de constraints)

### 7.2 Sintaxis básica

```cpp
#include <concepts>

// Concepto estándar: Integral
template<std::integral T>
T duplicar(T x) { return x * 2; }

// Concepto personalizado
template<typename T>
concept Hashable = requires(T a) {
    { std::hash<T>{}(a) } -> std::convertible_to<size_t>;
    { a == a } -> std::convertible_to<bool>;
};

template<Hashable T>
void usar_en_unordered_map(T) { }

// Concepto compuesto
template<typename T>
concept Comparable = requires(T a, T b) {
    { a == b } -> std::convertible_to<bool>;
    { a < b } -> std::convertible_to<bool>;
};

template<typename T>
concept Ordered = Comparable<T> && requires(T a, T b) {
    { a <= b } -> std::convertible_to<bool>;
    { a > b } -> std::convertible_to<bool>;
    { a >= b } -> std::convertible_to<bool>;
};
```

### 7.3 Sintaxis abreviada (C++20)

```cpp
// Equivalente a template<Concept T>
void f1(Concept auto x);           // Un parámetro
void f2(Concept auto x, Concept auto y);  // Mismo concepto para ambos
void f3(Concept1 auto x, Concept2 auto y); // Diferentes

// Template lambda (C++20)
auto f = []<Concept T>(T x) { };
```

### 7.4 `requires` expression y cláusula

```cpp
template<typename T>
concept TieneSize = requires(T a) {
    a.size();                    // Expresión válida
    { a.size() } -> std::same_as<size_t>;  // Tipo de retorno
    typename T::value_type;      // Tipo anidado
    requires sizeof(T) <= 32;    // Compile-time condition
};

template<typename T>
void f(T x) requires TieneSize<T> { }  // Cláusula requires
```

### 7.5 Conceptos estándar clave (`<concepts>`, `<ranges>`)

| Concepto | Significado |
|----------|-------------|
| `std::same_as<T, U>` | `T` y `U` son el mismo tipo |
| `std::derived_from<Der, Base>` | `Der` hereda de `Base` |
| `std::convertible_to<From, To>` | `From` convertible a `To` |
| `std::integral<T>` | Tipo entero (bool, char, int, etc.) |
| `std::signed_integral<T>` / `std::unsigned_integral<T>` | Signo específico |
| `std::floating_point<T>` | float, double, long double |
| `std::assignable_from<LHS, RHS>` | `lhs = rhs` válido |
| `std::swappable<T>` / `std::swappable_with<T, U>` | `swap` válido |
| `std::destructible<T>` | `~T()` válido |
| `std::constructible_from<T, Args...>` | `T(args...)` válido |
| `std::movable<T>` | Move constructible + assignable |
| `std::copyable<T>` | Copyable + movable |
| `std::regular<T>` | Copyable + equality comparable + default constructible |
| `std::semiregular<T>` | Copyable + default constructible |
| `std::invocable<F, Args...>` | `f(args...)` válido |
| `std::predicate<F, Args...>` | Invocable retornando bool |
| `std::ranges::range<R>` | `begin(r)`, `end(r)` válidos |
| `std::ranges::sized_range<R>` | Range con `size()` |
| `std::ranges::input_range<R>` / `forward_range` / `bidirectional_range` / `random_access_range` / `contiguous_range` | Jerarquía de iteradores |

---

## 8. Módulos (C++20)

### 8.1 Motivación

- Reemplaza `#include` (textual inclusion) con **compilación modular**
- Encapsulación real: solo se exporta lo marcado `export`
- Compilación más rápida (no re-parsing headers)
- Eliminación de macros leak, ODR violations, include guards

### 8.2 Sintaxis

**`math.ixx` (interface unit):**
```cpp
export module math;  // Nombre del módulo

export namespace math {
    export constexpr double PI = 3.14159265358979323846;
    
    export double cuadrado(double x) { return x * x; }
    
    export template<typename T>
    T max(T a, T b) { return a > b ? a : b; }
    
    // No exportado: detalle interno
    double interno(double x) { return x + 1; }
}
```

**`main.cpp`:**
```cpp
import math;  // Importa el módulo
import std;   // Módulo estándar (C++23)

int main() {
    std::println("PI = {}", math::PI);
    std::println("max(3, 5) = {}", math::max(3, 5));
}
```

### 8.3 Particiones de módulo (implementation units)

**`math_impl.ixx`:**
```cpp
module math;  // Sin export: unidad de implementación

namespace math {
    double interno(double x) { return x + 1; }
}
```

**`math.ixx` (interface):**
```cpp
export module math;

export import :impl;  // Reexporta partición privada (opcional)

export namespace math {
    export double api_publica(double x) { return interno(x) * 2; }
}
```

### 8.4 Módulo estándar `std` (C++23)

```cpp
import std;           // Todo std (puede ser pesado)
import std.compat;    // Para headers C (std::printf, etc.)

// Módulos granulares (implementación-dependent)
import std.core;      // Core language support
import std.io;        // I/O
import std.algorithm; // Algoritmos
import std.container; // Contenedores
```

### 8.5 CMake con módulos (3.28+)

```cmake
cmake_minimum_required(VERSION 3.28)
project(modulos LANGUAGES CXX)

set(CXX_STANDARD 23)
set(CXX_STANDARD_REQUIRED ON)

# Habilitar escaneo de dependencias para módulos
set(CMAKE_CXX_SCAN_DEPENDENCY_TYPE ON)

add_executable(app
    src/main.cpp
    src/math.ixx
    src/math_impl.ixx
)

target_sources(app
    PRIVATE
        FILE_SET CXX_MODULES
        FILES src/math.ixx src/math_impl.ixx
)
```

### 8.6 Migración gradual: Header Units

```cpp
// En código legacy: importar header como unidad
import <iostream>;    // Header unit (estándar)
import "mi_header.h"; // Header unit (propio)

// En header: marcar como exportable
// mi_header.h
#pragma once
export namespace mi_ns {  // Requiere compilador que soporte header units
    export void funcion();
}
```

> **Nota 2026:** Módulos están **utilizables en producción** con MSVC y Clang; GCC 14 tiene soporte experimental (`-fmodules-ts`). Para proyectos multiplataforma hoy, muchos usan **header units** + CMake 3.28+ como puente.

---

## 9. Corrutinas (C++20) y `std::generator` (C++23)

### 9.1 Conceptos clave

- **Corrutina**: función que puede suspenderse (`co_await`) y reanudarse
- **Promise type**: controla comportamiento (inicio, yield, return, excepción)
- **Awaitable**: objeto que puede ser `co_await`ado
- **`std::generator` (C++23)**: tipo estándar para generadores (range de valores)

### 9.2 Generador simple con `std::generator` (C++23)

```cpp
#include <generator>
#include <print>

std::generator<int> naturales() {
    for (int i = 0; ; ++i) co_yield i;
}

std::generator<int> rango(int inicio, int fin) {
    for (int i = inicio; i < fin; ++i) co_yield i;
}

void demo() {
    for (int x : naturales() | std::views::take(5)) {
        std::print("{} ", x);  // 0 1 2 3 4
    }
    std::println();
    
    // Pipeline con ranges
    auto pares = rango(0, 20) 
        | std::views::filter([](int x){ return x % 2 == 0; })
        | std::views::transform([](int x){ return x * 10; });
    
    for (int x : pares) std::print("{} ", x);  // 0 20 40 60 80 100 120 140 160 180
}
```

### 9.3 Corrutina asíncrona básica (Task)

```cpp
#include <coroutine>
#include <optional>
#include <functional>

template<typename T>
struct Task {
    struct promise_type {
        std::optional<T> valor_;
        std::exception_ptr exc_;
        
        Task get_return_object() { return Task{std::coroutine_handle<promise_type>::from_promise(*this)}; }
        std::suspend_never initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_value(T v) { valor_ = std::move(v); }
        void unhandled_exception() { exc_ = std::current_exception(); }
    };
    
    std::coroutine_handle<promise_type> h_;
    Task(std::coroutine_handle<promise_type> h) : h_(h) {}
    ~Task() { if (h_) h_.destroy(); }
    
    T get() { 
        h_.resume(); 
        if (h_.promise().exc_) std::rethrow_exception(h_.promise().exc_);
        return *h_.promise().valor_;
    }
};

// Uso
Task<int> calcular() {
    co_await std::suspend_always{};  // Simula async
    co_return 42;
}

void demo() {
    Task<int> t = calcular();
    std::println("Resultado: {}", t.get());
}
```

### 9.4 `co_await` con awaitables personalizados

```cpp
struct Awaitable {
    bool await_ready() const noexcept { return false; }
    void await_suspend(std::coroutine_handle<> h) noexcept { 
        // Programar continuación (ej: en thread pool, io_uring, etc.)
        std::thread([h](){ /* ... */ h.resume(); }).detach(); 
    }
    void await_resume() noexcept {}
};

Task<void> async_op() {
    co_await Awaitable{};  // Suspende hasta que await_suspend llama resume()
    std::println("Completado");
}
```

### 9.5 `std::lazy` / `std::generator` vs corrutinas manuales

| Tipo | Uso | Características |
|------|-----|-----------------|
| `std::generator<T>` | Secuencias de valores (ranges) | `co_yield`, single-pass, movable, no copyable |
| `std::lazy<T>` (C++26 propuesto) | Computación diferida single-shot | `co_return`, reanudación única |
| `Task<T>` personalizado | Operaciones async con resultado | Control total sobre scheduling |

---

## 10. Biblioteca estándar: contenedores, algoritmos, rangos

### 10.1 Contenedores secuencia

| Contenedor | Header | Características | Complejidad |
|------------|--------|-----------------|-------------|
| `std::vector<T>` | `<vector>` | Array dinámico, contiguo, cache-friendly | `[]` O(1), `push_back` O(1)*, insert medio O(n) |
| `std::deque<T>` | `<deque>` | Double-ended queue, bloques fijos | `[]` O(1), `push_front/back` O(1) |
| `std::list<T>` | `<list>` | Doblemente enlazada, nodos separados | Insert/erase O(1) con iterador, no indexación |
| `std::forward_list<T>` | `<forward_list>` | Simplemente enlazada, menos memoria | Solo forward iteration |
| `std::array<T, N>` | `<array>` | Tamaño fijo en stack, aggregate | `[]` O(1), sin asignación |

### 10.2 Contenedores asociativos

| Contenedor | Header | Orden | Complejidad | Notas |
|------------|--------|-------|-------------|-------|
| `std::map<K,V>` | `<map>` | Árbol RB (ordenado) | O(log n) | Claves únicas |
| `std::multimap` | `<map>` | Árbol RB | O(log n) | Claves duplicadas |
| `std::set<T>` | `<set>` | Árbol RB | O(log n) | Solo claves |
| `std::multiset` | `<set>` | Árbol RB | O(log n) | Duplicados |
| `std::unordered_map` | `<unordered_map>` | Hash table | O(1)* | Requiere `hash<K>`, `operator==` |
| `std::unordered_set` | `<unordered_set>` | Hash table | O(1)* | |
| **`std::flat_map` (C++23)** | `<flat_map>` | Vector ordenado | O(log n) búsqueda, O(n) insert | Cache-friendly, memoria contigua |
| **`std::flat_set` (C++23)** | `<flat_set>` | Vector ordenado | O(log n) búsqueda, O(n) insert | |

### 10.3 Adaptadores de contenedores

| Adaptador | Header | Subyacente | Uso |
|-----------|--------|------------|-----|
| `std::stack<T>` | `<stack>` | `deque`/`vector`/`list` | LIFO |
| `std::queue<T>` | `<queue>` | `deque`/`list` | FIFO |
| `std::priority_queue<T>` | `<queue>` | `vector` | Max-heap por defecto |

### 10.4 `std::string` y `std::string_view`

```cpp
#include <string>
#include <string_view>

// string: owning, mutable, SSO (small string optimization)
std::string s = "hola";
s += " mundo";

// string_view: non-owning, read-only, cero overhead (C++17)
std::string_view sv = s;        // Vista a string
std::string_view sv2 = "literal"; // Vista a literal
std::string_view sv3 = sv.substr(0, 4); // Subvista, sin copia

// C++23: std::string::starts_with, ends_with, contains
if (s.starts_with("hola")) { ... }
```

### 10.5 Algoritmos clásicos (`<algorithm>`)

```cpp
#include <algorithm>
#include <vector>
#include <print>

std::vector<int> v = {5, 2, 8, 1, 9, 3};

std::sort(v.begin(), v.end());           // 1 2 3 5 8 9
std::stable_sort(v.begin(), v.end());    // Preserva orden equivalentes

auto it = std::find(v.begin(), v.end(), 5);
bool existe = std::binary_search(v.begin(), v.end(), 5);  // Requiere sorted

std::for_each(v.begin(), v.end(), [](int x){ std::print("{} ", x); });

// Transformaciones
std::vector<int> out(v.size());
std::transform(v.begin(), v.end(), out.begin(), [](int x){ return x * 2; });

// Copia condicional
std::vector<int> pares;
std::copy_if(v.begin(), v.end(), std::back_inserter(pares), 
             [](int x){ return x % 2 == 0; });

// Reducción
int suma = std::accumulate(v.begin(), v.end(), 0);
int prod = std::reduce(v.begin(), v.end(), 1, std::multiplies{});  // C++17: paralelo opcional
```

### 10.6 Ranges y Views (C++20) - Programación composable

```cpp
#include <ranges>
#include <vector>
#include <print>

namespace rv = std::ranges::views;

std::vector<int> v = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

// Pipeline: filter -> transform -> take
auto resultado = v 
    | rv::filter([](int x){ return x % 2 == 0; })  // 2,4,6,8,10
    | rv::transform([](int x){ return x * 10; })   // 20,40,60,80,100
    | rv::take(3);                                 // 20,40,60

for (int x : resultado) std::print("{} ", x);  // 20 40 60

// Views lazy: no se ejecuta hasta iterar
// Views composables: son ranges ellas mismas

// Views útiles C++20
rv::reverse(v)          // Inverso
rv::take(v, 3)          // Primeros N
rv::drop(v, 3)          // Saltear primeros N
rv::take_while(v, pred) // Mientras pred
rv::drop_while(v, pred) // Saltar mientras pred
rv::keys(mapa)          // Solo claves
rv::values(mapa)        // Solo valores
rv::enumerate(v)        // C++23: (index, value)
rv::zip(v1, v2)         // C++23: pares (a,b)
rv::slide(v, 3)         // C++23: ventanas deslizantes
rv::stride(v, 2)        // C++23: cada N elementos
rv::cartesian_product(v1, v2) // C++23: producto cartesiano

// Materializar a contenedor (C++23: std::ranges::to)
std::vector<int> vec = v | rv::filter(...) | std::ranges::to<std::vector>();
```

### 10.7 Algoritmos ranges (`std::ranges::`)

```cpp
#include <ranges>
#include <algorithm>

std::vector<int> v = {5, 2, 8, 1, 9};

std::ranges::sort(v);                    // Sort range directamente
std::ranges::sort(v, std::greater{});    // Con comparator
auto [min_it, max_it] = std::ranges::minmax_element(v);  // Structured binding

// Projections: transformar antes de comparar
struct Persona { std::string nombre; int edad; };
std::vector<Persona> gente = {{"Ana", 30}, {"Bob", 25}};
std::ranges::sort(gente, {}, &Persona::edad);  // Projection: ordena por edad

// Find con proyección
auto it = std::ranges::find(gente, 25, &Persona::edad);
```

---

## 11. Programación funcional: `std::optional`, `std::expected`, `std::variant`

### 11.1 `std::optional<T>` (C++17) - Valor opcional

```cpp
#include <optional>
#include <string>

std::optional<int> parse_int(std::string_view s) {
    try {
        return std::stoi(std::string(s));
    } catch (...) {
        return std::nullopt;
    }
}

void demo() {
    auto r = parse_int("42");
    if (r) std::println("Valor: {}", *r);           // Dereferencia
    if (r.has_value()) std::println("Valor: {}", r.value());  // Con check
    int v = r.value_or(0);                          // Default si vacío
    
    // Transformaciones monádicas (C++23)
    auto r2 = r.and_then([](int x){ return std::optional(x * 2); })
               .transform([](int x){ return std::to_string(x); });
    // r2 es std::optional<std::string>
}
```

### 11.2 `std::variant<T...>` (C++17) - Unión tipada segura

```cpp
#include <variant>
#include <string>
#include <vector>

using JsonValue = std::variant<
    std::monostate,           // null
    bool,
    int64_t,
    double,
    std::string,
    std::vector<JsonValue>,   // array (recursivo)
    std::map<std::string, JsonValue>  // object
>;

void visitar(const JsonValue& v) {
    std::visit([](auto&& arg) {
        using T = std::decay_t<decltype(arg)>;
        if constexpr (std::is_same_v<T, std::monostate>) std::println("null");
        else if constexpr (std::is_same_v<T, bool>) std::println("bool: {}", arg);
        else if constexpr (std::is_same_v<T, int64_t>) std::println("int: {}", arg);
        else if constexpr (std::is_same_v<T, double>) std::println("double: {}", arg);
        else if constexpr (std::is_same_v<T, std::string>) std::println("string: {}", arg);
        else if constexpr (std::is_same_v<T, std::vector<JsonValue>>) std::println("array[{}]", arg.size());
        else if constexpr (std::is_same_v<T, std::map<std::string, JsonValue>>) std::println("object[{}]", arg.size());
    }, v);
}

// Pattern matching manual (C++23: no hay match expression aún)
// Propuesta: std::match / inspect (C++26)
```

### 11.3 `std::expected<T, E>` (C++23) - Resultado con error tipado

```cpp
#include <expected>
#include <string>
#include <system_error>
#include <print>

std::expected<int, std::error_code> dividir(int a, int b) {
    if (b == 0) return std::unexpected(std::make_error_code(std::errc::invalid_argument));
    return a / b;
}

void demo() {
    auto r = dividir(10, 2);
    if (r) {
        std::println("Resultado: {}", *r);
    } else {
        std::println("Error: {} - {}", r.error().value(), r.error().message());
    }
    
    // Transformaciones monádicas (C++23)
    auto r2 = dividir(10, 0)
        .and_then([](int x) -> std::expected<int, std::error_code> { return x * 2; })
        .transform([](int x) { return std::to_string(x); })
        .or_else([](std::error_code ec) -> std::expected<std::string, std::error_code> { 
            return std::unexpected(ec); 
        });
    
    // Manejo unificado
    r2.value_or("error");  // Solo si T es string
}
```

### 11.4 Combinando: `std::expected<std::optional<T>, E>`

```cpp
// Buscar en cache -> optional, fallo de IO -> error
std::expected<std::optional<Datos>, ErrorIO> obtener(id) {
    if (auto cached = cache.get(id)) return cached;  // optional<Datos>
    auto datos = disco.leer(id);                     // expected<Datos, ErrorIO>
    if (!datos) return std::unexpected(datos.error());
    cache.put(id, *datos);
    return *datos;  // implicitamente wrapped en optional? No, expected<Datos, E> != expected<optional<Datos>, E>
    // Mejor: return datos.transform([](auto& d){ return std::optional(d); });
}
```

---

## 12. Concurrencia y paralelismo

### 12.1 Hilos: `std::thread`, `std::jthread` (C++20)

```cpp
#include <thread>
#include <vector>
#include <print>

void trabajador(int id) {
    std::println("Hilo {} iniciado", id);
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    std::println("Hilo {} terminado", id);
}

void demo_thread() {
    std::vector<std::jthread> hilos;  // C++20: join automático en destructor
    for (int i = 0; i < 4; ++i) {
        hilos.emplace_back(trabajador, i);
    }
    // Destructor de jthread hace join() automáticamente
}
```

### 12.2 Sincronización: mutex, condition_variable

```cpp
#include <mutex>
#include <condition_variable>
#include <queue>
#include <optional>

template<typename T>
class ColaThreadSafe {
    mutable std::mutex mtx_;
    std::queue<T> cola_;
    std::condition_variable cv_;
    
public:
    void push(T valor) {
        std::lock_guard lock(mtx_);
        cola_.push(std::move(valor));
        cv_.notify_one();
    }
    
    std::optional<T> try_pop() {
        std::lock_guard lock(mtx_);
        if (cola_.empty()) return std::nullopt;
        T val = std::move(cola_.front());
        cola_.pop();
        return val;
    }
    
    T wait_pop() {
        std::unique_lock lock(mtx_);
        cv_.wait(lock, [this]{ return !cola_.empty(); });
        T val = std::move(cola_.front());
        cola_.pop();
        return val;
    }
    
    bool empty() const {
        std::lock_guard lock(mtx_);
        return cola_.empty();
    }
};
```

### 12.3 Atómicos y memory ordering

```cpp
#include <atomic>
#include <thread>

std::atomic<int> contador{0};

void incrementar_relaxed(int n) {
    for (int i = 0; i < n; ++i)
        contador.fetch_add(1, std::memory_order_relaxed);
}

void incrementar_seq_cst(int n) {
    for (int i = 0; i < n; ++i)
        contador.fetch_add(1, std::memory_order_seq_cst);  // Default
}

// Memory orders:
// relaxed: solo atomicidad, sin ordenamiento
// acquire: load - sincroniza con release store
// release: store - sincroniza con acquire load
// acq_rel: RMW - acquire + release
// seq_cst: consistencia secuencial global (más lento)

// Patrón: producer-consumer con acquire/release
std::atomic<int*> ptr{nullptr};
int data = 0;

void productor() {
    data = 42;
    ptr.store(&data, std::memory_order_release);  // Publica data
}

void consumidor() {
    int *p;
    while (!(p = ptr.load(std::memory_order_acquire))) ;  // Espera publicación
    assert(*p == 42);  // Garantizado por acquire/release
}
```

### 12.4 `std::latch`, `std::barrier`, `std::counting_semaphore` (C++20)

```cpp
#include <latch>
#include <barrier>
#include <semaphore>
#include <thread>
#include <vector>

void demo_latch() {
    std::latch inicio{1};
    std::latch fin{4};
    
    std::vector<std::jthread> hilos;
    for (int i = 0; i < 4; ++i) {
        hilos.emplace_back([&]{
            inicio.wait();  // Espera señal de inicio
            // ... trabajo ...
            fin.count_down();
        });
    }
    inicio.count_down();  // Libera todos
    fin.wait();           // Espera fin de todos
}

void demo_barrier() {
    std::barrier barrera(4, []{ std::println("Fase completada"); });
    
    std::vector<std::jthread> hilos;
    for (int i = 0; i < 4; ++i) {
        hilos.emplace_back([&]{
            for (int fase = 0; fase < 3; ++fase) {
                // ... trabajo fase ...
                barrera.arrive_and_wait();  // Sincroniza + callback
            }
        });
    }
}

void demo_semaphore() {
    std::counting_semaphore<4> sem(2);  // Máx 2 concurrentes
    
    auto trabajo = [&](int id) {
        sem.acquire();
        std::println("Trabajo {} iniciado", id);
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
        std::println("Trabajo {} terminado", id);
        sem.release();
    };
    
    std::vector<std::jthread> hilos;
    for (int i = 0; i < 5; ++i) hilos.emplace_back(trabajo, i);
}
```

### 12.5 Paralelismo en algoritmos (C++17/20/23)

```cpp
#include <algorithm>
#include <execution>
#include <vector>
#include <numeric>

std::vector<double> v(1'000'000, 1.0);

// Execution policies:
// std::execution::seq      - Secuencial (default)
// std::execution::par      - Paralelo (thread pool impl-defined)
// std::execution::par_unseq - Paralelo + vectorizado (sin side effects)
// std::execution::unseq    - Vectorizado (single thread, C++20)

double suma = std::reduce(std::execution::par, v.begin(), v.end(), 0.0);
std::sort(std::execution::par, v.begin(), v.end());
std::transform(std::execution::par_unseq, v.begin(), v.end(), v.begin(), 
               [](double x){ return x * 2.0; });

// C++23: rangos con execution policy (propuesto)
// std::ranges::sort(std::execution::par, v);
```

### 12.6 `std::async`, `std::future`, `std::promise`

```cpp
#include <future>
#include <chrono>
#include <print>

int calcular(int x) {
    std::this_thread::sleep_for(std::chrono::seconds(1));
    return x * x;
}

void demo_async() {
    // launch::async: nuevo hilo garantizado
    // launch::deferred: evaluación perezosa en get()
    auto fut = std::async(std::launch::async, calcular, 7);
    
    std::println("Esperando...");
    int resultado = fut.get();  // Bloquea hasta listo
    std::println("Resultado: {}", resultado);
    
    // promise/future para control manual
    std::promise<int> prom;
    auto fut2 = prom.get_future();
    std::jthread hilo([p = std::move(prom)]() mutable {
        std::this_thread::sleep_for(std::chrono::seconds(1));
        p.set_value(42);
    });
    std::println("Promise resultado: {}", fut2.get());
}
```

### 12.7 `std::stop_token` y `std::jthread` (C++20)

```cpp
#include <thread>
#include <stop_token>
#include <chrono>
#include <print>

void trabajo(std::stop_token st) {
    while (!st.stop_requested()) {
        std::println("Trabajando...");
        std::this_thread::sleep_for(std::chrono::milliseconds(200));
    }
    std::println("Detenido cooperativamente");
}

void demo() {
    std::jthread hilo(trabajo);
    std::this_thread::sleep_for(std::chrono::seconds(1));
    hilo.request_stop();  // Señala parada
    // Destructor de jthread hace join() automáticamente
}
```

---

## 13. Entrada/Salida: `std::print`, `std::format`, streams

### 13.1 `std::format` (C++20) y `std::print` (C++23)

```cpp
#include <format>
#include <print>
#include <chrono>
#include <string_view>

void demo_format() {
    // Formato tipo Python/{fmt}
    std::string s = std::format("Hola, {}! Año: {}", "mundo", 2026);
    std::println("{}", s);
    
    // Formato numérico
    std::println("{:08x}", 255);        // 000000ff (hex, 8 dígitos, cero-padded)
    std::println("{:>10.2f}", 3.14159); // "     3.14" (alineado derecha, 2 decimales)
    std::println("{:*^20}", "centro");  // "********centro********"
    
    // Formato fecha/hora (C++20 chrono)
    auto now = std::chrono::system_clock::now();
    std::println("Ahora: {:%Y-%m-%d %H:%M:%S}", now);
    
    // Formato puntero
    int x = 42;
    std::println("ptr: {:p}", &x);
    
    // Formato contenedor (C++23: std::format para ranges)
    std::vector<int> v = {1, 2, 3};
    std::println("vector: {:?}", v);  // Requiere formateador personalizado o C++26
}

void demo_print() {
    std::print("Sin newline ");
    std::print("continuación\n");
    std::println("Con newline automático");
    
    // stdout vs stderr
    std::print(std::cout, "stdout: {}\n", 1);
    std::print(std::cerr, "stderr: {}\n", 2);
}
```

### 13.2 Formateo personalizado para tipos propios

```cpp
#include <format>

struct Punto { int x, y; };

template<>
struct std::formatter<Punto> : std::formatter<std::string_view> {
    auto format(const Punto& p, auto& ctx) const {
        return std::formatter<std::string_view>::format(
            std::format("({},{})", p.x, p.y), ctx);
    }
};

void demo() {
    Punto p{3, 4};
    std::println("Punto: {}", p);  // Punto: (3,4)
}
```

### 13.3 I/O streams (clásico) - cuándo usar

```cpp
#include <fstream>
#include <sstream>
#include <iostream>
#include <iomanip>

// Cuándo usar streams:
// - I/O interactivo con operadores >> << sobrecargados
// - Serialización binaria compleja
// - Código legacy
// - Cuando necesitas locale/imbue personalizado

// Ejemplo: parsing con stringstream
std::string linea = "42 3.14 hola";
std::istringstream iss(linea);
int a; double b; std::string c;
iss >> a >> b >> c;  // a=42, b=3.14, c="hola"

// Archivos binarios
std::ofstream ofs("datos.bin", std::ios::binary);
int datos[] = {1,2,3};
ofs.write(reinterpret_cast<char*>(datos), sizeof(datos));

std::ifstream ifs("datos.bin", std::ios::binary);
int leidos[3];
ifs.read(reinterpret_cast<char*>(leidos), sizeof(leidos));
```

### 13.4 `std::spanstream` (C++23) - I/O sobre buffer fijo

```cpp
#include <spanstream>
#include <array>
#include <print>

void demo_spanstream() {
    std::array<char, 64> buffer;
    std::ospanstream oss(buffer);
    oss << "Valor: " << 42 << " final";
    std::println("Buffer: {}", buffer.data());
    
    std::ispanstream iss(buffer);
    std::string etiqueta;
    int valor;
    iss >> etiqueta >> valor;  // etiqueta="Valor:", valor=42
}
```

---

## 14. Manejo de errores y depuración

### 14.1 Estrategias de error en C++

| Estrategia | Cuándo usar | Ejemplo |
|------------|-------------|---------|
| **Excepciones** | Errores irrecuperables, precondiciones violadas, constructors | `throw std::runtime_error("...")` |
| **`std::expected<T,E>`** (C++23) | Errores recuperables esperados, APIs públicas | `std::expected<File, Error> open(path)` |
| **`std::optional<T>`** | Ausencia de valor (no error) | `std::optional<int> find(id)` |
| **Códigos de error + out-param** | Interop C, noexcept paths, performance crítico | `bool parse(str, int& out)` |
| **`std::error_code`** | Errores de sistema, errno portable | `std::error_code ec; fs::remove(p, ec);` |

### 14.2 Excepciones: buenas prácticas

```cpp
#include <stdexcept>
#include <system_error>
#include <string>

// Jerarquía personalizada
class MiError : public std::runtime_error {
public:
    using std::runtime_error::runtime_error;
};

class ErrorArchivo : public MiError {
    std::filesystem::path ruta_;
public:
    ErrorArchivo(const std::filesystem::path& p, const char* msg)
        : MiError(std::format("{}: {}", p.string(), msg)), ruta_(p) {}
    const auto& ruta() const { return ruta_; }
};

// Uso: throw by value, catch by const reference
void procesar(const std::filesystem::path& p) {
    if (!std::filesystem::exists(p))
        throw ErrorArchivo(p, "No existe");
    // ...
}

void llamar() {
    try {
        procesar("archivo.txt");
    } catch (const ErrorArchivo& e) {
        std::cerr << "Error archivo: " << e.what() << '\n';
    } catch (const std::exception& e) {
        std::cerr << "Error genérico: " << e.what() << '\n';
    } catch (...) {
        std::cerr << "Error desconocido\n";
    }
}
```

### 14.3 `noexcept` y garantías de excepción

```cpp
// noexcept: promesa de no lanzar (permite optimizaciones: move en vector, etc.)
void swap(int& a, int& b) noexcept {
    int tmp = a; a = b; b = tmp;
}

// Condicional noexcept
template<typename T>
void swap(T& a, T& b) noexcept(std::is_nothrow_move_constructible_v<T> && 
                                std::is_nothrow_move_assignable_v<T>) {
    T tmp = std::move(a);
    a = std::move(b);
    b = std::move(tmp);
}

// noexcept en destructores: SIEMPRE (implícito en C++11+)
// Si destructor lanza durante stack unwinding -> std::terminate
```

### 14.4 Depuración: `std::stacktrace` (C++23)

```cpp
#include <stacktrace>
#include <iostream>
#include <stdexcept>

void funcion_profunda() {
    throw std::runtime_error("Error en profundidad");
}

void funcion_media() {
    funcion_profunda();
}

void funcion_superior() {
    try {
        funcion_media();
    } catch (const std::exception& e) {
        std::cerr << "Excepción: " << e.what() << '\n';
        std::cerr << "Stacktrace:\n" << std::stacktrace::current() << '\n';
    }
}
```

**Salida:**
```
Excepción: Error en profundidad
Stacktrace:
0# funcion_profunda() at main.cpp:5
1# funcion_media() at main.cpp:10
2# funcion_superior() at main.cpp:15
3# main at main.cpp:20
```

### 14.5 Sanitizers y hardening (igual que C)

```bash
# GCC/Clang
-fsanitize=address,undefined -fno-omit-frame-pointer -g
-fsanitize=thread -g
-fstack-protector-strong -D_FORTIFY_SOURCE=3
-Wl,-z,relro,-z,now,-z,noexecstack

# MSVC
/fsanitize=address /guard:cf /sdl /Zc:strictStrings
```

### 14.6 Testing: GoogleTest, doctest, Catch2

**GoogleTest (clásico):**
```cpp
#include <gtest/gtest.h>

TEST(SumaTest, Positivos) {
    EXPECT_EQ(suma(2, 3), 5);
    EXPECT_GT(suma(10, 5), 10);
}

TEST(SumaTest, Negativos) {
    EXPECT_EQ(suma(-2, -3), -5);
}

int main(int argc, char** argv) {
    ::testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```

**doctest (header-only, rápido, moderno):**
```cpp
#define DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN
#include <doctest/doctest.h>

TEST_CASE("Suma") {
    CHECK(suma(2, 3) == 5);
    CHECK(suma(-2, -3) == -5);
    SUBCASE("Con cero") {
        CHECK(suma(0, 5) == 5);
    }
}
```

**Catch2 (v3, header-only):**
```cpp
#define CATCH_CONFIG_MAIN
#include <catch2/catch_test_macros.hpp>

TEST_CASE("Suma", "[math]") {
    REQUIRE(suma(2, 3) == 5);
}
```

---

## 15. Seguridad y hardening

### 15.1 Vulnerabilidades comunes en C++

| Vulnerabilidad | Prevención |
|----------------|------------|
| **Buffer overflow** | `std::vector`, `std::string`, `std::span`, `std::array`, `std::format` (no `sprintf`) |
| **Use-after-free** | Smart pointers, `std::span` no-owning con lifetime claro |
| **Double free** | `unique_ptr`/`shared_ptr` ownership único/compartido |
| **Integer overflow** | `std::saturating_add` (C++26), checked arithmetic libs, `std::optional` retorno |
| **Format string** | `std::format`/`std::print` (no `printf` con string usuario) |
| **Injection (SQL, shell, path)** | Prepared statements, validación, `std::filesystem` canonical paths |
| **Race conditions** | Mutex, atomics, thread-safe queues, `std::jthread` RAII |
| **Spectre/Meltdown** | Compilador mitigations (`-mspeculative-load-hardening`), `std::hardware_destructive_interference_size` |

### 15.2 `std::format` vs `printf`: seguridad

```cpp
// INSEGURO: printf con string de usuario
char *usuario = obtener_entrada();
printf(usuario);  // ¡Usuario puede pasar "%s%s%s" y leer stack!

// SEGURO: std::format/std::print
std::print("{}", usuario);  // Usuario string tratado como literal
```

### 15.3 Validación de entradas

```cpp
#include <charconv>  // from_chars: rápido, sin locale, sin excepciones
#include <optional>

std::optional<int> parse_int_seguro(std::string_view s) {
    int valor;
    auto [ptr, ec] = std::from_chars(s.data(), s.data() + s.size(), valor);
    if (ec == std::errc() && ptr == s.data() + s.size())
        return valor;
    return std::nullopt;
}

// Para float (C++17)
std::optional<double> parse_double_seguro(std::string_view s) {
    double valor;
    auto [ptr, ec] = std::from_chars(s.data(), s.data() + s.size(), valor);
    if (ec == std::errc() && ptr == s.data() + s.size())
        return valor;
    return std::nullopt;
}
```

### 15.4 `std::filesystem` seguro (C++17)

```cpp
#include <filesystem>
namespace fs = std::filesystem;

fs::path ruta_segura(std::string_view entrada, const fs::path& base) {
    fs::path p = entrada;
    // Resuelve symlinks, normaliza, elimina .. 
    fs::path canonica = fs::weakly_canonical(p);
    
    // Verifica que está dentro de base (contención)
    if (!canonica.lexically_relative(base).empty() && 
        canonica.lexically_relative(base).native()[0] != '.') {
        throw std::runtime_error("Path traversal detectado");
    }
    return canonica;
}
```

---

## 16. Buenas prácticas y Core Guidelines

### 16.1 C++ Core Guidelines (GSL)

Resumen de reglas clave (ver [isocpp.github.io/CppCoreGuidelines](https://isocpp.github.io/CppCoreGuidelines/)):

| Regla | Descripción |
|-------|-------------|
| **P.1** | Expresa ideas directamente en código |
| **P.2** | Escribe en C++ estándar (no dialectos) |
| **P.3** | Expresa intención en interfaces |
| **I.10** | Usa excepciones para errores irrecuperables |
| **I.11** | Usa `expected`/`optional` para errores recuperables |
| **I.12** | Usa `noexcept` para funciones que no lanzan |
| **C.1** | Organización: archivo por clase principal |
| **C.2** | Usa `class` para tipos con invariantes, `struct` para datos |
| **C.4** | Make a class usable: constructor, destructor, copy/move |
| **C.20** | Si no puedes evitar herencia, usa `virtual` destructor |
| **C.21** | Si defines `= default` o `= delete` uno, define todos (Rule of 5/6) |
| **Con.1** | Usa conceptos para documentar requisitos de template |
| **Con.2** | Usa `requires` para constraints |
| **T.1** | Usa templates para generalizar algoritmos |
| **T.2** | Usa conceptos para documentar requisitos |
| **ES.1** | Prefiere `auto` con inicializador |
| **ES.2** | Usa `const` y `constexpr` siempre que puedas |
| **ES.3** | No uses macros para constantes/funciones |
| **ES.20** | Usa `std::string_view` para parámetros de solo lectura |
| **ES.25** | Usa `std::span` para arrays contiguos |
| **F.1** | Prefiere funciones a macros |
| **F.2** | Funciones pequeñas, una responsabilidad |
| **F.3** | Mantén funciones cortas (< 50 líneas) |
| **F.15** | Prefiere `return` a parámetros out |
| **F.18** | Usa `std::expected` para errores recuperables |
| **R.1** | Evita punteros crudos owning; usa smart pointers |
| **R.2** | `unique_ptr` por defecto; `shared_ptr` solo si compartido |
| **R.30** | No uses `new`/`delete` directamente |
| **CP.1** | Asume que el código se ejecuta en paralelo |
| **CP.2** | Evita datos compartidos; usa message passing |

### 16.2 Guidelines Support Library (GSL)

```cpp
#include <gsl/gsl>  // Microsoft/GSL o implementación equivalente

// gsl::span<T> -> std::span (C++20)
// gsl::string_span -> std::string_view
// gsl::not_null<T*> - puntero que nunca es null
// gsl::owner<T*> - documenta ownership (para punteros crudos legacy)
// gsl::narrow_cast / gsl::narrow - casts con check en debug
// gsl::finally - RAII cleanup (scope guard)

void foo(gsl::not_null<int*> ptr) {  // Precondición: ptr != nullptr
    *ptr = 42;
}

void bar(int* ptr) {
    auto _ = gsl::finally([ptr]{ std::free(ptr); });  // Cleanup al salir del scope
    // ...
}
```

### 16.3 Estilo y formateo

- **ClangFormat** como estándar de facto
- **`.clang-format`** en raíz del proyecto
- **`clang-format -i`** en pre-commit hook o CI

```yaml
# .clang-format (ejemplo moderno)
BasedOnStyle: LLVM
IndentWidth: 4
TabWidth: 4
UseTab: Never
ColumnLimit: 100
BreakBeforeBraces: Allman  # O Attach (Stroustrup)
AllowShortIfStatementsOnASingleLine: false
AllowShortLoopsOnASingleLine: false
AllowShortFunctionsOnASingleLine: Inline
PointerAlignment: Left
AlignAfterOpenBracket: Align
AlignConsecutiveAssignments: true
AlignConsecutiveDeclarations: true
SortIncludes: true
IncludeCategories:
  - Regex: '^<.*>'
    Priority: 1
  - Regex: '^".*"'
    Priority: 2
```

---

## 17. Herramientas de análisis y calidad

### 17.1 Pipeline CI recomendado

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  build-test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        config: [Debug, Release]
        compiler: [g++-14, clang++-18]
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: |
          sudo apt update
          sudo apt install -y g++-14 clang-18 libc++-18-dev libc++abi-18-dev cmake ninja-build
      - name: Configure
        run: |
          cmake -B build -DCMAKE_BUILD_TYPE=${{ matrix.config }} \
            -DCMAKE_CXX_COMPILER=${{ matrix.compiler }} \
            -DCMAKE_CXX_FLAGS="-Wall -Wextra -Wpedantic -Werror=implicit-fallthrough"
      - name: Build
        run: cmake --build build --parallel
      - name: Static Analysis (clang-tidy)
        run: |
          cmake -B build_tidy -DCMAKE_CXX_COMPILER=clang++-18 \
            -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
          run-clang-tidy-18 -p build_tidy -checks="*,-readability-magic-numbers" -header-filter=.*
      - name: Static Analysis (cppcheck)
        run: cppcheck --enable=all --std=c++23 --inline-suppr src/
      - name: Tests (ASan)
        if: matrix.config == 'Debug'
        run: |
          cmake -B build_asan -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer -g"
          cmake --build build_asan
          ctest --test-dir build_asan --output-on-failure
      - name: Format check
        run: clang-format-18 --dry-run --Werror src/
```

### 17.2 `clang-tidy` checks esenciales

```yaml
# .clang-tidy
Checks: >
  -*, 
  bugprone-*, 
  clang-analyzer-*, 
  concurrency-*, 
  cppcoreguidelines-*, 
  modernize-*, 
  performance-*, 
  portability-*, 
  readability-*,
  -readability-magic-numbers,
  -modernize-use-nullptr,
  -cppcoreguidelines-avoid-magic-numbers,
  -cppcoreguidelines-pro-type-union-access,
  -bugprone-easily-swappable-parameters
WarningsAsErrors: ''
HeaderFilterRegex: '.*'
```

### 17.3 Herramientas adicionales

| Herramienta | Propósito |
|-------------|-----------|
| **PVS-Studio** | Análisis estático comercial (gratis para open source) |
| **Coverity** | Análisis estático empresarial |
| **CodeQL** | GitHub Advanced Security, queries personalizables |
| **SonarQube** | Quality gate, debt técnico |
| **Frama-C** | Verificación formal (C/C++ subset) |
| **KLEE** | Symbolic execution |
| **CBMC** | Bounded model checking |

---

## 18. Ejemplos prácticos explicados paso a paso

### 18.1 Ejemplo 1: Servidor HTTP asíncrono minimalista (con corrutinas + `std::generator`)

**Objetivo:** Demostrar C++20/23: módulos, corrutinas, ranges, `std::print`, `std::expected`.

**Estructura:**
```
http_server/
├── CMakeLists.txt
├── src/
│   ├── main.cpp
│   ├── server.ixx
│   ├── server_impl.cpp
│   ├── request.ixx
│   ├── response.ixx
│   └── router.ixx
└── tests/
```

**`server.ixx` (módulo interface):**
```cpp
export module http.server;

import std;
import http.request;
import http.response;
import http.router;

export namespace http {

class Server {
    Router router_;
    std::string host_;
    uint16_t port_;
    
public:
    Server(std::string host, uint16_t port) 
        : host_(std::move(host)), port_(port) {}
    
    // Registro de rutas (fluent API)
    Server& get(std::string_view path, auto handler) {
        router_.add_route("GET", path, std::move(handler));
        return *this;
    }
    
    Server& post(std::string_view path, auto handler) {
        router_.add_route("POST", path, std::move(handler));
        return *this;
    }
    
    // Inicia servidor (bloqueante)
    std::expected<void, std::error_code> run();
    
    // Para testing: procesa una request directa
    Response handle_request(const Request& req);
};

} // namespace http
```

**`router.ixx`:**
```cpp
export module http.router;

import std;
import http.request;
import http.response;

export namespace http {

using Handler = std::function<Response(const Request&)>;

struct Route {
    std::string method;
    std::string path;
    Handler handler;
};

export class Router {
    std::vector<Route> routes_;
    
public:
    template<typename F>
    void add_route(std::string_view method, std::string_view path, F&& handler) {
        routes_.push_back({std::string(method), std::string(path), 
                          std::forward<F>(handler)});
    }
    
    std::optional<Response> match(const Request& req) const {
        for (const auto& route : routes_) {
            if (route.method == req.method && match_path(route.path, req.path)) {
                return route.handler(req);
            }
        }
        return std::nullopt;
    }
    
private:
    bool match_path(std::string_view pattern, std::string_view path) const {
        // Simplificado: matching exacto o parámetros :id
        // Implementación real: regex o router trie
        return pattern == path;
    }
};

} // namespace http
```

**`main.cpp`:**
```cpp
import std;
import http.server;

int main() {
    http::Server server("127.0.0.1", 8080);
    
    server.get("/", [](const auto& req) {
        return http::Response::ok("¡Hola, C++23 Server!")
            .header("Content-Type", "text/plain");
    })
    .get("/api/usuarios", [](const auto& req) {
        return http::Response::json(R"({"usuarios":["Ana","Bob"]})");
    })
    .post("/api/echo", [](const auto& req) {
        return http::Response::ok(req.body)
            .header("Content-Type", "text/plain");
    });
    
    std::println("Servidor iniciado en http://127.0.0.1:8080");
    if (auto result = server.run(); !result) {
        std::cerr << "Error: " << result.error().message() << '\n';
        return 1;
    }
    return 0;
}
```

---

### 18.2 Ejemplo 2: Procesador de logs paralelizado con ranges + execution policy

**Objetivo:** Parsear archivos de log grandes, filtrar, agregar, exportar JSON.

```cpp
// log_processor.cpp
#include <algorithm>
#include <execution>
#include <fstream>
#include <print>
#include <ranges>
#include <string>
#include <string_view>
#include <vector>
#include <unordered_map>
#include <chrono>
#include <filesystem>

namespace fs = std::filesystem;
namespace rv = std::ranges::views;

struct LogEntry {
    std::chrono::system_clock::time_point timestamp;
    std::string level;
    std::string message;
};

std::optional<LogEntry> parse_line(std::string_view line) {
    // Formato: [2026-11-18 10:30:45] LEVEL message
    if (line.empty() || line[0] != '[') return std::nullopt;
    
    auto end_bracket = line.find(']');
    if (end_bracket == std::string_view::npos) return std::nullopt;
    
    std::string_view ts_str = line.substr(1, end_bracket - 1);
    auto space = line.find(' ', end_bracket + 1);
    if (space == std::string_view::npos) return std::nullopt;
    
    std::string_view level = line.substr(end_bracket + 2, space - end_bracket - 2);
    std::string_view msg = line.substr(space + 1);
    
    // Parse timestamp simplificado
    std::tm tm{};
    std::istringstream iss(std::string(ts_str));
    iss >> std::get_time(&tm, "%Y-%m-%d %H:%M:%S");
    if (iss.fail()) return std::nullopt;
    
    auto tp = std::chrono::system_clock::from_time_t(std::mktime(&tm));
    return LogEntry{tp, std::string(level), std::string(msg)};
}

int main(int argc, char* argv[]) {
    if (argc < 2) {
        std::println("Uso: {} <archivo_log> [nivel]", argv[0]);
        return 1;
    }
    
    fs::path path = argv[1];
    std::string filtro_nivel = argc > 2 ? argv[2] : "";
    
    // Leer todo el archivo (para demo; en producción: mmap o streaming)
    std::string contenido;
    {
        std::ifstream ifs(path, std::ios::binary);
        ifs.seekg(0, std::ios::end);
        contenido.resize(ifs.tellg());
        ifs.seekg(0);
        ifs.read(contenido.data(), contenido.size());
    }
    
    // Split lines (C++23: std::views::split + to<string>)
    auto lineas = contenido 
        | rv::split('\n')
        | rv::transform([](auto&& r) -> std::string_view {
            return std::string_view(&*r.begin(), std::ranges::distance(r));
        });
    
    // Parse paralelo + filter
    std::vector<LogEntry> entradas;
    entradas.reserve(10000);
    
    // Transform + filter en pipeline paralelo
    std::vector<std::optional<LogEntry>> parsed;
    parsed.resize(std::ranges::distance(lineas));
    
    std::transform(std::execution::par, 
        lineas.begin(), lineas.end(), parsed.begin(),
        [](std::string_view l) { return parse_line(l); });
    
    // Extraer válidos y filtrar por nivel
    for (auto& opt : parsed) {
        if (opt && (filtro_nivel.empty() || opt->level == filtro_nivel)) {
            entradas.push_back(std::move(*opt));
        }
    }
    
    // Agregar por nivel (paralelo: reducir requiere cuidado)
    std::unordered_map<std::string, size_t> conteo;
    for (const auto& e : entradas) {
        conteo[e.level]++;
    }
    
    // Top 10 mensajes más frecuentes
    std::unordered_map<std::string, size_t> freq_msg;
    for (const auto& e : entradas) {
        freq_msg[e.message]++;
    }
    
    std::vector<std::pair<std::string, size_t>> top(freq_msg.begin(), freq_msg.end());
    std::partial_sort(top.begin(), top.begin() + std::min<size_t>(10, top.size()), top.end(),
        [](auto& a, auto& b){ return a.second > b.second; });
    
    // Output JSON (simplificado)
    std::println(R"({{"archivo":"{}","total":{},"por_nivel":{)}}",
        path.filename().string(), entradas.size(),
        [&]{ 
            std::string s;
            for (auto it = conteo.begin(); it != conteo.end(); ++it) {
                if (it != conteo.begin()) s += ",";
                s += std::format(R"("{}":{})", it->first, it->second);
            }
            return s;
        }()
    );
}
```

---

### 18.3 Ejemplo 3: Sistema de plugins con `std::expected` y carga dinámica

**Objetivo:** Cargar bibliotecas compartidas (`.so`/`.dll`) como plugins, API versionada, manejo de errores robusto.

```cpp
// plugin_api.h (C API para estabilidad ABI)
#pragma once
#include <cstdint>

#define PLUGIN_API_VERSION 1

typedef struct PluginApi PluginApi;
typedef struct PluginInstance PluginInstance;

typedef int (*PluginInitFunc)(PluginApi* api);
typedef void (*PluginShutdownFunc)(PluginInstance* instance);
typedef const char* (*PluginNameFunc)();
typedef int (*PluginVersionFunc)();

struct PluginApi {
    int version;
    void (*log)(const char* msg);
    // ... más funciones host
};

struct PluginInstance {
    PluginInitFunc init;
    PluginShutdownFunc shutdown;
    PluginNameFunc name;
    PluginVersionFunc version;
    void* handle;  // dlopen handle
};

// plugin_host.cpp
#include <plugin_api.h>
#include <dlfcn.h>  // POSIX: dlopen, dlsym, dlclose
// Windows: LoadLibrary, GetProcAddress, FreeLibrary
#include <expected>
#include <string>
#include <vector>
#include <memory>
#include <print>

class PluginHost {
    std::vector<PluginInstance> plugins_;
    
    static void log_callback(const char* msg) {
        std::println("[Host] {}", msg);
    }
    
public:
    std::expected<void, std::string> load_plugin(const std::string& path) {
        void* handle = dlopen(path.c_str(), RTLD_NOW | RTLD_LOCAL);
        if (!handle) return std::unexpected(std::string("dlopen: ") + dlerror());
        
        auto get_sym = [&](const char* name) -> void* {
            dlerror(); // clear
            void* sym = dlsym(handle, name);
            const char* err = dlerror();
            if (err) throw std::runtime_error(std::string("dlsym ") + name + ": " + err);
            return sym;
        };
        
        PluginInstance plugin;
        plugin.handle = handle;
        plugin.init = reinterpret_cast<PluginInitFunc>(get_sym("plugin_init"));
        plugin.shutdown = reinterpret_cast<PluginShutdownFunc>(get_sym("plugin_shutdown"));
        plugin.name = reinterpret_cast<PluginNameFunc>(get_sym("plugin_name"));
        plugin.version = reinterpret_cast<PluginVersionFunc>(get_sym("plugin_version"));
        
        if (plugin.version() != PLUGIN_API_VERSION) {
            dlclose(handle);
            return std::unexpected("Versión API incompatible");
        }
        
        PluginApi api{PLUGIN_API_VERSION, log_callback};
        if (int rc = plugin.init(&api); rc != 0) {
            dlclose(handle);
            return std::unexpected(std::format("Init falló con código {}", rc));
        }
        
        std::println("Plugin cargado: {} v{}", plugin.name(), plugin.version());
        plugins_.push_back(std::move(plugin));
        return {};
    }
    
    void unload_all() {
        for (auto& p : plugins_) {
            if (p.shutdown) p.shutdown(&p);
            if (p.handle) dlclose(p.handle);
        }
        plugins_.clear();
    }
    
    ~PluginHost() { unload_all(); }
};

// Plugin ejemplo (compilado como .so separado)
// plugin_ejemplo.cpp
extern "C" {
    int plugin_init(PluginApi* api) {
        api->log("Plugin ejemplo inicializado");
        return 0;
    }
    void plugin_shutdown(PluginInstance*) {}
    const char* plugin_name() { return "ejemplo"; }
    int plugin_version() { return PLUGIN_API_VERSION; }
}
```

---

## 19. Mini proyectos

### 19.1 Proyecto 1: Motor de base de datos embebido (LSM-tree + WAL)

**Especificación:**
- `KVStore` con `put(key, value)`, `get(key) -> expected<value>`, `delete(key)`, `scan(prefix)`
- Persistencia: Write-Ahead Log + SSTables (sorted string tables) + MemTable (skip list)
- Compacción background (thread pool)
- Crash recovery: replay WAL al iniciar
- API C++20: `std::expected`, `std::span`, `std::string_view`, corrutinas para async I/O
- Formato binario portable (little-endian, CRC32 checksums)

**Archivos:**
```
kvstore/
├── include/kvstore.h
├── src/
│   ├── kvstore.cpp
│   ├── wal.cpp
│   ├── memtable.cpp (skip list lock-free)
│   ├── sstable.cpp
│   ├── compaction.cpp
│   └── crc32.cpp
├── tests/
└── benchmarks/
```

**Conceptos:** memoria mapeada (`mmap`/`MapViewOfFile`), I/O async (io_uring/IOCP), lock-free structures, serialización binaria, checksums, test de fallos (inyección de fallos).

---

### 19.2 Proyecto 2: Raytracer pathtracing con `std::mdspan` y paralelismo

**Especificación:**
- Renderizador path tracing (Monte Carlo) con BRDFs: diffuse, metal, dielectric, emissive
- BVH (Bounding Volume Hierarchy) para aceleración
- Imagen output: HDR (OpenEXR) o PNG (stb_image_write)
- Paralelismo: `std::execution::par` por scanline + `std::mdspan` para framebuffer
- Materiales: sistema de plugins o `std::variant`
- Cámara: thin lens, depth of field
- Denoising opcional (OIDN)

**Archivos:**
```
pathtracer/
├── include/
│   ├── vec3.h, ray.h, hittable.h, material.h, bvh.h, camera.h
├── src/
│   ├── main.cpp, vec3.cpp, sphere.cpp, bvh.cpp, camera.cpp
│   ├── materials/ (diffuse.cpp, metal.cpp, dielectric.cpp)
│   └── denoise.cpp (opcional)
├── assets/ (escenas .json/.toml)
└── tests/
```

**Conceptos:** álgebra lineal, geometría computacional, muestreo Monte Carlo, BVH SAH, paralelismo fine-grained, gestión memoria arena, serialización escenas.

---

### 19.3 Proyecto 3: Compilador JIT para lenguaje simple (LLVM backend)

**Especificación:**
- Lenguaje: tipado estático, funciones, enteros/flotantes, control de flujo, arrays
- Frontend: lexer (hand-written), parser (recursive descent / Pratt), AST, type checker
- IR: SSA form propio o LLVM IR directo
- Backend: LLVM ORC JIT (C++ API)
- REPL: compila y ejecuta expresiones interactivamente
- Optimizaciones: inlining, constant folding, DCE, loop unrolling (via LLVM passes)

**Archivos:**
```
jitlang/
├── include/
│   ├── lexer.h, parser.h, ast.h, type_checker.h, codegen.h
├── src/
│   ├── lexer.cpp, parser.cpp, ast.cpp, type_checker.cpp, codegen.cpp
│   ├── jit.cpp (LLVM ORC)
│   └── repl.cpp
├── examples/ (programas .jit)
└── tests/
```

**Conceptos:** compiladores, LLVM C++ API, JIT compilation, SSA, register allocation (delegado a LLVM), memory management (LLVM context), error reporting con `std::expected` + `std::source_location`.

---

## 20. Referencias oficiales y recursos

### 20.1 Estándares y documentación oficial

| Recurso | URL | Descripción |
|---------|-----|-------------|
| **ISO C++23 (14882:2024)** | https://www.iso.org/standard/82075.html | Estándar oficial (pago) |
| **Working Draft N4950** | https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4950.pdf | Borrador final C++23 (gratis) |
| **cppreference.com** | https://en.cppreference.com/w/cpp | **Referencia #1** completa, actualizada, ejemplos |
| **C++ Standard Library** | https://en.cppreference.com/w/cpp/header | Headers, contenedores, algoritmos |
| **Compiler Explorer** | https://godbolt.org/ | Ver assembly, probar snippets online |
| **C++ Core Guidelines** | https://isocpp.github.io/CppCoreGuidelines/ | Buenas prácticas oficiales (Bjarne/Herb) |
| **GSL (Guidelines Support Library)** | https://github.com/microsoft/GSL | `span`, `not_null`, `owner`, `finally` |

### 20.2 Libros de referencia modernos

| Libro | Autor | Año | Enfoque |
|-------|-------|-----|---------|
| **C++23: The Complete Guide** | Nicolai Josuttis | 2024 | Referencia exhaustiva C++23 |
| **C++ Templates: The Complete Guide** | Vandevoorde/Josuttis/Gregoire | 2017 (2nd) | Templates profundos |
| **Effective Modern C++** | Scott Meyers | 2014 | 42 ítems C++11/14 |
| **Effective C++** (3rd) | Scott Meyers | 2005 | 55 ítems C++98 (clásico) |
| **More Effective C++** | Scott Meyers | 1996 | 35 ítems avanzados |
| **C++ Concurrency in Action** | Anthony Williams | 2019 (2nd) | Hilos, atomics, memoria C++11/14/17 |
| **Concurrency with Modern C++** | Rainer Grimm | 2023 | C++20/23 concurrency |
| **Functional Programming in C++** | Ivan Čukić | 2019 | FP patterns en C++ |
| **Modern C++ Design** | Andrei Alexandrescu | 2001 | Policy-based design, templates avanzados |
| **API Design for C++** | Martin Reddy | 2011 | Diseño APIs robustas |

### 20.3 Recursos en línea esenciales

| Recurso | URL | Tipo |
|---------|-----|------|
| **Jason Turner (C++ Weekly)** | https://www.youtube.com/@cppweekly | Videos semanales cortos |
| **CppCon / CppNow talks** | https://www.youtube.com/@CppCon | Conferencias anuales |
| **Meeting C++** | https://meetingcpp.com/ | Blog, artículos, conferencias |
| **Fluent{C++}** | https://www.fluentcpp.com/ | Artículos prácticos |
| **Bartek's Coding Blog** | https://www.bfilipek.com/ | C++17/20/23 features |
| **Andrzej's C++ blog** | https://akrzemi1.wordpress.com/ | Excepciones, diseño, core guidelines |
| **Simon Brand** | https://simonbrand.se/ | Templates, metaprogramación, debugging |
| **Rainer Grimm** | https://www.modernescpp.com/ | C++20/23 features detallados |

### 20.4 Bibliotecas recomendadas por categoría

| Categoría | Librerías destacadas |
|-----------|---------------------|
| **Fundacionales** | `{fmt}` (formateo), `spdlog` (logging), `nlohmann/json` (JSON), `CLI11` (CLI), `toml++` (TOML) |
| **Contenedores/ADTs** | `robin_hood_hashing`, `tsl::hopscotch_map`, `parallel-hashmap`, `stx::btree` |
| **Sistemas/OS** | `Boost.Process`, `Boost.Asio` (network), `liburing` (io_uring), `folly` (Facebook) |
| **Serialización** | `cereal`, `msgpack-cxx`, `capnp` (Cap'n Proto), `flatbuffers`, `protobuf` |
| **Testing** | `doctest` (header-only, rápido), `Catch2` (v3), `GoogleTest` (clásico), `Boost.Test` |
| **Benchmarking** | `Google Benchmark`, `nonius`, `hayai` |
| **Math/Ciencia** | `Eigen` (linear algebra), `xtensor` (multi-array), `ceres-solver` (optimization) |
| **Gráficos** | `imgui` (UI immediate), `SDL3` (window/input), `bgfx` (rendering), `vulkan.hpp` |
| **ML/IA** | `ONNX Runtime C++`, `TensorRT`, `libtorch` (PyTorch C++), `ggml` |
| **Embedded** | `ETL` (Embedded Template Library), `Picolibc`, `FreeRTOS` C++ wrappers |

---

## Apéndice A: Referencia rápida C++23

### Palabras clave (adicionales a C++20)
```
consteval          requires           concept            module
import             export             co_await           co_yield
co_return          char8_t            char16_t           char32_t
```

### Atributos C++23
```
[[assume]]         [[nodiscard("")]]  [[deprecated("")]]  [[fallthrough]]
[[maybe_unused]]   [[likely]]         [[unlikely]]        [[noreturn]]
[[no_unique_address]] [[optimize]]    [[gnu::...]]        [[msvc::...]]
```

### Feature test macros (útiles para compatibilidad)
```cpp
#if defined(__cpp_lib_format) && __cpp_lib_format >= 202207L
// std::format disponible
#endif

#if defined(__cpp_lib_expected) && __cpp_lib_expected >= 202202L
// std::expected disponible
#endif

#if defined(__cpp_lib_generator) && __cpp_lib_generator >= 202207L
// std::generator disponible
#endif

#if defined(__cpp_lib_mdspan) && __cpp_lib_mdspan >= 202207L
// std::mdspan disponible
#endif

#if defined(__cpp_modules) && __cpp_modules >= 201907L
// Módulos disponibles
#endif

#if defined(__cpp_concepts) && __cpp_concepts >= 202002L
// Conceptos disponibles
#endif
```

### Headers C++23 nuevos
```cpp
#include <print>           // std::print, std::println
#include <expected>        // std::expected, std::unexpected
#include <generator>       // std::generator
#include <mdspan>          // std::mdspan, std::extents, layouts
#include <flat_map>        // std::flat_map, std::flat_set
#include <stacktrace>      // std::stacktrace
#include <spanstream>      // std::spanstream, std::ospanstream, std::ispanstream
#include <byteswap>        // std::byteswap
#include <bit>             // (C++20) std::popcount, std::rotl, std::bit_cast, etc.
#include <compare>        // (C++20) std::strong_ordering, etc.
#include <concepts>       // (C++20) std::integral, etc.
#include <coroutine>      // (C++20) std::coroutine_handle, etc.
#include <ranges>         // (C++20) std::views, etc.
#include <format>         // (C++20) std::format
#include <source_location>// (C++20) std::source_location
#include <version>        // Feature test macros
```

---

## Apéndice B: Checklist de revisión de código C++

- [ ] Compila sin warnings en `-Wall -Wextra -Wpedantic -Werror` (GCC/Clang) o `/W4 /WX` (MSVC)
- [ ] Pasa `clang-format` y `clang-tidy` (configuración del proyecto)
- [ ] Pasa `cppcheck --enable=all --std=c++23`
- [ ] Pasa tests con ASan/UBSan/TSan habilitados (Debug)
- [ ] Sin memory leaks (Valgrind/ASan clean)
- [ ] Sin data races (TSan/Helgrind clean)
- [ ] `noexcept` correcto en move ctors, swap, destructores
- [ ] Rule of 5/6: si defines uno, define todos (o `= default`/`= delete`)
- [ ] Smart pointers: `unique_ptr` por defecto, `shared_ptr` solo si compartido
- [ ] No `new`/`delete` crudos (salvo allocadores custom)
- [ ] `const`/`constexpr` correcto y ubicuo
- [ ] `std::span`/`string_view` para parámetros de solo lectura
- [ ] Concepts en templates públicos (no SFINAE)
- [ ] Módulos para interfaces principales (si compilador lo soporta)
- [ ] `std::expected` para errores recuperables, excepciones para irrecuperables
- [ ] `std::format`/`std::print` en lugar de `printf`/`iostream` formateo
- [ ] RAII para todos los recursos (archivos, sockets, locks, memoria)
- [ ] `std::jthread` en lugar de `std::thread` (join automático)
- [ ] `std::stop_token` para cancelación cooperativa
- [ ] Headers auto-contenidos, `#pragma once` o guards
- [ ] Documentación Doxygen en APIs públicas
- [ ] Nombres consistentes: `snake_case` vars/funcs, `PascalCase` tipos, `UPPER_SNAKE` macros
- [ ] Sin magic numbers (constantes nombradas `constexpr`)
- [ ] Funciones pequeñas, una responsabilidad
- [ ] Tests unitarios para lógica crítica (`doctest`/`Catch2`/`GTest`)

---

*Fin de la Guía Completa de C++*  
**Versión:** 1.0 (noviembre 2026)  
**Estándar objetivo:** C++23 (ISO/IEC 14882:2024)  
**Licencia:** Material educativo independiente. Consultar licencias de herramientas y bibliotecas referenciadas.