![Logotipo de PHP](https://www.php.net/images/logos/new-php-logo.svg)

# Guía completa de PHP

**Versión objetivo:** PHP 8.3 (activo) / PHP 8.2 (security)  
**Fecha de referencia:** 18 de noviembre de 2026  
**Nivel:** progresivo, desde fundamentos hasta aplicaciones enterprise  
**Propósito:** material de estudio y consulta técnica para construir aplicaciones web modernas, seguras y mantenibles con PHP.

> PHP 8.3 fue liberado en noviembre 2023 (active support hasta nov 2025, security hasta nov 2026). PHP 8.2 está en security-only. PHP 8.4 (noviembre 2024) añade property hooks, asymmetric visibility, `array_find`, `bcdiv`/`bcmod` improvements, `DOM\HTMLDocument`, y deprecations. La imagen enlazada es el logotipo oficial de PHP; su visualización depende del visor Markdown.

## Índice

1. [Fundamentos y características de PHP](#1-fundamentos-y-características-de-php)
2. [Instalación, toolchain y ecosistema](#2-instalación-toolchain-y-ecosistema)
3. [Sintaxis y semántica modernas (PHP 8.x)](#3-sintaxis-y-semántica-modernas-php-8x)
4. [Sistema de tipos: tipado gradual estricto](#4-sistema-de-tipos-tipado-gradual-estricto)
5. [Variables, constantes y operadores](#5-variables-constantes-y-operadores)
6. [Control de flujo y match expression](#6-control-de-flujo-y-match-expression)
7. [Funciones, closures y arrow functions](#7-funciones-closures-y-arrow-functions)
8. [Programación orientada a objetos moderna](#8-programación-orientada-a-objetos-moderna)
9. [Interfaces, traits, enums y readonly](#9-interfaces-traits-enums-y-readonly)
10. [Arrays, colecciones y iteradores](#10-arrays-colecciones-e-iteradores)
11. [Manejo de errores: Exceptions, Throwable, Result](#11-manejo-de-errores-exceptions-throwable-result)
12. [Programación asíncrona: Fibers, ReactPHP, Swoole](#12-programación-asíncrona-fibers-reactphp-swoole)
13. [Composer y gestión de dependencias](#13-composer-y-gestión-de-dependencias)
14. [Bases de datos: PDO, Doctrine ORM, Eloquent](#14-bases-de-datos-pdo-doctrine-orm-eloquent)
15. [Testing: PHPUnit, Pest, Infection, ParaTest](#15-testing-phpunit-pest-infection-paratest)
16. [Frameworks: Laravel, Symfony, API Platform, Slim](#16-frameworks-laravel-symfony-api-platform-slim)
17. [Seguridad: XSS, CSRF, SQLi, Supply Chain](#17-seguridad-xss-csrf-sqli-supply-chain)
18. [Performance: OPcache, JIT, profiling, Blackfire](#18-performance-opcache-jit-profiling-blackfire)
19. [Deployment: Docker, FrankenPHP, RoadRunner, Serverless](#19-deployment-docker-frankenphp-roadrunner-serverless)
20. [Herramientas: PHPStan, Psalm, Rector, PHP CS Fixer, Deptrac](#20-herramientas-phpstan-psalm-rector-php-cs-fixer-deptrac)
21. [Ejemplos prácticos explicados paso a paso](#21-ejemplos-prácticos-explicados-paso-a-paso)
22. [Mini proyectos](#22-mini-proyectos)
23. [Referencias oficiales y recursos](#23-referencias-oficiales-y-recursos)

---

## 1. Fundamentos y características de PHP

### 1.1 Qué es PHP y filosofía

PHP (**PHP: Hypertext Preprocessor**) es un lenguaje de scripting del lado del servidor, creado por **Rasmus Lerdorf** en 1994, diseñado específicamente para desarrollo web. Sus pilares:

| Principio | Descripción |
|-----------|-------------|
| **Web-first** | Diseñado para HTTP request/response cycle, embedding en HTML |
| **Pragmatismo** | Funciona "out of the box", shared-nothing architecture |
| **Ecosistema maduro** | Composer, Packagist, frameworks (Laravel, Symfony), CMS (WordPress, Drupal) |
| **Tipado gradual** | Tipado opcional estricto (PHP 7+), type hints, union types, generics (via PHPDoc) |
| **Request lifecycle** | Cada request es aislado (stateless por defecto), simplifica concurrencia |
| **Performance moderno** | OPcache, JIT (PHP 8+), FFI, preloading, fibers |

### 1.2 Historia y versiones

| Año | Versión | Hitos clave |
|-----|---------|-------------|
| **1995** | PHP/FI | Primer release público (Personal Home Page Tools) |
| **1997** | PHP 2.0 | Parser reescrito, soporte DB |
| **1998** | PHP 3.0 | Zend Engine 1, módulos, OO básico |
| **2000** | PHP 4.0 | Zend Engine 2, session, output buffering |
| **2004** | PHP 5.0 | **Zend Engine 2**, OO completo (visibility, abstract, interface), PDO, SPL |
| **2015** | **PHP 7.0** | **Zend Engine 3** (PHPNG), 2x performance, scalar type hints, return types, `??`, `??=`, spaceship `<=>`, anonymous classes |
| **2017** | PHP 7.1/7.2 | Nullable types `?Type`, `void` return, `iterable`, `object` type |
| **2018** | PHP 7.3 | `list()` en `foreach`, `array_key_first/last`, `json_throw_on_error` |
| **2019** | PHP 7.4 | **Typed properties**, arrow functions `fn()`, preloading, spread operator `...`, null coalescing assignment `??=`, FFI |
| **2020** | **PHP 8.0** | **JIT Compiler**, Union types, Named arguments, Attributes `#[Attr]`, Match expression, Constructor promotion, `str_contains`, `str_starts/ends_with`, `fdiv`, `WeakMap`, `Stringable` |
| **2021** | PHP 8.1 | **Enums**, `readonly` properties, `never` return, Fibers, `final` constants, `array_is_list`, `fsync` |
| **2022** | PHP 8.2 | **Readonly classes**, `allow_dynamic`/`#[SensitiveParameter]`, `Random` extension, `true` type, DNF types |
| **2023** | PHP 8.3 | **Typed class constants**, `json_validate`, `mb_ucfirst/lcfirst`, `stream_context_set_options`, `#[\Override]`, `Randomizer` improvements |
| **2024** | **PHP 8.4** | **Property hooks**, **Asymmetric visibility**, `array_find`, `bcdiv`/`bcmod`, `DOM\HTMLDocument`, `htmlspecialchars` `$flags` default change |

> **Soporte actual (nov 2026):**
> - PHP 8.3: **Active support** (hasta nov 2025), security hasta nov 2026
> - PHP 8.2: **Security only** (hasta dic 2025)
> - PHP 8.1: **EOL** (dic 2024)
> - PHP 8.4: Active support (lanzado nov 2024)

### 1.3 Características clave modernas

| Característica | Versión | Descripción |
|----------------|---------|-------------|
| **JIT Compiler** | 8.0 | Just-In-Time compilation para CPU-intensive workloads |
| **Union Types** | 8.0 | `int|string`, `?Type` = `Type|null` |
| **Enums** | 8.1 | Backed (int/string) y Pure, con métodos |
| **Readonly** | 8.1/8.2 | Properties y classes inmutables tras init |
| **Attributes** | 8.0 | Metadatos nativos `#[Attribute]` (reemplaza docblocks) |
| **Match Expression** | 8.0 | Switch exhaustivo, retorna valor, strict comparison |
| **Constructor Promotion** | 8.0 | `public function __construct(public string $name) {}` |
| **Fibers** | 8.1 | Concurrencia cooperativa (green threads) |
| **Property Hooks** | 8.4 | `get`/`set` hooks en propiedades (virtual, lazy, validation) |
| **Asymmetric Visibility** | 8.4 | `public private(set) string $name;` |

---

## 2. Instalación, toolchain y ecosistema

### 2.1 Instalación por SO

```bash
# Ubuntu/Debian (ondrej PPA - versiones actualizadas)
sudo apt update && sudo apt install -y software-properties-common
sudo add-apt-repository -y ppa:ondrej/php
sudo apt update
sudo apt install php8.3 php8.3-cli php8.3-fpm php8.3-xml php8.3-mbstring \
    php8.3-curl php8.3-zip php8.3-gd php8.3-mysql php8.3-pgsql \
    php8.3-redis php8.3-xdebug php8.3-intl php8.3-bcmath php8.3-soap

# Verificar
php -v
php -m  # Módulos cargados

# macOS (Homebrew)
brew install php@8.3
brew link --overwrite --force php@8.3

# Windows: descargar binarios de windows.php.net
# O usar Docker (recomendado para consistencia)
```

### 2.2 Docker (recomendado para dev/prod)

```dockerfile
# Dockerfile.dev
FROM php:8.3-fpm-alpine

# Extensiones
RUN apk add --no-cache \
    linux-headers \
    $PHPIZE_DEPS \
    icu-dev \
    oniguruma-dev \
    libzip-dev \
    postgresql-dev \
    && docker-php-ext-install -j$(nproc) \
    pdo_pgsql \
    pdo_mysql \
    bcmath \
    intl \
    mbstring \
    zip \
    opcache \
    && pecl install xdebug redis \
    && docker-php-ext-enable xdebug redis

# Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

# Xdebug config
RUN echo "xdebug.mode=develop,debug,coverage" >> /usr/local/etc/php/conf.d/xdebug.ini \
    && echo "xdebug.client_host=host.docker.internal" >> /usr/local/etc/php/conf.d/xdebug.ini \
    && echo "xdebug.start_with_request=yes" >> /usr/local/etc/php/conf.d/xdebug.ini
```

```yaml
# docker-compose.yml
services:
  php:
    build:
      context: .
      dockerfile: Dockerfile.dev
    volumes:
      - .:/var/www/html
    environment:
      PHP_OPCACHE_VALIDATE_TIMESTAMPS: 1
  
  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - .:/var/www/html
      - ./docker/nginx.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - php
  
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

### 2.3 Composer: gestor de dependencias

```bash
# Instalar
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

# Uso básico
composer require laravel/framework symfony/console
composer require --dev phpunit/phpunit phpstan/phpstan
composer install              # Instala de vendor/
composer update               # Actualiza composer.lock
composer outdated             # Paquetes desactualizados
composer show                 # Lista instalados
composer why vendor/package   # Por qué se requiere
composer audit                # Vulnerabilidades (requiere composer 2.4+)
composer validate             # Valida composer.json
```

### 2.4 `composer.json` completo

```json
{
  "name": "vendor/mi-proyecto",
  "type": "project",
  "description": "Descripción",
  "license": "MIT",
  "minimum-stability": "stable",
  "prefer-stable": true,
  "require": {
    "php": ">=8.3",
    "ext-pdo": "*",
    "ext-json": "*",
    "ext-mbstring": "*",
    "ext-intl": "*",
    "doctrine/orm": "^3.2",
    "symfony/console": "^7.0",
    "symfony/http-client": "^7.0",
    "vlucas/phpdotenv": "^5.6",
    "ramsey/uuid": "^4.7"
  },
  "require-dev": {
    "phpunit/phpunit": "^11.0",
    "pestphp/pest": "^3.0",
    "phpstan/phpstan": "^1.11",
    "psalm/plugin-phpunit": "^2.0",
    "rector/rector": "^1.2",
    "friendsofphp/php-cs-fixer": "^3.50",
    "qossmic/deptrac-shim": "^2.0",
    "infection/infection": "^0.27"
  },
  "config": {
    "allow-plugins": {
      "pestphp/pest-plugin": true,
      "phpstan/extension-installer": true
    },
    "optimize-autoloader": true,
    "sort-packages": true,
    "platform": {
      "php": "8.3.0"
    }
  },
  "autoload": {
    "psr-4": {
      "App\\": "src/"
    }
  },
  "autoload-dev": {
    "psr-4": {
      "Tests\\": "tests/"
    }
  },
  "scripts": {
    "test": "pest",
    "test:coverage": "pest --coverage",
    "stan": "phpstan analyse --memory-limit=512M",
    "psalm": "psalm --no-cache",
    "cs:fix": "php-cs-fixer fix --diff",
    "cs:check": "php-cs-fixer fix --dry-run --diff",
    "rector": "rector process --dry-run",
    "deptrac": "deptrac analyse",
    "infection": "infection --min-msi=80 --min-covered-msi=80"
  }
}
```

### 2.4 Configuración PHP (`php.ini` producción)

```ini
; php.ini producción
memory_limit = 256M
max_execution_time = 30
max_input_vars = 3000
post_max_size = 20M
upload_max_filesize = 20M

; OPcache
opcache.enable = 1
opcache.enable_cli = 1
opcache.memory_consumption = 256
opcache.interned_strings_buffer = 16
opcache.max_accelerated_files = 20000
opcache.validate_timestamps = 0
opcache.save_comments = 1
opcache.preload = /var/www/html/config/preload.php
opcache.jit_buffer_size = 128M
opcache.jit = 1255  # tracing + function inline

; Seguridad
expose_php = Off
display_errors = Off
display_startup_errors = Off
log_errors = On
error_log = /var/log/php_errors.log
session.cookie_httponly = 1
session.cookie_secure = 1
session.cookie_samesite = "Lax"
session.use_strict_mode = 1

; Extensiones
extension=pdo_pgsql
extension=pdo_mysql
extension=redis
extension=bcmath
extension=intl
extension=zip
extension=opcache
```

---

## 3. Sintaxis y semántica modernas (PHP 8.x)

### 3.1 Hola mundo

```php
<?php
// Archivo: index.php
echo "¡Hola, PHP 8.3!";
```

```bash
php -S localhost:8000  # Servidor built-in
# O: php index.php
```

### 3.2 Tags y encoding

```php
<?php
// Solo <?php y ?> (short tags <? ?> requieren short_open_tag=On, no recomendado)
// <?php echo 'hola'; ?>  // En templates
// <?= $variable ?>      // Short echo tag (siempre disponible desde PHP 5.4)

// Encoding: UTF-8 sin BOM
declare(strict_types=1);  // Strict typing por archivo (recomendado siempre)
```

### 3.3 Variables y type declarations

```php
// Tipado estricto (declare(strict_types=1) requerido para scalar types)
declare(strict_types=1);

function sumar(int $a, int $b): int {
    return $a + $b;
}

sumar(1, 2);      // OK
sumar('1', '2');  // TypeError en strict mode
```

### 3.4 Nullsafe operator y coalescing

```php
// Nullsafe operator (PHP 8.0)
$pais = $usuario?->direccion?->pais?->nombre ?? 'Desconocido';

// Null coalescing (PHP 7.0)
$valor = $array['clave'] ?? 'default';

// Null coalescing assignment (PHP 7.4)
$config['debug'] ??= false;
```

### 3.5 Match expression (PHP 8.0)

```php
$mensaje = match ($estado) {
    'pendiente' => 'Esperando...',
    'procesando', 'enviando' => 'En curso...',
    'completado' => '¡Listo!',
    'error' => 'Falló: ' . ($error ?? 'desconocido'),
    default => 'Estado desconocido',
);

// Match con tipos (PHP 8.0+)
$resultado = match (true) {
    $x > 10 => 'grande',
    $x > 5 => 'mediano',
    default => 'pequeño',
});
```

### 3.6 Constructor promotion (PHP 8.0)

```php
class Usuario {
    public function __construct(
        public readonly string $nombre,
        public string $email,
        private int $intentos = 0,
        protected string $rol = 'usuario'
    ) {}
}

$u = new Usuario('Ana', 'ana@ejemplo.com');
// $u->nombre = 'Otro';  // Error: readonly
```

### 3.7 Attributes (PHP 8.0) - Metadatos nativos

```php
#[Attribute(Attribute::TARGET_CLASS | Attribute::TARGET_METHOD)]
class Ruta {
    public function __construct(
        public string $path,
        public string $method = 'GET'
    ) {}
}

#[Ruta('/usuarios', 'GET')]
class UsuarioController {
    #[Ruta('/perfil', 'GET')]
    public function perfil() { }
}

// Leer attributes
$attrs = (new ReflectionClass(UsuarioController::class))->getAttributes(Ruta::class);
foreach ($attrs as $attr) {
    $ruta = $attr->newInstance();
    echo $ruta->path;  // '/usuarios'
}
```

### 3.8 Enums (PHP 8.1)

```php
// Pure enum
enum Estado: string {
    case Pendiente = 'pending';
    case Procesando = 'processing';
    case Completado = 'completed';
    case Error = 'error';
    
    public function etiqueta(): string {
        return match($this) {
            self::Pendiente => '⏳ Pendiente',
            self::Procesando => '⚙️ Procesando',
            self::Completado => '✅ Completado',
            self::Error => '❌ Error',
        };
    }
}

// Backed enum (int|string)
enum Prioridad: int {
    case Baja = 1;
    case Media = 2;
    case Alta = 3;
    case Critica = 4;
}

// Uso
$estado = Estado::Pendiente;
echo $estado->value;        // 'pending'
echo $estado->etiqueta();   // '⏳ Pendiente'
echo Estado::from('pending');  // Estado::Pendiente
echo Estado::tryFrom('x') ?? 'desconocido';
```

### 3.9 Readonly (PHP 8.1/8.2)

```php
// Readonly property (8.1)
class DTO {
    public readonly string $id;
    public readonly string $nombre;
    
    public function __construct(string $id, string $nombre) {
        $this->id = $id;
        $this->nombre = $nombre;
    }
}

// Readonly class (8.2) - todas las props readonly implícitamente
readonly class Configuracion {
    public string $apiKey;
    public int $timeout = 30;
    public bool $debug = false;
    
    public function __construct(
        public string $apiKey,
        public int $timeout = 30,
        public bool $debug = false
    ) {}
}
```

### 3.10 Property Hooks (PHP 8.4)

```php
class Usuario {
    // Virtual property (computed)
    public string $nombreCompleto {
        get => $this->nombre . ' ' . $this->apellido;
    }
    
    // Lazy initialization
    private ?Perfil $perfil = null;
    public Perfil $perfil {
        get => $this->perfil ??= $this->cargarPerfil();
        set => $this->perfil = $value;
    }
    
    // Validation en set
    private int $edad = 0;
    public int $edad {
        get => $this->edad;
        set(int $value) {
            if ($value < 0 || $value > 150) {
                throw new InvalidArgumentException('Edad inválida');
            }
            $this->edad = $value;
        }
    }
    
    // Asymmetric visibility (8.4)
    public private(set) string $email;  // public get, private set
}
```

---

## 4. Sistema de tipos: tipado gradual estricto

### 4.1 Tipos escalares

```php
declare(strict_types=1);

function procesar(
    int $entero,
    float $decimal,
    string $texto,
    bool $bandera
): void { }

// Union types (PHP 8.0)
function formatear(int|float|string $valor): string {
    return (string)$valor;
}

// Nullable (PHP 7.1/8.0)
function buscar(?string $termino): ?array {
    if ($termino === null) return null;
    return ['resultado' => $termino];
}

// Mixed (PHP 8.0) - cualquier tipo
function log(mixed $valor): void {
    var_dump($valor);
}

// Never (PHP 8.1) - nunca retorna
function lanzar(string $msg): never {
    throw new Exception($msg);
}

// True/False (PHP 8.2/8.4) - literal types
function siempreVerdadero(): true {
    return true;
}

function filtro(bool|true $valor): true {  // true es subtype de bool
    return true;
}
```

### 4.2 Tipos compuestos

```php
// Array shapes (PHPDoc, soportado por PHPStan/Psalm)
/** @param array{id: int, nombre: string, email?: string} $usuario */
function crearUsuario(array $usuario): void { }

// Iterable / Traversable
function procesarIterable(iterable $items): void {
    foreach ($items as $item) { }
}

// Callable
function ejecutar(callable $fn, mixed ...$args): mixed {
    return $fn(...$args);
}

// Object (PHP 7.2) - cualquier objeto
function clonar(object $obj): object {
    return clone $obj;
}

// Class/Interface como tipo
interface Logger { public function log(string $msg): void; }
function registrar(Logger $logger): void { }
```

### 4.3 Generics (via PHPDoc - PHP no tiene generics nativos)

```php
/** @template T */
/** @param list<T> $items */
/** @return T|null */
function primero(array $items): mixed {
    return $items[0] ?? null;
}

/** @template T */
/** @extends Collection<T> */
class Coleccion extends ArrayObject {
    /** @return T|null */
    public function primero(): mixed {
        return $this->count() > 0 ? $this[0] : null;
    }
}
```

---

## 5. Variables, constantes y operadores

### 5.1 Variables

```php
$variable = 'valor';           // Dinámico
$$variable = 'dinamico';       // Variable variable (evitar)
${'var' . 'name'} = 'valor';   // Variable variable con expresión

// Superglobals
$_GET, $_POST, $_REQUEST, $_SERVER, $_ENV, $_COOKIE, $_SESSION, $_FILES, $GLOBALS

// Variable destructuring (PHP 7.1)
[$a, $b, $c] = [1, 2, 3];
['clave' => $valor] = ['clave' => 'valor'];
```

### 5.2 Constantes

```php
const PI = 3.14159;                    // Global
define('MAX_INTENTOS', 3);             // Runtime
const ARRAY_CONST = [1, 2, 3];         // Array const (PHP 5.6+)

class Config {
    public const TIMEOUT = 30;         // Class constant
    final public const VERSION = '1.0'; // Final constant (PHP 8.1+)
    
    // Typed constants (PHP 8.3)
    public const string API_URL = 'https://api.ejemplo.com';
    public const int MAX_SIZE = 1024 * 1024;
}
```

### 5.3 Operadores

```php
// Aritméticos
+  -  *  /  %  ** (pow)

// Asignación
=  +=  -=  *=  /=  %=  **=  .=  &=  |=  ^=  <<=  >>=  ??=

// Comparación
==   ===   !=   !==   <   >   <=   >=   <=> (spaceship)

// Lógicos
&&  ||  !   and  or  xor

// Bitwise
&  |  ^  ~  <<  >>

// String
.  .=

// Array
+  (union)  ==  ===  !=  !==
```

### 5.4 Operadores modernos

```php
// Nullsafe
$obj?->metodo()?->propiedad ?? 'default';

// Spaceship (PHP 7.0)
1 <=> 2;   // -1
1 <=> 1;   // 0
2 <=> 1;   // 1

// Spread en arrays (PHP 7.4)
$arr = [1, 2, ...[3, 4], 5];  // [1,2,3,4,5]
$arr = [...$arr1, ...$arr2];

// Named arguments (PHP 8.0)
function crear(string $nombre, int $edad = 18, bool $activo = true) {}
crear(nombre: 'Ana', activo: false);  // edad = 18 por defecto
```

---

## 6. Control de flujo y match expression

### 6.1 `if` / `else` / `elseif`

```php
if ($condicion) {
    // ...
} elseif ($otra) {
    // ...
} else {
    // ...
}

// Ternario
$resultado = $condicion ? 'sí' : 'no';

// Elvis (PHP 5.3)
$valor = $expresion ?: 'default';  // Equivale a $expresion ? $expresion : 'default'

// Null coalescing (PHP 7.0)
$valor = $variable ?? 'default';
```

### 6.2 `match` (PHP 8.0) - Exhaustivo, retorna valor, strict

```php
$mensaje = match ($codigo) {
    200, 201 => 'Éxito',
    400 => 'Bad Request',
    401 => 'No autorizado',
    404 => 'No encontrado',
    500 => 'Error servidor',
    default => 'Desconocido',
};

// Con tipos complejos
$resultado = match (true) {
    $x instanceof ExcepcionA => 'Tipo A',
    $x instanceof ExcepcionB => 'Tipo B',
    default => 'Otro',
);
```

### 6.3 Bucles

```php
// for
for ($i = 0; $i < 10; $i++) { }

// foreach (arrays/iterables)
foreach ($array as $clave => $valor) { }

// while / do-while
while ($condicion) { }
do { } while ($condicion);

// break / continue con niveles
for ($i = 0; $i < 3; $i++) {
    for ($j = 0; $j < 3; $j++) {
        if ($i === 1 && $j === 1) break 2;  // Sale de ambos bucles
    }
}
```

---

## 7. Funciones, closures y arrow functions

### 7.1 Funciones

```php
// Declaración
function sumar(int $a, int $b): int {
    return $a + $b;
}

// Parámetros con default
function saludar(string $nombre = 'Mundo', bool $formal = false): string {
    return $formal ? "Estimado $nombre" : "Hola $nombre";
}

// Variádica
function sumarTodos(int ...$numeros): int {
    return array_sum($numeros);
}
sumarTodos(1, 2, 3);  // 6

// Referencia
function incrementar(int &$numero): void {
    $numero++;
}
$n = 5;
incrementar($n);  // $n = 6

// Generator (yield)
function *generador(int $n): Generator {
    for ($i = 0; $i < $n; $i++) {
        yield $i;
    }
}
foreach (generador(3) as $v) { echo $v; }  // 0 1 2
```

### 7.2 Arrow functions (PHP 7.4)

```php
// Sintaxis: fn(params) => expression
$cuadrado = fn(int $x) => $x * $x;

// Captura automática de variables del scope padre (by-value)
$multiplicador = 3;
$multiplicar = fn(int $x) => $x * $multiplicador;
// Equivalente a: function(int $x) use ($multiplicador) { return $x * $multiplicador; }

// Uso común con array functions
$numeros = [1, 2, 3, 4, 5];
$pares = array_filter($numeros, fn($n) => $n % 2 === 0);
$dobles = array_map(fn($n) => $n * 2, $numeros);
$suma = array_reduce($numeros, fn($carry, $n) => $carry + $n, 0);
```

### 7.3 Closures (funciones anónimas completas)

```php
$saludar = function(string $nombre): string {
    return "Hola $nombre";
};

// BindTo (cambiar $this scope)
class A { private $valor = 10; }
$closure = function() { return $this->valor; };
$bound = $closure->bindTo(new A(), A::class);
echo $bound();  // 10

// Closure::fromCallable
$fn = Closure::fromCallable('strlen');
$fn('hola');  // 4
```

---

## 8. Programación orientada a objetos moderna

### 8.1 Clases, visibilidad, herencia

```php
abstract class Entidad {
    protected int $id;
    
    public function __construct(int $id) {
        $this->id = $id;
    }
    
    public function getId(): int {
        return $this->id;
    }
    
    abstract public function serializar(): string;
}

class Usuario extends Entidad {
    public readonly string $email;
    private string $passwordHash;
    
    public function __construct(
        int $id,
        public string $nombre,
        string $email,
        string $password
    ) {
        parent::__construct($id);
        $this->email = $email;
        $this->passwordHash = password_hash($password, PASSWORD_ARGON2ID);
    }
    
    public function verificarPassword(string $password): bool {
        return password_verify($password, $this->passwordHash);
    }
    
    public function serializar(): string {
        return json_encode([
            'id' => $this->id,
            'nombre' => $this->nombre,
            'email' => $this->email,
        ]);
    }
}

// Final class (no extensible)
final class Configuracion {
    // ...
}
```

### 8.2 Interfaces y traits

```php
interface Serializavel {
    public function serializar(): string;
    public static function deserializar(string $data): self;
}

trait Timestampable {
    private DateTimeImmutable $creadoEn;
    private DateTimeImmutable $actualizadoEn;
    
    public function getCreadoEn(): DateTimeImmutable {
        return $this->creadoEn;
    }
    
    public function setActualizadoEn(): void {
        $this->actualizadoEn = new DateTimeImmutable();
    }
}

class Articulo extends Entidad implements Serializavel {
    use Timestampable;
    
    public function __construct(
        int $id,
        public readonly string $titulo,
        public string $contenido
    ) {
        parent::__construct($id);
        $this->creadoEn = new DateTimeImmutable();
        $this->actualizadoEn = new DateTimeImmutable();
    }
    
    public function serializar(): string {
        return json_encode([
            'id' => $this->id,
            'titulo' => $this->titulo,
            'creado_en' => $this->creadoEn->format('c'),
        ]);
    }
    
    public static function deserializar(string $data): self {
        $arr = json_decode($data, true);
        return new self($arr['id'], $arr['titulo'], '');
    }
}
```

### 8.3 Magic methods

```php
class Contenedor {
    private array $datos = [];
    
    public function __get(string $nombre): mixed {
        return $this->datos[$nombre] ?? null;
    }
    
    public function __set(string $nombre, mixed $valor): void {
        $this->datos[$nombre] = $valor;
    }
    
    public function __isset(string $nombre): bool {
        return isset($this->datos[$nombre]);
    }
    
    public function __unset(string $nombre): void {
        unset($this->datos[$nombre]);
    }
    
    public function __call(string $nombre, array $argumentos): mixed {
        throw new BadMethodCallError("Método $nombre no existe");
    }
    
    public static function __callStatic(string $nombre, array $argumentos): mixed {
        // ...
    }
    
    public function __serialize(): array {
        return $this->datos;
    }
    
    public function __unserialize(array $data): void {
        $this->datos = $data;
    }
    
    public function __debugInfo(): ?array {
        return ['datos' => $this->datos, 'count' => count($this->datos)];
    }
}
```

### 8.4 `::class`, `self`, `static`, `parent`

```php
class Base {
    public static function quienSoy(): string {
        return static::class;  // Late static binding
    }
}

class Hija extends Base {}

Hija::quienSoy();  // 'Hija'

// self::class = clase donde está escrito
// static::class = clase en runtime
// parent::clase = padre
```

---

## 9. Interfaces, traits, enums y readonly

### 9.1 Interfaces modernas

```php
// Interface con default implementation (PHP 8.0+)
interface Logger {
    public function log(string $level, string $message): void;
    
    public function info(string $message): void {
        $this->log('info', $message);
    }
    
    public function error(string $message): void {
        $this->log('error', $message);
    }
}

// Interface segregada (ISP)
interface Lectura {
    public function leer(int $id): mixed;
}

interface Escritura {
    public function escribir(mixed $data): void;
}

interface Repositorio extends Lectura, Escritura { }
```

### 9.2 Traits avanzados

```php
trait Identificable {
    public readonly string $uuid;
    
    public function __construct() {
        $this->uuid = (string)Uuid::uuid4();
    }
}

trait SoftDeletes {
    private ?DateTimeImmutable $eliminadoEn = null;
    
    public function eliminar(): void {
        $this->eliminadoEn = new DateTimeImmutable();
    }
    
    public function estaEliminado(): bool {
        return $this->eliminadoEn !== null;
    }
    
    // Conflict resolution
    public function getEliminadoEn(): ?DateTimeImmutable {
        return $this->eliminadoEn;
    }
}

class Usuario {
    use Identificable, SoftDeletes, Timestampable {
        Timestampable::getCreadoEn insteadof SoftDeletes;
        SoftDeletes::getEliminadoEn as getEliminadoEnTrait;
    }
}
```

---

## 10. Arrays, colecciones e iteradores

### 10.1 Arrays (ordered maps)

```php
// Creación
$array = [1, 2, 3];           // Indexado
$array = ['a' => 1, 'b' => 2]; // Asociativo
$array = [];                   // Vacío

// Acceso
$array[0] = 'nuevo';
$valor = $array['clave'] ?? 'default';

// Funciones array modernas
array_is_list($array);        // PHP 8.1: true si claves 0..n-1
array_find($array, fn($v) => $v > 5);  // PHP 8.4: primer match
array_find_key($array, fn($v) => $v > 5); // PHP 8.4

// Spread (PHP 7.4)
$merged = [...$arr1, ...$arr2];

// Destructuring
[$primero, $segundo, ...$resto] = $array;
['clave' => $valor] = $array;
```

### 10.2 Colecciones tipadas (Doctrine Collections / Laravel Collections)

```php
// Doctrine Collections
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;

class Usuario {
    /** @var Collection<int, Publicacion> */
    private Collection $publicaciones;
    
    public function __construct() {
        $this->publicaciones = new ArrayCollection();
    }
    
    public function getPublicaciones(): Collection {
        return $this->publicaciones;
    }
    
    public function addPublicacion(Publicacion $p): self {
        if (!$this->publicaciones->contains($p)) {
            $this->publicaciones->add($p);
        }
        return $this;
    }
}

// Laravel Collections (standalone: illuminate/collections)
use Illuminate\Support\Collection;

$coleccion = collect([1, 2, 3, 4, 5])
    ->filter(fn($n) => $n % 2 === 0)
    ->map(fn($n) => $n * 2)
    ->sum();  // 12
```

### 10.3 Iteradores y Generators

```php
// Iterator interface
class Rango implements Iterator {
    private int $inicio, $fin, $actual;
    
    public function __construct(int $inicio, int $fin) {
        $this->inicio = $inicio;
        $this->fin = $fin;
    }
    
    public function rewind(): void { $this->actual = $this->inicio; }
    public function current(): mixed { return $this->actual; }
    public function key(): mixed { return $this->actual; }
    public function next(): void { $this->actual++; }
    public function valid(): bool { return $this->actual <= $this->fin; }
}

foreach (new Rango(1, 3) as $n) { echo $n; }  // 1 2 3

// Generator (yield) - más simple
function rango(int $inicio, int $fin): Generator {
    for ($i = $inicio; $i <= $fin; $i++) {
        yield $i;
    }
}

foreach (rango(1, 3) as $n) { echo $n; }

// Generator con keys
function pares(): Generator {
    yield 2 => 'dos';
    yield 4 => 'cuatro';
}
foreach (pares() as $k => $v) { echo "$k: $v\n"; }
```

### 10.3 `ArrayObject` y `ArrayAccess`

```php
class Coleccion extends ArrayObject {
    public function offsetGet(mixed $key): mixed {
        return parent::offsetGet($key) ?? 'default';
    }
}

$col = new Coleccion(['a' => 1]);
echo $col['b'];  // 'default'
```

---

## 11. Manejo de errores: Exceptions, Throwable, Result

### 11.1 Exception hierarchy

```
Throwable
├── Error (engine errors)
│   ├── TypeError
│   ├── ArgumentCountError
│   ├── ArithmeticError
│   └── AssertionError
└── Exception (user exceptions)
    ├── LogicException
    │   ├── InvalidArgumentException
    │   ├── DomainException
    │   ├── LengthException
    │   └── OutOfRangeException
    └── RuntimeException
        ├── UnexpectedValueException
        ├── OverflowException
        └── ...
```

### 11.2 Try/Catch/Finally

```php
try {
    $resultado = operacionRiesgosa();
} catch (InvalidArgumentException $e) {
    logger()->error('Argumento inválido: ' . $e->getMessage());
    throw new HttpException(400, $e->getMessage(), $e);  // Chain
} catch (Throwable $e) {  // Catch all (Error + Exception)
    logger()->critical('Error crítico', ['exception' => $e]);
    throw $e;
} finally {
    // Cleanup (siempre ejecuta)
    $lock->release();
}

// Multiple catch (PHP 7.1)
try { } catch (TipoA | TipoB $e) { }

// Catch sin variable (PHP 8.0)
try { } catch (MiExcepcion) { }
```

### 11.3 Custom Exceptions

```php
class DominioExcepcion extends Exception {
    public function __construct(
        public readonly string $codigo,
        string $mensaje = '',
        int $codigoHttp = 400,
        ?Throwable $previous = null
    ) {
        parent::__construct($mensaje, $codigoHttp, $previous);
    }
}

class UsuarioNoEncontrado extends DominioExcepcion {
    public function __construct(string $id) {
        parent::__construct('usuario_no_encontrado', "Usuario $id no encontrado", 404);
    }
}
```

### 11.4 Result Pattern (funcional, sin exceptions)

```php
// package: spatie/result-type o custom
abstract class Result {
    public static function ok(mixed $value): self { return new Ok($value); }
    public static function err(Throwable $error): self { return new Err($error); }
    
    abstract public function isOk(): bool;
    abstract public function unwrap(): mixed;
    abstract public function unwrapOr(mixed $default): mixed;
    abstract public function map(callable $fn): self;
    abstract public function mapErr(callable $fn): self;
}

final class Ok extends Result {
    public function __construct(public readonly mixed $value) {}
    public function isOk(): bool { return true; }
    public function unwrap(): mixed { return $this->value; }
    public function unwrapOr(mixed $default): mixed { return $this->value; }
    public function map(callable $fn): self { return Result::ok($fn($this->value)); }
    public function mapErr(callable $fn): self { return $this; }
}

final class Err extends Result {
    public function __construct(public readonly Throwable $error) {}
    public function isOk(): bool { return false; }
    public function unwrap(): mixed { throw $this->error; }
    public function unwrapOr(mixed $default): mixed { return $default; }
    public function map(callable $fn): self { return $this; }
    public function mapErr(callable $fn): self { return Result::err($fn($this->error)); }
}

// Uso
function dividir(int $a, int $b): Result {
    if ($b === 0) return Result::err(new DivisionByZeroError());
    return Result::ok($a / $b);
}

dividir(10, 2)
    ->map(fn($x) => $x * 2)
    ->map(fn($x) => "Resultado: $x")
    ->unwrapOr('Error');  // "Resultado: 10"
```

---

## 12. Programación asíncrona: Fibers, ReactPHP, Swoole

### 12.1 Fibers (PHP 8.1) - Concurrencia cooperativa

```php
$fiber = new Fiber(function (): void {
    $valor = Fiber::suspend('hola');
    echo "Reanudado con: $valor\n";
    Fiber::suspend('mundo');
});

$valor = $fiber->start();      // 'hola'
$valor = $fiber->resume('PHP'); // 'mundo'
$fiber->resume('!');           // Fiber termina
```

```php
// Promise-like con Fibers
function asyncSleep(float $seconds): Fiber {
    return new Fiber(function () use ($seconds) {
        $start = microtime(true);
        while (microtime(true) - $start < $seconds) {
            Fiber::suspend(null);
        }
    });
}

// Event loop simple
$fibers = [
    asyncSleep(1.0),
    asyncSleep(0.5),
    asyncSleep(1.5),
];

while (!empty($fibers)) {
    foreach ($fibers as $i => $fiber) {
        if (!$fiber->isTerminated()) {
            $fiber->resume();
        } else {
            unset($fibers[$i]);
        }
    }
}
```

### 12.2 ReactPHP (Event loop, promises, streams)

```bash
composer require react/http react/promise react/stream
```

```php
use React\Http\HttpServer;
use React\Http\Message\Response;
use React\EventLoop\Factory;
use Psr\Http\Message\ServerRequestInterface;

$loop = Factory::create();

$server = new HttpServer(function (ServerRequestInterface $request) {
    return new Response(200, ['Content-Type' => 'text/plain'], "¡Hola ReactPHP!");
});

$socket = new React\Socket\SocketServer('0.0.0.0:8080', $loop);
$server->listen($socket);

echo "Servidor en http://localhost:8080\n";
$loop->run();
```

### 12.3 Swoole (High-performance, coroutines, HTTP server)

```bash
pecl install swoole
# O: composer require swoole/ide-helper
```

```php
use Swoole\Http\Server;
use Swoole\Http\Request;
use Swoole\Http\Response;

$server = new Server('0.0.0.0', 9501);
$server->set([
    'worker_num' => 4,
    'task_worker_num' => 2,
    'enable_coroutine' => true,
    'max_request' => 10000,
]);

$server->on('Request', function (Request $req, Response $resp) {
    // Coroutine automática por request
    $resp->header('Content-Type', 'text/plain');
    $resp->end("¡Hola Swoole! PID: " . getmypid());
});

$server->on('Task', function ($serv, $taskId, $workerId, $data) {
    // Task worker (background)
    sleep(2);
    $serv->finish("Task $taskId done");
});

$server->on('Finish', function ($serv, $taskId, $data) {
    echo "Task finished: $data\n";
});

$server->start();
```

### 12.4 OpenSwoole / Swoole vs ReactPHP vs Amp

| Característica | Swoole/OpenSwoole | ReactPHP | Amp |
|----------------|-------------------|----------|-----|
| **Arquitectura** | C extension, multi-thread | Pure PHP, single-thread | Pure PHP, single-thread |
| **Coroutines** | Nativas (stackful) | Fibers (PHP 8.1+) / Generators | Generators / Fibers |
| **Performance** | Máximo (native) | Bueno | Bueno |
| **Ecosistema** | HTTP, WebSocket, gRPC, ORM | HTTP, DNS, Stream, DB | HTTP, WebSocket, DB |
| **Curva aprendizaje** | Media | Baja | Media |

---

## 13. Composer y gestión de dependencias

### 13.1 Autoloading (PSR-4)

```json
// composer.json
{
  "autoload": {
    "psr-4": {
      "App\\": "src/",
      "Domain\\": "src/Domain/"
    },
    "files": ["src/helpers.php"]
  },
  "autoload-dev": {
    "psr-4": {
      "Tests\\": "tests/"
    }
  }
}
```

```bash
composer dump-autoload -o  # Optimizado para producción
composer dump-autoload -a  # Classmap authoritativo
```

### 13.2 Scripts y hooks

```json
"scripts": {
  "post-install-cmd": [
    "@php artisan optimize:clear",
    "@php artisan package:discover --ansi"
  ],
  "post-update-cmd": [
    "@php artisan optimize:clear"
  ],
  "test": "pest",
  "stan": "phpstan analyse",
  "cs": "php-cs-fixer fix"
}
```

### 13.3 Plugins útiles

```bash
# Plugin para paralelizar installs
composer require --dev hirak/prestissimo  # Composer 1.x (built-in en 2.x)

# Plugin para security audit
composer require --dev sensiolabs/security-checker  # Legacy
# Ahora: composer audit (built-in 2.4+)

# Version constraints
composer require "vendor/package:^1.2"  // >=1.2.0 <2.0.0
composer require "vendor/package:~1.2"  // >=1.2.0 <1.3.0
composer require "vendor/package:1.2.*" // >=1.2.0 <1.3.0
```

### 13.4 Private packages (Satis / Private Packagist)

```bash
# Satis (self-hosted)
composer create-project composer/satis --stability=dev --keep-vcs
# Edita satis.json con repositorios privados
php bin/satis build satis.json public/

# Configurar en composer.json del proyecto
{
  "repositories": [
    { "type": "composer", "url": "https://satis.miempresa.com" }
  ],
  "config": {
    "github-oauth": { "github.com": "token" }
  }
}
```

---

## 14. Bases de datos: PDO, Doctrine ORM, Eloquent

### 14.1 PDO (PHP Data Objects) - Nativo

```php
$dsn = 'pgsql:host=localhost;dbname=app;port=5432';
$pdo = new PDO($dsn, 'usuario', 'password', [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES => false,  // Native prepares
    PDO::MYSQL_ATTR_USE_BUFFERED_QUERY => true,
]);

// Prepared statements (SQL injection prevention)
$stmt = $pdo->prepare('SELECT * FROM usuarios WHERE email = ? AND activo = ?');
$stmt->execute(['ana@ejemplo.com', true]);
$usuario = $stmt->fetch();  // array|false

// Transacciones
$pdo->beginTransaction();
try {
    $pdo->exec('INSERT ...');
    $pdo->exec('UPDATE ...');
    $pdo->commit();
} catch (Throwable $e) {
    $pdo->rollBack();
    throw $e;
}
```

### 14.2 Doctrine ORM (Enterprise, standalone)

```bash
composer require doctrine/orm doctrine/annotations symfony/cache
```

```php
// Entity
#[Entity]
#[Table(name: 'usuarios')]
class Usuario {
    #[Id, GeneratedValue, Column(type: 'integer')]
    private int $id;
    
    #[Column(type: 'string', length: 100, unique: true)]
    private string $email;
    
    #[Column(type: 'string', length: 255)]
    private string $passwordHash;
    
    #[Column(type: 'datetime_immutable')]
    private DateTimeImmutable $creadoEn;
    
    #[OneToMany(targetEntity: Publicacion::class, mappedBy: 'autor')]
    private Collection $publicaciones;
    
    public function __construct(string $email, string $password) {
        $this->email = $email;
        $this->passwordHash = password_hash($password, PASSWORD_ARGON2ID);
        $this->creadoEn = new DateTimeImmutable();
        $this->publicaciones = new ArrayCollection();
    }
    
    // Getters/Setters...
}

// Repository
class UsuarioRepository extends EntityRepository {
    public function findByEmail(string $email): ?Usuario {
        return $this->findOneBy(['email' => $email]);
    }
    
    public function findActivosConPublicaciones(): array {
        return $this->createQueryBuilder('u')
            ->innerJoin('u.publicaciones', 'p')
            ->where('u.activo = true')
            ->getQuery()
            ->getResult();
    }
}

// Uso
$entityManager = EntityManager::create($conn, $config);
$repo = $entityManager->getRepository(Usuario::class);
$usuario = $repo->findByEmail('ana@ejemplo.com');
```

### 14.3 Eloquent (Laravel, standalone: illuminate/database)

```bash
composer require illuminate/database illuminate/events
```

```php
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Usuario extends Model {
    protected $table = 'usuarios';
    protected $fillable = ['nombre', 'email', 'password'];
    protected $hidden = ['password'];
    protected $casts = [
        'creado_en' => 'datetime:immutable',
        'activo' => 'boolean',
    ];
    
    public function publicaciones(): HasMany {
        return $this->hasMany(Publicacion::class);
    }
}

// Uso
Usuario::create(['nombre' => 'Ana', 'email' => 'ana@ejemplo.com', 'password' => Hash::make('123')]);
$usuario = Usuario::where('email', 'ana@ejemplo.com')->first();
$usuario->publicaciones()->where('publicado', true)->get();
```

### 14.4 Query Builders

```php
// Doctrine DBAL QueryBuilder
$qb = $conn->createQueryBuilder();
$usuarios = $qb->select('u.id', 'u.nombre')
    ->from('usuarios', 'u')
    ->where('u.activo = :activo')
    ->setParameter('activo', true)
    ->orderBy('u.nombre', 'ASC')
    ->setMaxResults(20)
    ->fetchAllAssociative();

// Eloquent Query Builder
Usuario::query()
    ->where('activo', true)
    ->whereHas('publicaciones', fn($q) => $q->where('publicado', true))
    ->with(['publicaciones' => fn($q) => $q->latest()->limit(5)])
    ->paginate(15);
```

---

## 15. Testing: PHPUnit, Pest, Infection, ParaTest

### 15.1 Pest (Moderno, sintaxis expresiva)

```bash
composer require --dev pestphp/pest pestphp/pest-plugin-laravel
./vendor/bin/pest --init
```

```php
// tests/Unit/UsuarioTest.php
use App\Models\Usuario;

test('crea usuario con email único', function () {
    $usuario = Usuario::factory()->create(['email' => 'unico@test.com']);
    expect($usuario->email)->toBe('unico@test.com');
});

test('no permite emails duplicados', function () {
    Usuario::factory()->create(['email' => 'dup@test.com']);
    
    expect(fn() => Usuario::factory()->create(['email' => 'dup@test.com']))
        ->toThrow(QueryException::class);
});

test('hash de password usa Argon2', function () {
    $usuario = Usuario::factory()->create(['password' => 'secreto123']);
    expect(password_get_info($usuario->password)['algoName'])
        ->toBe('argon2id');
});

// Data-driven
test('valida emails', function (string $email, bool $valido) {
    expect(validarEmail($email))->toBe($valido);
})->with([
    ['valido@test.com', true],
    ['invalido', false],
    ['@sinusuario.com', false],
]);

// Archivos de snapshot
test('serialización JSON', function () {
    $usuario = Usuario::factory()->make();
    expect($usuario->toJson())->toMatchSnapshot();
});
```

### 15.2 PHPUnit (Clásico, enterprise)

```php
// tests/Unit/CalculadoraTest.php
use PHPUnit\Framework\TestCase;

class CalculadoraTest extends TestCase {
    public function testSuma(): void {
        $this->assertEquals(5, Calculadora::sumar(2, 3));
    }
    
    public function testDivisionPorCero(): void {
        $this->expectException(DivisionByZeroError::class);
        Calculadora::dividir(10, 0);
    }
    
    /**
     * @dataProvider providerSuma
     */
    public function testSumaDataProvider(int $a, int $b, int $esperado): void {
        $this->assertEquals($esperado, Calculadora::sumar($a, $b));
    }
    
    public static function providerSuma(): array {
        return [
            [1, 2, 3],
            [0, 0, 0],
            [-1, 1, 0],
            [100, 200, 300],
        ];
    }
}
```

```bash
./vendor/bin/phpunit --testdox
./vendor/bin/phpunit --coverage-html coverage
```

### 15.3 Infection (Mutation testing)

```bash
composer require --dev infection/infection
./vendor/bin/infection --min-msi=80 --min-covered-msi=80 --threads=4
```

```php
// Infecta código y verifica que tests fallen
// Ejemplo: cambia > por <, true por false, etc.
// Si tests pasan -> mutante sobrevive -> test insuficiente
```

### 15.4 ParaTest (Parallel testing)

```bash
composer require --dev brianium/paratest
./vendor/bin/paratest -p 8 --runner=PHPUnit
./vendor/bin/paratest -p 8 --runner=Pest
```

### 15.5 Test doubles (Mockery / Prophecy)

```php
// Mockery
use Mockery\MockInterface;

$mock = \Mockery::mock(ServicioExterno::class);
$mock->shouldReceive('obtener')
    ->once()
    ->with('clave')
    ->andReturn('valor');

// Prophecy (bundled con PHPUnit)
$profecia = $this->prophesize(ServicioExterno::class);
$profecia->obtener('clave')->willReturn('valor');
$servicio = $profecia->reveal();
```

---

## 16. Frameworks: Laravel, Symfony, API Platform, Slim

### 16.1 Laravel (Full-stack, developer experience)

```bash
composer create-project laravel/laravel mi-app
cd mi-app
php artisan serve
```

```php
// routes/api.php
Route::apiResource('usuarios', UsuarioController::class);

// app/Http/Controllers/UsuarioController.php
class UsuarioController extends Controller {
    public function index(): JsonResponse {
        return response()->json(Usuario::paginate(15));
    }
    
    public function store(StoreUsuarioRequest $request): JsonResponse {
        $usuario = Usuario::create($request->validated());
        return response()->json($usuario, 201);
    }
}

// Form Request (validation)
class StoreUsuarioRequest extends FormRequest {
    public function rules(): array {
        return [
            'nombre' => 'required|string|max:100',
            'email' => 'required|email|unique:usuarios,email',
            'password' => 'required|string|min:8|confirmed',
        ];
    }
}
```

### 16.2 Symfony (Componentes desacoplados, enterprise)

```bash
composer create-project symfony/skeleton mi-app
composer require webapp  # Instala framework bundle
```

```php
// src/Controller/UsuarioController.php
class UsuarioController extends AbstractController {
    #[Route('/api/usuarios', methods: ['GET'])]
    public function index(UsuarioRepository $repo): JsonResponse {
        return $this->json($repo->findAll());
    }
    
    #[Route('/api/usuarios', methods: ['POST'])]
    public function crear(Request $request, ValidatorInterface $validator): JsonResponse {
        $data = json_decode($request->getContent(), true);
        $violations = $validator->validate($data, constraints: new UsuarioConstraints());
        if ($violations->count()) {
            throw new ValidationException($violations);
        }
        // ...
    }
}
```

### 16.3 API Platform (Auto-admin, GraphQL, OpenAPI)

```bash
composer create-project api-platform/api-platform mi-api
```

```php
// src/Entity/Usuario.php
#[ApiResource(
    operations: [
        new GetCollection(),
        new Get(),
        new Post(security: "is_granted('ROLE_ADMIN')"),
        new Put(),
        new Delete(),
    ],
    paginationItemsPerPage: 20,
    order: ['nombre' => 'ASC']
)]
#[ORM\Entity]
class Usuario {
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;
    
    #[ORM\Column(length: 180, unique: true)]
    #[Assert\NotBlank, Assert\Email, Assert\Length(max: 180)]
    private string $email;
    
    // ...
}
```

### 16.4 Slim (Micro-framework, minimalista)

```bash
composer create-project slim/slim-skeleton mi-api
```

```php
// routes.php
$app->group('/api', function (RouteCollectorProxy $group) {
    $group->get('/usuarios', UsuarioController::class . ':listar');
    $group->post('/usuarios', UsuarioController::class . ':crear');
    $group->get('/usuarios/{id}', UsuarioController::class . ':obtener');
});

// Middleware
$app->add(new TuMiddleware());
$app->addBodyParsingMiddleware();
$app->addRoutingMiddleware();
```

---

## 17. Seguridad: XSS, CSRF, SQLi, Supply Chain

### 17.1 XSS (Cross-Site Scripting)

```php
// ❌ MAL: echo directo
echo $_GET['input'];

// ✅ BIEN: htmlspecialchars (siempre con ENT_QUOTES, UTF-8)
echo htmlspecialchars($input, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');

// Helper function
function e(string $string): string {
    return htmlspecialchars($string, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

// En templates (Laravel Blade: {{ $var }} auto-escapes)
// En Symfony Twig: {{ var|e }}
// Raw solo cuando confías: {!! $var !!} / {{ var|raw }}
```

### 17.2 CSRF (Cross-Site Request Forgery)

```php
// Laravel: @csrf en formularios, VerifyCsrfToken middleware
// Symfony: csrf_token() en forms, CsrfTokenManager
// Manual (stateless API: usar SameSite cookies + headers)

setcookie('csrf_token', $token, [
    'httponly' => true,
    'secure' => true,
    'samesite' => 'Lax',  // o 'Strict'
    'path' => '/',
]);
```

### 17.3 SQL Injection

```php
// ❌ MAL: concatenación
$sql = "SELECT * FROM usuarios WHERE id = $_GET[id]";

// ✅ BIEN: Prepared statements (PDO)
$stmt = $pdo->prepare('SELECT * FROM usuarios WHERE id = ?');
$stmt->execute([$_GET['id']]);

// ✅ Doctrine ORM (automático)
$repo->find($id);
$qb->where('u.id = :id')->setParameter('id', $id);

// ✅ Eloquent (automático)
Usuario::find($id);
Usuario::where('id', $id)->first();
```

### 17.4 Passwords y Hashing

```php
// Hash (Argon2id - default PHP 8.0+)
$hash = password_hash($password, PASSWORD_ARGON2ID);
// Opciones: ['memory_cost' => 65536, 'time_cost' => 4, 'threads' => 3]

// Verify
if (password_verify($password, $hash)) { }

// Rehash needed?
if (password_needs_rehash($hash, PASSWORD_ARGON2ID)) {
    $newHash = password_hash($password, PASSWORD_ARGON2ID);
}
```

### 17.5 Headers de seguridad

```php
// Middleware o header()
header('X-Content-Type-Options: nosniff');
header('X-Frame-Options: DENY');
header('X-XSS-Protection: 1; mode=block');
header('Referrer-Policy: strict-origin-when-cross-origin');
header('Permissions-Policy: geolocation=(), microphone=()');
header('Content-Security-Policy: default-src \'self\'; script-src \'self\' https://cdn.ejemplo.com; style-src \'self\' \'unsafe-inline\'; img-src \'self\' data: https:; font-src \'self\' https://fonts.gstatic.com; connect-src \'self\' https://api.ejemplo.com; frame-ancestors \'none\'; base-uri \'self\'; form-action \'self\'');
header('Strict-Transport-Security: max-age=31536000; includeSubDomains; preload');
```

### 17.6 Rate Limiting

```php
// Laravel: RateLimiter facade
RateLimiter::for('api', function (Request $request) {
    return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
});

// Symfony: RateLimiter component
$limiter = $rateLimiterFactory->create($request->getClientIp());
if (!$limiter->consume(1)->isAccepted()) {
    throw new TooManyRequestsHttpException();
}

// Manual (Redis)
$key = "ratelimit:{$ip}";
$count = $redis->incr($key);
if ($count === 1) $redis->expire($key, 60);
if ($count > 100) throw new TooManyRequestsException();
```

### 17.7 Supply Chain Security

```bash
# Audit
composer audit

# Firmar commits/tags
git config --global commit.gpgsign true
git config --global tag.gpgsign true

# SBOM
composer require --dev cyclonedx/cyclonedx-php
./vendor/bin/cyclonedx-php generate -o sbom.json

# Dependencias pinned
composer require vendor/package:1.2.3  # Exact version
# O en composer.json: "vendor/package": "1.2.3"
```

---

## 18. Performance: OPcache, JIT, profiling, Blackfire

### 18.1 OPcache (Bytecode cache)

```ini
; php.ini
opcache.enable=1
opcache.enable_cli=1
opcache.memory_consumption=256
opcache.interned_strings_buffer=16
opcache.max_accelerated_files=20000
opcache.validate_timestamps=0  ; 0 en producción, 1 en dev
opcache.revalidate_freq=0
opcache.save_comments=1
opcache.fast_shutdown=1
opcache.preload=/var/www/html/config/preload.php
```

```php
// config/preload.php (PHP 7.4+)
opcache_compile_file(__DIR__ . '/../vendor/autoload.php');
// Pre-cargar clases frecuentes
foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator(__DIR__ . '/../src')) as $file) {
    if ($file->isFile() && $file->getExtension() === 'php') {
        opcache_compile_file($file->getPathname());
    }
}
```

### 18.2 JIT (Just-In-Time Compiler) - PHP 8.0+

```ini
; php.ini
opcache.jit_buffer_size=128M
opcache.jit=1255  ; tracing + function inline + optimize loops
; O: opcache.jit=tracing
; Valores: 1235 (tracing), 1255 (tracing + inline), 0 (off)
```

```php
// Verificar JIT activo
var_dump(opcache_get_status()['jit'] ?? 'disabled');
```

### 18.3 Profiling

```bash
# Xdebug profiling
# php.ini: xdebug.mode=profile, xdebug.output_dir=/tmp/profiles
# Analizar con: qcachegrind / kcachegrind / webgrind

# Blackfire (profiler SaaS)
# composer require blackfire/php-sdk
# blackfire run php script.php
# blackfire curl https://api.ejemplo.com

# Tideways (alternativa)
# pecl install tideways_xhprof
# tideways_php -d tideways.connection=... php script.php
```

### 18.4 Benchmarks

```bash
# wrk (HTTP benchmarking)
wrk -t4 -c100 -d30s http://localhost:8080/api/usuarios

# k6 (modern load testing)
k6 run script.js

# PHP Bench (microbenchmarks)
composer require --dev phpbench/phpbench
./vendor/bin/phpbench run benchmarks/
```

---

## 19. Deployment: Docker, FrankenPHP, RoadRunner, Serverless

### 19.1 Docker multi-stage

```dockerfile
# Build stage
FROM composer:2 AS vendor
WORKDIR /app
COPY composer.json composer.lock ./
RUN composer install --no-dev --optimize-autoloader --no-interaction

# PHP base
FROM php:8.3-fpm-alpine AS php
RUN apk add --no-cache \
    linux-headers $PHPIZE_DEPS icu-dev oniguruma-dev libzip-dev postgresql-dev \
    && docker-php-ext-install -j$(nproc) pdo_pgsql pdo_mysql bcmath intl mbstring zip opcache \
    && pecl install redis && docker-php-ext-enable redis
COPY --from=vendor /app/vendor /var/www/html/vendor
COPY . /var/www/html
RUN chown -R www-data:www-data /var/www/html

# Production
FROM php AS production
ENV APP_ENV=production
USER www-data
EXPOSE 9000
CMD ["php-fpm"]
```

### 19.2 FrankenPHP (Modern PHP application server)

```bash
# Docker
docker run -v $PWD:/app -p 8080:8080 -p 443:443 dunglas/frankenphp

# Config (Caddyfile)
:8080 {
    root * /app/public
    php_server
}
```

```bash
# Características:
# - Worker mode (persistent processes, como RoadRunner)
# - Early hints (103 Early Hints)
# - HTTP/2, HTTP/3 (QUIC)
# - Compresión automática (zstd, gzip, brotli)
# - Certificados TLS automáticos (Let's Encrypt)
# - Integración Symfony/Laravel nativa
```

### 19.3 RoadRunner (High-performance PHP application server)

```bash
composer require spiral/roadrunner spiral/roadrunner-worker
./vendor/bin/rr get-binary
```

```yaml
# .rr.yaml
server:
  command: "php worker.php"
  relay: "pipes"
  pool:
    num_workers: 10
    max_jobs: 1000
    supervisor:
      exec_ttl: 60s
```

```php
// worker.php
use Spiral\RoadRunner\Worker;
use Nyholm\Psr7\Response;

$worker = Worker::create();
$worker->onMessage(function (string $body) use ($worker): void {
    $request = \Nyholm\Psr7\ServerRequest::createFromGlobals();
    // Tu aplicación aquí
    $response = new Response(200, ['Content-Type' => 'application/json'], '{"ok":true}');
    $worker->respond($response);
});
$worker->run();
```

### 19.4 Serverless (AWS Lambda, Vercel, Netlify)

```bash
# Bref (Laravel/Symfony en AWS Lambda)
composer require bref/bref bref/laravel-bridge
```

```yaml
# serverless.yml (Bref)
service: mi-app
provider:
  name: aws
  runtime: php-83
  region: us-east-1
functions:
  api:
    handler: public/index.php
    timeout: 28
    layers:
      - ${bref:layer.php-83}
    events:
      - httpApi: '*'
  artisan:
    handler: artisan
    timeout: 120
    layers:
      - ${bref:layer.php-83}
      - ${bref:layer.console}
```

```bash
# Laravel Vapor (managed serverless)
composer require laravel/vapor-cli
php artisan vapor:deploy production
```

---

## 20. Herramientas: PHPStan, Psalm, Rector, PHP CS Fixer, Deptrac

### 20.1 PHPStan (Static analysis)

```bash
composer require --dev phpstan/phpstan phpstan/phpstan-doctrine phpstan/phpstan-symfony
```

```neon
# phpstan.neon
includes:
    - vendor/phpstan/phpstan-doctrine/extension.neon
    - vendor/phpstan/phpstan-symfony/extension.neon

parameters:
    level: 8
    paths:
        - src
        - tests
    excludePaths:
        - src/Kernel.php
    checkMissingIterableValueType: true
    checkGenericClassInNonGenericObjectType: true
    treatPhpDocTypesAsCertain: true
    ignoreDeprecatedCodeFromDeprecatedClasses: true
```

```bash
./vendor/bin/phpstan analyse --memory-limit=512M
./vendor/bin/phpstan analyse --generate-baseline  # Baseline para legacy
```

### 20.2 Psalm (Type analysis, más estricto)

```bash
composer require --dev vimeo/psalm
./vendor/bin/psalm --init
```

```xml
<!-- psalm.xml -->
<psalm
    totallyTyped="true"
    useParentClassMethods="true"
    resolveFromConfigFile="true"
>
    <projectFiles>
        <directory name="src" />
        <directory name="tests" />
    </projectFiles>
    
    <issueHandlers>
        <MissingThrowsDocblock errorLevel="suppress" />
        <LessSpecificReturnStatement errorLevel="info" />
    </issueHandlers>
</psalm>
```

```bash
./vendor/bin/psalm --no-cache --show-info=false
./vendor/bin/psalm --taint-analysis  # Security taint analysis
```

### 20.3 Rector (Automated code upgrades/refactoring)

```bash
composer require --dev rector/rector
```

```php
// rector.php
use Rector\Config\RectorConfig;
use Rector\PHPUnit\Rector\ClassMethod\PHPUnit7to8Rector;
use Rector\PHPUnit\Rector\ClassMethod\ExpectExceptionToDoesNotThrowRector;
use Rector\Set\ValueObject\LevelSetList;
use Rector\Set\ValueObject\SetList;

return RectorConfig::configure()
    ->withPaths([__DIR__ . '/src', __DIR__ . '/tests'])
    ->withSets([
        LevelSetList::UP_TO_PHP_83,
        SetList::CODE_QUALITY,
        SetList::DEAD_CODE,
        SetList::TYPE_DECLARATION,
        SetList::STRICT_BOOLEANS,
    ])
    ->withRules([
        PHPUnit7to8Rector::class,
        ExpectExceptionToDoesNotThrowRector::class,
    ])
    ->withPhpSets()
    ->withSkip([
        __DIR__ . '/src/Kernel.php',
    ]);
```

```bash
# Dry run
./vendor/bin/rector process --dry-run
# Apply
./vendor/bin/rector process
```

### 20.4 PHP CS Fixer (Code style)

```bash
composer require --dev friendsofphp/php-cs-fixer
```

```php
// .php-cs-fixer.dist.php
use PhpCsFixer\Config;
use PhpCsFixer\Finder;

return Config::create()
    ->setRules([
        '@PSR12' => true,
        '@PHP83Migration' => true,
        '@PHP83Migration:risky' => true,
        'strict_param' => true,
        'no_superfluous_phpdoc_tags' => false,
        'phpdoc_add_missing_param_annotation' => true,
        'phpdoc_align' => ['align' => 'vertical'],
        'array_syntax' => ['syntax' => 'short'],
        'blank_line_after_namespace' => true,
        'single_import_per_statement' => true,
        'ordered_imports' => ['sort_algorithm' => 'alpha'],
        'no_unused_imports' => true,
        'not_operator_with_successor_space' => true,
        'trailing_comma_in_multiline' => ['elements' => 'arrays'],
    ])
    ->setFinder(Finder::create()
        ->in([__DIR__ . '/src', __DIR__ . '/tests'])
        ->exclude('vendor')
    )
    ->setRiskyAllowed(true)
    ->setCacheFile(__DIR__ . '/var/cache/.php-cs-fixer.cache');
```

```bash
./vendor/bin/php-cs-fixer fix --diff
./vendor/bin/php-cs-fixer fix --dry-run --diff  # CI check
```

### 20.5 Deptrac (Architecture enforcement)

```bash
composer require --dev qossmic/deptrac-shim
```

```yaml
# deptrac.yaml
paths:
  - ./src

exclude_paths:
  - ./src/Kernel.php

layers:
  - name: Domain
    collectors:
      - type: className
        regex: '^App\\Domain\\'
  - name: Application
    collectors:
      - type: className
        regex: '^App\\Application\\'
  - name: Infrastructure
    collectors:
      - type: className
        regex: '^App\\Infrastructure\\'
  - name: Presentation
    collectors:
      - type: className
        regex: '^App\\Presentation\\'

ruleset:
  Domain:
    - Application
  Application:
    - Domain
    - Infrastructure
  Infrastructure:
    - Domain
  Presentation:
    - Application
    - Infrastructure
```

```bash
./vendor/bin/deptrac analyse --formatter-graphviz-image=architecture.png
```

---

## 21. Ejemplos prácticos explicados paso a paso

### 21.1 Ejemplo 1: API REST con Slim + Doctrine + JWT

```bash
composer create-project slim/slim-skeleton mi-api
cd mi-api
composer require doctrine/orm firebase/php-jwt vlucas/phpdotenv
```

```php
// config/bootstrap.php
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__ . '/../');
$dotenv->load();

// Doctrine setup
$config = Setup::createAttributeMetadataConfiguration(
    paths: [__DIR__ . '/../src/Entity'],
    isDevMode: $_ENV['APP_ENV'] === 'dev',
);
$entityManager = EntityManager::create($_ENV['DATABASE_URL'], $config);
$container = $app->getContainer();
$container->set(EntityManagerInterface::class, $entityManager);
```

```php
// src/Entity/Usuario.php
#[Entity]
#[Table(name: 'usuarios')]
class Usuario {
    #[Id, GeneratedValue, Column(type: 'integer')]
    private int $id;
    
    #[Column(type: 'string', length: 180, unique: true)]
    private string $email;
    
    #[Column(type: 'string', length: 255)]
    private string $passwordHash;
    
    // Getters/Setters...
    
    public function verificarPassword(string $password): bool {
        return password_verify($password, $this->passwordHash);
    }
}
```

```php
// src/Controller/AuthController.php
class AuthController {
    public function __construct(
        private EntityManagerInterface $em,
        private string $jwtSecret
    ) {}
    
    public function login(Request $request, Response $response): Response {
        $data = $request->getParsedBody();
        $usuario = $this->em->getRepository(Usuario::class)
            ->findOneBy(['email' => $data['email'] ?? '']);
        
        if (!$usuario || !$usuario->verificarPassword($data['password'] ?? '')) {
            return $response->withStatus(401)
                ->withHeader('Content-Type', 'application/json')
                ->getBody()->write(json_encode(['error' => 'Credenciales inválidas']));
        }
        
        $payload = [
            'iss' => 'mi-api',
            'sub' => $usuario->getId(),
            'iat' => time(),
            'exp' => time() + 3600,
        ];
        $token = JWT::encode($payload, $this->jwtSecret, 'HS256');
        
        return $response->withHeader('Content-Type', 'application/json')
            ->getBody()->write(json_encode(['token' => $token]));
    }
}
```

---

### 21.2 Ejemplo 2: Worker asíncrono con Symfony Messenger + Doctrine

```bash
composer require symfony/messenger doctrine/orm
```

```php
// src/Message/ProcesarPedido.php
class ProcesarPedido {
    public function __construct(
        public readonly int $pedidoId
    ) {}
}
```

```php
// src/Handler/ProcesarPedidoHandler.php
class ProcesarPedidoHandler {
    public function __construct(
        private EntityManagerInterface $em,
        private PedidoRepository $repo
    ) {}
    
    public function __invoke(ProcesarPedido $message): void {
        $pedido = $this->repo->find($message->pedidoId);
        if (!$pedido) return;
        
        // Lógica pesada: PDF, email, integración externa
        $this->generarFactura($pedido);
        $this->enviarEmailConfirmacion($pedido);
        
        $pedido->marcarProcesado();
        $this->em->flush();
    }
}
```

```yaml
# config/packages/messenger.yaml
framework:
    messenger:
        transports:
            async: '%env(MESSENGER_TRANSPORT_DSN)%'
        routing:
            'App\Message\ProcesarPedido': async
```

```bash
# Ejecutar worker
php bin/console messenger:consume async -vv
```

---

### 21.3 Ejemplo 3: Real-time con Laravel Reverb (WebSockets)

```bash
composer require laravel/reverb
php artisan reverb:install
```

```php
// routes/channels.php
Broadcast::channel('pedidos.{pedidoId}', function ($user, $pedidoId) {
    return $user->id === Pedido::find($pedidoId)?->user_id;
});
```

```php
// app/Events/PedidoActualizado.php
class PedidoActualizado implements ShouldBroadcast {
    use Dispatchable, InteractsWithSockets, SerializesModels;
    
    public function __construct(
        public Pedido $pedido
    ) {}
    
    public function broadcastOn(): array {
        return [new PrivateChannel('pedidos.' . $this->pedido->id)];
    }
}
```

```js
// resources/js/app.js (Frontend)
import Echo from 'laravel-echo';

window.Echo = new Echo({
    broadcaster: 'reverb',
    key: import.meta.env.VITE_REVERB_APP_KEY,
    wsHost: import.meta.env.VITE_REVERB_HOST,
    wsPort: import.meta.env.VITE_REVERB_PORT,
    wssPort: import.meta.env.VITE_REVERB_PORT,
    forceTLS: import.meta.env.VITE_REVERB_SCHEME === 'https',
    disabled: !import.meta.env.VITE_REVERB_APP_KEY,
});

Echo.private(`pedidos.${pedidoId}`)
    .listen('PedidoActualizado', (e) => {
        console.log('Pedido actualizado:', e.pedido);
        // Actualizar UI
    });
```

---

## 22. Mini proyectos

### 22.1 Proyecto 1: E-commerce headless (API Platform + React/Next.js)

**Especificación:**
- Catálogo: productos, categorías, variantes, precios, stock
- Carrito, checkout, órdenes, pagos (Stripe)
- Usuarios, direcciones, historial
- Admin auto-generado (API Platform Admin)
- Búsqueda (Elasticsearch/Meilisearch)
- Webhooks para ERP/CRM

---

### 22.2 Proyecto 2: Plataforma SaaS multi-tenant (Laravel + Filament)

**Especificación:**
- Tenant isolation (database per tenant / shared database con tenant_id)
- Suscripciones (Stripe Billing / Paddle)
- Roles/permisos (Spatie Laravel Permission)
- Admin panel (Filament)
- API para integraciones
- Métricas de uso, facturación

---

### 22.3 Proyecto 3: Microservicios con Symfony + API Platform + Kafka

**Especificación:**
- Servicios: Usuarios, Pedidos, Pagos, Notificaciones, Inventario
- Comunicación async (Symfony Messenger + Kafka)
- API Gateway (Kong / Traefik)
- Observabilidad (OpenTelemetry, Jaeger, Prometheus, Grafana)
- Contract testing (Pact)
- Deploy Kubernetes (Helm charts)

---

## 23. Referencias oficiales y recursos

### 23.1 Documentación oficial

| Recurso | URL | Descripción |
|---------|-----|-------------|
| **PHP Manual** | https://www.php.net/manual/en/ | Referencia completa |
| **PHP 8.3 Release Notes** | https://www.php.net/releases/8.3/en.php | Novedades 8.3 |
| **PHP 8.4 Release Notes** | https://www.php.net/releases/8.4/en.php | Novedades 8.4 |
| **PHP RFCs** | https://wiki.php.net/rfc | Propuestas de features |
| **Composer Docs** | https://getcomposer.org/doc/ | Gestión dependencias |
| **PSR Standards** | https://www.php-fig.org/psr/ | Estándares (PSR-4, PSR-7, PSR-12, etc.) |

### 23.2 Libros recomendados

| Libro | Autor | Enfoque |
|-------|-------|---------|
| **Modern PHP** | Josh Lockhart | PHP 7+ features, best practices |
| **PHP 8.x in a Nutshell** | Matt Zandstra | Referencia rápida |
| **Laravel: Up & Running** | Matt Stauffer | Laravel completo |
| **Symfony 6/7: The Fast Track** | Fabien Potencier | Symfony práctico |
| **Doctrine ORM Documentation** | Doctrine Team | ORM enterprise |
| **API Platform Book** | API Platform Team | API-first development |

### 23.3 Recursos de aprendizaje

| Recurso | URL | Tipo |
|---------|-----|------|
| **PHP The Right Way** | https://phptherightway.com/ | Guía de mejores prácticas |
| **PHP Watch** | https://php.watch/ | Artículos sobre nuevas versiones |
| **Laravel News** | https://laravel-news.com/ | Tutoriales, paquetes, noticias |
| **SymfonyCasts** | https://symfonycasts.com/ | Video tutorials |
| **PHP Internals News** | https://phpinternals.news/ | Podcast sobre desarrollo PHP |
| **DriftPHP** | https://driftphp.com/ | Artículos avanzados |

### 23.4 Paquetes esenciales por categoría

| Categoría | Paquetes |
|-----------|----------|
| **Framework** | `laravel/framework`, `symfony/symfony`, `api-platform/core`, `slim/slim` |
| **HTTP Client** | `symfony/http-client`, `guzzlehttp/guzzle`, `saloonphp/saloon` |
| **Database** | `doctrine/orm`, `illuminate/database`, `cycle/orm`, `atlas/orm` |
| **Queue/Async** | `symfony/messenger`, `laravel/queue`, `spiral/roadrunner`, `php-amqplib/php-amqplib` |
| **Cache** | `symfony/cache`, `predis/predis`, `laminas/laminas-cache` |
| **Auth/JWT** | `firebase/php-jwt`, `lcobucci/jwt`, `spatie/laravel-permission` |
| **Validation** | `symfony/validator`, `laravel/validation`, `respect/validation` |
| **Testing** | `phpunit/phpunit`, `pestphp/pest`, `infection/infection`, `mockery/mockery` |
| **Static Analysis** | `phpstan/phpstan`, `vimeo/psalm`, `rector/rector`, `phpstan/phpstan-deprecation-rules` |
| **Code Style** | `friendsofphp/php-cs-fixer`, `squizlabs/php_codesniffer` |
| **Architecture** | `qossmic/deptrac-shim`, `roave/no-leaks` |
| **Security** | `paragonie/random_compat`, `paragonie/constant_time_encoding`, `roave/security-advisories` |
| **Observability** | `open-telemetry/opentelemetry`, `spiral/roadrunner`, `tideways/tideways-php` |
| **Deployment** | `bref/bref`, `laravel/vapor-cli`, `spiral/roadrunner`, `dunglas/frankenphp` |

---

## Apéndice A: Referencia rápida PHP 8.3/8.4

### Nuevas características PHP 8.3
```php
// Typed class constants
class Config {
    public const string API_URL = 'https://api.ejemplo.com';
    public const int MAX_SIZE = 1024 * 1024;
}

// json_validate
json_validate('{"a":1}');  // true

// #[Override] attribute
class Padre { public function metodo(): void {} }
class Hijo extends Padre {
    #[Override]
    public function metodo(): void {}  // Error si no sobrescribe
}

// Randomizer improvements
$randomizer = new Random\Randomizer();
$randomizer->shuffleArray([1,2,3]);
```

### PHP 8.4 (noviembre 2024)
```php
// Property hooks
class Usuario {
    public string $nombreCompleto {
        get => $this->nombre . ' ' . $this->apellido;
        set(string $value) {
            [$this->nombre, $this->apellido] = explode(' ', $value, 2);
        }
    }
    
    // Asymmetric visibility
    public private(set) string $email;
}

// array_find / array_find_key
$encontrado = array_find($array, fn($v) => $v > 10);
$clave = array_find_key($array, fn($v) => $v > 10);

// DOM\HTMLDocument (nuevo parser HTML5)
$dom = new DOM\HTMLDocument();
$dom->loadHTML('<html>...');
```

### Funciones deprecadas/removidas
```php
// Deprecated en 8.3: 
// ${} string interpolation (use "{$var}")
// mb_check_encoding() sin encoding (requerido en 8.4)
// strftime/gmstrftime (use date/DateTime)

// Removidas en 8.4:
// assert() con string (use callable)
// FILTER_SANITIZE_STRING (use htmlspecialchars)
```

---

## Apéndice B: Checklist de revisión de código PHP

- [ ] `composer validate` pasa
- [ ] `composer audit` sin vulnerabilidades
- [ ] `phpstan analyse` nivel 8+ pasa
- [ ] `psalm` pasa (taint analysis opcional)
- [ ] `php-cs-fixer fix --dry-run --diff` pasa
- [ ] `rector process --dry-run` sin cambios inesperados
- [ ] `deptrac analyse` arquitectura respetada
- [ ] `pest` / `phpunit` tests pasan (coverage > 80% lógica crítica)
- [ ] `infection --min-msi=80` pasa
- [ ] `declare(strict_types=1)` en todos los archivos PHP
- [ ] Type hints en todos los parámetros y returns
- [ ] Union types en lugar de `mixed` donde sea posible
- [ ] `readonly` properties/classes para inmutabilidad
- [ ] Enums para valores fijos (estados, tipos, prioridades)
- [ ] Attributes en lugar de docblocks para metadatos
- [ ] Match expression en lugar de switch clásico
- [ ] Constructor promotion para DTOs/Entities
- [ ] Prepared statements siempre (PDO/Doctrine/Eloquent)
- [ ] `htmlspecialchars` / auto-escaping en output
- [ ] CSRF tokens en formularios stateful
- [ ] SameSite cookies + Secure + HttpOnly
- [ ] CSP headers configurados
- [ ] Rate limiting en endpoints públicos
- [ ] Secrets en env vars (`.env` no commiteado)
- [ ] `composer.lock` commiteado
- [ ] Dependencias pinned en producción
- [ ] OPcache configurado (validate_timestamps=0 en prod)
- [ ] JIT habilitado (opcache.jit_buffer_size, opcache.jit)
- [ ] Preload configurado para clases frecuentes
- [ ] Xdebug deshabilitado en producción
- [ ] Logs estructurados (Monolog + JSON)
- [ ] Health check endpoint (`/health`)
- [ ] Graceful shutdown (SIGTERM handling)

---

*Fin de la Guía Completa de PHP*  
**Versión:** 1.0 (noviembre 2026)  
**Versiones objetivo:** PHP 8.3 (active) / PHP 8.4 (latest)  
**Licencia:** Material educativo independiente. Consultar licencias de herramientas y librerías referenciadas.