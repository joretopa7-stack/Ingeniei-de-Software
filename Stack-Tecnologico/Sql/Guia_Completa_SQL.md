![Logotipo de SQL](https://upload.wikimedia.org/wikipedia/commons/3/38/SQL_logo.svg)

# Guía completa de SQL

**Versión objetivo:** SQL:2023 (ISO/IEC 9075) + dialectos PostgreSQL 16, MySQL 8.0, SQL Server 2022, Oracle 23c  
**Fecha de referencia:** 18 de noviembre de 2026  
**Nivel:** progresivo, desde fundamentos hasta arquitectura de datos avanzada  
**Propósito:** material de estudio y consulta técnica para diseñar, consultar, optimizar y administrar bases de datos relacionales con SQL estándar y dialectos mayores.

> SQL:2023 (ISO/IEC 9075) fue publicado en junio 2023. Los dialectos mayores (PostgreSQL 16, MySQL 8.0, SQL Server 2022, Oracle 23c) implementan el core SQL:2016/2023 con extensiones propietarias. La imagen enlazada es un logo genérico de SQL; su visualización depende del visor Markdown.

## Índice

1. [Fundamentos y arquitectura relacional](#1-fundamentos-y-arquitectura-relacional)
2. [Instalación y herramientas por motor](#2-instalación-y-herramientas-por-motor)
3. [DDL: Definición de datos](#3-ddl-definición-de-datos)
4. [DML: Manipulación de datos](#4-dml-manipulación-de-datos)
5. [DQL: Consultas - SELECT, JOINs, subconsultas](#5-dql-consultas-select-joins-subconsultas)
6. [Funciones: escalares, agregadas, ventana, JSON](#6-funciones-escalares-agregadas-ventana-json)
7. [Índices, optimización, planes de ejecución](#7-índices-optimización-planes-de-ejecución)
8. [Transacciones: ACID, aislamiento, deadlocks](#8-transacciones-acid-aislamiento-deadlocks)
9. [Vistas, CTEs, funciones almacenadas, triggers](#9-vistas-ctes-funciones-almacenadas-triggers)
9. [Seguridad: autenticación, roles, encriptación, auditoría](#10-seguridad-autenticación-roles-encriptación-auditoría)
10. [Particionado, sharding, replicación, HA](#11-particionado-sharding-replicación-ha)
11. [JSON, XML, datos semi-estructurados](#12-json-xml-datos-semi-estructurados)
12. [Series temporales, geoespacial, grafos](#13-series-temporales-geoespacial-grafos)
13. [Procedimientos almacenados, paquetes, migraciones](#14-procedimientos-almacenados-paquetes-migraciones)
15. [Performance: profiling, tuning, capacity planning](#15-performance-profiling-tuning-capacity-planning)
16. [DevOps: CI/CD, migraciones, testing, observabilidad](#16-devops-ci-cd-migraciones-testing-observabilidad)
17. [Dialectos: PostgreSQL, MySQL, SQL Server, Oracle](#17-dialectos-postgresql-mysql-sql-server-oracle)
18. [Ejemplos prácticos explicados paso a paso](#18-ejemplos-prácticos-explicados-paso-a-paso)
19. [Mini proyectos](#19-mini-proyectos)
20. [Referencias oficiales y recursos](#20-referencias-oficiales-y-recursos)

---

## 1. Fundamentos y arquitectura relacional

### 1.1 Qué es SQL

SQL (**Structured Query Language**) es el lenguaje estándar para bases de datos relacionales, estandarizado por ANSI/ISO (SQL:2023). Permite definir, manipular, consultar y controlar datos en sistemas RDBMS (Relational Database Management Systems).

| Concepto | Descripción |
|----------|-------------|
| **Modelo relacional** | Datos organizados en relaciones (tablas) con tuplas (filas) y atributos (columnas) |
| **Integridad referencial** | Foreign keys, constraints, cascadas |
| **ACID** | Atomicidad, Consistencia, Aislamiento, Durabilidad |
| **Declarativo** | Qué se quiere, no cómo obtenerlo (optimizer decide plan) |
| **Conjunto** | Operaciones sobre conjuntos (relational algebra) |

### 1.2 Arquitectura típica RDBMS

```
Client App
    │
    ▼
Driver (JDBC, ODBC, pgx, pymysql, etc.)
    │
    ▼
Network Protocol (TCP/IP, Unix socket, TDS, etc.)
    │
    ▼
Server Process
    ├── Parser/Analyzer    # Parse SQL, validate, resolve
    ├── Optimizer          # Plan selection (cost-based)
    ├── Executor           # Plan execution
    ├── Buffer Pool        # Cache páginas (shared_buffers, innodb_buffer_pool)
    ├── WAL/Redo Log       # Write-Ahead Logging (durabilidad)
    ├── Lock Manager       # Locks, latches, deadlock detection
    └── Storage Engine     # B+Tree, LSM, Columnar, etc.
```

### 1.3 Modelo relacional vs NoSQL

| Aspecto | Relacional (SQL) | Documental (MongoDB) | Clave-Valor (Redis) |
|---------|------------------|----------------------|---------------------|
| **Esquema** | Rígido (DDL) | Flexible (schema-less) | Clave-valor simple |
| **Relaciones** | JOINs, FK | Embedding / Referencias | No nativo |
| **Transacciones** | ACID completo | ACID (4.0+) | Limitado |
| **Escalabilidad** | Vertical + Read replicas | Horizontal (sharding) | Horizontal nativo |
| **Consultas** | SQL estándar | MQL, Aggregation | GET/SET, Lua scripts |
| **Consistencia** | Fuerte (ACID) | Eventual / Fuerte | Eventual / Fuerte |

---

## 2. Instalación y herramientas por motor

### 2.1 PostgreSQL 16

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install postgresql-16 postgresql-client-16 postgresql-contrib

# macOS
brew install postgresql@16

# Docker
docker run -d --name pg -e POSTGRES_PASSWORD=secret -p 5432:5432 postgres:16

# Herramientas
psql -U postgres                    # CLI
pgAdmin 4                           # GUI Web
DBeaver, DataGrip, TablePlus        # GUI multiplataforma
```

### 2.2 MySQL 8.0

```bash
# Ubuntu
sudo apt update && sudo apt install mysql-server-8.0

# macOS
brew install mysql@8.0

# Docker
docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=secret -p 3306:3306 mysql:8.0

# Herramientas
mysql -u root -p                    # CLI
MySQL Workbench                     # GUI oficial
DBeaver, DataGrip                   # GUI multiplataforma
```

### 2.3 SQL Server 2022

```bash
# Linux (Ubuntu)
curl https://packages.microsoft.com/config/ubuntu/22.04/mssql-server-2022.list | sudo tee /etc/apt/sources.list.d/mssql-server-2022.list
sudo apt update && sudo apt install mssql-server
/opt/mssql/bin/mssql-conf setup

# Docker
docker run -d --name sqlserver -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD=Secret123 -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest

# Herramientas
sqlcmd -S localhost -U sa          # CLI
Azure Data Studio / SSMS           # GUI
```

### 2.4 Oracle 23c (Free/Express)

```bash
# Docker (Oracle Free)
docker run -d --name oracle -p 1521:1521 -e ORACLE_PWD=secret gvenzl/oracle-free:23-slim

# Herramientas
sqlplus user/pass@localhost/XEPDB1
SQL Developer / SQLcl
```

---

## 3. DDL: Definición de datos

### 3.1 CREATE TABLE

```sql
-- PostgreSQL / Estándar
CREATE TABLE usuarios (
    id              BIGSERIAL PRIMARY KEY,
    email           VARCHAR(255) NOT NULL UNIQUE,
    nombre          VARCHAR(100) NOT NULL,
    apellido        VARCHAR(100),
    fecha_nacimiento DATE,
    saldo           NUMERIC(12,2) DEFAULT 0.00 CHECK (saldo >= 0),
    activo          BOOLEAN DEFAULT true,
    metadatos       JSONB DEFAULT '{}',
    creado_en       TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    actualizado_en  TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- MySQL
CREATE TABLE usuarios (
    id              BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    email           VARCHAR(255) NOT NULL UNIQUE,
    nombre          VARCHAR(100) NOT NULL,
    apellido        VARCHAR(100),
    fecha_nacimiento DATE,
    saldo           DECIMAL(12,2) DEFAULT 0.00 CHECK (saldo >= 0),
    activo          BOOLEAN DEFAULT TRUE,
    metadatos       JSON DEFAULT (JSON_OBJECT()),
    creado_en       TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    actualizado_en  TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- SQL Server
CREATE TABLE usuarios (
    id              BIGINT IDENTITY(1,1) PRIMARY KEY,
    email           NVARCHAR(255) NOT NULL UNIQUE,
    nombre          NVARCHAR(100) NOT NULL,
    apellido        NVARCHAR(100),
    fecha_nacimiento DATE,
    saldo           DECIMAL(12,2) DEFAULT 0.00 CHECK (saldo >= 0),
    activo          BIT DEFAULT 1,
    metadatos       NVARCHAR(MAX) CHECK (ISJSON(metadatos) = 1),
    creado_en       DATETIME2 DEFAULT SYSUTCDATETIME(),
    actualizado_en  DATETIME2 DEFAULT SYSUTCDATETIME()
);

-- Oracle
CREATE TABLE usuarios (
    id              NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    email           VARCHAR2(255) NOT NULL UNIQUE,
    nombre          VARCHAR2(100) NOT NULL,
    apellido        VARCHAR2(100),
    fecha_nacimiento DATE,
    saldo           NUMBER(12,2) DEFAULT 0 CHECK (saldo >= 0),
    activo          NUMBER(1) DEFAULT 1 CHECK (activo IN (0,1)),
    metadatos       CLOB CONSTRAINT chk_json CHECK (metadatos IS JSON),
    creado_en       TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    actualizado_en  TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 3.2 Tipos de datos comunes

| Categoría | PostgreSQL | MySQL | SQL Server | Oracle |
|-----------|------------|-------|------------|--------|
| **Enteros** | SMALLINT, INT, BIGINT, SERIAL, BIGSERIAL | TINYINT, SMALLINT, MEDIUMINT, INT, BIGINT, AUTO_INCREMENT | TINYINT, SMALLINT, INT, BIGINT, IDENTITY | NUMBER, NUMBER GENERATED AS IDENTITY |
| **Numéricos exactos** | NUMERIC(p,s), DECIMAL(p,s) | DECIMAL(p,s) | DECIMAL(p,s), MONEY | NUMBER(p,s) |
| **Numéricos aprox.** | REAL, DOUBLE PRECISION | FLOAT, DOUBLE | FLOAT, REAL | BINARY_FLOAT, BINARY_DOUBLE |
| **Moneda** | NUMERIC | DECIMAL | MONEY, SMALLMONEY | NUMBER |
| **Cadenas** | VARCHAR(n), TEXT, CHAR(n) | VARCHAR(n), TEXT, CHAR(n) | VARCHAR(n), NVARCHAR(n), TEXT, NTEXT | VARCHAR2(n), NVARCHAR2(n), CLOB |
| **Binario** | BYTEA, BLOB | BLOB, VARBINARY | VARBINARY, IMAGE | BLOB, RAW |
| **Fecha/Hora** | TIMESTAMP, TIMESTAMPTZ, DATE, TIME, INTERVAL | DATETIME, TIMESTAMP, DATE, TIME, YEAR | DATETIME2, DATETIMEOFFSET, DATE, TIME | DATE, TIMESTAMP, TIMESTAMP WITH TIME ZONE, INTERVAL |
| **Boolean** | BOOLEAN | BOOLEAN (TINYINT(1)) | BIT | NUMBER(1) |
| **UUID** | UUID | UUID (8.0+) | UNIQUEIDENTIFIER | RAW(16) / SYS_GUID() |
| **JSON** | JSON, JSONB | JSON | NVARCHAR(MAX) + ISJSON | JSON (21c+), CLOB + IS JSON |
| **Arrays** | ARRAY[] | JSON | N/A | VARRAY / Nested Tables |
| **Geoespacial** | PostGIS (geometry, geography) | GIS (Point, Polygon) | GEOGRAPHY, GEOMETRY | SDO_GEOMETRY |

### 3.3 Constraints

```sql
-- PRIMARY KEY
CREATE TABLE ordenes (
    id BIGSERIAL PRIMARY KEY,
    usuario_id BIGINT NOT NULL
);

-- FOREIGN KEY
CREATE TABLE items_orden (
    id BIGSERIAL PRIMARY KEY,
    orden_id BIGINT NOT NULL REFERENCES ordenes(id) ON DELETE CASCADE,
    producto_id BIGINT NOT NULL REFERENCES productos(id) ON DELETE RESTRICT
);

-- UNIQUE
CREATE TABLE usuarios (
    email VARCHAR(255) UNIQUE
);

-- CHECK
CREATE TABLE productos (
    precio NUMERIC(10,2) CHECK (precio > 0),
    stock INT CHECK (stock >= 0),
    CHECK (precio > 0 AND stock >= 0)
);

-- DEFAULT
CREATE TABLE cuentas (
    saldo NUMERIC(12,2) DEFAULT 0.00,
    moneda CHAR(3) DEFAULT 'EUR',
    creada_en TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- NOT NULL
CREATE TABLE usuarios (
    email VARCHAR(255) NOT NULL
);

-- EXCLUSION (PostgreSQL)
CREATE TABLE reservas (
    habitacion_id INT,
    inicio TIMESTAMPTZ,
    fin TIMESTAMPTZ,
    EXCLUDE USING GIST (habitacion_id WITH =, tsrange(inicio, fin) WITH &&)
);

-- COMPOSITE
CREATE TABLE pedidos_items (
    pedido_id BIGINT,
    producto_id BIGINT,
    cantidad INT,
    PRIMARY KEY (pedido_id, producto_id)
);
```

### 3.4 ALTER TABLE

```sql
-- Agregar columna
ALTER TABLE usuarios ADD COLUMN telefono VARCHAR(20);
ALTER TABLE usuarios ADD COLUMN IF NOT EXISTS telefono VARCHAR(20);

-- Modificar columna
ALTER TABLE usuarios ALTER COLUMN telefono TYPE VARCHAR(30);
ALTER TABLE usuarios ALTER COLUMN edad SET DEFAULT 18;
ALTER TABLE usuarios ALTER COLUMN edad DROP DEFAULT;

-- Renombrar
ALTER TABLE usuarios RENAME COLUMN telefono TO movil;
ALTER TABLE usuarios RENAME TO clientes;

-- Constraints
ALTER TABLE usuarios ADD CONSTRAINT uk_email UNIQUE (email);
ALTER TABLE usuarios DROP CONSTRAINT uk_email;
ALTER TABLE usuarios ADD CONSTRAINT chk_edad CHECK (edad >= 0);
ALTER TABLE usuarios DROP CONSTRAINT chk_edad;

-- Defaults
ALTER TABLE cuentas ALTER COLUMN saldo SET DEFAULT 0.00;
```

### 3.5 DROP / TRUNCATE

```sql
DROP TABLE IF EXISTS usuarios CASCADE;  -- Elimina tabla y dependientes
TRUNCATE TABLE usuarios RESTART IDENTITY CASCADE;  -- Vacía tabla, resetea sequences
```

---

## 4. DML: Manipulación de datos

### 4.1 INSERT

```sql
-- Valores explícitos
INSERT INTO usuarios (email, nombre, apellido) 
VALUES ('ana@ejemplo.com', 'Ana', 'García');

-- Múltiples filas
INSERT INTO usuarios (email, nombre, apellido) VALUES
('bob@ejemplo.com', 'Bob', 'Smith'),
('carlos@ejemplo.com', 'Carlos', 'Lopez');

-- INSERT ... SELECT
INSERT INTO usuarios_archivo (email, nombre, apellido, archivado_en)
SELECT email, nombre, apellido, NOW()
FROM usuarios
WHERE activo = false;

-- UPSERT (ON CONFLICT / ON DUPLICATE KEY)
-- PostgreSQL
INSERT INTO usuarios (email, nombre, contador) 
VALUES ('nuevo@ejemplo.com', 'Nuevo', 1)
ON CONFLICT (email) DO UPDATE SET contador = usuarios.contador + 1;

-- MySQL
INSERT INTO usuarios (email, nombre, contador) 
VALUES ('nuevo@ejemplo.com', 'Nuevo', 1)
ON DUPLICATE KEY UPDATE contador = contador + 1;

-- SQL Server (MERGE)
MERGE INTO usuarios AS target
USING (VALUES ('nuevo@ejemplo.com', 'Nuevo', 1)) AS source (email, nombre, contador)
ON target.email = source.email
WHEN MATCHED THEN UPDATE SET contador = target.contador + 1
WHEN NOT MATCHED THEN INSERT (email, nombre, contador) VALUES (source.email, source.nombre, source.contador);

-- Oracle (MERGE)
MERGE INTO usuarios target
USING (SELECT 'nuevo@ejemplo.com' email, 'Nuevo' nombre, 1 contador FROM dual) source
ON (target.email = source.email)
WHEN MATCHED THEN UPDATE SET contador = target.contador + 1
WHEN NOT MATCHED THEN INSERT (email, nombre, contador) VALUES (source.email, source.nombre, source.contador);

-- RETURNING / OUTPUT
-- PostgreSQL
INSERT INTO usuarios (email, nombre) VALUES ('nuevo@ejemplo.com', 'Nuevo') RETURNING id, creado_en;

-- SQL Server
INSERT INTO usuarios (email, nombre) OUTPUT INSERTED.id, INSERTED.creado_en VALUES ('nuevo@ejemplo.com', 'Nuevo');
```

### 4.2 UPDATE

```sql
-- Básico
UPDATE usuarios SET edad = 31 WHERE email = 'ana@ejemplo.com';

-- Múltiples columnas
UPDATE usuarios SET edad = 31, actualizado_en = NOW() WHERE id = 1;

-- Con JOIN (PostgreSQL)
UPDATE usuarios u
SET total_compras = sub.total
FROM (
    SELECT usuario_id, SUM(total) as total
    FROM ordenes
    GROUP BY usuario_id
) sub
WHERE u.id = sub.usuario_id;

-- MySQL (JOIN en UPDATE)
UPDATE usuarios u
JOIN (SELECT usuario_id, SUM(total) as total FROM ordenes GROUP BY usuario_id) sub
ON u.id = sub.usuario_id
SET u.total_compras = sub.total;

-- SQL Server (FROM en UPDATE)
UPDATE u
SET total_compras = sub.total
FROM usuarios u
JOIN (SELECT usuario_id, SUM(total) as total FROM ordenes GROUP BY usuario_id) sub
ON u.id = sub.usuario_id;

-- CASE en UPDATE
UPDATE productos
SET precio = CASE 
    WHEN categoria = 'premium' THEN precio * 1.1
    WHEN categoria = 'basico' THEN precio * 1.05
    ELSE precio
END;

-- RETURNING / OUTPUT
UPDATE usuarios SET edad = 32 WHERE id = 1 RETURNING id, nombre, edad;
```

### 4.3 DELETE

```sql
-- Simple
DELETE FROM usuarios WHERE id = 1;

-- Con JOIN (PostgreSQL)
DELETE FROM usuarios u
USING ordenes o
WHERE u.id = o.usuario_id AND o.estado = 'cancelado';

-- MySQL
DELETE u FROM usuarios u
JOIN ordenes o ON u.id = o.usuario_id
WHERE o.estado = 'cancelado';

-- TRUNCATE (más rápido, resetea identity)
TRUNCATE TABLE logs RESTART IDENTITY CASCADE;

-- RETURNING
DELETE FROM usuarios WHERE id = 1 RETURNING *;
```

### 4.4 MERGE (Upsert estándar SQL:2003)

```sql
-- Sintaxis estándar (SQL Server, Oracle, PostgreSQL 15+, Firebird)
MERGE INTO target_table AS target
USING source_table AS source
ON target.id = source.id
WHEN MATCHED THEN
    UPDATE SET target.col = source.col
WHEN NOT MATCHED THEN
    INSERT (col1, col2) VALUES (source.col1, source.col2)
WHEN NOT MATCHED BY SOURCE THEN
    DELETE;  -- Opcional: delete target rows not in source
```

---

## 5. DQL: Consultas - SELECT, JOINs, subconsultas

### 5.1 SELECT básico

```sql
-- Proyección
SELECT id, nombre, email FROM usuarios;

-- Alias
SELECT u.id AS usuario_id, u.nombre AS nombre_completo FROM usuarios u;

-- DISTINCT
SELECT DISTINCT ciudad FROM usuarios;

-- Expresiones
SELECT id, nombre, edad, edad * 365 AS dias_vividos FROM usuarios;

-- CASE
SELECT nombre,
    CASE 
        WHEN edad < 18 THEN 'Menor'
        WHEN edad BETWEEN 18 AND 65 THEN 'Adulto'
        ELSE 'Senior'
    END AS categoria
FROM usuarios;

-- COALESCE / NULLIF
SELECT COALESCE(telefono, 'Sin teléfono') FROM usuarios;
SELECT NULLIF(email, '') FROM usuarios;
```

### 5.2 WHERE y operadores

```sql
-- Comparación
WHERE edad > 18
WHERE nombre = 'Ana'
WHERE email LIKE '%@ejemplo.com'
WHERE edad BETWEEN 18 AND 65
WHERE ciudad IN ('Madrid', 'Barcelona', 'Valencia')
WHERE telefono IS NULL
WHERE nombre ILIKE 'ana%'  -- PostgreSQL case-insensitive

-- Booleanos
WHERE activo = true AND edad >= 18
WHERE ciudad = 'Madrid' OR ciudad = 'Barcelona'
WHERE NOT (edad < 18)

-- Expresiones regulares
-- PostgreSQL
WHERE email ~* '^[a-z]+@ejemplo\.com$'
-- MySQL
WHERE email REGEXP '^[a-z]+@ejemplo\\.com$'
-- SQL Server
WHERE email LIKE '%@ejemplo.com'  -- LIMITADO, usar CLR para regex
-- Oracle
WHERE REGEXP_LIKE(email, '^[a-z]+@ejemplo\\.com$', 'i')
```

### 5.3 JOINs

```sql
-- INNER JOIN (solo matches)
SELECT u.nombre, o.total
FROM usuarios u
INNER JOIN ordenes o ON u.id = o.usuario_id;

-- LEFT JOIN (todos los usuarios, órdenes opcionales)
SELECT u.nombre, o.total
FROM usuarios u
LEFT JOIN ordenes o ON u.id = o.usuario_id;

-- RIGHT JOIN
SELECT u.nombre, o.total
FROM usuarios u
RIGHT JOIN ordenes o ON u.id = o.usuario_id;

-- FULL OUTER JOIN
SELECT u.nombre, o.total
FROM usuarios u
FULL OUTER JOIN ordenes o ON u.id = o.usuario_id;

-- CROSS JOIN (producto cartesiano)
SELECT u.nombre, p.nombre
FROM usuarios u
CROSS JOIN productos p;

-- SELF JOIN (jerarquías)
SELECT e.nombre AS empleado, m.nombre AS manager
FROM empleados e
LEFT JOIN empleados m ON e.manager_id = m.id;

-- Múltiples JOINs
SELECT u.nombre, o.fecha, p.nombre AS producto, oi.cantidad
FROM usuarios u
JOIN ordenes o ON u.id = o.usuario_id
JOIN ordenes_items oi ON o.id = oi.orden_id
JOIN productos p ON oi.producto_id = p.id
WHERE u.activo = true;
```

### 5.4 Subconsultas

```sql
-- Subconsulta escalar (un valor)
SELECT nombre, (SELECT COUNT(*) FROM ordenes WHERE usuario_id = u.id) AS total_ordenes
FROM usuarios u;

-- Subconsulta en WHERE (IN, EXISTS)
SELECT * FROM usuarios
WHERE id IN (SELECT usuario_id FROM ordenes WHERE total > 1000);

SELECT * FROM usuarios u
WHERE EXISTS (SELECT 1 FROM ordenes o WHERE o.usuario_id = u.id AND o.total > 1000);

-- Subconsulta en FROM (derived table)
SELECT u.nombre, stats.total_ordenes
FROM usuarios u
JOIN (
    SELECT usuario_id, COUNT(*) AS total_ordenes
    FROM ordenes
    GROUP BY usuario_id
) stats ON u.id = stats.usuario_id;

-- Subconsulta correlacionada
SELECT u.nombre,
    (SELECT MAX(fecha) FROM ordenes o WHERE o.usuario_id = u.id) AS ultima_orden
FROM usuarios u;

-- LATERAL (PostgreSQL) / CROSS APPLY (SQL Server) / CROSS JOIN LATERAL (Oracle 12c+)
SELECT u.nombre, recent.fecha, recent.total
FROM usuarios u
JOIN LATERAL (
    SELECT fecha, total FROM ordenes o
    WHERE o.usuario_id = u.id
    ORDER BY fecha DESC
    LIMIT 1
) recent ON true;
```

### 5.4 CTEs (Common Table Expressions) - WITH

```sql
-- CTE simple
WITH usuarios_activos AS (
    SELECT id, nombre FROM usuarios WHERE activo = true
)
SELECT ua.nombre, COUNT(o.id) AS total
FROM usuarios_activos ua
LEFT JOIN ordenes o ON ua.id = o.usuario_id
GROUP BY ua.nombre;

-- Múltiples CTEs
WITH 
ventas_2024 AS (
    SELECT * FROM ventas WHERE fecha >= '2024-01-01'
),
top_clientes AS (
    SELECT cliente_id, SUM(total) AS total
    FROM ventas_2024
    GROUP BY cliente_id
    ORDER BY total DESC
    LIMIT 10
)
SELECT c.nombre, tc.total
FROM top_clientes tc
JOIN clientes c ON tc.cliente_id = c.id;

-- CTE RECURSIVO (jerarquías, grafos)
WITH RECURSIVE jerarquia AS (
    -- Anchor
    SELECT id, nombre, manager_id, 1 AS nivel
    FROM empleados
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive
    SELECT e.id, e.nombre, e.manager_id, j.nivel + 1
    FROM empleados e
    JOIN jerarquia j ON e.manager_id = j.id
)
SELECT * FROM jerarquia ORDER BY nivel, nombre;

-- CTE para DELETE/UPDATE con RETURNING
WITH deleted AS (
    DELETE FROM sesiones WHERE expira < NOW() RETURNING *
)
SELECT count(*) FROM deleted;
```

### 5.5 Set Operations

```sql
-- UNION (elimina duplicados)
SELECT email FROM usuarios WHERE activo = true
UNION
SELECT email FROM leads WHERE estado = 'calificado';

-- UNION ALL (mantiene duplicados, más rápido)
SELECT email FROM usuarios WHERE activo = true
UNION ALL
SELECT email FROM leads WHERE estado = 'calificado';

-- INTERSECT (común)
SELECT email FROM usuarios_2023
INTERSECT
SELECT email FROM usuarios_2024;

-- EXCEPT / MINUS (diferencia)
SELECT email FROM usuarios_2023
EXCEPT
SELECT email FROM usuarios_2024;
```

---

## 6. Funciones: escalares, agregadas, ventana, JSON

### 6.1 Funciones agregadas

```sql
-- Básicas
COUNT(*), COUNT(col), COUNT(DISTINCT col)
SUM(col), AVG(col), MIN(col), MAX(col)

-- Estadísticas
STDDEV_POP(col), STDDEV_SAMP(col)
VAR_POP(col), VAR_SAMP(col)

-- Ordenadas
PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salario)  -- Mediana
PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY salario)

-- Strings
STRING_AGG(nombre, ', ' ORDER BY nombre)  -- PostgreSQL
GROUP_CONCAT(nombre ORDER BY nombre SEPARATOR ', ')  -- MySQL
STRING_AGG(nombre, ', ') WITHIN GROUP (ORDER BY nombre)  -- SQL Server 2017+
LISTAGG(nombre, ', ') WITHIN GROUP (ORDER BY nombre)  -- Oracle

-- Condicionales
COUNT(*) FILTER (WHERE activo = true)  -- PostgreSQL
SUM(CASE WHEN activo THEN 1 ELSE 0 END)  -- Estándar
```

### 6.2 Funciones de ventana (Window Functions)

```sql
-- ROW_NUMBER, RANK, DENSE_RANK
SELECT 
    nombre,
    salario,
    ROW_NUMBER() OVER (ORDER BY salario DESC) AS rn,
    RANK() OVER (ORDER BY salario DESC) AS rk,
    DENSE_RANK() OVER (ORDER BY salario DESC) AS drk
FROM empleados;

-- PARTITION BY
SELECT 
    departamento,
    nombre,
    salario,
    ROW_NUMBER() OVER (PARTITION BY departamento ORDER BY salario DESC) AS rn_dept
FROM empleados;

-- Aggregates window
SELECT 
    nombre,
    salario,
    AVG(salario) OVER (PARTITION BY departamento) AS avg_dept,
    SUM(salario) OVER (PARTITION BY departamento ORDER BY fecha ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM empleados;

-- LAG / LEAD
SELECT 
    fecha,
    valor,
    LAG(valor) OVER (ORDER BY fecha) AS anterior,
    LEAD(valor) OVER (ORDER BY fecha) AS siguiente
FROM metricas;

-- FIRST_VALUE / LAST_VALUE / NTH_VALUE
SELECT 
    nombre,
    salario,
    FIRST_VALUE(salario) OVER (PARTITION BY dept ORDER BY salario DESC) AS max_dept
FROM empleados;

-- NTILE (cuartiles, deciles)
SELECT 
    nombre,
    salario,
    NTILE(4) OVER (ORDER BY salario) AS cuartil
FROM empleados;
```

### 6.3 Funciones JSON

```sql
-- PostgreSQL (JSONB)
SELECT 
    data->>'nombre' AS nombre,
    data->'direccion'->>'ciudad' AS ciudad,
    data->'tags' AS tags,
    jsonb_array_length(data->'tags') AS num_tags
FROM usuarios;

-- MySQL (JSON)
SELECT 
    JSON_UNQUOTE(JSON_EXTRACT(data, '$.nombre')) AS nombre,
    JSON_EXTRACT(data, '$.direccion.ciudad') AS ciudad,
    JSON_LENGTH(data, '$.tags') AS num_tags
FROM usuarios;

-- SQL Server (JSON)
SELECT 
    JSON_VALUE(data, '$.nombre') AS nombre,
    JSON_VALUE(data, '$.direccion.ciudad') AS ciudad,
    JSON_QUERY(data, '$.tags') AS tags
FROM usuarios;

-- Oracle (JSON)
SELECT 
    JSON_VALUE(data, '$.nombre') AS nombre,
    JSON_VALUE(data, '$.direccion.ciudad') AS ciudad
FROM usuarios;

-- Construcción JSON
-- PostgreSQL
SELECT jsonb_build_object('nombre', nombre, 'email', email) FROM usuarios;
-- MySQL
SELECT JSON_OBJECT('nombre', nombre, 'email', email) FROM usuarios;
-- SQL Server
SELECT (SELECT nombre, email FOR JSON PATH, WITHOUT_ARRAY_WRAPPER) AS json FROM usuarios;
```

### 6.4 Funciones de fecha/hora

```sql
-- Actual
CURRENT_DATE, CURRENT_TIME, CURRENT_TIMESTAMP, NOW()

-- Extracción
EXTRACT(YEAR FROM fecha), EXTRACT(MONTH FROM fecha), EXTRACT(DOW FROM fecha)
DATE_PART('year', fecha)  -- PostgreSQL
YEAR(fecha), MONTH(fecha)  -- MySQL/SQL Server
EXTRACT(YEAR FROM fecha)  -- Oracle

-- Aritmética
fecha + INTERVAL '1 day'
fecha + INTERVAL '1 month'
DATE_ADD(fecha, INTERVAL 1 DAY)  -- MySQL
DATEADD(month, 1, fecha)  -- SQL Server
ADD_MONTHS(fecha, 1)  -- Oracle

-- Diferencia
fecha2 - fecha1  -- PostgreSQL (interval)
DATEDIFF(day, fecha1, fecha2)  -- SQL Server
TIMESTAMPDIFF(DAY, fecha1, fecha2)  -- MySQL
fecha2 - fecha1  -- Oracle (number of days)

-- Truncado
DATE_TRUNC('month', fecha)  -- PostgreSQL
DATE_FORMAT(fecha, '%Y-%m-01')  -- MySQL
DATE_TRUNC('month', fecha)  -- SQL Server (2022+)
TRUNC(fecha, 'MM')  -- Oracle

-- Formateo
TO_CHAR(fecha, 'YYYY-MM-DD')  -- PostgreSQL, Oracle
DATE_FORMAT(fecha, '%Y-%m-%d')  -- MySQL
FORMAT(fecha, 'yyyy-MM-dd')  -- SQL Server
TO_CHAR(fecha, 'YYYY-MM-DD')  -- Oracle
```

---

## 7. Índices, optimización, planes de ejecución

### 7.1 Tipos de índices

| Tipo | PostgreSQL | MySQL | SQL Server | Oracle |
|------|------------|-------|------------|--------|
| **B-Tree** | DEFAULT | DEFAULT | DEFAULT | DEFAULT |
| **Hash** | `USING HASH` | `USING HASH` | N/A | `HASH` |
| **GiST / SP-GiST** | `USING GIST` | N/A | N/A | N/A |
| **GIN** | `USING GIN` (JSONB, arrays, full-text) | N/A | N/A | N/A |
| **BRIN** | `USING BRIN` (large tables, correlated) | N/A | N/A | N/A |
| **Full-text** | `GIN`/`GIST` + `to_tsvector` | `FULLTEXT` | `FULLTEXT` | `CTXSYS.CONTEXT` |
| **Espacial** | PostGIS `GIST` | `SPATIAL` | `SPATIAL` | `SPATIAL` |
| **Filtered/Partial** | `WHERE activo = true` | `WHERE activo = true` | `WHERE activo = 1` | `WHERE activo = 1` (Function-based) |
| **Covering/Include** | `INCLUDE (col)` (11+) | N/A | `INCLUDE (col)` | N/A |
| **Computed/Function-based** | `CREATE INDEX ON t (lower(email))` | `INDEX ((lower(email)))` | `INDEX (col)` + computed col | Function-based index |

### 7.2 Crear índices

```sql
-- Básico
CREATE INDEX idx_usuarios_email ON usuarios (email);

-- Compuesto (orden importa: Equality -> Sort -> Range)
CREATE INDEX idx_usuarios_activo_ciudad_edad ON usuarios (activo, ciudad, edad DESC);

-- Parcial (PostgreSQL, MySQL 8.0+, SQL Server, Oracle)
CREATE INDEX idx_usuarios_activo_email ON usuarios (email) WHERE activo = true;

-- Covering index (PostgreSQL 11+, SQL Server)
CREATE INDEX idx_usuarios_activo_ciudad ON usuarios (activo, ciudad) INCLUDE (nombre, email);

-- Funcional / Expresión
CREATE INDEX idx_usuarios_email_lower ON usuarios (LOWER(email));
-- MySQL
CREATE INDEX idx_usuarios_email_lower ON usuarios ((LOWER(email)));

-- Full-text
-- PostgreSQL
CREATE INDEX idx_articulos_busqueda ON articulos USING GIN (to_tsvector('spanish', titulo || ' ' || contenido));
-- MySQL
ALTER TABLE articulos ADD FULLTEXT(titulo, contenido);
-- SQL Server
CREATE FULLTEXT INDEX ON articulos(titulo, contenido) KEY INDEX pk_articulos;
-- Oracle
CREATE INDEX idx_articulos_ft ON articulos(titulo) INDEXTYPE IS CTXSYS.CONTEXT;

-- Geoespacial (PostGIS)
CREATE INDEX idx_lugares_ubicacion ON lugares USING GIST (ubicacion);

-- BRIN (grandes tablas correlacionadas)
CREATE INDEX idx_ventas_fecha_brin ON ventas USING BRIN (fecha);

-- Único
CREATE UNIQUE INDEX uk_usuarios_email ON usuarios (email);

-- Concurrente (sin bloqueo exclusivo)
CREATE INDEX CONCURRENTLY idx_usuarios_email ON usuarios (email);  -- PostgreSQL
```

### 7.2 Planes de ejecución (EXPLAIN)

```sql
-- PostgreSQL
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) SELECT * FROM usuarios WHERE email = 'ana@ejemplo.com';
EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) SELECT * FROM usuarios WHERE email = 'ana@ejemplo.com';

-- MySQL
EXPLAIN ANALYZE SELECT * FROM usuarios WHERE email = 'ana@ejemplo.com';
EXPLAIN FORMAT=JSON SELECT * FROM usuarios WHERE email = 'ana@ejemplo.com';

-- SQL Server
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
SELECT * FROM usuarios WHERE email = 'ana@ejemplo.com';
-- O gráfico: SSMS "Display Estimated/Actual Execution Plan"

-- Oracle
EXPLAIN PLAN FOR SELECT * FROM usuarios WHERE email = 'ana@ejemplo.com';
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
-- Con stats reales
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT=>'ALLSTATS LAST'));
```

### 7.3 Análisis de planes clave

```text
-- PostgreSQL: Seq Scan vs Index Scan vs Index Only Scan
Seq Scan on usuarios  (cost=0.00..100.00 rows=1000 width=100)  -- MAL: full table scan
Index Scan using idx_email on usuarios  (cost=0.29..8.31 rows=1 width=100)  -- BUENO
Index Only Scan using idx_email on usuarios  (cost=0.29..8.31 rows=1 width=100)  -- MEJOR (covered)

-- MySQL: type: ALL vs ref vs eq_ref vs const
type: ALL           -- Full table scan (MAL)
type: ref           -- Index lookup (BUENO)
type: eq_ref        -- Unique index (MEJOR)
type: const         -- Primary key / unique (ÓPTIMO)

-- Operadores clave a buscar:
- Seq Scan / Full Table Scan = MAL
- Index Scan / Index Seek = BUENO
- Index Only Scan / Covering Index = MEJOR
- Nested Loop vs Hash Join vs Merge Join (según tamaños)
- Sort (externo = malo, en memoria = ok)
- Hash Aggregate vs GroupAggregate
```

---

## 8. Transacciones: ACID, aislamiento, deadlocks

### 8.1 Transacciones básicas

```sql
-- Explícita
BEGIN;
UPDATE cuentas SET saldo = saldo - 100 WHERE id = 1;
UPDATE cuentas SET saldo = saldo + 100 WHERE id = 2;
COMMIT;

-- Con savepoint
BEGIN;
UPDATE cuentas SET saldo = saldo - 100 WHERE id = 1;
SAVEPOINT sp1;
UPDATE cuentas SET saldo = saldo + 50 WHERE id = 3;
ROLLBACK TO SAVEPOINT sp1;  -- Deshace solo lo posterior
COMMIT;
```

### 8.2 Niveles de aislamiento

| Nivel | Dirty Read | Non-Repeatable Read | Phantom Read | Anomalía serialización |
|-------|------------|---------------------|--------------|------------------------|
| **READ UNCOMMITTED** | Sí | Sí | Sí | Sí |
| **READ COMMITTED** | No | Sí | Sí | Sí |
| **REPEATABLE READ** | No | No | Sí | Sí |
| **SERIALIZABLE** | No | No | No | No |

```sql
-- PostgreSQL
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
BEGIN ISOLATION LEVEL SERIALIZABLE;

-- MySQL
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;

-- SQL Server
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
BEGIN TRANSACTION;

-- Oracle
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

### 8.3 Deadlocks

```sql
-- Detección automática: victim chosen, rolled back
-- Retry logic en aplicación:

-- Pseudocode retry logic
for attempt in 1..3:
    try:
        BEGIN
        -- operaciones
        COMMIT
        break
    except DeadlockDetected:
        if attempt == 3: raise
        sleep(random(0.1, 0.5))
        continue

-- Prevención:
-- 1. Orden consistente de acceso a tablas/filas
-- 2. Transacciones cortas
-- 3. Índices apropiados (reduce locks)
-- 4. ROWLOCK / UPDLOCK hints (SQL Server)
```

---

## 9. Vistas, CTEs, funciones almacenadas, triggers

### 9.1 Vistas

```sql
-- Vista simple
CREATE VIEW usuarios_activos AS
SELECT id, nombre, email FROM usuarios WHERE activo = true;

-- Vista con CHECK OPTION (previene inserts que no cumplen WHERE)
CREATE VIEW usuarios_activos AS
SELECT * FROM usuarios WHERE activo = true
WITH CHECK OPTION;

-- Vista materializada (PostgreSQL, Oracle, SQL Server)
CREATE MATERIALIZED VIEW mv_ventas_mensuales AS
SELECT date_trunc('month', fecha) AS mes, SUM(total) AS total
FROM ventas
GROUP BY date_trunc('month', fecha)
WITH DATA;

-- Refrescar
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_ventas_mensuales;  -- PostgreSQL
```

### 9.2 Funciones almacenadas

```sql
-- PostgreSQL (PL/pgSQL)
CREATE OR REPLACE FUNCTION calcular_total_pedido(p_pedido_id BIGINT)
RETURNS NUMERIC(12,2) AS $$
DECLARE
    v_total NUMERIC(12,2);
BEGIN
    SELECT COALESCE(SUM(cantidad * precio), 0)
    INTO v_total
    FROM ordenes_items
    WHERE orden_id = p_pedido_id;
    
    RETURN v_total;
END;
$$ LANGUAGE plpgsql;

-- MySQL
DELIMITER //
CREATE FUNCTION calcular_total_pedido(p_pedido_id BIGINT)
RETURNS DECIMAL(12,2)
READS SQL DATA
DETERMINISTIC
BEGIN
    DECLARE v_total DECIMAL(12,2);
    SELECT COALESCE(SUM(cantidad * precio), 0)
    INTO v_total
    FROM ordenes_items
    WHERE orden_id = p_pedido_id;
    RETURN v_total;
END//
DELIMITER ;

-- SQL Server (T-SQL)
CREATE FUNCTION dbo.CalcularTotalPedido (@PedidoId BIGINT)
RETURNS DECIMAL(12,2)
AS
BEGIN
    DECLARE @Total DECIMAL(12,2);
    SELECT @Total = COALESCE(SUM(cantidad * precio), 0)
    FROM ordenes_items
    WHERE orden_id = @PedidoId;
    RETURN @Total;
END;

-- Oracle (PL/SQL)
CREATE OR REPLACE FUNCTION calcular_total_pedido (p_pedido_id IN NUMBER)
RETURN NUMBER IS
    v_total NUMBER;
BEGIN
    SELECT COALESCE(SUM(cantidad * precio), 0)
    INTO v_total
    FROM ordenes_items
    WHERE orden_id = p_pedido_id;
    RETURN v_total;
END;
```

### 9.3 Triggers

```sql
-- PostgreSQL
CREATE OR REPLACE FUNCTION actualizar_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.actualizado_en = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_actualizar_timestamp
BEFORE UPDATE ON usuarios
FOR EACH ROW EXECUTE FUNCTION actualizar_timestamp();

-- Auditoría
CREATE TABLE usuarios_audit (
    operacion CHAR(1),  -- I/U/D
    usuario_id BIGINT,
    datos_anteriores JSONB,
    datos_nuevos JSONB,
    fecha TIMESTAMPTZ DEFAULT NOW(),
    usuario_sesion TEXT
);

CREATE OR REPLACE FUNCTION audit_usuarios()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO usuarios_audit (operacion, usuario_id, datos_nuevos)
        VALUES ('I', NEW.id, to_jsonb(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO usuarios_audit (operacion, usuario_id, datos_anteriores, datos_nuevos)
        VALUES ('U', NEW.id, to_jsonb(OLD), to_jsonb(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO usuarios_audit (operacion, usuario_id, datos_anteriores)
        VALUES ('D', OLD.id, to_jsonb(OLD));
        RETURN OLD;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER audit_usuarios_trigger
AFTER INSERT OR UPDATE OR DELETE ON usuarios
FOR EACH ROW EXECUTE FUNCTION audit_usuarios();
```

---

## 10. Seguridad: autenticación, roles, encriptación, auditoría

### 10.1 Usuarios y roles

```sql
-- PostgreSQL
CREATE ROLE app_readonly NOLOGIN;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_readonly;

CREATE ROLE app_readwrite NOLOGIN;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_readwrite;

CREATE USER app_user WITH PASSWORD 'secret' IN ROLE app_readwrite;

-- MySQL
CREATE USER 'app_user'@'%' IDENTIFIED BY 'secret';
GRANT SELECT, INSERT, UPDATE, DELETE ON miDB.* TO 'app_user'@'%';

-- SQL Server
CREATE LOGIN app_user WITH PASSWORD = 'secret';
CREATE USER app_user FOR LOGIN app_user;
EXEC sp_addrolemember 'db_datareader', 'app_user';
EXEC sp_addrolemember 'db_datawriter', 'app_user';

-- Oracle
CREATE USER app_user IDENTIFIED BY secret;
GRANT CONNECT, RESOURCE TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON schema.tabla TO app_user;
```

### 10.2 Column-level security / Row-Level Security (RLS)

```sql
-- PostgreSQL RLS
ALTER TABLE usuarios ENABLE ROW LEVEL SECURITY;

CREATE POLICY usuarios_own_data ON usuarios
FOR ALL TO app_user
USING (id = current_user_id());

-- SQL Server RLS
CREATE SECURITY POLICY usuario_policy
ADD FILTER PREDICATE dbo.fn_usuario_acceso(usuario_id) ON usuarios
WITH (STATE = ON);

-- Oracle VPD (Virtual Private Database)
BEGIN
    DBMS_RLS.ADD_POLICY(
        object_schema => 'schema',
        object_name => 'usuarios',
        policy_name => 'usuario_policy',
        function_schema => 'schema',
        policy_function => 'pkg_rls.usuario_policy'
    );
END;
```

### 10.3 Encriptación

```sql
-- Transparent Data Encryption (TDE)
-- SQL Server
ALTER DATABASE miDB SET ENCRYPTION ON;

-- Oracle
ADMINISTER KEY MANAGEMENT CREATE KEYSTORE '/path/to/keystore' IDENTIFIED BY "password";
ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN IDENTIFIED BY "password";
ADMINISTER KEY MANAGEMENT SET ENCRYPTION KEY IDENTIFIED BY "password" WITH BACKUP;
ALTER TABLESPACE users ENCRYPTION ONLINE ENCRYPT USING 'AES256';

-- MySQL
ALTER TABLE usuarios ENCRYPTION='Y';

-- PostgreSQL (file system level: LUKS, ZFS, pg_tde extension)

-- Column-level encryption (pgcrypto)
SELECT pgp_sym_encrypt('dato_secreto', 'clave_secreta');
SELECT pgp_sym_decrypt(encrypted_data, 'clave_secreta');

-- SQL Server Always Encrypted
CREATE COLUMN ENCRYPTION KEY cek1 WITH VALUES (COLUMN_MASTER_KEY = cmk1, ALGORITHM = 'RSA_OAEP');
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    ssn VARCHAR(11) ENCRYPTED WITH (COLUMN_ENCRYPTION_KEY = cek1, ENCRYPTION_TYPE = DETERMINISTIC)
);
```

### 10.4 Auditoría

```sql
-- PostgreSQL (pgaudit extension)
CREATE EXTENSION pgaudit;
SET pgaudit.log = 'write, ddl, function, role, misc';
SET pgaudit.log_level = 'log';

-- SQL Server Audit
CREATE SERVER AUDIT audit_srv
TO FILE (FILEPATH = 'C:\Audits\', MAXSIZE = 1 GB, MAX_FILES = 10)
WITH (QUEUE_DELAY = 1000, ON_FAILURE = CONTINUE);

CREATE DATABASE AUDIT SPECIFICATION audit_db
FOR SERVER AUDIT audit_srv
ADD (SELECT, INSERT, UPDATE, DELETE ON DATABASE::miDB BY public)
WITH (STATE = ON);

-- Oracle Unified Auditing
AUDIT SELECT, INSERT, UPDATE, DELETE ON schema.tabla BY ACCESS;

-- MySQL Audit Plugin
INSTALL PLUGIN audit_log SONAME 'audit_log.so';
SET GLOBAL audit_log_policy = 'ALL';
```

---

## 11. Particionado, sharding, replicación, HA

### 11.1 Particionado de tablas

```sql
-- PostgreSQL (Declarative Partitioning)
CREATE TABLE ventas (
    id BIGSERIAL,
    fecha DATE NOT NULL,
    total NUMERIC(12,2)
) PARTITION BY RANGE (fecha);

CREATE TABLE ventas_2024_q1 PARTITION OF ventas
FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

CREATE TABLE ventas_2024_q2 PARTITION OF ventas
FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');

-- MySQL
CREATE TABLE ventas (
    id BIGINT,
    fecha DATE NOT NULL,
    total DECIMAL(12,2)
) PARTITION BY RANGE (YEAR(fecha)) (
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);

-- SQL Server
CREATE PARTITION FUNCTION pf_ventas_fecha (DATE)
AS RANGE RIGHT FOR VALUES ('2024-01-01', '2024-04-01', '2024-07-01', '2024-10-01');

CREATE PARTITION SCHEME ps_ventas_fecha
AS PARTITION pf_ventas_fecha ALL TO ([PRIMARY]);

CREATE TABLE ventas (
    id BIGINT,
    fecha DATE NOT NULL,
    total DECIMAL(12,2)
) ON ps_ventas_fecha(fecha);

-- Oracle
CREATE TABLE ventas (
    id NUMBER,
    fecha DATE,
    total NUMBER
)
PARTITION BY RANGE (fecha) (
    PARTITION p2024_q1 VALUES LESS THAN (TO_DATE('2024-04-01','YYYY-MM-DD')),
    PARTITION p2024_q2 VALUES LESS THAN (TO_DATE('2024-07-01','YYYY-MM-DD'))
);
```

### 11.2 Replicación

```sql
-- PostgreSQL Streaming Replication
# postgresql.conf (primary)
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
hot_standby = on

# postgresql.conf (standby)
hot_standby = on
primary_conninfo = 'host=primary port=5432 user=replicator password=secret'
promote_trigger_file = '/tmp/promote'

# MySQL GTID Replication
# primary
gtid_mode = ON
enforce_gtid_consistency = ON
log_bin = mysql-bin
server_id = 1

# replica
gtid_mode = ON
enforce_gtid_consistency = ON
server_id = 2
CHANGE MASTER TO MASTER_HOST='primary', MASTER_USER='repl', MASTER_PASSWORD='secret', MASTER_AUTO_POSITION=1;
START REPLICA;

-- SQL Server Always On Availability Groups
-- WSFC + Availability Group + Listener
-- Automatic failover, readable secondaries

-- Oracle Data Guard
-- Primary: LOG_ARCHIVE_DEST_2='SERVICE=standby LGWR ASYNC VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=standby'
-- Standby: FAL_SERVER=primary, FAL_CLIENT=standby
```

### 11.3 Sharding (nativo limitado, usar middleware)

| Motor | Sharding nativo | Middleware recomendado |
|-------|-----------------|------------------------|
| **PostgreSQL** | No nativo (Citus extension) | Citus, pg_shard |
| **MySQL** | No nativo (MySQL Router + InnoDB Cluster) | Vitess, ProxySQL, ShardingSphere |
| **SQL Server** | No nativo | Manual / custom |
| **Oracle** | Sharding (12c+) | Oracle Sharding |

---

## 12. JSON, XML, datos semi-estructurados

### 12.1 JSON (ya cubierto en sección 6)

### 12.2 XML

```sql
-- PostgreSQL
SELECT xpath('/usuario/nombre/text()', xml_data) FROM tabla;
SELECT xmlelement(name usuario, xmlattributes(id as "id"), xmlelement(name nombre, nombre)) FROM usuarios;

-- SQL Server
SELECT * FROM tabla CROSS APPLY xml_data.nodes('/usuario') AS t(c);
SELECT data.value('(/usuario/nombre)[1]', 'varchar(100)') FROM tabla;

-- Oracle
SELECT EXTRACTVALUE(xml_data, '/usuario/nombre') FROM tabla;
SELECT XMLQUERY('/usuario/nombre/text()' PASSING xml_data RETURNING CONTENT) FROM tabla;

-- MySQL
SELECT ExtractValue(xml_data, '/usuario/nombre') FROM tabla;
```

---

## 13. Series temporales, geoespacial, grafos

### 13.1 Series temporales

```sql
-- PostgreSQL (TimescaleDB extension)
CREATE EXTENSION timescaledb;
CREATE TABLE metricas (
    tiempo TIMESTAMPTZ NOT NULL,
    sensor_id INT,
    valor DOUBLE PRECISION
);
SELECT create_hypertable('metricas', 'tiempo', chunk_time_interval => INTERVAL '1 day');

-- Consultas optimizadas
SELECT time_bucket('1 hour', tiempo) AS bucket, AVG(valor)
FROM metricas
WHERE sensor_id = 1 AND tiempo > NOW() - INTERVAL '7 days'
GROUP BY 1 ORDER BY 1;

-- InfluxDB / TimescaleDB / InfluxDB IOx para cargas masivas
```

### 13.2 Geoespacial (PostGIS)

```sql
-- PostGIS extension
CREATE EXTENSION postgis;

CREATE TABLE lugares (
    id BIGSERIAL PRIMARY KEY,
    nombre VARCHAR(100),
    ubicacion GEOGRAPHY(POINT, 4326)
);

CREATE INDEX idx_lugares_ubicacion ON lugares USING GIST (ubicacion);

-- Insertar
INSERT INTO lugares (nombre, ubicacion) VALUES 
('Madrid', ST_SetSRID(ST_MakePoint(-3.7038, 40.4168), 4326));

-- Queries
SELECT nombre FROM lugares
WHERE ST_DWithin(ubicacion, ST_SetSRID(ST_MakePoint(-3.7, 40.4), 4326), 10000);

SELECT ST_Distance(
    ST_SetSRID(ST_MakePoint(-3.7, 40.4), 4326),
    ST_SetSRID(ST_MakePoint(-3.7038, 40.4168), 4326)
) AS distancia_metros;

-- MySQL / SQL Server / Oracle: tipos GEOGRAPHY/GEOMETRY nativos
```

### 13.3 Grafos (Apache AGE / SQL Server Graph / Oracle PGX)

```sql
-- Apache AGE (PostgreSQL extension)
CREATE EXTENSION age;
SET search_path = ag_catalog, "$user", public;

SELECT * FROM cypher('mi_grafo', $$
    MATCH (u:Usuario)-[:COMPRO]->(p:Producto)
    WHERE u.edad > 30
    RETURN u.nombre, p.nombre
$$) AS (usuario agtype, producto agtype);

-- SQL Server Graph
CREATE TABLE Usuarios (Id INT PRIMARY KEY, Nombre VARCHAR(100)) AS NODE;
CREATE TABLE Productos (Id INT PRIMARY KEY, Nombre VARCHAR(100)) AS NODE;
CREATE TABLE Compro (Fecha DATE) AS EDGE;

INSERT INTO Usuarios VALUES (1, 'Ana');
INSERT INTO Productos VALUES (1, 'Laptop');
INSERT INTO Compro VALUES ((SELECT $node_id FROM Usuarios WHERE Id=1), (SELECT $node_id FROM Productos WHERE Id=1), GETDATE());

MATCH (u:Usuarios)-[:Compro]->(p:Productos)
WHERE u.Nombre = 'Ana'
RETURN p.Nombre;
```

---

## 14. Procedimientos almacenados, paquetes, migraciones

### 14.1 Procedimientos almacenados (ya cubierto en 9.2)

### 14.2 Paquetes (Oracle / PostgreSQL packages)

```sql
-- Oracle Package
CREATE OR REPLACE PACKAGE pkg_usuarios AS
    FUNCTION obtener_total(p_usuario_id NUMBER) RETURN NUMBER;
    PROCEDURE actualizar_saldo(p_usuario_id NUMBER, p_monto NUMBER);
END pkg_usuarios;

CREATE OR REPLACE PACKAGE BODY pkg_usuarios AS
    FUNCTION obtener_total(p_usuario_id NUMBER) RETURN NUMBER IS
        v_total NUMBER;
    BEGIN
        SELECT COALESCE(SUM(total), 0) INTO v_total FROM ordenes WHERE usuario_id = p_usuario_id;
        RETURN v_total;
    END;
    
    PROCEDURE actualizar_saldo(p_usuario_id NUMBER, p_monto NUMBER) IS
    BEGIN
        UPDATE usuarios SET saldo = saldo + p_monto WHERE id = p_usuario_id;
    END;
END pkg_usuarios;
```

### 14.3 Migraciones (Versionado de schema)

```bash
# Flyway (Java/Spring, CLI)
# Archivos: V1__create_users.sql, V2__add_email_index.sql
flyway migrate

# Liquibase (XML/YAML/SQL)
# db.changelog-master.xml
liquibase update

# Golang: golang-migrate
# migrate -path migrations -database "postgres://..." up

# Node.js: knex, prisma migrate, sequelize migrations
# Python: alembic, django migrations
# Go: golang-migrate, sql-migrate
# Rust: sqlx, sea-orm migrations
```

```sql
-- Ejemplo migración SQL versionada
-- V3__add_telefono_to_usuarios.sql
ALTER TABLE usuarios ADD COLUMN telefono VARCHAR(20);
CREATE INDEX idx_usuarios_telefono ON usuarios (telefono);

-- Rollback (V3__add_telefono_to_usuarios.rollback.sql)
DROP INDEX IF EXISTS idx_usuarios_telefono;
ALTER TABLE usuarios DROP COLUMN telefono;
```

---

## 15. Performance: profiling, tuning, capacity planning

### 15.1 Profiling por motor

```sql
-- PostgreSQL
-- pg_stat_statements extension
CREATE EXTENSION pg_stat_statements;
SELECT query, calls, total_time, mean_time, rows
FROM pg_stat_statements
ORDER BY total_time DESC LIMIT 20;

-- pg_stat_activity (current queries)
SELECT pid, state, query_start, query FROM pg_stat_activity WHERE state = 'active';

-- MySQL
-- performance_schema
SELECT * FROM performance_schema.events_statements_summary_by_digest
ORDER BY SUM_TIMER_WAIT DESC LIMIT 20;

-- SQL Server
-- Query Store (enabled by default 2016+)
SELECT * FROM sys.query_store_runtime_stats 
JOIN sys.query_store_plan ON ...
ORDER BY avg_duration DESC;

-- Oracle
-- AWR / ASH reports
-- DBMS_WORKLOAD_REPOSITORY
```

### 15.2 Tuning típico

```sql
-- PostgreSQL postgresql.conf
shared_buffers = 4GB                    # 25% RAM
effective_cache_size = 12GB             # 75% RAM
work_mem = 64MB                         # por operación sort/hash
maintenance_work_mem = 512MB
random_page_cost = 1.1                  # SSD
effective_io_concurrency = 200          # SSD
max_worker_processes = 8
max_parallel_workers_per_gather = 4
wal_buffers = 16MB
checkpoint_completion_target = 0.9
wal_writer_delay = 10ms

-- MySQL my.cnf
innodb_buffer_pool_size = 8G
innodb_log_file_size = 1G
innodb_flush_log_at_trx_commit = 1
innodb_flush_method = O_DIRECT
innodb_file_per_table = 1

-- SQL Server
MAXDOP = 8 (or #CPUs)
Cost Threshold for Parallelism = 50
```

### 15.3 Capacity Planning

```sql
-- Tamaño tabla
-- PostgreSQL
SELECT pg_size_pretty(pg_total_relation_size('usuarios'));
SELECT pg_size_pretty(pg_relation_size('usuarios'));  -- sin índices/toast
SELECT pg_size_pretty(pg_indexes_size('usuarios'));

-- MySQL
SELECT table_name, ROUND(((data_length + index_length) / 1024 / 1024), 2) AS size_mb
FROM information_schema.tables WHERE table_schema = 'miDB';

-- Crecimiento estimado
-- rows_per_day * avg_row_size * 365 = GB/año
```

---

## 16. DevOps: CI/CD, migraciones, testing, observabilidad

### 16.1 CI/CD para Base de Datos

```yaml
# .github/workflows/db-ci.yml
name: Database CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - name: Run migrations
        run: |
          export DATABASE_URL=postgresql://postgres:test@localhost:5432/test
          migrate -path migrations -database $DATABASE_URL up
      - name: Run tests
        run: |
          export DATABASE_URL=postgresql://postgres:test@localhost:5432/test
          go test ./... -v
      - name: Lint SQL
        run: |
          sqlfluff lint migrations/
```

### 16.2 Testing de base de datos

```go
// Go + testify + testcontainers
func TestUsuarioRepository(t *testing.T) {
    // Setup testcontainer
    ctx := context.Background()
    pgContainer, _ := postgres.Run(ctx, "postgres:16", 
        postgres.WithDatabase("test"),
        postgres.WithUsername("test"),
        postgres.WithPassword("test"))
    defer pgContainer.Terminate(ctx)
    
    connStr, _ := pgContainer.ConnectionString(ctx)
    db, _ := sql.Open("pgx", connStr)
    
    // Run migrations
    migrate.Up()
    
    repo := NewUsuarioRepository(db)
    
    t.Run("crear usuario", func(t *testing.T) {
        u := &Usuario{Email: "test@test.com", Nombre: "Test"}
        err := repo.Crear(u)
        assert.NoError(t, err)
        assert.NotZero(t, u.ID)
    })
}
```

### 16.3 Observabilidad

```yaml
# Prometheus metrics (postgres_exporter, mysqld_exporter)
# Grafana dashboards: 
# - Connections, QPS, Latency (p50, p95, p99)
# - Cache hit ratio, Buffer pool usage
# - Replication lag, Disk usage, CPU/Memory
# - Slow queries, Deadlocks, Lock waits
# - Backup status, Restore test status

# Logs estructurados (JSON)
# Loki / ELK / Datadog / CloudWatch
```

---

## 17. Dialectos: PostgreSQL, MySQL, SQL Server, Oracle

### 17.1 Diferencias clave de sintaxis

| Característica | PostgreSQL | MySQL | SQL Server | Oracle |
|----------------|------------|-------|------------|--------|
| **Auto-increment** | `BIGSERIAL` / `GENERATED AS IDENTITY` | `AUTO_INCREMENT` | `IDENTITY(1,1)` | `GENERATED AS IDENTITY` |
| **UPSERT** | `ON CONFLICT ... DO UPDATE` | `ON DUPLICATE KEY UPDATE` | `MERGE` | `MERGE` |
| **RETURNING** | `RETURNING *` | N/A (LAST_INSERT_ID) | `OUTPUT INSERTED.*` | `RETURNING ... INTO` |
| **LIMIT/OFFSET** | `LIMIT 10 OFFSET 20` | `LIMIT 10 OFFSET 20` | `OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY` | `OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY` (12c+) |
| **String concat** | `\|\|` | `CONCAT()` | `+` | `\|\|` / `CONCAT()` |
| **Date math** | `+ INTERVAL '1 day'` | `DATE_ADD(..., INTERVAL 1 DAY)` | `DATEADD(day, 1, ...)` | `+ 1` / `ADD_MONTHS` |
| **Boolean** | `BOOLEAN` | `TINYINT(1)` | `BIT` | `NUMBER(1)` |
| **Regex** | `~`, `~*`, `SIMILAR TO` | `REGEXP`, `RLIKE` | `LIKE` (limited) / CLR | `REGEXP_LIKE` |
| **Arrays** | `ARRAY[1,2,3]`, `unnest()` | JSON | N/A | `VARRAY`, `NESTED TABLE` |
| **CTE Recursivo** | `WITH RECURSIVE` | `WITH RECURSIVE` (8.0+) | Recursive CTE | Recursive CTE (11gR2+) |
| **Window Functions** | Completo | 8.0+ | Completo (2012+) | Completo (12c+) |
| **JSON** | `JSONB` (recomendado) | `JSON` | `JSON_VALUE`, `JSON_QUERY` | `JSON` (21c+), `JSON_VALUE` |
| **Full Text Search** | `to_tsvector`, `GIN` | `FULLTEXT` | `FULLTEXT` | `CTXSYS.CONTEXT` |
| **Windowing** | `RANGE/ROWS BETWEEN` | 8.0+ | Completo | Completo |

### 17.2 Administración por motor

| Tarea | PostgreSQL | MySQL | SQL Server | Oracle |
|-------|------------|-------|------------|--------|
| **Backup lógico** | `pg_dump` | `mysqldump` | `sqlcmd` + `bcp` / SSMS | `expdp` / `exp` |
| **Backup físico** | `pg_basebackup` | `xtrabackup` / `mariabackup` | VSS / Snapshot | RMAN |
| **PITR** | WAL + base backup | Binlog + full backup | Transaction Log + Full backup | RMAN + Archivelogs |
| **Replicación** | Streaming / Logical | GTID / Semi-sync | AlwaysOn AG / Mirroring | Data Guard / GoldenGate |
| **Monitoring** | `pg_stat_statements`, `pg_stat_activity` | `performance_schema`, `sys` | DMVs, Query Store | AWR, ASH, V$ views |
| **Vacuum/Maintenance** | `VACUUM`, `ANALYZE`, `autovacuum` | `ANALYZE`, `OPTIMIZE TABLE` | `UPDATE STATISTICS`, `DBCC` | `DBMS_STATS`, `DBMS_STATS.GATHER_TABLE_STATS` |

---

## 18. Ejemplos prácticos explicados paso a paso

### 18.1 Ejemplo 1: E-commerce - Consulta de carrito con totales

```sql
-- Esquema simplificado
CREATE TABLE usuarios (id BIGSERIAL PRIMARY KEY, email VARCHAR(255), nombre VARCHAR(100));
CREATE TABLE productos (id BIGSERIAL PRIMARY KEY, nombre VARCHAR(100), precio NUMERIC(10,2), stock INT);
CREATE TABLE carritos (id BIGSERIAL PRIMARY KEY, usuario_id BIGINT REFERENCES usuarios(id), creado_en TIMESTAMPTZ DEFAULT NOW());
CREATE TABLE carrito_items (id BIGSERIAL PRIMARY KEY, carrito_id BIGINT REFERENCES carritos(id), producto_id BIGINT REFERENCES productos(id), cantidad INT CHECK (cantidad > 0));

-- Query: Carrito con totales
SELECT 
    c.id AS carrito_id,
    u.nombre AS usuario,
    json_agg(json_build_object(
        'producto_id', p.id,
        'nombre', p.nombre,
        'precio_unitario', p.precio,
        'cantidad', ci.cantidad,
        'subtotal', (p.precio * ci.cantidad)
    )) AS items,
    SUM(p.precio * ci.cantidad) AS total
FROM carritos c
JOIN usuarios u ON c.usuario_id = u.id
JOIN carrito_items ci ON c.id = ci.carrito_id
JOIN productos p ON ci.producto_id = p.id
WHERE c.usuario_id = 1
GROUP BY c.id, u.nombre;
```

### 18.2 Ejemplo 2: Reporte de ventas con ventana móvil

```sql
-- Ventas diarias con promedio móvil 7 días
WITH ventas_diarias AS (
    SELECT 
        DATE(fecha) AS dia,
        SUM(total) AS total_dia
    FROM ventas
    WHERE fecha >= CURRENT_DATE - INTERVAL '90 days'
    GROUP BY DATE(fecha)
)
SELECT 
    dia,
    total_dia,
    AVG(total_dia) OVER (ORDER BY dia ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS media_movil_7d,
    SUM(total_dia) OVER (ORDER BY dia ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS suma_movil_7d
FROM ventas_diarias
ORDER BY dia;
```

### 18.3 Ejemplo 3: Jerarquía organizacional con CTE recursivo

```sql
-- Estructura: empleados (id, nombre, manager_id)
WITH RECURSIVE jerarquia AS (
    -- Anchor: CEO (sin manager)
    SELECT id, nombre, manager_id, 0 AS nivel, nombre::TEXT AS path
    FROM empleados
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive: subordinados
    SELECT e.id, e.nombre, e.manager_id, j.nivel + 1, j.path || ' > ' || e.nombre
    FROM empleados e
    JOIN jerarquia j ON e.manager_id = j.id
)
SELECT nivel, LPAD('', nivel * 2, ' ') || nombre AS organigrama
FROM jerarquia
ORDER BY path;
```

---

## 19. Mini proyectos

### 19.1 Proyecto 1: Data Warehouse estrella (Star Schema)

**Especificación:**
- Fact table: `ventas` (fecha_key, cliente_key, producto_key, tienda_key, cantidad, precio, total)
- Dimension tables: `dim_fecha`, `dim_cliente`, `dim_producto`, `dim_tienda`
- ETL nocturno (Airflow/dbt) desde OLTP
- Cubos OLAP para BI (Metabase, Superset, Power BI)
- Particionado por fecha en fact table
- Materialized views para dashboards frecuentes

### 19.2 Proyecto 2: Sistema de reservas con control de concurrencia

**Especificación:**
- Recursos (salas, equipos, vehículos) con disponibilidad horaria
- Reservas con validación de solapamiento (EXCLUDE constraint / triggers)
- Lista de espera automática
- Cancelaciones con liberación y notificación a siguiente en espera
- Historial de cambios (audit log)
- API idempotente para reintentos

### 19.3 Proyecto 3: Migración legacy → Cloud (Oracle → PostgreSQL / SQL Server → Azure SQL)

**Especificación:**
- Assessment: DMA / Schema Conversion Tool / Ora2Pg
- Conversión de PL/SQL → PL/pgSQL / T-SQL
- Validación de datos (checksums, row counts, sampling)
- CDC para sync continuo (GoldenGate / Qlik Replicate / Debezium)
- Cutover plan (blue/green, rolling, big bang)
- Rollback plan y testing de performance

---

## 20. Referencias oficiales y recursos

### 20.1 Documentación oficial

| Motor | URL |
|-------|-----|
| **PostgreSQL** | https://www.postgresql.org/docs/16/ |
| **MySQL** | https://dev.mysql.com/doc/refman/8.0/en/ |
| **SQL Server** | https://learn.microsoft.com/en-us/sql/sql-server/ |
| **Oracle** | https://docs.oracle.com/en/database/oracle/oracle-database/23/ |
| **SQL Standard** | https://www.iso.org/standard/76583.html (SQL:2023) |
| **SQLite** | https://www.sqlite.org/docs.html |

### 20.2 Libros recomendados

| Libro | Autor | Enfoque |
|-------|-------|---------|
| **SQL Performance Explained** | Markus Winand | Índices, planes, tuning (gratis online) |
| **Use The Index, Luke!** | Markus Winand | Índices prácticos (gratis online) |
| **High Performance MySQL** (4th ed) | Schwartz, Zaitsev, Tkachenko | MySQL tuning |
| **PostgreSQL 16 Administration** | Simon Riggs, Gianni Ciolli | Admin, tuning, HA |
| **SQL Server 2022 Administration Inside Out** | Randolph West, et al. | Admin enterprise |
| **Oracle Database 23c PL/SQL** | Steven Feuerstein | PL/SQL avanzado |
| **SQL Antipatterns** | Bill Karwin | Errores comunes, soluciones |
| **Database Internals** | Alex Petrov | Storage engines, B+Tree, LSM |

### 20.3 Recursos de aprendizaje

| Recurso | URL | Tipo |
|---------|-----|------|
| **Mode SQL Tutorial** | https://mode.com/sql-tutorial/ | Tutorial interactivo |
| **SQLZoo** | https://sqlzoo.net/ | Ejercicios interactivos |
| **LeetCode Database** | https://leetcode.com/problemset/database/ | Problemas SQL |
| **DB Fiddle** | https://www.db-fiddle.com/ | Playground online multi-motor |
| **SQL Fiddle** | http://sqlfiddle.com/ | Playground legacy |
| **DB-Engines Ranking** | https://db-engines.com/en/ranking | Popularidad motores |

### 20.4 Herramientas ecosistema

| Categoría | Herramientas |
|-----------|-------------|
| **GUI Clients** | DBeaver, DataGrip, TablePlus, pgAdmin, MySQL Workbench, Azure Data Studio, SSMS, Oracle SQL Developer |
| **CLI** | psql, mysql, sqlcmd, sqlplus, sqlite3 |
| **Migration** | Flyway, Liquibase, golang-migrate, knex, alembic, prisma migrate, EF Core migrations |
| **Testing** | testcontainers, DbUnit, tSQLt, utPLSQL, pgTAP |
| **Monitoring** | pg_stat_statements, Query Store, AWR/ASH, PMM, Datadog, New Relic, Prometheus exporters |
| **Profiling** | pg_stat_statements, pg_stat_activity, performance_schema, Query Store, AWR/ASH, SQL Trace/TKPROF |
| **Schema Diff** | pg_dump --schema-only, mysqldump --no-data, SSMS Schema Compare, Redgate SQL Compare, Liquibase diff |
| **Data Generation** | generatedata.com, Mockaroo, Faker libraries, dbgen |
| **Visualization** | ER diagrams: pgAdmin, DBeaver, MySQL Workbench, ERDPlus, dbdiagram.io |

---

## Apéndice A: Referencia rápida SQL:2023 / Dialectos

### Palabras clave reservadas (comunes)
```
SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT, OFFSET
JOIN, INNER, LEFT, RIGHT, FULL, OUTER, CROSS, ON, USING
INSERT, UPDATE, DELETE, MERGE, UPSERT
CREATE, ALTER, DROP, TRUNCATE
INDEX, CONSTRAINT, PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, DEFAULT, NOT NULL
VIEW, MATERIALIZED VIEW
FUNCTION, PROCEDURE, TRIGGER
TRANSACTION, BEGIN, COMMIT, ROLLBACK, SAVEPOINT
GRANT, REVOKE, ROLE, USER
WITH, RECURSIVE
CASE, WHEN, THEN, ELSE, END
CAST, CONVERT, COALESCE, NULLIF
EXISTS, IN, BETWEEN, LIKE, ILIKE, REGEXP, SIMILAR TO
UNION, INTERSECT, EXCEPT, MINUS
WINDOW, OVER, PARTITION BY, ROWS, RANGE
```

### Funciones ventana (sintaxis común)
```sql
FUNCTION() OVER (
    PARTITION BY col1, col2
    ORDER BY col3 DESC
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    -- RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    -- ROWS BETWEEN 3 PRECEDING AND 3 FOLLOWING
)
```

### JSON Path (común)
```sql
-- PostgreSQL: data->>'key', data->'key', data #> '{path,to,key}'
-- MySQL: JSON_EXTRACT(data, '$.key'), JSON_UNQUOTE(), JSON_CONTAINS()
-- SQL Server: JSON_VALUE(), JSON_QUERY(), JSON_MODIFY()
-- Oracle: JSON_VALUE(), JSON_QUERY(), JSON_TABLE()
```

---

## Apéndice B: Checklist de revisión de código SQL

- [ ] Nombres de tablas/columnas en snake_case (consistente)
- [ ] PK en todas las tablas (BIGSERIAL / IDENTITY / GENERATED AS IDENTITY)
- [ ] FK con ON DELETE/UPDATE apropiado (CASCADE, RESTRICT, SET NULL)
- [ ] Índices en FK, columnas de WHERE/JOIN/ORDER BY frecuentes
- [ ] Índices compuestos siguiendo ESR rule (Equality, Sort, Range)
- [ ] Índices parciales/filtrados para subconjuntos comunes
- [ ] Constraints CHECK para validación dominio
- [ ] NOT NULL en columnas obligatorias
- [ ] DEFAULT values para timestamps, flags, contadores
- [ ] Tipos de datos apropiados (NUMERIC para dinero, UUID para IDs distribuidos, TIMESTAMPTZ para zonas horarias)
- [ ] JSONB/JSON para datos semi-estructurados con GIN index
- [ ] Particionado para tablas grandes (>100GB o >100M rows)
- [ ] Vistas para abstracción, seguridad, compatibilidad
- [ ] Funciones para lógica reutilizable, encapsulación
- [ ] Triggers solo para auditoría, integridad compleja, never business logic
- [ ] Transacciones cortas, nivel aislamiento apropiado
- [ ] Deadlock prevention: orden consistente acceso, transacciones cortas
- [ ] Prepared statements / parameterized queries (no concatenación SQL)
- [ ] READ COMMITTED como default, SERIALIZABLE solo cuando necesario
- [ ] Connection pooling configurado (PgBouncer, HikariCP, etc.)
- [ ] Estadísticas actualizadas (ANALYZE, UPDATE STATISTICS, DBMS_STATS)
- [ ] Monitoreo: slow queries, locks, deadlocks, replication lag, disk, CPU, RAM
- [ ] Backup verificado + PITR probado
- [ ] Security: least privilege, TLS, TDE, column encryption para PII, auditing
- [ ] Documentación: ERD, data dictionary, data dictionary, runbooks

---

*Fin de la Guía Completa de SQL*  
**Versión:** 1.0 (noviembre 2026)  
**Estándar objetivo:** SQL:2023 (ISO/IEC 9075)  
**Dialectos cubiertos:** PostgreSQL 16, MySQL 8.0, SQL Server 2022, Oracle 23c  
**Licencia:** Material educativo independiente. Consultar licencias de cada motor y herramientas referenciadas.