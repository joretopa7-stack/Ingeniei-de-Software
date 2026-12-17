![Logotipo de JavaScript](https://upload.wikimedia.org/wikipedia/commons/6/6a/JavaScript-logo.png)

# Guía completa de JavaScript para principiantes absolutos

**Versión:** ECMAScript 2024 (ES15)  
**Fecha:** 2024  
**Nivel:** Cero conocimientos previos  
**Objetivo:** Que puedas escribir código que funcione en navegadores y servidores, entendiendo cada línea

---

## 🎯 ANTES DE EMPEZAR: ¿Qué es JavaScript?

**JavaScript** = El lenguaje de programación que **todos los navegadores entienden** (Chrome, Firefox, Safari, Edge). Es el único lenguaje que corre nativamente en el navegador.

**Para qué sirve:**
- **Frontend** = Lo que ves en la web (botones, animaciones, formularios, juegos)
- **Backend** = Servidores (con Node.js), APIs, bases de datos
- **Móvil** = Apps con React Native, Ionic
- **Desktop** = Apps de escritorio con Electron

**No confundir con Java** = Son **completamente distintos**. JavaScript se llamaba originalmente "LiveScript", le pusieron "Java" por marketing en 1995.

---

## 📦 1. CÓMO EJECUTAR JAVASCRIPT: Sin instalar nada

### Opción A: En el navegador (¡Ya lo tienes!)
1. Abre **Chrome** (o Firefox, Edge, Safari)
2. Presiona **F12** → se abre **Herramientas de desarrollador**
3. Click en la pestaña **Console** (Consola)
4. Escribe: `console.log("¡Hola!");`
5. Presiona **Enter** → Verás: `¡Hola!`

### Opción B: Node.js (para archivos .js en tu computadora)
1. Descarga de **nodejs.org** (versión LTS)
2. Instala (siguiente, siguiente, siguiente)
3. Terminal: `node --version` → `v20.x.x`
4. Crea `hola.js`: `console.log("¡Hola desde archivo!");`
4. Terminal: `node hola.js`

### Editor: **VS Code** (recomendado)
1. `code.visualstudio.com`
2. Extensiones recomendadas: **JavaScript (ES6) code snippets**, **Live Server** (para ver web en vivo)

---

## 🧠 2. TU PRIMER CÓDIGO: Entender cada símbolo

Crea `hola.js`:

```javascript
console.log("¡Hola, mundo!");
```

### Qué significa cada parte:

| Símbolo | Nombre | Qué hace |
|---------|--------|----------|
| `console` | **Objeto** | Representa la consola del navegador/terminal |
| `.` | **Punto** | Accede a algo DENTRO de un objeto |
| `log` | **Método/Función** | "Escribe en la consola" |
| `(` `)` | **Paréntesis** | Ejecutan la función / encierran argumentos |
| `" "` | **Comillas** | Delimitan **texto** (String) |
| `;` | **Punto y coma** | Termina la instrucción (opcional en JS, pero recomendado) |

> **`console.log()`** = "Escribe esto en la consola" → Tu herramienta #1 para ver qué pasa.

---

## 📝 3. VARIABLES: Guardar información

**Variable** = Una caja con nombre donde guardas un valor para usarlo después.

```javascript
// Forma moderna (recomendada desde 2015)
let nombre = "Ana";        // Texto (String)
const edad = 25;           // Número (Number) - const = no cambia
var antiguo = "evita esto"; // Forma antigua (evita var)

// Usar variables
console.log(nombre);   // "Ana"
console.log(edad);     // 25
```

### Diferencia: `let` vs `const` vs `var`

| Palabra | ¿Cambia? | Uso recomendado |
|---------|----------|-----------------|
| `let` | ✅ Sí | Variables que cambian |
| `const` | ❌ No | Valores fijos (por defecto usa esto) |
| `var` | ✅ Sí | **Evita** - forma antigua con problemas |

### Reglas de nombres:
```javascript
// ✅ Correctos
let nombre = "Ana";
let miVariable = "hola";
let _privada = "secreto";
let variable1 = 1;
let $especial = "ok";

// ❌ Incorrectos
let 2variable = "no";      // No empieza con número
let mi-variable = "no";    // Sin guiones medios
let class = "no";          // Palabra reservada
```

---

## 📊 4. TIPOS DE DATOS PRIMITIVOS

| Tipo | Nombre | Ejemplo | Para qué |
|------|--------|---------|----------|
| **String** | Texto | `"Hola"`, `'Python'`, `` `Hola ${nombre}` `` | Texto |
| **Number** | Número | `25`, `1.65`, `-3`, `0.1` | Números (enteros y decimales) |
| **Boolean** | Lógico | `true`, `false` | Verdadero/Falso |
| **Null** | Nulo | `null` | "Vacío intencional" |
| **Undefined** | Indefinido | `undefined` | "No tiene valor aún" |

### Cómo saber el tipo:
```javascript
console.log(typeof "Hola");     // "string"
console.log(typeof 25);         // "number"
console.log(typeof true);       // "boolean"
console.log(typeof null);       // "object" (bug histórico)
console.log(typeof undefined);  // "undefined"
```

### Conversión entre tipos:
```javascript
// A String (texto)
String(123)        // "123"
String(true)       // "true"
(123).toString()   // "123"

// A Number
Number("123")      // 123
Number("12.5")     // 12.5
Number("hola")     // NaN (Not a Number)
parseInt("12.5")   // 12 (entero)
parseFloat("12.5") // 12.5 (decimal)

// A Boolean
Boolean(1)         // true
Boolean(0)         // false
Boolean("hola")    // true
Boolean("")        // false
Boolean(null)      // false
```

---

## 🧮 4. OPERADORES: Cálculos y comparaciones

### Aritméticos:
```javascript
let a = 10, b = 3;

console.log(a + b);   // 13  (suma)
console.log(a - b);   // 7   (resta)
console.log(a * b);   // 30  (multiplicación)
console.log(a / b);   // 3.333... (división)
console.log(a % b);   // 1   (módulo = resto)
console.log(a ** b);  // 1000 (potencia: 10^3)
console.log(++a);     // 11  (incrementar antes)
console.log(a++);     // 11  (incrementar después)
```

### Comparación (devuelven true/false):
```javascript
let a = 10, b = "10";

console.log(a == b);   // true  (igualdad LAXA - convierte tipos)
console.log(a === b);  // false (igualdad ESTRICTA - mismo valor Y tipo)
console.log(a != b);   // false (distinto laxo)
console.log(a !== b);  // true  (distinto estricto)
console.log(a > 5);    // true
console.log(a <= 10);  // true
```

> **Regla de oro:** **Siempre usa `===` y `!==`**. Evitan sorpresas.

### Lógicos:
```javascript
let tieneLicencia = true;
let edad = 20;

console.log(edad >= 18 && tieneLicencia);  // true  (Y lógico)
console.log(edad >= 18 || tieneLicencia);  // true  (O lógico)
console.log(!true);                        // false (NO lógico)
```

---

## 🔀 5. CONTROL DE FLUJO: Decisiones

### IF / ELSE IF / ELSE:
```javascript
let edad = 20;

if (edad >= 18) {
    console.log("Mayor de edad");
} else if (edad >= 13) {
    console.log("Adolescente");
} else {
    console.log("Niño");
}
```

> **Llaves `{ }`** = Agrupan código que va junto. **Indentación** = Espacios para leer mejor (no obligatorio pero SÍ necesario).

### Operador ternario (if corto):
```javascript
let edad = 20;
let mensaje = edad >= 18 ? "Mayor" : "Menor";
console.log(mensaje);  // "Mayor"

// Sintaxis: condicion ? siVerdadero : siFalso
```

### Switch (muchas opciones):
```javascript
let dia = 3;

switch (dia) {
    case 1: console.log("Lunes"); break;
    case 2: console.log("Martes"); break;
    case 3: console.log("Miércoles"); break;
    default: console.log("Día inválido");
}
// break = salir del switch (sin él, sigue ejecutando los siguientes)
```

---

## 🔁 5. BUCLES: Repetir

### FOR (cuenta):
```javascript
// 0 a 4
for (let i = 0; i < 5; i++) {
    console.log(i);  // 0, 1, 2, 3, 4
}

// Partes: inicio; condición; paso
// let i = 0     → empieza en 0
// i < 5         → mientras sea menor a 5
// i++           → suma 1 cada vuelta
```

### FOR...OF (recorre arrays):
```javascript
let frutas = ["manzana", "banana", "naranja"];

for (let fruta of frutas) {
    console.log(fruta);
}
```

### FOR...IN (recorre objetos):
```javascript
let persona = { nombre: "Ana", edad: 25 };

for (let clave in persona) {
    console.log(clave + ": " + persona[clave]);
}
```

### WHILE (mientras):
```javascript
let i = 0;
while (i < 5) {
    console.log(i);
    i++;  // ¡Importante! Sino bucle infinito
}
```

### DO...WHILE (al menos una vez):
```javascript
let i = 0;
do {
    console.log(i);
    i++;
} while (i < 5);
```

### Control de bucles:
```javascript
for (let i = 0; i < 10; i++) {
    if (i === 3) continue;  // Salta el 3
    if (i === 7) break;     // Para en 7
    console.log(i);
}
// Imprime: 0, 1, 2, 4, 5, 6
```

---

## 📦 6. ESTRUCTURAS DE DATOS

### ARRAY (Lista ordenada):
```javascript
let frutas = ["manzana", "banana", "naranja"];

// Acceder (empieza en 0)
console.log(frutas[0]);    // "manzana"
console.log(frutas[1]);    // "banana"
console.log(frutas.length); // 3

// Métodos útiles
frutas.push("uva");        // Agrega al final
frutas.pop();              // Quita el último
frutas.unshift("kiwi");    // Agrega al inicio
frutas.shift();            // Quita el primero
frutas.splice(1, 1);       // Quita 1 elemento en índice 1
frutas.includes("manzana"); // true/false
frutas.indexOf("banana");  // índice o -1
```

### OBJETO (Clave-Valor):
```javascript
let persona = {
    nombre: "Ana",
    edad: 25,
    ciudad: "Madrid",
    hobbies: ["leer", "correr"]
};

// Acceder
console.log(persona.nombre);      // "Ana"
console.log(persona["edad"]);     // 25 (notación corchetes)
console.log(persona.pais || "Sin país"); // Valor por defecto

// Modificar
persona.edad = 26;
persona.pais = "España";  // Agrega nueva propiedad

// Métodos
Object.keys(persona);     // ["nombre", "edad", "ciudad", "hobbies"]
Object.values(persona);   // ["Ana", 25, "Madrid", [...]]
Object.entries(persona);  // [["nombre", "Ana"], ["edad", 25], ...]
```

---

## 🔧 7. FUNCIONES: Código reutilizable

### Declaración:
```javascript
function saludar(nombre) {
    return "¡Hola, " + nombre + "!";
}

let mensaje = saludar("Ana");
console.log(mensaje);  // "¡Hola, Ana!"
```

### Arrow Function (moderno, corto):
```javascript
const saludar = (nombre) => {
    return "¡Hola, " + nombre + "!";
};

// Si es una línea, return implícito
const saludar = nombre => "¡Hola, " + nombre + "!";
```

### Parámetros por defecto:
```javascript
function saludar(nombre, saludo = "Hola") {
    return saludo + ", " + nombre + "!";
}

saludar("Ana");           // "Hola, Ana!"
saludar("Ana", "Buenos días"); // "Buenos días, Ana!"
```

### Función flecha implícita:
```javascript
const sumar = (a, b) => a + b;
const doble = x => x * 2;
```

---

## 📦 7. ARRAYS Y OBJETOS: Métodos modernos

### Array - Métodos funcionales (NO cambian el original):
```javascript
let numeros = [1, 2, 3, 4, 5];

// MAP - Transformar cada elemento
let dobles = numeros.map(x => x * 2);        // [2, 4, 6, 8, 10]

// FILTER - Filtrar
let pares = numeros.filter(x => x % 2 === 0); // [2, 4]

// FIND - Encontrar uno
let encontrado = numeros.find(x => x > 3);    // 4

// REDUCE - Acumular
let suma = numeros.reduce((acc, x) => acc + x, 0); // 15

// FOR EACH - Solo ejecutar (no devuelve nada)
numeros.forEach(x => console.log(x * 2));
```

### Desestructuración (sacar valores fácil):
```javascript
// Arrays
let [primero, segundo, ...resto] = [1, 2, 3, 4, 5];
// primero=1, segundo=2, resto=[3,4,5]

// Objetos
let { nombre, edad, ...resto } = { nombre: "Ana", edad: 25, ciudad: "Madrid" };
// nombre="Ana", edad=25, resto={ciudad: "Madrid"}
```

---

## 📁 8. MANEJO DE ERRORES

```javascript
try {
    // Código que puede fallar
    let resultado = 10 / 0;
    console.log(resultado); // Infinity
} catch (error) {
    console.log("Error atrapado:", error.message);
} finally {
    console.log("Esto siempre se ejecuta");
}

// Errores personalizados
function dividir(a, b) {
    if (b === 0) {
        throw new Error("No se puede dividir por cero");
    }
    return a / b;
}

try {
    console.log(dividir(10, 0));
} catch (e) {
    console.log("Error:", e.message); // "No se puede dividir por cero"
}
```

---

## 🌐 8. JAVASCRIPT EN EL NAVEGADOR (DOM)

El **DOM** (Document Object Model) = La página web convertida en objetos que JS puede tocar.

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Mi página</title>
</head>
<body>
    <h1 id="titulo">Hola</h1>
    <button id="btn">Click me</button>
    <script src="app.js"></script>
</body>
</html>
```

```javascript
// app.js - Seleccionar elementos
let titulo = document.getElementById("titulo");
let boton = document.querySelector("#btn");  // CSS selector

// Cambiar contenido
titulo.textContent = "¡Nuevo título!";
titulo.style.color = "blue";

// Eventos
boton.addEventListener("click", function() {
    alert("¡Click!");
});

// Arrow function en evento
boton.addEventListener("click", () => {
    document.body.style.backgroundColor = "lightblue";
});
```

### Seleccionar elementos:
```javascript
document.getElementById("id")           // Un elemento por ID
document.querySelector(".clase")        // Primero con esa clase
document.querySelectorAll(".clase")     // Todos con esa clase (NodeList)
document.getElementsByTagName("div")    // Todos los <div>
```

### Modificar:
```javascript
elemento.textContent = "Texto";      // Texto seguro
elemento.innerHTML = "<b>HTML</b>";  // HTML (¡cuidado con XSS!)
elemento.style.color = "red";        // CSS inline
elemento.classList.add("activo");    // Agregar clase CSS
elemento.classList.remove("activo"); // Quitar clase
elemento.classList.toggle("activo"); // Poner/quitar
```

---

## 🌐 9. FETCH: Pedir datos a internet (APIs)

```javascript
// GET - Obtener datos
fetch("https://api.github.com/users/octocat")
    .then(respuesta => respuesta.json())  // Convertir a objeto
    .then(datos => {
        console.log(datos.name);  // "The Octocat"
    })
    .catch(error => console.error("Error:", error));

// Async/Await (más legible)
async function obtenerUsuario() {
    try {
        const respuesta = await fetch("https://api.github.com/users/octocat");
        const datos = await respuesta.json();
        console.log(datos.name);
    } catch (error) {
        console.error("Error:", error);
    }
}

obtenerUsuario();
```

### Qué significa cada parte:
| Parte | Qué hace |
|-------|----------|
| `fetch(url)` | Pide datos a una URL |
| `.then()` | "Cuando termine, haz esto" |
| `respuesta.json()` | Convierte respuesta a objeto JS |
| `await` | "Espera aquí hasta que termine" |
| `async` | "Esta función usa await" |
| `try/catch` | "Si falla, haz esto" |

---

## 📦 9. MÓDULOS: Organizar código en archivos

### Exportar (archivo: `matematicas.js`):
```javascript
export function sumar(a, b) {
    return a + b;
}

export const PI = 3.14159;

export default function saludar(nombre) {
    return "Hola " + nombre;
}
```

### Importar (archivo: `main.js`):
```javascript
import saludar, { sumar, PI } from "./matematicas.js";

console.log(saludar("Ana"));
console.log(sumar(2, 3));
console.log(PI);
```

### En HTML:
```html
<script type="module" src="main.js"></script>
```

> **`type="module"`** = Le dice al navegador que use módulos ES6.

---

## 🛠 10. HERRAMIENTAS DE DESARROLLO

### Consola del navegador (F12):
```javascript
console.log("Normal");
console.warn("Advertencia");
console.error("Error");
console.table([{a:1}, {a:2}]);  // Tabla bonita
console.time("timer"); 
// código...
console.timeEnd("timer");  // Tiempo transcurrido
```

### Debugger (pausar código):
```javascript
function sumar(a, b) {
    debugger;  // Pausa aquí en el navegador
    return a + b;
}
```
> En VS Code: F5 para debug, F9 para breakpoint, F10 paso a paso.

### Formatear código (Prettier):
```bash
npm install -g prettier
prettier --write archivo.js
```

### Linter (buscar errores):
```bash
npm install -g eslint
eslint archivo.js
```

---

## 🧪 11. TESTING BÁSICO

```javascript
// test.js
function sumar(a, b) { return a + b; }

// Assert simple
function test(nombre, fn) {
    try {
        fn();
        console.log("✅ " + nombre);
    } catch (e) {
        console.error("❌ " + nombre + ": " + e.message);
    }
}

test("sumar 2 + 3 = 5", () => {
    if (sumar(2, 3) !== 5) throw new Error("Falló");
});

test("sumar negativos", () => {
    if (sumar(-2, -3) !== -5) throw new Error("Falló");
});
```

### Jest (profesional):
```bash
npm install --save-dev jest
```

```javascript
// sum.test.js
const sumar = require("./sumar");

test("suma 2 + 3 = 5", () => {
    expect(sumar(2, 3)).toBe(5);
});
```

```bash
npx test
```

---

## 🎯 11. PROYECTO PRÁCTICO: Lista de tareas (Todo List)

### HTML:
```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Mi Todo List</title>
    <style>
        .completado { text-decoration: line-through; color: gray; }
    </style>
</head>
<body>
    <h1>Mis tareas</h1>
    <input type="text" id="inputTarea" placeholder="Nueva tarea">
    <button id="btnAgregar">Agregar</button>
    <ul id="lista"></ul>
    <script src="app.js"></script>
</body>
</html>
```

### JavaScript (app.js):
```javascript
// Estado
let tareas = JSON.parse(localStorage.getItem("tareas")) || [];

// Elementos DOM
const input = document.getElementById("inputTarea");
const btn = document.getElementById("btnAgregar");
const lista = document.getElementById("lista");

// Renderizar
function render() {
    lista.innerHTML = "";
    tareas.forEach((tarea, index) => {
        const li = document.createElement("li");
        li.textContent = tarea.texto;
        if (tarea.completada) li.classList.add("completado");
        
        li.addEventListener("click", () => {
            tareas[index].completada = !tareas[index].completada;
            guardarYRender();
        });
        
        const btnBorrar = document.createElement("button");
        btnBorrar.textContent = "✕";
        btnBorrar.onclick = (e) => {
            e.stopPropagation(); // No disparar click del li
            tareas.splice(index, 1);
            guardarYRender();
        };
        
        li.appendChild(btnBorrar);
        lista.appendChild(li);
    });
}

function guardarYRender() {
    localStorage.setItem("tareas", JSON.stringify(tareas));
    render();
}

// Eventos
btn.addEventListener("click", () => {
    if (input.value.trim()) {
        tareas.push({ texto: input.value.trim(), completada: false });
        input.value = "";
        guardarYRender();
    }
});

input.addEventListener("keypress", (e) => {
    if (e.key === "Enter") btn.click();
});

// Inicializar
render();
```

### Qué hace cada parte:
| Concepto | Explicación |
|----------|-------------|
| `localStorage` | Guarda datos en el navegador (persisten al cerrar) |
| `JSON.parse/stringify` | Convierte array ↔ texto para guardar |
| `addEventListener` | "Escucha" eventos (click, keypress) |
| `createElement` | Crea HTML desde JS |
| `classList` | Maneja clases CSS |

---

## 🗺️ 11. RUTA DE APRENDIZAJE RECOMENDADA

### Fase 1: Fundamentos (2-4 semanas)
- ✅ Variables, tipos, operadores
- ✅ If/else, bucles, funciones
- ✅ Arrays, objetos, métodos
- ✅ DOM básico, eventos
- ✅ Fetch/Async-await

### Fase 2: Profundizar (1-2 meses)
- **Closures** (cierres) y scope
- **This** y contextos
- **Prototipos** y herencia
- **Promesas** avanzadas
- **Módulos** y bundlers (Vite, Webpack)

### Fase 3: Frameworks (elige UNO)
| Framework | Para qué | Curva |
|-----------|----------|-------|
| **React** | Apps complejas, mucho trabajo | Media |
| **Vue** | Fácil, progresivo | Baja |
| **Svelte** | Compilado, rápido | Baja |
| **Vanilla JS** | Sin framework | - |

### Fase 4: Backend (Node.js)
- **Express** / **Fastify** (servidores)
- **Bases de datos**: MongoDB, PostgreSQL
- **Autenticación**: JWT, OAuth
- **Testing**: Jest, Vitest
- **Docker** / Deploy

### Fase 4: Herramientas pro
- **TypeScript** (JS con tipos)
- **ESLint + Prettier** (calidad código)
- **Git/GitHub** (control versiones)
- **CI/CD** (GitHub Actions)
- **Docker** (contenedores)

---

## 📚 RECURSOS GRATUITOS RECOMENDADOS

| Recurso | Qué ofrece | Nivel |
|---------|------------|-------|
| **JavaScript.info** | Tutorial moderno, interactivo | Principiante → Avanzado |
| **MDN Web Docs** | Referencia oficial Mozilla | Referencia |
| **JavaScript30** | 30 proyectos en 30 días (Wes Bos) | Práctica |
| **Eloquent JavaScript** | Libro gratis online | Profundidad |
| **You Don't Know JS** | Serie libros (Kyle Simpson) | Avanzado |
| **Codewars / Edabit** | Ejercicios gamificados | Práctica |
| **Frontend Mentor** | Proyectos reales con diseños | Portfolio |

---

## 📋 RESUMEN: LO MÍNIMO INDISPENSABLE

| Concepto | Sintaxis clave |
|----------|----------------|
| Variable | `const x = 1`, `let y = 2` |
| Función | `const fn = (a, b) => a + b` |
| Condición | `if (cond) { } else { }` |
| Bucle | `for (let x of arr) { }` |
| Array | `[1,2,3].map(x => x*2)` |
| Objeto | `{ clave: "valor" }` |
| Async | `await fetch(url)` |
| DOM | `document.querySelector("#id")` |
| Evento | `btn.addEventListener("click", fn)` |
| Módulo | `export/import` |

---

## 🚀 TU PRÓXIMO PASO HOY

1. **Abre la consola** (F12) y juega con lo que aprendiste
2. **Crea un archivo `index.html` + `app.js`** y haz el Todo List
3. **Rompe cosas**, cámbialas, mira qué pasa
3. **Mañana** repite y añade: "Editar tarea", "Filtrar completadas"

> **La única forma de aprender a programar es programando.** No memorices, experimenta. Cada error es un profesor.

---

> **¿Atascado?** 
> - Copia el error exacto en Google
> - Busca en **Stack Overflow** 
> - Pregunta en **JavaScript Discord** o **r/learnjavascript**
> - Usa **ChatGPT/Claude** para explicar errores

---

*Fin de la guía principiante de JavaScript*  
**Versión:** 1.0 (2024)  
**Para:** Personas con **cero** conocimiento previo de programación  
**Filosofía:** Cada término técnico definido, cero asumidos, solo lo práctico para empezar ya