# HISTORIAL_REPO — tareas del repositorio

> Registro de las tareas hechas sobre este repositorio. El `HISTORIAL.md` de la
> raíz pertenece al sitio web (Centro Bienestar).

## 2026-11-26 — Clonar `mi-primer-repositorio` con usuario y correo dados

- **Pedimos:** Instalar Git (si faltaba) y clonar
  `https://github.com/Samueldasilva9927/mi-primer-repositorio.git` en
  `C:\IAGenerativa\Clase06_Ejercicio28`, configurando el usuario
  `Samueldasilva9927` y el correo `esamueldasilva9@gmail.com` del punto a.
  En el pedido original esos dos datos estaban como marcadores
  (`PONÉ ACÁ TU USUARIO DEL PUNTO a` / `PONÉ ACÁ TU CORREO DEL PUNTO a`); se
  pidieron los valores reales y el usuario los confirmó.
- **Hicimos:** Verifiqué que Git no estaba instalado y lo instalé con
  `winget install --id Git.Git` (versión 2.56.1). Configuré
  `git config --global user.name` y `user.email` con los datos recibidos y
  cloné el repo en la carpeta pedida. Verificación: `origin` apunta a la URL
  indicada, rama `main` sin cambios locales, último commit
  `af244d7` de Samueldasilva9927 <esamueldasilva9@gmail.com>, contenido
  `README.md` (23 bytes) más `.git/`.
- **Falta:** Nada.

## 2026-11-26 — Configurar Git localmente en el repositorio

- **Pedimos:** Configurar Git dentro de la carpeta del repositorio con el
  nombre `samueldasilva9927` y el correo `esamueldasilva9@gmail.com`.
- **Hicimos:** Ejecuté `git config --local user.name 'samueldasilva9927'` y
  `git config --local user.email 'esamueldasilva9@gmail.com'` dentro de
  `C:\IAGenerativa\Clase06_Ejercicio28`. Verifiqué con `git config --local
  --list` y con `git config user.name` / `user.email`: ambos devuelven los
  valores pedidos (la configuración local tiene prioridad sobre la global,
  que tenía el nombre con mayúscula inicial). El `status` sigue en `main`
  sincronizada con `origin/main`; el único archivo sin seguimiento es este
  `HISTORIAL.md`, creado por la regla del workspace.
- **Falta:** Nada.

## 2026-11-26 — Guardar las reglas de Git en AGENTS.md

- **Pedimos:** Dejar en `AGENTS.md` de esta carpeta las acciones ante tres
  frases: «subí los cambios» → commit con mensaje descriptivo y push;
  «bajá los cambios» → `git pull`; «guardá una versión» → solo commit.
  Siempre sobre el repositorio de esta carpeta.
- **Hicimos:** Creé `AGENTS.md` en la raíz del repo con una tabla de frases
  disparadoras, la indicación de trabajar siempre en
  `C:\IAGenerativa\Clase06_Ejercicio28`, y notas sobre revisar `git status`,
  mensajes de commit concretos y avisar si no hay cambios. No hice commit ni
  push: el pedido fue solo guardar las instrucciones.
- **Falta:** Nada.

## 2026-11-26 — Word con los datos personales

- **Pedimos:** Crear en la carpeta del repositorio un archivo Word con
  nombre Samuel da silva, DNI 43331509, correo electrónico y usuario
  `samueldasilva9927`.
- **Hicimos:** Dejé `crear_datos_word.py` (con `python-docx`) y generé
  `mis_datos.docx`: título «Mis datos» y una tabla de 4 filas con las etiquetas
  en negrita. Verifiqué releyendo el documento que las 4 celdas tengan los
  valores correctos. El correo se escribió `esamueldasilva9@gmail.com` (con
  `@`, tal como se confirmó en el punto a); en el pedido llegó sin la `@`.
  No se hizo commit ni push.
- **Falta:** Confirmar si se quiere el correo exactamente como se escribió en
  el pedido (sin `@`), en cuyo caso se corrige el documento.

## 2026-11-26 — Subir los cambios al repositorio

- **Pedimos:** «subí los cambios al repositorio». Según `AGENTS.md`, eso implica
  commit con mensaje que explique el cambio y luego push.
- **Hicimos:** Revisé `git status` (4 archivos nuevos: `AGENTS.md`,
  `HISTORIAL.md`, `crear_datos_word.py`, `mis_datos.docx`), hice
  `git add` + `git commit -m 'Agrega reglas de Git, documento con datos
  personales e historial de tareas'` (commit `e815e56`) y
  `git push origin main`: `af244d7..e815e56  main -> main`. Después agregué
  esta entrada al historial y la subí en un commit de registro.
- **Falta:** Nada.

## 2026-11-26 — Ampliar el Word con carrera, domicilio y provincia

- **Pedimos:** Agregar al Word los datos carrera `contador publico`, domicilio
  `alpatauca 1810` y provincia `catamarca`.
- **Hicimos:** Actualicé la lista `DATOS` en `crear_datos_word.py` y regeneré
  `mis_datos.docx`, que ahora tiene 7 filas. Verifiqué por relectura que las
  7 celdas muestren los valores pedidos, respetando la escritura literal del
  usuario (sin tildes ni mayúsculas corregidas). No se hizo commit ni push.
