![Logotipo de PowerShell](https://raw.githubusercontent.com/PowerShell/PowerShell/master/assets/ps_black_64.svg)

# Guía completa de PowerShell

**Versión objetivo:** PowerShell 7.4 (LTS) / PowerShell 7.5 (preview)  
**Fecha de referencia:** 18 de noviembre de 2026  
**Nivel:** progresivo, desde fundamentos hasta automatización enterprise y DevOps  
**Propósito:** material de estudio y consulta técnica para automatizar, administrar y construir herramientas multiplataforma con PowerShell.

> PowerShell 7.4 (LTS, noviembre 2023) es la versión de soporte largo actual (hasta noviembre 2026). PowerShell 7.5 (preview 2024) añade mejoras en `PSResourceGet`, `Microsoft.PowerShell.PSResource.Get`, performance, y compatibilidad .NET 8. PowerShell Core (6+) es multiplataforma (Windows, Linux, macOS), a diferencia de Windows PowerShell 5.1 (solo Windows, legacy). La imagen enlazada es el logotipo oficial de PowerShell; su visualización depende del visor Markdown.

## Índice

1. [Fundamentos y características de PowerShell](#1-fundamentos-y-características-de-powershell)
2. [Instalación, toolchain y perfiles](#2-instalación-toolchain-y-perfiles)
3. [Sintaxis y semántica fundamentales](#3-sintaxis-y-semántica-fundamentales)
4. [Sistema de tipos y objetos .NET](#4-sistema-de-tipos-y-objetos-net)
5. [Variables, operadores y expresiones](#5-variables-operadores-y-expresiones)
6. [Control de flujo](#6-control-de-flujo)
7. [Funciones, scripts y módulos](#7-funciones-scripts-y-módulos)
8. [Pipeline: el corazón de PowerShell](#8-pipeline-el-corazón-de-powershell)
9. [Manejo de errores y debugging](#9-manejo-de-errores-y-debugging)
10. [Remoting y administración remota](#10-remoting-y-administración-remota)
11. [Trabajo con archivos, registro, certificados](#11-trabajo-con-archivos-registro-certificados)
12. [PowerShell para DevOps: CI/CD, IaC, contenedores](#12-powershell-para-devops-cicd-iac-contenedores)
13. [Testing: Pester, PSScriptAnalyzer](#13-testing-pester-psscriptanalyzer)
14. [Performance, profiling y mejores prácticas](#14-performance-profiling-y-mejores-prácticas)
15. [Seguridad: JEA, firma de scripts, AppLocker](#15-seguridad-jea-firma-de-scripts-applocker)
16. [PowerShell 7+ vs Windows PowerShell 5.1](#16-powershell-7-vs-windows-powershell-51)
17. [Herramientas: VS Code, POSH-Git, Oh My Posh, Terminal](#17-herramientas-vs-code-posh-git-oh-my-posh-terminal)
18. [Ejemplos prácticos explicados paso a paso](#18-ejemplos-prácticos-explicados-paso-a-paso)
19. [Mini proyectos](#19-mini-proyectos)
20. [Referencias oficiales y recursos](#20-referencias-oficiales-y-recursos)

---

## 1. Fundamentos y características de PowerShell

### 1.1 Qué es PowerShell y filosofía

PowerShell es un **shell de línea de comandos** y **lenguaje de scripting** orientado a objetos, construido sobre .NET, diseñado por **Jeffrey Snover** (2006) para automatizar la administración de sistemas. Sus pilares:

| Principio | Descripción |
|-----------|-------------|
| **Object pipeline** | Los comandos pasan **objetos .NET** (no texto), permitiendo manipulación rica sin parsing |
| **Cmdlets** | Comandos estandarizados `Verbo-Sustantivo` (`Get-Process`, `Set-Item`, `New-Item`) |
| **Providers** | Acceso unificado a almacenes: `FileSystem`, `Registry`, `Certificate`, `Variable`, `Function`, `Alias`, `Environment`, `WSMan` |
| **Descubribilidad** | `Get-Command`, `Get-Help`, `Get-Member`, tab completion, `Show-Command` |
| **Composición** | Pipeline, `Where-Object`, `Select-Object`, `Sort-Object`, `Group-Object`, `Measure-Object` |
| **Remoting nativo** | WinRM/WS-Man, SSH, sesiones persistentes, `Enter-PSSession`, `Invoke-Command` |
| **Multiplataforma** | PowerShell 7+ corre en Windows, Linux, macOS, ARM (PowerShell Core) |

### 1.2 Historia y versiones

| Año | Versión | Hitos clave |
|-----|---------|-------------|
| **2006** | PowerShell 1.0 | Primer release (Windows), Monad |
| **2009** | PowerShell 2.0 | Remoting, background jobs, modules, ISE, CTP |
| **2012** | PowerShell 3.0 | WMI/CIM, workflows, scheduled jobs, ISE mejorado |
| **2013** | PowerShell 4.0 | DSC (Desired State Configuration), `Save-Help` |
| **2016** | PowerShell 5.0 | Classes, enums, `using module`, OneGet/PackageManagement, `ConvertFrom-String` |
| **2016** | PowerShell 5.1 | Última versión **Windows PowerShell** (solo Windows, .NET Framework) |
| **2018** | **PowerShell Core 6.0** | **Multiplataforma**, .NET Core, open source (GitHub) |
| **2020** | PowerShell 7.0 | .NET Core 3.1, LTS, compatibilidad 5.1 mejorada, `ForEach-Object -Parallel` |
| **2021** | PowerShell 7.2 | .NET 6 (LTS), `Invoke-RestMethod` improvements, `PSResourceGet` preview |
| **2022** | PowerShell 7.3 | .NET 7, `Get-Error`, `Set-Error`, mejoras `PSResourceGet` |
| **2023** | **PowerShell 7.4 (LTS)** | .NET 8 (LTS), `PSResourceGet` GA, `Microsoft.PowerShell.PSResource.Get`, mejoras performance, `Get-Uptime` |
| **2024** | PowerShell 7.5 (preview) | .NET 9 preview, mejoras `PSResourceGet`, `Get-Command` syntax highlighting |

> **Recomendación 2026:** Usar **PowerShell 7.4 LTS** para producción. Windows PowerShell 5.1 solo para compatibilidad legacy (módulos antiguos, DSC v1).

### 1.3 Características clave modernas

| Característica | Descripción |
|----------------|-------------|
| **Pipeline de objetos** | `Get-Process | Where-Object CPU -gt 100 | Select-Object Name, CPU` |
| **Tipado fuerte opcional** | `[int]`, `[string[]]`, `[System.Collections.Generic.List[string]]`, type accelerators |
| **Paralelismo** | `ForEach-Object -Parallel`, `Start-ThreadJob`, `Invoke-Command -Parallel` |
| **Módulos modernos** | `PSResourceGet` (reemplaza `Install-Module`), `Publish-PSResource`, repositorios |
| **Clases y enums** | `class`, `enum`, `interface`, `hidden`, `static`, `property` validation |
| **Error handling moderno** | `try/catch/finally`, `trap`, `$ErrorActionPreference`, `ErrorRecord`, `$?`, `$LASTEXITCODE` |
| **JSON/REST nativo** | `ConvertTo-Json`, `ConvertFrom-Json`, `Invoke-RestMethod`, `Invoke-WebRequest` |
| **Cross-platform** | Mismo script corre en Windows/Linux/macOS (con careos de paths, providers) |

---

## 2. Instalación, toolchain y perfiles

### 2.1 Instalación por SO

```bash
# Windows (winget / chocolatey / scoop / MSI)
winget install Microsoft.PowerShell
# o
choco install powershell-core
# o
scoop install pwsh

# Linux (Ubuntu/Debian/Fedora/Arch)
# Ubuntu 22.04+
sudo apt update && sudo apt install -y powershell
# O Microsoft repo (versiones más nuevas)
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt update && sudo apt install -y powershell

# macOS (Homebrew)
brew install --cask powershell
# O: brew install powershell/tap/powershell

# Verificar
pwsh --version
# PowerShell 7.4.0
```

### 2.2 Perfiles de configuración (`$PROFILE`)

```powershell
# Ver ubicaciones
$PROFILE
$PROFILE.AllUsersAllHosts
$PROFILE.AllUsersCurrentHost
$PROFILE.CurrentUserAllHosts
$PROFILE.CurrentUserCurrentHost

# Crear/editar perfil personal
if (!(Test-Path $PROFILE.CurrentUserCurrentHost)) {
    New-Item -Type File -Path $PROFILE.CurrentUserCurrentHost -Force
}
code $PROFILE.CurrentUserCurrentHost  # VS Code
# o: notepad $PROFILE.CurrentUserCurrentHost
```

**Ejemplo `$PROFILE` moderno:**

```powershell
# Módulos útiles
Import-Module PSReadLine
Import-Module posh-git
Import-Module oh-my-posh
Import-Module Terminal-Icons

# PSReadLine config (mejor línea de comandos)
Set-PSReadLineOption -PredictionSource HistoryAndPlugin
Set-PSReadLineOption -PredictionViewStyle ListView
Set-PSReadLineKeyHandler -Key "Ctrl+Space" -Function MenuComplete
Set-PSReadLineKeyHandler -Key "UpArrow" -Function HistorySearchBackward
Set-PSReadLineKeyHandler -Key "DownArrow" -Function HistorySearchForward

# Oh My Posh theme
oh-my-posh init pwsh --config "$env:POSH_THEMES_PATH/janded.omp.json" | Invoke-Expression

# Aliases útiles
Set-Alias -Name g -Value git
Set-Alias -Name k -Value kubectl
Set-Alias -Name d -Value docker
Set-Alias -Name tf -Value terraform
Set-Alias -Name pwsh -Value pwsh

# Funciones helper
function ll { Get-ChildItem -Force }
function .. { Set-Location .. }
function ... { Set-Location ../.. }

# Prompt personalizado (si no usas Oh My Posh)
function prompt {
    $loc = (Get-Location).Path.Replace($HOME, '~')
    Write-Host "[$loc] " -NoNewline -ForegroundColor Cyan
    return "> "
}

# Variables de entorno persistentes
$env:EDITOR = "code"
$env:VISUAL = "code"
$env:DOTNET_CLI_TELEMETRY_OPTOUT = "1"
```

### 2.3 PSReadLine (mejora línea de comandos)

```powershell
# Instalar (incluido en 7.4+)
Install-Module -Name PSReadLine -Force -AllowClobber

# Configuración recomendada
Set-PSReadLineOption -EditMode Emacs
Set-PSReadLineOption -BellStyle None
Set-PSReadLineOption -Colors @{
    Command = "Green"
    Parameter = "Cyan"
    String = "Yellow"
    Number = "Magenta"
    Operator = "Gray"
    Variable = "Blue"
}
Set-PSReadLineOption -ShowToolTips
Set-PSReadLineOption -HistorySaveStyle SaveIncrementally
```

### 2.4 Oh My Posh + Terminal Icons (prompt bonito)

```powershell
# Instalar
Install-Module -Name oh-my-posh -Scope CurrentUser
Install-Module -Name Terminal-Icons -Scope CurrentUser

# Fuentes Nerd Font requeridas (JetBrainsMono Nerd Font, MesloLGS NF, etc.)
# Windows: winget install JetBrains.JetBrainsMono
# Linux/macOS: descargar de nerdfonts.com

# Tema
oh-my-posh init pwsh --config "$env:POSH_THEMES_PATH/janded.omp.json" | Invoke-Expression
# O tema personalizado
```

### 2.5 Windows Terminal (recomendado)

```json
// settings.json (PowerShell profile)
{
    "profiles": {
        "list": [
            {
                "guid": "{574e775e-4f2a-5b96-ac0e-a2962a402336}",
                "name": "PowerShell 7.4",
                "commandline": "pwsh.exe",
                "fontFace": "JetBrainsMono Nerd Font",
                "fontSize": 11,
                "colorScheme": "One Half Dark",
                "startingDirectory": "%USERPROFILE%",
                "icon": "ms-appx:///ProfileIcons/{574e775e-4f2a-5b96-ac0e-a2962a402336}.png"
            }
        ]
    },
    "schemes": [
        {
            "name": "One Half Dark",
            "background": "#282C34",
            "foreground": "#DCDFE4",
            "black": "#282C34",
            "red": "#E06C75",
            "green": "#98C379",
            "yellow": "#E5C07B",
            "blue": "#61AFEF",
            "purple": "#C678DD",
            "cyan": "#56B6C2",
            "white": "#DCDFE4",
            "brightBlack": "#5A5A5A",
            "brightRed": "#E06C75",
            "brightGreen": "#98C379",
            "brightYellow": "#E5C07B",
            "brightBlue": "#61AFEF",
            "brightPurple": "#C678DD",
            "brightCyan": "#56B6C2",
            "brightWhite": "#FFFFFF"
        }
    ]
}
```

---

## 3. Sintaxis y semántica fundamentales

### 3.1 Hola mundo

```powershell
# Archivo: hola.ps1
Write-Host "¡Hola, PowerShell!"
```

```bash
pwsh hola.ps1
# O en consola:
Write-Host "¡Hola, PowerShell!"
```

### 3.2 Cmdlets: Verbo-Sustantivo

```powershell
# Patrón: Verbo-Sustantivo (pascal case)
Get-Process
Get-Service
Get-ChildItem
Set-Location
New-Item
Remove-Item
Copy-Item
Move-Item
Rename-Item

# Aliases comunes
# gci = Get-ChildItem
# ls = Get-ChildItem
# dir = Get-ChildItem
# cd = Set-Location
# pwd = Get-Location
# cp = Copy-Item
# mv = Move-Item
# rm = Remove-Item
# cat = Get-Content
# echo = Write-Output
```

### 3.3 Parámetros: named, positional, switch, dynamic

```powershell
# Named parameters (recomendado)
Get-ChildItem -Path C:\Temp -Recurse -Filter *.log

# Positional (primeros parámetros)
Get-ChildItem C:\Temp *.log

# Switch parameters (boolean flags)
Get-ChildItem -Recurse -Force

# Common parameters (todos los cmdlets)
-Verbose -Debug -ErrorAction -ErrorVariable -OutVariable -OutBuffer -PipelineVariable -InformationAction -InformationVariable
```

### 3.4 Comentarios

```powershell
# Comentario de línea

<#
Comentario de bloque
Multilínea
#>

# Comment-based help (para funciones/scripts)
<#
.SYNOPSIS
    Breve descripción
.DESCRIPTION
    Descripción detallada
.PARAMETER Nombre
    Descripción del parámetro
.EXAMPLE
    Ejemplo de uso
.INPUTS
    Tipos de entrada
.OUTPUTS
    Tipos de salida
.NOTES
    Notas adicionales
.LINK
    URL relacionada
#>
```

### 3.5 Variables y asignación

```powershell
# Asignación
$variable = "valor"
$numero = 42
$array = 1, 2, 3
$hash = @{ clave = "valor"; otra = 42 }

# Tipado explícito (opcional)
[int]$edad = 30
[string[]]$nombres = "Ana", "Bob"
[hashtable]$config = @{ debug = $true; puerto = 8080 }

# Variable special
$_          # Objeto actual en pipeline
$?          # True si último comando exitoso
$LASTEXITCODE  # Exit code de último proceso nativo
$PSVersionTable  # Info de versión
$PID        # Process ID actual
$HOME       # Directorio home
$PSScriptRoot  # Directorio del script actual
$args       # Argumentos de función/script (positional)
```

### 3.6 Comillas y expansión

```powershell
# Comillas dobles: expande variables y expresiones
$nombre = "Mundo"
"Hola $nombre"           # Hola Mundo
"Hola $($nombre.ToUpper())"  # Hola MUNDO
"2 + 2 = $(2+2)"         # 2 + 2 = 4

# Comillas simples: literal (no expande)
'Hola $nombre'           # Hola $nombre

# Here-strings (multilínea)
@"
Línea 1: $nombre
Línea 2: $(Get-Date)
"@

@'
Literal: $nombre
No expande
'@
```

---

## 4. Sistema de tipos y objetos .NET

### 4.1 Todo es objeto .NET

```powershell
"Hola".GetType()          # System.String
(123).GetType()           # System.Int32
(Get-Process).GetType()   # System.Diagnostics.Process

# Métodos y propiedades
"hola".Length             # 4
"hola".ToUpper()          # HOLA
(Get-Date).AddDays(7)     # Fecha + 7 días

# Pipeline pasa objetos (no texto)
Get-Process | Where-Object CPU -gt 100 | Select-Object Name, CPU, Id
```

### 4.2 Type Accelerators (aceleradores de tipo)

```powershell
# Comunes
[int]       [string]    [bool]      [double]    [decimal]
[datetime]  [xml]       [regex]     [scriptblock] [hashtable]
[pscustomobject]  [ordered]  [byte[]]  [char[]]  [string[]]
[System.Collections.Generic.List[string]]
[System.Collections.Generic.Dictionary[string,object]]

# Uso
[int]$x = "42"        # Cast
[datetime]"2024-01-15"
[regex]"^\d+$"
$lista = [System.Collections.Generic.List[string]]::new()
$lista.Add("item")
```

### 4.3 Constructores y static members

```powershell
# New-Object (legacy)
$lista = New-Object System.Collections.Generic.List[string]

# ::new() (moderno, más rápido)
$lista = [System.Collections.Generic.List[string]]::new()
$dict = [System.Collections.Generic.Dictionary[string,int]]::new()

# Static members
[Math]::PI
[Math]::Sqrt(16)
[Environment]::GetFolderPath("Desktop")
[System.IO.Path]::Combine("C:\Users", "Documentos")
```

### 4.4 PSCustomObject y hashtables

```powershell
# PSCustomObject (objeto con propiedades definidas)
$usuario = [pscustomobject]@{
    Nombre = "Ana"
    Edad = 30
    Activo = $true
    Tags = @("admin", "developer")
}

# Ordered hashtable (mantiene orden)
$ordenado = [ordered]@{
    Primero = 1
    Segundo = 2
}

# Acceso
$usuario.Nombre
$usuario.Edad
$usuario | Select-Object Nombre, Edad
```

### 4.5 Type conversion y casting

```powershell
# Implícito (PowerShell intenta convertir)
"42" -as [int]        # 42 (int)
"true" -as [bool]     # True

# Explícito
[int]"42"
[DateTime]"2024-01-15"
[xml]"<root><item>valor</item></root>"

# -as (safe cast, retorna null si falla)
"no-numero" -as [int]  # $null
```

---

## 5. Variables, operadores y expresiones

### 5.1 Operadores aritméticos

```powershell
+  -  *  /  %        # Módulo
+  -                 # Unarios
++  --               # Incremento/decremento (prefijo y postfijo)
```

### 5.2 Operadores de comparación

```powershell
# Case-insensitive (default)
-eq  -ne  -gt  -ge  -lt  -le
-like  -notlike       # Wildcard (* ?)
-match  -notmatch     # Regex
-contains  -notcontains
-in  -notin

# Case-sensitive (prefijo c)
-ceq  -cne  -cgt  -cge  -clt  -cle
-clike  -cnotmatch

# Explícitamente case-insensitive (prefijo i)
-ieq  -ine
```

### 5.3 Operadores lógicos

```powershell
-and  -or  -xor  -not  (!)
```

### 5.4 Operadores de asignación

```powershell
=  +=  -=  *=  /=  %=  ++  --
```

### 5.5 Operadores especiales

```powershell
# Range
1..10              # 1 2 3 4 5 6 7 8 9 10
'a'..'f'           # a b c d e f

# Format operator
"{0:C}" -f 1234.56  # $1,234.56
"{0:N2}" -f 1234.5  # 1,234.50

# Subexpression
"Procesos: $(Get-Process).Count"

# Pipeline variable
Get-Process | ForEach-Object { $_.Name }
```

### 5.6 Redirección y output streams

```powershell
# Streams: 1=Success, 2=Error, 3=Warning, 4=Verbose, 5=Debug, 6=Information
comando 2>&1           # Redirige error a success
comando 2>$null        # Suprime errores
comando 3>&1           # Warning a success
comando *> archivo.log # Todos los streams a archivo
comando 5>debug.log    # Debug a archivo
```

---

## 6. Control de flujo

### 6.1 `if` / `elseif` / `else`

```powershell
if ($condicion) {
    # ...
} elseif ($otra) {
    # ...
} else {
    # ...
}

# If como expresión (asignación)
$resultado = if ($x -gt 0) { "positivo" } else { "negativo o cero" }
```

### 6.2 `switch` (potente, regex, wildcard, scriptblock)

```powershell
switch ($valor) {
    1 { "Uno" }
    2 { "Dos" }
    3 { "Tres" }
    Default { "Otro" }
}

# Regex
switch -Regex ($texto) {
    "^\d+$" { "Solo números" }
    "^\w+@\w+\.\w+$" { "Email" }
    Default { "Otro" }
}

# Wildcard
switch -Wildcard ($archivo) {
    "*.ps1" { "Script PowerShell" }
    "*.txt" { "Texto" }
    "*.json" { "JSON" }
    Default { "Otro" }
}

# Scriptblock (condición compleja)
switch ($numero) {
    { $_ -gt 100 } { "Grande" }
    { $_ -gt 50 }  { "Mediano" }
    { $_ -gt 0 }   { "Pequeño" }
    Default        { "Cero o negativo" }
}

# File (procesa archivo línea por línea)
switch -File "archivo.txt" {
    "ERROR:" { "Línea de error: $_" }
    "WARN:"  { "Advertencia: $_" }
}
```

### 6.3 Bucles

```powershell
# for
for ($i = 0; $i -lt 10; $i++) { $i }

# foreach (enumerable)
foreach ($item in $coleccion) { $item }

# while
while ($condicion) { }

# do-while / do-until
do { } while ($condicion)
do { } until ($condicion)

# Break / Continue con labels
:exterior for ($i=0; $i -lt 3; $i++) {
    for ($j=0; $j -lt 3; $j++) {
        if ($i -eq 1 -and $j -eq 1) { break exterior }
    }
}
```

---

## 7. Funciones, scripts y módulos

### 7.1 Funciones básicas

```powershell
function Saludar {
    param(
        [Parameter(Mandatory=$true)]
        [string]$Nombre,
        
        [string]$Saludo = "Hola",
        
        [switch]$Formal
    )
    
    if ($Formal) {
        "$Saludo, estimado $Nombre"
    } else {
        "$Saludo, $Nombre!"
    }
}

# Uso
Saludar -Nombre "Ana"
Saludar "Ana" -Formal
Saludar -Nombre "Bob" -Saludo "Buenos días"
```

### 7.2 Parámetros avanzados

```powershell
function Procesar-Archivo {
    [CmdletBinding(DefaultParameterSetName='PorRuta')]
    param(
        [Parameter(
            Mandatory=$true,
            Position=0,
            ParameterSetName='PorRuta',
            ValueFromPipeline=$true,
            ValueFromPipelineByPropertyName=$true
        )]
        [ValidateNotNullOrEmpty()]
        [string]$Ruta,
        
        [Parameter(ParameterSetName='PorContenido')]
        [string]$Contenido,
        
        [ValidateSet('UTF8', 'ASCII', 'Unicode')]
        [string]$Encoding = 'UTF8',
        
        [switch]$Forzar
    )
    
    # Lógica...
}
```

### 7.3 Funciones avanzadas: begin/process/end

```powershell
function Filtrar-Pares {
    [CmdletBinding()]
    param(
        [Parameter(ValueFromPipeline=$true)]
        [int[]]$Numeros
    )
    
    begin {
        $contador = 0
    }
    
    process {
        foreach ($n in $Numeros) {
            if ($n % 2 -eq 0) {
                $contador++
                Write-Output $n
            }
        }
    }
    
    end {
        Write-Verbose "Total pares: $contador"
    }
}

1..10 | Filtrar-Pares -Verbose
```

### 7.4 Dynamic Parameters (parámetros dinámicos)

```powershell
function Obtener-Config {
    [CmdletBinding()]
    param()
    
    DynamicParam {
        $paramDict = New-Object System.Management.Automation.RuntimeDefinedParameterDictionary
        $attr = New-Object System.Management.Automation.ParameterAttribute
        $attr.Mandatory = $false
        $attrCollection = New-Object System.Collections.ObjectModel.Collection[Attribute]
        $attrCollection.Add($attr)
        $paramDict.Add("OpcionDinamica", (New-Object System.Management.Automation.RuntimeDefinedParameter("OpcionDinamica", [string], $attrCollection)))
        return $paramDict
    }
    
    process {
        if ($PSBoundParameters.ContainsKey("OpcionDinamica")) {
            "Opción: $($PSBoundParameters.OpcionDinamica)"
        }
    }
}
```

### 7.5 Scripts (`.ps1`)

```powershell
# script.ps1
param(
    [string]$Entorno = "dev",
    [switch]$Verbose
)

# Requiere elevation
#Requires -RunAsAdministrator

# Requiere versión
#Requires -Version 7.0

# Requiere módulo
#Requires -Modules @{ ModuleName = "PSReadLine"; ModuleVersion = "2.3.0" }

Write-Host "Entorno: $Entorno"
```

### 7.6 Módulos (`.psm1` + `.psd1`)

```
MiModulo/
├── MiModulo.psd1          # Manifest (metadatos)
├── MiModulo.psm1          # Código principal
├── Public/                # Funciones exportadas
│   ├── Get-Algo.ps1
│   └── Set-Algo.ps1
├── Private/               # Funciones internas
│   └── Helper.ps1
└── Tests/
    └── MiModulo.Tests.ps1
```

**MiModulo.psd1:**
```powershell
@{
    RootModule = 'MiModulo.psm1'
    ModuleVersion = '1.0.0'
    GUID = '12345678-1234-1234-1234-123456789012'
    Author = 'Tu Nombre'
    Description = 'Descripción del módulo'
    PowerShellVersion = '7.0'
    CompatiblePSEditions = @('Core')
    FunctionsToExport = @('Get-Algo', 'Set-Algo')
    CmdletsToExport = @()
    VariablesToExport = @()
    AliasesToExport = @()
    PrivateData = @{
        PSData = @{
            Tags = @('automation', 'devops')
            LicenseUri = 'MIT'
            ProjectUri = 'https://github.com/usuario/MiModulo'
        }
    }
}
```

**MiModulo.psm1:**
```powershell
# Dot-source public functions
$public = @(Get-ChildItem $PSScriptRoot\Public\*.ps1)
foreach ($file in $public) { . $file.FullName }

# Dot-source private functions
$private = @(Get-ChildItem $PSScriptRoot\Private\*.ps1)
foreach ($file in $private) { . $file.FullName }

Export-ModuleMember -Function Get-Algo, Set-Algo
```

### 7.7 Clases y Enums (PowerShell 5+)

```powershell
enum Prioridad {
    Baja = 1
    Media = 2
    Alta = 3
    Critica = 4
}

class Tarea {
    [string]$Titulo
    [Prioridad]$Prioridad
    [datetime]$FechaCreacion
    [bool]$Completada = $false
    
    Tarea([string]$titulo, [Prioridad]$prioridad) {
        $this.Titulo = $titulo
        $this.Prioridad = $prioridad
        $this.FechaCreacion = Get-Date
    }
    
    [void] Completar() {
        $this.Completada = $true
    }
    
    [string] ToString() {
        "[$this.Prioridad] $this.Titulo - $($this.Completada ? '✓' : '✗')"
    }
    
    static [Tarea] CrearRapida([string]$titulo) {
        return [Tarea]::new($titulo, [Prioridad]::Media)
    }
}

# Uso
$t = [Tarea]::new("Revisar código", [Prioridad]::Alta)
$t.Completar()
$t.ToString()
```

---

## 8. Pipeline: el corazón de PowerShell

### 8.1 Conceptos fundamentales

```powershell
# Pipeline: comando1 | comando2 | comando3
# Objetos fluyen de izquierda a derecha

Get-Process | 
Where-Object { $_.CPU -gt 100 } | 
Select-Object Name, CPU, Id | 
Sort-Object CPU -Descending | 
Format-Table -AutoSize
```

### 8.2 Cmdlets de pipeline esenciales

| Cmdlet | Alias | Función |
|--------|-------|---------|
| `Where-Object` | `?`, `where` | Filtro |
| `Select-Object` | `select` | Proyección (propiedades) |
| `Sort-Object` | `sort` | Ordenación |
| `Group-Object` | `group` | Agrupación |
| `Measure-Object` | `measure` | Estadísticas (Count, Sum, Avg, Min, Max) |
| `ForEach-Object` | `%`, `foreach` | Iteración |
| `Tee-Object` | `tee` | Bifurca pipeline (output + variable) |
| `Out-Object` | - | Output final (Format-Table, Format-List, Out-GridView, Out-File) |

### 8.3 Ejemplos de pipeline

```powershell
# Top 10 procesos por CPU
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Name, CPU, Id

# Servicios detenidos que deberían estar corriendo
Get-Service | Where-Object { $_.Status -eq 'Stopped' -and $_.StartType -eq 'Automatic' } | Start-Service -WhatIf

# Archivos grandes (>100MB) en directorio
Get-ChildItem -Recurse -File | Where-Object Length -gt 100MB | Sort-Object Length -Descending | Select-Object -First 20 FullName, Length

# Agrupar procesos por nombre
Get-Process | Group-Object Name | Sort-Object Count -Descending | Select-Object -First 10 Name, Count

# Estadísticas de CPU
Get-Process | Measure-Object CPU -Sum -Average -Maximum -Minimum
```

### 8.3 `ForEach-Object -Parallel` (PowerShell 7+)

```powershell
# Paralelismo en pipeline (usar con cuidado: overhead)
1..100 | ForEach-Object -Parallel {
    Start-Sleep -Milliseconds 10
    $_ * 2
} -ThrottleLimit 10

# Con scriptblock complejo
$urls = @("https://api1.com", "https://api2.com", "https://api3.com")
$urls | ForEach-Object -Parallel {
    $response = Invoke-RestMethod -Uri $_ -TimeoutSec 10
    [pscustomobject]@{ Url = $_; Status = $response.status }
} -ThrottleLimit 5
```

### 8.4 `Group-Object` y `Measure-Object`

```powershell
# Contar extensiones de archivo
Get-ChildItem -Recurse -File | Group-Object Extension | Sort-Object Count -Descending

# Estadísticas numéricas
Get-Process | Measure-Object CPU -Sum -Average -Maximum -Minimum
Get-ChildItem -File | Measure-Object Length -Sum -Average
```

---

## 9. Manejo de errores y debugging

### 9.1 Tipos de errores

```powershell
# Terminating errors (exceptions) - pueden ser caught
Throw "Error grave"
1/0  # DivideByZeroException

# Non-terminating errors - no detienen pipeline, van a $Error
Get-Item "noexiste.txt"  # Error no terminante
```

### 9.2 `$ErrorActionPreference` y `-ErrorAction`

```powershell
# Variable global
$ErrorActionPreference = 'Stop'  # Convierte todos en terminating

# Por comando
Get-Item "noexiste.txt" -ErrorAction Stop
Get-Item "noexiste.txt" -ErrorAction SilentlyContinue
Get-Item "noexiste.txt" -ErrorAction Ignore  # 7.4+
Get-Item "noexiste.txt" -ErrorAction Inquire
```

### 9.3 Try/Catch/Finally

```powershell
try {
    $contenido = Get-Content "archivo.txt" -ErrorAction Stop
    $datos = $contenido | ConvertFrom-Json -ErrorAction Stop
} catch [System.IO.FileNotFoundException] {
    Write-Error "Archivo no encontrado: $($_.Exception.Message)"
} catch [System.Management.Automation.PSInvalidCastException] {
    Write-Error "JSON inválido: $($_.Exception.Message)"
} catch {
    Write-Error "Error inesperado: $($_.Exception.Message)"
} finally {
    # Cleanup
    Write-Verbose "Limpieza completada"
}
```

### 9.4 `trap` (legacy, para scripts simples)

```powershell
trap {
    Write-Error "Error atrapado: $($_.Exception.Message)"
    continue  # Continue script
}
```

### 9.5 `$Error` y `$LASTEXITCODE`

```powershell
# $Error: array de ErrorRecord (reciente primero)
$Error[0].Exception.Message
$Error[0].ScriptStackTrace
$Error[0].InvocationInfo

# Limpiar
$Error.Clear()

# Exit code de procesos nativos
cmd /c "exit 42"
$LASTEXITCODE  # 42
```

### 9.6 Debugging

```powershell
# Breakpoints
Set-PSBreakpoint -Line 10 -Script script.ps1
Set-PSBreakpoint -Variable nombre -Mode Read,Write
Set-PSBreakpoint -Command Get-Process -Action { Write-Host "Get-Process llamado" }

# Debugger
Get-PSBreakpoint
Remove-PSBreakpoint -Id 1
Disable-PSBreakpoint -Id 1

# En VS Code: F9 para breakpoint, F5 para debug
# En consola: Set-PSBreakpoint -Script script.ps1 -Line 10
# Luego ejecutar script, entra en debugger
```

```powershell
# Write-Debug / Write-Verbose (visible con -Debug / -Verbose)
Write-Debug "Valor de x: $x"
Write-Verbose "Procesando archivo: $archivo"

# Ejecutar: script.ps1 -Debug -Verbose
```

---

## 10. Remoting y administración remota

### 10.1 WinRM / WS-Man (Windows)

```powershell
# Configurar (una vez, como Admin)
Enable-PSRemoting -Force
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "*" -Force

# Sesión interactiva
Enter-PSSession -ComputerName SERVER01 -Credential (Get-Credential)
# Prompt cambia a [SERVER01]: PS C:\Users\Admin\Documents>
Exit-PSSession

# Comando único
Invoke-Command -ComputerName SERVER01 -ScriptBlock { Get-Process } -Credential $cred

# Múltiples computadoras
$servidores = "SERVER01", "SERVER02", "SERVER03"
Invoke-Command -ComputerName $servidores -ScriptBlock { Get-Service wuauserv }

# Sesiones persistentes (performance)
$sesiones = New-PSSession -ComputerName $servidores
Invoke-Command -Session $sesiones -ScriptBlock { Get-Process }
Remove-PSSession $sesiones
```

### 10.2 SSH Remoting (Cross-platform)

```powershell
# Instalar SSH client/server
# Windows: Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
# Linux: sudo apt install openssh-server

# Configurar SSH keys
ssh-keygen -t ed25519
ssh-copy-id usuario@servidor

# SSH remoting (PowerShell 7+)
Enter-PSSession -HostName servidor -UserName usuario -KeyFilePath ~/.ssh/id_ed25519
Invoke-Command -HostName servidor -UserName usuario -ScriptBlock { Get-Process }
```

### 10.3 Sesiones de configuración (Configuration Sessions)

```powershell
# JEA (Just Enough Administration) - roles limitados
# Configurar en servidor: New-PSSessionConfigurationFile -Path jea.pssc
# Register-PSSessionConfiguration -Name JEA_Mantenimiento -Path jea.pssc

# Cliente
Enter-PSSession -ComputerName SERVER01 -ConfigurationName JEA_Mantenimiento
# Solo comandos permitidos en el role capability
```

### 10.4 `Invoke-Command` avanzado

```powershell
# Argumentos
Invoke-Command -ComputerName SERVER01 -ScriptBlock {
    param($nombre, $intentos)
    "Procesando $nombre con $intentos intentos"
} -ArgumentList "Ana", 3

# Archivo de script
Invoke-Command -ComputerName SERVER01 -FilePath C:\Scripts\Mantenimiento.ps1

# Paralelismo
Invoke-Command -ComputerName $servidores -ScriptBlock { Get-Service } -ThrottleLimit 10

# Asíncrono (jobs)
$job = Invoke-Command -ComputerName SERVER01 -ScriptBlock { Start-Sleep 10; "Listo" } -AsJob
Wait-Job $job
Receive-Job $job
```

---

## 11. Trabajo con archivos, registro, certificados

### 11.1 Filesystem Provider

```powershell
# Navegación
Set-Location C:\Temp
Get-Location
Push-Location C:\Windows
Pop-Location

# Archivos
Get-ChildItem -Recurse -File -Filter *.log
Get-Item C:\archivo.txt
New-Item -Path C:\Temp\nuevo.txt -ItemType File -Value "Contenido"
New-Item -Path C:\Temp\nuevo_dir -ItemType Directory
Copy-Item C:\origen.txt -Destination C:\destino.txt
Move-Item C:\viejo.txt -Destination C:\nuevo.txt
Remove-Item C:\temp\* -Recurse -Force

# Contenido
Get-Content C:\archivo.txt -Raw
Get-Content C:\archivo.txt -Tail 10 -Wait  # Como tail -f
Set-Content C:\archivo.txt "Nuevo contenido"
Add-Content C:\archivo.txt "Línea adicional"
Clear-Content C:\archivo.txt

# Encoding
Get-Content -Encoding UTF8
Set-Content -Encoding UTF8
```

### 11.2 Registry Provider

```powershell
# Navegación
Set-Location HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion
Get-ChildItem

# Valores
Get-ItemProperty -Path HKCU:\Software\MiApp
Set-ItemProperty -Path HKCU:\Software\MiApp -Name Version -Value "1.0"
New-ItemProperty -Path HKCU:\Software\MiApp -Name Config -Value "{}"
Remove-ItemProperty -Path HKCU:\Software\MiApp -Name Obsoleto

# Claves
New-Item -Path HKCU:\Software\MiApp\SubClave
Remove-Item HKCU:\Software\MiApp\SubClave -Recurse
```

### 11.3 Certificate Provider

```powershell
# Certificados locales
Set-Location Cert:\LocalMachine\My
Get-ChildItem | Select-Object Subject, Thumbprint, NotAfter

# Exportar/Importar
$cert = Get-ChildItem Cert:\LocalMachine\My | Where-Object Subject -like "*ejemplo.com*"
Export-Certificate -Cert $cert -FilePath C:\cert.cer
Import-Certificate -FilePath C:\cert.cer -CertStoreLocation Cert:\LocalMachine\Root

# PFX
$pwd = ConvertTo-SecureString "password" -AsPlainText -Force
Export-PfxCertificate -Cert $cert -FilePath C:\cert.pfx -Password $pwd
Import-PfxCertificate -FilePath C:\cert.pfx -CertStoreLocation Cert:\LocalMachine\My -Password $pwd
```

### 11.4 JSON, CSV, XML

```powershell
# JSON
$obj = @{ nombre = "Ana"; edad = 30 } | ConvertTo-Json -Depth 5
$obj | Set-Content archivo.json
$obj = Get-Content archivo.json -Raw | ConvertFrom-Json

# CSV
Get-Process | Select-Object Name, CPU, Id | Export-Csv procesos.csv -NoTypeInformation
Import-Csv procesos.csv | Where-Object CPU -gt 100

# XML
[xml]$xml = Get-Content archivo.xml
$xml.SelectNodes("//item")
$xml.Save("salida.xml")
```

---

## 12. PowerShell para DevOps: CI/CD, IaC, contenedores

### 12.1 GitHub Actions / Azure Pipelines

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup PowerShell
        uses: actions/setup-powershell@v1
        with:
          version: '7.4'
      - name: Install dependencies
        shell: pwsh
        run: |
          Install-Module -Name Pester -Force -Scope CurrentUser
          Install-Module -Name PSScriptAnalyzer -Force -Scope CurrentUser
      - name: Run tests
        shell: pwsh
        run: Invoke-Pester -Output Detailed
      - name: Lint
        shell: pwsh
        run: Invoke-ScriptAnalyzer -Path . -Recurse -Severity Error
```

### 12.2 Infrastructure as Code (Terraform, Bicep, Pulumi)

```powershell
# Terraform wrapper
function Invoke-Terraform {
    param([string]$Action = "plan", [string]$Dir = ".")
    Push-Location $Dir
    terraform init -upgrade
    terraform $Action -out=tfplan
    if ($Action -eq "apply") { terraform apply tfplan }
    Pop-Location
}

# Bicep (Azure)
az deployment group create -g mi-rg -f main.bicep -p @params.json

# Pulumi (TypeScript/Python/Go/C#/Java/YAML)
pulumi up --stack prod
```

### 12.3 Docker y contenedores

```powershell
# Build y push
docker build -t mi-app:1.0 .
docker tag mi-app:1.0 mi-registry.io/mi-app:1.0
docker push mi-registry.io/mi-app:1.0

# Docker Compose
docker-compose up -d
docker-compose down

# PowerShell en contenedor
docker run --rm mcr.microsoft.com/powershell:7.4 pwsh -c "Get-Process"
```

### 12.4 Kubernetes

```powershell
# kubectl aliases
Set-Alias k kubectl

# Deploy
kubectl apply -f deployment.yaml
kubectl rollout status deployment/mi-app
kubectl rollout restart deployment/mi-app

# Helm
helm upgrade --install mi-app ./chart -n mi-ns --create-namespace

# Kustomize
kubectl apply -k overlays/production
```

### 12.5 Ansible / Configuration Management

```powershell
# Ejecutar playbook
ansible-playbook -i inventory.yml playbook.yml --extra-vars "env=prod"

# Con PowerShell como connection plugin
ansible windows -i inventory.yml -m win_shell -a "Get-Service wuauserv"
```

---

## 13. Testing: Pester, PSScriptAnalyzer

### 13.1 Pester (BDD testing framework)

```bash
Install-Module -Name Pester -Force -Scope CurrentUser
```

```powershell
# MiFuncion.Tests.ps1
BeforeAll {
    . "$PSScriptRoot/../MiFuncion.ps1"
}

Describe "MiFuncion" {
    Context "Cuando entrada válida" {
        It "Debe retornar resultado esperado" {
            MiFuncion -Entrada "valido" | Should -Be "esperado"
        }
    }
    
    Context "Cuando entrada inválida" {
        It "Debe lanzar excepción" {
            { MiFuncion -Entrada "invalido" } | Should -Throw
        }
    }
    
    # Data-driven
    $casos = @(
        @{ Entrada = "a"; Esperado = 1 }
        @{ Entrada = "b"; Esperado = 2 }
    )
    
    ForEach ($caso in $casos) {
        It "Procesa $($caso.Entrada) -> $($caso.Esperado)" {
            MiFuncion -Entrada $caso.Entrada | Should -Be $caso.Esperado
        }
    }
    
    # Mocking
    Mock Get-Content { return '{"clave":"valor"}' }
    It "Usa mock" {
        MiFuncion | Should -Be "valor"
    }
}
```

```bash
Invoke-Pester -Output Detailed -PassThru
Invoke-Pester -CodeCoverage -OutputFile coverage.xml
```

### 13.2 PSScriptAnalyzer (Static analysis)

```bash
Install-Module -Name PSScriptAnalyzer -Force -Scope CurrentUser
```

```powershell
# Análisis
Invoke-ScriptAnalyzer -Path . -Recurse -Severity Error
Invoke-ScriptAnalyzer -Path script.ps1 -IncludeRule PSAvoidUsingPlainTextForPassword, PSAvoidUsingConvertToSecureStringWithPlainText

# Reglas comunes
# PSAvoidUsingPlainTextForPassword
# PSAvoidUsingConvertToSecureStringWithPlainText
# PSAvoidUsingInvokeExpression
# PSAvoidUsingEmptyCatchBlock
# PSUseShouldProcessForStateChangingFunctions
# PSUseDeclaredVarsMoreThanAssignments
# PSUseConsistentWhitespace
# PSUseConsistentIndentation
```

```powershell
# Configuración personalizada (.psscriptanalyzer)
@{
    Rules = @{
        'PSAvoidUsingWriteHost' = @{ Severity = 'Warning' }
        'PSUseDeclaredVarsMoreThanAssignments' = @{ Severity = 'Error' }
    }
    ExcludeRules = @('PSAvoidGlobalAliases')
    IncludeDefaultRules = $true
}
```

---

## 14. Performance, profiling y mejores prácticas

### 14.1 Mejores prácticas de performance

```powershell
# ✅ Usar pipeline nativo (evita acumular en memoria)
Get-ChildItem -Recurse | Where-Object Length -gt 1MB | Select-Object FullName

# ❌ Evitar acumular en variable si no necesario
$archivos = Get-ChildItem -Recurse  # Malo para directorios grandes
$archivos | Where-Object Length -gt 1MB

# ✅ Usar -Filter en filesystem (nativo, rápido)
Get-ChildItem -Filter *.log -Recurse

# ❌ Evitar Where-Object para filtrado simple de filesystem
Get-ChildItem -Recurse | Where-Object Name -like "*.log"

# ✅ ForEach-Object -Parallel para I/O bound (PowerShell 7+)
$urls | ForEach-Object -Parallel { Invoke-RestMethod $_ } -ThrottleLimit 10

# ✅ Usar .Where() y .ForEach() methods en arrays (más rápido)
$numeros.Where({ $_ -gt 5 })
$numeros.ForEach({ $_ * 2 })

# ❌ Evitar += en arrays (crea array nuevo cada vez)
$array = @()
1..1000 | ForEach-Object { $array += $_ }  # Muy lento
# ✅ Usar List o pipeline
$lista = [System.Collections.Generic.List[int]]::new()
1..1000 | ForEach-Object { $lista.Add($_) }
# O mejor: 1..1000
```

### 14.2 Profiling

```powershell
# Measure-Command
Measure-Command { Get-ChildItem -Recurse }

# Profiler (Windows)
# 1. Start-Job { profile-script.ps1 }
# 2. Use Visual Studio Profiler / PerfView / dotnet-trace

# Measure-Object para estadísticas
1..10000 | ForEach-Object { Get-Random } | Measure-Object -Average -Maximum -Minimum
```

### 14.3 Memory management

```powershell
# Dispose objetos IDisposable
$stream = [System.IO.File]::OpenRead("archivo.txt")
try {
    # usar stream
} finally {
    $stream.Dispose()
}

# Using statement (PowerShell 7.3+)
using ($stream = [System.IO.File]::OpenRead("archivo.txt")) {
    # usar stream
}  # Dispose automático

# Forzar GC (raramente necesario)
[GC]::Collect()
[GC]::WaitForPendingFinalizers()
```

---

## 15. Seguridad: JEA, firma de scripts, AppLocker

### 15.1 Execution Policy

```powershell
# Ver política
Get-ExecutionPolicy -List

# Establecer (requiere Admin)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine

# Políticas:
# Restricted: No scripts
# AllSigned: Solo scripts firmados
# RemoteSigned: Scripts locales sin firmar, remotos firmados
# Unrestricted: Todo (advertencia)
# Bypass: Sin restricciones
```

### 15.2 Firma de scripts (Code Signing)

```powershell
# Generar certificado self-signed (solo testing)
$cert = New-SelfSignedCertificate -CertStoreLocation Cert:\CurrentUser\My -Subject "CN=MiCert" -Type CodeSigning

# Firmar script
Set-AuthenticodeSignature -FilePath script.ps1 -Certificate $cert

# Verificar firma
Get-AuthenticodeSignature script.ps1
```

### 15.3 JEA (Just Enough Administration)

```powershell
# 1. Role Capability (.psrc)
# JEA_Mantenimiento.psrc
@{
    VisibleCmdlets = @(
        @{ Name = 'Get-Service'; Parameters = @{ Name = 'wuauserv' } }
        @{ Name = 'Restart-Service'; Parameters = @{ Name = 'wuauserv' } }
        'Get-EventLog'
    )
    VisibleFunctions = @()
    VisibleAliases = @()
}

# 2. Session Configuration (.pssc)
# JEA_Config.pssc
@{
    SessionType = 'RestrictedRemoteServer'
    TranscriptDirectory = 'C:\Logs\JEA'
    RunAsVirtualAccount = $true
    RoleDefinitions = @{
        'CONTOSO\JEA_Usuarios' = @{ RoleCapabilities = 'JEA_Mantenimiento' }
    }
}

# 3. Registrar (Admin)
Register-PSSessionConfiguration -Name JEA_Mantenimiento -Path JEA_Config.pssc -Force

# 4. Cliente (usuario limitado)
Enter-PSSession -ComputerName SERVER01 -ConfigurationName JEA_Mantenimiento
# Solo puede: Get-Service wuauserv, Restart-Service wuauserv, Get-EventLog
```

### 15.4 AppLocker / WDAC (Windows Defender Application Control)

```powershell
# AppLocker: políticas de ejecución por path/hash/editor
# Configurar via GPO: Computer Config > Windows Settings > Security > AppLocker

# WDAC (más fuerte, kernel-level)
# New-CIPolicy -FilePath policy.xml -ScanPath C:\Windows
# ConvertFrom-CIPolicy policy.xml policy.bin
# Deploy via Intune/GPO
```

### 15.5 Protección de secretos

```powershell
# ConvertTo-SecureString (DPAPI - solo mismo usuario/máquina)
$secure = "MiPassword123" | ConvertTo-SecureString -AsPlainText -Force
$secure | ConvertFrom-SecureString | Set-Content secret.txt

# Leer
$secure = Get-Content secret.txt | ConvertTo-SecureString
$cred = New-Object System.Management.Automation.PSCredential("usuario", $secure)

# Para compartir entre máquinas: usar clave AES
$key = (1..32 | ForEach-Object { Get-Random -Maximum 256 })  # 256-bit key
$secure = "MiPassword123" | ConvertTo-SecureString -AsPlainText -Force
$encrypted = $secure | ConvertFrom-SecureString -Key $key
$encrypted | Set-Content secret.aes

# Desencriptar en otra máquina (con misma key)
$key = (1..32 | ForEach-Object { Get-Random -Maximum 256 })  # Debe ser misma key
$secure = Get-Content secret.aes | ConvertTo-SecureString -Key $key
```

### 15.6 Credential Guard / Windows Hello

```powershell
# Usar Get-Credential (prompt seguro)
$cred = Get-Credential -Message "Ingrese credenciales" -UserName "admin"

# Credential Manager (Windows)
cmdkey /add:servidor /user:usuario /pass:password
cmdkey /list
cmdkey /delete:servidor
```

---

## 16. PowerShell 7+ vs Windows PowerShell 5.1

| Característica | PowerShell 7.4 (LTS) | Windows PowerShell 5.1 |
|----------------|---------------------|----------------------|
| **Plataforma** | Windows, Linux, macOS, ARM | Solo Windows |
| **.NET** | .NET 8 (LTS) | .NET Framework 4.x |
| **Performance** | 2-3x más rápido | Baseline |
| **Compatibilidad** | ~90% módulos 5.1 | 100% nativo |
| **`ForEach-Object -Parallel`** | ✅ | ❌ |
| **`Ternary operator` `a ? b : c`** | ✅ | ❌ |
| **`Null coalescing` `??` `??=`** | ✅ | ❌ |
| **`using module` / `using namespace`** | ✅ Mejorado | Básico |
| **`enum` / `class`** | ✅ Completo | Básico (5.0+) |
| **`using assembly`** | ✅ | ❌ |
| **`PSResourceGet` (nuevo módulo)** | ✅ GA | ❌ |
| **`Invoke-RestMethod` `-Parallel`** | ✅ | ❌ |
| **`Trap` / `Break` labels** | ✅ | ✅ |
| **`using` statement (IDisposable)** | ✅ 7.3+ | ❌ |
| **`Get-Error` / `Set-Error`** | ✅ 7.3+ | ❌ |
| **ANSI/VC terminal support** | ✅ Nativo | Limitado |
| **SSH Remoting** | ✅ Nativo | ❌ (solo WinRM) |
| **DSC v3** | ✅ (preview) | DSC v1/v2 |

### Migración 5.1 → 7.4

```powershell
# 1. Compatibility checker
Install-Module -Name WindowsCompatibility
Import-Module WindowsCompatibility
# Carga módulos 5.1 en 7+ via proxy

# 2. Actualizar sintaxis
# - $var++ → $var += 1 (en pipeline)
# - [ordered]@{} → [pscustomobject]@{} (si no necesitas orden)
# - Write-Host → Write-Output / Write-Information (para pipeline)

# 3. Módulos problemáticos
# - Módulos con CIM/WMI → migrar a CIM cmdlets
# - Módulos con COM → verificar compatibilidad
# - Módulos con add-type / ensamblados .NET Framework → recompilar para .NET 8
```

---

## 17. Herramientas: VS Code, POSH-Git, Oh My Posh, Terminal

### 17.1 VS Code + PowerShell Extension

```json
// settings.json
{
    "powershell.codeFormatting.preset": "OTBS",
    "powershell.codeFormatting.openBraceOnSameLine": true,
    "powershell.codeFormatting.whitespaceAroundPipe": true,
    "powershell.scriptAnalysis.enable": true,
    "powershell.integratedConsole.showOnStartup": true,
    "terminal.integrated.defaultProfile.windows": "PowerShell 7.4",
    "terminal.integrated.fontFamily": "JetBrainsMono Nerd Font",
    "terminal.integrated.fontSize": 13
}
```

**Extensiones recomendadas:**
- `PowerShell` (official)
- `PowerShell Preview` (insiders)
- `PSReadLine` (builtin en 7.4+)
- `Error Lens` (inline errors)

### 17.2 POSH-Git (Git en prompt)

```powershell
Install-Module -Name posh-git -Scope CurrentUser
Import-Module posh-git

# Config
$GitPromptSettings.ShowUpstream = $true
$GitPromptSettings.ShowStash = $true
```

### 17.3 Módulos útiles

```powershell
# Utilidades
Install-Module -Name PSFramework -Scope CurrentUser
Install-Module -Name PSReadLine -Scope CurrentUser -AllowClobber -Force

# Cloud/DevOps
Install-Module -Name Az -Scope CurrentUser -AllowClobber
Install-Module -Name AWSPowerShell.NetCore -Scope CurrentUser
Install-Module -Name PSKubectl -Scope CurrentUser

# Utilidades CLI
Install-Module -Name fzf -Scope CurrentUser  # Fuzzy finder
Install-Module -Name z -Scope CurrentUser   # Directory jumping

# Utilidades de sistema
Install-Module -Name Sysinternals -Scope CurrentUser
```

---

## 18. Ejemplos prácticos explicados paso a paso

### 18.1 Ejemplo 1: Limpieza automática de logs antiguos

```powershell
# LimpiarLogs.ps1
<#
.SYNOPSIS
    Elimina archivos de log mayores a N días.
.PARAMETER Ruta
    Directorio a limpiar.
.PARAMETER Dias
    Días de antigüedad (default: 30).
.PARAMETER Patron
    Patrón de archivos (default: *.log).
.PARAMETER WhatIf
    Simula sin borrar.
#>
[CmdletBinding(SupportsShouldProcess=$true)]
param(
    [Parameter(Mandatory=$true)]
    [ValidateScript({ Test-Path $_ -PathType Container })]
    [string]$Ruta,
    
    [int]$Dias = 30,
    [string]$Patron = "*.log",
    [switch]$Forzar
)

$limite = (Get-Date).AddDays(-$Dias)
$archivos = Get-ChildItem -Path $Ruta -Filter $Patron -File -Recurse |
    Where-Object { $_.LastWriteTime -lt $limite }

if (-not $archivos) {
    Write-Host "No hay archivos para limpiar" -ForegroundColor Green
    return
}

$totalSize = ($archivos | Measure-Object Length -Sum).Sum
Write-Host "Se encontraron $($archivos.Count) archivos ($([math]::Round($totalSize/1MB,2)) MB)"

foreach ($archivo in $archivos) {
    if ($PSCmdlet.ShouldProcess($archivo.FullName, "Eliminar")) {
        Remove-Item -Path $archivo.FullName -Force -ErrorAction SilentlyContinue
        Write-Verbose "Eliminado: $($archivo.FullName)"
    }
}

Write-Host "Limpieza completada" -ForegroundColor Green
```

```bash
# Uso
.\LimpiarLogs.ps1 -Ruta C:\Logs -Dias 90 -Verbose
.\LimpiarLogs.ps1 -Ruta C:\Logs -Dias 90 -WhatIf  # Simulación
```

---

### 18.2 Ejemplo 2: Health check de servicios web con reintentos

```powershell
# HealthCheck.ps1
<#
.SYNOPSIS
    Verifica endpoints HTTP con reintentos y alertas.
#>
[CmdletBinding()]
param(
    [Parameter(Mandatory=$true)]
    [string[]]$Urls,
    
    [int]$TimeoutSegundos = 10,
    [int]$Reintentos = 3,
    [int]$DelaySegundos = 5,
    [string[]]$CodigosEsperados = @("200", "201", "204"),
    [switch]$SlackWebhook,
    [string]$SlackUrl
)

function Test-Endpoint {
    param([string]$Url, [int]$Timeout, [string[]]$CodigosOk)
    
    try {
        $response = Invoke-RestMethod -Uri $Url -Method Head -TimeoutSec $Timeout -ErrorAction Stop
        $statusCode = [int]$response.StatusCode
        return @{ Exitoso = $CodigosEsperados -contains $statusCode; Status = $statusCode }
    } catch {
        return @{ Exitoso = $false; Error = $_.Exception.Message }
    }
}

$resultados = @()

foreach ($url in $Urls) {
    Write-Host "Verificando: $url" -NoNewline
    
    for ($i = 1; $i -le $Reintentos; $i++) {
        $resultado = Test-Endpoint -Url $url -Timeout $TimeoutSegundos -CodigosOk $CodigosEsperados
        
        if ($resultado.Exitoso) {
            Write-Host " ✓" -ForegroundColor Green
            $resultados += @{ Url = $url; Estado = "OK"; StatusCode = $resultado.Status; Intento = $i }
            break
        } elseif ($i -lt $Reintentos) {
            Write-Host "." -NoNewline -ForegroundColor Yellow
            Start-Sleep -Seconds $DelaySegundos
        } else {
            Write-Host " ✗" -ForegroundColor Red
            $resultados += @{ Url = $url; Estado = "FALLO"; Error = $resultado.Error; Intentos = $Reintentos }
        }
    }
}

# Resumen
$resultados | Format-Table Url, Estado, StatusCode, Intento, Error -AutoSize

# Alerta Slack (opcional)
if ($SlackWebhook -and $SlackUrl) {
    $fallos = $resultados | Where-Object Estado -eq "FALLO"
    if ($fallos) {
        $payload = @{
            text = ":alert: *Health Check Falló*"
            attachments = @(@{
                color = "danger"
                fields = $fallos | ForEach-Object {
                    @{ title = $_.Url; value = "Error: $($_.Error)"; short = $true }
                }
            })
        } | ConvertTo-Json -Depth 5 -Compress
        
        Invoke-RestMethod -Uri $SlackUrl -Method Post -Body $payload -ContentType 'application/json'
    }
}
```

---

### 18.3 Ejemplo 3: Inventario de servidores con exportación CSV/JSON

```powershell
# InventarioServidores.ps1
<#
.SYNOPSIS
    Genera inventario de servidores (local o remoto).
#>
[CmdletBinding()]
param(
    [string[]]$ComputerName = @($env:COMPUTERNAME),
    [PSCredential]$Credential,
    [string]$ExportPath = "Inventario_$(Get-Date -Format 'yyyyMMdd_HHmmss')",
    [ValidateSet('CSV','JSON','Both')]
    [string]$Format = 'Both'
)

function Obtener-Inventario {
    param($Computer, $Cred)
    
    $params = @{ ComputerName = $Computer; ErrorAction = 'Stop' }
    if ($Cred) { $params.Credential = $Cred }
    
    $sesion = New-PSSession @params
    $data = Invoke-Command -Session $sesion -ScriptBlock {
        $os = Get-CimInstance Win32_OperatingSystem
        $cs = Get-CimInstance Win32_ComputerSystem
        $cpu = Get-CimInstance Win32_Processor
        $disks = Get-CimInstance Win32_LogicalDisk | Where-Object DriveType -eq 3
        $net = Get-NetIPConfiguration | Where-Object NetAdapter.Status -eq Up
        
        [pscustomobject]@{
            Nombre = $env:COMPUTERNAME
            SistemaOperativo = $os.Caption
            Version = $os.Version
            Arquitectura = $os.OSArchitecture
            MemoriaTotalGB = [math]::Round($os.TotalVisibleMemorySize / 1MB, 1)
            MemoriaLibreGB = [math]::Round($os.FreePhysicalMemory / 1MB, 1)
            Procesador = $cpu.Name
            Nucleos = $cpu.NumberOfLogicalProcessors
            Discos = $disks | ForEach-Object {
                @{ 
                    Disco = $_.DeviceID
                    TamañoGB = [math]::Round($_.Size / 1GB, 1)
                    LibreGB = [math]::Round($_.FreeSpace / 1GB, 1)
                }
            }
            IPs = $net.IPv4Address.IPAddress
            FechaInventario = Get-Date -Format u
        }
    }
    Remove-PSSession $sesion
    return $data
}

$inventario = @()

foreach ($comp in $ComputerName) {
    Write-Host "Inventariando: $comp" -ForegroundColor Cyan
    try {
        $data = Obtener-Inventario -Computer $comp -Cred $Credential
        $inventario += $data
        Write-Host "  ✓ Exitoso" -ForegroundColor Green
    } catch {
        Write-Warning "Fallo en $comp: $($_.Exception.Message)"
        $inventario += [pscustomobject]@{
            Nombre = $comp
            Error = $_.Exception.Message
            FechaInventario = Get-Date -Format u
        }
    }
}

# Exportar
if ($Format -in 'CSV', 'Both') {
    $inventario | Export-Csv -Path "$ExportPath.csv" -NoTypeInformation -Encoding UTF8
    Write-Host "Exportado CSV: $ExportPath.csv"
}

if ($Format -in 'JSON', 'Both') {
    $inventario | ConvertTo-Json -Depth 5 | Set-Content "$ExportPath.json" -Encoding UTF8
    Write-Host "Exportado JSON: $ExportPath.json"
}

Write-Host "Inventario completado: $($inventario.Count) servidores" -ForegroundColor Green
```

---

## 19. Mini proyectos

### 19.1 Proyecto 1: Automatización de onboarding de usuarios (AD + Azure AD + M365)

**Especificación:**
- Crear usuario en AD local (New-ADUser)
- Sincronizar a Azure AD (Connect / Graph API)
- Asignar licencias M365 (Set-MsolUserLicense)
- Crear buzón Exchange (Enable-Mailbox)
- Agregar a grupos de seguridad (Add-ADGroupMember)
- Configurar MFA (Set-MsolUser -StrongAuthenticationRequirements)
- Enviar credenciales por canal seguro (Teams/Email cifrado)
- Log de auditoría completo

**Módulos:** `ActiveDirectory`, `Microsoft.Graph`, `MSOnline`, `ExchangeOnlineManagement`

---

### 19.2 Proyecto 2: Pipeline de deployment Blue/Green con health checks

**Especificación:**
- Desplegar nueva versión en ambiente "Green" (K8s namespace / IIS site / Azure slot)
- Ejecutar suite de health checks (HTTP, DB, colas, métricas)
- Si todo OK: switch traffic (Ingress / DNS / LB)
- Monitorear por N minutos (error rate, latency, business metrics)
- Rollback automático si degrada
- Notificaciones (Teams, Slack, Email)
- Limpieza de ambiente "Blue" anterior

**Herramientas:** `kubectl`/`helm`, `Invoke-RestMethod`, `Pester` para health checks, `PSFramework` para logging

---

### 19.3 Proyecto 3: Compliance y hardening automatizado (CIS Benchmarks)

**Especificación:**
- Descargar benchmarks CIS (Windows Server 2019/2022, Linux)
- Evaluar compliance actual (Auditpol, Registry, File permissions, Services)
- Generar reporte de gaps (HTML/PDF/JSON)
- Remediación automática (con confirmación / WhatIf)
- Excepciones documentadas (con dueño, fecha expiración)
- Integración con SIEM / Vulnerability scanner
- Reportes periódicos programados

**Módulos:** `PolicyFileEditor`, `SecurityPolicyDsc`, `AuditPolicyDsc`, `PSDscResources`

---

## 20. Referencias oficiales y recursos

### 20.1 Documentación oficial

| Recurso | URL | Descripción |
|---------|-----|-------------|
| **PowerShell Docs** | https://learn.microsoft.com/powershell/ | Documentación oficial completa |
| **PowerShell 7.4 Release Notes** | https://learn.microsoft.com/powershell/scripting/whats-new/what-s-new-in-powershell-74 | Novedades 7.4 |
| **PowerShell GitHub** | https://github.com/PowerShell/PowerShell | Repo oficial, issues, releases |
| **PowerShell Gallery** | https://www.powershellgallery.com/ | Módulos y scripts |
| **PSReadLine Docs** | https://github.com/PowerShell/PSReadLine | Configuración línea de comandos |
| **Pester Docs** | https://pester.dev/ | Testing framework |
| **PSScriptAnalyzer** | https://github.com/PowerShell/PSScriptAnalyzer | Static analysis |

### 20.2 Libros recomendados

| Libro | Autor | Enfoque |
|-------|-------|---------|
| **PowerShell in Depth** | Jones, Hicks, Wilson | Referencia completa (2nd ed) |
| **Learn PowerShell in a Month of Lunches** | Jones, Hicks | Tutorial práctico (4th ed) |
| **PowerShell for Sysadmins** | Adam Bertram | Automatización práctica |
| **PowerShell 7 for IT Professionals** | Thomas Lee | PowerShell 7+ moderno |
| **Mastering PowerShell Scripting** | Chris Dent | Avanzado, clases, módulos |

### 20.3 Recursos de aprendizaje

| Recurso | URL | Tipo |
|---------|-----|------|
| **PowerShell.org** | https://powershell.org/ | Comunidad, artículos, webinars |
| **PowerShell Explained** | https://github.com/PowerShell/PowerShell/tree/master/docs | Documentación técnica |
| **Hey, Scripting Guy! Blog** | https://devblogs.microsoft.com/scripting/ | Blog oficial histórico |
| **PowerShell Magazine** | https://www.powershellmagazine.com/ | Artículos (archivado) |
| **r/PowerShell** | https://reddit.com/r/PowerShell | Comunidad Reddit |
| **PowerShell Discord** | https://discord.gg/powershell | Chat en vivo |

### 20.4 Módulos esenciales por categoría

| Categoría | Módulos |
|-----------|---------|
| **Azure/Cloud** | `Az`, `Az.ResourceGraph`, `Az.OperationalInsights`, `Microsoft.Graph` |
| **AWS** | `AWSPowerShell.NetCore`, `AWS.Tools.*` |
| **Kubernetes** | `PSKubectl`, `Helm`, `Kustomize` |
| **Configuration Mgmt** | `PSDscResources`, `SecurityPolicyDsc`, `AuditPolicyDsc`, `NetworkingDsc` |
| **Active Directory** | `ActiveDirectory`, `ADCSAdministration`, `ADFS` |
| **Exchange/M365** | `ExchangeOnlineManagement`, `MicrosoftTeams`, `Microsoft.Graph` |
| **Testing/Linting** | `Pester`, `PSScriptAnalyzer`, `PSRule` |
| **Utilities** | `PSFramework`, `PSReadLine`, `posh-git`, `oh-my-posh`, `Terminal-Icons`, `fzf`, `z` |
| **Security** | `AppLocker`, `WDAC`, `CredentialGuard`, `BitLocker` |
| **Monitoring** | `PSWindowsUpdate`, `PSWindowsPerformance`, `InfluxDB`, `Prometheus` |
| **Packaging** | `PSResourceGet`, `NuGet`, `Chocolatey`, `Scoop`, `Winget` |

---

## Apéndice A: Referencia rápida PowerShell 7.4

### Operadores de comparación
```
-eq -ne -gt -ge -lt -le       # Case-insensitive
-ceq -cne -cgt -cge -clt -cle # Case-sensitive
-like -notlike -match -notmatch -replace
-contains -notcontains -in -notin
```

### Operadores lógicos
```
-and -or -xor -not !
```

### Redirección streams
```
*> archivo.log        # Todos
2>&1                  # Error a success
2>$null               # Suprimir errores
3>&1                  # Warning a success
```

### Common Parameters
```
-Verbose -Debug -ErrorAction -ErrorVariable -WarningAction -WarningVariable
-InformationAction -InformationVariable -OutVariable -OutBuffer -PipelineVariable
-WhatIf -Confirm
```

### Automatic Variables
```
$_ $PSItem $? $LASTEXITCODE $Error $PSVersionTable $PID $HOME $PSScriptRoot $args $MyInvocation
$true $false $null
```

### Type Accelerators
```
[int] [string] [bool] [datetime] [xml] [regex] [hashtable] [pscustomobject] [ordered]
[System.Collections.Generic.List[T]] [System.Collections.Generic.Dictionary[TKey,TValue]]
```

### Funciones útiles
```
Get-Command | Get-Help | Get-Member | Get-Content | Get-ChildItem | Get-Process | Get-Service
Where-Object | Select-Object | Sort-Object | Group-Object | Measure-Object | ForEach-Object
Invoke-Command | Enter-PSSession | New-PSSession | Invoke-RestMethod | ConvertTo-Json | ConvertFrom-Json
```

---

## Apéndice B: Checklist de revisión de código PowerShell

- [ ] `Invoke-ScriptAnalyzer -Path . -Recurse -Severity Error` pasa
- [ ] `Invoke-Pester` tests pasan (coverage > 80% lógica crítica)
- [ ] `Set-StrictMode -Version Latest` compatible
- [ ] `CmdletBinding()` en funciones avanzadas
- [ ] Parámetros tipados y validados (`[ValidateNotNullOrEmpty()]`, `[ValidateRange()]`, etc.)
- [ ] `SupportsShouldProcess=$true` + `ShouldProcess` para acciones destructivas
- [ ] `-ErrorAction Stop` o `$ErrorActionPreference = 'Stop'` en funciones
- [ ] Try/Catch/Finally con tipos de excepción específicos
- [ ] `Write-Verbose` / `Write-Debug` / `Write-Information` en lugar de `Write-Host`
- [ ] Pipeline-friendly: `ValueFromPipeline`, `ValueFromPipelineByPropertyName`
- [ ] `OutputType` attribute para documentar tipo de salida
- [ ] Comentarios `help` (`.SYNOPSIS`, `.PARAMETER`, `.EXAMPLE`)
- [ ] `#Requires` para version/módulos/admin
- [ ] No `Write-Host` en funciones (rompe pipeline)
- [ ] No `+=` en arrays en loops (usar List o pipeline)
- [ ] `-Filter` en `Get-ChildItem` en lugar de `Where-Object`
- [ ] `ForEach-Object -Parallel` para I/O bound (con `-ThrottleLimit`)
- [ ] `using module` / `using namespace` en lugar de `Import-Module` en scripts
- [ ] Módulos con manifest `.psd1` y `FunctionsToExport` explícito
- [ ] Tests Pester: unit, integration, mocking
- [ ] `PSScriptAnalyzer` custom rules configuradas
- [ ] Execution policy `RemoteSigned` o superior
- [ ] Scripts firmados en producción
- [ ] Credenciales seguras (`Get-Credential`, `ConvertTo-SecureString`, Azure Key Vault)
- [ ] Logging estructurado (PSFramework / StructuredLogging)

---

*Fin de la Guía Completa de PowerShell*  
**Versión:** 1.0 (noviembre 2026)  
**Versión objetivo:** PowerShell 7.4 LTS (.NET 8)  
**Licencia:** Material educativo independiente. Consultar licencias de módulos y herramientas referenciadas.