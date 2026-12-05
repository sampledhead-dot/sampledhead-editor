# SampledHead Editor — Hoja de proyecto

Familia de apps de **Sampled Head**. **Versión actual:** 26.12.0 (01-12-2026, versión común de Sampled Head)
**Web:** https://sampledhead-dot.github.io/sampledhead-editor/ · **Repo:** sampledhead-dot/sampledhead-editor

## Descripción
Editor de audio y masterización en el navegador (PWA) y en Windows/Mac/Android (envoltorio de SH-apps): recorta, limpia,
separa stems con IA, analiza acordes y tempo, pone marcadores y exporta (WAV/MP3, lote, secciones). Bilingüe ES/EN.

## Arquitectura
- `index.html` — toda la app. Estado en `S` (audio `S.L/S.R`, `S.sr`, selección `S.a/S.b`, cursor, marcadores `S.mk`,
  historial `S.hist/S.hp` con `pushHist(label)` / `restore(h)`). Vista: `s2x/x2s`, `S.vs` (inicio), `S.spp` (muestras por píxel).
- Pestañas: Editor, Máster (cadena EQ, compresor, multibanda, exciter, cinta, imager, maximizer; 424 presets), Grabar,
  Importar, Stems (htdemucs_6s con onnxruntime-web), Análisis, Acordes, Exportar, Lote.
- Proyectos `.shproj` (audio + máster + selección + marcadores + metadatos + portada + stems). Desde 1.19 hay biblioteca «Mis proyectos»: IndexedDB `shed-projects` (almacén `meta` con nombre, fecha, duración, tamaño y mini-onda; almacén `data` con el Blob .shproj), `PL` en el código; entra en la copia `.shdatos` (sh-core 1.2.2: `OWN.editor.idb`).
- `sh-core.js` — base común (bandeja «⇄ Apps», «Enviar a…», modelos compartidos, copia `.shdatos`). Se edita solo en
  `SH-apps/sh-core` y se reparte con `node sh-core/sync.js`.
- Puente antiguo con el sampler: IndexedDB `sh-bridge` (`toEditor` / `toSampler`), WAV 24 bit.
- Idioma: diccionarios en `#i18ndata` (`x` exactos, `f` fragmentos, `r` regex). Todo texto nuevo necesita su entrada.
- `sw.js` — caché `shed-<versión>`; conserva LAME, ORT y `sh-models-v1`; solo borra sus propias cachés.

