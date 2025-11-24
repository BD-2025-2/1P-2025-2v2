# Examen de Primer Parcial - Base de Datos - Tercer Nivel B

**Sistema de Venta y Alquiler de Videojuegos - v2**

## 📋 Descripción del Proyecto

Este examen consiste en aplicar ingeniería inversa a partir de una interfaz web de gestión de videojuegos, clientes, transacciones y un conjunto de dashboards gerenciales. El objetivo es que diseñes y construyas una base de datos que respalde completamente la lógica visual del sistema, aplicando modelado relacional, scripts SQL (DDL y DML) y consultas avanzadas para reportes.

---

## 🚀 Inicio Rápido

### 📥 Clonar el Proyecto

```bash
# Clonar el repositorio
git clone <URL_DEL_REPOSITORIO>

# Navegar a la carpeta del proyecto v2
cd EXAMENES/1P/v2
```

### 🌐 Abrir el Proyecto

**Opción 1: Doble clic (Recomendado)**
- Simplemente abre el archivo `index.html` con tu navegador web favorito

**Opción 2: Desde la terminal**
```bash
# En macOS
open index.html

# En Windows
start index.html

# En Linux
xdg-open index.html
```

**Opción 3: Con Live Server (VS Code)**
```bash
# Instalar Live Server extension en VS Code
# Luego hacer clic derecho en index.html > "Open with Live Server"
```

### 🎮 Navegación del Sistema

Una vez abierto el `index.html`:
1. Verás un **menú lateral (sidebar)** con todas las opciones del GameStore
2. La sección **Módulos CRUD** contiene los formularios de gestión
3. La sección **Reportes** contiene los dashboards analíticos
4. Haz clic en cualquier opción para explorar el sistema

### 📂 Estructura de Archivos

```
v2/
├── index.html          # Página principal con navegación
├── assets/
│   └── styles.css      # Estilos del sistema
├── clientes.html       # CRUD de clientes
├── videojuegos.html    # CRUD de videojuegos
├── plataformas.html    # CRUD de plataformas
├── categorias.html     # CRUD de categorías
├── transacciones.html  # CRUD de transacciones
└── reports/            # Carpeta de reportes
    ├── top-ventas.html
    ├── ingresos-plataforma.html
    ├── clientes-premium.html
    ├── stock-critico.html
    └── rentabilidad.html
```

---

## � Objetivos

