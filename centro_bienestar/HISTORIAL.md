# HISTORIAL — centro_bienestar

## 2026-12-01 — Página web del centro de kinesiología y nutrición

- **Pedimos:** Una página para el negocio. Antes de construirla, preguntas de a
  una. El brief que salió de esas preguntas: rubro salud/bienestar, consultorio;
  nombre de fantasía «Centro Bienestar»; servicios de kinesiología y nutrición;
  objetivo principal reservar turno por WhatsApp; dirección, WhatsApp, correo e
  Instagram de ejemplo; horarios lun a vie 8–20 y sáb 8–13; estilo natural y
  sereno (verde salvia); imágenes generadas con IA; una sola página.
- **Hicimos:**
  - Creé la carpeta `centro_bienestar/` con `index.html` autocontenido (HTML,
    CSS y JS en un solo archivo, sin librerías ni fuentes externas).
  - Secciones: inicio, servicios (kinesiología y nutrición), equipo (dos
    profesionales con matrícula de ejemplo), horarios con cartel de
    **abierto/cerrado ahora**, ubicación con enlace a Google Maps, formulario de
    reserva y pie con contacto.
  - El formulario valida nombre y fecha, y arma el mensaje de WhatsApp con
    nombre, servicio, día y franja; los enlaces «consultar por…» preseleccionan
    el servicio. Todos los botones de WhatsApp salen de `CONFIG.whatsapp`.
  - Las 3 imágenes con IA fallaron por credenciales del servicio. Como
    reemplazo dibujé una ilustración SVG en la portada (sin archivos externos) y
    dejé anotado en el `README` cómo cambiarla por fotos reales.
  - Verifiqué en el navegador: 0 errores de consola, sin desborde horizontal en
    ocho anchos (320 a 1360 px), formulario probado en sus tres casos (vacío,
    fecha pasada, envío válido con URL de WhatsApp correcta) y contraste AA en
    todos los pares de texto. Saqué `vista-escritorio.png` y `vista-celular.png`.
  - Dejé `README.md` con los datos a reemplazar, dónde cambiar cada uno y cómo
    publicar el sitio.
- **Falta:** Reemplazar los datos de ejemplo (WhatsApp, dirección, correo,
  Instagram, nombres y matrículas del equipo) y, si hay, sumar fotos reales del
  lugar. Después, publicarlo.
