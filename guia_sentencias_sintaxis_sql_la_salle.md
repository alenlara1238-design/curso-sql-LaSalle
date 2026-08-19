# Guía de Sentencias y Sintaxis SQL

## SQL desde Cero: Construcción Progresiva de una Base de Datos con PostgreSQL

Esta guía reúne las principales sentencias y estructuras SQL trabajadas en el curso taller.

**Motor:** PostgreSQL  
**Proyecto:** Sistema para Tienda Tecnológica

---

# MÓDULO 1 — Introducción a las Bases de Datos

En este módulo se introducen los conceptos de:

- Base de datos
- Tabla
- Registro
- Campo
- Base de datos relacional
- PostgreSQL
- SQL

No se trabaja todavía una sentencia SQL específica como eje principal. El objetivo es comprender la estructura que posteriormente se construirá mediante SQL.

---

# MÓDULO 2 — Creación del Modelo de Datos

## 2.1 CREATE TABLE

Permite crear una nueva tabla en la base de datos.

### Sintaxis básica

```sql
CREATE TABLE nombre_tabla (
    columna1 tipo_dato,
    columna2 tipo_dato,
    columna3 tipo_dato
);
```

### Ejemplo

```sql
CREATE TABLE productos (
    id INTEGER,
    nombre VARCHAR(100),
    precio NUMERIC
);
```

## 2.2 Tipos de datos

### INTEGER

Para números enteros.

```sql
id INTEGER
```

### VARCHAR

Para cadenas de texto.

```sql
nombre VARCHAR(100)
```

### NUMERIC

Para valores numéricos, especialmente cantidades que requieren precisión.

```sql
precio NUMERIC
```

También puede especificarse precisión y escala:

```sql
precio NUMERIC(10,2)
```

### BOOLEAN

Para valores verdadero/falso.

```sql
activo BOOLEAN
```

Ejemplo:

```sql
activo BOOLEAN DEFAULT TRUE
```

### DATE

Para almacenar fechas.

```sql
fecha DATE
```

Ejemplo:

```sql
fecha_venta DATE
```

## 2.3 PRIMARY KEY

Define la clave primaria de una tabla.

Una clave primaria identifica de manera única cada registro.

### Sintaxis

```sql
CREATE TABLE nombre_tabla (
    id INTEGER PRIMARY KEY,
    ...
);
```

### Ejemplo

```sql
CREATE TABLE categorias (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100)
);
```

También puede declararse al final:

```sql
CREATE TABLE categorias (
    id INTEGER,
    nombre VARCHAR(100),
    PRIMARY KEY (id)
);
```

## 2.4 NOT NULL

Indica que una columna no puede quedar sin valor.

### Sintaxis

```sql
columna tipo_dato NOT NULL
```

### Ejemplo

```sql
CREATE TABLE clientes (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    correo VARCHAR(150) NOT NULL
);
```

## 2.5 SERIAL

Permite generar automáticamente valores numéricos consecutivos.

### Sintaxis

```sql
id SERIAL PRIMARY KEY
```

### Ejemplo

```sql
CREATE TABLE productos (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio NUMERIC(10,2) NOT NULL
);
```

## 2.6 IDENTITY

Es la alternativa moderna para generar valores automáticamente en PostgreSQL.

### Sintaxis

```sql
id INTEGER GENERATED ALWAYS AS IDENTITY
```

Combinado con clave primaria:

```sql
id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

### Ejemplo

```sql
CREATE TABLE clientes (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    correo VARCHAR(150)
);
```

## 2.7 Crear las tablas del proyecto

### Categorías

```sql
CREATE TABLE categorias (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);
```

### Productos

```sql
CREATE TABLE productos (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    precio NUMERIC(10,2) NOT NULL,
    id_categoria INTEGER
);
```

### Clientes

```sql
CREATE TABLE clientes (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    correo VARCHAR(150)
);
```

### Ventas

```sql
CREATE TABLE ventas (
    id SERIAL PRIMARY KEY,
    id_cliente INTEGER,
    id_producto INTEGER,
    cantidad INTEGER,
    fecha DATE
);
```

---

# MÓDULO 3 — Insertando Información

## 3.1 INSERT INTO

Permite insertar información en una tabla.

### Sintaxis

```sql
INSERT INTO nombre_tabla
    (columna1, columna2, columna3)
VALUES
    (valor1, valor2, valor3);
