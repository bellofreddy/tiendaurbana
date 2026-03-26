# 📋 DOCUMENTACIÓN: SISTEMA DE PRODUCTOS REFACTORIZADO

Este documento describe la nueva estructura lógica del sistema de productos para Tienda Urbana, distinguiendo entre **Ropa Urbana** y **Ropa Deportiva** con filtrados correctos.

---

## 🏗️ ARQUITECTURA DE DATOS

### Estructura de Tabla (BD)

```sql
productos (
  id INT (PK),
  nombre VARCHAR(255),
  precio DECIMAL(10,2),
  seccion ENUM('deporte', 'urbano'),      -- Tipo de sección
  tipo_prenda ENUM('camiseta', 'hoodie', 'pantalones'),  -- Prenda
  subtipo VARCHAR(50) DEFAULT NULL,        -- Solo para DEPORTE
  genero ENUM('hombre', 'mujer', 'niño'),
  imagen VARCHAR(255),
  activo BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
)
```

### Campos Clave

| Campo | Valores | Descripción |
|-------|---------|-------------|
| **seccion** | `deporte`, `urbano` | Divide ropa deportiva de urbana |
| **tipo_prenda** | `camiseta`, `hoodie`, `pantalones` | Tipo de prenda (aplica a ambas secciones) |
| **subtipo** | `running`, `entrenamiento`, `casual` | Solo para ropa deportiva |
| **genero** | `hombre`, `mujer`, `niño` | Género del usuario |

---

## 🗂️ ESTRUCTURA DE CARPETAS (Uploads)

```
uploads/
├── hombre/
│   ├── camiseta/
│   ├── hoodie/
│   └── pantalones/
├── mujer/
│   ├── camiseta/
│   ├── hoodie/
│   └── pantalones/
└── niño/
    ├── camiseta/
    ├── hoodie/
    └── pantalones/
```

**Nota**: La ruta ya NO incluye "/deporte/" o "/urbano/" porque eso es un atributo de la BD.

---

## 🔄 FLUJO DE DATOS

### 1. Crear Producto (Admin)

**Input del Usuario (Admin):**
```json
{
  "nombre": "Camiseta Running Pro",
  "precio": 59.99,
  "genero": "hombre",
  "seccion": "deporte",
  "tipo_prenda": "camiseta",
  "subtipo": "running",
  "imagen": <File>
}
```

**Request POST:** `/api/productos`

**Procesamiento:**
1. Multer crea carpeta: `uploads/hombre/camiseta/`
2. Guarda imagen: `uploads/hombre/camiseta/1234567890.jpg`
3. Inserta en BD con todos los campos
4. Response:
```json
{
  "message": "✅ Producto creado correctamente",
  "data": {
    "nombre": "Camiseta Running Pro",
    "seccion": "deporte",
    "tipo_prenda": "camiseta",
    "subtipo": "running",
    "imagen": "hombre/camiseta/1234567890.jpg"
  }
}
```

### 2. Obtener Productos (Frontend)

**Query String Examples:**
```
GET /api/productos?genero=hombre&seccion=deporte
GET /api/productos?genero=mujer&tipo_prenda=hoodie
GET /api/productos?seccion=urbano&genero=niño
GET /api/productos?seccion=deporte&subtipo=running&genero=hombre
```

**Response:**
```json
{
  "total": 5,
  "filtros": {
    "genero": "hombre",
    "seccion": "deporte",
    "tipo_prenda": "todas",
    "subtipo": null
  },
  "data": [
    {
      "id": 1,
      "nombre": "Camiseta Running Pro",
      "precio": 59.99,
      "seccion": "deporte",
      "tipo_prenda": "camiseta",
      "subtipo": "running",
      "genero": "hombre",
      "imagen": "hombre/camiseta/1234567890.jpg"
    }
  ]
}
```

---

## 📱 COMPONENTES FRONTEND

### ListaProductos.jsx

**Nueva Estructura de Props:**
```jsx
<ListaProductos
  genero="hombre"           // 'hombre', 'mujer', 'niño'
  seccion="urbano"         // 'deporte', 'urbano'
  tipoPrenda="camiseta"    // 'camiseta', 'hoodie', 'pantalones'
  subtipo="running"        // Para deporte
/>
```

**Uso en Componentes:**

#### Ropa Urbana (hombre.jsx, mujer.jsx, niño.jsx)
```jsx
<ListaProductos
  genero="hombre"
  seccion="urbano"           // ← Siempre urbano
  tipoPrenda={tipoPrendaSeleccionada}
  subtipo={null}             // No tiene subtipo
/>
```

#### Ropa Deportiva (necesario crear componentes)
```jsx
<ListaProductos
  genero="hombre"
  seccion="deporte"          // ← Siempre deporte
  tipoPrenda={tipoPrendaSeleccionada}
  subtipo={subtipoSeleccionado}  // running, entrenamiento, casual
/>
```

---

## 🎯 CASOS DE USO

### Caso 1: Ver Camisetas Urbanas Hombre
- Ruta: `/hombre`
- Query: `?genero=hombre&seccion=urbano&tipo_prenda=camiseta`
- Productos: Todas las camisetas urbanas para hombres