- Modelar correctamente entidades y relaciones desde el sistema visual.
- Traducir la interfaz web a un diagrama ER consistente.
- Implementar el modelo relacional con `CREATE TABLE`, PK/FK y restricciones.
- Desarrollar operaciones CRUD completas con `INSERT`, `UPDATE`, `DELETE` y `SELECT`.
- Construir consultas avanzadas (con `JOIN`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`, `AVG`, `CASE`) que respalden los gráficos del dashboard.
- Documentar y estructurar adecuadamente la entrega.

---

## 🛠 Instrucciones para trabajar con el examen

### 💻 1. Herramientas necesarias

Asegúrate de contar con las siguientes herramientas:

- PostgreSQL 13+
- pgAdmin, DBeaver o consola `psql`
- (Opcional) Visual Studio Code o cualquier editor SQL

### 📝 Importante

- Todo tu desarrollo debe ejecutarse sobre **PostgreSQL**, sin dependencias externas.
- Si usas herramientas gráficas como pgAdmin o DBeaver, asegúrate de entregar solo el **script SQL** final.
- Tu script debe correr de **inicio a fin sin errores**.

---

## 🖼️ Interfaz Visual del Sistema

En esta carpeta encontrarás archivos HTML que representan el sistema sobre el cual debes desarrollar la base de datos.

### 📋 Módulos de Registro (CRUD)

- `clientes.html`
- `videojuegos.html`
- `plataformas.html`
- `categorias.html`
- `transacciones.html`

A partir de estos formularios y listados deberás identificar:

- Entidades principales (mínimo 5).
- Atributos clave (PK, candidatos a ser únicos, obligatorios, etc.).
- Relaciones entre entidades (1:N, N:M si consideras necesario).
- Posibles restricciones de integridad (dominios, estados, referencias).

### 📊 Módulos de Reportes (Dashboard)

En la carpeta `reports/` encontrarás:

- `top-ventas.html` – Top 5 videojuegos más vendidos del mes.
- `ingresos-plataforma.html` – Ingresos totales por plataforma en el último trimestre.
- `clientes-premium.html` – Ranking de clientes por gasto total y estadísticas por tipo.
- `stock-critico.html` – Videojuegos con stock bajo y análisis por categoría.
- `rentabilidad.html` – Comparativa de ingresos entre ventas y alquileres.

> A partir de estos gráficos deberás deducir las consultas SQL necesarias para generarlos, incluyendo los `JOIN`, filtros, agrupamientos y condiciones en `HAVING` que correspondan.

---

## ⚙️ Requisitos Técnicos

### 1. Modelo Relacional

- Diseñar un modelo relacional con **mínimo 5 entidades** (por ejemplo: Cliente, Videojuego, Plataforma, Categoría, Transacción).
- Incluir:
  - Atributos con tipos de datos adecuados.
  - Llaves primarias y foráneas.
  - Restricciones (`NOT NULL`, `UNIQUE`, `CHECK`, etc.).
  - Relaciones 1:N (y N:M si las justificas).

### 2. Script DDL y DML

- Crear las tablas con `CREATE TABLE`.
- Implementar restricciones y relaciones.
- Incluir **operaciones CRUD** de ejemplo:
  - `INSERT` para poblar las tablas con datos coherentes.
  - `UPDATE` y `DELETE` (o desactivación lógica) para al menos 2 entidades.
  - `SELECT` que demuestren consultas básicas sobre las tablas.

### 3. Consultas para Reportes (Dashboard)

Debes crear consultas (o vistas, si lo consideras conveniente) que representen los siguientes reportes:

| Gráfico                                   | Requerimientos técnicos sugeridos                          |
|-------------------------------------------|------------------------------------------------------------|
| Top Juegos Vendidos                       | `JOIN`, `COUNT()`, `SUM()`, `GROUP BY`, `ORDER BY`, `LIMIT` |
| Ingresos por Plataforma                   | `JOIN`, `SUM()`, `GROUP BY`, filtros por fecha (`WHERE`)   |
| Clientes Premium                          | `JOIN`, `SUM()`, `COUNT()`, `GROUP BY`, `HAVING`, `ORDER BY` |
| Stock Crítico                             | `JOIN`, `COUNT()`, `CASE`, `GROUP BY`, `WHERE`             |
| Rentabilidad Mensual                      | `JOIN`, `SUM()`, `CASE`, `GROUP BY`, funciones de fecha   |

Se evaluará especialmente el uso correcto de:

- `JOIN` múltiples.
- `GROUP BY` y `HAVING`.
- Funciones de agregación (`COUNT`, `SUM`, `AVG`).
- Expresiones condicionales con `CASE`.

---

## 📦 Entregables

1. **Script SQL único** con:
   - Creación de tablas, relaciones y restricciones.
   - Inserción de datos de prueba.
   - Consultas (o vistas) que soporten cada uno de los 5 reportes.

2. **Archivo PDF o Markdown** con:
   - Diagrama ER (digital o escaneado, pero legible).
   - Breve explicación de las entidades y relaciones.
   - Consultas utilizadas para generar cada gráfico del dashboard.

---

## 📊 Rúbrica de Evaluación

| Criterio                                         | Ponderación |
|--------------------------------------------------|-------------|
| Modelo relacional y restricciones                | 30%         |
| Coherencia entre modelo y pantallas (HTML)       | 20%         |
| Calidad y corrección de los scripts DDL/DML      | 15%         |
| Consultas avanzadas para reportes (JOIN, HAVING) | 25%         |
| Claridad de documentación (ER + explicación)     | 10%         |

---

## 📝 Reglas

- Trabajo individual.
- No se permite reutilizar proyectos de exámenes anteriores.
- Puedes consultar documentación oficial, pero **debes entender y poder explicar tu solución**.
- Se valorará la claridad, la lógica y la consistencia entre:
  - Pantallas HTML,
  - Diagrama ER,
  - Modelo relacional,
  - Consultas SQL.

---

## 🗄️ Información Adicional del Sistema

### CRUD (Create, Read, Update, Delete)

1. **Clientes**
   - Gestión de información de clientes
   - Clasificación por tipo (Regular, Premium, VIP)
   - Historial de compras y alquileres

2. **Videojuegos**
   - Catálogo completo de videojuegos
   - Información de precios (venta y alquiler)
   - Control de stock
   - Clasificación por plataforma y categoría

3. **Plataformas**
   - Gestión de consolas y sistemas
   - Información de fabricantes
   - Estado de actividad

4. **Categorías**
   - Clasificación de juegos por género
   - Restricciones de edad
   - Estadísticas por categoría

5. **Transacciones**
   - Registro de ventas y alquileres
   - Control de devoluciones
   - Métodos de pago
   - Historial completo

## 📊 Reportes Analíticos

### 1. Top Juegos Vendidos
- Gráfico de barras con los 5 videojuegos más vendidos del mes
- Análisis de tendencias de ventas

### 2. Ingresos por Plataforma
- Gráfico circular mostrando distribución de ingresos
- Comparativa entre diferentes plataformas

### 3. Clientes Premium
- Ranking de mejores clientes por gasto total
- Estadísticas por tipo de cliente
- Análisis de comportamiento de compra

### 4. Stock Crítico
- Alertas de productos con bajo inventario
- Análisis de demanda vs disponibilidad
- Recomendaciones de reabastecimiento
- Distribución de stock por categoría

### 5. Rentabilidad Mensual
- Comparativa ventas vs alquileres
- Evolución mensual de ingresos
- Métricas de negocio clave
- Análisis de rentabilidad

## 🗄️ Estructura de Base de Datos

### Entidades Principales:

- **Clientes**: Información de clientes y clasificación
- **Videojuegos**: Catálogo de productos
- **Plataformas**: Sistemas de juego
- **Categorías**: Géneros de videojuegos
- **Transacciones**: Registro de operaciones
- **Detalle_Transacciones**: Ítems por transacción

### Relaciones:

- Cliente → Transacciones (1:N)
- Videojuego → Transacciones (1:N)
- Plataforma → Videojuegos (1:N)
- Categoría → Videojuegos (1:N)
- Transacción → Detalle_Transacciones (1:N)

## 🎨 Características del Diseño

- **Interfaz moderna** con gradientes azul/púrpura
- **Diseño responsive** adaptable a diferentes pantallas
- **Formularios optimizados** para captura de datos
- **Gráficos interactivos** con Chart.js
- **Tablas con efectos hover** para mejor UX
- **Navegación intuitiva** mediante sidebar

## 💡 Casos de Uso

1. **Gestión de Inventario**
   - Control de stock en tiempo real
   - Alertas automáticas de productos agotados
   - Análisis de rotación de inventario

2. **Análisis de Ventas**
   - Identificación de productos más rentables
   - Comparativa entre ventas y alquileres
   - Tendencias de consumo

3. **Gestión de Clientes**
   - Segmentación por tipo de cliente
   - Programas de fidelización
   - Análisis de comportamiento

4. **Optimización de Compras**
   - Predicción de demanda
   - Recomendaciones de reabastecimiento
   - Control de stock crítico

## 🚀 Tecnologías Utilizadas

- **HTML5**: Estructura de páginas
- **CSS3**: Estilos modernos con gradientes y animaciones
- **JavaScript**: Interactividad básica
- **Chart.js**: Visualización de datos en gráficos
- **Google Fonts**: Tipografía Inter

## 📈 Métricas de Negocio

El sistema permite monitorear:
- Ingresos totales (ventas + alquileres)
- Ticket promedio por transacción
- Tasa de retorno de alquileres
- Rotación de inventario
- Margen de utilidad
- Crecimiento mensual

## 🎯 Objetivos del Sistema

1. Optimizar la gestión de inventario
2. Mejorar la experiencia del cliente
3. Maximizar la rentabilidad
4. Facilitar la toma de decisiones
5. Automatizar procesos operativos

---

**Desarrollado para**: Examen de Base de Datos - Universidad Laica Eloy Alfaro de Manabí
**Versión**: 2.0 (Sistema de Videojuegos)
**Fecha**: Noviembre 2024
