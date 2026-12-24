# Centro Del Comercio e Industrias de Zárate

Sitio institucional de una entidad civil sin fines de lucro (Zárate, Buenos Aires, Argentina). Sitio estático hecho con **Astro**, en español (`lang="es"`).

## Comandos

- `npm run dev` — servidor local con recarga
- `npm run build` — genera `dist/`
- `npm run preview` — sirve `dist/` para revisar el build

## Estructura

- `src/pages/index.astro` — página única; compone las secciones
- `src/layouts/Layout.astro` — `<head>`, fuentes, CSS global y script
- `src/components/` — una sección por componente (`Nav`, `Hero`, `Nosotros`, `QueHacemos`, `Espacios`, `Redes`, `Footer`; desactivados: `Servicios`, `Asociate`). `Flotantes` (WhatsApp y volver arriba) lo pone `Layout.astro`
- `src/data/contacto.js` — WhatsApp (número con código de país, ej. `5493487123456`), email, dirección, horario y teléfono. Mientras sean `null` no se muestra nada; al completarlos aparecen solas las filas en Redes, el botón flotante de WhatsApp, los datos del footer y los datos estructurados.
- `src/data/espacios.js` — lista de espacios (nombre, logo, descripción, enlace); logos en `public/espacios/`. La descripción y la flecha de la fila aparecen solo si hay dato.
- `src/styles/global.css` — todos los estilos y variables `--color-*` en `:root`
- `src/scripts/main.js` — menú móvil (Escape / tocar fuera), sección activa en el menú, barra de progreso de lectura, botón volver arriba, scroll suave, formulario
- `public/` — solo lo que se publica: `favicon.png`, `apple-touch-icon.png`, `icon-512.png`, `og-image.png` (1200x630, vista previa al compartir), `logo-centro.webp` (hero), `logo-centro-chico.webp` (nav/footer) y `espacios/cjez.webp` (logo de la CJEZ).
- `fuentes/` — originales que NO se publican: `logo2.png` (logo del Centro, 1024 px) y `logo-centro.png` (recortado sin márgenes; base para regenerar los WebP, el favicon y `og-image.png`).

## Despliegue

Hosting en Hostinger (`cciz.com.ar`). Hostinger NO ejecuta el build: sube archivos tal cual.

1. Push a `main` → GitHub Actions (`.github/workflows/deploy.yml`) hace `npm ci && npm run build`.
2. La Action publica `dist/` en la rama **`deploy`** (force push; nunca editarla a mano).
3. Hostinger (hPanel → Avanzado → Git) está conectado a la rama `deploy` y despliega en `public_html` con implementación automática.

Nunca commitear `dist/` en `main`. Para publicar: push a `main` y esperar la Action.

## Convenciones

- Código y textos en español; HTML semántico.
- Colores solo vía variables CSS (`--color-*`), nunca hardcodeados en reglas. El borde de dientes del hero usa el SVG como máscara y toma el color de la variable.
- Mobile-first; breakpoint principal `max-width: 768px`.
- Tipografía: Archivo expandido, peso 700-800 (títulos, tono de cartel de comercio) y Newsreader (cuerpo).
- Identidad visual: azul petróleo y gris grafito; el rojo `#B01C22` queda solo en el logo, que no se modifica (al cliente el rojo en la página le recordaba a sangre y tránsito). Idea rectora: chapa esmaltada de comercio + engranaje del logo (plato blanco con el logo y borde de dientes en el hero). Evitar fondos crema, mayúsculas espaciadas y tarjetas idénticas.
- Los estilos de la barra principal van en `.nav-principal` (no usar el selector `nav` suelto: también hay un `<nav>` en el footer).
- Márgenes laterales siempre con `--gutter` para que todo quede alineado en la misma columna.
- Sin CSS ni JS inline: estilos en `global.css`, lógica en `main.js`.
- Secciones desactivadas se comentan o quedan como componente sin importar; no se borran.
- Placeholders con formato `[TEXTO_DESCRIPTIVO]`.
- Cada sección es autocontenida (su HTML en un componente, sus reglas de CSS agrupadas).

## Contenido

- Instagram: https://www.instagram.com/centrodelcomercio/ (@centrodelcomercio)
- X: https://x.com/cciz_oficial · YouTube: https://www.youtube.com/@CCIZ-Oficial
- Espacios del Centro (Mujeres, Gastronomía y Turismo, Digital) y la Cámara de Jóvenes Empresarios de Zárate (CJEZ, gestionada por fuera del Centro). Datos en `src/data/espacios.js`. Logos de Gastronomía y Turismo (sello postal con tenedor-torre, borravino) y Digital (lámpara en vivo con ecualizador, magenta): diseño propio en SVG (`public/espacios/*.svg`, solo símbolo; en `fuentes/logos-espacios/` están los SVG con y sin nombre y en `png/` los PNG, con las alternativas en `png/alternativas/`). El logo de Espacio Mujeres lo provee otra persona: hasta que llegue queda la marca provisoria de iniciales. Logo CJEZ en baja resolución: reemplazar si aparece uno mejor.
- No publicar información de gestiones anteriores (por ejemplo la Expo-Feria Zárate) por decisión del cliente.
- Desactivado y listo para activar: Servicios, sección Asociate (con su botón en el nav y "Quiero asociarme" en el hero), sello "Desde [AÑO]" del hero (confirmar año de fundación), email de contacto, formulario, botón "Contactanos" del hero, link "Servicios" del nav.

