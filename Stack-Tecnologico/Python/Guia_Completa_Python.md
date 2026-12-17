![Logotipo de Python](https://www.python.org/static/community_logos/python-logo.png)

# Guía completa de Python para principiantes absolutos

**Versión:** Python 3.12+  
**Fecha:** 2024  
**Nivel:** Cero conocimientos previos  
**Objetivo:** Que puedas escribir programas reales y entender qué hace cada línea

---

## 🎯 ANTES DE EMPEZAR: ¿Qué es programar?

**Programar** = Escribir instrucciones precisas para que una computadora haga algo.

**Python** = Un lenguaje de programación. Es como un idioma que tanto tú como la computadora entienden. Es de los más fáciles de leer porque se parece al inglés.

**Programa** = Un archivo de texto con instrucciones que la computadora ejecuta paso a paso.

---

## 📦 1. INSTALACIÓN: Poner Python en tu computadora

### ¿Qué necesitas instalar?
1. **Python** = El motor que entiende y ejecuta tu código
2. **Editor de código** = Donde escribes tu programa (como Word, pero para código)

### Paso a paso (Windows):
1. Ve a **python.org/downloads**
2. Descarga "Python 3.12.x" (o la versión más reciente)
3. **¡MUY IMPORTANTE!** Marca la casilla **"Add Python to PATH"**
3. Click "Install Now"
4. Abre "Command Prompt" (cmd) y escribe: `python --version`
5. Debería salir algo como: `Python 3.12.4`

### Paso a paso (Mac/Linux):
```bash
# Mac (con Homebrew)
brew install python

# Linux (Ubuntu/Debian)
sudo apt update && sudo apt install python3 python3-pip
```

### Editor recomendado: **VS Code** (gratis, profesional)
1. Descarga de **code.visualstudio.com**
2. Instala la extensión **"Python"** (icono azul con "py")
3. Abre una carpeta para tus proyectos: `File > Open Folder`

---

## 🧠 2. TU PRIMER PROGRAMA: Entender cada símbolo

Crea un archivo llamado `hola.py` y escribe:

```python
print("¡Hola, mundo!")
```

### Qué significa cada parte:

| Símbolo | Nombre | Qué hace |
|---------|--------|----------|
| `print` | **Función** | "Imprime en pantalla" (muestra texto) |
| `(` `)` | **Paréntesis** | Encierran lo que le das a la función |
| `" "` | **Comillas** | Delimitan **texto** (en programación se llama **string** / cadena) |
| `¡Hola, mundo!` | **Texto** | Lo que quieres mostrar |

### Cómo ejecutarlo:
1. Abre terminal en VS Code: `Terminal > New Terminal`
2. Escribe: `python hola.py`
3. Verás: `¡Hola, mundo!`

---

## 📝 3. VARIABLES: Guardar información

**Variable** = Una caja con nombre donde guardas un valor.

```python
# Crear (asignar) variables
nombre = "Ana"           # Texto (string)
edad = 25                # Número entero (integer / int)
altura = 1.65            # Número decimal (float)
es_estudiante = True     # Sí/No (boolean / bool)

# Usar variables
print(nombre)        # Muestra: Ana
print(edad)          # Muestra: 25
print(altura)        # Muestra: 1.65
print(es_estudiante) # Muestra: True
```

### Reglas de nombres de variables:
- ✅ `nombre`, `edad`, `altura_cm`, `es_estudiante`
- ✅ `mi_variable`, `variable1`, `_privada`
- ❌ `2variable` (no puede empezar con número)
- ❌ `mi-variable` (guion medio no permitido)
- ❌ `class`, `for`, `if`, `while` (palabras reservadas)

### Cambiar valor:
```python
edad = 25
edad = 26    # Ahora edad vale 26 (el 25 se pierde)
```

---

## 📊 4. TIPOS DE DATOS BÁSICOS

| Tipo | Nombre técnico | Ejemplo | Para qué sirve |
|------|----------------|---------|----------------|
| `str` | **String** / Cadena | `"Hola"`, `'Python'` | Texto |
| `int` | **Integer** / Entero | `25`, `-10`, `0` | Números sin decimales |
| `float` | **Float** / Flotante | `1.65`, `-3.14`, `0.0` | Números con decimales |
| `bool` | **Boolean** / Booleano | `True`, `False` | Verdadero/Falso |

### Cómo saber el tipo:
```python
print(type("Hola"))     # <class 'str'>
print(type(25))         # <class 'int'>
print(type(1.65))       # <class 'float'>
print(type(True))       # <class 'bool'>
```

### Convertir entre tipos (casting):
```python
# Texto a número
edad_texto = "25"
edad_numero = int(edad_texto)     # 25 (entero)
altura = float("1.65")            # 1.65 (decimal)

# Número a texto
edad = 25
edad_texto = str(edad)            # "25" (texto)

# A booleano
bool(1)      # True
bool(0)      # False
bool("hola") # True (texto no vacío)
bool("")     # False (texto vacío)
```

---

## 🧮 5. OPERADORES: Hacer cálculos y comparaciones

### Aritméticos (matemáticas):
```python
a = 10
b = 3

print(a + b)   # 13  (suma)
print(a - b)   # 7   (resta)
print(a * b)   # 30  (multiplicación)
print(a / b)   # 3.333... (división decimal)
print(a // b)  # 3   (división entera - sin decimales)
print(a % b)   # 1   (módulo - resto de la división)
print(a ** b)  # 1000 (potencia: 10^3)
```

### Comparación (devuelven True/False):
```python
a = 10
b = 3

print(a == b)   # False (igual)
print(a != b)   # True  (distinto)
print(a > b)    # True  (mayor que)
print(a < b)    # False (menor que)
print(a >= b)   # True  (mayor o igual)
print(a <= b)   # False (menor o igual)
```

### Lógicos (combinar condiciones):
```python
edad = 20
tiene_licencia = True

# AND = AMBAS deben ser True
print(edad >= 18 and tiene_licencia)  # True

# OR = AL MENOS UNA True
print(edad >= 18 or tiene_licencia)   # True

# NOT = INVIERTE
print(not True)   # False
print(not False)  # True
```

---

## 🔀 6. CONTROL DE FLUJO: Tomar decisiones

### IF / ELSE (si / sino):
```python
edad = 20

if edad >= 18:
    print("Eres mayor de edad")
else:
    print("Eres menor de edad")

# Múltiples condiciones
nota = 85

if nota >= 90:
    print("Excelente")
elif nota >= 70:      # "else if" = sino si
    print("Bien")
elif nota >= 50:
    print("Regular")
else:
    print("Insuficiente")
```

### Reglas de indentación (¡CRÍTICO EN PYTHON!):
```python
# ✅ CORRECTO - 4 espacios
if edad >= 18:
    print("Mayor")
    print("Puedes votar")

# ❌ INCORRECTO - sin espacios
if edad >= 18:
print("Mayor")  # ERROR: IndentationError
```

---

## 🔁 7. BUCLES: Repetir acciones

### FOR (para cada elemento):
```python
# Repetir una lista
frutas = ["manzana", "banana", "naranja"]

for fruta in frutas:
    print(f"Me gusta la {fruta}")

# Repetir un rango de números
for i in range(5):        # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):     # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2): # 0, 2, 4, 6, 8 (pasos de 2)
    print(i)
```

### WHILE (mientras sea verdad):
```python
contador = 0

while contador < 5:
    print(contador)
    contador = contador + 1  # Importante: cambiar la condición
    # contador += 1  # Forma abreviada

# Cuidado: while True crea bucle infinito
# while True:
#     print("Para siempre")  # Ctrl+C para parar
```

### CONTINUE y BREAK:
```python
for i in range(10):
    if i == 3:
        continue  # Saltar el 3, continuar con 4
    if i == 7:
        break     # Parar completamente al llegar a 7
    print(i)
# Imprime: 0, 1, 2, 4, 5, 6
```

---

## 📦 8. ESTRUCTURAS DE DATOS: Guardar colecciones

### LISTA (lista ordenada, mutable = se puede cambiar):
```python
frutas = ["manzana", "banana", "naranja"]

# Acceder (empieza en 0)
print(frutas[0])    # "manzana"
print(frutas[1])    # "banana"
print(frutas[-1])   # "naranja" (último)

# Cambiar
frutas[0] = "pera"  # Ahora: ["pera", "banana", "naranja"]

# Métodos útiles
frutas.append("uva")        # Agregar al final
frutas.insert(0, "kiwi")    # Insertar en posición 0
frutas.remove("banana")     # Eliminar por valor
frutas.pop()                # Eliminar último
frutas.pop(0)               # Eliminar índice 0
len(frutas)                 # 3 (cuántos elementos)
"manzana" in frutas         # True/False (¿existe?)
```

### DICCIONARIO (clave → valor, como diccionario real):
```python
persona = {
    "nombre": "Ana",
    "edad": 25,
    "ciudad": "Madrid"
}

# Acceder
print(persona["nombre"])    # "Ana"
print(persona.get("edad"))  # 25 (seguro: no falla si no existe)
print(persona.get("pais", "Desconocido"))  # "Desconocido" (valor por defecto)

# Cambiar / agregar
persona["edad"] = 26
persona["pais"] = "España"

# Métodos
persona.keys()      # claves: dict_keys(['nombre', 'edad', 'ciudad', 'pais'])
persona.values()    # valores
persona.items()     # pares clave-valor
"nombre" in persona # True
```

### TUPLA (como lista pero NO se puede cambiar - inmutable):
```python
coordenadas = (10, 20)
x, y = coordenadas  # Desempaquetar: x=10, y=20

# coordenadas[0] = 5  # ERROR: no se puede modificar
```

### CONJUNTO / SET (sin orden, sin duplicados):
```python
numeros = {1, 2, 3, 3, 2}  # {1, 2, 3} (elimina duplicados)

numeros.add(4)      # Agregar
numeros.remove(2)   # Eliminar
1 in numeros        # True
```

---

## 🔧 9. FUNCIONES: Bloques de código reutilizables

**Función** = Un bloque de código con nombre que hace una tarea específica.

```python
# Definir (crear)
def saludar(nombre):
    """Esta función saluda a alguien"""  # Docstring = documentación
    mensaje = f"¡Hola, {nombre}!"
    return mensaje  # Devolver resultado

# Llamar (usar)
mensaje = saludar("Ana")
print(mensaje)  # "¡Hola, Ana!"

# Con múltiples parámetros
def sumar(a, b):
    return a + b

resultado = sumar(5, 3)  # 8

# Parámetros con valor por defecto
def saludar(nombre, saludo="Hola"):
    return f"{saludo}, {nombre}!"

saludar("Ana")           # "¡Hola, Ana!"
saludar("Ana", "Hola")   # "¡Hola, Ana!"
```

### Ámbito de variables (scope):
```python
variable_global = "soy global"

def mi_funcion():
    variable_local = "soy local"
    print(variable_global)  # ✅ Se ve
    print(variable_local)   # ✅ Se ve

mi_funcion()
print(variable_global)  # ✅ Se ve
# print(variable_local)  # ❌ ERROR: no existe fuera
```

---

## 📁 10. ARCHIVOS: Leer y guardar datos

```python
# ESCRIBIR (crear/sobrescribir)
with open("archivo.txt", "w", encoding="utf-8") as archivo:
    archivo.write("Hola\n")
    archivo.write("Segunda línea\n")

# LEER completo
with open("archivo.txt", "r", encoding="utf-8") as archivo:
    contenido = archivo.read()
    print(contenido)

# LEER línea por línea
with open("archivo.txt", "r", encoding="utf-8") as archivo:
    for linea in archivo:
        print(linea.strip())  # .strip() quita \n al final

# AÑADIR (no borra lo anterior)
with open("archivo.txt", "a", encoding="utf-8") as archivo:
    archivo.write("Nueva línea al final\n")
```

### Qué significa `with open(...)`:
- **`with`** = Administrador de contexto (auto-cierra el archivo al terminar)
- **`open(...)`** = Abre el archivo
- **`"w"`** = Write (escribir - borra lo anterior)
- **`"r"`** = Read (leer)
- **`"a"`** = Append (añadir al final)
- **`encoding="utf-8"`** = Para acentos y ñ

---

## ⚠️ 11. ERRORES Y EXCEPCIONES: Manejar lo inesperado

```python
# Try/Except = Intenta / Si falla haz esto
try:
    numero = int(input("Dame un número: "))
    print(f"El doble es {numero * 2}")
except ValueError:
    print("¡Eso no es un número válido!")

# Múltiples excepciones
try:
    numero = int(input("Número: "))
    resultado = 10 / numero
except ValueError:
    print("No es número")
except ZeroDivisionError:
    print("No se puede dividir por cero")
except Exception as e:  # Cualquier otro error
    print(f"Error inesperado: {e}")
else:
    print("Todo salió bien")  # Solo si NO hubo error
finally:
    print("Esto siempre se ejecuta")  # Limpieza, cerrar archivos, etc.
```

---

## 🎯 11. PROYECTO PRÁCTICO: Calculadora simple

Juntemos todo en un programa real:

```python
# calculadora.py

def sumar(a, b):
    return a + b

def restar(a, b):
    return a - b

def multiplicar(a, b):
    return a * b

def dividir(a, b):
    if b == 0:
        return "Error: No se divide por cero"
    return a / b

def mostrar_menu():
    print("\n=== CALCULADORA ===")
    print("1. Sumar")
    print("2. Restar")
    print("3. Multiplicar")
    print("4. Dividir")
    print("5. Salir")

def obtener_numero(mensaje):
    while True:
        try:
            return float(input(mensaje))
        except ValueError:
            print("Por favor, ingresa un número válido")

def main():
    while True:
        mostrar_menu()
        opcion = input("Elige (1-5): ")

        if opcion == "5":
            print("¡Hasta luego!")
            break

        if opcion in ["1", "2", "3", "4"]:
            a = obtener_numero("Primer número: ")
            b = obtener_numero("Segundo número: ")

            if opcion == "1":
                print(f"Resultado: {sumar(a, b)}")
            elif opcion == "2":
                print(f"Resultado: {restar(a, b)}")
            elif opcion == "3":
                print(f"Resultado: {multiplicar(a, b)}")
            elif opcion == "4":
                print(f"Resultado: {dividir(a, b)}")
        else:
            print("Opción inválida")

# Esto permite ejecutar el archivo directamente
if __name__ == "__main__":
    main()
```

### Qué hace cada parte:
| Línea | Explicación |
|-------|-------------|
| `def main():` | Función principal que contiene todo el programa |
| `while True:` | Bucle infinito hasta que se use `break` |
| `float(input(...))` | Pide texto y lo convierte a número decimal |
| `try/except` | Captura errores si el usuario escribe letras |
| `if __name__ == "__main__":` | Solo ejecuta `main()` si corres el archivo directamente |

---

## 📚 12. MÓDULOS Y PAQUETES: Código de otros

### Módulo estándar (viene con Python):
```python
import random
import math
from datetime import datetime, timedelta

print(random.randint(1, 10))      # Número aleatorio 1-10
print(math.sqrt(16))              # 4.0 (raíz cuadrada)
print(datetime.now())             # Fecha y hora actual
print(datetime.now() + timedelta(days=7))  # Dentro de una semana
```

### Paquetes externos (instalar con pip):
```bash
# En terminal
pip install requests      # Para internet
pip install pandas        # Para datos/Excel
pip install pygame        # Para juegos
```

```python
# Usar paquete instalado
import requests

respuesta = requests.get("https://api.github.com/users/octocat")
datos = respuesta.json()
print(datos["name"])  # The Octocat
```

### Crear tu propio módulo:
```python
# matematicas.py
def sumar(a, b):
    return a + b

def multiplicar(a, b):
    return a * b
```

```python
# main.py
from matematicas import sumar, multiplicar

print(sumar(5, 3))        # 8
```

---

## 🧪 13. TESTING: Verificar que funciona

```python
# test_calculadora.py
import unittest
from calculadora import sumar, dividir

class TestCalculadora(unittest.TestCase):
    
    def test_sumar_positivos(self):
        self.assertEqual(sumar(2, 3), 5)
    
    def test_sumar_negativos(self):
        self.assertEqual(sumar(-2, -3), -5)
    
    def test_dividir_normal(self):
        self.assertEqual(dividir(10, 2), 5)
    
    def test_dividir_por_cero(self):
        self.assertEqual(dividir(10, 0), "Error: No se divide por cero")

if __name__ == "__main__":
    unittest.main()
```

### Ejecutar tests:
```bash
python -m unittest test_calculadora.py -v
# -v = verbose (muestra detalles)
```

---

## 🛠 14. HERRAMIENTAS PROFESIONALES

### Formatear código automáticamente:
```bash
pip install black
black mi_archivo.py  # Formatea automáticamente
```

### Verificar errores:
```bash
pip install flake8
flake8 mi_archivo.py  # Muestra errores de estilo
```

### Type hints (tipado opcional para detectar errores):
```python
def sumar(a: int, b: int) -> int:
    return a + b

# Verificar con mypy
pip install mypy
mypy mi_archivo.py
```

---

## 🎯 15. QUÉ APRENDER DESPUÉS (RUTA DE APRENDIZAJE)

### Nivel 1: Fundamentos (✅ ya viste lo básico)
- Variables, tipos, if/else, bucles, funciones, archivos

### Nivel 2: Programación orientada a objetos (OOP)
```python
class Perro:
    def __init__(self, nombre, raza):
        self.nombre = nombre
        self.raza = raza
    
    def ladrar(self):
        return f"{self.nombre} dice: ¡Guau!"

mi_perro = Perro("Rex", "Labrador")
print(mi_perro.ladrar())
```

### Nivel 3: Bases de datos
- **SQLite** (archivo local, incluido en Python)
- **PostgreSQL/MySQL** (servidores profesionales)
- **SQLAlchemy** (ORM - mapear objetos a tablas)

### Nivel 4: Web
- **FastAPI** / **Flask** / **Django** (APIs y web)
- **HTML/CSS/JavaScript** (frontend)

### Nivel 4: Datos / IA
- **pandas** (análisis de datos)
- **numpy** (matemáticas)
- **scikit-learn** / **pytorch** (machine learning)

---

## 📋 RESUMEN: LO ESENCIAL QUE DEBES SABER

| Concepto | Para qué sirve |
|----------|----------------|
| `print()` | Ver resultados |
| `input()` | Pedir datos al usuario |
| `int()`, `float()`, `str()` | Convertir tipos |
| `if / elif / else` | Decisiones |
| `for` / `while` | Repetir |
| `list`, `dict`, `set` | Guardar colecciones |
| `def` | Crear funciones reutilizables |
| `try/except` | Manejar errores |
| `with open()` | Archivos seguros |
| `import` | Usar código de otros |

---

## 🎓 PRÓXIMOS PASOS RECOMENDADOS

1. **Practica diario** 30 min - 1 hora
2. **Haz proyectos pequeños**: Calculadora, lista de tareas, juego del ahorcado
2. **Lee código ajeno** en GitHub (busca "python beginner projects")
3. **Aprende a buscar errores**: Copia el error en Google/StackOverflow
4. **Usa un debugger** (VS Code: F5, breakpoints, inspeccionar variables)
5. **Haz un proyecto real** que te interese: automatizar algo aburrido, web scraper, bot de Telegram, análisis de tus gastos

---

## 📖 RECURSOS GRATUITOS RECOMENDADOS

| Recurso | Qué ofrece |
|---------|------------|
| **Python.org/tutorial** | Tutorial oficial |
| **Automate the Boring Stuff** | Libro gratis online (automatización) |
| **Real Python** | Artículos profundos |
| **Corey Schafer (YouTube)** | Videos excelentes |
| **Python Discord** | Comunidad para preguntas |
| **Exercism.org** | Ejercicios con mentoría gratis |

---

> **Recuerda**: Programar se aprende **escribiendo código**, no leyendo. Copia, modifica, rompe, arregla. Cada error te enseña algo nuevo.

---

*Fin de la guía principiante de Python*  
**Versión:** 1.0 (2024)  
**Para:** Personas con **cero** conocimiento previo de programación