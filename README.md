# BookShelf — Lector 3D Multiformato (Anime, Manga, EPUB y Libros)

**BookShelf** es un lector de libros y volúmenes de anime/manga con una interfaz visual 3D inmersiva inspirada en archivos de diseño moderno (Three.js), combinando portadas 3D, estanterías, animaciones fluidas y soporte completo para formatos digitales estándar.

## Características Principales

1. **Interfaz Visual 3D Inmersiva**:
   - Estantería y onda 3D interactiva para explorar libros y volúmenes de anime/manga.
   - Rotación 360° de los libros en detalle, apertura de cubiertas y animaciones suaves.
2. **Soporte Multiformato**:
   - **Volúmenes de Anime y Manga** (Chainsaw Man, Jujutsu Kaisen, Solo Leveling, Attack on Titan, Berserk, etc.).
   - **EPUBs** con renderizado real mediante `epub.js`.
   - **CBZ / ZIP** (Cómics y mangas en imágenes) descomprimidos al instante en el navegador con `JSZip`.
   - **Archivos locales**: Botón de subida (`Subir EPUB / CBZ / Manga`) para cargar cualquier archivo de tu dispositivo.
3. **Lectura Inmersiva Completa**:
   - Modal de lectura dedicado para disfrutar del libro o volumen seleccionado.
   - Controles de navegación de páginas y desplazamiento fluido.
   - **Progreso real de lectura por libro**: mientras lees (EPUB, CBZ/manga o TXT) se guarda el porcentaje y la posición. La barra de la vista de detalle se ilumina según lo leído (`0%` → `Sin empezar`, `Leyendo`, `Leído ✓`) y el lector muestra el porcentaje en su cabecera.
   - Al volver a abrir un libro se retoma donde lo dejaste: los EPUB reabren en la misma página (CFI) y los lectores por desplazamiento en la misma posición.
   - Botones de la barra de progreso: ▶ continuar/empezar a leer, ↺ reiniciar progreso y ✓ marcar como leído. El progreso se guarda en el navegador y se borra al eliminar el libro.
4. **Categorías Personalizadas**:
   - Todo libro pertenece siempre a la categoría predeterminada **Biblioteca** (protegida: no se puede renombrar ni eliminar). Los libros ya guardados se migran automáticamente a ella.
   - Crea categorías libremente (sagas, géneros, colecciones, etc.) desde la vista de detalle de cada libro o desde el panel lateral del Estante.
   - En la vista de detalle, el editor de categorías del libro aparece justo debajo del autor: pulsa una categoría para añadirla o quitarla, o crea una nueva con `＋ Nueva categoría`.
   - En la vista de detalle, el botón `Opciones de libro` de la etiqueta del libro lleva directamente al editor de categorías.
   - Filtra la biblioteca por categoría desde el Estante; las categorías propias se pueden renombrar (✎) o eliminar (✕) sin borrar los libros.
   - Todo se guarda en el navegador junto con tu biblioteca, y el buscador también encuentra libros por el nombre de su categoría.
   - La vista de detalle se desplaza con la rueda del ratón o gesto táctil para mostrar especificaciones, sinopsis y fragmento.

## Librerías incluidas

Three.js, JSZip y epub.js están en `vendor/`, con sus licencias, para que la aplicación funcione sin conexión. Three.js se empaqueta como script clásico porque Android carga la página desde `file://`, donde no se pueden importar módulos ES locales:

```powershell
npx esbuild node_modules/three/build/three.module.js --bundle --minify --format=iife --global-name=THREE --legal-comments=inline --outfile=vendor/three-0.160.0.min.js
```

`index.html` y `vendor/` deben ser idénticos en la raíz y en `app/src/main/assets/`.

## Aplicación Android

El proyecto incluye un envoltorio Android escrito en Kotlin. El sitio web se empaqueta dentro de la aplicación y se carga desde `assets`, mientras que `localStorage` e IndexedDB mantienen la biblioteca, categorías y progreso entre versiones.

- Identificador estable: `com.retr0zer07.bookshelf`
- Versión actual: `1.0.2`
- `versionCode`: `10002` (en cada release se calcula a partir de la etiqueta: `v1.0.2` → `10002`)
- Requisitos Android: Android 8.0 o superior

Las actualizaciones deben mantener el mismo `applicationId` y, obligatoriamente, la misma clave de firma. Cambiar la clave impide que Android instale una versión nueva sobre una existente sin desinstalarla.

### Construcción local

```powershell
$env:ANDROID_HOME="$env:LOCALAPPDATA\Android\Sdk"
.\gradlew.bat assembleRelease -PappVersionName=1.0.2 -PappVersionCode=10002
```

El APK se genera en `app/build/outputs/apk/release/`.

### Publicación con GitHub Actions

El workflow `.github/workflows/android.yml` genera una APK:

- En cada push a `main`.
- Al ejecutar manualmente el workflow.
- Al publicar una GitHub Release.

El workflow firma siempre con la clave permanente y falla si no está configurada. Necesita estos GitHub Secrets:

- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

Incrementa siempre `versionCode` y usa una única clave de firma permanente para todas las futuras actualizaciones.
