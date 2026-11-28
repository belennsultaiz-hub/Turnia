# Bitácora de Turnia

## 14/11/2026 – Primera versión (formato para mostrar)
- Nombre provisorio: **Turnia**. Rubro inicial: estética.
- Precios estimativos según el mercado (nov/2026: AgendaPro desde $13.900, Turnito $12.000 a $42.000, Gendu $14.400):
  Profesional $12.900 · Centro (hasta 5) $24.900 · Centro Plus (hasta 15) $39.900. 14 días gratis.
- Proyecto de Supabase nuevo `turnia` con tablas, seguridad por centro y un centro de ejemplo (Estética Aurora, slug `demo`).
- App: landing, página pública de reservas, página del turno (confirmar/cancelar) y panel completo.
- La seña es editable por servicio desde el panel; por ahora se marca a mano como pagada.

- Centro de ejemplo más completo: 18 servicios ficticios en Uñas, Depilación definitiva, Faciales, Cejas y pestañas y Corporales (`seed_demo_v2.sql`). Portada de color y filtro por categoría en la página del centro.

- Belén creó el repo `Turnia` en GitHub; subimos el código y lo conectamos a Cloudflare (worker `turnia`, se publica solo con cada push a `main`).

- Publicado en https://turnia.decobazar.workers.dev (probado de punta a punta: reserva, página del turno y panel).
- Turnos y clientas ficticios en el centro de ejemplo para que el panel tenga movimiento (`seed_demo_turnos.sql`; fechas relativas a hoy, volver a correrlo para "refrescarlos").


## 14/11/2026 – Página del centro más linda
- Diseño en tonos pastel (Playfair Display + DM Sans): portada con foto, logo redondo, estrellas, botones a Instagram y WhatsApp, "Sobre nosotras".
- Servicios en tarjetas con foto grande (o emoji con color pastel si no hay foto), filtro por categoría y textos con más onda.
- Reseñas: carrusel en la página + formulario "Dejá tu reseña". Quedan pendientes hasta que el centro las publica (pestaña Reseñas del panel). Tabla `reviews`.
- Panel: subir foto de cada servicio, portada y logo desde el celu (bucket `fotos` de Supabase, cada centro en su carpeta).
- Centro de ejemplo con 18 fotos gratis de Pexels (licencia libre) guardadas en `public/demo/`, 5 reseñas de ejemplo.
  Unsplash no sirve desde acá (bloquea descargas automáticas); Pexels sí (`images.pexels.com/photos/<id>/pexels-photo-<id>.jpeg`).


## 14/11/2026 – Chat estilo WhatsApp y dirección sin DecoBazar
- Botón verde de WhatsApp abajo a la derecha en la página del centro. Abre un chat (con la estética de WhatsApp) donde una asistente
  ayuda a reservar: servicio → profesional → día → horario → nombre y WhatsApp → confirma y reserva. También muestra precios,
  dirección y pasa con una persona por WhatsApp real. La seña todavía no se cobra (falta Mercado Pago).
- Nueva dirección: https://turnia-turnos.pages.dev (la vieja con "decobazar" quedó apagada). `turnia.pages.dev` ya estaba tomado.


## 14/11/2026 – Lista de estéticas y mensajes de venta
- `marketing/contactos.html`: 14 centros de CABA y Zona Norte con WhatsApp público (sacado de su web o Instagram, con link a la fuente),
  botón que abre WhatsApp con el mensaje ya escrito y personalizado, y casilla "Ya le escribí".
- Mensajes: A (centro sin turnos online), B (ya usa turnos online), C (insistir a los 3 días), D (si dicen que sí: qué datos pedirles).
- Consejos: 10-15 por día, desde WhatsApp Business, 10-12 h o 15-18 h.


## 14/11/2026 – Página de prueba para Glow Alisados (Banfield)
- https://turnia-turnos.pages.dev/c/glow (el ejemplo /c/demo sigue igual). Armada con la info pública de su Instagram (@glowcentrodebelleza.ok):
  12 servicios con sus precios 2026, seña $10.000, dirección, 7 reseñas de Google (nombre + inicial), logo, portada del local y fotos de sus trabajos (`public/glow/`).
- Inventado (confirmar con ellas): duración de cada servicio, horario lun-sáb 9 a 19, una sola agenda "Equipo Glow". Kids sin foto (no usamos fotos de nenas).
- Arriba dice "Vista previa armada por Turnia para Glow · todavía no es su página oficial" (`centers.preview`), para que ninguna clienta real reserve creyendo que es oficial.
- El WhatsApp del centro puede ser número o link `wa.me/message/...` (`waUrl()` en tipos.ts).


## 14/11/2026 – Más contactos (Capital, Lomas de Zamora, Lanús) con el mensaje de Belén
- `marketing/contactos.html` ahora tiene 30 centros (16 nuevos): Capital "los más fuertes" (cadenas y centros con notas en revistas),
  Lomas de Zamora (5) y Lanús (4), además de los 14 de antes. Todos los botones usan el mensaje que escribió Belén.
- Belén quiere mandar desde WhatsApp común (no Business): el botón usa `whatsapp://send?phone=...&text=...` y abajo hay un link de respaldo `wa.me`.
- La lista y el mensaje se editan en `marketing/contactos.py` (correr `python3 contactos.py` para regenerar el HTML).
- No pude confirmar puntajes ni seguidores de la mayoría: "fuertes" = cadenas con varias sedes o con notas/reseñas publicadas.

- Tanda 3: +12 contactos (Villa Devoto, Recoleta, Banfield, Wilde, Quilmes, Monte Grande). Total 42. Los de la última tanda llevan etiqueta "nuevo" y además salen solos en `marketing/contactos_nuevos.html` (Belén pidió recibir solo los nuevos, sin repetir).