```

### Ejemplo

```sql
INSERT INTO categorias (nombre)
VALUES ('Computadores');
```

## 3.2 Insertar un registro

```sql
INSERT INTO clientes (nombre, correo)
VALUES ('Alfonso Lara', 'alfonso@example.com');
```

## 3.3 Insertar varios registros

PostgreSQL permite insertar varios registros mediante una sola sentencia.

### Sintaxis

```sql
INSERT INTO nombre_tabla
    (columna1, columna2)
VALUES
    (valor1, valor2),
    (valor3, valor4),
    (valor5, valor6);
```

### Ejemplo

```sql
INSERT INTO categorias (nombre)
VALUES
    ('Computadores'),
    ('Celulares'),
    ('Accesorios'),
    ('Monitores');
```

## 3.4 Insertar productos

```sql
INSERT INTO productos
    (nombre, precio, id_categoria)
VALUES
    ('Laptop Lenovo', 2500000, 1),
    ('Mouse Logitech', 85000, 3),
    ('Monitor Samsung', 950000, 4);
```

## 3.5 Insertar clientes

```sql
INSERT INTO clientes
    (nombre, correo)
VALUES
    ('Carlos Pérez', 'carlos@email.com'),
    ('Ana Gómez', 'ana@email.com'),
    ('Laura Rodríguez', 'laura@email.com');
```

## 3.6 Insertar ventas

```sql
INSERT INTO ventas
    (id_cliente, id_producto, cantidad, fecha)
VALUES
    (1, 2, 3, '2026-08-01'),
    (2, 1, 1, '2026-08-02'),
    (3, 3, 2, '2026-08-03');
```

---

# MÓDULO 4 — Consultando Información

## 4.1 SELECT

Permite consultar información.

### Sintaxis

```sql
SELECT columna1, columna2
FROM nombre_tabla;
```

### Ejemplo

```sql
SELECT nombre, precio
FROM productos;
```

## 4.2 SELECT *

Permite consultar todas las columnas.

```sql
SELECT *
FROM productos;
```

## 4.3 Proyección de columnas

Consiste en seleccionar únicamente las columnas que necesitamos.

```sql
SELECT nombre, precio
FROM productos;
```

En lugar de:

```sql
SELECT *
FROM productos;
```

## 4.4 Alias

Permite asignar un nombre alternativo a una columna en el resultado.

### Sintaxis

```sql
SELECT columna AS alias
FROM tabla;
```

### Ejemplo

```sql
SELECT
    nombre AS producto,
    precio AS valor
FROM productos;
```

También puede utilizarse sin `AS`:

```sql
SELECT
    nombre producto,
    precio valor
FROM productos;
```

## 4.5 DISTINCT

Elimina valores repetidos del resultado.

### Sintaxis

```sql
SELECT DISTINCT columna
FROM tabla;
```

### Ejemplo

```sql
SELECT DISTINCT id_categoria
FROM productos;
```

## 4.6 ORDER BY

Permite ordenar los resultados.

### Ascendente

```sql
SELECT *
FROM productos
ORDER BY precio ASC;
```

### Descendente

```sql
SELECT *
FROM productos
ORDER BY precio DESC;
```

`ASC` significa ascendente.

`DESC` significa descendente.

Si no se especifica, normalmente se utiliza orden ascendente.

```sql
SELECT *
FROM productos
ORDER BY precio;
```

## 4.7 Ordenar por varias columnas

```sql
SELECT *
FROM productos
ORDER BY id_categoria ASC, precio DESC;
```

## 4.8 LIMIT

Permite limitar la cantidad de registros retornados.

### Sintaxis

```sql
SELECT *
FROM tabla
LIMIT cantidad;
```

### Ejemplo

```sql
SELECT *
FROM productos
LIMIT 5;
```

## 4.9 WHERE

Permite filtrar registros.

### Sintaxis

```sql
SELECT columnas
FROM tabla
WHERE condición;
```

### Ejemplo

```sql
SELECT *
FROM productos
WHERE precio > 1000000;
```

## 4.10 Operadores de comparación

```text
=       Igual
<>      Diferente
!=      Diferente
>       Mayor que
<       Menor que
>=      Mayor o igual que
<=      Menor o igual que
```

### Ejemplos

```sql
SELECT *
FROM productos
WHERE precio = 950000;
```

```sql
SELECT *
FROM productos
WHERE precio > 500000;
```

```sql
SELECT *
FROM productos
WHERE precio <= 1000000;
```

```sql
SELECT *
FROM productos
WHERE nombre <> 'Mouse Logitech';
```

## 4.11 AND

Permite exigir que varias condiciones sean verdaderas.

### Sintaxis

```sql
WHERE condicion1
AND condicion2
```

### Ejemplo

```sql
SELECT *
FROM productos
WHERE precio > 500000
AND id_categoria = 1;
```

## 4.12 OR

Permite que se cumpla al menos una de las condiciones.

### Sintaxis

```sql
WHERE condicion1
OR condicion2
```

### Ejemplo

```sql
SELECT *
FROM productos
WHERE id_categoria = 1
OR id_categoria = 2;
```

## 4.13 Combinar AND y OR

Cuando se combinan condiciones es recomendable utilizar paréntesis para hacer explícita la lógica.

```sql
SELECT *
FROM productos
WHERE
    (id_categoria = 1 OR id_categoria = 2)
    AND precio > 500000;
