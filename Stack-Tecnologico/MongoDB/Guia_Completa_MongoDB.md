![Logotipo de MongoDB](https://www.mongodb.com/assets/images/global/leaf_logo_mark_color.png)

# Guía completa de MongoDB

**Versión objetivo:** MongoDB 7.0 / 8.0  
**Fecha de referencia:** 18 de noviembre de 2026  
**Nivel:** progresivo, desde fundamentos hasta arquitectura de producción  
**Propósito:** material de estudio y consulta técnica para diseñar, operar y escalar bases de datos MongoDB en entornos modernos.

> MongoDB 7.0 fue liberado en agosto 2023 (LTS hasta agosto 2026). MongoDB 8.0 (2024) añade mejoras en series temporales, encriptación consultable, vector search nativo, y mejoras en sharding. La imagen enlazada es el logotipo oficial de MongoDB; su visualización depende del visor Markdown.

## Índice

1. [Fundamentos y arquitectura de MongoDB](#1-fundamentos-y-arquitectura-de-mongodb)
2. [Instalación, despliegue y topologías](#2-instalación-despliegue-y-topologías)
3. [Modelado de datos: documentos, esquemas, relaciones](#3-modelado-de-datos-documentos-esquemas-relaciones)
4. [CRUD: operaciones básicas y avanzadas](#4-crud-operaciones-básicas-y-avanzadas)
5. [Índices: tipos, estrategias, optimización](#5-índices-tipos-estrategias-optimización)
6. [Agregación: pipeline, etapas, optimización](#6-agregación-pipeline-etapas-optimización)
7. [Transacciones: ACID, multi-documento, distribuidas](#7-transacciones-acid-multi-documento-distribuidas)
8. [Replicación: Replica Sets, failover, consistencia](#8-replicación-replica-sets-failover-consistencia)
9. [Sharding: particionado horizontal, zonas, chunk migration](#9-sharding-particionado-horizontal-zonas-chunk-migration)
10. [Seguridad: autenticación, autorización, encriptación, auditoría](#10-seguridad-autenticación-autorización-encriptación-auditoría)
11. [Performance: profiling, explain plans, cache, compresión](#11-performance-profiling-explain-plans-cache-compresión)
12. [Backup, restore, point-in-time recovery](#12-backup-restore-point-in-time-recovery)
13. [Cambio de streams, triggers, atlas search, vector search](#12-cambio-de-streams-triggers-atlas-search-vector-search)
14. [Drivers oficiales: Node.js, Python, Go, Java, C#](#14-drivers-oficiales-nodejs-python-go-java-c)
15. [Operaciones: monitoring, alerting, mantenimiento, upgrades](#15-operaciones-monitoring-alerting-mantenimiento-upgrades)
16. [Arquitectura de referencia: patrones, anti-patrones, migraciones](#16-arquitectura-de-referencia-patrones-anti-patrones-migraciones)
17. [Ejemplos prácticos explicados paso a paso](#17-ejemplos-prácticos-explicados-paso-a-paso)
18. [Mini proyectos](#18-mini-proyectos)
19. [Referencias oficiales y recursos](#19-referencias-oficiales-y-recursos)

---

## 1. Fundamentos y arquitectura de MongoDB

### 1.1 Qué es MongoDB

MongoDB es una base de datos **NoSQL documental** de código abierto, diseñada para escalabilidad horizontal, flexibilidad de esquema y alto rendimiento. Desarrollada por MongoDB Inc. (antes 10gen), liberada en 2009.

| Característica | Descripción |
|----------------|-------------|
| **Document-oriented** | Almacena documentos BSON (Binary JSON) en colecciones |
| **Schema flexible** | Sin schema rígido; validación opcional (`validator`) |
| **Escalabilidad horizontal** | Sharding nativo (particionado horizontal automático) |
| **Alta disponibilidad** | Replica Sets con failover automático |
| **Consultas ricas** | Filtros, proyección, agregación, geoespacial, texto, vector |
| **Transacciones ACID** | Multi-documento, multi-colección, multi-base de datos |
| **Agregación potente** | Pipeline estilo Unix, expressiones, ventanas, lookups |

### 1.2 Arquitectura conceptual

```
MongoDB Cluster
├── Config Servers (3+)          # Metadata, sharding config
├── Mongos Routers (n)           # Query router, shard chunk routing
└── Shards (n)                   # Cada shard = Replica Set (3+ nodos)
    ├── Primary                  # Escrituras, reads (si readPreference=primary)
    ├── Secondary (2+)           # Reads (si readPreference=secondary), replicación
    └── Arbiter (opcional)       # Solo voto, sin datos
```

### 1.3 Modelo de datos

| Concepto | Equivalente SQL | Descripción |
|----------|-----------------|-------------|
| **Database** | Database | Contenedor lógico de colecciones |
| **Collection** | Table | Grupo de documentos (sin schema fijo) |
| **Document** | Row/Record | Registro BSON (JSON binario) |
| **Field** | Column | Par clave-valor dentro del documento |
| **Index** | Index | Estructura para acelerar consultas |
| **Embedded Document** | JOIN / Foreign Key | Documento anidado (denormalizado) |
| **Reference (DBRef)** | Foreign Key | Referencia a otro documento |

### 1.4 BSON (Binary JSON)

| Tipo BSON | Descripción | Ejemplo |
|-----------|-------------|---------|
| `double` | 64-bit float | `3.14` |
| `string` | UTF-8 string | `"hola"` |
| `document` | Embedded doc | `{ "a": 1 }` |
| `array` | Array | `[1, 2, 3]` |
| `binary` | Binario | `BinData(0, "...")` |
| `objectId` | 12-byte ID | `ObjectId("507f1f77bcf86cd799439011")` |
| `bool` | Boolean | `true` / `false` |
| `datetime` | UTC datetime | `ISODate("2024-01-15T10:30:00Z")` |
| `null` | Null | `null` |
| `regex` | Expresión regular | `/patron/i` |
| `int32` / `int64` | Enteros | `NumberInt(42)` / `NumberLong("123")` |
| `decimal128` | Decimal de alta precisión | `NumberDecimal("123.45")` |

---

## 2. Instalación, despliegue y topologías

### 2.1 Instalación

```bash
# Ubuntu/Debian (repo oficial)
wget -qO - https://www.mongodb.org/static/pgp/server-7.0.asc | sudo apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
sudo apt update && sudo apt install -y mongodb-org

# macOS
brew tap mongodb/brew
brew install mongodb-community@7.0

# Windows: MSI installer desde mongodb.com

# Docker
docker run -d --name mongo -p 27017:27017 mongo:7.0
```

### 2.2 Configuración básica (`mongod.conf`)

```yaml
# /etc/mongod.conf
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: true
  wiredTiger:
    engineConfig:
      cacheSizeGB: 4  # 50% RAM - 1GB

systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

net:
  port: 27017
  bindIp: 127.0.0.1,10.0.0.1

security:
  authorization: enabled

replication:
  replSetName: "rs0"

sharding:
  clusterRole: shardsvr  # Para shards
```

### 2.3 Topologías de despliegue

| Topología | Uso | Características |
|-----------|-----|-----------------|
| **Standalone** | Dev/Test | Single node, sin HA |
| **Replica Set (3+)** | Producción estándar | HA, failover automático, reads escalables |
| **Sharded Cluster** | Big Data / Alta escala | Sharding horizontal, query router (mongos) |
| **MongoDB Atlas** | Cloud gestionado | Multi-cloud, serverless, backup, monitoring |
| **MongoDB Enterprise** | Empresas | LDAP, Kerberos, Auditing, Encryption at Rest |

### 2.4 Iniciar Replica Set (3 nodos)

```bash
# En cada nodo (mongod.conf con replication.replSetName: "rs0")
mongod --config /etc/mongod.conf --fork

# En uno de los nodos (mongosh)
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1:27017", priority: 2 },
    { _id: 1, host: "mongo2:27017", priority: 1 },
    { _id: 2, host: "mongo3:27017", priority: 1, arbiterOnly: false }
  ]
})

# Verificar estado
rs.status()
rs.isMaster()
```

---

## 3. Modelado de datos: documentos, esquemas, relaciones

### 3.1 Principios de modelado en MongoDB

| Principio | Descripción |
|-----------|-------------|
| **Datos que se acceden juntos, se almacenan juntos** | Embedding para datos de lectura conjunta |
| **Acceso a datos dicta estructura** | Modelar por patrones de consulta, no por normalización |
| **Duplicación controlada vs Joins costosos** | Denormalizar cuando lectura >> escritura |
| **Arrays para "muchos"** | Embedded arrays para cardinalidad baja-media |
| **Referencias para "muchos" grandes** | DBRefs / manual refs para cardinalidad alta |

### 3.2 Embedding vs Referencing

```javascript
// EMBEDDING (denormalizado) - Cuando:
// - Relación 1:Pocos
// - Lectura conjunta frecuente
// - Datos no compartidos
// - Tamaño documento < 16MB

// Usuario con direcciones embebidas
{
  _id: ObjectId("..."),
  nombre: "Ana",
  email: "ana@ejemplo.com",
  direcciones: [
    { tipo: "casa", calle: "Av. Principal 123", ciudad: "Madrid", cp: "28001" },
    { tipo: "trabajo", calle: "Calle Trabajo 45", ciudad: "Madrid", cp: "28010" }
  ]
}

// REFERENCING (normalizado) - Cuando:
// - Relación 1:Muchos (muchos grande)
// - Datos compartidos/actualizados independientemente
// - Evitar duplicación masiva

// Usuario con referencias a direcciones
{
  _id: ObjectId("..."),
  nombre: "Ana",
  email: "ana@ejemplo.com",
  direcciones_ids: [ ObjectId("..."), ObjectId("...") ]
}

// Colección direcciones separada
{ _id: ObjectId("..."), usuario_id: ObjectId("..."), tipo: "casa", calle: "..." }
```

### 3.3 Patrones de modelado comunes

| Patrón | Caso de uso | Ejemplo |
|--------|-------------|---------|
| **Embedded Document** | 1:Pocos, lectura conjunta | Usuario → Direcciones |
| **Array of Ancestors** | Jerarquías (categorías) | `{ path: [ObjectId("cat1"), ObjectId("cat2")] }` |
| **Materialized Path** | Paths rápidos | `{ path: "/electronics/phones/iphone" }` |
| **Bucket Pattern** | Series temporales / IoT | `{ sensor_id: 1, timestamps: [ISODate(...), ...], values: [23.5, ...] }` |
| **Outlier Pattern** | Valores atípicos | `{ _id, name, stats: { avg: 100 }, outlier: { _id, value: 10000 } }` |
| **Computed Pattern** | Valores derivados frecuentes | `{ price: 100, tax: 21, total: 121 }` |
| **Polymorphic Pattern** | Documentos heterogéneos | `{ type: "image", src: "..." }` / `{ type: "video", url: "..." }` |

### 3.4 Schema Validation (MongoDB 3.6+)

```javascript
db.createCollection("usuarios", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["nombre", "email", "edad"],
      properties: {
        nombre: { bsonType: "string", minLength: 1, maxLength: 100 },
        email: { bsonType: "string", pattern: "^[^@]+@[^@]+\\.[^@]+$" },
        edad: { bsonType: "int", minimum: 0, maximum: 150 },
        direcciones: {
          bsonType: "array",
          maxItems: 5,
          items: {
            bsonType: "object",
            required: ["tipo", "calle", "ciudad"],
            properties: {
              tipo: { enum: ["casa", "trabajo", "otro"] },
              calle: { bsonType: "string" },
              ciudad: { bsonType: "string" }
            }
          }
        }
      }
    }
  },
  validationLevel: "moderate",  // off | strict | moderate
  validationAction: "error"     // error | warn
})
```

---

## 4. CRUD: operaciones básicas y avanzadas

### 4.1 Conexión y Database/Collection

```javascript
// mongosh (shell moderno)
use miBasedatos
db = db.getSiblingDB("miBasedatos")

// Conexión con driver (ej. Node.js)
const { MongoClient } = require("mongodb");
const client = new MongoClient("mongodb://localhost:27017");
await client.connect();
const db = client.db("miBasedatos");
const coll = db.collection("usuarios");
```

### 4.2 Create (Insert)

```javascript
// Insert one
db.usuarios.insertOne({
  nombre: "Ana",
  email: "ana@ejemplo.com",
  edad: 30,
  activo: true,
  creado: new Date()
})

// Insert many (ordered: false = continue on error)
db.usuarios.insertMany([
  { nombre: "Bob", email: "bob@ejemplo.com", edad: 25 },
  { nombre: "Carlos", email: "carlos@ejemplo.com", edad: 35 }
], { ordered: false })

// Con _id personalizado
db.usuarios.insertOne({ _id: "usuario-001", nombre: "Ana" })
```

### 4.3 Read (Find)

```javascript
// Find one
db.usuarios.findOne({ email: "ana@ejemplo.com" })

// Find con filtro
db.usuarios.find({ edad: { $gte: 18 }, activo: true })

// Proyección (solo campos necesarios)
db.usuarios.find(
  { edad: { $gte: 18 } },
  { projection: { nombre: 1, email: 1, _id: 0 } }
)

// Orden, skip, limit
db.usuarios.find({ activo: true })
  .sort({ edad: -1 })      // -1 desc, 1 asc
  .skip(10)
  .limit(20)

// Cursor methods
const cursor = db.usuarios.find({ activo: true })
await cursor.toArray()
await cursor.forEach(doc => console.log(doc))
cursor.hasNext()
cursor.next()
```

### 4.4 Update

```javascript
// Update one
db.usuarios.updateOne(
  { email: "ana@ejemplo.com" },
  { $set: { edad: 31, actualizado: new Date() } }
)

// Update many
db.usuarios.updateMany(
  { activo: false },
  { $set: { archivado: true }, $currentDate: { archivado_en: true } }
)

// Upsert (insert si no existe)
db.usuarios.updateOne(
  { email: "nuevo@ejemplo.com" },
  { $set: { nombre: "Nuevo", activo: true }, $setOnInsert: { creado: new Date() } },
  { upsert: true }
)

// Replace (reemplaza documento completo salvo _id)
db.usuarios.replaceOne(
  { email: "ana@ejemplo.com" },
  { nombre: "Ana Nueva", email: "ana@ejemplo.com", edad: 32 }
)
```

### 4.5 Delete

```javascript
// Delete one
db.usuarios.deleteOne({ email: "ana@ejemplo.com" })

// Delete many
db.usuarios.deleteMany({ activo: false, archivado: true })

// Delete con filtro complejo
db.usuarios.deleteMany({
  $or: [
    { edad: { $lt: 18 } },
    { activo: false, ultima_conexion: { $lt: ISODate("2023-01-01") } }
  ]
})
```

### 4.6 Operadores de actualización

```javascript
// Campos
{ $set: { campo: valor } }
{ $unset: { campo: "" } }
{ $rename: { viejo: "nuevo" } }

// Arrays
{ $push: { tags: "nuevo" } }
{ $push: { tags: { $each: ["a", "b"], $slice: -5 } } }  // Keep last 5
{ $pull: { tags: "obsoleto" } }
{ $pullAll: { tags: ["a", "b"] } }
{ $addToSet: { tags: "unico" } }  // No duplicados
{ $pop: { array: 1 } }   // Last
{ $pop: { array: -1 } }  // First

// Aritméticos
{ $inc: { contador: 1 } }
{ $mul: { precio: 1.1 } }
{ $min: { minimo: 5 } }
{ $max: { maximo: 100 } }

// Condicionales
{ $set: { estado: { $cond: { if: { $gte: ["$edad", 18] }, then: "adulto", else: "menor" } } } }

// Current date
{ $currentDate: { actualizado: true, creado: { $type: "timestamp" } } }
```

---

## 5. Índices: tipos, estrategias, optimización

### 5.1 Tipos de índices

| Tipo | Descripción | Caso de uso |
|------|-------------|-------------|
| **Single Field** | `{ campo: 1 }` | Consultas por un campo |
| **Compound** | `{ a: 1, b: -1 }` | Consultas multi-campo (ESR rule) |
| **Multikey** | Array fields | `{ tags: 1 }` |
| **Text** | `{ texto: "text" }` | Búsqueda full-text |
| **Geospatial** | `2dsphere` / `2d` | Geo queries |
| **Hashed** | `{ _id: "hashed" }` | Sharding, distribución uniforme |
| **Wildcard** | `{ "$**": 1 }` | Campos dinámicos/impredecibles |
| **TTL** | `expireAfterSeconds` | Expiración automática |
| **Partial** | `partialFilterExpression` | Subset de documentos |
| **Sparse** | `sparse: true` | Solo docs con campo |
| **Unique** | `unique: true` | Unicidad |

### 5.2 Crear índices

```javascript
// Single
db.usuarios.createIndex({ email: 1 }, { unique: true })

// Compound (ESR Rule: Equality, Sort, Range)
db.usuarios.createIndex({ activo: 1, ciudad: 1, edad: -1 })

// Multikey (automático para arrays)
db.articulos.createIndex({ tags: 1 })

// Text
db.articulos.createIndex({ titulo: "text", contenido: "text" }, {
  weights: { titulo: 10, contenido: 1 },
  default_language: "spanish"
})

// Geospatial
db.lugares.createIndex({ ubicacion: "2dsphere" })

// TTL (expira documentos)
db.sesiones.createIndex({ creado: 1 }, { expireAfterSeconds: 3600 })

// Partial (solo docs con campo)
db.usuarios.createIndex(
  { email: 1 },
  { unique: true, partialFilterExpression: { email: { $exists: true } } }
)

// Wildcard (campos dinámicos)
db.productos.createIndex({ "atributos.$**": 1 })

// Opciones
db.coleccion.createIndex({ campo: 1 }, {
  background: true,      // Build en background
  name: "idx_email",     // Nombre personalizado
  unique: true,
  sparse: true,
  expireAfterSeconds: 3600,
  collation: { locale: "es", strength: 2 }
})
```

### 5.3 ESR Rule (Equality, Sort, Range)

```javascript
// Query: { activo: true, ciudad: "Madrid" }.sort({ edad: -1 })
// Índice óptimo: { activo: 1, ciudad: 1, edad: -1 }
// Orden: Equality (activo, ciudad) → Sort (edad) → Range (ninguno)

// Query: { edad: { $gte: 18 } }.sort({ nombre: 1 })
// Índice: { edad: 1, nombre: 1 }  (Range primero, luego Sort)
```

### 5.4 Análisis y gestión

```javascript
// Listar índices
db.coleccion.getIndexes()

// Stats
db.coleccion.stats()
db.coleccion.indexStats()

// Plan de ejecución
db.usuarios.find({ email: "ana@ejemplo.com" }).explain("executionStats")

// Drop index
db.usuarios.dropIndex("email_1")
db.usuarios.dropIndexes()  // Todos excepto _id

// Rebuild (reindex)
db.coleccion.reIndex()

// Índices ocultos (hidden)
db.coleccion.createIndex({ campo: 1 }, { hidden: true })
db.coleccion.getIndexes().filter(i => i.hidden)
```

### 5.4 Estrategias anti-patrones

| Anti-patrón | Problema | Solución |
|-------------|----------|----------|
| **Demasiados índices** | Escrituras lentas, RAM | Auditar uso con `$indexStats`, borrar no usados |
| **Índice en campo baja cardinalidad** | Poco selectivo | Índice compuesto con campos de alta cardinalidad |
| **Orden incorrecto en compound** | No usa índice para sort | Seguir ESR rule |
| **Índices en campos que cambian mucho** | Fragmentación | Evitar o usar partial indexes |

---

## 6. Agregación: pipeline, etapas, optimización

### 6.1 Pipeline básico

```javascript
db.ventas.aggregate([
  // 1. Filtrar (early filter)
  { $match: { fecha: { $gte: ISODate("2024-01-01") }, estado: "completado" } },
  
  // 2. Proyectar solo campos necesarios
  { $project: { cliente_id: 1, total: 1, items: 1, fecha: 1 } },
  
  // 3. Unwind array
  { $unwind: "$items" },
  
  // 3. Lookup (join)
  { $lookup: {
    from: "productos",
    localField: "items.producto_id",
    foreignField: "_id",
    as: "producto"
  }},
  { $unwind: "$producto" },
  
  // 4. Group (agregar)
  { $group: {
    _id: "$producto.categoria",
    total_ventas: { $sum: { $multiply: ["$items.cantidad", "$producto.precio"] } },
    count: { $sum: 1 }
  }},
  
  // 4. Sort
  { $sort: { total_ventas: -1 } },
  
  // 5. Limit
  { $limit: 10 }
])
```

### 6.2 Etapas principales

| Etapa | Descripción |
|-------|-------------|
| `$match` | Filtrar documentos (como find) |
| `$project` / `$addFields` / `$set` / `$unset` | Transformar forma |
| `$group` | Agregar (acumuladores) |
| `$sort` | Ordenar |
| `$limit` / `$skip` | Paginación |
| `$unwind` | Descomponer array |
| `$lookup` | Join (left outer join) |
| `$graphLookup` | Recursivo/hierárquico |
| `$facet` | Múltiples pipelines en uno |
| `$bucket` / `$bucketAuto` | Histogramas |
| `$sortByCount` | Conteo + sort |
| `$count` | Contar |
| `$sample` | Muestreo aleatorio |
| `$unionWith` | Unión de colecciones |
| `$setWindowFields` | Window functions (ranking, running totals) |

### 6.3 Acumuladores (`$group`)

```javascript
{ $group: {
  _id: "$categoria",
  count: { $sum: 1 },
  total: { $sum: "$precio" },
  avg: { $avg: "$precio" },
  min: { $min: "$precio" },
  max: { $max: "$precio" },
  first: { $first: "$nombre" },
  last: { $last: "$nombre" },
  push: { $push: "$$ROOT" },      // Array de docs
  addToSet: { $addToSet: "$tags" }, // Array único
  stdDevPop: { $stdDevPop: "$precio" },
  stdDevSamp: { $stdDevSamp: "$precio" }
}}
```

### 6.4 Expresiones útiles

```javascript
// Aritméticos
{ $add: [ "$precio", 10 ] }
{ $multiply: [ "$cantidad", "$precio" ] }
{ $divide: [ "$total", "$cantidad" ] }
{ $mod: [ "$valor", 10 ] }
{ $abs: { $subtract: [ "$a", "$b" ] } }

// Strings
{ $concat: [ "$nombre", " ", "$apellido" ] }
{ $toLower: "$email" }
{ $toUpper: "$codigo" }
{ $substr: [ "$codigo", 0, 3 ] }
{ $split: [ "$tags", "," ] }

// Fechas
{ $year: "$fecha" }
{ $month: "$fecha" }
{ $dayOfMonth: "$fecha" }
{ $dayOfWeek: "$fecha" }
{ $dateToString: { format: "%Y-%m-%d", date: "$fecha" } }
{ $dateDiff: { startDate: "$inicio", endDate: "$fin", unit: "day" } }

// Condicionales
{ $cond: { if: { $gte: ["$edad", 18] }, then: "adulto", else: "menor" } }
{ $switch: { branches: [{ case: { $lt: ["$edad", 18] }, then: "menor" }], default: "adulto" } }

// Arrays
{ $size: "$tags" }
{ $arrayElemAt: [ "$tags", 0 ] }
{ $filter: { input: "$tags", as: "t", cond: { $eq: ["$$t", "importante"] } } }
{ $map: { input: "$items", as: "i", in: { $multiply: ["$$i.precio", "$$i.cantidad"] } } }
{ $reduce: { input: "$items", initialValue: 0, in: { $add: ["$$value", "$$this.precio"] } } }
{ $zip: { inputs: ["$nombres", "$edades"] } }

// Objects
{ $mergeObjects: [ { a: 1 }, { b: 2 } ] }
{ $objectToArray: "$documento" }
{ $arrayToObject: [ { k: "a", v: 1 } ] }
```

### 6.5 Optimización del pipeline

```javascript
// 1. $match y $project TEMPRANO (reduce docs procesados)
{ $match: { activo: true } },
{ $project: { _id: 1, nombre: 1 } },

// 2. Índices cubiertos (covered query)
{ $match: { categoria: "electronica" } },
{ $project: { _id: 0, nombre: 1, precio: 1 } }
// Índice: { categoria: 1, nombre: 1, precio: 1 }

// 3. $unwind preserveNullAndEmptyArrays
{ $unwind: { path: "$items", preserveNullAndEmptyArrays: true } }

// 4. $lookup con pipeline (más eficiente que simple)
{ $lookup: {
  from: "productos",
  let: { producto_id: "$items.producto_id" },
  pipeline: [
    { $match: { $expr: { $eq: ["$_id", "$$producto_id"] } } },
    { $project: { nombre: 1, precio: 1 } }
  ],
  as: "producto"
}}

// 5. allowDiskUse para datasets grandes
db.coleccion.aggregate(pipeline, { allowDiskUse: true })

// 6. Hint para forzar índice
db.coleccion.aggregate(pipeline).hint({ activo: 1, categoria: 1 })

// 7. explain para analizar
db.coleccion.aggregate(pipeline).explain("executionStats")
```

### 6.6 Window Functions (`$setWindowFields`, MongoDB 5.0+)

```javascript
db.ventas.aggregate([
  { $sort: { fecha: 1 } },
  { $setWindowFields: {
    partitionBy: "$vendedor_id",
    sortBy: { fecha: 1 },
    output: {
      running_total: { $sum: "$total", window: { documents: ["unbounded", "current"] } },
      rank: { $rank: {} },
      dense_rank: { $denseRank: {} },
      row_number: { $documentNumber: {} },
      lead_total: { $shift: { output: "$total", by: 1 } },
      lag_total: { $shift: { output: "$total", by: -1 } }
    }
  }}
])
```

---

## 7. Transacciones: ACID, multi-documento, distribuidas

### 7.1 Transacciones básicas (MongoDB 4.0+)

```javascript
const session = client.startSession();

try {
  await session.withTransaction(async () => {
    const coll1 = db.collection("cuentas");
    const coll2 = db.collection("transacciones");
    
    // Transferencia
    await coll1.updateOne(
      { _id: "cuenta_A" },
      { $inc: { saldo: -100 } },
      { session }
    );
    
    await coll1.updateOne(
      { _id: "cuenta_B" },
      { $inc: { saldo: 100 } },
      { session }
    );
    
    await coll2.insertOne({
      from: "cuenta_A",
      to: "cuenta_B",
      monto: 100,
      fecha: new Date()
    }, { session });
  });
} finally {
  await session.endSession();
}
```

### 7.2 Opciones de transacción

```javascript
const session = client.startSession({
  defaultTransactionOptions: {
    readConcern: "snapshot",        // "local" | "majority" | "snapshot"
    writeConcern: { w: "majority" }, // w: 1 | "majority" | n
    readPreference: "primary",      // primary | secondary | nearest
    maxCommitTimeMS: 10000
  }
});
```

### 7.3 Consideraciones de transacciones

| Aspecto | Detalle |
|---------|---------|
| **Límite docs** | 1000 operaciones / 16MB por transacción |
| **Tiempo límite** | Default 60s (configurable `maxCommitTimeMS`) |
| **Isolation** | Snapshot isolation (repeatable read) |
| **Deadlocks** | MongoDB detecta y aborta (TransientTransactionError) |
| **Retry** | Reintentar en `TransientTransactionError` / `UnknownTransactionCommitResult` |
| **Performance** | Más lento que ops單獨; usar para atomicidad real |

### 7.4 Transacciones distribuidas (Sharded Clusters, 4.2+)

```javascript
// Misma API, funciona cross-shard
const session = client.startSession();

await session.withTransaction(async () => {
  // Operaciones en múltiples shards
  await db.coleccion1.updateOne({ _id: id1 }, { $inc: { x: 1 } }, { session });
  await db.coleccion2.updateOne({ _id: id2 }, { $inc: { y: 1 } }, { session });
});
```

---

## 8. Replicación: Replica Sets, failover, consistencia

### 8.1 Replica Set arquitectura

```
Primary (1)          ← Escrituras, reads (primary)
  │
  ├── Sync (oplog)   ← Replicación asíncrona
  │
  ├── Secondary 1    ← Reads (secondaryPreferred), voto
  ├── Secondary 2    ← Reads, voto
  └── Arbiter        ← Solo voto, sin datos
```

### 8.2 Configuración de miembros

```javascript
rs.conf()
/*
{
  _id: "rs0",
  version: 1,
  members: [
    { _id: 0, host: "mongo1:27017", priority: 2, tags: { dc: "dc1" } },
    { _id: 1, host: "mongo2:27017", priority: 1, tags: { dc: "dc1" } },
    { _id: 2, host: "mongo3:27017", priority: 1, tags: { dc: "dc2" } },
    { _id: 3, host: "mongo4:27017", arbiterOnly: true }
  ],
  settings: {
    chainingAllowed: true,
    heartbeatTimeoutSecs: 10,
    electionTimeoutMillis: 10000,
    catchUpTimeoutMillis: -1,
    catchUpTakeoverDelayMillis: 30000
  }
}
*/
```

### 8.3 Read Preferences

```javascript
// Driver level
const client = new MongoClient(uri, {
  readPreference: "secondaryPreferred",  // primary | primaryPreferred | secondary | secondaryPreferred | nearest
  readConcern: "majority"  // local | majority | linearizable | snapshot
});

// Por operación
db.coleccion.find().readPref("secondary", [{ dc: "dc1" }])
```

| Read Preference | Comportamiento |
|-----------------|----------------|
| `primary` | Solo primary (default) |
| `primaryPreferred` | Primary si disponible, sino secondary |
| `secondary` | Solo secondary |
| `secondaryPreferred` | Secondary si disponible, sino primary |
| `nearest` | Menor latencia (ping) |

### 8.3 Read/Write Concerns

```javascript
// Write Concern
{ w: "majority", j: true, wtimeout: 5000 }
// w: 1 | "majority" | n
// j: true (journal commit)
// wtimeout: ms timeout

// Read Concern
{ readConcern: { level: "majority" } }
// local | majority | linearizable | snapshot
```

### 8.4 Failover y elections

```javascript
// Forzar election (stepDown primary)
rs.stepDown(60, { force: true })

// Configurar prioridad
cfg = rs.conf()
cfg.members[0].priority = 3
rs.reconfig(cfg)

// Ver estado
rs.status()
rs.isMaster()
```

---

## 9. Sharding: particionado horizontal, zonas, chunk migration

### 9.1 Conceptos clave

| Concepto | Descripción |
|----------|-------------|
| **Shard** | Replica Set que almacena subset de datos |
| **Chunk** | Rango contiguo de shard key (default 64MB) |
| **Shard Key** | Campo(s) que determinan distribución |
| **Chunk Split** | División automática al exceder tamaño |
| **Chunk Migration** | Movimiento de chunks entre shards (balancer) |
| **Zone Sharding** | Afinidad geográfica/funcional de datos |

### 9.2 Shard Key selection (CRÍTICO)

```javascript
// BUENOS shard keys:
// - Alta cardinalidad
// - Distribución uniforme
// - Queries frecuentes incluyen shard key

// Shard key compuesto (recomendado)
sh.shardCollection("miDB.usuarios", { region: 1, usuario_id: "hashed" })

// Zonas geográficas
sh.addShardTag("shard0000", "US-EAST")
sh.addShardTag("shard0001", "EU-WEST")
sh.addTagRange("miDB.usuarios", { region: "US" }, { region: "US" }, "US-EAST")
sh.addTagRange("miDB.usuarios", { region: "EU" }, { region: "EU" }, "EU-WEST")
```

### 9.3 Habilitar sharding

```javascript
// 1. Habilitar sharding en DB
sh.enableSharding("miBasedatos")

// 2. Shard collection
sh.shardCollection("miBasedatos.usuarios", { usuario_id: "hashed" })

// 3. Ver estado
sh.status()
sh.getBalancerState()

// Controlar balancer
sh.startBalancer()
sh.stopBalancer()
sh.setBalancerWindow("02:00", "04:00")  // Ventana de mantenimiento
```

---

## 10. Seguridad: autenticación, autorización, encriptación, auditoría

### 10.1 Autenticación

```javascript
// Crear usuario admin
use admin
db.createUser({
  user: "admin",
  pwd: "password_seguro",
  roles: [{ role: "userAdminAnyDatabase", db: "admin" }]
})

// Usuario aplicación
use miBasedatos
db.createUser({
  user: "app_user",
  pwd: "password_seguro",
  roles: [
    { role: "readWrite", db: "miBasedatos" }
  ]
})

// Autenticación x.509 (certificados)
# mongod.conf
security:
  authorization: enabled
  clusterAuthMode: x509
```

### 10.2 Roles Built-in

| Categoría | Roles |
|-----------|-------|
| **Database** | `read`, `readWrite`, `dbAdmin`, `dbOwner`, `userAdmin` |
| **Cluster** | `clusterAdmin`, `clusterManager`, `clusterMonitor`, `hostManager`, `backup`, `restore` |
| **Global** | `root`, `userAdminAnyDatabase`, `dbAdminAnyDatabase`, `readWriteAnyDatabase` |

```javascript
// Rol personalizado
db.createRole({
  role: "analyticsUser",
  privileges: [
    { resource: { db: "analytics", collection: "" }, actions: ["find", "aggregate"] }
  ],
  roles: [{ role: "read", db: "analytics" }]
})

db.grantRolesToUser("analista", [{ role: "analyticsUser", db: "analytics" }])
```

### 10.3 Encriptación

```yaml
# Encryption at Rest (Enterprise)
security:
  enableEncryption: true
  encryptionKeyFile: /path/to/keyfile
  # O KMIP
  kmip:
    serverName: kmip.server.com
    port: 5696
    clientCertificateFile: /path/to/client.pem
    serverCAFile: /path/to/ca.pem

# TLS/SSL (Transporte)
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /path/to/server.pem
    CAFile: /path/to/ca.pem
```

### 10.4 Client-Side Field Level Encryption (CSFLE)

```javascript
// Auto-encryption con Data Encryption Keys (DEK) en Key Vault
const client = new MongoClient(uri, {
  autoEncryption: {
    keyVaultNamespace: "encryption.__keyVault",
    kmsProviders: {
      local: { key: masterKey }  // o AWS KMS, Azure Key Vault, GCP KMS
    },
    schemaMap: {
      "miDB.usuarios": {
        bsonType: "object",
        properties: {
          ssn: { encrypt: { bsonType: "string", algorithm: "AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic" } }
        }
      }
    }
  }
})
```

### 10.5 Auditing

```yaml
# mongod.conf (Enterprise)
auditLog:
  destination: file
  format: JSON
  path: /var/log/mongodb/audit.json
  filter: '{ atype: { $in: [ "authenticate", "createCollection", "dropCollection", "renameCollection" ] } }'
```

---

## 11. Performance: profiling, explain plans, cache, compresión

### 11.1 Profiling

```javascript
// Niveles: 0=off, 1=slow (>slowms), 2=all
db.setProfilingLevel(1, 100)  // Slow > 100ms

// Ver profile
db.system.profile.find().sort({ ts: -1 }).limit(5).pretty()

// Profiler stats
db.getProfilingStatus()
db.getProfilingLevel()
```

### 11.2 Explain Plans

```javascript
// Modos: queryPlanner, executionStats, allPlansExecution
db.usuarios.find({ email: "ana@ejemplo.com" }).explain("executionStats")

// Analizar
// - winningPlan: plan elegido
// - executionStats.executionTimeMillis
// - executionStats.totalKeysExamined / totalDocsExamined
// - IXSCAN vs COLLSCAN
// - IXSCAN con indexBounds correctos
```

### 11.3 WiredTiger Cache

```yaml
# mongod.conf
storage:
  wiredTiger:
    engineConfig:
      cacheSizeGB: 8  # Default: 50% RAM - 1GB
```

```javascript
// Stats
db.serverStatus().wiredTiger.cache
// - bytes currently in the cache
// - maximum bytes configured
// - track dirty bytes in the cache
```

### 11.4 Compresión

```yaml
# mongod.conf
storage:
  wiredTiger:
    collectionConfig:
      blockCompressor: zstd  # none | snappy | zlib | zstd (default)
    indexConfig:
      prefixCompression: true
```

```javascript
// Por colección
db.createCollection("logs", {
  storageEngine: {
    wiredTiger: { configString: "block_compressor=zstd" }
  }
})
```

---

## 12. Backup, restore, point-in-time recovery

### 12.1 Mongodump / Mongorestore

```bash
# Backup lógico
mongodump --uri="mongodb://user:pass@host:27017" --db=miDB --out=/backup/$(date +%F)

# Restore
mongorestore --uri="mongodb://user:pass@host:27017" --db=miDB /backup/2024-01-15/miDB

# Opciones útiles
mongodump --gzip --archive=/backup/miDB_$(date +%F).gz
mongorestore --gzip --archive=/backup/miDB_2024-01-15.gz
```

### 12.2 Filesystem Snapshots (Cloud/VM)

```bash
# AWS EBS / GCP Persistent Disk / Azure Disk
# 1. Flush writes
db.fsyncLock()
# 2. Snapshot volume
# 3. Unlock
db.fsyncUnlock()
```

### 12.3 Point-in-Time Recovery (PITR) - Oplog

```bash
# 1. Backup base (mongodump)
mongodump --oplog --out=/backup/base

# 2. Replay oplog hasta timestamp
mongorestore --oplogReplay --oplogLimit=1705312000:1 /backup/base

# O usar Oplog Replay tool
mongorestore --oplogReplay --oplogLimit="2024-01-15T10:30:00Z" /backup/base
```

### 12.4 MongoDB Atlas Backup (Cloud)

```yaml
# Atlas UI / CLI
# - Continuous backup (cada pocas horas)
# - Point-in-time recovery (último segundo)
# - Cross-region replication
# - Retention policies
```

---

## 13. Change Streams, Triggers, Atlas Search, Vector Search

### 13.1 Change Streams (MongoDB 3.6+)

```javascript
// Watch collection
const stream = db.usuarios.watch([
  { $match: { "fullDocument.activo": true } }
], { fullDocument: "updateLookup" });

for await (const change of stream) {
  console.log("Cambio:", change.operationType, change.fullDocument);
}

// Tipos: insert, update, replace, delete, invalidate, drop, rename
// Resumable con resumeToken
```

### 13.2 Triggers (MongoDB Atlas)

```javascript
// Database Trigger (Function)
// Trigger Type: Database Event
// Event: INSERT, UPDATE, DELETE, REPLACE
// Collection: usuarios
// Function:
exports = async function(changeEvent) {
  const doc = changeEvent.fullDocument;
  if (changeEvent.operationType === "INSERT") {
    await context.functions.execute("enviarBienvenida", doc.email);
  }
}
```

### 13.3 Atlas Search (Full-text + Vector)

```javascript
// Search Index Definition
{
  "mappings": {
    "dynamic": false,
    "fields": {
      "titulo": { "type": "string", "analyzer": "lucene.spanish" },
      "contenido": { "type": "string", "analyzer": "lucene.spanish" },
      "embedding": { "type": "knnVector", "dimensions": 1536, "similarity": "cosine" }
    }
  }
}

// Query
db.articulos.aggregate([
  { $search: {
    index: "default",
    text: { query: "mongodb tutorial", path: ["titulo", "contenido"] }
  }},
  { $limit: 10 }
])

// Vector Search (k-NN)
db.articulos.aggregate([
  { $vectorSearch: {
    index: "vector_index",
    path: "embedding",
    queryVector: [0.1, 0.2, ...],  // 1536 dims
    numCandidates: 100,
    limit: 10
  }},
  { $project: { score: { $meta: "vectorSearchScore" }, titulo: 1 } }
])
```

---

## 14. Drivers oficiales: Node.js, Python, Go, Java, C#

### 14.1 Node.js (mongodb driver)

```javascript
const { MongoClient } = require("mongodb");

async function main() {
  const client = new MongoClient("mongodb://localhost:27017");
  await client.connect();
  
  const db = client.db("miDB");
  const coll = db.collection("usuarios");
  
  // Insert
  await coll.insertOne({ nombre: "Ana", email: "ana@ejemplo.com" });
  
  // Find con async/await
  const usuario = await coll.findOne({ email: "ana@ejemplo.com" });
  
  // Cursor async iteration
  for await (const doc of coll.find({ activo: true }).limit(10)) {
    console.log(doc);
  }
  
  await client.close();
}
```

### 14.2 Python (pymongo)

```python
from pymongo import MongoClient
from pymongo.errors import DuplicateKeyError

client = MongoClient("mongodb://localhost:27017")
db = client["miDB"]
coll = db["usuarios"]

# Index
coll.create_index([("email", 1)], unique=True)

# Insert
try:
    coll.insert_one({"nombre": "Ana", "email": "ana@ejemplo.com"})
except DuplicateKeyError:
    print("Email ya existe")

# Find
usuario = coll.find_one({"email": "ana@ejemplo.com"})
for doc in coll.find({"activo": True}).sort("edad", -1).limit(10):
    print(doc)

# Aggregation
pipeline = [
    {"$match": {"activo": True}},
    {"$group": {"_id": "$ciudad", "count": {"$sum": 1}}}
]
list(coll.aggregate(pipeline))
```

### 14.3 Go (mongo-go-driver)

```go
package main

import (
    "context"
    "fmt"
    "go.mongodb.org/mongo-driver/bson"
    "go.mongodb.org/mongo-driver/mongo"
    "go.mongodb.org/mongo-driver/mongo/options"
)

func main() {
    ctx := context.Background()
    client, _ := mongo.Connect(ctx, options.Client().ApplyURI("mongodb://localhost:27017"))
    defer client.Disconnect(ctx)
    
    coll := client.Database("miDB").Collection("usuarios")
    
    // Insert
    _, err := coll.InsertOne(ctx, bson.M{"nombre": "Ana", "email": "ana@ejemplo.com"})
    
    // Find one
    var usuario bson.M
    err = coll.FindOne(ctx, bson.M{"email": "ana@ejemplo.com"}).Decode(&usuario)
    
    // Find con cursor
    cur, _ := coll.Find(ctx, bson.M{"activo": true}, options.Find().SetLimit(10))
    defer cur.Close(ctx)
    for cur.Next(ctx) {
        var doc bson.M
        cur.Decode(&doc)
        fmt.Println(doc)
    }
    
    // Aggregation
    pipeline := mongo.Pipeline{
        {{Key: "$match", Value: bson.M{"activo": true}}},
        {{Key: "$group", Value: bson.M{"_id": "$ciudad", "count": bson.M{"$sum": 1}}}}
    }
    cur, _ = coll.Aggregate(ctx, pipeline)
}
```

### 14.4 Java (Sync/Async Driver)

```java
// Sync
MongoClient mongo = MongoClients.create("mongodb://localhost:27017");
MongoDatabase db = mongo.getDatabase("miDB");
MongoCollection<Document> coll = db.getCollection("usuarios");

// Insert
coll.insertOne(new Document("nombre", "Ana").append("email", "ana@ejemplo.com"));

// Find
Document usuario = coll.find(eq("email", "ana@ejemplo.com")).first();

// Aggregate
List<Bson> pipeline = Arrays.asList(
    match(eq("activo", true)),
    group("$ciudad", sum("count", 1))
);
coll.aggregate(pipeline).forEach(doc -> System.out.println(doc.toJson()));
```

---

## 15. Operaciones: monitoring, alerting, mantenimiento, upgrades

### 15.1 Monitoring clave

```javascript
// Métricas críticas (db.serverStatus())
db.serverStatus().opcounters          // insert, query, update, delete, getmore, command
db.serverStatus().mem                 // resident, virtual, mapped
db.serverStatus().connections         // current, available, totalCreated
db.serverStatus().network             // bytesIn, bytesOut, numRequests
db.serverStatus().opLatencies         // reads, writes, commands latency
db.serverStatus().wiredTiger.cache    // cache usage, dirty bytes
db.serverStatus().repl                // replica set status
db.serverStatus().sharding            // sharding stats

// Current ops
db.currentOp({ "active": true, "secs_running": { $gt: 5 } })

// Kill op
db.killOp(opid)
```

### 15.2 Alerting (Prometheus + Grafana / Atlas Alerts / Datadog)

```yaml
# Alertas críticas recomendadas
- alert: MongoDBDown
  expr: up{job="mongodb"} == 0
  for: 1m

- alert: MongoDBReplicationLag
  expr: mongodb_replset_member_optime_date - mongodb_replset_member_optime_date{state="PRIMARY"} > 300
  for: 5m

- alert: MongoDBConnectionsHigh
  expr: mongodb_connections_current / mongodb_connections_available > 0.8
  for: 5m

- alert: MongoDBMemoryPressure
  expr: (mongodb_memory_resident / mongodb_memory_mapped) > 0.9
  for: 10m

- alert: MongoDBDiskSpaceLow
  expr: (mongodb_disk_free / mongodb_disk_total) < 0.1
  for: 5m
```

### 15.3 Mantenimiento rutinario

```javascript
// Compact (reclama espacio, requiere lock)
db.runCommand({ compact: "coleccion", force: true })

// Reindex (rebuild indexes)
db.coleccion.reIndex()

// Validate (check corruption)
db.coleccion.validate({ full: true })

// CollMod (cambiar opciones)
db.runCommand({
  collMod: "coleccion",
  validator: { $jsonSchema: { ... } },
  validationLevel: "moderate"
})

// TTL cleanup monitoring
db.sesiones.aggregate([
  { $match: { creado: { $lt: new Date(Date.now() - 3600000) } } },
  { $count: "expirados" }
])
```

### 15.4 Upgrades

```bash
# Minor version (ej. 7.0.1 → 7.0.2)
# 1. Upgrade secondaries one by one
# 2. Step down primary
# 3. Upgrade former primary

# Major version (ej. 6.0 → 7.0)
# 1. Upgrade to latest patch of current major
# 2. Set featureCompatibilityVersion
db.adminCommand({ setFeatureCompatibilityVersion: "6.0" })
# 3. Upgrade binaries one secondary at a time
# 4. Step down primary
# 5. Upgrade primary
# 6. Upgrade featureCompatibilityVersion
db.adminCommand({ setFeatureCompatibilityVersion: "7.0" })
```

---

## 16. Arquitectura de referencia: patrones, anti-patrones, migraciones

### 16.1 Patrones de arquitectura

| Patrón | Descripción | Caso de uso |
|--------|-------------|-------------|
| **Polyglot Persistence** | MongoDB + PostgreSQL + Redis | Cada DB para su fortaleza |
| **CQRS + Event Sourcing** | Write model (MongoDB) + Read models | Sistemas complejos, auditoría |
| **Microservicios + MongoDB** | Un DB por servicio | Independencia, escalabilidad |
| **Multi-tenant** | Database per tenant / Collection per tenant / Shared | SaaS |

### 16.2 Anti-patrones comunes

| Anti-patrón | Problema | Solución |
|-------------|----------|----------|
| **Monolito documental gigante** | Documento > 16MB, lentitud | Normalizar, referencias, bucket pattern |
| **Sin índices / índices malos** | COLLSCAN, lentitud | Analizar queries, ESR rule, `explain()` |
| **Shard key malo** | Chunk imbalance, hotspots | Cardinalidad alta, distribución uniforme |
| **Transacciones innecesarias** | Latencia, contención | Diseñar para atomicidad natural (embedding) |
| **Read Concern/Write Concern inadecuados** | Pérdida datos / latencia | `majority` para datos críticos |
| **Sin TTL en datos temporales** | Crecimiento indefinido | TTL indexes |
| **Sin validación schema** | Data quality issues | `$jsonSchema` validation |

### 16.3 Migraciones

```javascript
// Migración incremental (script)
db.usuarios.find({ nombreCompleto: { $exists: true } }).forEach(doc => {
  const partes = doc.nombreCompleto.split(" ");
  db.usuarios.updateOne(
    { _id: doc._id },
    { $set: { nombre: partes[0], apellido: partes.slice(1).join(" ") }, $unset: { nombreCompleto: "" } }
  )
})

// Migración con script versionado (tool: mongock, migrate-mongo)
// migrations/20240115_split_name.js
module.exports = {
  async up(db) {
    await db.collection("usuarios").updateMany(
      { nombreCompleto: { $exists: true } },
      [{ $set: { 
        nombre: { $arrayElemAt: [{ $split: ["$nombreCompleto", " "] }, 0] },
        apellido: { $substr: ["$nombreCompleto", { $add: [{ $indexOfCP: ["$nombreCompleto", " "] }, 1] }, -1] }
      }}, { $unset: "nombreCompleto" }]
      ])
  },
  async down(db) {
    // rollback logic
  }
}
```

---

## 17. Ejemplos prácticos explicados paso a paso

### 17.1 Ejemplo 1: E-commerce - Catálogo de productos con búsqueda

```javascript
// Schema diseño
{
  _id: ObjectId,
  sku: "PROD-001",
  nombre: "Laptop Gaming XYZ",
  descripcion: "Potente laptop...",
  categoria: "electronica/laptops",
  precio: 1299.99,
  moneda: "EUR",
  stock: 15,
  atributos: {
    marca: "TechBrand",
    procesador: "Intel i7",
    ram: "32GB",
    almacenamiento: "1TB SSD"
  },
  tags: ["gaming", "portatil", "alto-rendimiento"],
  imagenes: ["url1.jpg", "url2.jpg"],
  calificacion: 4.5,
  reviews_count: 128,
  creado: ISODate("2024-01-15"),
  actualizado: ISODate("2024-11-10")
}

// Índices
db.productos.createIndex({ sku: 1 }, { unique: true })
db.productos.createIndex({ categoria: 1, precio: 1 })
db.productos.createIndex({ "atributos.marca": 1 })
db.productos.createIndex({ tags: 1 })
db.productos.createIndex({ nombre: "text", descripcion: "text" }, { weights: { nombre: 10, descripcion: 1 } })

// Búsqueda híbrida (texto + filtros)
db.productos.aggregate([
  { $match: { 
    $text: { $search: "laptop gaming" },
    precio: { $lte: 2000 },
    stock: { $gt: 0 }
  }},
  { $sort: { score: { $meta: "textScore" }, precio: 1 } },
  { $limit: 20 },
  { $project: { nombre: 1, precio: 1, imagenes: { $slice: ["$imagenes", 1] }, score: { $meta: "textScore" } } }
])
```

### 17.2 Ejemplo 2: IoT - Series temporales con Bucket Pattern

```javascript
// Schema: Un documento por dispositivo por hora
{
  _id: ObjectId,
  sensor_id: "TEMP-SENSOR-001",
  tipo: "temperatura",
  ubicacion: { lat: 40.4168, lng: -3.7038 },
  hora_inicio: ISODate("2024-11-15T10:00:00Z"),
  mediciones: [
    { t: 0, v: 22.5 },   // t = offset en segundos desde hora_inicio
    { t: 60, v: 22.7 },
    { t: 120, v: 22.6 },
    // ... 3600 mediciones (1 por segundo)
  ],
  stats: { min: 21.0, max: 25.5, avg: 22.8, count: 3600 }
}

// Índices
db.mediciones.createIndex({ sensor_id: 1, hora_inicio: 1 })
db.mediciones.createIndex({ "ubicacion": "2dsphere" })

// Query: Temperatura promedio por hora en rango
db.mediciones.aggregate([
  { $match: { 
    sensor_id: "TEMP-SENSOR-001",
    hora_inicio: { $gte: ISODate("2024-11-15"), $lt: ISODate("2024-11-16") }
  }},
  { $project: { 
    hora: { $dateToString: { format: "%H:00", date: "$hora_inicio" } },
    avg_temp: "$stats.avg",
    min_temp: "$stats.min",
    max_temp: "$stats.max"
  }}
)

// Insertar medición (upsert bucket)
db.mediciones.updateOne(
  { sensor_id: "TEMP-SENSOR-001", hora_inicio: ISODate("2024-11-15T10:00:00Z") },
  { 
    $push: { mediciones: { t: 3660, v: 22.8 } },
    $inc: { "stats.count": 1 },
    $min: { "stats.min": 22.8 },
    $max: { "stats.max": 22.8 },
    $set: { "stats.avg": { $avg: ["$stats.avg", 22.8] } }  // Approximación
  },
  { upsert: true }
)
```

### 17.3 Ejemplo 3: Analytics - Pipeline de eventos con Change Streams

```javascript
// Procesar eventos en tiempo real
const stream = db.eventos.watch([
  { $match: { "fullDocument.tipo": { $in: ["compra", "registro", "login"] } } }
], { fullDocument: "updateLookup" });

for await (const change of stream) {
  const evento = change.fullDocument;
  
  // Enriquecer
  const usuario = await db.usuarios.findOne({ _id: evento.usuario_id });
  const enriquecido = { ...evento, usuario_nombre: usuario?.nombre };
  
  // Enviar a warehouse (Kafka, otra DB, etc.)
  await kafkaProducer.send({ topic: "eventos-enriquecidos", messages: [{ value: JSON.stringify(enriquecido) }] });
  
  // Actualizar métricas en tiempo real (materialized view)
  if (evento.tipo === "compra") {
    await db.metricas_rt.updateOne(
      { fecha: new Date().toISOString().split("T")[0] },
      { $inc: { compras: 1, revenue: evento.monto }, $addToSet: { usuarios_activos: evento.usuario_id } },
      { upsert: true }
    );
  }
}

// Recuperación tras reinicio (resume token)
const resumeToken = await getLastResumeToken();
const stream = db.eventos.watch([], { resumeAfter: resumeToken });
```

---

## 18. Mini proyectos

### 18.1 Proyecto 1: CMS Headless con MongoDB + GraphQL

**Especificación:**
- Content types dinámicos (schema flexible)
- Versionado de contenido (draft/published)
- Relaciones entre contenidos (references)
- Assets (imágenes, archivos) con GridFS
- Preview API (draft) + Delivery API (published)
- Roles/permisos granulares
- Webhooks para deploy estático

**Stack:** Node.js/TypeScript, Apollo Server, MongoDB, GridFS, Redis (cache)

---

### 18.2 Proyecto 2: Plataforma de analítica en tiempo real (Timeseries + Aggregation)

**Especificación:**
- Ingesta de eventos (Kafka → MongoDB)
- Bucket pattern para métricas por minuto/hora
- Dashboards en tiempo real (Change Streams + WebSockets)
- Alertas basadas en umbrales (Atlas Triggers / Custom)
- Retención configurable (TTL + Archival a S3)
- Multi-tenant con aislamiento de datos

**Stack:** Go/Rust, MongoDB Time Series Collections, Kafka, Redis, Grafana

---

### 18.3 Proyecto 3: Marketplace multi-vendedor (Sharding + Transactions)

**Especificación:**
- Catálogo productos (sharded por categoria_id + hashed product_id)
- Carrito y órdenes (transacciones multi-documento)
- Inventario distribuido (optimistic locking con version)
- Búsqueda híbrida (Atlas Search + Vector Search para recomendaciones)
- Pagos (outbox pattern + Change Streams)
- Notificaciones (email, push, in-app)

**Stack:** Kubernetes, MongoDB Sharded Cluster, Atlas Search, Kafka, gRPC

---

## 19. Referencias oficiales y recursos

### 19.1 Documentación oficial

| Recurso | URL | Descripción |
|---------|-----|-------------|
| **MongoDB Manual** | https://www.mongodb.com/docs/manual/ | Documentación completa |
| **MongoDB 7.0 Release Notes** | https://www.mongodb.com/docs/manual/release-notes/7.0/ | Novedades 7.0 |
| **MongoDB 8.0 Release Notes** | https://www.mongodb.com/docs/manual/release-notes/8.0/ | Novedades 8.0 |
| **MongoDB University** | https://university.mongodb.com/ | Cursos gratuitos (M001, M103, M201, M310) |
| **MongoDB Developer Hub** | https://www.mongodb.com/developer/ | Tutoriales, artículos, quickstarts |
| **MongoDB Ops Manager / Cloud Manager Docs** | https://www.mongodb.com/docs/ops-manager/ | Gestión de clusters |
| **Atlas Documentation** | https://www.mongodb.com/docs/atlas/ | Cloud managed service |

### 19.2 Libros recomendados

| Libro | Autor | Enfoque |
|-------|-------|---------|
| **MongoDB: The Definitive Guide** (3rd ed) | Kristina Chodorow, Shannon Bradshaw | Referencia completa |
| **MongoDB Applied Design Patterns** | Rick Copeland | Patrones de modelado |
| **MongoDB in Action** (2nd ed) | Kyle Banker, et al. | Práctico, casos reales |
| **MongoDB Aggregation Framework** | Paul Done | Profundización en aggregation |
| **MongoDB Performance Tuning** | Subodh Kumar | Optimización, profiling |

### 19.3 Recursos de aprendizaje

| Recurso | URL | Tipo |
|---------|-----|------|
| **MongoDB University** | https://university.mongodb.com/ | Cursos gratis con certificación |
| **MongoDB Developer Quickstarts** | https://www.mongodb.com/developer/quickstart/ | Inicios rápidos por lenguaje |
| **MongoDB Blog** | https://www.mongodb.com/blog/ | Artículos técnicos |
| **MongoDB World / .local** | https://www.mongodb.com/events/world | Conferencia anual |
| **Percona Blog** | https://www.percona.com/blog/ | Performance, ops, MySQL/MongoDB |

### 19.4 Herramientas ecosistema

| Categoría | Herramientas |
|-----------|-------------|
| **GUI Clients** | MongoDB Compass (oficial), Studio 3T, NoSQLBooster, Robo 3T |
| **CLI** | mongosh (oficial), mongo (legacy), mongodump/restore, mongoimport/export |
| **Migration** | mongock, migrate-mongo, liquibase-mongodb |
| **Testing** | mongod (embedded), testcontainers-mongodb, mockmongo |
| **Monitoring** | MongoDB Atlas Monitoring, Prometheus Exporter, Datadog, New Relic, PMM |
| **Backup** | mongodump/restore, Percona Backup for MongoDB, Atlas Continuous Backup |
| **Schema Design** | MongoDB Schema Designer, Hackolade, Moon Modeler |

---

## Apéndice A: Referencia rápida MongoDB 7.0/8.0

### Comandos de shell (mongosh)

```javascript
// DB/Collection
use miDB
db = db.getSiblingDB("miDB")
show dbs
show collections
db.dropDatabase()
db.coleccion.drop()

// CRUD
db.c.insertOne(doc)
db.c.insertMany([doc1, doc2])
db.c.findOne(filter, projection)
db.c.find(filter, projection).sort({a:1}).skip(10).limit(20)
db.c.updateOne(filter, update, {upsert:true})
db.c.updateMany(filter, update)
db.c.replaceOne(filter, replacement)
db.c.deleteOne(filter)
db.c.deleteMany(filter)

// Índices
db.c.createIndex({a:1,b:-1}, {unique:true, name:"idx_ab"})
db.c.getIndexes()
db.c.dropIndex("a_1")
db.c.dropIndexes()

// Aggregation
db.c.aggregate([{$match:{}},{$group:{_id:"$a",c:{$sum:1}}}])

// Transacciones
const s = client.startSession()
await s.withTransaction(async () => { ... })

// Replica Set
rs.initiate(cfg)
rs.status()
rs.add("host:port")
rs.stepDown()

// Sharding
sh.enableSharding("db")
sh.shardCollection("db.c", {key:"hashed"})
sh.status()
sh.addShard("rs1/host:port")

// Admin
db.createUser({user:"u",pwd:"p",roles:[{role:"readWrite",db:"db"}]})
db.auth("u","p")
db.runCommand({connectionStatus:1})
```

### Operadores de query

```javascript
// Comparación
$eq, $ne, $gt, $gte, $lt, $lte, $in, $nin

// Lógicos
$and, $or, $not, $nor

// Elementos
$exists, $type

// Evaluación
$regex, $text, $where, $expr, $jsonSchema

// Arrays
$all, $elemMatch, $size

// Geospaciales
$geoWithin, $geoIntersects, $near, $nearSphere, $geometry

// Arreglos (update)
$push, $pull, $addToSet, $pop, $push.$each, $push.$slice, $push.$sort
```

### Update operators

```javascript
$set, $unset, $inc, $mul, $rename, $min, $max, $currentDate
$setOnInsert, $set, $unset
$push, $pull, $addToSet, $pop, $pullAll
$bit (bitwise)
```

### Agregación (etapas clave)

```javascript
$match, $project, $addFields, $set, $unset
$group, $sort, $limit, $skip
$unwind, $lookup, $graphLookup
$facet, $bucket, $bucketAuto
$sortByCount, $count, $sample
$unionWith, $out, $merge
$setWindowFields (window functions)
```

---

## Apéndice B: Checklist de revisión de arquitectura MongoDB

- [ ] Modelo de datos alineado con patrones de consulta (no normalizado ciegamente)
- [ ] Embedding vs Referencing decidido por cardinalidad y acceso
- [ ] Índices siguiendo ESR rule (Equality, Sort, Range)
- [ ] Índices TTL para datos temporales
- [ ] Índices parciales/esparcidos para subconjuntos
- [ ] Shard key con alta cardinalidad y distribución uniforme
- [ ] Zonas configuradas para afinidad geográfica
- [ ] Replica Set con 3+ nodos, prioridades configuradas
- [ ] Read/Write Concerns apropiados (majority para datos críticos)
- [ ] Read Preference configurado por caso de uso
- [ ] Validación schema (`$jsonSchema`) en colecciones críticas
- [ ] TTL indexes para limpieza automática
- [ ] Change Streams para reacciones en tiempo real
- [ ] Atlas Search / Vector Search para búsqueda avanzada
- [ ] Backup strategy (continua + PITR)
- [ ] Monitoring: replication lag, connections, cache, disk, oplog window
- [ ] Alertas: replication lag > 300s, connections > 80%, disk < 10%
- [ ] Security: auth enabled, TLS, RBAC least privilege, encryption at rest
- [ ] Auditing habilitado para operaciones sensibles
- [ ] CSFLE para campos sensibles (PII, tarjetas, etc.)
- [ ] FeatureCompatibilityVersion actualizada
- [ ] Plan de upgrade major version documentado
- [ ] Disaster recovery probado (restore + PITR)

---

*Fin de la Guía Completa de MongoDB*  
**Versión:** 1.0 (noviembre 2026)  
**Versión objetivo:** MongoDB 7.0 LTS / 8.0  
**Licencia:** Material educativo independiente. Consultar licencias de MongoDB Inc. y herramientas referenciadas.