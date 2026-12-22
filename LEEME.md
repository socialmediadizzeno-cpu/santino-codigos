# Códigos SANTINO

Herramienta para buscar diseños por código, identificar un impreso con una foto y dar de alta diseños nuevos.

- El catálogo base vive en este repositorio (`data/catalogo.json` y las imágenes en `b/`).
- Lo que se agrega, edita o borra desde la página se guarda en Firebase (Firestore).
- No pide contraseñas: cualquiera con la liga puede consultar y editar.

## Ponerla en línea (una sola vez)

### 1. Firebase
1. Entra a https://console.firebase.google.com y crea un proyecto nuevo (por ejemplo `santino-codigos`). Google Analytics no hace falta.
2. En el menú: **Compilación > Firestore Database > Crear base de datos**. Elige ubicación `nam5 (United States)` y "modo de producción".
3. En la pestaña **Reglas**, borra lo que haya, pega el contenido de `firestore.rules` y da **Publicar**.
4. Ve a **Configuración del proyecto** (engrane) > **Tus apps** > ícono **Web `</>`**. Ponle un nombre y registra la app (sin Hosting).
5. Te muestra un bloque `firebaseConfig = { ... }`. Copia esos valores en `firebase-config.js` en lugar de los que dicen `PEGA_AQUI...`.

### 2. GitHub
1. En https://github.com/new crea un repositorio **público** llamado `santino-codigos`.
2. Da clic en **uploading an existing file**, arrastra **todo el contenido** de esta carpeta (no la carpeta, lo de adentro) y da **Commit changes**.
3. Ve a **Settings > Pages**. En "Branch" elige `main` y `/ (root)` y da **Save**.
4. En 1 o 2 minutos queda en `https://TU-USUARIO.github.io/santino-codigos/`.

Si todavía no configuras Firebase, la página funciona en modo "solo consulta".

## Límites del plan gratis de Firebase (Spark)
- 50,000 lecturas y 20,000 escrituras al día, 1 GB guardado. Para el uso del taller sobra.

## Ojo
- Como no hay contraseñas, cualquiera que tenga la liga puede editar o borrar. No la publiques en redes.
- Descarga de vez en cuando la lista en CSV (botón en Buscar) como respaldo.
- Borrar un diseño del catálogo base no lo quita del repositorio: lo oculta. Para regresarlo, borra su documento en Firestore > disenos.

## Tipografía
La página usa Netflix Sans si encuentra sus archivos en una carpeta `fonts/` (`NetflixSans-Regular.woff2`, `NetflixSans-Medium.woff2`, `NetflixSans-Bold.woff2`, `NetflixSans-Black.woff2`). Netflix Sans es propiedad de Netflix: súbelos solo si tienen licencia para usarla. Si no están, usa Inter Tight automáticamente.

## Catálogos en PDF
Sube la carpeta `catalogos/` (viene en Catalogos-SANTINO.zip) a la raíz del repo. Cada ficha tiene el botón "Ver en catálogo" que abre el PDF en la página del diseño.
