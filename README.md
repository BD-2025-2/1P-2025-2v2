# Examen de Primer Parcial - Base de Datos - Tercer Nivel B

# Sistema de Venta y Alquiler de Videojuegos - v2

## 📋 Descripción del Proyecto

Sistema de gestión de base de datos para una tienda de videojuegos que maneja tanto ventas como alquileres. Este sistema permite administrar clientes, inventario de videojuegos, plataformas, categorías y transacciones.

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

## 🎮 Módulos Principales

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