```

## 4.14 BETWEEN

Permite buscar valores dentro de un rango.

### Sintaxis

```sql
WHERE columna BETWEEN valor_inicial AND valor_final
```

### Ejemplo

```sql
SELECT *
FROM productos
WHERE precio BETWEEN 500000 AND 2000000;
```

## 4.15 IN

Permite comprobar si un valor pertenece a una lista.

### Sintaxis

```sql
WHERE columna IN (valor1, valor2, valor3)
```

### Ejemplo

```sql
SELECT *
FROM productos
WHERE id_categoria IN (1, 2, 4);
```

En lugar de escribir:

```sql
WHERE id_categoria = 1
   OR id_categoria = 2
   OR id_categoria = 4;
```

## 4.16 LIKE

Permite realizar búsquedas utilizando patrones de texto.

### Sintaxis

```sql
WHERE columna LIKE 'patrón'
```

### Comodín `%`

Representa cero o más caracteres.

```sql
SELECT *
FROM productos
WHERE nombre LIKE 'Mouse%';
```

Busca valores que comienzan con `Mouse`.

También:

```sql
SELECT *
FROM productos
WHERE nombre LIKE '%Mouse%';
```

Busca valores que contienen `Mouse`.

## 4.17 IS NULL

Permite encontrar valores que no tienen información.

### Sintaxis

```sql
WHERE columna IS NULL
```

### Ejemplo

```sql
SELECT *
FROM clientes
WHERE correo IS NULL;
```

## 4.18 IS NOT NULL

Permite encontrar registros que sí tienen un valor.

```sql
SELECT *
FROM clientes
WHERE correo IS NOT NULL;
```

## 4.19 Combinar consultas

Una consulta puede combinar varias cláusulas.

### Ejemplo

```sql
SELECT
    nombre AS producto,
    precio
FROM productos
WHERE precio BETWEEN 500000 AND 3000000
ORDER BY precio DESC
LIMIT 5;
```

Orden conceptual:

```text
SELECT
FROM
WHERE
ORDER BY
LIMIT
```

---

# MÓDULO 5 — Funciones Básicas de Agregación

Las funciones de agregación procesan un conjunto de registros para producir un único resultado.

Las funciones trabajadas son:

```text
COUNT
SUM
AVG
MIN
MAX
ROUND
COALESCE
```

## 5.1 COUNT

Cuenta registros.

### Sintaxis

```sql
SELECT COUNT(*)
FROM tabla;
```

### Ejemplo

```sql
SELECT COUNT(*)
FROM productos;
```

También puede contar valores de una columna:

```sql
SELECT COUNT(correo)
FROM clientes;
```

## 5.2 Alias con COUNT

```sql
SELECT COUNT(*) AS total_productos
FROM productos;
```

## 5.3 SUM

Calcula la suma de valores.

### Sintaxis

```sql
SELECT SUM(columna)
FROM tabla;
```

### Ejemplo

```sql
SELECT SUM(precio)
FROM productos;
```

Con alias:

```sql
SELECT SUM(precio) AS valor_total
FROM productos;
```

## 5.4 AVG

Calcula el promedio.

### Sintaxis

```sql
SELECT AVG(columna)
FROM tabla;
```

### Ejemplo

```sql
SELECT AVG(precio) AS precio_promedio
FROM productos;
```

## 5.5 MIN

Obtiene el valor mínimo.

```sql
SELECT MIN(precio) AS precio_minimo
FROM productos;
```

## 5.6 MAX

Obtiene el valor máximo.

```sql
SELECT MAX(precio) AS precio_maximo
FROM productos;
```

## 5.7 Utilizar varias funciones de agregación

```sql
SELECT
    COUNT(*) AS total_productos,
    SUM(precio) AS suma_precios,
    AVG(precio) AS precio_promedio,
    MIN(precio) AS precio_minimo,
    MAX(precio) AS precio_maximo