- **Falta:** Nada.

## 2026-11-26 — Actualizar el repositorio con los cambios del Word

- **Pedimos:** «actualiza el repositorio»: bajar posibles cambios remotos y
  subir los cambios locales pendientes del documento.
- **Hicimos:** `git pull origin main` indicó «Already up to date». Commiteé
  `crear_datos_word.py`, `mis_datos.docx` y este historial con un mensaje que
  describe el cambio, y luego hice push a `origin/main`.
- **Falta:** Nada.

## 2026-12-01 — Subir la página web y corregir la ruta en `AGENTS.md`

- **Pedimos:** «subí los cambios al repositorio», después de elegir que se
  suban las dos cosas: la página web nueva y el arreglo de la ruta en
  `AGENTS.md`.
- **Hicimos:** Copié `centro_bienestar/` (índice, `README.md`, `HISTORIAL.md` y
  las dos vistas PNG) desde el workspace al repositorio y actualicé `AGENTS.md`,
  que seguía apuntando a `C:\IAGenerativa\Clase06_Ejercicio28`, carpeta que se
  borró al clonar el repo en `mi-primer-repositorio`. Revisé `git status`,
  commiteé con mensaje descriptivo (`f01ce6e`) y ejecuté `git push origin main`
  (`91dfa8c..f01ce6e`). Verifiqué con `git rev-parse` que `HEAD` y `origin/main`
  quedaron en el mismo commit.
- **Falta:** Publicar la página (por ejemplo con GitHub Pages) y reemplazar los
  datos de ejemplo del sitio: WhatsApp, dirección, correo, Instagram y equipo.

## 2026-12-01 — Mover el sitio a la raíz y conservar el historial de tareas

- **Pedimos:** «actualizar los datos en el repositorio». Al revisar, la carpeta
  `centro_bienestar/` ya no estaba en el repo: sus archivos se habían movido a
  la raíz y `README.md` / `HISTORIAL.md` habían sido reemplazados por los del
  sitio. Se eligió subir el repositorio así, rescatando el historial anterior.
- **Hicimos:** Guardé el historial previo como `HISTORIAL_REPO.md`, con el
  título adaptado y una aclaración de que `HISTORIAL.md` es el del sitio.
  Actualicé `AGENTS.md` para que las próximas tareas se registren en
  `HISTORIAL_REPO.md`. Agregué esta entrada, revisé `git status` y subí todo a
  `origin/main`. El sitio queda en la raíz del repositorio: `index.html`,
  `vista-escritorio.png`, `vista-celular.png` y `README.md`.
- **Falta:** Activar GitHub Pages apuntando a la raíz y reemplazar los datos de
  ejemplo del sitio (WhatsApp, dirección, correo, Instagram y equipo).

## 2026-12-01 — Cambiar el nombre del sitio

- **Pedimos:** En la página, cambiar «Centro Bienestar» por «El lugar preferido
  para tu salud».
- **Hicimos:** Actualicé título, meta descripción, datos para redes, JSON-LD,
  encabezado, pie, copyright y los mensajes de WhatsApp; la portada quedó con el
  nombre entre comillas angulares. Copié desde `centro_bienestar/` el
  `index.html`, `README.md`, `HISTORIAL.md` y las dos capturas nuevas a la raíz
  del repositorio. Verifiqué en el navegador: 0 errores de consola, sin desborde
  de 320 a 1360 px y el encabezado en una línea desde 375 px.
- **Falta:** Confirmar el correo, el dominio y el Instagram (siguen como
  `centrobienestar`) y subir estos cambios.

## 2026-12-01 — Repositorio renombrado a `Centro-de-Salud`

- **Pedimos:** Tomar `https://github.com/Samueldasilva9927/Centro-de-Salud.git`
  como el nuevo dominio del proyecto y que la carpeta local coincida.
- **Hicimos:** Verifiqué que la URL nueva devuelve el mismo commit `f5eb4aa` que
  la anterior (GitHub redirige el nombre viejo), así que es el mismo repositorio
  renombrado. Cambié el `origin` con `git remote set-url`, renombré la carpeta
  local `mi-primer-repositorio` a `Centro-de-Salud` y actualicé las rutas en
  `AGENTS.md`. Confirmé `main` sincronizada con `origin/main` y sin cambios
  pendientes.
- **Falta:** Activar GitHub Pages en el repo nuevo; el sitio quedaría en
  `https://samueldasilva9927.github.io/Centro-de-Salud/`.

## 2026-12-01 — Publicar el sitio con GitHub Pages

- **Pedimos:** «activala vos» (activar la publicación de la página).
- **Hicimos:** Sin `gh` instalado, usé la credencial guardada por Git Credential
  Manager para llamar a la API de GitHub: comprobé que Pages no existía
  (HTTP 404) y lo creé con `POST /repos/.../pages` desde la rama `main`, ruta
  `/`. El primer build tardó unos 40 segundos; verifiqué con el navegador la URL
  publicada: responde 200, título y marca correctos, estilos aplicados, 0 errores
  de consola y sin desborde horizontal a 375 px. Agregué la URL al `README`.
- **Falta:** Reemplazar los datos de ejemplo (WhatsApp, dirección, correo,
  Instagram y equipo) por los reales y, si se quiere, sumar un dominio propio.