## Historial
- **26.12.32 (05-12-2026): Editor**: Análisis › **Notas: riff, solo y acordes** (Basic Pitch en `vendor/notes-worker.js`, el mismo worker que el Extractor): detecta si es bajo, solo/melodía o acordes (automático o a mano), notas con compás.pulso y figura, riff principal (patrones de 1/2/4 compases repetidos), acordes por pulso con bajo (A/C), tonalidad, tempo editable (÷2 ×2), rollo de notas con pellizco/Ctrl+rueda, escuchar original/notas/los dos, tablatura (bajo 4/5, guitarra), MIDI y .txt. **Guardar**: si el proyecto ya está en «Mis proyectos», 💾/Ctrl+S guarda encima sin preguntar; «Guardar como…» (menú, Ctrl+Mayús+S) pide nombre.
- **26.12.31 (05-12-2026): Stems (Editor, CrazyHead, SP Bank Head)**: el modelo Demucs 6s (fp16weights) con onnxruntime-web 1.20.1 falla siempre al crearse en WASM con optimización 'all'/'basic'/'extended' (lanza un número, p. ej. 2425937888, y luego «Aborted()»); solo funciona con `graphOptimizationLevel:'disabled'`. Ahora se usa siempre 'disabled' en WASM. El Editor además reinicia el motor solo (recarga ort con otra URL) tras un fallo, sin recargar la página.
- **26.12.30** (05-12-2026): macOS 12: hoja «Grabar el sonido del Mac» con los pasos de BlackHole y botones para descargarlo y buscarlo; el informe .txt añade la línea «Grabar» (entrada, estado del sonido del sistema, aviso).
- **26.12.29** (05-12-2026): Grabar › dispositivo **«🔊 Sonido del ordenador»**: graba todo lo que suene (apps, webs). Escritorio Windows: directo. Mac con macOS 13+: directo. **macOS 12**: el sistema no lo permite; si hay BlackHole/Loopback lo elige solo, si no muestra la guía (BlackHole 2ch + Dispositivo de salida múltiple). Web (Chrome/Edge): el navegador pregunta qué pestaña o pantalla compartir (marcar «compartir audio»). Monitor apagado al grabar el sistema (evita eco); si se deja de compartir, la grabación para sola.
- **26.12.0** (01-12-2026): **versión común de Sampled Head.** Todas las apps (web, escritorio, plataforma, Android y portal) llevan el mismo número AA.MM.N y avanza en todas con cada entrega (`SH-apps/scripts/version.py --next`). Los plugins VST y MPC siguen con su número.
- **1.24** (01-12-2026): Importar › «Enlace (YouTube, SoundCloud…)»: `importUrl` usa `SH.media.fromUrl` (sh-core 1.7.0): escritorio con yt-dlp, Android con NewPipeExtractor, navegador solo enlaces directos. Probado en Chrome con el puente de escritorio y el de Android simulados; sin probar en el programa ni en el móvil reales.
- **1.23** (28-11-2026): icono nuevo con el estilo del logo de Sampled Head (círculo naranja con sombra, aparato en crema con huecos naranjas y pegatina negra inclinada con el nombre), como FuzzHead, GlitchHead y TapeHead. Archivos `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` y `favicon-32.png` (los iconos ya no van incrustados en base64 en el HTML ni en el manifiesto). Fuente: `gen.py` del chat (SVG → PNG con Chrome).
- **1.22** (24-11-2026): botón ☰ en la cabecera con el **menú común «☰ Menú»** de todas las apps (sh-core 1.5.0, `SH.ui.menu`): mismas secciones desplegables y en el mismo orden — Proyecto · Importar · Exportar · Otras apps · Copia de tus datos · Ajustes · Ayuda (guía e informe .txt) —; recuerda la sección abierta; los botones de siempre siguen haciendo lo mismo (el menú los pulsa); «⇄ Apps» va dentro (Otras apps, con el número de recibidos en el botón ☰). Exportar lleva a las pestañas Exportar, Stems, Tracker, Lote y Metadatos.
- **1.21** (24-11-2026): **arreglo**: «Mis proyectos» (`shed-projects`) se abre sin número de versión fijo y crea los almacenes que falten; una copia .shdatos sumada en la app única de Android podía dejar la base en otra versión y la biblioteca salía vacía. sh-core 1.4.1.
- **1.20** (24-11-2026): pestaña **Tracker** (grabación larga → pistas: detección por silencio —vinilo/CD— o por bajadas de nivel —directos— con umbral automático o fijo, pausa y pista mínimas; los cortes son los marcadores del Editor; lista con título, inicio editable, ±0,1/±1 s, oír el corte y el final; metadatos comunes + portada; exporta ZIP «NN - Título» etiquetado, con recorte de silencio en los extremos y fundidos; formato/normalización/máster de Exportar). Pestaña **Metadatos** (MP3 y WAV: abre archivos o carpeta —File System Access cuando existe—, tabla editable, edición en bloque, numerar 1/N, título desde el nombre, portada; «Guardar cambios» reescribe el MISMO archivo conservando el audio y los marcos ID3 que no se editan —USLT, TXXX, APIC original…—; WAV: sustituye LIST/INFO e «id3 » y conserva el resto de bloques; sin FSA (móvil, Firefox, Safari) descarga los archivos con el mismo nombre). sh-core 1.3.0 (envío entre apps instaladas en Android).
- **1.19** (21-11-2026): **«Mis proyectos»**: 💾 guarda por defecto dentro de la app (nombre, versión ligera, y casilla para descargar además un .shproj; avisa si el nombre ya existe y lo sustituye); 📂 abre la lista (Abrir, Renombrar, Descargar, Borrar con confirmación, Abrir archivo…, Guardar el actual). **Arreglo Android:** el selector de archivos tenía `accept=".shproj"` y no mostraba los proyectos; ahora no filtra por extensión. sh-core 1.2.2 (cambio de una línea: `editor.idb=['shed-projects']`; hay que hacerlo también en `SH-apps/sh-core`).
- **1.18** (19-11-2026): **marcadores arrastrables** desde su bandera en la regla (se puede deshacer: «Mover marcador»;
  un toque en la bandera lleva el cursor); **informe de error .txt** automático (`window.onerror`, promesas, máx. 3 por
  sesión) y botón **Informe** con la versión en la barra inferior.
