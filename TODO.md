# TODOVIEJA 2026 · Pendiente

Web: https://claraynico.com/todovieja2026/ (versión visible abajo a la derecha)

## Pendiente
- [x] **v2.0 (1-ene-2027)**: versión final tras la fiesta, con la frase de gracias definitiva.
- [x] v1.75: miniatura para compartir con "¡Gracias por todo!" (`og-gracias.png`, texto dentro del cuadrado central, que es lo que recorta WhatsApp) y descripción nueva. `og.png` es la de la invitación.
- [x] **v1.74 (1-ene-2027): fin de la partida.** Fuera "Confirma asistencia" (botón, bocadillo, sección y `rsvpUrl`). Pantalla final de agradecimiento (`<dialog id="fin">`, logros en `CONFIG.logros`): sale al entrar y al pulsar el bocadillo "¡Un millón de gracias!"; con un enlace directo a una sección (`#menu`, `#bitacora`...) no sale. El botón principal es ahora "Sube tus fotos", en verde y con "¡NUEVO!", y abre Fotos.
- [x] **Menú** relleno (v1.28): `CONFIG.menu` en `todovieja2026/index.html`, en pestañas Aperitivo / Comida / Cena con niveles de videojuego e iconos pixel. En ordenador se abre al pasar el ratón por "Menú". Postres (v1.29): bizcocho de chocolate de Clara en la comida y tarta de queso de Toti en la cena. v1.46: lomo ibérico en el Nivel 1 del Aperitivo; v1.47: se llama "Lomo ibérico de Esther y Javi". Chuches (v1.30): línea "Power-up" bajo el menú, en todas las pestañas (`CONFIG.powerup`). Atajos (v1.41): pulsar Aperitivo, Comida, Tardeo o Cena en "Súmate cuando quieras" abre el Menú en esa pestaña (Uvas y Fiesta no tienen menú). v1.42: esas cuatro fases van resaltadas (nombre en morado y marco amarillo pixel que parpadea en cadena). v1.43: sin subrayado, solo el color. v1.44: Uvas abre la votación de canal y Fiesta abre la Playlist (las seis fases parpadean).
- [x] **Carta de cócteles (tardeo)** (v1.49): pestaña "Cócteles" con 7 copas en pixel art (Ondarito, Espresso Martini, Limonada Cha Cha Cha, Campari Spritz, Aperol Spritz, Gin Tonic, Combinados). Al pulsar una sale su ficha con escena animada, texto, stats y poder. Textos en `CONFIG.menu` → `cocteles`; dibujos en `TRAGO`, `VASO`, `copa()` y `escena()`. Etiqueta "¡NUEVO!" en Menú, en la pestaña y en la fase Tardeo: para quitarla, borrar `nuevo:true` y la línea que la añade al botón Menú.
- [x] v1.50: Negroni añadido (8 copas); Ondarito con su receta (corregida en v1.52: vermú, mezcal, twist de limón y aceituna, a veces pepinillos; ginebra, Campari y vermú a partes iguales es el Negroni); Ondarito y Limonada Cha Cha Cha son los dos cócteles de la casa (`firma:true`).
- [x] v1.53: Ondarito y Limonada Cha Cha Cha marcados como copa de bienvenida (`bienvenida:true`), además de "De la casa".
- [x] v1.56: Ondarito sin pepinillos (vermú, mezcal 400 Conejos, twist de limón y aceituna); los pepinillos al estilo Dua Lipa van en el Negroni, que es como se sirve en Palma 42. Un stat mayor que 5 sale como "x400".
- [x] v1.57: Ondarito con tono serio y el origen real del nombre 400 Conejos (Centzon Totochtin). Por respeto al mezcal, sin bromas en esta ficha.
- [x] v1.58 (29-dic): **fichas de los 25 platos** (Aperitivo, Comida y Cena). El menú pasa de lista a baldosas que se pulsan; cada una abre su ficha con escena animada, texto, stats, ingredientes y avisos de pescado, marisco, gluten, carne y huevo. Textos y avisos en `CONFIG.fichas`; dibujos en `PLATO`, `BOCADO` y `escenaPlato()`. La tortilla es el "Plato insignia del chef" (`insignia:true`).
- [x] v1.59 (29-dic): tortilla en capas, ensaladilla en corteza envolvente con la catedral de Salamanca, tomate Raf, avisos corregidos y etiqueta "¡NUEVO!" también en Aperitivo, Comida y Cena (`nuevo:true`).
- [ ] **Avisos de alérgenos**: los que siguen en `"?"` están sin confirmar. La tabla buena es `alergenos.md` del repo todovieja2026-catering: al confirmar algo allí, cambiarlo aquí en `avisos` y `nota`.
- [ ] Cócteles: confirmar qué lleva la Limonada Cha Cha Cha.
- [ ] Playlist de la tarde (cocktail): la hace Nico, no va en la web.
- [ ] Revisar que el enlace de invitación de Spotify sigue vigente cerca de la fiesta. v1.48 (25-dic): enlace de invitación renovado porque había caducado (`CONFIG.spotifyInvite`).
- [ ] **Votación de las uvas** (v1.44): sección `uvas` con `CONFIG.uvas` (La 1, Antena 3/laSexta, Telecinco/Cuatro, Telemadrid, Zapping). Cada voto sube un PNG de `px`x3 píxeles a Cloudinary (v1.45: el preset fuerza la etiqueta todovieja2026, así que el canal va en el ancho `px`); se cuentan en la lista de fotos y la galería las ignora. Los 4 votos de prueba de 2x2 del 18-dic no cuentan. Se puede votar varias veces (a propósito). Comprobar en la web real que el voto se guarda. Para reiniciar, borrar en Cloudinary las imágenes de 3 px de alto.
- [x] Menú "Bitácora" renombrado a **Fotos** (v1.44).
- [x] Bitácora conectada a Cloudinary (nube zwyod1yq, preset todovieja2026). Las fotos se borran desde el panel de Cloudinary.

## Hecho (v1.13–v1.16)
- [x] Canción de fondo con botón SOUND ON! (musica.mp3).
- [x] "Confirma asistencia" más visible: bocadillo amarillo con "!" y botón naranja bajo la fecha.
- [x] Fases: aperitivo (14h) → comida → tardeo → cena → uvas (00h) → fiesta.
- [x] Sección **Bitácora** ("Cuaderno de bitácora") para subir y ver fotos; pendiente de conectar con Cloudinary.

## Hecho (v1.12)
- [x] "Clara y Nico presentan" encima del título.
- [x] Fecha más clara: "31 DIC · DESDE LAS 14H!".
- [x] "Súmate cuando quieras": aperitivo (14h) → sobremesa → cena → uvas (00h) → fiesta.
- [x] El panel de inventario solo aparece al pinchar las opciones del menú (idea de Clara); cada opción enseña su contenido dentro del panel.
- [x] Opción **Menú** con "Coming soon..." y sitio para el menú.
- [x] Una sola playlist (la de la noche, colaborativa); la de la tarde la ponemos nosotros.
- [x] Invitación a hacer de DJ (en Playlist).

## Hecho antes
- [x] Dominio claraynico.com en GitHub Pages con HTTPS.
- [x] Escena pixel art basada en el flyer (capibaras, setas, cueva, Laika, gallina, Clara y Nico).
- [x] Mapa, instrucciones (sólo hielo), confirmar asistencia ("Contacta con Clara y Nico").
- [x] Miniatura para compartir por WhatsApp (todovieja2026/og.png).
