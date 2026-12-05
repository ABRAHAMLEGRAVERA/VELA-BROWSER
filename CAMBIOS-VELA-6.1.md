# Vela 6.1 — rendimiento, capturador de vídeos y bloqueador

Base: VELA-6.0-FIXED3. **Sin compilar ni probar en iPad** (entorno sin Xcode). Verificado: llaves balanceadas, símbolos definidos, sintaxis de todo el JavaScript con Node, JSON válido.

## Rendimiento (tirones al escribir / cambiar de página)
- La interfaz se redibujaba entera por cada cambio de estado de la web (título, progreso, URL, botones atrás/adelante), incluso con el mismo valor. Ahora solo se publica lo que cambia de verdad, y el progreso en pasos del 5 %.
- Guardado de pestañas agrupado (0,7 s) en vez de escribir a disco en cada cambio de dirección (ChatGPT y YouTube la cambian constantemente). Al salir de la app se guarda al instante.
- El registro de diagnóstico ya no formatea y escribe 200 eventos en el hilo principal en cada navegación: se agrupa cada 1,5 s en segundo plano.
- Se quitó el polyfill de `requestIdleCallback` que añadí en 6.0: reportaba siempre 50 ms libres y empujaba a las webs a hacer trabajo pesado mientras escribías.
- El borrado de anuncios por CSS no se aplica en ChatGPT, OpenAI, Google ni GitHub (DOM enorme).
- YouTube: el filtrado de anuncios por datos del reproductor solo analiza `/player` y `/reel_item_watch` (analizar `/next` costaba 50-100 ms por navegación en un A8X).

## Botón Inicio
- Causa probable: al volver al inicio, eventos que la web antigua ya había puesto en cola volvían a escribir la URL y recargaban la página. Ahora se ignoran los eventos de WebViews ya liberados.
- Inicio siempre lleva a la pantalla de inicio de Vela (la URL personalizada solo afecta a pestañas nuevas). El botón vuelve a estar en la barra.

## Capturador de vídeos
- Detecta vídeo/audio de la página: `<video>`, `<audio>`, `<source>`, `og:video`, enlaces a archivos y el registro de recursos del navegador (también lo que carga hls.js). Sin enganchar fetch/XHR, sin coste por petición.
- Aparece en **Descargas > Vídeos y audio detectados en esta página** y el botón de descargas muestra cuántos hay.
- Archivos directos (mp4, webm, m4v, mov, mp3, m4a...): descarga normal multihilo con tus cookies.
- **HLS (m3u8)**: se descargan los fragmentos y se unen. Elige la mejor calidad. MPEG-TS se guarda como `.ts` (se abre con VLC/Infuse); fMP4 como `.mp4`.
- No soportado (con mensaje claro): vídeo cifrado o con DRM, emisiones en directo y flujos `blob:`/MSE. YouTube y los servicios de streaming con DRM se excluyen a propósito.

## Bloqueador
- `ad_domains.txt` solo alimentaba el filtro de navegación. Ahora genera reglas reales de WebKit (una por dominio, solo terceros) y la lista pasó de 105 a 244 dominios de redes publicitarias. Los servidores de anuncios de vídeo (para no romper reproductores) y los analíticos sin protección (para no romper webs) quedaron fuera.
- Reglas cosméticas: también ocultan iframes de redes publicitarias vacíos.

## Pendiente de prueba en el iPad
- Capturador en webs reales y HLS largo. Descargas HLS no se pueden pausar ni reanudar tras cerrar la app.
- Si ChatGPT sigue lento, usar "Copiar diagnóstico de página".


## Corrección de pruebas — 5 de diciembre de 2026

- Corregido `testViewModelSnapshotExcludesIncognitoAndSupportsTabsWorkflowAndReordering`.
- La prueba consultaba el archivo de persistencia inmediatamente después de llamar a `persistTabsSnapshot()` aunque ese método aplica una demora de 0,7 segundos.
- La prueba ahora solicita `persistTabsSnapshot(immediately: true)`, que fuerza la escritura antes de leer el snapshot.
- No se modifica el comportamiento de producción ni se elimina la persistencia diferida; únicamente se hace determinista la prueba que necesita leer el resultado inmediatamente.