- **1.17** (19-11-2026): conexión con todas las apps (sh-core): «⇄ Apps», bandeja compartida, carpeta Documentos/SampledHead
  en Windows/Mac, modelos compartidos; copia `.shdatos`.
- **1.16c**: direcciones del sampler y del editor por defecto. **1.16b**: ES/EN y guía. **1.16**: conexión con el sampler,
  Análisis y Acordes, quitar ruido y silencios, marcadores con exportación de secciones, Stems de la selección, LUFS, tonalidad.
- **1.15**: modo de poca memoria (Stems). **1.14**: pestaña Stems. **1.11–1.13**: Extraer, `.shproj`, lote, bloqueos de inicio/fin.

## Reglas permanentes
- **Móvil y zoom (regla de todas las apps de Sampled Head, desde 26.12.7)**: toda zona que se pueda ampliar (rejillas, piano roll, formas de onda, secuenciadores…) se amplía pellizcando con dos dedos y se desplaza con dos dedos; un dedo sigue editando. En el móvil (desde 360 px de ancho): una vista cada vez con pestañas grandes abajo, botones de ~44 px, textos de 12 px o más, etiquetas estrechas, lo poco usado tras «⋯ Más» y nada cortado. Probar con tamaños de móvil y gestos de dos dedos. Detalle en la hoja de SH-apps («Móvil y zoom — REGLA»).
- Entrega `sampledhead-editor-vN.zip` con carpeta, standalone de un archivo y esta hoja; versión en la guía y en la barra inferior.
- Informe de error .txt automático y botón manual.
- Al cambiar de versión: `window.__VER`, `gverE` (ES/EN), comentario de cabecera y `sw.js` (`shed-<versión>`).
- Probar en Chrome headless y decir qué no se ha probado.

## Límites conocidos
- Notas: probado solo con audio sintético (bajo y acordes) en Chrome headless (CPU); la primera vez descarga el modelo de jsdelivr (hace falta conexión). En acordes, la tablatura solo pone la nota más fuerte de cada momento.
- Sonido del ordenador: probado en Chrome headless con captura simulada; no probado en Windows ni Mac reales. En la web, Safari/Firefox no comparten audio del sistema.
- Tracker: la detección en directos (sin silencios) es orientativa: revisar los cortes. Metadatos: solo MP3 y WAV (FLAC/M4A no); escribir en el archivo original necesita Chrome/Edge de escritorio o la app de Windows/Mac (en Electron, sin probar en real).
- Stems con el modelo real no probado en el móvil del usuario (el error `Aborted()` de la 1.14 quedó mitigado, no confirmado).
- Acordes y tempo probados solo con audio sintético.
- Bloqueos de inicio/fin: comprobar a mano que el fin no pasa por detrás del inicio.
- Los nombres de los 424 presets de máster siguen en español (solo se traducen las categorías).
- Marcadores arrastrables (1.18): probados con ratón en Chrome headless; no probados con el dedo en un móvil real.