### Caso 2: Ver Ropa Deportiva Running Mujer
- Ruta: `/deporte/running` (necesario crear)
- Query: `?genero=mujer&seccion=deporte&subtipo=running`
- Productos: Todas las prendas deportivas de running para mujeres

### Caso 3: Ver Hoodies (cualquier tipo)
- Ruta: `/hoodies`
- Query: `?tipo_prenda=hoodie`
- Productos: Todos los hoodies (urbanos y deportivos, todos los géneros)

---

## 🛠️ CAMBIOS IMPLEMENTADOS

### Backend

#### ✅ Modelo (`models/productos.models.js`)
- `insertProducto()` - Ahora recibe: seccion, tipo_prenda, subtipo
- `getProductos()` - Filtra por: genero, seccion, tipo_prenda, subtipo
- Nuevas funciones: `getProductoById()`, `updateProducto()`, `deleteProducto()`, `getSubtipos()`

#### ✅ Controlador (`controllers/productos.controller.js`)
- `crearProducto()` - Validaciones de enums mejoradas
- `obtenerProductos()` - Respuesta estructurada con metadatos
- Mensajes de error claros y específicos

#### ✅ Rutas (`routes/productos.routes.js`)
- Multer usa: `uploads/{genero}/{tipo_prenda}/`
- Filtrado de archivos (solo imágenes)
- Manejo de errores mejorado

### Frontend

#### ✅ Admin (`components/admin/adminForm.jsx`)
- Campos: nombre, precio, genero, seccion, tipo_prenda, subtipo
- Validaciones condicionales (subtipo solo para deporte)
- Mensajes UI amigables (emojis y estados)
- Manejo de errores robusto

#### ✅ ListaProductos (`components/catalogo/listaproductos.jsx`)
- Props: `genero`, `seccion`, `tipoPrenda`, `subtipo`
- Estados: loading, error, productos vacíos
- Respuesta estructurada del backend

#### ✅ Componentes de Género
- `hombre.jsx`, `mujer.jsx`, `niño.jsx`
- Actualizado para pasar `seccion="urbano"`
- Mapeo correcto de tipoPrenda

---

## 📊 TABLA COMPARATIVA: ANTES vs DESPUÉS

| Aspecto | ANTES | DESPUÉS |
|---------|-------|---------|
| **Campos BD** | categoria, tipo | seccion, tipo_prenda, subtipo |
| **Categoría** | Ambigua (deporte/urbano O camiseta/hoodie) | Clara: seccion (deporte/urbano) |
| **Tipos** | Solo para deporte | tipo_prenda (ambos) + subtipo (deporte) |
| **Carpetas** | uploads/{genero}/{categoria}/ | uploads/{genero}/{tipo_prenda}/ |
| **Filtros** | genero, categoria, tipo | genero, seccion, tipo_prenda, subtipo |
| **Admin Form** | Sin validaciones claras | Validaciones condicionales |
| **Respuesta API** | Array simple | Objeto con metadatos |

---

## ✨ BENEFICIOS

1. **Separación clara**: Ropa urbana vs deportiva está bien diferenciada
2. **Estructura lógica**: Cada campo tiene un propósito claro
3. **Validaciones mejoradas**: No hay estados inválidos posibles
4. **Filtrados correctos**: API devuelve exactamente lo solicitado
5. **Admin práctico**: Interfaz intuitiva con menos errores
6. **Escalabilidad**: Fácil agregar más subtipos o secciones
7. **Sin cabos sueltos**: Toda la lógica es consistente

---

## 🚀 PRÓXIMOS PASOS

### Fase 1: Migración de BD ✅
```sql
-- Ejecutar en MySQL
SOURCE backend/migrations/01_update_productos.sql;
```

### Fase 2: Crear Rutas Deportivas
- [ ] Crear `/app/deporte/page.jsx`
- [ ] Crear componente para filtrar por deporte
- [ ] Añadir navegación al deportivo en navbar

### Fase 3: Ampliar Categorías
- [ ] Agregar más subtipos (yoga, fútbol, natación)
- [ ] Agregar más tipos de prenda (shorts, calcetines)
- [ ] Agregar colores/tallas

---

## 🔗 REFERENCIAS RÁPIDAS

**Archivos Modificados:**
- `backend/migrations/01_update_productos.sql`
- `backend/models/productos.models.js`
- `backend/controllers/productos.controller.js`
- `backend/routes/productos.routes.js`
- `frontend/src/components/admin/adminForm.jsx`
- `frontend/src/components/catalogo/listaproductos.jsx`
- `frontend/src/components/hombre/hombre.jsx`
- `frontend/src/components/mujer/mujer.jsx`
- `frontend/src/components/nino/niño.jsx`

**Modelos Importantes:**
```javascript
// Crear producto
POST /api/productos
{
  nombre, precio, genero, seccion, tipo_prenda, subtipo, imagen
}

// Obtener productos
GET /api/productos?genero=X&seccion=Y&tipo_prenda=Z&subtipo=W
```

---

**Fecha:** 26 de marzo de 2026  
**Estado:** ✅ IMPLEMENTADO  
**Próxima revisión:** Después de ejecutar migración BD
