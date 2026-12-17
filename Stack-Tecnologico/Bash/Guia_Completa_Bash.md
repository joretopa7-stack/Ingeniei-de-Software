![Logotipo de Bash](https://upload.wikimedia.org/wikipedia/commons/4/4b/Bash_Logo_Colored.svg)

# Guía completa de Bash

**Versión objetivo:** Bash 5.2 (GNU Bash)  
**Fecha de referencia:** 18 de noviembre de 2026  
**Nivel:** progresivo, desde fundamentos hasta scripting robusto y administración de sistemas  
**Propósito:** material de estudio y consulta técnica para escribir scripts Bash portables, robustos y mantenibles.

> Bash 5.2 fue liberado en septiembre 2022. Bash 5.3 (2024) añade mejoras en `wait -p`, `read -d`, `local -n`, mejor manejo de señales, y compatibilidad POSIX. Bash es el shell estándar en Linux y macOS (aunque macOS usa zsh por defecto desde Catalina). La imagen enlazada es el logotipo de Bash; su visualización depende del visor Markdown.

## Índice

1. [Fundamentos y características de Bash](#1-fundamentos-y-características-de-bash)
2. [Instalación, configuración y perfiles](#2-instalación-configuración-y-perfiles)
3. [Sintaxis y semántica fundamentales](#3-sintaxis-y-semántica-fundamentales)
4. [Variables, expansión y comillas](#4-variables-expansión-y-comillas)
5. [Arrays y associative arrays](#5-arrays-y-associative-arrays)
6. [Control de flujo](#6-control-de-flujo)
7. [Funciones y scope](#7-funciones-y-scope)
8. [Redirección, pipes y file descriptors](#8-redirección-pipes-y-file-descriptors)
9. [Procesos, jobs y señales](#9-procesos-jobs-y-señales)
9. [Expansión de parámetros y sustitución](#10-expansión-de-parámetros-y-sustitución)
10. [Aritmética y comparaciones](#11-aritmética-y-comparaciones)
11. [Patrones, globbing y regex](#12-patrones-globbing-y-regex)
12. [I/O: archivos, lectura/escritura, here-strings](#13-io-archivos-lecturaescritura-here-strings)
13. [Manejo de errores y debugging](#14-manejo-de-errores-y-debugging)
14. [Scripts robustos: set -euo pipefail, traps](#15-scripts-robustos-set--euo-pipefail-traps)
14. [Testing: Bats, ShellCheck, shfmt](#16-testing-bats-shellcheck-shfmt)
15. [Performance y optimización](#17-performance-y-optimización)
16. [Portabilidad: Bash vs POSIX sh vs Zsh/Fish](#18-portabilidad-bash-vs-posix-sh-vs-zshfish)
15. [Seguridad: validación, sanitización, privilege separation](#19-seguridad-validación-sanitización-privilege-separation)
16. [Herramientas: ShellCheck, shfmt, bats, direnv](#20-herramientas-shellcheck-shfmt-bats-direnv)
17. [Ejemplos prácticos explicados paso a paso](#21-ejemplos-prácticos-explicados-paso-a-paso)
18. [Mini proyectos](#22-mini-proyectos)
19. [Referencias oficiales y recursos](#23-referencias-oficiales-y-recursos)

---

## 1. Fundamentos y características de Bash

### 1.1 Qué es Bash

Bash (**Bourne Again SHell**) es un **shell de línea de comandos** y **lenguaje de scripting** compatible con POSIX sh, desarrollado por **Brian Fox** (1989) para el proyecto GNU, como reemplazo libre del Bourne Shell (sh). Es el shell por defecto en la mayoría de distribuciones Linux y estuvo en macOS hasta Catalina (zsh desde 2019).

| Característica | Descripción |
|----------------|-------------|
| **Lenguaje de scripting** | Variables, funciones, control de flujo, arrays, aritmética |
| **Interactivo** | Historial, tab completion, job control, alias, prompt personalizable |
| **Job control** | fg, bg, jobs, Ctrl+Z, Ctrl+C, nohup, disown |
| **Expansión** | Brace `{}`, tilde `~`, parámetros `${}`, aritmética `$(( ))`, comandos `$( )` |
| **Redirección** | `>`, `>>`, `<`, `<<`, `<<<`, `2>&1`, `&>`, `exec`, `coproc` |
| **Pipes y FDs** | `|`, `|&`, `exec 3<>`, `coproc`, process substitution `<( )` `>( )` |
| **Programable completion** | `complete`, `compgen`, `compopt`, bash-completion |
| **Extensible** | `source`, `.`, `enable`, `loadable builtins` |

### 1.2 Historia y versiones

| Año | Versión | Hitos |
|-----|---------|-------|
| **1989** | Bash 1.0 | Primer release GNU |
| **1996** | Bash 2.0 | Arrays, `[[ ]]`, `(( ))`, `local`, `command`, `type` |
| **2004** | Bash 3.0 | `=~` regex en `[[ ]]`, `{a..z}`, `**` globstar |
| **2009** | Bash 4.0 | Associative arrays, `mapfile`, `coproc`, `**` globstar, `mapfile` |
| **2019** | Bash 5.0 | `BASH_ARGV0`, `EPOCHSECONDS`, `EPOCHREALTIME`, `wait -n` |
| **2022** | **Bash 5.2** | `read -d ''`, `wait -p`, mejoras `local -n`, mejoras signals |
| **2024** | **Bash 5.3** | `wait -p` mejorado, `read -d` mejorado, `local -n` mejorado, signal handling |

### 1.3 Bash vs POSIX sh vs otros shells

| Característica | Bash | POSIX sh | Zsh | Fish |
|----------------|------|----------|-----|------|
| **Arrays** | ✅ Indexados + Asociativos | ❌ | ✅ | ✅ Lists |
| **`[[ ]]`** | ✅ | ❌ | ✅ | ❌ |
| **`(( ))`** | ✅ | ❌ | ✅ | ✅ |
| **Process substitution** | ✅ `<()` `>()` | ❌ | ✅ | ❌ |
| **Coprocesses** | ✅ `coproc` | ❌ | ✅ | ❌ |
| **Programmable completion** | ✅ | Limitado | ✅ Avanzado | ✅ Nativo |
| **Globstar `**`** | ✅ | ❌ | ✅ | ✅ |
| **Portabilidad** | Linux/macOS/WSL | **Máxima** | Común | Menos común |

> **Regla:** Para scripts portables, usar **POSIX sh** (`#!/bin/sh`). Para scripts Bash-specific, usar `#!/usr/bin/env bash` y documentar dependencias.

---

## 2. Instalación, configuración y perfiles

### 2.1 Instalación y versión

```bash
# Ver versión
bash --version
# GNU bash, version 5.2.26(1)-release (x86_64-pc-linux-gnu)

# Actualizar (Linux)
# Ubuntu/Debian: sudo apt update && sudo apt install bash
# Fedora: sudo dnf update bash
# Arch: sudo pacman -S bash
# macOS: brew install bash  # Instala en /opt/homebrew/bin/bash
```

### 2.2 Archivos de inicio

| Archivo | Cuándo se ejecuta |
|---------|-------------------|
| `/etc/profile` | Login shell (system-wide) |
| `/etc/bash.bashrc` | Interactive non-login (system-wide) |
| `~/.bash_profile` | Login shell (user) |
| `~/.bash_login` | Login shell (si no existe .bash_profile) |
| `~/.profile` | Login shell (fallback) |
| `~/.bashrc` | Interactive non-login (user) |
| `~/.bash_logout` | Al salir de login shell |

**Orden típico (login shell):**
```
/etc/profile → ~/.bash_profile → ~/.bashrc (si sourced en profile)
```

### 2.3 `~/.bashrc` recomendado

```bash
# ~/.bashrc

# Si no interactivo, salir
[[ $- != *i* ]] && return

# Historial
HISTSIZE=10000
HISTFILESIZE=20000
HISTCONTROL=ignoreboth:erasedups
HISTTIMEFORMAT='%F %T '
shopt -s histappend
shopt -s cmdhist
PROMPT_COMMAND="history -a; history -c; history -r; $PROMPT_COMMAND"

# Opciones útiles
shopt -s checkwinsize     # Actualiza LINES/COLUMNS
shopt -s globstar         # ** recursivo
shopt -s nocaseglob       # Case-insensitive glob
shopt -s extglob          # Extended glob patterns
shopt -s dotglob          # Incluye archivos ocultos en *
shopt -s direxpand        # Expande variables en tab completion
shopt -s autocd           # cd solo con nombre directorio (Bash 4+)
shopt -s cdspell          # Corrige typos en cd

# Completion
if ! shopt -oq posix; then
    if [[ -f /usr/share/bash-completion/bash_completion ]]; then
        . /usr/share/bash-completion/bash_completion
    elif [[ -f /etc/bash_completion ]]; then
        . /etc/bash_completion
    fi
fi

# Prompt (simple, informativo)
PS1='\[\e[32m\]\u@\h\[\e[0m\]:\[\e[34m\]\w\[\e[0m\]\$ '

# Aliases
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'
alias grep='grep --color=auto'
alias fgrep='fgrep --color=auto'
alias egrep='egrep --color=auto'
alias ..='cd ..'
alias ...='cd ../..'
alias mkdir='mkdir -pv'
alias df='df -h'
alias du='du -h'
alias free='free -h'

# Funciones útiles
mkcd() { mkdir -p "$1" && cd "$1"; }
extract() {
    if [[ -f $1 ]]; then
        case $1 in
            *.tar.bz2)   tar xjf "$1"   ;;
            *.tar.gz)    tar xzf "$1"   ;;
            *.bz2)       bunzip2 "$1"   ;;
            *.rar)       unrar x "$1"   ;;
            *.gz)        gunzip "$1"    ;;
            *.tar)       tar xf "$1"    ;;
            *.tbz2)      tar xjf "$1"   ;;
            *.tgz)       tar xzf "$1"   ;;
            *.zip)       unzip "$1"     ;;
            *.Z)         uncompress "$1";;
            *.7z)        7z x "$1"      ;;
            *)           echo "'$1' no se puede extraer" ;;
        esac
    else
        echo "'$1' no es un archivo válido"
    fi
}

# Cargar archivos locales
[[ -f ~/.bash_aliases ]] && . ~/.bash_aliases
[[ -f ~/.bash_functions ]] && . ~/.bash_functions
[[ -f ~/.bash_local ]] && . ~/.bash_local
```

### 2.4 Inputrc (mejora línea de comandos)

```bash
# ~/.inputrc
set editing-mode emacs
set show-all-if-ambiguous on
set completion-ignore-case on
set show-all-if-unmodified on
set menu-complete-display-prefix on
set colored-stats on
set colored-completion-prefix on
"\e[A": history-search-backward
"\e[B": history-search-forward
"\e[C": forward-char
"\e[D": backward-char
```

---

## 3. Sintaxis y semántica fundamentales

### 3.1 Shebang y ejecución

```bash
#!/usr/bin/env bash
# Portable: usa bash del PATH

# O explícito (menos portable)
#!/bin/bash

# Ejecutar
chmod +x script.sh
./script.sh
bash script.sh       # Explícito (ignora shebang)
```

### 3.2 Comentarios

```bash
# Comentario de línea

: '
Comentario de bloque
(usa null command ":" + quoted string)
'
```

### 3.3 Comandos simples y compuestos

```bash
# Simple
ls -la
echo "Hola"

# Lista (secuencial)
cmd1; cmd2; cmd3

# Condicional (AND/OR)
cmd1 && cmd2      # cmd2 solo si cmd1 exit 0
cmd1 || cmd2      # cmd2 solo si cmd1 exit != 0

# Pipeline
cmd1 | cmd2 | cmd3

# Subshell (aislado)
( cmd1; cmd2 )

# Command grouping (mismo shell)
{ cmd1; cmd2; }

# Background
cmd1 &
```

### 3.4 Exit codes

```bash
# 0 = éxito, 1-255 = error
true      # exit 0
false     # exit 1
exit 42   # exit 42

# Verificar
cmd
echo $?   # Exit code del último comando

# En pipeline: ${PIPESTATUS[@]} (array de exit codes)
cmd1 | cmd2 | cmd3
echo "${PIPESTATUS[@]}"  # e.g., "0 0 1"
```

---

## 4. Variables, expansión y comillas

### 4.1 Variables

```bash
# Asignación (sin espacios alrededor de =)
variable=valor
numero=42
nombre="Juan Pérez"
ruta=/home/usuario

# Convención: MAYÚSCULAS para environment/global, minúsculas para local
MI_VAR=global
mi_var=local

# Exportar a entorno
export VAR=valor
export VAR=valor  # Equivalente a: VAR=valor; export VAR

# Readonly
readonly CONSTANTE=valor
declare -r CONSTANTE=valor

# Unset
unset variable
```

### 4.2 Expansión de variables

```bash
var="Hola Mundo"

# Básica
echo $var           # Hola Mundo (word splitting + globbing)
echo "$var"         # Hola Mundo (preservado)

# Longitud
echo ${#var}        # 10

# Valor por defecto
echo ${var:-defecto}    # Usa defecto si unset o empty
echo ${var:=defecto}    # Asigna defecto si unset o empty
echo ${var:+alternativo} # Usa alternativo si set (no empty)

# Error si unset
echo ${var:?error mensaje}

# Substring
echo ${var:0:4}     # Hola (offset 0, length 4)
echo ${var:6}       # Mundo (desde offset 6)
echo ${var: -5}     # Mundo (últimos 5, espacio antes de -)

# Pattern removal (greedy/non-greedy)
archivo="documento.txt.bak"
echo ${archivo%.bak}        # documento.txt (remove shortest suffix)
echo ${archivo%%.*}         # documento (remove longest suffix)
echo ${archivo#*.}          # txt.bak (remove shortest prefix)
echo ${archivo##*.}         # bak (remove longest prefix)

# Pattern replacement
echo ${archivo/txt/md}      # documento.md.bak (first)
echo ${archivo//./_}        # documento_txt_bak (all)

# Case modification (Bash 4+)
echo ${var^^}      # HOLA MUNDO
echo ${var,,}      # hola mundo
echo ${var^}       # Hola Mundo (first char)
echo ${var,}       # hola Mundo (first char lower)
```

### 4.3 Comillas y escaping

```bash
# Comillas dobles: expande variables, command substitution, aritmética
echo "Usuario: $USER, Fecha: $(date), 2+2=$((2+2))"

# Comillas simples: literal (nada se expande)
echo 'Usuario: $USER, Fecha: $(date)'

# Escape con backslash
echo "Precio: \$100"     # Precio: $100
echo "Ruta: C:\\Users"   # Ruta: C:\Users

# ANSI-C quoting ($'...') - interpreta escapes
echo $'Línea 1\nLínea 2\tTab'
echo $'\x41\x42\x43'     # ABC (hex)
echo $'\u0041\u0042'     # AB (unicode)

# Aquí document (here-doc) - expande variables
cat <<EOF
Usuario: $USER
Fecha: $(date)
EOF

# Aquí document quoted - NO expande
cat <<'EOF'
Usuario: $USER
Fecha: $(date)
EOF

# Aquí string (here-string)
cat <<< "Cadena simple"
var="multi
línea"
cat <<< "$var"
```

---

## 5. Arrays y associative arrays

### 5.1 Arrays indexados

```bash
# Declaración
array=(uno dos tres)
declare -a array=(uno dos tres)

# Acceso
echo ${array[0]}     # uno
echo ${array[1]}     # dos
echo ${array[@]}     # uno dos tres (todos)
echo ${#array[@]}    # 3 (longitud)
echo ${!array[@]}    # 0 1 2 (índices)

# Asignación
array[3]=cuatro
array+=(cinco seis)

# Slice
echo ${array[@]:1:2}    # dos tres (offset 1, length 2)

# Eliminar
unset array[1]
unset array             # Todo el array

# Iteración
for i in "${!array[@]}"; do
    echo "Índice: $i, Valor: ${array[i]}"
done

for val in "${array[@]}"; do
    echo "$val"
done
```

### 5.2 Associative arrays (Bash 4+)

```bash
# Declaración (requiere declare -A)
declare -A mapa
mapa=( [clave1]=valor1 [clave2]=valor2 )
mapa[nueva]="nuevo valor"

# Acceso
echo ${mapa[clave1]}        # valor1
echo ${mapa[@]}             # valor1 valor2 (valores)
echo ${!mapa[@]}            # clave1 clave2 (claves)
echo ${#mapa[@]}            # 2 (longitud)

# Verificar existencia
[[ -v mapa[clave1] ]] && echo "Existe"

# Eliminar
unset mapa[clave1]

# Iteración
for clave in "${!mapa[@]}"; do
    echo "$clave -> ${mapa[$clave]}"
done

# Copiar (shallow)
declare -A copia=("${!mapa[@]}")
for k in "${!mapa[@]}"; do copia[$k]=${mapa[$k]}; done
```

### 5.3 `mapfile` / `readarray` (Bash 4+)

```bash
# Leer líneas de archivo a array
mapfile -t lineas < archivo.txt
# -t: quita newline final

# Con callback
mapfile -t -C 'callback' -c 1 < archivo.txt
callback() { echo "Línea $1: $2"; }

# Desde comando
mapfile -t lineas < <(find . -name "*.txt")
```

---

## 6. Control de flujo

### 6.1 `if` / `elif` / `else`

```bash
if [[ $var -eq 42 ]]; then
    echo "Es 42"
elif [[ $var -gt 42 ]]; then
    echo "Mayor"
else
    echo "Menor"
fi

# Forma compacta
[[ $var -eq 42 ]] && echo "Es 42" || echo "No es 42"

# Test de archivos
if [[ -f archivo.txt ]]; then echo "Existe"; fi
if [[ -d directorio ]]; then echo "Es directorio"; fi
if [[ -r archivo ]]; then echo "Legible"; fi
if [[ -w archivo ]]; then echo "Escribible"; fi
if [[ -x script.sh ]]; then echo "Ejecutable"; fi
```

### 6.2 `case` (pattern matching)

```bash
case $var in
    patrón1) 
        comandos
        ;;
    patrón2|patrón3)
        comandos
        ;;
    *.txt)
        echo "Archivo de texto"
        ;;
    [0-9]*)
        echo "Empieza con número"
        ;;
    *)
        echo "Default"
        ;;
esac

# Con ;;& y ;& (Bash 4+)
case $var in
    a) echo "A"; ;;&    # Continúa evaluando siguientes patrones
    b) echo "B"; ;;     # Sale
    *) echo "Default" ;;
esac
```

### 6.3 Bucles

```bash
# for (lista)
for i in 1 2 3; do echo $i; done
for archivo in *.txt; do echo "$archivo"; done

# C-style for
for ((i=0; i<10; i++)); do echo $i; done

# while
while [[ $contador -lt 10 ]]; do
    ((contador++))
done

# until
until [[ $condicion ]]; do
    comandos
done

# break/continue con labels
for i in {1..3}; do
    for j in {1..3}; do
        if [[ $i -eq 2 && $j -eq 2 ]]; then
            break 2    # Sale de ambos bucles
        fi
    done
done

# continue N
for i in {1..5}; do
    [[ $i -eq 3 ]] && continue 2
    echo $i
done
```

### 6.4 `select` (menús interactivos)

```bash
PS3="Elige opción: "
select opt in "Opción 1" "Opción 2" "Salir"; do
    case $opt in
        "Opción 1") echo "Elegiste 1";;
        "Opción 2") echo "Elegiste 2";;
        "Salir") break;;
        *) echo "Inválida";;
    esac
done
```

---

## 7. Funciones y scope

### 7.1 Funciones básicas

```bash
# Definición
funcion() {
    echo "Hola $1"
}

# Con palabra clave function (opcional)
function saludar {
    echo "Hola $1"
}

# Llamada
funcion "Mundo"
funcion "Ana" "Bob"   # $1=Ana, $2=Bob
```

### 7.2 Parámetros y variables locales

```bash
sumar() {
    local a=$1
    local b=$2
    local resultado=$((a + b))
    echo $resultado
}

# Parámetros especiales
# $1..$9, ${10}..  - Parámetros posicionales
# $@ / $*          - Todos los parámetros
# $#               - Número de parámetros
# $0               - Nombre de la función/script
# $?               - Exit status del último comando
# $$               - PID del shell actual
# $!               - PID del último background job
# $_               - Último argumento del comando anterior

# shift
while [[ $# -gt 0 ]]; do
    echo "Procesando: $1"
    shift
done
```

### 7.3 Return values

```bash
# Solo exit status (0-255)
es_par() {
    [[ $(( $1 % 2 )) -eq 0 ]]
    return $?  # Implícito
}

es_par 4 && echo "Par" || echo "Impar"

# Para valores arbitrarios: stdout, variable global, reference
obtener_valor() {
    local -n ref=$1  # Nameref (Bash 4.3+)
    ref="resultado"
}
obtener_valor variable
echo $variable  # resultado

# O capturar stdout
resultado=$(funcion)
```

### 7.4 Variable scope

```bash
global=1

funcion() {
    local local_var=2      # Solo en esta función y llamadas hijas
    global=3               # Modifica global
    echo "local: $local_var, global: $global"
}

funcion
echo "global después: $global"
# echo $local_var  # Error: no existe
```

### 7.5 Recursividad

```bash
factorial() {
    local n=$1
    if (( n <= 1 )); then
        echo 1
    else
        local prev=$(factorial $((n-1)))
        echo $((n * prev))
    done
}
```

---

## 8. Redirección, pipes y file descriptors

### 8.1 Redirección básica

```bash
# Stdout (fd 1)
cmd > archivo        # Sobrescribe
cmd >> archivo       # Append
cmd >| archivo       # Forzar (incluso con noclobber)

# Stdin (fd 0)
cmd < archivo

# Stderr (fd 2)
cmd 2> archivo
cmd 2>> archivo

# Ambos
cmd > archivo 2>&1        # Clásico
cmd &> archivo            # Bash shortcut
cmd &>> archivo           # Append both

# Here-doc
cmd <<EOF
línea 1
línea 2
EOF

# Here-string
cmd <<< "cadena"
```

### 8.2 File descriptors personalizados

```bash
# Abrir fd 3 para lectura
exec 3< archivo.txt
read -u 3 linea
exec 3<&-  # Cerrar

# Abrir fd 4 para escritura
exec 4> salida.log
echo "log" >&4
exec 4>&-  # Cerrar

# Abrir fd 5 lectura/escritura
exec 5<> archivo
read -u 5 linea
echo "nueva línea" >&5
exec 5>&-
```

### 8.3 Pipes y process substitution

```bash
# Pipe simple
cmd1 | cmd2

# Pipe con stderr
cmd1 2>&1 | cmd2
cmd1 |& cmd2      # Bash 4+ shortcut

# Process substitution (temp file / named pipe)
diff <(cmd1) <(cmd2)          # Compara outputs
cat >(gzip > archivo.gz)      # Write a process

# Coprocess (bidireccional, Bash 4+)
coproc MI_PROC { comando; }
echo "input" >&${MI_PROC[1]}  # Write to stdin
read -u ${MI_PROC[0]} output  # Read from stdout
```

### 8.3 `tee` y `pee` (múltiples outputs)

```bash
# tee: stdout a archivo y stdout
cmd | tee archivo.log

# pee (moreutils): a múltiples comandos
cmd | pee 'cmd1' 'cmd2' 'cmd3'
```

---

## 9. Procesos, jobs y señales

### 9.1 Background jobs

```bash
# Ejecutar en background
comando_lento &
jobs                    # Lista jobs
%1                      # Job 1
fg %1                   # Traer a foreground
bg %1                   # Reanudar en background
kill %1                 # Matar job

# Wait
wait                    # Espera todos
wait %1                 # Espera job específico
wait -n                 # Espera cualquiera (Bash 5.1+)
wait -n -p pidvar       # Bash 5.2+: guarda PID en variable
```

### 9.2 Control de procesos

```bash
# PID
echo $$                 # PID actual
echo $!                 # PID último background

# Señales
kill -TERM $PID         # Terminar graciosamente
kill -KILL $PID         # Forzar (SIGKILL)
kill -HUP $PID          # Recargar config (SIGHUP)
kill -USR1 $PID         # Señal usuario 1

# Trap (manejar señales)
trap 'echo "Recibido SIGINT"; exit 1' INT
trap 'cleanup' EXIT     # Al salir (normal o error)
trap 'echo "Recibido SIGUSR1"' USR1

# Ignorar señal
trap '' INT

# Listar traps
trap -p
```

### 9.3 `timeout` y `wait`

```bash
# Timeout (GNU coreutils)
timeout 10s comando
timeout --signal=KILL 10s comando

# Wait con timeout (Bash 5.1+)
wait -t 10 $PID
```

---

## 10. Expansión de parámetros y sustitución

### 10.1 Resumen de expansiones

| Sintaxis | Descripción |
|----------|-------------|
| `${var}` | Valor |
| `${var:-default}` | Default si unset/empty |
| `${var:=default}` | Asigna default si unset/empty |
| `${var:+alt}` | Alt si set (no empty) |
| `${var:?msg}` | Error si unset/empty |
| `${#var}` | Longitud |
| `${var:offset:length}` | Substring |
| `${var#pat}` / `${var##pat}` | Remove prefix (short/long) |
| `${var%pat}` / `${var%%pat}` | Remove suffix (short/long) |
| `${var/pat/repl}` / `${var//pat/repl}` | Replace (first/all) |
| `${var^}` / `${var^^}` | Uppercase first/all |
| `${var,}` / `${var,,}` | Lowercase first/all |
| `${var~}` / `${var~~}` | Invert first/all (Bash 5+) |

### 10.2 Indirect expansion

```bash
var=valor
ref=var
echo ${!ref}        # valor (indirect)

# Nameref (Bash 4.3+)
declare -n ref=var
ref=nuevo_valor     # Modifica var
```

### 10.3 Parameter expansion con arrays

```bash
arr=(a b c d e)

echo ${arr[@]}        # a b c d e
echo ${arr[@]:1:2}    # b c (slice)
echo ${#arr[@]}       # 5
echo ${!arr[@]}       # 0 1 2 3 4 (indices)

echo ${arr[*]//a/A}   # A b c d e (pattern replacement en todos)
```

---

## 11. Aritmética y comparaciones

### 11.1 Aritmética

```bash
# $(( )) - Arithmetic evaluation (integers only)
echo $(( 2 + 3 ))       # 5
echo $(( 10 / 3 ))      # 3 (integer division)
echo $(( 10 % 3 ))      # 1
echo $(( 2 ** 3 ))      # 8 (power)

# Operadores
(( a = 5 ))
(( a += 2 ))
(( a++ ))
(( a = a * 2 + 3 ))

# Bitwise
(( a = 5 & 3 ))   # 1
(( a = 5 | 3 ))   # 7
(( a = 5 ^ 3 ))   # 6
(( a = ~5 ))      # -6

# Boolean (0=false, 1=true)
(( 5 > 3 ))       # 1 (true)
(( 5 < 3 ))       # 0 (false)

# En condicionales
if (( a > b )); then echo "a mayor"; fi
```

### 11.2 `let` y `declare -i`

```bash
let "a = 5 + 3"
let a++

declare -i num=5
num=num+3   # Automático arithmetic evaluation
```

### 11.3 `bc` para floating point

```bash
echo "scale=2; 10/3" | bc        # 3.33
echo "sqrt(16)" | bc -l          # 4.00000000000000000000
echo "e(1)" | bc -l              # 2.71828182845904523536

# En script
resultado=$(echo "scale=4; $a / $b" | bc)
```

### 11.4 Comparaciones

```bash
# [[ ]] - Extended test (Bash/Ksh/Zsh) - RECOMENDADO
[[ $a -eq $b ]]      # Números
[[ $a -ne $b ]]
[[ $a -lt $b ]]
[[ $a -le $b ]]
[[ $a -gt $b ]]
[[ $a -ge $b ]]

[[ $str1 = $str2 ]]      # String igual (pattern)
[[ $str1 == $str2 ]]     # Igual (pattern)
[[ $str1 != $str2 ]]     # Diferente
[[ $str1 < $str2 ]]      # Lexicográfico
[[ $str1 > $str2 ]]

[[ $str =~ regex ]]      # Regex match (Bash 3.2+)
[[ -z $str ]]            # Empty
[[ -n $str ]]            # Not empty

# File tests
[[ -f file ]] [[ -d dir ]] [[ -L link ]] [[ -r file ]] [[ -w file ]] [[ -x file ]]
[[ file1 -nt file2 ]]    # Newer than
[[ file1 -ot file2 ]]    # Older than
[[ file1 -ef file2 ]]    # Same file (hardlink)

# Boolean
[[ condition1 && condition2 ]]
[[ condition1 || condition2 ]]
```

### 11.5 `[ ]` vs `[[ ]]` vs `(( ))`

| Construcción | Uso | Notas |
|--------------|-----|-------|
| `[ ]` / `test` | POSIX portable | Word splitting, no regex nativo |
| `[[ ]]` | Bash/Ksh/Zsh | No word splitting, regex, patterns, mejor |
| `(( ))` | Aritmética | Solo enteros, C-style, returns 0/1 |

---

## 12. Patrones, globbing y regex

### 12.1 Globbing (filename expansion)

```bash
*           # Cualquier carácter (excepto / y . al inicio)
?           # Un carácter
[abc]       # a, b, o c
[!abc]      # No a, b, c
[a-z]       # Rango
[[:alpha:]] # Clase POSIX (alpha, digit, alnum, space, etc.)

# Extglob (shopt -s extglob)
*(pat)      # 0 o más ocurrencias
+(pat)      # 1 o más
?(pat)      # 0 o 1
@(pat1|pat2) # Una de
!(pat)      # Excepto

# Globstar (shopt -s globstar)
**          # Recursivo (directorios)
```

### 12.2 Regex en `[[ ]]`

```bash
regex='^[0-9]{3}-[0-9]{2}-[0-9]{4}$'  # SSN
if [[ "123-45-6789" =~ $regex ]]; then
    echo "Match: ${BASH_REMATCH[0]}"
    # BASH_REMATCH[0] = match completo
    # BASH_REMATCH[1..] = grupos capturados
fi

# Ejemplos
[[ $email =~ ^[^@]+@[^@]+\.[^@]+$ ]]
[[ $ip =~ ^([0-9]{1,3}\.){3}[0-9]{1,3}$ ]]
[[ $fecha =~ ^([0-9]{4})-([0-9]{2})-([0-9]{2})$ ]]
# ${BASH_REMATCH[1]} = año, [2] = mes, [3] = día
```

---

## 13. I/O: archivos, lectura/escritura, here-strings

### 13.1 Lectura de archivos

```bash
# Línea por línea (preservando whitespace)
while IFS= read -r linea; do
    echo "Procesando: $linea"
done < archivo.txt

# mapfile (más rápido para archivos grandes)
mapfile -t lineas < archivo.txt
for linea in "${lineas[@]}"; do echo "$linea"; done

# read con timeout
read -t 5 -p "Ingrese valor: " valor

# read con delimiter personalizado
IFS=',' read -r campo1 campo2 campo3 <<< "a,b,c"
```

### 13.2 Escritura de archivos

```bash
# Sobrescribir
echo "línea 1" > archivo
echo "línea 2" >> archivo

# printf (formato)
printf "Nombre: %s, Edad: %d\n" "Ana" 30 > archivo

# cat con heredoc
cat > archivo <<EOF
Línea 1
Línea 2
Variable: $VAR
EOF

# cat quoted (no expande)
cat > archivo <<'EOF'
Literal: $VAR
EOF
```

### 13.3 `tee` y archivos descriptor

```bash
# Tee (stdout a archivo y stdout)
comando | tee archivo.log
comando | tee -a archivo.log   # Append

# Múltiples archivos
comando | tee archivo1.log archivo2.log

# Process substitution con tee
comando > >(tee stdout.log) 2> >(tee stderr.log >&2)
```

---

## 14. Manejo de errores y debugging

### 14.1 `set` options para scripts robustos

```bash
#!/usr/bin/env bash

# Opciones recomendadas (al inicio del script)
set -euo pipefail

# -e  Exit immediately if a command exits with non-zero status
# -u  Treat unset variables as an error when substituting
# -o pipefail  Return value of pipeline is the last non-zero exit code
# -x  Print commands before execution (debug)

# Equivalente largo:
set -o errexit
set -o nounset
set -o pipefail
# set -o xtrace
```

### 14.2 `trap` para cleanup

```bash
cleanup() {
    local exit_code=$?
    echo "Limpiando... (exit: $exit_code)"
    # rm -f archivos temporales
    # kill procesos hijos
    exit $exit_code
}

trap cleanup EXIT
trap 'echo "Interrumpido"; exit 130' INT TERM

# Trap para ERR (se ejecuta en error con set -e)
trap 'echo "Error en línea $LINENO: $BASH_COMMAND"' ERR
```

### 14.3 Error handling patterns

```bash
# Función que puede fallar
funcion_riesgosa() {
    if ! comando; then
        return 1
    fi
}

# Manejo
if ! funcion_riesgosa; then
    echo "Falló" >&2
    exit 1
fi

# O con ||
funcion_riesgosa || { echo "Falló"; exit 1; }

# Try-catch simulado
try() {
    "$@" || { echo "Error: $*" >&2; return 1; }
}
try comando arg1 arg2
```

### 14.4 Debugging

```bash
# Bash debug mode
bash -x script.sh
bash -v script.sh       # Verbose (muestra líneas antes de ejecutar)

# En script
set -x    # Activa debug
set +x    # Desactiva

# PS4 personalizado
export PS4='+(${BASH_SOURCE}:${LINENO}): ${FUNCNAME[0]:+${FUNCNAME[0]}(): }'

# Debugger (bashdb)
bashdb script.sh
```

---

## 15. Scripts robustos: `set -euo pipefail`, traps

### 15.1 Template de script robusto

```bash
#!/usr/bin/env bash
# Descripción: Qué hace el script
# Uso: script.sh [opciones] argumentos

set -euo pipefail
IFS=$'\n\t'  # IFS seguro (newline + tab solo)

# Constantes
readonly SCRIPT_NAME=$(basename "$0")
readonly SCRIPT_DIR=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)

# Colores
readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m' # No Color

# Logging
log_info()  { echo -e "${GREEN}[INFO]${NC} $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC} $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*" >&2; }

# Cleanup
cleanup() {
    local exit_code=$?
    # rm -f archivos temporales
    # jobs -p | xargs -r kill
    exit $exit_code
}
trap cleanup EXIT
trap 'exit 130' INT TERM

# Usage
usage() {
    cat <<EOF
Uso: $SCRIPT_NAME [OPCIONES] ARGUMENTOS

Opciones:
  -h, --help     Muestra esta ayuda
  -v, --verbose  Modo verbose
  -f, --force    Forzar operación

Ejemplos:
  $SCRIPT_NAME archivo.txt
  $SCRIPT_NAME -v directorio/
EOF
}

# Parse args
VERBOSE=false
FORZAR=false

while [[ $# -gt 0 ]]; do
    case $1 in
        -h|--help)
            usage
            exit 0
            ;;
        -v|--verbose)
            VERBOSE=true
            shift
            ;;
        -f|--force)
            FORZAR=true
            shift
            ;;
        --) shift; break ;;
        -*)
            log_error "Opción desconocida: $1"
            usage
            exit 1
            ;;
        *)
            break
            ;;
    esac
done

# Validar argumentos
if [[ $# -eq 0 ]]; then
    log_error "Faltan argumentos"
    usage
    exit 1
fi

# Main logic
main() {
    local args=("$@")
    log_info "Iniciando $SCRIPT_NAME con args: ${args[*]}"
    
    # Lógica principal aquí
    
    log_info "Completado exitosamente"
}

main "$@"
```

### 15.2 Temporary files seguros

```bash
# mktemp (seguro)
tmpfile=$(mktemp)
tmpdir=$(mktemp -d)

# Cleanup automático
trap 'rm -f "$tmpfile"; rm -rf "$tmpdir"' EXIT

# Escribir
echo "datos" > "$tmpfile"
cat > "$tmpfile" <<EOF
contenido
EOF

# Leer
mapfile -t lines < "$tmpfile"
```

---

## 16. Testing: Bats, ShellCheck, shfmt

### 16.1 Bats (Bash Automated Testing System)

```bash
# Instalar
# Ubuntu: sudo apt install bats
# macOS: brew install bats-core
# O desde source: git clone https://github.com/bats-core/bats-core.git

# Ejecutar
bats test.bats
bats -t test.bats    # TAP output
bats -j 4 tests/     # Paralelo
```

```bash
# test/mi_script.bats
#!/usr/bin/env bats

setup() {
    source ./mi_script.sh
    export TEMP_DIR=$(mktemp -d)
}

teardown() {
    rm -rf "$TEMP_DIR"
}

@test "funcion_suma suma dos números" {
    run sumar 2 3
    [ "$status" -eq 0 ]
    [ "$output" = "5" ]
}

@test "funcion_suma falla con no-números" {
    run sumar "a" "b"
    [ "$status" -eq 1 ]
    [[ "$output" =~ "Error" ]]
}

@test "crea archivo temporal" {
    run crear_archivo "$TEMP_DIR/test.txt" "contenido"
    [ "$status" -eq 0 ]
    [[ -f "$TEMP_DIR/test.txt" ]]
    run cat "$TEMP_DIR/test.txt"
    [ "$output" = "contenido" ]
}

# Helper para probar funciones que fallan
@test "falla si archivo no existe" {
    run procesar "/ruta/inexistente"
    [ "$status" -eq 1 ]
    [[ "$output" =~ "No existe" ]]
}
```

### 16.2 ShellCheck (Static analysis)

```bash
# Instalar
# Ubuntu: sudo apt install shellcheck
# macOS: brew install shellcheck
# Docker: docker run --rm -v $(pwd):/mnt koalaman/shellcheck script.sh

# Ejecutar
shellcheck script.sh
shellcheck -x script.sh    # Follow sourced files
shellcheck -s bash script.sh
shellcheck --format=gcc script.sh
shellcheck --severity=warning script.sh

# Integración CI
shellcheck -f checkstyle script.sh > shellcheck.xml
```

**Errores comunes que detecta:**
- SC1090: Can't follow non-constant source
- SC2034: Variable unused
- SC2086: Double quote to prevent globbing/word splitting
- SC2155: Declare and assign separately
- SC2164: Use `cd ... || exit` / `cd ... || return`
- SC2015: `&&`/`||` precedence
- SC2046: Quote to prevent word splitting
- SC2002: Useless cat
- SC2148: Tips for shebang

### 16.3 shfmt (Formatter)

```bash
# Instalar
# Go: go install mvdan.cc/sh/v3/cmd/shfmt@latest
# Docker: docker run --rm -v $(pwd):/mnt mvdan/shfmt -w script.sh

# Formatear
shfmt -w script.sh           # Write in place
shfmt -d script.sh           # Diff
shfmt -i 4 -ci -sr script.sh # Indent 4, switch case indent, redirect space

# Configuración (.editorconfig o .shfmtrc)
# [*.sh]
# indent_size = 4
# binary_next_line = true
# space_redirects = true
# case_indent = true
```

### 16.4 Integración CI (GitHub Actions)

```yaml
# .github/workflows/shell.yml
name: Shell Check
on: [push, pull_request]
jobs:
  lint-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install tools
        run: |
          sudo apt update && sudo apt install -y shellcheck bats
      - name: ShellCheck
        run: shellcheck -x scripts/*.sh
      - name: Run tests
        run: bats tests/
      - name: Format check
        run: |
          go install mvdan.cc/sh/v3/cmd/shfmt@latest
          shfmt -d scripts/
```

---

## 17. Performance y optimización

### 17.1 Buenas prácticas de performance

```bash
# ✅ Builtins vs external commands
[[ $var = pattern ]]      # Builtin
test $var = pattern       # External (fork)
[ $var = pattern ]        # Builtin (POSIX)

# ✅ Evitar subshells innecesarios
var=$(comando)            # Subshell (fork)
comando | read var        # Subshell (pipe)
# Mejor:
comando { read var; }     # Process substitution o command grouping

# ✅ Builtin arithmetic vs bc/external
(( a = b + c ))           # Builtin
result=$(echo "$a + $b" | bc)  # External (slow)

# ✅ Parameter expansion vs external
${var//pattern/repl}      # Builtin
echo "$var" | sed 's/pattern/repl/g'  # External

# ✅ Builtin string operations
${var^^}                  # Uppercase (bash 4+)
${var,,}                  # Lowercase
${var// /_}               # Replace

# ✅ Avoid useless cat
cat file | grep pattern   # Bad
grep pattern file         # Good
cat file | while read; do  # Bad (subshell)
while read; do             # Good (if input from file)

# ✅ Use builtins for loops
for i in {1..1000000}; do :; done   # Slow (expansion)
for ((i=0; i<1000000; i++)); do :; done  # Fast

# ✅ Array operations vs loops
array=(a b c d e)
echo "${array[@]//a/A}"  # Fast (builtin)
for i in "${!array[@]}"; do array[i]="${array[i]//a/A}"; done  # Slow
```

### 17.2 Profiling

```bash
# time (builtin)
time comando

# time (GNU) - más detalle
/usr/bin/time -v comando

# Bash built-in time
TIMEFORMAT='%R real, %U user, %S sys'
time comando

# Profiling con PS4
export PS4='+ $(date "+%s.%N") ${BASH_SOURCE}:${LINENO}: ${FUNCNAME[0]}: '
set -x
# ... código ...
set +x
```

### 17.3 Buffering

```bash
# stdbuf (controla buffering de stdio)
stdbuf -oL -eL comando  # Line-buffered stdout/stderr
stdbuf -o0 -e0 comando  # Unbuffered

# unbuffer (expect)
unbuffer comando

# En pipes: usar stdbuf para evitar buffering bloqueante
stdbuf -oL cmd1 | stdbuf -iL cmd2
```

---

## 18. Portabilidad: Bash vs POSIX sh vs Zsh/Fish

### 18.1 POSIX sh subset (portable)

```bash
#!/bin/sh
# Features disponibles en TODO sh POSIX:

# Variables, asignación
var=valor

# Parameter expansion básica
${var:-default}  ${var:=default}  ${var:?error}  ${var:+alt}
${#var}  ${var%pat}  ${var%%pat}  ${var#pat}  ${var##pat}

# Arrays: NO (use multiple variables or delimiter strings)

# Control flow: if, case, for, while, until
# Functions: name() { ... }  (no 'function' keyword, no local)

# Redirection: > >> < << <<< 2>&1 &> (no &> en POSIX estricto, usar 2>&1)

# Arithmetic: $(( )) (POSIX)
# Command substitution: $(cmd) (POSIX)
# Test: [ ] (POSIX)  --  [[ ]] NO es POSIX

# Arrays: NO
# Associative arrays: NO
# [[ ]]: NO
# local: NO (use subshell or global with prefix)
# declare/typeset: NO
# arrays: NO
# mapfile/readarray: NO
# process substitution <() >(): NO
# coproc: NO
# [[ ]] regex =~: NO
# brace expansion {a,b}: NO (but {1..10} in some)
```

### 18.2 Bashisms comunes a evitar en scripts POSIX

```bash
# ❌ Bash-only
[[ $var == pattern ]]
(( i++ ))
declare -a array
local var=value
function name() { }
source file
$'string with \n'
${var^^}  # case modification
${var//pat/repl}  # pattern replacement (all)
${var:offset:length}  # substring (but ${var:offset} works)
${var//pattern}  # remove all
${var/@/repl}  # first occurrence
${var//@/repl} # all occurrences
$'...'  # ANSI-C quoting
[[ =~ ]]  # regex
{1..10}  # brace expansion (numeric)
**      # globstar
mapfile/readarray
coproc
local -n  # nameref

# ✅ POSIX alternatives
# [[ $var = pattern ]]        # case en [ ]
# i=$((i+1))                  # arithmetic
# var=value; func() { ... }   # no local
# . file                      # POSIX source
# Use tr / awk / sed for case mod
# Use sed / awk for replace
# ${var#prefix} / ${var%suffix}  # substring
# awk / sed for regex
# for i in $(seq 1 10)        # brace expansion
# while IFS= read -r line     # mapfile
# functions for coproc logic
```

### 18.3 Zsh / Fish differences

| Feature | Bash | Zsh | Fish |
|---------|------|-----|------|
| Arrays | 1-indexed? No, 0-indexed | 1-indexed | Lists (1-indexed) |
| `[[ ]]` | ✅ | ✅ | ❌ (use `test`/`string match`) |
| `(( ))` | ✅ | ✅ | ✅ (math) |
| Arrays | ✅ | ✅ | Lists |
| Associative arrays | ✅ (4+) | ✅ | ✅ (maps) |
| Glob qualifiers | ❌ | ✅ `(*.txt.)` | ❌ |
| `**` globstar | ✅ (4+) | ✅ | ✅ |
| Process substitution | ✅ | ✅ | ❌ (use psub) |
| Coprocess | ✅ | ✅ | ❌ |
| Programmable completion | ✅ | ✅ | ✅ (native) |
| Syntax highlighting | ❌ (external) | ✅ (plugin) | ✅ (native) |
| Autosuggestions | ❌ (external) | ✅ (plugin) | ✅ (native) |

---

## 19. Seguridad: validación, sanitización, privilege separation

### 19.1 Validación de entrada

```bash
# Validar número entero
es_entero() {
    [[ $1 =~ ^-?[0-9]+$ ]]
}

# Validar IP
es_ip() {
    local ip=$1
    local regex='^([0-9]{1,3}\.){3}[0-9]{1,3}$'
    [[ $ip =~ $regex ]] || return 1
    IFS=. read -r a b c d <<< "$ip"
    [[ $a -le 255 && $b -le 255 && $c -le 255 && $d -le 255 ]]
}

# Validar email (básico)
es_email() {
    [[ $1 =~ ^[^@[:space:]]+@[^@[:space:]]+\.[^@[:space:]]+$ ]]
}

# Validar path seguro (no path traversal)
es_path_seguro() {
    local path=$1
    # Resuelve path absoluto
    local realpath=$(realpath -m "$path" 2>/dev/null) || return 1
    # Verifica que está dentro de directorio permitido
    [[ $realpath == /ruta/permitida/* ]] || return 1
}
```

### 19.2 Sanitización

```bash
# Escape para uso en regex
escape_regex() {
    sed 's/[][\.*^$()+?{|]/\\&/g' <<< "$1"
}

# Escape para SQL (básico - usar prepared statements en app)
escape_sql() {
    sed "s/'/''/g" <<< "$1"
}

# Escape para HTML
escape_html() {
    sed -e 's/&/\&amp;/g' -e 's/</\&lt;/g' -e 's/>/\&gt;/g' -e 's/"/\&quot;/g' -e "s/'/\&#39;/g" <<< "$1"
}

# Escape para shell (printf %q)
escape_shell() {
    printf '%q' "$1"
}
```

### 19.3 Command injection prevention

```bash
# ❌ PELIGROSO
eval "comando $user_input"
bash -c "comando $user_input"

# ✅ SEGURO: usar arrays y expansión correcta
cmd=(comando arg1 "$user_input")
"${cmd[@]}"

# ✅ Para comandos complejos: usar env + command -v
PATH=/usr/bin:/bin command -v "$cmd" >/dev/null && "$cmd" "$arg"

# ✅ Para input en regex: escape
regex=$(escape_regex "$user_input")
[[ $input =~ $regex ]]

# ✅ Para find -exec / xargs: usar -print0 / -0
find . -name "*$user_input*" -print0 | xargs -0 cmd
```

### 19.4 Path traversal prevention

```bash
# Resolver path de forma segura
resolver_path() {
    local base=$1
    local user_path=$2
    
    # Normalizar
    local resolved=$(realpath -m -- "$base/$user_path" 2>/dev/null) || return 1
    
    # Verificar que está dentro de base
    [[ $resolved == "$base"/* ]] || return 1
    
    echo "$resolved"
}
```

### 19.5 Privilege separation

```bash
# Dropear privilegios si root
dropear_privilegios() {
    if [[ $EUID -eq 0 ]]; then
        # Cambiar a usuario no privilegiado
        exec su -s /bin/bash -c "$0 $*" nobody
    fi
}

# O usar sudo para comandos específicos
ejecutar_como_usuario() {
    local user=$1
    shift
    sudo -u "$user" -- "$@"
}
```

---

## 20. Herramientas: ShellCheck, shfmt, bats, direnv

### 20.1 ShellCheck (ya cubierto en 16.2)

### 20.2 shfmt (ya cubierto en 16.3)

### 20.3 Bats (ya cubierto en 16.1)

### 20.2 Direnv (Environment management per directory)

```bash
# Instalar
# Ubuntu: sudo apt install direnv
# macOS: brew install direnv

# Configurar shell
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc

# .envrc en directorio del proyecto
cat > .envrc <<'EOF'
export PROJECT_ROOT=$(pwd)
export PATH=$PROJECT_ROOT/bin:$PATH
export ENV=development
layout python 3.11  # Si usas direnv + pyenv/virtualenv
EOF

# Permitir
direnv allow

# Ahora al entrar al directorio, variables se cargan automáticamente
```

### 20.2 Entrypoint / CLI frameworks

```bash
# argsparse (simple)
# https://github.com/step-/argsparse.sh

# getopts (builtin) - simple
while getopts "hvf:" opt; do
    case $opt in
        h) usage; exit 0 ;;
        v) VERBOSE=true ;;
        f) FILE=$OPTARG ;;
        *) usage; exit 1 ;;
    esac
done
shift $((OPTIND-1))

# Para CLI complejas: usar framework externo
# - argparse (python-style): https://github.com/nhoffman/argparse-bash
# - docopt: https://github.com/docopt/docopt.bash
```

---

## 21. Ejemplos prácticos explicados paso a paso

### 21.1 Ejemplo 1: Backup incremental con rsync y rotación

```bash
#!/usr/bin/env bash
# backup.sh - Backup incremental con rotación

set -euo pipefail
IFS=$'\n\t'

readonly SOURCE="/home/usuario/documentos"
readonly DEST="/mnt/backup/documentos"
readonly RETENTION_DAYS=30
readonly LOG_FILE="/var/log/backup.log"

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"; }

main() {
    log "Iniciando backup de $SOURCE -> $DEST"
    
    # Verificar origen
    [[ -d $SOURCE ]] || { log "ERROR: Origen $SOURCE no existe"; exit 1; }
    
    # Crear destino si no existe
    mkdir -p "$DEST"
    
    # Backup incremental con rsync
    # -a: archive, -h: human readable, --delete: borra en dest lo que no está en source
    # --link-dest: hardlink a backup anterior (incremental real)
    local latest_link=$(find "$DEST" -maxdepth 1 -type l -name 'latest' -printf '%l\n' 2>/dev/null || echo "")
    local dest_dir="$DEST/backup-$(date '+%Y%m%d-%H%M%S')"
    
    local rsync_opts=(-ah --delete --info=progress2)
    [[ -n $latest_link && -d $latest_link ]] && rsync_opts+=(--link-dest="$latest_link")
    
    log "Ejecutando rsync..."
    if rsync "${rsync_opts[@]}" "$SOURCE/" "$dest_dir/"; then
        log "Rsync completado exitosamente"
        
        # Actualizar symlink latest
        ln -sfn "$dest_dir" "$DEST/latest"
        
        # Rotación: borrar backups antiguos
        log "Rotando backups mayores a $RETENTION_DAYS días..."
        find "$DEST" -maxdepth 1 -type d -name 'backup-*' -mtime +$RETENTION_DAYS -exec rm -rf {} + 2>/dev/null || true
        
        log "Backup completado en $dest_dir"
    else
        log "ERROR: rsync falló"
        rm -rf "$dest_dir"
        exit 1
    fi
}

main "$@"
```

---

### 21.2 Ejemplo 2: Monitor de servicios con alertas

```bash
#!/usr/bin/env bash
# monitor.sh - Monitor de servicios systemd con alertas

set -euo pipefail

readonly SERVICES=(nginx postgresql redis docker)
readonly ALERT_WEBHOOK=""  # URL de Slack/Discord/Teams
readonly CHECK_INTERVAL=60
readonly MAX_FAILURES=3

declare -A failures

alert() {
    local msg=$1
    echo "ALERTA: $msg" >&2
    if [[ -n $ALERT_WEBHOOK ]]; then
        curl -s -X POST -H 'Content-Type: application/json' \
            -d "{\"text\":\"$msg\"}" "$ALERT_WEBHOOK" >/dev/null 2>&1 || true
    fi
}

check_service() {
    local service=$1
    if systemctl is-active --quiet "$service"; then
        failures[$service]=0
        return 0
    else
        ((failures[$service]++))
        return 1
    fi
}

main() {
    echo "Iniciando monitor de servicios: ${SERVICES[*]}"
    
    while true; do
        for service in "${SERVICES[@]}"; do
            if ! check_service "$service"; then
                if [[ ${failures[$service]} -eq $MAX_FAILURES ]]; then
                    alert "🔴 Servicio $service CAÍDO tras $MAX_FAILURES cheques fallidos"
                elif [[ ${failures[$service]} -eq 1 ]]; then
                    alert "🟡 Servicio $service reportado caído (intento 1)"
                fi
            elif [[ ${failures[$service]} -gt 0 ]]; then
                alert "🟢 Servicio $service RECUPERADO"
                failures[$service]=0
            fi
        done
        sleep $CHECK_INTERVAL
    done
}

# Manejo de señales
trap 'echo "Deteniendo monitor..."; exit 0' INT TERM

main "$@"
```

---

### 21.3 Ejemplo 3: Procesamiento masivo de logs con awk y paralelismo

```bash
#!/usr/bin/env bash
# procesar_logs.sh - Procesa logs de acceso web y genera reporte

set -euo pipefail

readonly LOG_DIR="/var/log/nginx"
readonly OUTPUT_DIR="/tmp/reportes_$(date +%Y%m%d)"
readonly TOP_N=100

mkdir -p "$OUTPUT_DIR"

# Función para procesar un archivo
procesar_log() {
    local archivo=$1
    local base=$(basename "$archivo" .log)
    local output="$OUTPUT_DIR/$base"
    
    # Top IPs
    awk '{print $1}' "$archivo" | sort | uniq -c | sort -rn | head -20 > "$output.top_ips.txt"
    
    # Top URLs
    awk '{print $7}' "$archivo" | sort | uniq -c | sort -rn | head -20 > "$output.top_urls.txt"
    
    # Status codes
    awk '{print $9}' "$archivo" | sort | uniq -c | sort -rn > "$output.status_codes.txt"
    
    # Bandwidth por IP
    awk '{print $1, $10}' "$archivo" | awk '{sum[$1]+=$2} END {for (ip in sum) print ip, sum[ip]}' | sort -k2 -rn | head -20 > "$output.bandwidth.txt"
    
    # Errores 4xx/5xx
    awk '$9 >= 400 {print $0}' "$archivo" | head -50 > "$output.errores.txt"
    
    echo "Procesado: $archivo -> $output"
}

export -f procesar_log

# Procesar en paralelo (usando xargs)
find "$LOG_DIR" -name "access*.log" -type f | \
    xargs -P $(nproc) -I {} bash -c 'procesar_log "$@"' _ {}

# Consolidar reportes
echo "=== RESUMEN CONSOLIDADO ===" > "$OUTPUT_DIR/resumen.txt"
echo "Fecha: $(date)" >> "$OUTPUT_DIR/resumen.txt"
echo "Archivos procesados: $(find "$LOG_DIR" -name "access*.log" | wc -l)" >> "$OUTPUT_DIR/resumen.txt"

# Top IPs global
cat "$OUTPUT_DIR"/*.top_ips.txt | awk '{sum[$2]+=$1} END {for (ip in sum) print sum[ip], ip}' | sort -rn | head -20 >> "$OUTPUT_DIR/resumen.txt"

echo "Reporte generado en: $OUTPUT_DIR"
```

---

## 22. Mini proyectos

### 22.1 Proyecto 1: Gestor de configuración dotfiles con stow

**Especificación:**
- Repositorio dotfiles con estructura: `bash/`, `vim/`, `git/`, `tmux/`, `ssh/`
- Script `install.sh` que usa `stow` para crear symlinks
- Backup automático de archivos existentes
- Perfiles por máquina (work, personal, server)
- Secrets gestionados con `pass` o `gpg`
- Hooks para post-install (fonts, plugins, completions)

---

### 22.2 Proyecto 2: Automatización de despliegue zero-downtime

**Especificación:**
- Blue/Green deployment para aplicación web
- Health checks pre/post deploy (HTTP, DB, cache)
- Rollback automático si health check falla
- Notificaciones (Slack, email, PagerDuty)
- Lock para evitar deployments concurrentes
- Audit log completo (quién, qué, cuándo, resultado)
- Soporte para rollback manual

---

### 22.3 Proyecto 3: Auditoría de seguridad automatizada (CIS/Lynis)

**Especificación:**
- Ejecuta Lynis/OpenSCAP/CIS-CAT
- Parsea resultados y genera reporte HTML/PDF
- Compara contra baseline anterior (diff)
- Filtra falsos positivos conocidos
- Integración con ticketing (Jira, GitHub Issues)
- Remediación automática opcional (con confirmación)
- Reportes de tendencias mensuales

---

## 23. Referencias oficiales y recursos

### 23.1 Documentación oficial

| Recurso | URL | Descripción |
|---------|-----|-------------|
| **GNU Bash Manual** | https://www.gnu.org/software/bash/manual/ | Referencia oficial completa |
| **Bash Reference Manual** | https://www.gnu.org/software/bash/manual/bash.html | HTML navegable |
| **Bash FAQ** | https://mywiki.wooledge.org/BashFAQ | Preguntas frecuentes expertas |
| **Bash Pitfalls** | https://mywiki.wooledge.org/BashPitfalls | Errores comunes |
| **Bash Guide** | https://mywiki.wooledge.org/BashGuide | Tutorial progresivo |
| **POSIX Shell Spec** | https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html | Estándar POSIX |

### 23.2 Libros recomendados

| Libro | Autor | Enfoque |
|-------|-------|---------|
| **The Linux Command Line** | William Shotts | Gratis online, completo |
| **Bash Cookbook** | Albing, Newham, Vossen | Recetas prácticas (O'Reilly) |
| **Learning the bash Shell** | Cameron Newham | Tutorial clásico (3rd ed) |
| **Advanced Bash-Scripting Guide** | Mendel Cooper | Referencia profunda (gratis) |
| **Effective Shell** | Dave Kerr | Moderno, mejores prácticas |

### 23.3 Recursos de aprendizaje

| Recurso | URL | Tipo |
|---------|-----|------|
| **Bash Hackers Wiki** | https://wiki.bash-hackers.org/ | Referencia técnica |
| **Greg's Wiki (wooledge)** | https://mywiki.wooledge.org/ | Mejores prácticas |
| **Explainshell** | https://explainshell.com/ | Explica comandos |
| **ShellCheck** | https://www.shellcheck.net/ | Análisis online |
| **Bash Academy** | https://guide.bash.academy/ | Tutorial interactivo |
| **Ryan's Tutorials** | https://ryanstutorials.net/bash-scripting-tutorial/ | Tutorial paso a paso |

### 23.4 Paquetes y herramientas esenciales

| Categoría | Herramientas |
|-----------|-------------|
| **Core** | `bash`, `coreutils`, `findutils`, `grep`, `sed`, `awk`, `make` |
| **Editors** | `vim`, `neovim`, `micro`, `nano` |
| **Terminal** | `tmux`, `screen`, `zellij`, `wezterm`, `alacritty`, `kitty` |
| **Prompt** | `starship`, `oh-my-posh`, `powerlevel10k` (zsh), `bash-powerline` |
| **Completion** | `bash-completion`, `fzf`, `skim`, `fzy` |
| **Navigation** | `zoxide`, `z`, `fasd`, `autojump`, `direnv` |
| **Testing** | `bats-core`, `shunit2`, `shellspec` |
| **Linting** | `shellcheck`, `shfmt`, `checkbashisms` |
| **Debugging** | `bashdb`, `xtrace`, `shellcheck` |
| **Parallel** | `parallel`, `xargs -P`, `sem` (GNU parallel) |
| **Monitoring** | `htop`, `btop`, `glances`, `atop`, `dstat` |
| **Files** | `fd`, `fzf`, `ripgrep (rg)`, `exa/eza`, `bat`, `delta` |
| **Network** | `curl`, `wget`, `httpie`, `jq`, `yq`, `xmlstarlet` |
| **Containers** | `docker`, `podman`, `buildah`, `skopeo`, `crictl` |
| **Cloud** | `awscli`, `azure-cli`, `gcloud`, `kubectl`, `helm`, `terraform` |

---

## Apéndice A: Referencia rápida Bash 5.2

### Variables especiales
```
$?        Exit status último comando
$$        PID shell actual
$!        PID último background
$#        Número de args posicionales
$@        Todos args (preserva quoting)
$*        Todos args (single string)
$0        Nombre script/función
$_        Último arg comando anterior
$LINENO   Línea actual
$BASH_SOURCE  Archivo actual
$FUNCNAME Array de nombres de funciones
$BASH_REMATCH  Regex matches
$PIPESTATUS  Array exit codes pipeline
$SECONDS   Segundos desde inicio shell
$RANDOM    Random 0-32767
$EPOCHSECONDS  Unix timestamp (Bash 5+)
$EPOCHREALTIME Float timestamp (Bash 5+)
```

### Opciones `set`
```
-e  errexit        Exit on error
-u  nounset        Error on unset var
-f  noglob         Disable globbing
-x  xtrace         Debug trace
-o pipefail        Pipeline fails on any error
-o noclobber       Prevent > overwrite
-o errexit         Same as -e
-o nounset         Same as -u
```

### `shopt` opciones clave
```
shopt -s extglob       # Extended glob patterns
shopt -s globstar      # ** recursive
shopt -s nocaseglob    # Case-insensitive glob
shopt -s dotglob       # Include hidden in *
shopt -s histappend    # Append history
shopt -s cmdhist       # Multi-line commands in history
shopt -s direxpand     # Expand vars in completion
shopt -s autocd        # cd without cd command
shopt -s cdspell       # Fix cd typos
shopt -s checkwinsize  # Update LINES/COLUMNS
```

### Redirección
```
> file       stdout overwrite
>> file      stdout append
< file       stdin
2> file      stderr
&> file      stdout+stderr
2>&1         stderr to stdout
< file       stdin from file
<< EOF       here-doc
<<< string   here-string
exec 3< file  open fd 3 for reading
exec 4> file  open fd 4 for writing
```

### Job control
```
cmd &           background
jobs            list jobs
fg %1           foreground job 1
bg %1           background job 1
kill %1         kill job 1
wait            wait all
wait %1         wait job 1
wait -n         wait any (Bash 5.1+)
disown %1       remove from job table
```

### Signals
```
trap 'cmd' SIGNAL   # Trap signal
trap '' SIGNAL      # Ignore signal
trap - SIGNAL       # Reset signal
trap -p             # List traps
trap 'cmd' EXIT     # On exit
trap 'cmd' ERR      # On error (with set -e)
trap 'cmd' INT TERM # Multiple signals
```

---

## Apéndice B: Checklist de revisión de scripts Bash

- [ ] `#!/usr/bin/env bash` (o `#!/bin/bash`) shebang correcto
- [ ] `set -euo pipefail` al inicio
- [ ] `IFS=$'\n\t'` para IFS seguro
- [ ] `shellcheck -x script.sh` pasa sin errores
- [ ] `shfmt -d script.sh` sin cambios (formato correcto)
- [ ] `bats tests/` tests pasan
- [ ] Variables entre comillas: `"$var"` `"$@"` `"${array[@]}"`
- [ ] `[[ ]]` en lugar de `[ ]` para tests
- [ ] `(( ))` para aritmética
- [ ] `local` en funciones para variables
- [ ] `trap cleanup EXIT` para limpieza
- [ ] `trap 'exit 130' INT TERM` para señales
- [ ] No `eval` con input usuario
- [ ] No `bash -c` con input usuario
- [ ] Arrays para comandos: `cmd=(cmd arg1 "$var")`; `"${cmd[@]}"`
- [ ] `mktemp` / `mktemp -d` para archivos temporales
- [ ] `trap 'rm -f "$tmpfile"' EXIT` para cleanup
- [ ] `readonly` para constantes
- [ ] `declare -A` para associative arrays
- [ ] `mapfile -t` para leer archivos a array
- [ ] `printf` en lugar de `echo -e` para portabilidad
- [ ] `command -v` en lugar de `which`
- [ ] `realpath` / `readlink -f` para paths absolutos
- [ ] Validación de entrada en funciones
- [ ] `usage()` function con ayuda
- [ ] `getopts` o framework para parsing args
- [ ] Logs a stderr (`>&2`) para errores
- [ ] Exit codes significativos (0=ok, 1=error general, 2=uso incorrecto, etc.)
- [ ] Comentarios explicando lógica compleja
- [ ] Funciones pequeñas, una responsabilidad
- [ ] No hardcodear paths (usar variables/config)

---

*Fin de la Guía Completa de Bash*  
**Versión:** 1.0 (noviembre 2026)  
**Versión objetivo:** Bash 5.2+ (GNU Bash)  
**Licencia:** Material educativo independiente. Consultar licencias de herramientas referenciadas.