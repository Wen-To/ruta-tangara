# Ruta Tángara

Sitio web de un cliente ficticio que organiza salidas de avistamiento de aves cerca de Bogotá.
Proyecto académico de la asignatura **Electiva I – Diseño de aplicaciones web I** (Corporación Universitaria Iberoamericana).

Autoras: Wendy Jelitza Torres Jimenez y Sofi Yanina Chilatra Tapiero.

## Páginas

| Archivo | Contenido |
|---|---|
| `index.html` | Inicio: ecosistemas, próximas salidas, calendario y video |
| `salidas.html` | Listado con filtro por nivel y orden |
| `salida.html?id=...` | Ficha de cada salida (galería, pestañas, canto del ave) |
| `guias.html` | Equipo, compromisos y código de conducta |
| `inscripcion.html` | Formulario con validación y cálculo del total |
| `confirmacion.html` | Número de inscripción y resumen |
| `contacto.html` | Canales, mapa, horario y preguntas frecuentes |
| `glosario.html` | Términos técnicos explicados |
| `proyecto.html` | Video de la creación del sitio y créditos |

## Estructura

- `css/estilos.css`: todos los estilos (variables de color en `:root`).
- `js/datos.js`: datos de las seis salidas.
- `js/app.js`: interacción del sitio. La constante `VIDEO_PROYECTO`, al inicio, guarda el enlace de YouTube del video.
- `img/`: ilustraciones SVG propias y capturas.
- `media/`: videos ilustrativos (MP4).
- `fonts/`: fuentes Lora y Poppins (licencia SIL OFL 1.1).

## Versión 1.1 (diciembre de 2026) · Etapa de metodología ágil

Trabajo organizado con Scrumban (tablero Kanban, historias de usuario, reuniones diarias y pruebas con usuarios). Las incidencias se registran en [GitHub Issues](https://github.com/wen-to/ruta-tangara/issues).

Nuevas funciones:
- Opciones de lectura en todas las páginas: tamaño del texto (A, A+, A++) y alto contraste, guardadas en el navegador.
- Las salidas con fecha pasada se marcan como «Realizada» y no admiten inscripción.
- Botón «Agregar a mi calendario» en la confirmación (archivo `.ics`).
- Enlace «Reportar un error del sitio» en el pie de página y en las preguntas frecuentes de Contacto.

Incidencias corregidas:
1. Tablas con desplazamiento horizontal sin acceso por teclado (WCAG 2.1.1).
2. Salto de encabezados h1 → h3 en `salidas.html` (WCAG 1.3.1).
3. Desbordamiento horizontal de `proyecto.html` a 320 px (WCAG 1.4.10).
4. Pestaña «Aves que se pueden ver» oculta en el celular.
5. Salidas pasadas mostradas como próximas.

Para probar las salidas realizadas sin esperar a la fecha, se puede agregar `?hoy=2026-12-14` a la dirección de `index.html`, `salidas.html`, `salida.html` o `inscripcion.html`.

Ruta Tángara es un negocio ficticio: fechas, precios, guías y datos de contacto son ilustrativos. Los lugares, las aves, los datos de conservación y las grabaciones (xeno-canto) son reales y se citan en el sitio.