## 14/11/2026 – Mails de las estéticas
- `marketing/mails.html`: 13 de los 42 centros tienen mail publicado (los demás solo WhatsApp). Botón "Escribir mail" abre el correo
  con asunto "Turnos online para su centro 💗" y el mismo mensaje de Belén + firma. Lista de mails juntos para copiar. Se genera con `contactos.py` (lista `MAILS`).
- Se crearon los 13 mails como borradores en el Gmail de Belén (no se envió nada). Los 13 también están en la lista de WhatsApp.


## 16/11/2026 – Mails enviados
- Belén mandó los 13 mails desde Gmail (16/11, ~6:40 h) con el texto original, sin la frase del cotizador.
- Rebotó: info@isabelgrimoldi.com.ar (no existe) → contactarla por WhatsApp.
- La plantilla de mail en `contactos.py` ahora suma: "en su página también podemos sumar un cotizador...". Idea: usarla en el mail de seguimiento.


## 17/11/2026 – Primera respuesta: Oasis Estética (Quilmes)
- Oasis pidió información por WhatsApp. Servicios que ofrecen (de su mensaje automático): faciales, limpieza facial, plasma rico en plaquetas,
  masajes descontracturantes y reductores, Liposonix, Vela Slim, BodyBup, HIFU, corporales con aparatología, depilación definitiva.
- Le pasamos a Belén el mensaje con la info (precios estimativos, 14 días gratis) y la propuesta de armarles su página de prueba como la de Glow.

- Página de prueba de Oasis: https://turnia-turnos.pages.dev/c/oasis (vista previa). 11 servicios en Faciales, Corporales, Masajes y Depilación,
  con fotos de Pexels (`public/oasis/`) y su logo recortado del WhatsApp. Sin precios (no los mandaron): la página dice "Consultá precio"
  (`precio()` en tiempo.ts). Inventado: duraciones, horario lun-sáb 9-19, agenda "Equipo Oasis". Sin reseñas (no inventamos reseñas de un centro real).
- El token de la Management API de Supabase dejó de andar ("Invalid access token"). Oasis se cargó por la API REST con la service role (`.dev.vars`).


## 17/11/2026 – Recordatorios: qué es gratis y qué es pago
- Oasis preguntó por recordatorio automático. Gratis/incluido: mail automático (a armar con Brevo) + botón WhatsApp manual del panel.
  Pago: WhatsApp automático (API oficial de Meta). Tarifa "utilidad" Argentina ≈ US$ 0,026 por mensaje (rate card Meta oct/2026, según
  sleekflow/martechcost; Infobip cobra más). Una fuente en pesos: $37,68 por mensaje (abr/2026). Ej.: 200 recordatorios ≈ US$ 5,2/mes.
- Para WhatsApp automático hace falta: cuenta Meta Business verificada (CUIT/constancia ARCA), un número nuevo dedicado, app en
  developers.facebook.com, tarjeta para pagar a Meta, plantilla "recordatorio de turno" aprobada. Propuesta: un número de Turnia para todos los centros.

- PDF para los centros: `marketing/Turnia_recordatorios_de_turnos.pdf` (fuente `recordatorios.html`). Precios que definió Belén para el WhatsApp automático:
  hasta 200 mensajes $10.000/mes + $100.000 de configuración (única vez); hasta 400 mensajes $20.000/mes + $100.000 de configuración (corregido 17/11: los dos planes pagan configuración una sola vez; si pasan de 200 a 400 no se vuelve a pagar).
  El PDF (3 págs.) pide al centro: línea nueva exclusiva, ser monotributista/RI con CUIT y constancia ARCA, Facebook de la dueña para Meta Business,
  datos del negocio iguales a la constancia y una web (su página de Turnia). Los mensajes salen desde la línea del centro.
  A definir: quién paga a Meta (si la cuenta es del centro, Meta cobra a la tarjeta de esa cuenta).
  Incluido sin costo: recordatorio por mail + botón WhatsApp del panel.


## 28/11/2026 – Mail de seguimiento (sin enviar)
- Texto listo en `marketing/mail_seguimiento.txt` (recordatorios + cotizador + PDF adjunto) para los 12 del 16/11.
- No se pudo mandar: el conector de Gmail pide volver a iniciar sesión. Belén tiene que reconectarlo en claude.ai/customize/connectors
  y abrir una sesión nueva. Antes de mandar: revisar en Gmail quién contestó y preguntarle si borradores o envío directo.

## Pendiente
- Cobro de seña con Mercado Pago (cada centro conecta su cuenta).
- Recordatorios automáticos por mail (y más adelante WhatsApp automático).
- Armar el recordatorio automático por mail y la lista "Recordatorios de mañana" (el PDF ya lo ofrece como incluido).
- Mandar el mail de seguimiento (`marketing/mail_seguimiento.txt`) cuando Gmail esté reconectado. Si piden cotizador: armarlo dentro de Turnia.
- Oasis: cargar sus precios cuando los manden.
- Pedirle a Belén que renueve el token de Supabase en el entorno (la Management API da "Invalid access token").
- Glow: si les gusta, crear su usuaria del panel, sacar `preview` y confirmar duraciones/horarios.
- Ampliar la lista de estéticas si Belén pide más zonas (ya hay CABA, Zona Norte, Lomas, Lanús).
- Definir nombre y precios finales. Con el nombre final, comprar dominio propio (ej. .com.ar) y conectarlo.
- WhatsApp real automático (API oficial de Meta) para el bot y los recordatorios.