FROM productos;
```

## 5.8 ROUND

Permite redondear valores numéricos.

### Sintaxis

```sql
ROUND(valor, cantidad_decimales)
```

### Ejemplo

```sql
SELECT ROUND(AVG(precio), 2) AS precio_promedio
FROM productos;
```

## 5.9 COALESCE

Permite reemplazar un valor `NULL` por otro valor.

### Sintaxis

```sql
COALESCE(valor, valor_alternativo)
```

### Ejemplo

```sql
SELECT
    nombre,
    COALESCE(correo, 'Sin correo') AS correo
FROM clientes;
```

Si `correo` es `NULL`, se mostrará:

```text
Sin correo
```

---

# MÓDULO 6 — Relaciones entre Tablas

Este módulo introduce:

- FOREIGN KEY
- Integridad referencial
- INNER JOIN
- LEFT JOIN

## 6.1 FOREIGN KEY

Una clave foránea permite relacionar una tabla con otra.

### Sintaxis dentro de CREATE TABLE

```sql
FOREIGN KEY (columna)
REFERENCES tabla_referenciada(columna)
```

## Ejemplo

Una categoría puede tener muchos productos.

```sql
CREATE TABLE categorias (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);
```

La tabla `productos` puede tener:

```sql
CREATE TABLE productos (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    precio NUMERIC(10,2),
    id_categoria INTEGER,

    FOREIGN KEY (id_categoria)
        REFERENCES categorias(id)
);
```

La relación conceptual es:

```text
categorias
    |
    | 1
    |
    | N
    ↓
productos
```

## 6.2 FOREIGN KEY en una tabla de ventas

```sql
CREATE TABLE ventas (
    id SERIAL PRIMARY KEY,

    id_cliente INTEGER,
    id_producto INTEGER,

    cantidad INTEGER,
    fecha DATE,

    FOREIGN KEY (id_cliente)
        REFERENCES clientes(id),

    FOREIGN KEY (id_producto)
        REFERENCES productos(id)
);
```

Esto establece que:

```text
ventas.id_cliente
        ↓
clientes.id

ventas.id_producto
        ↓
productos.id
```

## 6.3 INNER JOIN

Permite combinar registros que tienen correspondencia en ambas tablas.

### Sintaxis

```sql
SELECT columnas
FROM tabla1
INNER JOIN tabla2
    ON tabla1.columna = tabla2.columna;
```

### Ejemplo

```sql
SELECT
    productos.nombre,
    categorias.nombre
FROM productos
INNER JOIN categorias
    ON productos.id_categoria = categorias.id;
```

## 6.4 Alias en JOIN

Los alias permiten hacer consultas más fáciles de leer.

```sql
SELECT
    p.nombre AS producto,
    c.nombre AS categoria
FROM productos AS p
INNER JOIN categorias AS c
    ON p.id_categoria = c.id;
```

## 6.5 JOIN entre ventas, clientes y productos

```sql
SELECT
    v.id,
    c.nombre AS cliente,
    p.nombre AS producto,
    v.cantidad,
    v.fecha
FROM ventas AS v
INNER JOIN clientes AS c
    ON v.id_cliente = c.id
INNER JOIN productos AS p
    ON v.id_producto = p.id;
```

## 6.6 JOIN de varias tablas

```sql
SELECT
    v.id,
    c.nombre AS cliente,
    p.nombre AS producto,
    cat.nombre AS categoria,
    v.cantidad,
    v.fecha
FROM ventas AS v
INNER JOIN clientes AS c
    ON v.id_cliente = c.id
INNER JOIN productos AS p
    ON v.id_producto = p.id
INNER JOIN categorias AS cat
    ON p.id_categoria = cat.id;
