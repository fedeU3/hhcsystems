# CLAUDE.md

Web institucional de **HHC Systems**: empresa de sistemas de gestión, integración de datos, automatización de procesos y soluciones tecnológicas a medida. Su eje conceptual es el pensamiento en sistemas (Systems Thinking).

## Archivos

- `index.html`: la página completa en un solo archivo (HTML + CSS + JS inline, sin build ni dependencias salvo Google Fonts).
- `assets/hhc-logo.png`: logo completo (símbolo + "HHC SYSTEMS") con fondo transparente. Sale del original `Logotipo tecnológico HHC Systems.png`: recortado y con el negro convertido en transparencia, sin redibujar.
- `assets/hhc-mark.png`: solo el símbolo. Se usa como favicon y en el núcleo del diagrama del hero.
- `index.md`: el contenido de la página en texto plano. Es la referencia para los textos: si cambia un texto, actualizar los dos archivos.
- `.github/workflows/pages.yml`: publica `index.html` y `assets/` en GitHub Pages en cada push a `main`.

## Decisiones tomadas

- Formato: landing de una sola página con scroll. Secciones: Hero, Filosofía (4 principios), Soluciones (4 áreas), Cómo trabajamos (5 etapas en ciclo + Quiénes somos), Contacto, Footer.
- Estilo: oscuro corporativo y minimalista. Negro profundo (`--bg`), azul eléctrico de la marca (`--blue` #0072f7; `--blue-hi` para texto, `--blue-btn` para botones), blanco (`--ink`) y gris azulado (`--mut`). Tipografía Archivo y monoespaciada del sistema para etiquetas. Solo modo oscuro.
- Motivo visual: líneas que convergen en un núcleo, como pistas de un chip. Está en el diagrama del hero y como mucho aparece sutil en otros lugares: no repetirlo.
- Animaciones discretas (pulsos del hero, aparición al hacer scroll), desactivadas con `prefers-reduced-motion`.
- Idioma: español rioplatense (voseo: "contanos", "conocé").
- No inventar clientes, casos de éxito, testimonios, métricas, experiencia ni certificaciones.
- Sin numeración en los títulos de sección ni en las tarjetas de soluciones (solo quedan los números de las 5 etapas de la metodología). Soluciones lleva solo el título "Nuestras soluciones" y las tarjetas, sin bajada.
- Los 4 diagramas de Filosofía están animados en bucle (clases `dg-a`…`dg-d`); arrancan al entrar en pantalla y se desactivan con `prefers-reduced-motion`.
- Las etapas de "Cómo trabajamos" se describen con 2-3 puntos breves (`.pts`), no con frases.
- "Quiénes somos" va dentro de "Cómo trabajamos" (`#equipo`): Alejandro Saravia (Analista de datos · Desarrollador de sistemas de gestión de datos), Federico Huespe (Ingeniero en sistemas · Desarrollador de sistemas de gestión interna), Santiago Grau (Desarrollador de sistemas de gestión · Programador de agentes de gestión con IA).

## Contacto y formulario

Al principio del `<script>` de `index.html`:

- `WHATSAPP_NUMBER` (`+5493812075235`): número que recibe las consultas del formulario.
- `SITE.email` (`hhcdevsystems@gmail.com`) y `SITE.phone` (`+54 9 381 207-5235`): se muestran en Contacto y en el footer. Si un campo vale `null`, aparece como marcador pendiente (`.ph`). LinkedIn se quitó.
- El formulario no tiene backend: valida nombre, email (formato incluido) y mensaje, muestra los errores debajo de cada campo (`.field-error`, `aria-invalid`) y abre `https://wa.me/<número>?text=...` con el mensaje armado y codificado con `encodeURIComponent`. La línea de Empresa se omite si está vacía. Lo escrito se guarda en `localStorage` (`hhc-contacto`) para conservarlo si el usuario vuelve.
## Cómo editar

- El diagrama del hero se genera en `buildHero()` a partir de arrays (entradas, salidas y rutas).
- Los diagramas de los principios y los íconos de las soluciones son SVG inline en el HTML.
- Verificación visual: Edge headless (`msedge --headless=new --screenshot`). En Windows no baja de unos 500px de ancho: para probar mobile, cargar la página dentro de un iframe de 390px.
