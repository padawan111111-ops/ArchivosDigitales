# Archivos Digitales — Proyecto final de Aplicaciones Web

**Alumno:** Jaime Jared González García · 4 "A" DSM

## Estructura de carpetas

```
ArchivosDigitales/
├── index.html          → Inicio de sesión / crear cuenta
├── app.html            → Página principal (protegida)
├── css/
│   └── styles.css      → Mis estilos (encima de Bootstrap)
├── js/
│   ├── supabase.js     → SUPABASE_URL, SUPABASE_KEY y conexión
│   ├── utilidades.js   → Avisos, errores en español, botones de carga
│   ├── login.js        → Sesión previa, iniciar sesión, crear cuenta
│   └── app.js          → Protección de sesión, cierre de sesión, CRUD y Storage
└── sql/
    └── base_de_datos.sql → Código para el SQL Editor de Supabase
```

---

## PASO 1 · Crear el proyecto en Supabase

1. Entra a <https://supabase.com> e inicia sesión (con GitHub o correo).
2. **New project** → nombre: `archivos-digitales` → escribe una contraseña de base de datos (guárdala) → región más cercana → **Create new project**.
3. Espera 1–2 minutos a que termine de crearse.

## PASO 2 · Crear la tabla en el SQL Editor

1. Menú izquierdo → **SQL Editor** → **New query**.
2. Copia todo el contenido de `sql/base_de_datos.sql`, pégalo y da clic en **Run**.
3. Debe salir *"Success. No rows returned"*.

Esto crea:
- La tabla **`jaime_jared_gonzalez_garcia`** (información de cada documento).
- Las políticas de seguridad: cada usuario solo ve sus propios documentos.
- El bucket **`documentos`** en Storage, donde se guardan los PDFs y las fotos.

## PASO 3 · Configurar el inicio de sesión

Supabase pide confirmar el correo por defecto. Para la práctica es más fácil quitarlo:

- **Authentication → Sign In / Providers → Email** → desactiva **Confirm email** → **Save**.

*(Otra opción: Authentication → Users → **Add user** → marca **Auto Confirm User**.)*

## PASO 4 · Conectar con VS Code (SUPABASE_URL y SUPABASE_KEY)

1. En Supabase: **Project Settings → API** (o el botón **Connect** arriba).
2. Copia **Project URL** y la llave **anon public** (puede llamarse *publishable key*).
3. Abre `js/supabase.js` y pégalas:

```js
const SUPABASE_URL = "https://abcdxyz.supabase.co";
const SUPABASE_KEY = "eyJhbGciOi...";
```

> ⚠️ Nunca uses la llave **service_role** / **secret**. La llave *anon* sí puede ir en el front end porque las políticas RLS protegen los datos.

## PASO 5 · Probar en VS Code

1. Abre la carpeta `ArchivosDigitales` en VS Code.
2. Instala la extensión **Live Server**.
3. Clic derecho en `index.html` → **Open with Live Server**.
4. Crea tu cuenta, sube documentos y pruébalo todo.

Revisa en Supabase:
- **Table Editor** → `jaime_jared_gonzalez_garcia`: aparecen los datos que guardaste desde la página.
- **Database → Schema Visualizer** (o **Tables**): se ve el esquema de la tabla.
- **Storage → documentos**: aparecen los archivos y fotos dentro de una carpeta con tu id.

## PASO 6 · Publicar la página (Netlify, gratis)

**Opción rápida (arrastrar la carpeta):**
1. Entra a <https://app.netlify.com/drop> (crea una cuenta para que no se borre el sitio).
2. Arrastra la carpeta **ArchivosDigitales** completa.
3. Te da un enlace tipo `https://nombre-raro.netlify.app`. En **Site configuration → Change site name** puedes ponerle uno como `archivos-digitales-jared`.
4. Ese enlace es el que le compartes a la maestra.

**Alternativa: GitHub Pages** → sube la carpeta a un repositorio → Settings → Pages → Branch `main` → Save.

> Si dejaste activa la confirmación de correo, agrega tu enlace publicado en Supabase: **Authentication → URL Configuration → Site URL**.

---

## Guía para explicar el código (mapa de la rúbrica)

