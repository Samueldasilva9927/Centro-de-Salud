# El lugar preferido para tu salud — sitio web

Página de una sola hoja para un centro de **kinesiología y nutrición** en
Catamarca. El objetivo es que la persona que entra **reserve su turno por
WhatsApp**: el formulario arma el mensaje y lo abre listo para enviar.

- Archivo: `index.html` (todo adentro: HTML + CSS + JavaScript, sin dependencias).
- Vistas: `vista-escritorio.png` y `vista-celular.png`.
- Publicado en: <https://samueldasilva9927.github.io/Centro-de-Salud/>
- No usa base de datos ni servidor: se puede publicar como archivo estático.

## Cómo verla

Doble clic en `index.html`, o desde esta carpeta:

```powershell
python -m http.server 8765
```

y abrir <http://127.0.0.1:8765/index.html>.

## Qué tiene

| Sección | Contenido |
|---|---|
| Inicio | Título, propuesta del centro, botón de WhatsApp y datos rápidos |
| Servicios | Kinesiología y nutrición, con lo que incluye cada uno |
| Equipo | Dos profesionales con matrícula y especialidad |
| Horarios | Tabla lun–sáb + estado **abierto/cerrado ahora** calculado en el navegador |
| Ubicación | Dirección, referencias y enlace a Google Maps |
| Reserva | Formulario que abre WhatsApp con nombre, servicio, día, franja y comentario |

## Datos de ejemplo — reemplazar antes de publicar

| Dato | Valor actual | Dónde se cambia |
|---|---|---|
| WhatsApp | `5493834000000` | `CONFIG.whatsapp` en el `<script>` del final |
| Dirección | Av. Güemes 245, Catamarca | buscar `Av. Güemes 245` (3 lugares) |
| Correo | hola@centrobienestar.com.ar | buscar ese texto (2 lugares) |
| Instagram | @centrobienestar.cat | buscar ese texto |
| Equipo | Lic. Martina Aguirre (MP 1234), Lic. Tomás Ferreyra (MP 5678) | sección `#equipo` |
| Horarios | Lun a vie 8–20, sáb 8–13 | tabla `#tabla-horarios` **y** `CONFIG.horarios` |

El número de WhatsApp va **sin 0, sin 15 y sin espacios**: `54` + `9` + área
(`383`) + número. Ejemplo: `5493834123456`.

Al cambiar horarios hay que tocar los dos lugares (la tabla visible y
`CONFIG.horarios`, que alimenta el cartel de abierto/cerrado y la fila
resaltada del día de hoy).

## Publicar

Opciones simples, todas gratis para un sitio estático:

1. **GitHub Pages**: subir la carpeta a un repositorio, *Settings → Pages →
   Deploy from a branch*, rama `main`, carpeta `/root`.
2. **Netlify**: arrastrar la carpeta en <https://app.netlify.com/drop>.
3. **Cloudflare Pages**: conectar el repositorio y publicar sin build.

Conviene comprar un dominio propio (por ejemplo `centrobienestar.com.ar`) y
apuntarlo al hosting elegido.

## Decisiones de esta versión

- **Sin fotos por ahora.** El servicio de imágenes con IA falló por credenciales,
  así que la portada usa una ilustración SVG dibujada a mano (liviana, sin
  archivos externos). Si conseguís fotos reales del lugar, reemplazá el bloque
  `.hero-art` por `<img src="fotos/recepcion.jpg" alt="Recepción del centro">`.
- **Sin librerías.** No hay Google Fonts, Bootstrap ni jQuery: carga instantánea
  y funciona sin conexión una vez abierta.
- **El mensaje no se guarda.** El formulario no envía datos a ningún servidor:
  solo arma el texto y abre WhatsApp, así no hay que gestionar privacidad ni
  base de datos.
- **Accesibilidad**: un solo `h1`, etiquetas asociadas a cada campo, errores con
  `aria-invalid` y avisos `aria-live`, foco visible, enlace «Saltar al contenido»
  y respeto por `prefers-reduced-motion`.

## Verificación hecha

- 0 errores de consola.
- Sin desborde horizontal en 320, 375, 414, 680, 768, 900, 1024 y 1360 px.
- Formulario probado: envío vacío y fecha pasada muestran error; envío válido
  arma `https://wa.me/5493834000000?text=...` con el mensaje completo.
- Contraste de todos los pares de texto por encima de 4.5:1 (WCAG AA).
