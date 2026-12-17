![Logotipo de Go](https://go.dev/blog/go-brand/Go-Logo/SVG/Go-Logo_Blue.svg)

# Guía completa de Go (Golang) para principiantes absolutos

**Versión:** Go 1.22+  
**Fecha:** 2024  
**Nivel:** Cero conocimientos previos  
**Objetivo:** Que puedas escribir programas en Go entendiendo cada concepto, sin asumir nada previo

---

## 🎯 ANTES DE EMPEZAR: ¿Qué es Go?

**Go** (también llamado **Golang**) = Un lenguaje de programación creado por **Google** en 2009. Diseñado para ser **simple, rápido y bueno para trabajar en equipo**.

**¿Por qué Go?**
- **Compilado** = Se traduce a código de máquina (rápido, como C/C++)
- **Tipado estático** = Los tipos se revisan ANTES de ejecutar (evita errores)
- **Garbage Collector** = Limpia memoria automáticamente (no gestionas memoria a mano)
- **Concurrencia nativa** = Hace varias cosas a la vez fácilmente (goroutines)
- **Un solo binario** = Compila a un archivo .exe / ejecutable que corre en cualquier lado

**Filosofía Go:** "Menos es más" → Pocas formas de hacer las cosas, código legible y consistente.

---

## 📦 1. INSTALACIÓN: Poner Go en tu computadora

### ¿Qué instalas?
1. **Go** = El compilador y herramientas
2. **Editor** = VS Code recomendado

### Paso a paso:

**Windows:**
1. Ve a **go.dev/dl/**
2. Descarga `go1.22.x.windows-amd64.msi`
3. Ejecuta el instalador (siguiente, siguiente)
4. Abre **PowerShell** o **CMD** nuevo
5. Escribe: `go version` → Debe salir `go version go1.22.x windows/amd64`

**Mac:**
```bash
# Con Homebrew (recomendado)
brew install go

# Verificar
go version
```

**Linux:**
```bash
# Ubuntu/Debian
sudo apt update && sudo apt install golang-go

# O descargar tar.gz de go.dev/dl/
```

### Editor: **VS Code** (recomendado)
1. `code.visualstudio.com`
2. Extensión: **"Go"** (oficial del equipo de Go, icono de gopher)

---

## 🧠 2. TU PRIMER PROGRAMA: Entender cada símbolo

Crea archivo `hola.go`:

```go
package main

import "fmt"

func main() {
    fmt.Println("¡Hola, mundo!")
}
```

### Qué significa CADA LÍNEA:

| Línea | Qué significa |
|-------|---------------|
| `package main` | **Paquete principal** = Todo programa ejecutable debe estar en paquete `main` |
| `import "fmt"` | **Importa** el paquete `fmt` (format) = para imprimir en pantalla |
| `func main()` | **Función principal** = Punto de entrada, donde empieza el programa |
| `{ }` | **Llaves** = Agrupan código que pertenece a la función |
| `fmt.Println()` | **Función** del paquete `fmt` = "Print Line" = Imprime y salta línea |
| `"¡Hola, mundo!"` | **String** (cadena de texto) = Texto entre comillas dobles |

### Cómo ejecutar:
```bash
# Opción 1: Ejecutar directo (compila y corre)
go run hola.go

# Opción 2: Compilar a ejecutable
go build hola.go
./hola          # Linux/Mac
hola.exe        # Windows
```

---

## 📝 3. VARIABLES: Guardar información

**Variable** = Un nombre que apunta a un valor guardado en memoria.

```go
// Forma corta (dentro de funciones) - Go INFERRE el tipo
nombre := "Ana"        // String (texto)
edad := 25             // int (entero)
altura := 1.65         // float64 (decimal)
esEstudiante := true   // bool (true/false)

// Forma explícita (fuera de funciones o cuando quieres especificar tipo)
var nombre string = "Ana"
var edad int = 25
var altura float64 = 1.65
var esEstudiante bool = true

// Múltiples variables
var (
    nombre   = "Ana"
    edad     = 25
    altura   = 1.65
)
```

### Reglas de nombres:
```go
// ✅ Correctos
nombre := "Ana"
miVariable := "hola"
_privada := "secreto"
variable1 := 1

// ❌ Incorrectos
// 2variable := "no"     // No empieza con número
// mi-variable := "no"   // Sin guiones
// var := "no"           // Palabra reservada

// Convención Go: camelCase (primera minúscula, siguientes mayúsculas)
miVariable := "correcto"
MiVariable := "para exportar (pública)"
```

### Tipos básicos en Go:

| Tipo | Qué guarda | Ejemplo | Tamaño |
|------|------------|---------|--------|
| `string` | Texto | `"Hola"` | Variable |
| `int` | Entero | `25`, `-10` | 32 o 64 bits |
| `int8` | Entero pequeño | `-128 a 127` | 8 bits |
| `int64` | Entero grande | `-9e18 a 9e18` | 64 bits |
| `float64` | Decimal | `1.65`, `3.14` | 64 bits |
| `float32` | Decimal pequeño | `1.5` | 32 bits |
| `bool` | Verdadero/Falso | `true`, `false` | 1 bit |
| `byte` | Byte (uint8) | `'A'` | 8 bits |
| `rune` | Carácter Unicode | `'ñ'`, `'😀'` | 32 bits |

### Valor cero (valor por defecto si no asignas):
```go
var s string   // ""
var i int      // 0
var f float64  // 0.0
var b bool     // false
var p *int     // nil (puntero nulo)
```

---

## 🧮 5. OPERADORES

### Aritméticos:
```go
a := 10
b := 3

fmt.Println(a + b)   // 13  (suma)
fmt.Println(a - b)   // 7   (resta)
fmt.Println(a * b)   // 30  (multiplicación)
fmt.Println(a / b)   // 3   (división ENTERA - trunca decimal)
fmt.Println(a % b)   // 1   (módulo = resto)
```

> **OJO:** En Go, `10 / 3 = 3` (entero). Para decimales usa `float64`: `10.0 / 3.0 = 3.333...`

### Comparación (devuelven `true`/`false`):
```go
a := 10
b := 3

fmt.Println(a == b)   // false (igual)
fmt.Println(a != b)   // true  (distinto)
fmt.Println(a > b)    // true
fmt.Println(a < b)    // false
fmt.Println(a >= b)   // true
fmt.Println(a <= b)   // false
```

### Lógicos:
```go
edad := 20
tieneLicencia := true

fmt.Println(edad >= 18 && tieneLicencia)  // true  (Y lógico: AND)
fmt.Println(edad >= 18 || tieneLicencia)  // true  (O lógico: OR)
fmt.Println(!true)                         // false (NO lógico: NOT)
```

---

## 🔀 6. CONTROL DE FLUJO

### IF / ELSE:
```go
edad := 20

if edad >= 18 {
    fmt.Println("Mayor de edad")
} else {
    fmt.Println("Menor de edad")
}

// Con inicializador corto (solo vive en el if)
if edad := 20; edad >= 18 {
    fmt.Println("Mayor")
} else {
    fmt.Println("Menor")
}
```

> **Regla de llaves en Go:** La llave de apertura `{` **DEBE** ir en la misma línea del `if`. NO pongas salto de línea antes.

### Switch:
```go
dia := 3

switch dia {
case 1:
    fmt.Println("Lunes")
case 2:
    fmt.Println("Martes")
case 3:
    fmt.Println("Miércoles")
default:
    fmt.Println("Día inválido")
}

// Switch sin variable (como if/else)
switch {
case edad >= 18:
    fmt.Println("Adulto")
case edad >= 13:
    fmt.Println("Adolescente")
default:
    fmt.Println("Niño")
}
```

> **En Go, `break` es automático** en cada `case`. No necesitas escribir `break`.

---

## 🔁 6. BUCLES

### FOR (el único bucle en Go):
```go
// Forma clásica (como C)
for i := 0; i < 5; i++ {
    fmt.Println(i)  // 0,1,2,3,4
}

// Como while
n := 0
for n < 5 {
    fmt.Println(n)
    n++
}

// Infinito
for {
    fmt.Println("Para siempre")
    // break para salir
}

// Range (recorrer arrays, slices, maps, strings)
frutas := []string{"manzana", "banana", "naranja"}

for i, fruta := range frutas {
    fmt.Println(i, fruta)  // índice, valor
}

// Solo valores (ignora índice con _)
for _, fruta := range frutas {
    fmt.Println(fruta)
}
```

### Control de bucles:
```go
for i := 0; i < 10; i++ {
    if i == 3 {
        continue  // Salta el 3, pasa al siguiente
    }
    if i == 7 {
        break     // Sale del bucle completamente
    }
    fmt.Println(i)
}
// Imprime: 0,1,2,4,5,6
```

---

## 📦 7. ESTRUCTURAS DE DATOS

### ARRAY (Tamaño FIJO, no cambia):
```go
// Declarar
var frutas [3]string
frutas[0] = "manzana"
frutas[1] = "banana"
frutas[2] = "naranja"

// Literal
frutas := [3]string{"manzana", "banana", "naranja"}

// Acceder
fmt.Println(frutas[0])    // "manzana"
fmt.Println(len(frutas))  // 3

// ❌ NO se puede: frutas = append(frutas, "uva")  // ERROR: tamaño fijo
```

### SLICE (Array DINÁMICO - lo que usarás 99% del tiempo):
```go
// Crear
frutas := []string{"manzana", "banana"}

// Agregar (append devuelve NUEVO slice)
frutas = append(frutas, "naranja")
frutas = append(frutas, "uva", "pera")

// Acceder
fmt.Println(frutas[0])      // "manzana"
fmt.Println(len(frutas))    // 3
fmt.Println(cap(frutas))    // capacidad interna

// Slice de slice (sub-slice)
sub := frutas[1:3]  // desde índice 1 hasta antes de 3

// Iterar
for i, fruta := range frutas {
    fmt.Println(i, fruta)
}
```

### MAP (Diccionario: clave → valor):
```go
// Crear
edades := make(map[string]int)
edades["Ana"] = 25
edades["Bob"] = 30

// Literal
edades := map[string]int{
    "Ana": 25,
    "Bob": 30,
}

// Acceder
fmt.Println(edades["Ana"])      // 25
fmt.Println(edades["Carlos"])   // 0 (valor cero si no existe)

// Comprobar existencia (forma segura)
edad, existe := edades["Carlos"]
if existe {
    fmt.Println(edad)
} else {
    fmt.Println("No existe")
}

// Borrar
delete(edades, "Bob")

// Iterar
for nombre, edad := range edades {
    fmt.Println(nombre, edad)
}
```

### STRUCT (Estructura: agrupar datos relacionados):
```go
// Definir tipo
type Persona struct {
    Nombre  string
    Edad    int
    Email   string
    Activo  bool
}

// Crear instancias
p1 := Persona{Nombre: "Ana", Edad: 25, Email: "ana@mail.com", Activo: true}
p2 := Persona{"Bob", 30, "bob@mail.com", true}  // Orden exacto

// Acceder
fmt.Println(p1.Nombre)  // "Ana"
p1.Edad = 26

// Puntero a struct (común para evitar copiar)
p3 := &Persona{Nombre: "Carlos", Edad: 30}
fmt.Println(p3.Nombre)  // Go desreferencia automáticamente
```

---

## 🔧 8. FUNCIONES

### Básica:
```go
func sumar(a int, b int) int {
    return a + b
}

resultado := sumar(5, 3)  // 8
```

### Múltiples parámetros mismo tipo:
```go
func sumar(a, b int) int {
    return a + b
}
```

### Múltiples retornos (¡Muy Go!):
```go
func dividir(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("no se divide por cero")
    }
    return a / b, nil  // nil = sin error
}

// Uso
resultado, err := dividir(10, 2)
if err != nil {
    fmt.Println("Error:", err)
} else {
    fmt.Println(resultado)  // 5
}
```

### Parámetros variádicos (número variable):
```go
func sumarTodos(nums ...int) int {
    suma := 0
    for _, n := range nums {
        suma += n
    }
    return suma
}

fmt.Println(sumar(1, 2, 3))        // 6
fmt.Println(sumar(1, 2, 3, 4, 5))  // 15
```

### Función como valor (closures):
```go
func crearContador() func() int {
    contador := 0
    return func() int {
        contador++
        return contador
    }
}

contador := crearContador()
fmt.Println(contador())  // 1
fmt.Println(contador())  // 2
fmt.Println(contador())  // 3
```

---

## 🔄 8. PUNTEROS (Referencias a memoria)

**Puntero** = Una variable que guarda la **dirección de memoria** de otra variable.

```go
a := 10
var p *int = &a   // &a = "dirección de a", p apunta a a

fmt.Println(a)    // 10
fmt.Println(p)    // 0xc0000120a8 (dirección)
fmt.Println(*p)   // 10  (*p = "valor en la dirección p")

*p = 20           // Cambia el valor EN la dirección
fmt.Println(a)    // 20  (a cambió!)
```

### Cuándo usar punteros:
1. **Funciones que modifican** el valor original
2. **Structs grandes** (evitar copiar)
3. **Interfaces** y polimorfismo

```go
func cumpleanos(p *Persona) {
    p.Edad++  // Modifica el original
}

p := Persona{Edad: 25}
cumpleanos(&p)  // Pasa dirección
fmt.Println(p.Edad)  // 26
```

---

## 📁 9. ARCHIVOS Y JSON

### Leer/Escribir archivos:
```go
import (
    "os"
    "fmt"
)

// Escribir
os.WriteFile("archivo.txt", []byte("Hola\n"), 0644)

// Leer todo
contenido, _ := os.ReadFile("archivo.txt")
fmt.Println(string(contenido))

// Leer línea a línea
file, _ := os.Open("archivo.txt")
scanner := bufio.NewScanner(file)
for scanner.Scan() {
    fmt.Println(scanner.Text())
}
```

### JSON (Marshal/Unmarshal):
```go
type Persona struct {
    Nombre string `json:"nombre"`  // Tag: nombre en JSON
    Edad   int    `json:"edad"`
}

p := Persona{Nombre: "Ana", Edad: 25}

// Struct → JSON (Marshal)
jsonBytes, _ := json.Marshal(p)
fmt.Println(string(jsonBytes))  // {"nombre":"Ana","edad":25}

// JSON → Struct (Unmarshal)
jsonStr := `{"nombre":"Bob","edad":30}`
var p2 Persona
json.Unmarshal([]byte(jsonStr), &p2)
fmt.Println(p2.Nombre)  // "Bob"
```

> **Tags** (`` `json:"nombre"` ``) = Dicen cómo se llama el campo en JSON. **Mayúscula en Go = Público (exportable), minúscula = Privado**.

---

## ⚠️ 10. ERRORES: La filosofía Go

**Go NO tiene excepciones (try/catch).** Los errores son **valores** que se retornan.

```go
// Patrón estándar: (resultado, error)
func abrirArchivo(nombre string) (*os.File, error) {
    file, err := os.Open(nombre)
    if err != nil {
        return nil, err  // Retorna error
    }
    return file, nil
}

// Uso
file, err := abrirArchivo("datos.txt")
if err != nil {
    fmt.Println("Error:", err)
    return
}
defer file.Close()  // Se cierra al final de la función
```

### Defer (se ejecuta al final de la función):
```go
func ejemplo() {
    fmt.Println("Inicio")
    defer fmt.Println("1 - Se ejecuta al final")
    defer fmt.Println("2 - Se ejecuta antes que 1")
    fmt.Println("Medio")
}
// Salida: Inicio, Medio, 2, 1
```

### Errores personalizados:
```go
import "errors"

var ErrDivCero = errors.New("división por cero")

func dividir(a, b float64) (float64, error) {
    if b == 0 {
        return 0, ErrDivCero
    }
    return a / b, nil
}

// Verificar error específico
_, err := dividir(10, 0)
if errors.Is(err, ErrDivCero) {
    fmt.Println("Intentaste dividir por cero")
}
```

---

## 📦 10. PAQUETES Y MÓDULOS

### Crear módulo:
```bash
mkdir miproyecto
cd miproyecto
go mod init github.com/usuario/miproyecto
```

Esto crea `go.mod`:
```go
module github.com/usuario/miproyecto

go 1.22
```

### Estructura típica:
```
miproyecto/
├── go.mod
├── go.sum
├── main.go           // Paquete main (ejecutable)
├── internal/         // Código privado (solo tu proyecto)
│   └── usuario/
│       ├── usuario.go
│       └── usuario_test.go
├── pkg/              // Código público (reutilizable)
│   └── utils/
└── cmd/              // Ejecutables
    └── miapp/
        └── main.go
```

### Importar:
```go
import (
    "fmt"           // Estándar
    "os"            // Estándar
    
    "github.com/usuario/miproyecto/internal/usuario"  // Tu código
    "github.com/gin-gonic/gin"                       // Externo
)
```

### Instalar dependencias externas:
```bash
go get github.com/gin-gonic/gin
go get github.com/lib/pq
go mod tidy  # Limpia y descarga
```

---

## 🧪 11. TESTING (Incluido en Go)

```go
// matematicas.go
package matematicas

func Sumar(a, b int) int {
    return a + b
}
```

```go
// matematicas_test.go
package matematicas

import "testing"

func TestSumar(t *testing.T) {
    // Casos de prueba
    casos := []struct {
        a, b, esperado int
    }{
        {2, 3, 5},
        {-1, 1, 0},
        {0, 0, 0},
    }

    for _, c := range casos {
        resultado := Sumar(c.a, c.b)
        if resultado != c.esperado {
            t.Errorf("Sumar(%d, %d) = %d; esperado %d", c.a, c.b, resultado, c.esperado)
        }
    }
}
```

### Ejecutar tests:
```bash
go test -v              # Verbose
go test -cover          # Cobertura
go test -bench=.        # Benchmarks
go test -race           # Detecta race conditions
```

---

## 🌐 12. SERVIDOR WEB BÁSICO

### Solo estándar (sin frameworks):
```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "¡Hola, mundo!")
    })

    http.HandleFunc("/api/usuarios", func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")
        fmt.Fprintln(w, `{"usuarios": ["Ana", "Bob"]}`)
    })

    fmt.Println("Servidor en http://localhost:8080")
    http.ListenAndServe(":8080", nil)
}
```

### Con Gin (framework popular):
```bash
go get github.com/gin-gonic/gin
```

```go
package main

import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()

    r.GET("/", func(c *gin.Context) {
        c.JSON(200, gin.H{"mensaje": "¡Hola!"})
    })

    r.GET("/usuarios/:id", func(c *gin.Context) {
        id := c.Param("id")
        c.JSON(200, gin.H{"id": id, "nombre": "Usuario " + id})
    })

    r.POST("/usuarios", func(c *gin.Context) {
        var u struct { Nombre string `json:"nombre"` }
        if c.BindJSON(&u) == nil {
            c.JSON(201, gin.H{"mensaje": "Creado", "usuario": u})
        }
    })

    r.Run(":8080")
}
```

---

## 🧰 13. HERRAMIENTAS ESENCIALES

```bash
# Formatear código (oficial, obligatorio en Go)
go fmt ./...

# Verificar errores estáticos
go vet ./...

# Descargar dependencias
go mod tidy

# Compilar para producción (binario optimizado)
go build -ldflags="-s -w" -o miapp .

# Cross-compile (compilar para otro SO/arquitectura)
GOOS=linux GOARCH=amd64 go build -o miapp-linux .
GOOS=windows GOARCH=amd64 go build -o miapp.exe .

# Documentación
go doc fmt.Println
go doc -all package
godoc -http=:6060  # Servidor web de docs local
```

---

## 🎯 PROYECTO PRÁCTICO: CLI Todo List

```go
// main.go
package main

import (
    "bufio"
    "encoding/json"
    "fmt"
    "os"
    "strings"
)

type Tarea struct {
    Texto      string `json:"texto"`
    Completada bool   `json:"completada"`
}

func main() {
    // Cargar tareas
    tareas := cargarTareas()

    scanner := bufio.NewScanner(os.Stdin)

    for {
        fmt.Print("\n> ")
        if !scanner.Scan() {
            break
        }
        linea := strings.TrimSpace(scanner.Text())
        partes := strings.Fields(linea)

        if len(partes) == 0 {
            continue
        }

        comando := partes[0]

        switch comando {
        case "agregar", "a":
            if len(partes) < 2 {
                fmt.Println("Uso: agregar <texto>")
                continue
            }
            texto := strings.Join(partes[1:], " ")
            tareas = append(tareas, Tarea{Texto: texto})
            fmt.Println("Agregada:", texto)

        case "listar", "l":
            if len(tareas) == 0 {
                fmt.Println("Sin tareas")
            }
            for i, t := range tareas {
                estado := " "
                if t.Completada {
                    estado = "x"
                }
                fmt.Printf("%d. [%s] %s\n", i+1, estado, t.Texto)
            }

        case "completar", "c":
            if len(partes) < 2 {
                fmt.Println("Uso: completar <número>")
                continue
            }
            idx := parseInt(partes[1]) - 1
            if idx >= 0 && idx < len(tareas) {
                tareas[idx].Completada = true
                fmt.Println("Completada:", tareas[idx].Texto)
            }

        case "borrar", "b":
            if len(partes) < 2 {
                fmt.Println("Uso: borrar <número>")
                continue
            }
            idx := parseInt(partes[1]) - 1
            if idx >= 0 && idx < len(tareas) {
                fmt.Println("Borrada:", tareas[idx].Texto)
                tareas = append(tareas[:idx], tareas[idx+1:]...)
            }

        case "salir", "s", "q":
            guardar(tareas)
            fmt.Println("¡Hasta luego!")
            return

        default:
            fmt.Println("Comandos: agregar, listar, completar, borrar, salir")
        }
    }
}

func cargarTareas() []Tarea {
    data, err := os.ReadFile("tareas.json")
    if err != nil {
        return nil
    }
    var tareas []Tarea
    json.Unmarshal(data, &tareas)
    return tareas
}

func guardar(tareas []Tarea) {
    data, _ := json.MarshalIndent(tareas, "", "  ")
    os.WriteFile("tareas.json", data, 0644)
}

func parseInt(s string) int {
    var n int
    fmt.Sscanf(s, "%d", &n)
    return n
}
```

### Qué aprendiste en este proyecto:
| Concepto | Uso en el código |
|----------|------------------|
| `bufio.Scanner` | Leer entrada línea por línea |
| `strings.Fields` | Separar palabras |
| `json.Marshal/Unmarshal` | Guardar/cargar JSON |
| `os.ReadFile/WriteFile` | Archivos |
| `append/slice` | Manipular slices |
| `switch` | Menú de comandos |

---

## 🗺️ RUTA DE APRENDIZAJE GO

### Semana 1-2: Fundamentos
- ✅ Variables, tipos, operadores
- ✅ Control de flujo (if, for, switch)
- ✅ Funciones, múltiples retornos, errores
- ✅ Structs, slices, maps

### Semana 3-4: Práctica
- ✅ Punteros, métodos, interfaces
- ✅ Archivos, JSON, testing
- ✅ Módulos, paquetes, imports
- ✅ Goroutines, channels (concurrencia)

### Mes 2: Web y Bases de datos
- **HTTP server** (stdlib + Gin)
- **Bases de datos**: `database/sql` + `pgx` (PostgreSQL) / `gorm`
- **Middleware**, routing, validación

### Mes 3: Producción
- **Docker**, Docker Compose
- **Testing** avanzado, mocks
- **Observabilidad**: logs, métricas, tracing
- **CI/CD**: GitHub Actions
- **Deploy**: Kubernetes, Cloud Run, VPS

---

## 📚 RECURSOS OFICIALES GRATUITOS

| Recurso | Qué ofrece |
|---------|------------|
| **A Tour of Go** (tour.golang.org) | Tutorial interactivo oficial |
| **Effective Go** | Guía de estilo y mejores prácticas |
| **Go by Example** (gobyexample.com) | Ejemplos cortos por tema |
| **Go Blog** (go.dev/blog) | Artículos del equipo de Go |
| **Go.dev/doc** | Documentación completa |
| **Go Forum / Discord / Reddit** | Comunidad para preguntas |

---

## 📋 RESUMEN: LO MÍNIMO INDISPENSABLE EN GO

| Concepto | Sintaxis clave |
|----------|----------------|
| Variable | `x := 1`, `var x int = 1` |
| Constante | `const PI = 3.14` |
| Función | `func sumar(a, b int) int { return a+b }` |
| Error | `return nil, err` / `if err != nil { }` |
| Struct | `type P struct { Nombre string }` |
| Slice | `s := []int{1,2,3}; s = append(s, 4)` |
| Map | `m := make(map[string]int); m["a"] = 1` |
| Bucle | `for i := 0; i < n; i++ { }` / `for k, v := range m { }` |
| If | `if x > 0 { } else { }` |
| Puntero | `p := &x; *p = 20` |
| JSON | `json.Marshal/Unmarshal` |
| Archivo | `os.ReadFile/WriteFile` |
| Test | `func TestX(t *testing.T) { }` |
| HTTP | `http.HandleFunc("/", fn)` |

---

## 🎯 TU PRIMER PASO HOY

1. **Instala Go** y **VS Code + extensión Go**
2. **Crea `hola.go`**, ejecútalo con `go run hola.go`
3. **Cambia el texto**, vuelve a ejecutar
3. **Crea `calculadora.go`** con funciones `sumar`, `restar`, `main` que pida números
3. **Mañana**: Haz el **Todo List CLI** de arriba

> **Go se aprende escribiendo Go**. El compilador es tu mejor profesor: si compila, probablemente esté bien. Si no compila, el error te dice exactamente qué arreglar.

---

*Fin de la guía principiante de Go (Golang)*  
**Versión:** 1.0 (2024)  
**Para:** Personas con **cero** conocimiento previo de programación  
**Filosofía:** Go es explícito y verboso a propósito: lo que ves es lo que hay. No hay magia oculta.