| Lo que pide la rúbrica | Dónde está | Qué decir |
|---|---|---|
| Título "Archivos Digitales" y nombre | `index.html`, `app.html` (`<header>`) | Están en el HTML de ambas páginas. |
| Inicio de sesión | `login.js` → `iniciarSesion()` | Usa `auth.signInWithPassword()` con correo y contraseña. |
| Mantener sesión sin pedir credenciales | `login.js` → `verificarSesionPrevia()` | Supabase guarda la sesión en `localStorage`; con `auth.getSession()` la leo y, si existe, mando directo a `app.html`. |
| Protección de sesión | `app.js` → `protegerPagina()` | Al abrir `app.html` se revisa `getSession()`; si no hay sesión, regresa a `index.html`. La clase `oculto` esconde la página mientras se revisa. |
| Cierre de sesión | `app.js` → `cerrarSesion()` | `auth.signOut()` borra la sesión; `onAuthStateChange` detecta `SIGNED_OUT` también en otras pestañas. |
| Menú principal | `app.html` → `<nav class="navbar">` | Inicio, Subir documento, Mis documentos y Cerrar sesión. En celular se vuelve hamburguesa. |
| Barra lateral con las 4 carpetas | `app.html` → `<aside>`; `app.js` → `pintarCarpetas()` | Muestra cuántos documentos hay en cada carpeta y filtra al dar clic. En celular es un panel *offcanvas*. |
| Subir y visualizar documentos | `app.js` → `subirArchivo()`, `verDocumento()` | Se sube a Storage con `storage.upload()`. Para ver, se pide un enlace temporal con `createSignedUrl()` porque el bucket es privado. |
| Documentos requeridos (INE, CURP…) | `app.js` → `pintarRequeridos()` | Cada tipo se pone verde cuando ya se subió; al dar clic abre el formulario con ese tipo. |
| Buscador | `app.js` → `pintarDocumentos()` + `normalizar()` | Filtra por nombre, tipo, descripción o archivo, sin importar acentos ni mayúsculas. |
| Botones Guardar / Editar / Eliminar | `app.js` → `guardarDocumento()`, `abrirEditar()`, `eliminarDocumento()` | `insert()`, `update().eq("id")` y `delete().eq("id")` sobre la tabla. |
| Peticiones a la BD (tabla) | `app.js` → `cargarDocumentos()`, `guardarDocumento()`, `eliminarDocumento()` | Todas son `async` y usan `await` para esperar la respuesta del servidor. |
| Peticiones de almacenamiento | `app.js` → `subirArchivo()`, `eliminarArchivo()`, `verDocumento()` | `upload`, `remove` y `createSignedUrl` en el bucket `documentos`. |
| Manejo de errores | `try / catch` en cada función + `utilidades.js` → `traducirError()` | Cada respuesta trae `{ data, error }`; si hay `error` se lanza con `throw` y el `catch` muestra un aviso en español. Si falla guardar en la tabla, se borra el archivo ya subido. |
| Diseño responsivo | Bootstrap (`row`, `col-*`, `navbar-expand-lg`, `offcanvas-lg`) + `styles.css` | Se adapta a computadora, tablet y celular. |
| Seguridad (extra) | `base_de_datos.sql` (RLS) | Cada usuario solo ve sus filas y sus archivos (`auth.uid() = user_id`). |

### Flujo para explicar en voz alta

1. El usuario abre `index.html` → `verificarSesionPrevia()` → si ya había sesión, entra solo.
2. Inicia sesión → Supabase devuelve la sesión y la guarda en el navegador.
3. `app.html` → `protegerPagina()` → `cargarDocumentos()` hace `select` a la tabla.
4. Subir: `subirArchivo()` (Storage) → `insert()` (tabla) → se recarga la lista.
5. Ver: `createSignedUrl()` → se muestra en un modal (imagen o PDF).
6. Editar: `update()`; si se cambia el archivo, se sube el nuevo y se borra el viejo.
7. Eliminar: `delete()` en la tabla y `remove()` en Storage.
8. Cerrar sesión: `signOut()` → regresa al login.

## Personalizar el diseño

Los colores están al inicio de `css/styles.css` (`--color-principal`, `--color-fondo`, etc.). Cámbialos para que tu página tenga tu propio estilo.