## Identidad de git

Los commits del repo usan `colombyago <colomboyago0@gmail.com>`. La PC de Yago tiene otra identidad global (`colomyago`), así que hay que pasarla en cada commit: `git -c user.name=colombyago -c user.email=colomboyago0@gmail.com commit ...`.

## Pendiente

Ver `ROADMAP.md` (datos que faltan del cliente, secciones listas para activar e ideas a futuro).

## Sistema de diseño

Idea rectora: **chapa esmaltada de comercio + engranaje del logo**. Sobrio, institucional, con carácter de cartel de local.

### Color (variables en `:root` de `global.css`)

| Variable | Valor | Uso |
|---|---|---|
| `--color-petroleo` | `#1E3A4A` | Hero, borde de dientes, sección Asociate, hover de Redes |
| `--color-acento` | `#1F5872` | Acento: botones, enlaces, foco, barra de progreso, volver arriba |
| `--color-acento-oscuro` | `#163E50` | Hover del acento |
| `--color-acento-claro` | `#8FBBD0` | Hover de enlaces sobre fondo oscuro |
| `--color-grafito` | `#2B2D30` | Redes, footer, marca provisoria de espacios |
| `--color-papel` | `#FBFBFA` | Fondo general (blanco apenas cálido, no crema) |
| `--color-chapa` | `#ECEDEE` | Fondos de sección alternos |
| `--color-tinta` | `#1D1D1F` | Texto |
| `--color-tinta-suave` | `#55575A` | Texto secundario |
| `--color-borde` / `--color-borde-oscuro` | tinta/papel al 14 % / 20 % | Líneas finas |
| `--color-papel-suave` | papel al 72 % | Texto secundario sobre fondo oscuro |

### Tipografía

- Títulos: **Archivo** peso 800, `font-stretch` 112 % (118 % en el título del hero). Tono de cartel.
- Cuerpo: **Newsreader** 400, 18 px, interlineado 1.65.
- Sin mayúsculas espaciadas ni etiquetas decorativas sobre los títulos.

### Layout

- Columna única de máximo 1440 px; todo se alinea con `--gutter` (5.5 rem mínimo, centra en pantallas anchas).
- Secciones con ~7 rem de padding vertical; en móvil (`max-width: 768px`) se reduce.
- Hero: plato blanco circular con el logo del Centro (centrado óptico: subido 2,5 % porque el ala pesa arriba), anillo de dientes que gira lento y borde de dientes de engranaje abajo. Entrada suave del texto y el plato.
- Qué hacemos: tres puntos numerados (01-03) con números grandes, texto tomado de lo que ya dice el sitio.
- Espacios: lista de filas (logo en recuadro blanco de 104 px + nombre + descripción opcional, línea de acento abajo), no tarjetas idénticas.
- Menú fijo con barra de progreso de lectura de 3 px en el borde inferior.
- Flotantes: WhatsApp a la derecha; volver arriba centrado abajo, al 60 % de opacidad (sólido al pasar el mouse, tocarlo o con foco). Más chicos en móvil.
- Todas las animaciones se apagan con `prefers-reduced-motion`.

### Logos de los espacios

Familia de marcas propias, distintas al logo del Centro (no copian su engranaje):

- **Gastronomía y Turismo**: sello postal dentado con tenedor-torre (el puente de Zárate hecho tenedor). Borravino `#8E2447`, tinta `#2A1018`, crema `#FFF1DC`.
- **Digital**: lámpara de "en vivo" con barras de ecualizador. Magenta `#E0267A`, fondo oscuro `#3A0E22`.
- **Jóvenes Empresarios (CJEZ)**: logo propio de la agrupación (`public/espacios/cjez.webp`). **Mujeres**: pendiente, lo provee otra persona.
- Cada logo tiene versión solo símbolo (la que usa la página) y con nombre ("ESPACIO" + nombre en Archivo). SVG en `fuentes/logos-espacios/`, PNG en `fuentes/logos-espacios/png/`.
- Los nombres de los SVG con texto llevan las letras convertidas a trazos (no dependen de la fuente).

### Reglas al tocar el diseño

- Nuevos colores: agregarlos como variable, no en la regla.
- El rojo es solo del logo: nunca usarlo en fondos, botones ni enlaces.
- Una sola acción en color de acento por pantalla; el resto en tinta, grafito o papel.
- Verificar siempre en celular (390 px), en el corte de 768 px y con el menú abierto.
