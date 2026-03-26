# 🔧 FIX: Error 500 en API de Productos

## ✅ Cambios Implementados

### 1. **Frontend - Actualizadas Rutas de API**

#### ✓ `frontend/src/app/pro-athlete/page.jsx`
- ❌ Antes: `?categoria=deporte&tipo=${filtro}`
- ✅ Ahora: `?seccion=deporte&subtipo=${filtro}`

#### ✓ `frontend/src/app/lib/getProductos.js`
- ❌ Antes: Función rígida que solo aceptaba `categoria`
- ✅ Ahora: Función flexible que acepta objeto con parámetros: `{seccion, genero, tipoPrenda, subtipo}`

#### ✓ `frontend/src/app/hombre/page.jsx`
- ❌ Antes: `?categoria=urbano`
- ✅ Ahora: `?seccion=urbano&genero=hombre`

### 2. **Backend - Modelos Mejorados**

#### ✓ `backend/models/productos.models.js`
- ✅ Añadido manejo robusto de errores
- ✅ Fallback para `created_at` (usa `id DESC` si no existe)
- ✅ Validación segura de null/undefined

### 3. **Backend - Script de Verificación**

#### ✓ `backend/verificar-bd.js` (NUEVO)
- Verifica estructura de BD
- Muestra estado actual de tabla `productos`
- Ayuda a diagnosis problemas

---

## 🚀 PRÓXIMOS PASOS QUE DEBES HACER

### PASO 1: Verifica estado de tu BD

```bash
cd backend
node verificar-bd.js
```

**Este script te dirá si:**
- ✅ La tabla `productos` existe con la estructura correcta
- ✅ Hay productos en la BD
- ❌ Necesitas ejecutar la migración

### PASO 2: Si necesitas migración, ejecuta en MySQL:

```sql
-- Abre MySQL y ejecuta:
SOURCE C:/Users/unici/OneDrive/Documentos/tienda-urbana/backend/migrations/01_update_productos.sql;
```

**O manualmente:**

```sql
-- 1. Crear tabla nueva
CREATE TABLE productos_new (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(255) NOT NULL,
  precio DECIMAL(10, 2) NOT NULL,
  seccion ENUM('deporte', 'urbano') NOT NULL DEFAULT 'deporte',
  tipo_prenda ENUM('camiseta', 'hoodie', 'pantalones') NOT NULL,
  subtipo VARCHAR(50) DEFAULT NULL,
  genero ENUM('hombre', 'mujer', 'niño') NOT NULL,
  imagen VARCHAR(255) NOT NULL,
  activo BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_seccion (seccion),
  INDEX idx_tipo_prenda (tipo_prenda),
  INDEX idx_genero (genero),
  INDEX idx_subtipo (subtipo),
  INDEX idx_activo (activo)
);

-- 2. Migrar datos (si tienes productos viejos)
INSERT INTO productos_new (nombre, precio, seccion, tipo_prenda, genero, imagen, subtipo)
SELECT 
  nombre,
  precio,
  IF(categoria IN ('deporte', 'urbano'), categoria, 'deporte') AS seccion,
  IF(tipo IS NOT NULL, tipo, 'camiseta') AS tipo_prenda,
  genero,
  imagen,
  IF(categoria = 'deporte', tipo, NULL) AS subtipo
FROM productos;

-- 3. Respaldar tabla antigua
RENAME TABLE productos TO productos_old;

-- 4. Usar tabla nueva
RENAME TABLE productos_new TO productos;

-- 5. Luego puedes eliminar
-- DROP TABLE productos_old;
```

### PASO 3: Reinicia el servidor backend

```bash
# En terminal backend
npm start
```

### PASO 4: Prueba la API

Abre en navegador:
```
http://localhost:4000/api/productos?seccion=deporte
```

Debería devolver JSON con estructura:
```json
{
  "total": 0,
  "filtros": {
    "genero": "todos",
    "seccion": "deporte",
    "tipo_prenda": "todas",
    "subtipo": null
  },
  "data": []
}
```

### PASO 5: Crea un producto de prueba

Ve a la página admin (`/admin?view=productos`) y crea un producto:
- Nombre: "Camiseta Test"
- Precio: 29.99
- Género: Hombre
- Sección: Deporte
- Tipo Prenda: Camiseta
- Tipo Deporte: Running
- Imagen: (sube cualquier imagen)

---

## 📋 Estructura de Llamadas Correctas (NUEVA)

### Ropa Urbana
```
GET /api/productos?seccion=urbano&genero=hombre&tipo_prenda=camiseta
```

### Ropa Deportiva
```
GET /api/productos?seccion=deporte&subtipo=running&genero=hombre
```

### Todas los filtros
```
GET /api/productos?genero=mujer&seccion=urbano&tipo_prenda=hoodie
```

---

## 🐛 Si aún tienes error 500

### Opción 1: Revisa logs del backend
```bash
cd backend
npm start
# Mira el error exacto en la consola
```

### Opción 2: Verifica conectividad a BD
```bash
# MySQL
mysql -u root -p
SELECT VERSION();
USE tienda_urbana;
SHOW TABLES;
DESCRIBE productos;
```

### Opción 3: Resetea base de datos

Si todo falla, resetea:

```sql
-- ¡CUIDADO! Esto borra todo
DROP TABLE IF EXISTS productos;
DROP TABLE IF EXISTS productos_old;
DROP TABLE IF EXISTS productos_new;

-- Luego ejecuta nuevamente la migración
SOURCE C:/Users/unici/OneDrive/Documentos/tienda-urbana/backend/migrations/01_update_productos.sql;
```

---

## ✨ Checklist de Verificación

- [ ] Ejecuté `node verificar-bd.js` y no hay errores
- [ ] Tabla `productos` existe con las columnas correctas
- [ ] Ejecuté la migración SQL
- [ ] Reinicié el servidor backend
- [ ] Creé un producto de prueba desde admin
- [ ] Puedo ver productos en `http://localhost:4000/api/productos?seccion=deporte`
- [ ] El frontend ahora carga productos sin error

---

**Fecha:** 26 de marzo de 2026  
**Estatus:** 🔧 PARCIALMENTE ARREGLADO (necesita migración BD)
