# 🏃 SportFit Pro

**Tienda en línea de artículos deportivos con catálogo dinámico, carrito, roles de usuario y panel de administración, desplegada en la nube con HTTPS.**

Proyecto de la materia **Programación Web**. Empezó como un sitio estático en HTML y CSS y fue creciendo, unidad por unidad, hasta convertirse en una aplicación web completa: frontend, API REST, base de datos y despliegue en un servidor Linux en Microsoft Azure.

> ☁️ **Despliegue:** el sitio estuvo en producción en Microsoft Azure (Ubuntu, HTTPS con Let's Encrypt y PM2) durante el semestre. El servidor ya no está activo porque terminó el periodo de prueba gratuita de Azure. Abajo hay capturas del sitio funcionando.

---

## ✨ Funcionalidades

**Para clientes**
- Catálogo de productos (playeras, shorts, pants, sudaderas y tenis) que se carga desde la base de datos.
- Carrito de compras que se conserva en el navegador.
- Registro e inicio de sesión.

**Para administradores**
- Panel de administración, al que solo entran usuarios con rol `admin`.
- CRUD de productos: alta, edición y eliminación.
- **Validación AJAX en tiempo real:** avisa si el código de un producto ya existe mientras se escribe.
- Gestión de usuarios: consulta y eliminación.

**Seguridad e infraestructura**
- Contraseñas cifradas con **bcrypt**.
- Roles de usuario: `cliente`, `editor` y `admin`.
- Consultas parametrizadas a PostgreSQL, que protegen contra inyección SQL.
- **HTTPS** con certificado SSL real de **Let's Encrypt**.
- Servidor en ejecución permanente con **PM2**.

---

## 🛠️ Tecnologías

| Capa | Tecnologías |
|---|---|
| **Frontend** | HTML5 semántico, CSS3 (Flexbox, diseño responsivo), Vue 3 |
| **Backend** | Node.js, Express 5 |
| **Base de datos** | PostgreSQL |
| **Seguridad** | bcrypt, HTTPS (Let's Encrypt), variables de entorno con dotenv |
| **Despliegue** | Microsoft Azure (Ubuntu Linux), PM2 |
| **Control de versiones** | Git y GitHub (trabajo en equipo) |

Todo el HTML y el CSS del frontend pasan la **validación oficial del W3C** sin errores ni advertencias.

---

## 📁 Estructura del proyecto

```
SportFitPro/
├── Backend/
│   ├── server.js      # API REST y servidor HTTPS
│   ├── db.js          # Conexión a PostgreSQL
│   └── script.sql     # Estructura y datos iniciales de la BD
└── Frontend/
    ├── index.html     # Inicio
    ├── catalogo.html  # Catálogo de productos
    ├── carrito.html   # Carrito de compras
    ├── login.html     # Registro e inicio de sesión
    ├── admin.html     # Panel de administración
    ├── nosotros.html, mision.html, vision.html, contacto.html
    └── assets/        # Estilos, imágenes y componentes JS
```

---

## 🔌 API REST

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/productos` | Obtener el catálogo |
| POST | `/api/productos` | Agregar un producto |
| PUT | `/api/productos/:codigo` | Actualizar un producto |
| DELETE | `/api/productos/:codigo` | Eliminar un producto |
| GET | `/api/check-producto/:codigo` | Validar si un código ya existe (AJAX) |
| POST | `/api/usuarios` | Registrar un usuario |
| GET | `/api/usuarios` | Listar usuarios |
| DELETE | `/api/usuarios/:id` | Eliminar un usuario |
| POST | `/api/login` | Iniciar sesión |

---

## 🚀 Cómo ejecutarlo en local

### Requisitos
- Node.js 18 o superior
- PostgreSQL

### Pasos

1. Clona el repositorio:
   ```bash
   git clone https://github.com/bladimirbarriga79363-lgtm/SportFitPro.git
   cd SportFitPro/Backend
   npm install
   ```

2. Crea la base de datos y carga `script.sql`:
   ```bash
   createdb sportfitpro
   psql -d sportfitpro -f script.sql
   ```

3. Crea un archivo `.env` en la carpeta `Backend/`:
   ```env
   PORT=3000
   DB_USER=postgres
   DB_HOST=localhost
   DB_NAME=sportfitpro
   DB_PASSWORD=tu_contraseña
   DB_PORT=5432
   ```

4. Inicia el servidor:
   ```bash
   node server.js
   ```

> **Nota:** `server.js` está configurado para producción con los certificados de Let's Encrypt. Para correrlo en local sin certificados, reemplaza el bloque de `https.createServer(...)` por `app.listen(PORT)`.

---

## 🔮 Próximas mejoras

- Proteger las rutas de la API con tokens (JWT) y verificar el rol del usuario en el servidor.
- Proceso de pago y registro de pedidos.
- Búsqueda y filtros en el catálogo.

---

## 📸 Capturas

<!-- Agrega aquí capturas de pantalla del sitio -->
| Inicio | Catálogo | Panel de administración |
|---|---|---|
| ![Inicio](docs/inicio.png) | ![Catálogo](docs/catalogo.png) | ![Admin](docs/admin.png) |

---

## 👥 Equipo de desarrollo

- **Jesús Bladimir Barriga Morales** — [GitHub](https://github.com/bladimirbarriga79363-lgtm)
- **Carlos Yahir Reyna Sandoval**