```

## 6.7 LEFT JOIN

Permite obtener todos los registros de la tabla ubicada a la izquierda, incluso cuando no existe una coincidencia en la tabla derecha.

### Sintaxis

```sql
SELECT columnas
FROM tabla1
LEFT JOIN tabla2
    ON tabla1.columna = tabla2.columna;
```

### Ejemplo

```sql
SELECT
    c.nombre AS categoria,
    p.nombre AS producto
FROM categorias AS c
LEFT JOIN productos AS p
    ON c.id = p.id_categoria;
```

Esto permite conservar las categorías aunque no tengan productos asociados.

## 6.8 LEFT JOIN para encontrar productos sin ventas

```sql
SELECT
    p.id,
    p.nombre
FROM productos AS p
LEFT JOIN ventas AS v
    ON p.id = v.id_producto
WHERE v.id IS NULL;
```

La lógica es:

```text
Todos los productos
        ↓
LEFT JOIN ventas
        ↓
Conservar productos sin coincidencia
        ↓
WHERE venta.id IS NULL
        ↓
Productos sin ventas
```

---

# MÓDULO 7 — Reto Final de Análisis

El reto final combina los conceptos anteriores para responder preguntas de negocio.

## 7.1 Total de productos

```sql
SELECT COUNT(*) AS total_productos
FROM productos;
```

## 7.2 Precio promedio de productos

```sql
SELECT
    ROUND(AVG(precio), 2) AS precio_promedio
FROM productos;
```

## 7.3 Precio máximo

```sql
SELECT
    MAX(precio) AS precio_maximo
FROM productos;
```

## 7.4 Precio mínimo

```sql
SELECT
    MIN(precio) AS precio_minimo
FROM productos;
```

## 7.5 Total de unidades vendidas

```sql
SELECT
    SUM(cantidad) AS unidades_vendidas
FROM ventas;
```

## 7.6 Productos más vendidos

Se puede utilizar `SUM()` junto con `JOIN` y `GROUP BY`.

```sql
SELECT
    p.nombre AS producto,
    SUM(v.cantidad) AS unidades_vendidas
FROM productos AS p
INNER JOIN ventas AS v
    ON p.id = v.id_producto
GROUP BY p.id, p.nombre
ORDER BY unidades_vendidas DESC;
```

## 7.7 TOP 5 productos más vendidos

```sql
SELECT
    p.nombre AS producto,
    SUM(v.cantidad) AS unidades_vendidas
FROM productos AS p
INNER JOIN ventas AS v
    ON p.id = v.id_producto
GROUP BY p.id, p.nombre
ORDER BY unidades_vendidas DESC
LIMIT 5;
```

## 7.8 Productos sin ventas

```sql
SELECT
    p.id,
    p.nombre
FROM productos AS p
LEFT JOIN ventas AS v
    ON p.id = v.id_producto
WHERE v.id IS NULL;
```

## 7.9 Clientes que han realizado compras

```sql
SELECT
    c.nombre AS cliente,
    COUNT(v.id) AS cantidad_ventas
FROM clientes AS c
INNER JOIN ventas AS v
    ON c.id = v.id_cliente
GROUP BY c.id, c.nombre
ORDER BY cantidad_ventas DESC;
```

## 7.10 Clientes con mayores ingresos

Si el precio del producto representa el valor unitario:

```sql
SELECT
    c.nombre AS cliente,
    SUM(p.precio * v.cantidad) AS ingresos
FROM clientes AS c
INNER JOIN ventas AS v
    ON c.id = v.id_cliente
INNER JOIN productos AS p
    ON v.id_producto = p.id
GROUP BY c.id, c.nombre
ORDER BY ingresos DESC;
```

## 7.11 Ranking de ingresos por cliente

```sql
SELECT
    c.nombre AS cliente,
    SUM(p.precio * v.cantidad) AS ingresos
FROM clientes AS c
INNER JOIN ventas AS v
    ON c.id = v.id_cliente
INNER JOIN productos AS p
    ON v.id_producto = p.id
GROUP BY c.id, c.nombre
ORDER BY ingresos DESC;
```

## 7.12 Categoría líder

```sql
SELECT
    cat.nombre AS categoria,
    SUM(v.cantidad) AS unidades_vendidas
FROM categorias AS cat
INNER JOIN productos AS p
    ON cat.id = p.id_categoria
INNER JOIN ventas AS v
    ON p.id = v.id_producto
