# FolioStudio

Lector de PDFs y libros estilo **Apple Books** con estética **Liquid Glass**, motor de doblez de página 2D de doble cara, zoom inteligente y herramientas de anotación a mano estilo **Concepts** con abanico radial de colores Copic/Pantone. Listo para desplegar en **GitHub Pages** e instalarse en iPad como aplicación web progresiva (**PWA**).

## Estructura del proyecto

```text
FolioStudio/
├── index.html       # Aplicación completa (Biblioteca, lector, doblez 2D, rueda Concepts e IndexedDB)
├── manifest.json    # Configuración PWA para instalación en iPad / iOS / Android
├── sw.js            # Service Worker con caché offline de la interfaz
├── icon.svg         # Icono vectorial de la app
├── icon-192.png     # Icono PWA 192×192
├── icon-512.png     # Icono PWA 512×512
└── README.md        # Esta guía
```

## 1. Subir a GitHub Pages (paso a paso)

1. Entra a [GitHub](https://github.com) y crea un repositorio nuevo (por ejemplo `foliostudio`). Déjalo **Público** (o Privado si tienes GitHub Pro) y **sin** marcar `README.md`.
2. Sube los archivos de esta carpeta (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `README.md`) directamente a la **raíz** del repositorio:
   - Opción rápida desde el navegador: pulsa **uploading an existing file**, arrastra todos los archivos y pulsa **Commit changes**.
   - Opción con Git en terminal:
     ```bash
     git init
     git add .
     git commit -m "Deploy FolioStudio a GitHub Pages"
     git branch -M main
     git remote add origin https://github.com/TU_USUARIO/foliostudio.git
     git push -u origin main
     ```
3. En tu repositorio, ve a **Settings → Pages**.
4. En **Build and deployment → Source**, elige **Deploy from a branch**.
5. En **Branch**, selecciona **`main`** y carpeta **`/ (root)`**, luego pulsa **Save**.
6. Espera 1–2 minutos. Tu app quedará publicada en:
   `https://TU_USUARIO.github.io/foliostudio/`

> **Nota sobre actualizaciones:** Si haces cambios en `index.html` más adelante, incrementa la versión de `CACHE_NAME` en `sw.js` (por ejemplo de `foliostudio-shell-v1` a `foliostudio-shell-v2`) para que los dispositivos actualicen la caché offline automáticamente.

## 2. Instalar en iPad (como app nativa)

1. Abre `https://TU_USUARIO.github.io/foliostudio/` en **Safari** en tu iPad.
2. Toca el botón **Compartir** (el cuadrado con la flecha hacia arriba).
3. Elige **Agregar a pantalla de inicio**.
4. Confirma el nombre **FolioStudio** y toca **Agregar**.
5. Ábrela desde el ícono de tu pantalla de inicio: se ejecutará a pantalla completa sin barras de Safari y funcionará con Apple Pencil, zoom de dos dedos y caché offline.

## 3. Conectar `CLOUD_CONFIG` con Supabase (opcional)

Actualmente los libros, portadas, progreso, marcadores y anotaciones se guardan de forma local y permanente en tu navegador mediante **IndexedDB** (`FolioStudioDB`) y **localStorage**.

Cuando quieras sincronizar tu biblioteca y trazos entre tu iPad, computadora y teléfono con **Supabase**:

1. Crea un proyecto gratuito en [Supabase](https://supabase.com).
2. Ve a **Storage → New bucket**, crea un bucket llamado **`pdfs`** (configúralo como privado si usarás autenticación).
3. En **SQL Editor**, crea las tablas básicas para sincronizar libros y anotaciones:
   ```sql
   create table if not exists books (
     id text primary key,
     title text not null,
     total_pages int not null default 1,
     current_page int not null default 1,
     aspect double precision,
     cover_data_url text,
     updated_at timestamptz default now()
   );

   create table if not exists annotations (
     book_id text primary key references books(id) on delete cascade,
     bookmarks jsonb default '[]'::jsonb,
     strokes_by_page jsonb default '{}'::jsonb,
     updated_at timestamptz default now()
   );
   ```
4. En tu proyecto de Supabase ve a **Project Settings → API** y copia:
   - **Project URL**
   - **anon public key**
5. Abre `index.html`, busca el bloque `CLOUD_CONFIG` y reemplaza tus credenciales:
   ```js
   const CLOUD_CONFIG = {
     enabled: true,
     provider: 'supabase',
     supabaseUrl: 'https://TU_PROYECTO.supabase.co',
     supabaseAnonKey: 'TU_SUPABASE_ANON_KEY',
     bucket: 'pdfs'
   };
   ```
6. En el `<head>` de `index.html`, agrega el SDK de Supabase antes de cerrar `</head>`:
   ```html
   <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
   ```
   A partir de ahí podrás inicializar el cliente con `supabase.createClient(CLOUD_CONFIG.supabaseUrl, CLOUD_CONFIG.supabaseAnonKey)` y activar políticas **RLS** por usuario si deseas autenticación con correo o Apple/Google Sign-In.

## Mejoras técnicas incluidas

- Corrección de sintaxis CSS (`* { box-sizing: border-box; }`), eliminación de reglas duplicadas en tema oscuro/biblioteca y cierre HTML correcto en `#libraryView`.
- Soporte de área segura (`viewport-fit=cover` + `env(safe-area-inset-*)`) y `100dvh` para Safari en iPad.
- Optimización del motor de doblez 2D (caché de tamaño de `curlCanvas`, prevención de race conditions en arrastres rápidos, liberación de snapshots tras girar la hoja y animación de retorno simétrica).
- Redibujado rápido solo de la capa de tinta (`renderInkOnly`) para deshacer/rehacer y limpiar trazos sin re-renderizar el PDF en iPad.
- Sincronización automática del progreso (`%`) en IndexedDB para mantener la vista **Library** siempre actualizada.
- Corrección del botón **Cancelar** y cierre al tocar fuera en el modal de renombrar libro, además de atajos `Cmd/Ctrl + Z` y `Cmd/Ctrl + Shift + Z`.
- Registro automático del Service Worker (`./sw.js`) con rutas relativas compatibles con subcarpetas de GitHub Pages.
