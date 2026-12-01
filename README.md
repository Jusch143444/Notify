# Notify Hub

Aplicación web estática (arquitectura App Shell) lista para **GitHub Pages**, con acceso unificado a las 5 asignaturas, motor de intenciones en JavaScript puro, progreso leído desde `localStorage`, visor integrado sin recargas y planificador Pomodoro persistente.

## Estructura de archivos

- `index.html`: App Shell principal autocontenido (barra superior persistente con consola Pomodoro, asistente de arranque, tarjetas de progreso y visor integrado).
- `.nojekyll`: evita el procesamiento de Jekyll en GitHub Pages.
- `economia-politica.html`: Economía Política I.
- `sociologia.html`: Introducción a la Sociología.
- `psicologia-social.html`: Psicología Social.
- `ciencia-politica.html`: Ciencia Política (Instituciones Políticas y Estructuras de Decisión).
- `historia-social.html`: Historia Social (Historia Política y Social del Mundo Contemporáneo).

## Cómo reemplazar o actualizar una asignatura

1. Genera o exporta la guía interactiva autocontenida (`.html` único con estilos y scripts embebidos o con rutas relativas válidas en el mismo nivel).
2. Sustituye el archivo correspondiente en la raíz de esta carpeta conservando **exactamente** uno de estos nombres:
   - `economia-politica.html`
   - `sociologia.html`
   - `psicologia-social.html`
   - `ciencia-politica.html`
   - `historia-social.html`
3. Las tarjetas de inicio de `index.html` detectan automáticamente el progreso guardado en `localStorage` bajo las claves `study_*` del mismo dominio (`reviewed`, `masteredCards`/`masteredFlashcards`, `practicedQuizIds`).
4. Sube los cambios con `git add . && git commit -m "Actualizar apuntes" && git push`.

## Publicar en GitHub Pages

1. Crea un repositorio vacío en GitHub (sin `README`, `.gitignore` ni licencia).
2. Conecta esta carpeta local y sube la rama `main`:
   ```bash
   git remote add origin https://github.com/<tu-usuario>/<tu-repositorio>.git
   git branch -M main
   git push -u origin main
   ```
3. En GitHub, abre **Settings > Pages**.
4. En **Build and deployment > Source**, elige **Deploy from a branch**.
5. Selecciona la rama **`main`** y la carpeta **`/ (root)`**, y pulsa **Save**. En unos segundos la web quedará publicada en `https://<tu-usuario>.github.io/<tu-repositorio>/`.
