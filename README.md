# 🏪 Tienda: app instalable (PWA)

Tu HTML ahora es una **app instalable**: se abre con un toque desde la pantalla de inicio, a pantalla completa y **funciona sin internet**. Los datos siguen guardándose en el `localStorage` del teléfono de cada usuario.

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Tu app (la misma, con ayuda para instalar incluida) |
| `manifest.webmanifest` | Nombre, colores e iconos de la app |
| `sw.js` | Hace que funcione sin internet |
| `icon-*.png`, `apple-touch-icon.png` | Iconos de la app |
| `generar-qr.html` | Herramienta para crear tu código QR |
| `.nojekyll` | Evita problemas en GitHub Pages |

---

## Paso 1 · Subir a GitHub

1. Entra en <https://github.com> y crea cuenta si no tienes.
2. Toca **New repository** (nuevo repositorio).
   - Nombre: `tienda` (sin espacios ni tildes).
   - Márcalo como **Public**.
   - Toca **Create repository**.
3. Toca **uploading an existing file**.
4. **Arrastra todos los archivos de esta carpeta** (incluido `.nojekyll`; si no lo ves, activa "mostrar archivos ocultos") y toca **Commit changes**.
   > Los archivos deben quedar en la raíz del repositorio, no dentro de otra carpeta.

## Paso 2 · Activar GitHub Pages

1. En tu repositorio: **Settings → Pages**.
2. En **Source** elige **Deploy from a branch**.
3. En **Branch** elige `main` y carpeta `/ (root)`. Toca **Save**.
4. Espera 1–2 minutos y recarga. Arriba aparecerá tu enlace:

   `https://TU-USUARIO.github.io/tienda/`

5. Ábrelo en tu teléfono y comprueba que carga.

## Paso 3 · Crear el código QR

1. Abre `generar-qr.html` en tu navegador (doble clic).
2. Pega tu enlace de GitHub Pages y toca **Generar QR**.
3. Descarga la imagen e imprímela o compártela por WhatsApp.

(También sirve cualquier generador de QR online: solo pega tu enlace.)

## Paso 4 · Cómo instalan tus usuarios

1. Escanean el QR con la cámara del teléfono.
2. Arriba de la app verán un recuadro azul con las instrucciones:
   - **Android (Chrome):** toca **📲 Instalar app** y acepta. Si no sale el botón: menú **⋮ → Instalar aplicación**.
   - **iPhone (Safari):** toca **Compartir ⬆️ → Añadir a pantalla de inicio → Añadir**.
3. Listo: aparece el icono 💲 "Tienda" en su pantalla de inicio.

---

## ⚠️ MUY IMPORTANTE sobre los datos (localStorage)

- Los datos viven **solo en el teléfono** de cada persona; no se comparten ni se suben a ningún sitio.
- **iPhone:** la app instalada y Safari tienen almacenamiento **separado**. Pídele a los usuarios que **instalen la app primero y empiecen a usarla desde el icono**. Si ya metieron datos en Safari, no pasarán solos a la app instalada: usen la función de **respaldo/exportar** de tu app y luego **importar** dentro de la app instalada.
- Si cambias el nombre de usuario o del repositorio, el enlace cambia y **todos perderán sus datos** (son otro "sitio" para el navegador). Elige el nombre bien desde el principio.
- Borrar datos del navegador o desinstalar la app borra la información. Recomienda hacer respaldos periódicos con la opción de tu app.

## Cómo actualizar la app más adelante

1. Sustituye `index.html` en GitHub (**Add file → Upload files**, mismo nombre) y haz commit.
2. Edita `sw.js` y cambia `const VERSION = 'tienda-v1';` por `'tienda-v2'` (v3, v4...) y haz commit.
3. Los usuarios recibirán la nueva versión la próxima vez que abran la app con internet (a veces hay que cerrarla y abrirla dos veces).
   El enlace y el QR **no cambian**.

## Problemas comunes

- **No sale la opción de instalar en Android:** usa Chrome (no el navegador de WhatsApp/Instagram); toca "Abrir en Chrome".
- **En iPhone no aparece "Añadir a pantalla de inicio":** abre el enlace en Safari, no dentro de WhatsApp.
- **Da error 404:** revisa que `index.html` esté en la raíz del repositorio y que Pages esté activado.
- **Probar en tu PC:** abrir `index.html` con doble clic funciona para la app, pero la instalación solo funciona con el enlace `https://` de GitHub Pages.