GROUP BY cat.id, cat.nombre
ORDER BY unidades_vendidas DESC
LIMIT 1;
```

## 7.13 Ingresos totales de la tienda

```sql
SELECT
    SUM(p.precio * v.cantidad) AS ingresos_totales
FROM ventas AS v
INNER JOIN productos AS p
    ON v.id_producto = p.id;
```

## 7.14 Ingresos totales redondeados

```sql
SELECT
    ROUND(
        SUM(p.precio * v.cantidad),
        2
    ) AS ingresos_totales
FROM ventas AS v
INNER JOIN productos AS p
    ON v.id_producto = p.id;
```

## 7.15 Reporte completo de ventas

```sql
SELECT
    v.id AS venta,
    c.nombre AS cliente,
    p.nombre AS producto,
    cat.nombre AS categoria,
    p.precio,
    v.cantidad,
    p.precio * v.cantidad AS subtotal,
    v.fecha
FROM ventas AS v
INNER JOIN clientes AS c
    ON v.id_cliente = c.id
INNER JOIN productos AS p
    ON v.id_producto = p.id
INNER JOIN categorias AS cat
    ON p.id_categoria = cat.id
ORDER BY v.fecha DESC;
```

---

# ESTRUCTURA GENERAL DE UNA CONSULTA

Una consulta puede crecer progresivamente.

```sql
SELECT columnas
FROM tabla
[INNER JOIN otra_tabla
    ON condición]
[LEFT JOIN otra_tabla
    ON condición]
[WHERE condición]
[ORDER BY columna ASC | DESC]
[LIMIT cantidad];
```

Cuando se utilizan funciones de agregación y agrupaciones:

```sql
SELECT
    columna,
    FUNCION_AGREGACION(columna)
FROM tabla
[JOIN otra_tabla
    ON condición]
[WHERE condición]
GROUP BY columna
[ORDER BY columna ASC | DESC]
[LIMIT cantidad];
```

---

# RESUMEN DE SENTENCIAS Y CLÁUSULAS

| Sentencia / cláusula | Propósito |
|---|---|
| `CREATE TABLE` | Crear tablas |
| `PRIMARY KEY` | Identificar registros de forma única |
| `NOT NULL` | Impedir valores nulos |
| `SERIAL` | Generar identificadores automáticamente |
| `IDENTITY` | Generar identificadores automáticamente |
| `INSERT INTO` | Insertar registros |
| `SELECT` | Consultar información |
| `AS` | Crear alias |
| `DISTINCT` | Eliminar duplicados del resultado |
| `WHERE` | Filtrar registros |
| `AND` | Combinar condiciones obligatorias |
| `OR` | Combinar condiciones alternativas |
| `BETWEEN` | Filtrar por rango |
| `IN` | Comparar contra una lista |
| `LIKE` | Buscar patrones de texto |
| `IS NULL` | Buscar valores nulos |
| `IS NOT NULL` | Buscar valores no nulos |
| `ORDER BY` | Ordenar resultados |
| `LIMIT` | Limitar resultados |
| `COUNT()` | Contar registros |
| `SUM()` | Sumar valores |
| `AVG()` | Calcular promedio |
| `MIN()` | Obtener mínimo |
| `MAX()` | Obtener máximo |
| `ROUND()` | Redondear valores |
| `COALESCE()` | Reemplazar valores `NULL` |
| `FOREIGN KEY` | Definir relaciones entre tablas |
| `INNER JOIN` | Combinar registros coincidentes |
| `LEFT JOIN` | Conservar todos los registros de la tabla izquierda |

---

# MAPA DE PROGRESIÓN DEL CURSO

```text
BASE DE DATOS
      ↓
CREATE TABLE
      ↓
TIPOS DE DATOS
      ↓
PRIMARY KEY / NOT NULL
      ↓
SERIAL / IDENTITY
      ↓
INSERT INTO
      ↓
SELECT
      ↓
WHERE
      ↓
AND / OR
      ↓
BETWEEN / IN / LIKE / IS NULL
      ↓
ORDER BY
      ↓
LIMIT / DISTINCT
      ↓
COUNT / SUM / AVG / MIN / MAX
      ↓
ROUND / COALESCE
      ↓
FOREIGN KEY
      ↓
INNER JOIN
      ↓
LEFT JOIN
      ↓
CONSULTAS DE NEGOCIO
      ↓
ANÁLISIS DE VENTAS
```
