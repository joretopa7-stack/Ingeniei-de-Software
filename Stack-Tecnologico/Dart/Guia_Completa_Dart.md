![Logotipo de Dart](https://dart.dev/assets/img/logo/dart_logo.svg)

# Guía completa de Dart

**Versión objetivo:** Dart 3.5 (con Flutter 3.24)  
**Fecha de referencia:** 18 de noviembre de 2026  
**Nivel:** progresivo, desde fundamentos hasta aplicaciones Flutter/backend  
**Propósito:** material de estudio y consulta técnica para construir aplicaciones type-safe, productivas y multi-plataforma con Dart.

> Dart 3.5 fue liberado en agosto de 2024 junto con Flutter 3.24. Dart 3.0 (mayo 2023) introdujo **Sound Null Safety** obligatorio, **Patterns**, **Records**, **Class Modifiers** (`base`, `interface`, `final`, `sealed`, `mixin`), **Extension Types**, y mejoras en `switch` expressions. La imagen enlazada es el logotipo oficial de Dart; su visualización depende del visor Markdown.

## Índice

1. [Fundamentos y características de Dart](#1-fundamentos-y-características-de-dart)
2. [Instalación, toolchain y ecosistema](#2-instalación-toolchain-y-ecosistema)
3. [Sintaxis y semántica modernas (Dart 3)](#3-sintaxis-y-semántica-modernas-dart-3)
4. [Sistema de tipos y Null Safety](#4-sistema-de-tipos-y-null-safety)
5. [Variables, operadores y expresiones](#5-variables-operadores-y-expresiones)
6. [Control de flujo y Pattern Matching](#6-control-de-flujo-y-pattern-matching)
7. [Funciones, closures y tear-offs](#7-funciones-closures-y-tear-offs)
8. [Clases, mixins, extensions y sealed classes](#8-clases-mixins-extensions-y-sealed-classes)
9. [Generics, variance y type inference](#9-generics-variance-y-type-inference)
10. [Colecciones: List, Set, Map, Records](#10-colecciones-list-set-map-records)
11. [Programación asíncrona: Future, Stream, async/await](#11-programación-asíncrona-future-stream-asyncawait)
12. [Isolates: paralelismo real](#12-isolates-paralelismo-real)
13. [Manejo de errores: Exceptions, Result, Try](#13-manejo-de-errores-exceptions-result-try)
14. [Módulos, librerías y paquetes (pub)](#14-módulos-librerías-y-paquetes-pub)
15. [Testing: unit, widget, integration, golden](#15-testing-unit-widget-integration-golden)
16. [Dart CLI, AOT, JIT, compilación nativa](#16-dart-cli-aot-jit-compilación-nativa)
17. [Backend: Dart Frog, Shelf, Serverpod, Conduit](#17-backend-dart-frog-shelf-serverpod-conduit)
17. [Flutter: widgets, state management, rendering](#18-flutter-widgets-state-management-rendering)
18. [Performance: profiling, memory, size optimization](#19-performance-profiling-memory-size-optimization)
19. [Seguridad y mejores prácticas](#20-seguridad-y-mejores-prácticas)
20. [Herramientas: dart, dartfmt, dart analyze, DCM, Melos](#21-herramientas-dart-dartfmt-dart-analyze-dcm-melos)
21. [Ejemplos prácticos explicados paso a paso](#22-ejemplos-prácticos-explicados-paso-a-paso)
22. [Mini proyectos](#23-mini-proyectos)
23. [Referencias oficiales y recursos](#24-referencias-oficiales-y-recursos)

---

## 1. Fundamentos y características de Dart

### 1.1 Qué es Dart y filosofía

Dart es un lenguaje de programación **optimizado para UI**, desarrollado por Google (Lars Bak, Kasper Lund), liberado en 2011. Sus pilares:

| Principio | Descripción |
|-----------|-------------|
| **Productividad** | Hot reload, type inference, tooling excelente, error messages claros |
| **Performance** | AOT compilation to native ARM/x64, JIT para desarrollo, GC generacional |
| **Portabilidad** | Single codebase → iOS, Android, Web, Windows, macOS, Linux, embedded |
| **Sound Null Safety** | Tipos no-nullables por defecto, flow analysis, zero runtime overhead |
| **Multi-paradigma** | OO (classes, mixins), funcional (lambdas, streams), declarativo (Flutter) |
| **Ecosistema unificado** | `pub.dev`, `dart` CLI, `flutter` CLI, mismo lenguaje para client/server |

### 1.2 Historia y versiones

| Año | Versión | Hitos clave |
|-----|---------|-------------|
| **2011** | Dart 1.0 | Preview, opcional types, isolates |
| **2013** | Dart 1.0 stable | Primer release estable |
| **2018** | Dart 2.0 | **Sound type system**, strong mode by default, nuevo runtime |
| **2019** | Dart 2.6 | `dart2native`, ML-complete |
| **2021** | Dart 2.12 | **Null Safety** (opt-in), FFI, `late`, `required` |
| **2022** | Dart 2.17 | **Records**, **Patterns**, enhanced enums, super parameters |
| **2023** | **Dart 3.0** | **Null Safety obligatorio**, **Sealed classes**, **Class modifiers**, **Extension types**, `switch` expressions, `if`/`case` patterns |
| **2024** | Dart 3.4/3.5 | WasmGC support, `dart:wasm`, macros (experimental), `dart format` improvements |

> **Dart 3.0+ requiere null safety.** Código legacy sin migrar no compila. Usa `dart migrate` para migrar.

### 1.3 Características clave

| Característica | Detalle |
|----------------|---------|
| **Sound Null Safety** | `String?` nullable, `String` non-null; flow analysis, promotion |
| **Patterns** | Destructuring, switch expressions, `case` patterns, collection patterns |
| **Records** | Anonymous tuples con named fields: `(int, String)` o `(x: 1, y: 'a')` |
| **Class Modifiers** | `base`, `interface`, `final`, `sealed`, `mixin`, `abstract` |
| **Extension Types** | Zero-cost wrappers (`extension type E(T) implements I`) |
| **Isolates** | Paralelismo real (heap separado, message passing) |
| **Hot Reload** | Sub-segundo en Flutter, preserva estado |
| **AOT/JIT** | JIT dev (fast iteration), AOT release (native performance) |

---

## 2. Instalación, toolchain y ecosistema

### 2.1 Instalación

```bash
# Flutter SDK (incluye Dart)
# Linux/macOS
curl -fsSL https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.24.0-stable.tar.xz | tar xJ
export PATH="$PATH:`pwd`/flutter/bin"

# Windows: descargar zip desde flutter.dev
# Chocolatey: choco install flutter
# Homebrew: brew install --cask flutter

# Verificar
flutter doctor
dart --version  # Dart 3.5.0
```

### 2.2 Dart SDK standalone (sin Flutter)

```bash
# Linux/macOS
curl -fsSL https://storage.googleapis.com/dart-archive/channels/stable/release/3.5.0/sdk/dartsdk-linux-x64-release.zip -o dart.zip
unzip dart.zip
export PATH="$PATH:`pwd`/dart-sdk/bin"

# Windows: descargar zip desde dart.dev/get-dart
# Chocolatey: choco install dart-sdk
# Homebrew: brew install dart
```

### 2.3 Gestión de versiones: `fvm` (Flutter Version Management)

```bash
dart pub global activate fvm
fvm install 3.24.0
fvm use 3.24.0
fvm flutter doctor
fvm dart --version
```

### 2.4 `pubspec.yaml` completo

```yaml
name: mi_paquete
description: Descripción corta
version: 1.0.0
homepage: https://github.com/usuario/mi_paquete
repository: https://github.com/usuario/mi_paquete
issue_tracker: https://github.com/usuario/mi_paquete/issues
documentation: https://mi-paquete.dev/docs

environment:
  sdk: ">=3.5.0 <4.0.0"

dependencies:
  # Pub packages
  http: ^1.2.0
  logger: ^2.2.0
  freezed_annotation: ^2.4.0
  json_annotation: ^4.9.0
  
  # Path dependency
  paquete_local:
    path: ../paquete_local

dev_dependencies:
  test: ^1.25.0
  mocktail: ^1.0.0
  build_runner: ^2.4.0
  freezed: ^2.5.0
  json_serializable: ^6.8.0
  dart_code_metrics: ^5.0.0
  very_good_analysis: ^6.0.0

# Flutter specific (si aplica)
flutter:
  uses-material-design: true
```

### 2.5 Comandos `dart` y `flutter` esenciales

| Comando | Descripción |
|---------|-------------|
| `dart create -t console` | Nuevo proyecto CLI |
| `dart create -t package` | Nueva librería |
| `dart run` | Ejecuta `bin/main.dart` |
| `dart run bin/mi_script.dart` | Ejecuta script específico |
| `dart compile exe bin/main.dart -o mi_app` | Compila AOT a ejecutable nativo |
| `dart compile aot-snapshot bin/main.dart -o mi_app.aot` | AOT snapshot |
| `dart compile js bin/main.dart -o out.js` | Compila a JavaScript (WasmGC en 3.5+) |
| `dart test` | Ejecuta tests |
| `dart test --coverage=coverage` | Con cobertura |
| `dart pub get` | Descarga dependencias |
| `dart pub upgrade` | Actualiza dependencias |
| `dart pub outdated` | Muestra desactualizadas |
| `dart pub publish --dry-run` | Verifica publicación |
| `dart format .` | Formatea código |
| `dart analyze` | Análisis estático |
| `dart fix --apply` | Aplica fixes automáticos |
| `dart doc` | Genera documentación |

---

## 3. Sintaxis y semántica modernas (Dart 3)

### 3.1 Hola mundo

```dart
void main() {
  print('¡Hola, Dart!');
}
```

```bash
dart run bin/main.dart
```

### 3.2 Variables: type inference + null safety

```dart
// Type inference (preferido)
var nombre = 'Ana';           // String
final edad = 30;              // int, inmutable (single-assignment)
const PI = 3.14159;           // Compile-time constant

// Explícito (cuando inference no basta o para documentar)
String ciudad = 'Madrid';
late String token;            // Inicialización diferida (non-nullable)
String? nullable;             // Nullable (puede ser null)

// late: garantiza inicialización antes de uso, lazy si con initializer
late final String config = _cargarConfig();  // Se ejecuta al primer acceso
```

### 3.3 `final` vs `const`

```dart
final lista = [1, 2, 3];      // Runtime constant, puede ser mutable internamente
lista.add(4);                 // OK: lista es final, no inmutable

const listaConst = [1, 2, 3]; // Compile-time constant, deeply immutable
// listaConst.add(4);         // Error: const list

// Const constructors
class Punto {
  final int x, y;
  const Punto(this.x, this.y);
}
const p = Punto(1, 2);        // Compile-time
```

### 3.4 Operadores modernos

```dart
// Null-aware
String? nombre;
nombre ??= 'Anónimo';         // Asigna solo si null
print(nombre ?? 'Anónimo');   // Default si null
print(nombre?.length);        // Acceso seguro (short-circuits)
nombre ?? throw Error();      // Throw si null

// Cascade (..) - method chaining en mismo objeto
var sb = StringBuffer()
  ..write('Hola')
  ..write(' ')
  ..write('Mundo');

// Spread (... y ...?)
var lista = [1, 2, 3];
var nueva = [0, ...lista, 4];  // [0, 1, 2, 3, 4]
var condicional = [0, if (flag) ...lista];  // Collection if

// Pattern matching en declaraciones (Dart 3)
var [a, b, ...resto] = [1, 2, 3, 4, 5];  // a=1, b=2, resto=[3,4,5]
var {x, y} = {'x': 10, 'y': 20};         // x=10, y=20
```

### 3.5 Collection literals mejorados

```dart
// List
var nums = [1, 2, 3];
var pares = [for (var n in nums) if (n.isEven) n * 2];  // [4, 8]

// Set
var unico = {1, 2, 2, 3};  // {1, 2, 3}

// Map
var mapa = {'clave': 'valor', 'otra': 42};
var invertido = {for (var entry in mapa.entries) entry.value: entry.key};
```

---

## 4. Sistema de tipos y Null Safety

### 4.1 Tipos básicos

```dart
// Primitivos (son objetos)
int entero = 42;
double decimal = 3.14;
bool flag = true;
String texto = 'hola';
num numero = 42;  // int o double

// Nullable vs Non-nullable
String noNulo = 'hola';     // Nunca null
String? nullable = 'hola';  // Puede ser null
nullable = null;            // OK

// Promoción automática (flow analysis)
void procesar(String? s) {
  if (s != null) {
    print(s.length);  // s promovido a String (non-nullable)
  }
  // Aquí s es String? de nuevo
}

// late: promesa de inicialización
late String inicializadoTarde;
inicializadoTarde = 'valor';  // Debe asignarse antes de leer
print(inicializadoTarde);     // OK

// required (para named params)
class Config {
  final String apiKey;
  final int timeout;
  Config({required this.apiKey, this.timeout = 30});
}
Config(apiKey: 'abc');  // timeout = 30 por defecto
```

### 4.2 `dynamic` vs `Object` vs `Object?`

| Tipo | Uso | Nullable |
|------|-----|----------|
| `dynamic` | Desactiva type checking (evitar) | Sí |
| `Object` | Superclase de todo (excepto Null) | No |
| `Object?` | Superclase de todo (incluye Null) | Sí |

```dart
dynamic dinamico = 'hola';
dinamico = 42;  // OK (sin type checking)

Object objeto = 'hola';
// objeto = null;  // Error
Object? objetoNullable = 'hola';
objetoNullable = null;  // OK
```

### 4.3 `Never` / `void` / `Null`

```dart
// Never: función que nunca retorna (throw, exit, infinite loop)
Never fallar(String msg) => throw Exception(msg);

// void: función sin retorno útil
void log(String msg) { print(msg); }

// Null: tipo del literal null (raro usarlo directamente)
Null nulo = null;
```

### 4.4 Type promotion y definite assignment

```dart
void ejemplo(String? input) {
  if (input == null) return;
  // input promovido a String
  print(input.length);
  
  // Con late
  late final String cache;
  if (condicion) {
    cache = calcular();  // Definite assignment analysis
  }
  print(cache);  // OK: analyzer sabe que se asignó
}
```

---

## 5. Variables, operadores y expresiones

### 5.1 Operadores aritméticos

```dart
+  -  *  /  ~/  %       // ~/ = división entera (trunca)
```

### 5.2 Operadores de comparación

```dart
==  !=  >  <  >=  <=
identical(a, b)  // Identidad (misma referencia)
```

### 5.3 Operadores lógicos

```dart
!  &&  ||
```

### 5.4 Operadores bitwise y shift

```dart
&  |  ^  ~  <<  >>
```

### 5.5 Operadores de asignación compuesta

```dart
+=  -=  *=  /=  ~/=  %=  &=  |=  ^=  <<=  >>=
??=  // Null-aware assignment
```

### 5.6 Expresiones condicionales

```dart
// If-case (Dart 3)
var resultado = switch (valor) {
  0 => 'cero',
  1 => 'uno',
  > 0 when valor < 10 => 'pequeño',
  _ => 'otro',
};

// Ternario
var mensaje = condicion ? 'sí' : 'no';
```

---

## 6. Control de flujo y Pattern Matching

### 6.1 `if` / `else` con patterns

```dart
if (case [int a, int b] = lista) {
  print('Primeros dos: $a, $b');
} else if (case {'clave': String v} = mapa) {
  print('Valor: $v');
}
```

### 6.2 `switch` expressions (Dart 3)

```dart
var descripcion = switch (forma) {
  Circulo(radio: var r) => 'Círculo radio $r',
  Rectangulo(ancho: var a, alto: var h) => 'Rectángulo $a x $h',
  Triangulo(base: var b, altura: var h) => 'Triángulo base $b altura $h',
  _ => 'Desconocido',
};

// Switch statement tradicional
switch (comando) {
  case 'iniciar':
    iniciar();
    break;
  case 'parar':
    parar();
    break;
  default:
    ayuda();
}
```

### 6.3 Patterns en `switch`

```dart
// Constant pattern
case 0:
case 'error':

// Variable pattern (binding)
case int n:
  print('Entero: $n');

// List pattern
case [var primero, var segundo, ...var resto]:

// Map pattern
case {'nombre': String n, 'edad': int e}:

// Record pattern
case (var x, var y):

// Type pattern con guard (when)
case int n when n > 0:
  print('Positivo: $n');

// Wildcard
case _:
```

### 6.4 Bucles

```dart
// for clásico
for (var i = 0; i < 10; i++) { }

// for-in (iterables)
for (var item in lista) { }

// for-in con índice (indices package o manual)
for (var i = 0; i < lista.length; i++) { }

// while / do-while
while (condicion) { }
do { } while (condicion);

// break / continue con labels
outer: for (var i = 0; i < 3; i++) {
  for (var j = 0; j < 3; j++) {
    if (i == 1 && j == 1) break outer;
  }
}
```

---

## 7. Funciones, closures y tear-offs

### 7.1 Funciones

```dart
// Sintaxis completa
int sumar(int a, int b) {
  return a + b;
}

// Expression body (=>)
int restar(int a, int b) => a - b;

// Parámetros nombrados (opcionales por defecto)
String saludar({String nombre = 'Mundo', bool formal = false}) =>
    formal ? 'Estimado $nombre' : 'Hola $nombre';

// Parámetros posicionales opcionales
String saludar2(String nombre, [bool formal = false]) =>
    formal ? 'Estimado $nombre' : 'Hola $nombre';

// Required named
void configurar({required String apiKey, int timeout = 30}) { }

// Default values solo en params opcionales
void foo({int x = 0, required int y}) { }

// Main con args
void main(List<String> args) { }
```

### 7.2 Closures y funciones anónimas

```dart
// Lambda
var cuadrado = (int x) => x * x;

// Función anónima completa
var operacion = (int a, int b) {
  return a + b;
};

// Captura variables del scope
Function crearContador() {
  var cuenta = 0;
  return () => ++cuenta;
}
var contador = crearContador();
contador();  // 1
contador();  // 2
```

### 7.3 Tear-offs (function references)

```dart
class Procesador {
  void procesar(String dato) { print('Procesando: $dato'); }
  int sumar(int a, int b) => a + b;
}

var p = Procesador();

// Method tear-off (bound to instance)
var fn = p.procesar;  // Tipo: void Function(String)
fn('hola');

// Static method tear-off
var sumar = Procesador().sumar;  // int Function(int, int)

// Constructor tear-off
var crear = Procesador.new;  // Procesador Function()

// Function literal tear-off (evita wrapper)
lista.forEach(print);  // En lugar de: lista.forEach((x) => print(x))
```

### 7.4 Generators (`sync*` / `async*`)

```dart
// Synchronous generator
Iterable<int> naturales(int n) sync* {
  for (var i = 0; i < n; i++) yield i;
}

// Async generator
Stream<int> naturalesAsync(int n) async* {
  for (var i = 0; i < n; i++) {
    await Future.delayed(Duration(milliseconds: 100));
    yield i;
  }
}
```

---

## 8. Clases, mixins, extensions y sealed classes

### 8.1 Clases básicas

```dart
class Persona {
  // Fields
  final String nombre;
  int edad = 0;
  
  // Constructor
  Persona(this.nombre, this.edad);
  
  // Named constructor
  Persona.anonimo() : nombre = 'Anónimo', edad = 0;
  
  // Factory constructor
  factory Persona.fromJson(Map<String, dynamic> json) =>
      Persona(json['nombre'], json['edad']);
  
  // Methods
  void saludar() => print('Hola, soy $nombre');
  
  // Getter / Setter
  bool get esMayor => edad >= 18;
  set edad(int valor) {
    if (valor >= 0) _edad = valor;
  }
  int _edad = 0;  // Backing field
  
  // Operator overloading
  bool operator ==(Object other) =>
      identical(this, other) ||
      other is Persona && runtimeType == other.runtimeType && nombre == other.nombre;
  
  @override
  int get hashCode => nombre.hashCode;
}
```

### 8.2 Class Modifiers (Dart 3)

| Modifier | Significado |
|----------|-------------|
| `base` | Puede extenderse/implementarse, pero no fuera de la librería |
| `interface` | Solo puede implementarse (`implements`), no extenderse |
| `final` | No puede extenderse ni implementarse fuera de la librería |
| `sealed` | Solo subtipos en misma librería; exhaustividad en switch |
| `mixin` | Solo para `mixin` declaration |
| `abstract` | No instanciable directamente |

```dart
// sealed: exhaustividad en switch
sealed class Forma {}
class Circulo extends Forma { final double radio; Circulo(this.radio); }
class Rectangulo extends Forma { final double ancho, alto; Rectangulo(this.ancho, this.alto); }

double area(Forma f) => switch (f) {
  Circulo(radio: var r) => 3.14159 * r * r,
  Rectangulo(ancho: var a, alto: var h) => a * h,
  // Sin default: compiler verifica exhaustividad
};
```

### 8.3 Mixins

```dart
mixin Loggable {
  void log(String msg) => print('[LOG] $msg');
}

mixin Serializable {
  Map<String, dynamic> toJson();
}

class Usuario with Loggable, Serializable {
  final String nombre;
  Usuario(this.nombre);
  
  @override
  Map<String, dynamic> toJson() => {'nombre': nombre};
  
  void saludar() {
    log('Saludando a $nombre');
    print('Hola $nombre');
  }
}

// Mixin con restricción (on)
mixin Validatable on Object {
  bool get esValido;
}
```

### 8.4 Extensions (extension methods)

```dart
// Extension básica
extension StringExt on String {
  bool get esEmail => contains('@') && contains('.');
  String capitalize() => '${this[0].toUpperCase()}${substring(1)}';
}

void main() {
  'hola'.capitalize();  // 'Hola'
  'test@test.com'.esEmail;  // true
}

// Generic extension
extension ListExt<T> on List<T> {
  T? primeroDonde(bool Function(T) test) {
    for (var item in this) if (test(item)) return item;
    return null;
  }
}

// Extension con static members
extension IntExt on int {
  static const int maxSeguro = 9007199254740991;
  bool get esPar => this % 2 == 0;
}

// Extension on type parameter (Dart 3)
extension type NonEmptyString(String str) implements String {
  NonEmptyString(String s) : assert(s.isNotEmpty), str = s;
  
  String get valor => str;
}
```

### 8.5 Extension Types (Dart 3) - Zero-cost wrappers

```dart
// Wrapper seguro sin overhead de runtime
extension type Id(int value) {
  int get raw => value;
  String toJson() => value.toString();
  
  factory Id.parse(String s) => Id(int.parse(s));
}

void procesar(Id id) { print(id.raw); }

void main() {
  procesar(Id(42));
  // procesar(42);  // Error: int != Id
}
```

---

## 9. Generics, variance y type inference

### 9.1 Generics básicos

```dart
class Caja<T> {
  final T contenido;
  Caja(this.contenido);
  
  T obtener() => contenido;
  void establecer(T nuevo) => contenido = nuevo;  // Error: final
}

var cajaInt = Caja<int>(42);
var cajaStr = Caja<String>('hola');
```

### 9.2 Variance: `covariant`, `contravariant`, `invariant`

```dart
// Por defecto: invariant
class Lista<T> { void add(T item) {} }

// Covariant (solo lectura): out position
class Fuente<out T> { T obtener(); }

// Contravariant (solo escritura): in position
class Sumidero<in T> { void agregar(T item); }

// En Dart: function types son covariant en return, contravariant en params
void Function(Animal) fn1 = (Perro p) {};  // OK: contravariant param
Perro Function() fn2 = () => Animal();     // OK: covariant return
```

### 9.3 Bounds y constraints

```dart
// Upper bound
class Procesador<T extends Comparable<T>> {
  T maximo(T a, T b) => a.compareTo(b) > 0 ? a : b;
}

// Multiple bounds
class Mixto<T extends Numero & Comparable<T>> { }

// Default type parameter
class Contenedor<T = String> {
  final T valor;
  Contenedor(this.valor);
}
var c = Contenedor(42);  // T inferido como int
```

---

## 10. Colecciones: List, Set, Map, Records

### 10.1 `List<E>`

```dart
// Creación
var lista = <int>[1, 2, 3];
var fija = List.filled(5, 0);  // [0,0,0,0,0] fixed-length
var growable = <int>[];        // growable

// Acceso
lista[0] = 10;
lista.add(4);
lista.addAll([5, 6]);
lista.insert(0, 0);

// Inmutables (Dart 3)
var inmutable = List.unmodifiable([1, 2, 3]);

// Métodos funcionales
lista.map((x) => x * 2);
lista.where((x) => x.isEven);
lista.reduce((a, b) => a + b);
lista.fold(0, (a, b) => a + b);
lista.any((x) => x > 5);
lista.every((x) => x > 0);
lista.expand((x) => [x, x * 2]);

// Sort
lista.sort((a, b) => a.compareTo(b));
lista.sort();  // Si T implements Comparable
```

### 10.2 `Set<E>`

```dart
var set = <int>{1, 2, 2, 3};  // {1, 2, 3}
set.add(4);
set.remove(2);
set.contains(3);
set.union({3, 4, 5});
set.intersection({2, 3});
set.difference({1});
```

### 10.3 `Map<K, V>`

```dart
var mapa = <String, int>{'a': 1, 'b': 2};
mapa['c'] = 3;
mapa.putIfAbsent('d', () => 4);
mapa.remove('a');
mapa['clave'] ??= 0;  // Asigna si null/absent

// Iteración
mapa.forEach((k, v) => print('$k: $v'));
for (var entry in mapa.entries) { }

// Inmutable
Map.unmodifiable({'a': 1});
```

### 10.4 Records (Dart 3) - Anonymous tuples

```dart
// Positional record
(int, String) pos = (42, 'hola');
var (num, str) = pos;  // Destructuring

// Named record
({int id, String nombre}) named = (id: 1, nombre: 'Ana');
var (id: i, nombre: n) = named;  // Destructuring con nombres

// En funciones
({String nombre, int edad}) crearUsuario(String n, int e) => (nombre: n, edad: e);

// Como retorno múltiple
(int, String) dividir(int a, int b) => (a ~/ b, a % b == 0 ? 'exacto' : 'resto');

// Records en collections
var puntos = <(int, int)>[(0, 0), (1, 1), (2, 4)];
for (var (x, y) in puntos) { print('$x,$y'); }
```

---

## 11. Programación asíncrona: Future, Stream, async/await

### 11.1 `Future<T>`

```dart
Future<String> obtenerDato() async {
  await Future.delayed(Duration(seconds: 1));
  return 'datos';
}

// Consumir
obtenerDato().then((valor) => print(valor));
obtenerDato().catchError((e) => print('Error: $e'));

// async/await
void main() async {
  try {
    var dato = await obtenerDato();
    print(dato);
  } catch (e) {
    print('Error: $e');
  } finally {
    print('Limpieza');
  }
}

// Paralelismo
var resultados = await Future.wait([
  obtenerDato(),
  obtenerOtroDato(),
]);
```

### 11.2 `Stream<T>`

```dart
Stream<int> contador(int n) async* {
  for (var i = 0; i < n; i++) {
    await Future.delayed(Duration(milliseconds: 100));
    yield i;
  }
}

// Consumir
await for (var i in contador(5)) { print(i); }

// Stream controllers (para crear streams programáticamente)
var controller = StreamController<int>.broadcast();
controller.add(1);
controller.add(2);
controller.close();

// Transformaciones
contador(10)
  .where((x) => x.isEven)
  .map((x) => x * 2)
  .take(3)
  .listen(print);

// Broadcast vs single-subscription
var broadcast = Stream.fromIterable([1,2,3]).asBroadcastStream();
broadcast.listen(print);
broadcast.listen(print);  // OK: multiple listeners
```

### 11.3 `Future` vs `Stream`

| | `Future<T>` | `Stream<T>` |
|--|-------------|-------------|
| Cardinalidad | Un valor | Cero o más valores |
| Uso | Operación única (HTTP, DB query) | Eventos continuos (UI, WebSocket, archivos) |
| Backpressure | No | Sí (pause/resume) |
| Cancelación | `Future.any` / timeout | `StreamSubscription.cancel()` |

### 11.4 `Completer` y `StreamController`

```dart
// Completer: crear Future controlado manualmente
Future<int> calcularConCompleter() {
  var completer = Completer<int>();
  Timer(Duration(seconds: 1), () => completer.complete(42));
  return completer.future;
}

// StreamController: crear Stream programáticamente
Stream<int> crearStream() {
  var controller = StreamController<int>();
  Timer.periodic(Duration(seconds: 1), (t) {
    controller.add(t.tick);
    if (t.tick >= 5) controller.close();
  });
  return controller.stream;
}
```

---

## 12. Isolates: paralelismo real

### 12.1 Conceptos

- **Isolate** = heap separado + event loop propio + message passing
- No shared memory → no data races
- Comunicación: `SendPort` / `ReceivePort` (message passing)
- `Isolate.spawn()` / `Isolate.run()` (Dart 2.17+)

### 12.2 `Isolate.run()` (simple, Dart 2.17+)

```dart
import 'dart:isolate';

int trabajoPesado(int n) {
  var r = 0;
  for (var i = 0; i < n; i++) r += i * i;
  return r;
}

void main() async {
  // Ejecuta en isolate separado, retorna Future
  var resultado = await Isolate.run(() => trabajoPesado(10_000_000));
  print('Resultado: $resultado');
  
  // Múltiples en paralelo
  var resultados = await Future.wait([
    Isolate.run(() => trabajoPesado(1_000_000)),
    Isolate.run(() => trabajoPesado(2_000_000)),
    Isolate.run(() => trabajoPesado(3_000_000)),
  ]);
  print(resultados);
}
```

### 12.3 `Isolate.spawn()` (control total)

```dart
import 'dart:isolate';

void worker(SendPort sendPort) {
  var receivePort = ReceivePort();
  sendPort.send(receivePort.sendPort);  // Envía su SendPort al main
  
  receivePort.listen((message) {
    if (message is int) {
      var resultado = message * message;
      sendPort.send(resultado);
    }
  });
}

void main() async {
  var receivePort = ReceivePort();
  await Isolate.spawn(worker, receivePort.sendPort);
  
  // Recibir SendPort del worker
  var sendPort = await receivePort.first as SendPort;
  
  // Enviar trabajo
  var responsePort = ReceivePort();
  sendPort.send(10);  // Enviar mensaje con respuesta a responsePort
  
  var resultado = await responsePort.first;
  print('Resultado: $resultado');
}
```

### 12.4 `compute()` (Flutter: shortcut para Isolate.run)

```dart
import 'package:flutter/foundation.dart';

int fibonacci(int n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

void main() async {
  // En Flutter, usa compute para CPU-bound work
  var resultado = await compute(fibonacci, 40);
  print(resultado);
}
```

### 12.5 Transferables (zero-copy)

```dart
// Transferir ownership de objetos grandes (ByteBuffer, Image, etc.)
var buffer = Uint8List(10_000_000);
// ... llenar buffer ...

await Isolate.run(() => procesar(buffer), 
  // Dart 3.2+: transferables (experimental)
  // transferables: [buffer]  // buffer no usable aquí después
);
```

---

## 13. Manejo de errores: Exceptions, Result, Try

### 13.1 Exceptions tradicionales

```dart
void lanzar() => throw Exception('Algo falló');

void main() {
  try {
    lanzar();
  } on FormatException catch (e) {
    print('Formato: $e');
  } on Exception catch (e, stackTrace) {
    print('Excepción: $e\nStack: $stackTrace');
  } catch (e, stackTrace) {
    print('Desconocido: $e');
  } finally {
    print('Limpieza');
  }
}

// Custom exception
class MiError implements Exception {
  final String mensaje;
  final int codigo;
  MiError(this.mensaje, this.codigo);
  @override String toString() => 'MiError($codigo): $mensaje';
}

throw MiError('No encontrado', 404);
```

### 13.2 `Result` pattern (funcional, sin exceptions)

```dart
// package: result_dart o implementación propia
sealed class Result<T, E> {
  const Result();
  T getOrThrow();
  T getOrElse(T defaultValue);
  Result<U, E> map<U>(U Function(T) f);
  Result<T, E> flatMap<U>(Result<U, E> Function(T) f);
}

class Ok<T, E> extends Result<T, E> {
  final T value;
  const Ok(this.value);
  @override T getOrThrow() => value;
  @override T getOrElse(T defaultValue) => value;
  @override Result<U, E> map<U>(U Function(T) f) => Ok(f(value));
  @override Result<T, E> flatMap<U>(Result<U, E> Function(T) f) => f(value);
}

class Err<T, E> extends Result<T, E> {
  final E error;
  const Err(this.error);
  @override T getOrThrow() => throw error;
  @override T getOrElse(T defaultValue) => defaultValue;
  @override Result<U, E> map<U>(U Function(T) f) => Err(error);
  @override Result<T, E> flatMap<U>(Result<U, E> Function(T) f) => Err(error);
}

// Uso
Result<int, String> dividir(int a, int b) =>
    b == 0 ? Err('División por cero') : Ok(a ~/ b);

void main() {
  dividir(10, 2)
    .map((x) => x * 2)
    .flatMap((x) => dividir(x, 2))
    .onSuccess(print)  // 2
    .onError(print);   // no se ejecuta
}
```

### 13.3 `Try` / `Option` (package: fpdart / dartz)

```dart
// fpdart: Option, Either, Task, IO
import 'package:fpdart/fpdart.dart';

Option<int> parseInt(String s) {
  return int.tryParse(s).toOption();
}

Either<String, int> dividirSeguro(int a, int b) {
  if (b == 0) return Left('División por cero');
  return Right(a ~/ b);
}

// Pattern matching con Either
dividirSeguro(10, 2).fold(
  (error) => print('Error: $error'),
  (valor) => print('Resultado: $valor'),
);
```

---

## 14. Módulos, librerías y paquetes (pub)

### 14.1 Estructura de librería

```
mi_paquete/
├── lib/
│   ├── mi_paquete.dart      # Export principal
│   ├── src/                 # Implementación privada
│   │   ├── interno.dart
│   │   └── utils.dart
│   └── modelos.dart         # Público
├── test/
├── example/
├── pubspec.yaml
└── README.md
```

### 14.2 `lib/mi_paquete.dart` (public API)

```dart
// Export público
export 'src/utils.dart' show utilidadPublica;
export 'modelos.dart';

// Ocultar implementación
// No exportar 'src/interno.dart'
```

### 14.3 `part` / `part of` (dividir archivo grande)

```dart
// archivo_principal.dart
library mi_paquete;
part 'parte1.dart';
part 'parte2.dart';

// parte1.dart
part of mi_paquete;
// código...
```

> **Nota:** Preferir librerías separadas (`export`) sobre `part` para mejor encapsulation.

### 14.4 Publicar en pub.dev

```bash
dart pub publish --dry-run  # Verifica
dart pub publish            # Publica (requiere cuenta Google)
```

### 14.5 Versioning semántico

```yaml
# pubspec.yaml
version: 1.2.3+4  # version: major.minor.patch+build
```

- **Breaking changes** → major++
- **Features compatibles** → minor++
- **Bug fixes** → patch++

---

## 15. Testing: unit, widget, integration, golden

### 15.1 Unit tests (`test/`)

```dart
// test/calculadora_test.dart
import 'package:test/test.dart';
import 'package:mi_paquete/calculadora.dart';

void main() {
  group('Calculadora', () {
    test('suma dos números', () {
      expect(Calculadora.sumar(2, 3), equals(5));
    });
    
    test('lanza excepción al dividir por cero', () {
      expect(() => Calculadora.dividir(10, 0), throwsA(isA<ArgumentError>()));
    });
    
    // Data-driven tests
    test('múltiples casos', () {
      final cases = [
        (a: 1, b: 2, expected: 3),
        (a: -1, b: 1, expected: 0),
        (a: 0, b: 0, expected: 0),
      ];
      for (var (a, b, expected) in cases) {
        expect(Calculadora.sumar(a, b), equals(expected), reason: '$a + $b');
      }
    });
  });
}
```

```bash
dart test
dart test --coverage=coverage
dart test --reporter=expanded
```

### 15.2 Mocking (`mocktail` / `mockito`)

```dart
// mocktail (simpler, no codegen)
import 'package:mocktail/mocktail.dart';

class MiServicio {
  Future<String> obtener() async => 'real';
}

class MockServicio extends Mock implements MiServicio {}

void main() {
  test('usa mock', () async {
    final mock = MockServicio();
    when(() => mock.obtener()).thenAnswer((_) async => 'mocked');
    expect(await mock.obtener(), equals('mocked'));
    verify(() => mock.obtener()).called(1);
  });
}
```

### 15.3 Integration tests (`integration_test/`)

```dart
// integration_test/app_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:mi_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();
  
  testWidgets('flujo completo', (tester) async {
    app.main();
    await tester.pumpAndSettle();
    expect(find.text('Hola'), findsOneWidget);
  });
}
```

```bash
flutter test integration_test/app_test.dart
# O en dispositivo:
flutter test integration_test/app_test.dart -d <device-id>
```

### 15.4 Golden tests (visual regression)

```dart
// test/golden_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:golden_toolkit/golden_toolkit.dart';

void main() {
  testGoldens('MiWidget', (tester) async {
    await tester.pumpWidgetBuilder(MyWidget());
    await screenMatchesGolden(tester, 'mi_widget');
  });
}
```

```bash
# Generar goldens iniciales
flutter test --update-goldens
```

---

## 16. Dart CLI, AOT, JIT, compilación nativa

### 16.1 Modos de ejecución

| Modo | Uso | Compilación |
|------|-----|-------------|
| **JIT** | Desarrollo (hot reload) | Just-in-time, incremental |
| **AOT** | Release (producción) | Ahead-of-time a código nativo |
| **Kernel** | Intermedio | `.dill` (portable, usado por Flutter) |
| **WasmGC** | Web (Dart 3.5+) | WebAssembly con GC integrado |
| **JS** | Web legacy | `dart compile js` |

### 16.2 Compilación AOT nativa

```bash
# Ejecutable standalone (self-contained)
dart compile exe bin/main.dart -o mi_app

# AOT snapshot (requiere dart runtime)
dart compile aot-snapshot bin/main.dart -o mi_app.aot
dart run mi_app.aot  # O: dartaotruntime mi_app.aot

# Opciones
dart compile exe bin/main.dart -o mi_app \
  --target-os=linux \
  --target-arch=arm64 \
  -O2  # Optimización nivel 2
```

### 16.3 Compilación a JavaScript / Wasm

```bash
# JavaScript (legacy web)
dart compile js bin/main.dart -o build/main.js

# WebAssembly (Dart 3.5+, WasmGC)
dart compile wasm bin/main.dart -o build/main.wasm
# Requiere: <script type="module"> import init from './main.wasm'; await init(); </script>
```

### 16.4 `dart2native` / `dart2aot` (legacy names)

```bash
# Aliases (deprecated, usar dart compile)
dart2native bin/main.dart -o mi_app
dart2aot bin/main.dart -o mi_app.aot
```

---

## 17. Backend: Dart Frog, Shelf, Serverpod, Conduit

### 17.1 Dart Frog (simplista, tipo FastAPI)

```bash
dart pub global activate dart_frog
dart_frog create mi_api
cd mi_api
dart_frog dev
```

```dart
// routes/usuarios.dart
import 'package:dart_frog/dart_frog.dart';

Future<Response> onRequest(RequestContext context) async {
  switch (context.request.method) {
    case HttpMethod.get:
      return Response.json(body: {'usuarios': ['Ana', 'Bob']});
    case HttpMethod.post:
      final body = await context.request.json();
      return Response.json(body: {'creado': body}, statusCode: 201);
    default:
      return Response(statusCode: 405);
  }
}

// Middleware
Handler middleware(Handler handler) {
  return (context) async {
    print('Request: ${context.request.uri}');
    return handler(context);
  };
}
```

### 17.2 Shelf (bajo nivel, middleware-based)

```dart
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_router/shelf_router.dart';

final router = Router()
  ..get('/usuarios', (request) => Response.ok('Lista usuarios'))
  ..post('/usuarios', (request) async {
    final body = await request.readAsString();
    return Response.ok('Creado: $body');
  });

void main() async {
  var handler = const Pipeline()
    .addMiddleware(logRequests())
    .addHandler(router.call);
  
  var server = await io.serve(handler, 'localhost', 8080);
  print('Servidor en ${server.address}:${server.port}');
}
```

### 17.3 Serverpod (full-stack, codegen, ORM, auth)

```bash
serverpod create mi_backend
cd mi_backend
serverpod generate
```

```yaml
# config/generator.yaml
generator:
  options:
    dart:
      client: true
      server: true
```

```dart
// Endpoint (genera cliente automáticamente)
class UsuarioEndpoint extends Endpoint {
  Future<Usuario> crear(CrearUsuario input) async {
    final usuario = Usuario(nombre: input.nombre, email: input.email);
    await Usuario.insert(usuario);
    return usuario;
  }
}
```

### 17.4 Conduit (OpenAPI, DI, ORM, testing)

```dart
import 'package:conduit/conduit.dart';

class MiControlador extends ResourceController {
  @Operation.get()
  Future<Response> obtenerUsuarios() async {
    final usuarios = await query<Usuario>().fetch();
    return Response.ok(usuarios);
  }
  
  @Operation.post()
  Future<Response> crearUsuario(@Bind.body() CrearUsuario input) async {
    final usuario = Usuario()..nombre = input.nombre..email = input.email;
    await query<Usuario>().insert(usuario);
    return Response.ok(usuario);
  }
}
```

---

## 18. Flutter: widgets, state management, rendering

### 18.1 Widgets básicos

```dart
// StatelessWidget (inmutable)
class Saludo extends StatelessWidget {
  final String nombre;
  const Saludo(this.nombre, {super.key});
  
  @override
  Widget build(BuildContext context) {
    return Text('Hola, $nombre!');
  }
}

// StatefulWidget (mutable state)
class Contador extends StatefulWidget {
  const Contador({super.key});
  @override State<Contador> createState() => _ContadorState();
}

class _ContadorState extends State<Contador> {
  int _cuenta = 0;
  
  void _incrementar() => setState(() => _cuenta++);
  
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Cuenta: $_cuenta'),
        ElevatedButton(onPressed: _incrementar, child: Text('+')),
      ],
    );
  }
}
```

### 18.2 State Management

| Enfoque | Paquetes | Características |
|---------|----------|-----------------|
| **Provider** | `provider` | Simple, InheritedWidget wrapper |
| **Riverpod** | `flutter_riverpod` | Compile-safe, testing fácil, no context |
| **Bloc/Cubit** | `flutter_bloc` | Eventos/Estados, testable, devtools |
| **GetX** | `get` | Todo-en-uno, reactivo, routing |
| **Provider + ChangeNotifier** | Built-in | Simple, mutable state |
| **Redux** | `flutter_redux` | Single store, actions, reducers |

**Riverpod ejemplo (recomendado 2024):**

```dart
// providers.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

final contadorProvider = StateNotifierProvider<ContadorNotifier, int>((ref) {
  return ContadorNotifier();
});

class ContadorNotifier extends StateNotifier<int> {
  ContadorNotifier() : super(0);
  void incrementar() => state++;
  void decrementar() => state--;
}

// Uso en widget
class ContadorWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final cuenta = ref.watch(contadorProvider);
    return Text('Cuenta: $cuenta');
  }
}
```

### 18.3 Navigation (GoRouter - recomendado)

```dart
// router.dart
import 'package:go_router/go_router.dart';

final router = GoRouter(
  routes: [
    GoRoute(path: '/', builder: (_,__) => HomeScreen()),
    GoRoute(
      path: '/usuario/:id',
      builder: (_, state) => UsuarioScreen(id: state.pathParameters['id']!),
    ),
    ShellRoute(
      builder: (_, __, child) => ScaffoldWithNavBar(child: child),
      routes: [
        GoRoute(path: '/perfil', builder: (_,__) => PerfilScreen()),
        GoRoute(path: '/config', builder: (_,__) => ConfigScreen()),
      ],
    ),
  ],
  errorBuilder: (_,__) => ErrorScreen(),
);
```

### 18.4 Rendering pipeline

```
Framework (Widget tree) 
  → Element tree (BuildContext) 
  → RenderObject tree (layout/paint) 
  → Layer tree (compositing) 
  → GPU (Skia/Impeller)
```

- **Hot Reload**: Inyecta código en VM corriendo, preserva estado
- **Hot Restart**: Reinicia app, pierde estado
- **Impeller** (Flutter 3.10+): Nuevo rendering engine, precompila shaders, mejor performance

---

## 19. Performance: profiling, memory, size optimization

### 19.1 Dart DevTools

```bash
dart devtools
# O en Flutter:
flutter devtools
```

Tabs clave:
- **Performance**: Flame chart, timeline, CPU, GC
- **Memory**: Heap snapshots, allocation tracking, leaks
- **Network**: HTTP requests, WebSocket frames
- **Logging**: Structured logs, filter
- **Debugger**: Breakpoints, variables, call stack
- **Inspector**: Widget tree, render tree, semantics

### 19.2 Profiling en CLI

```bash
# CPU profile
dart run --observe bin/main.dart
# Conectar DevTools a puerto observado

# Heap snapshot
dart run --enable-vm-service=8181 bin/main.dart
# En DevTools -> Memory -> Take snapshot

# Tamaño de compilado
dart compile exe bin/main.dart -o app
ls -lh app
```

### 19.3 Optimización de tamaño

```yaml
# pubspec.yaml (Flutter)
flutter:
  assets:
    - assets/images/
  fonts:
    - family: MiFuente
      fonts:
        - asset: fonts/MiFuente.ttf

# Tree shaking automático en release
# flutter build apk --release
# flutter build ios --release
# flutter build web --release --wasm
```

### 19.4 Memory leaks comunes

```dart
// ❌ Listener no removido
stream.listen((x) => print(x));
// ✅
final sub = stream.listen((x) => print(x));
sub.cancel();

// ❌ Controller no cerrado
final controller = StreamController();
// ✅
controller.close();

// ❌ AnimationController no disposed
class _MiState extends State<MiWidget> with SingleTickerProviderStateMixin {
  late final AnimationController controller;
  @override void initState() { super.initState(); controller = AnimationController(vsync: this); }
  @override void dispose() { controller.dispose(); super.dispose(); }
}
```

---

## 20. Seguridad y mejores prácticas

### 20.1 Null Safety obligatorio

```dart
// ❌ Mal: nullable sin necesidad
String? nombre = obtenerNombre();

// ✅ Bien: non-nullable con late o required
late final String nombre = obtenerNombre();
// o
String nombre = obtenerNombre() ?? 'Default';
```

### 20.2 Evitar `dynamic`

```dart
// ❌
dynamic datos = jsonDecode(respuesta);
print(datos['campo']);  // Sin type safety

// ✅
final datos = jsonDecode(respuesta) as Map<String, dynamic>;
final campo = datos['campo'] as String?;
```

### 20.3 Validación de entrada

```dart
// Zod-like validation (package: validator o custom)
class Usuario {
  final String email;
  Usuario(this.email) {
    if (!email.contains('@')) throw ArgumentError('Email inválido');
  }
}

// O con freezed + json_serializable + validators
@freezed
class Usuario with _$Usuario {
  factory Usuario({required String email}) = _Usuario;
  // Validación en fromJson
}
```

### 20.3 Dependencias seguras

```bash
dart pub outdated --mode=null-safety
dart pub upgrade --major-versions  # Cuidado: breaking changes
```

---

## 21. Herramientas: dart, dartfmt, dart analyze, DCM, Melos

### 21.1 `dart format`

```bash
dart format .                    # Formatea todo
dart format --line-length 100 .  # Custom line length
dart format --set-exit-if-changed .  # CI check
```

### 21.2 `dart analyze`

```bash
dart analyze                     # Análisis completo
dart analyze --fatal-infos       # Trata infos como errores
dart analyze --fatal-warnings    # Trata warnings como errores
```

### 21.3 `analysis_options.yaml`

```yaml
include: package:very_good_analysis/analysis_options.yaml

linter:
  rules:
    - avoid_print
    - avoid_unused_constructor_parameters
    - cancel_subscriptions
    - close_sinks
    - prefer_const_constructors
    - prefer_final_fields
    - prefer_single_quotes
    - unawaited_futures
```

### 21.4 DCM (Dart Code Metrics) - Linter avanzado

```bash
dart pub global activate dcm
dcm analyze .
dcm check-unused-code .
dcm check-unnecessary-nullable .
```

```yaml
# dcm.yaml
rules:
  - avoid_dynamic
  - avoid_unused_generics
  - prefer_trailing_comma
  - avoid_slow_async_io
```

### 21.5 Melos (monorepo management)

```bash
dart pub global activate melos
melos bootstrap
melos run test
melos run build
melos exec -- dart analyze
```

```yaml
# melos.yaml
name: mi_monorepo
packages:
  - packages/*
  - apps/*
scripts:
  test: melos exec -- dart test
  analyze: melos exec -- dart analyze
  format: melos exec -- dart format .
```

### 21.6 Very Good CLI (starter templates)

```bash
dart pub global activate very_good_cli
very_good create flutter_app mi_app
very_good create dart_cli mi_cli
very_good create dart_package mi_paquete
```

---

## 22. Ejemplos prácticos explicados paso a paso

### 22.1 Ejemplo 1: CLI tool con `args` + `logger`

```bash
dart create -t console mi_cli
cd mi_cli
dart pub add args logger
```

```dart
// bin/main.dart
import 'package:args/args.dart';
import 'package:logger/logger.dart';

final logger = Logger();

void main(List<String> args) {
  final parser = ArgParser()
    ..addOption('nombre', abbr: 'n', help: 'Nombre a saludar', defaultsTo: 'Mundo')
    ..addFlag('formal', abbr: 'f', negatable: false, help: 'Saludo formal')
    ..addFlag('help', abbr: 'h', negatable: false, help: 'Muestra ayuda');

  final results = parser.parse(args);
  
  if (results['help'] as bool) {
    print('Uso: mi_cli [opciones]');
    print(parser.usage);
    return;
  }
  
  final nombre = results['nombre'] as String;
  final formal = results['formal'] as bool;
  
  final saludo = formal ? 'Estimado $nombre' : '¡Hola, $nombre!';
  logger.i(saludo);
}
```

```bash
dart run bin/main.dart -n Ana -f
dart compile exe bin/main.dart -o mi_cli
./mi_cli -n Ana
```

---

### 22.2 Ejemplo 2: HTTP client con `http` + `freezed` + `json_serializable`

```bash
dart pub add http freezed_annotation json_annotation
dart pub add dev:build_runner freezed json_serializable
```

```dart
// lib/models/usuario.dart
import 'package:freezed_annotation/freezed_annotation.dart';
import 'package:json_annotation/json_annotation.dart';

part 'usuario.freezed.dart';
part 'usuario.g.dart';

@freezed
class Usuario with _$Usuario {
  factory Usuario({
    required int id,
    required String nombre,
    required String email,
    @Default(false) bool activo,
  }) = _Usuario;

  factory Usuario.fromJson(Map<String, dynamic> json) => _$UsuarioFromJson(json);
}
```

```dart
// lib/api/client.dart
import 'package:http/http.dart' as http;
import 'dart:convert';
import 'models/usuario.dart';

class ApiClient {
  final http.Client _client;
  final String baseUrl;
  
  ApiClient({http.Client? client, this.baseUrl = 'https://api.ejemplo.com'})
      : _client = client ?? http.Client();
  
  Future<List<Usuario>> obtenerUsuarios() async {
    final response = await _client.get(Uri.parse('$baseUrl/usuarios'));
    if (response.statusCode != 200) throw Exception('HTTP ${response.statusCode}');
    final List<dynamic> json = jsonDecode(response.body);
    return json.map((e) => Usuario.fromJson(e as Map<String, dynamic>)).toList();
  }
  
  Future<Usuario> crearUsuario(Usuario usuario) async {
    final response = await _client.post(
      Uri.parse('$baseUrl/usuarios'),
      headers: {'Content-Type': 'application/json'},
      body: jsonEncode(usuario.toJson()),
    );
    if (response.statusCode != 201) throw Exception('HTTP ${response.statusCode}');
    return Usuario.fromJson(jsonDecode(response.body));
  }
}
```

```bash
dart run build_runner build --delete-conflicting-outputs
```

---

### 22.3 Ejemplo 3: Background processing con Isolates + Stream

```dart
// lib/worker.dart
import 'dart:isolate';

class TareaWorker {
  static Future<int> calcularFactorial(int n) => Isolate.run(() {
    var r = 1;
    for (var i = 2; i <= n; i++) r *= i;
    return r;
  });
  
  static Stream<int> factorialesSecuenciales(List<int> numeros) async* {
    for (final n in numeros) {
      yield await calcularFactorial(n);
    }
  }
}

// lib/main.dart
import 'worker.dart';

void main() async {
  final numeros = [5, 10, 15, 20];
  
  print('Calculando factoriales en paralelo...');
  final resultados = await Future.wait(
    numeros.map((n) => TareaWorker.calcularFactorial(n))
  );
  print('Resultados: $resultados');
  
  print('\nStream secuencial:');
  await for (final r in TareaWorker.factorialesSecuenciales(numeros)) {
    print('Factorial: $r');
  }
}
```

---

## 23. Mini proyectos

### 23.1 Proyecto 1: Task manager CLI con persistencia (SQLite + drift)

**Especificación:**
- `task add "descripción" --due 2026-12-31 --priority high`
- `task list --filter pending|done --sort priority|due`
- `task done <id>`
- `task delete <id>`
- Persistencia con `drift` (SQLite type-safe)
- Exportar a JSON/CSV

**Paquetes:** `drift`, `sqlite3`, `args`, `logger`, `intl`, `path`

---

### 23.2 Proyecto 2: API GraphQL con `graphql_server` + `ferry` client

**Especificación:**
- Schema: Usuario, Publicación, Comentario
- Resolvers con DataLoader (N+1 prevention)
- Autenticación JWT
- Subscriptions (real-time)
- Cliente Flutter con `ferry` (normalized cache)

**Paquetes:** `graphql_server`, `ferry`, `gql_codegen`, `jwt_decode`

---

### 23.3 Proyecto 3: Juego 2D con Flame (Flutter game engine)

**Especificación:**
- Plataformas, física (collision detection)
- Sprites animados, particle systems
- Estado: menu, playing, paused, game over
- High scores persistidos (shared_preferences)
- Audio (flame_audio)

**Paquetes:** `flame`, `flame_audio`, `flame_tiled`, `shared_preferences`

---

## 24. Referencias oficiales y recursos

### 24.1 Documentación oficial

| Recurso | URL | Descripción |
|---------|-----|-------------|
| **Dart Language Tour** | https://dart.dev/guides/language/language-tour | Tour oficial del lenguaje |
| **Dart SDK Docs** | https://api.dart.dev/ | API reference completa |
| **Effective Dart** | https://dart.dev/effective-dart | Guía de estilo y mejores prácticas |
| **Dart 3 Migration** | https://dart.dev/null-safety/migration | Guía migración a Dart 3 |
| **Flutter Docs** | https://docs.flutter.dev/ | Documentación Flutter |
| **Pub.dev** | https://pub.dev/ | Repositorio de paquetes |

### 24.2 Libros recomendados

| Libro | Autor | Enfoque |
|-------|-------|---------|
| **Dart in Action** | Chris Buckett | Práctico, completo |
| **Flutter in Action** | Eric Windmill | Flutter desde cero |
| **Pragmatic Flutter** | Priyanka Tyagi | Patrones, arquitectura |
| **Effective Dart** (oficial) | Dart Team | Gratis online |

### 24.3 Paquetes esenciales por categoría

| Categoría | Paquetes |
|-----------|----------|
| **HTTP/Networking** | `http`, `dio`, `chopper`, `graphql` |
| **Serialization** | `freezed`, `json_serializable`, `built_value`, `protobuf` |
| **State Management** | `flutter_riverpod`, `flutter_bloc`, `provider`, `get_it` (DI) |
| **Navigation** | `go_router`, `auto_route`, `flutter_router` |
| **Database** | `drift` (SQLite), `isar` (NoSQL), `hive`, `objectbox` |
| **Testing** | `test`, `mocktail`, `mockito`, `bloc_test`, `golden_toolkit` |
| **CLI** | `args`, `cli_completion`, `logger`, `ansi_styles` |
| **Async/Streams** | `rxdart`, `stream_transform`, `async` |
| **Functional** | `fpdart`, `dartz`, `result_dart` |
| **Code Gen** | `build_runner`, `freezed`, `json_serializable`, `drift_dev` |
| **Linting/Analysis** | `very_good_analysis`, `dart_code_metrics`, `lints` |
| **Monorepo** | `melos`, `very_good_cli` |
| **Graphics/Game** | `flame`, `bonfire`, `spritewidget` |
| **Backend** | `dart_frog`, `shelf`, `serverpod`, `conduit`, `aqueduct` |

---

## Apéndice A: Referencia rápida Dart 3

### Keywords
```
abstract  as  assert  async  await  break  case  catch  class  const
continue  covariant  default  deferred  do  dynamic  else  enum  export
extends  extension  external  factory  false  final  finally  for  Function
get  hide  if  implements  import  in  interface  is  late  library
mixin  new  null  on  operator  part  rethrow  return  set  show
static  super  switch  sync  this  throw  true  try  typedef  var
void  while  with  yield
```

### Class Modifiers
```
base       interface    final       sealed       mixin       abstract
```

### Patterns (Dart 3)
```
var [a, b, ...rest] = lista;
var {'clave': String v} = mapa;
case int n when n > 0:
case (var x, var y):
case Circulo(radio: var r):
```

### Records
```
(int, String) pos = (1, 'a');
({int id, String nombre}) named = (id: 1, nombre: 'a');
```

### Null-aware operators
```
??   ??=   ?.   ?[]   ?.
```

### Collection literals
```
[for (var x in lista) if (x > 0) x * 2]
{for (var e in entries) e.value: e.key}
```

---

## Apéndice B: Checklist de revisión de código Dart

- [ ] `dart format .` pasa
- [ ] `dart analyze` sin errores/warnings (con `very_good_analysis`)
- [ ] `dart test` pasa (coverage > 80% lógica crítica)
- [ ] `dart_code_metrics` / DCM sin issues críticos
- [ ] Null safety correcto: `?` solo cuando necesario, `late` justificado
- [ ] `const` constructors donde posible
- [ ] `final` por defecto, `var` solo para inference local
- [ ] `sealed` classes para hierarchies cerradas (exhaustividad)
- [ ] `base`/`interface`/`final` modifiers para API design
- [ ] Extension types para zero-cost wrappers
- [ ] Records en lugar de clases wrapper simples
- [ ] Patterns en `switch`/`if` para destructuring
- [ ] `Isolate.run()` para CPU-bound work
- [ ] `Stream`/`Future` correctos (no `Future` para streams)
- [ ] `build_runner` generado (`freezed`, `json_serializable`, `drift`)
- [ ] Dependencias actualizadas (`dart pub outdated`)
- [ ] `pubspec.yaml` con `environment.sdk` correcto
- [ ] Documentación `///` en API pública
- [ ] Ejemplos en doc comments (ejecutables con `dart doc`)

---

*Fin de la Guía Completa de Dart*  
**Versión:** 1.0 (noviembre 2026)  
**Versión objetivo:** Dart 3.5 (Flutter 3.24)  
**Licencia:** Material educativo independiente. Consultar licencias de paquetes y herramientas referenciadas.