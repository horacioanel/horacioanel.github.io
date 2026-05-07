# Guía de despliegue · Yappy Oficios AI en GitHub Pages

Tiempo estimado: **3 minutos**. No requiere línea de comandos.

## Paso 1 · Crear el repositorio

1. Inicia sesión en https://github.com.
2. Abre https://github.com/new.
3. Rellena:
   - **Repository name:** `yappy-oficios-ai`
   - **Visibility:** `Public` *(obligatorio para Pages gratis)*
   - **Initialize this repository:** deja **TODO sin marcar** (no añadas README, .gitignore ni LICENSE — los traes tú).
4. Pulsa **Create repository**.

## Paso 2 · Subir los archivos

En la página del repo recién creado, pulsa el enlace **"uploading an existing file"** (en la sección *Quick setup*).

Arrastra **todos** los archivos de esta carpeta:

```
index.html      ← la aplicación
README.md       ← descripción del proyecto
LICENSE         ← licencia MIT
.gitignore      ← exclusiones de Git
.nojekyll       ← (oculto, importante — ver Paso 4)
DEPLOY.md       ← este documento
```

> **Importante:** el archivo `.nojekyll` empieza con punto, así que en Windows/Mac puede estar oculto. En el explorador de archivos activa "Mostrar archivos ocultos" antes de arrastrar, o sube los archivos uno por uno.

Después de arrastrar, en *Commit changes* deja el mensaje por defecto y pulsa **Commit changes**.

## Paso 3 · Activar Pages

1. En la página del repo, abre **Settings** (pestaña superior derecha).
2. En el menú lateral izquierdo, busca **Pages**.
3. En la sección **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` y carpeta `/ (root)`
4. Pulsa **Save**.

GitHub empieza a construir el sitio. Verás un aviso **"GitHub Pages source saved"**.

## Paso 4 · Esperar el primer despliegue

Espera 30 a 90 segundos y refresca la pestaña *Settings → Pages*. Aparecerá un recuadro verde con tu URL:

```
✓ Your site is live at https://TU-USUARIO.github.io/yappy-oficios-ai/
```

Pulsa la URL: debe abrirse la pantalla de login de Yappy Oficios AI.

## Solución de problemas

### "El enlace abre el README, no la app"

Causa: GitHub está procesando los archivos con Jekyll y el README tiene preferencia.

Solución: confirma que el archivo `.nojekyll` está en el repo. Si no está:

1. Abre tu repo.
2. Pulsa **Add file → Create new file**.
3. Nombre del archivo: `.nojekyll` *(con el punto al inicio, sin extensión)*.
4. Deja el contenido vacío.
5. **Commit changes**.

Espera 1 min, refresca la URL de Pages con Ctrl+F5.

### "No aparece la URL en Pages"

- Comprueba que el repo es **público** (Settings → General → Danger Zone).
- Comprueba que en *Settings → Pages → Source* eligiste *Deploy from a branch* y la rama `main`.
- Mira la pestaña **Actions** del repo: si hay un check rojo en *pages-build-deployment*, ábrelo y revisa el error.

### "El archivo se llama yappy-oficios-ai.html, no index.html"

GitHub Pages busca por defecto `index.html` en la raíz. Renómbralo:

1. Abre el archivo en el repo.
2. Pulsa el lápiz (Edit).
3. Arriba, en la barra del nombre, cambia `yappy-oficios-ai.html` por `index.html`.
4. **Commit changes**.

### "La app abre pero no recuerda mi sesión / mis casos"

Es comportamiento esperado. El prototipo usa `localStorage` del navegador, así que cada visitante (y cada navegador) tiene su propia base de datos local. Si abres la URL en otro navegador o en incógnito, empieza con datos seed limpios.

## Actualizar la app más adelante

Para subir una versión nueva:

1. En el repo, pulsa el archivo `index.html`.
2. Pulsa el lápiz (Edit).
3. Selecciona todo el contenido (Ctrl+A) y bórralo.
4. Pega el contenido nuevo del HTML actualizado.
5. **Commit changes**.

GitHub Pages reconstruye en ~30 segundos.

## Compartir el enlace

Una vez tengas tu URL pública, puedes:

- Pegarla en la slide 20 de la presentación (donde aparece `yappy-oficios-ai.html`).
- Sustituir `USUARIO` por tu usuario en el README.md.
- Compartirla en el documento ejecutivo o en email.

---
*Built with Claude Cowork + Claude Code · Mayo 2026*
