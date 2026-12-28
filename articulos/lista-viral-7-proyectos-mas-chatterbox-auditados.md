# Lista viral auditada: 7 proyectos (y Chatterbox) antes de instalar nada

Fecha: 2026-12-28. Método: descarga en cuarentena como datos, escaneo estático con SkillSpector `--no-llm`, inspección de avisos separando falsos positivos de riesgos reales y comprobación de coste, tarjeta, cookies y permisos. **No se instaló ni se ejecutó nada de terceros en esta entrega**, así que ninguna ficha afirma calidad de uso: solo riesgo, coste y encaje. La puntuación va de 0 a 100 y cuanto más alta, más riesgo.

| # | Proyecto | SkillSpector | Veredicto | Coste / tarjeta | Encaje |
|---|---|---:|---|---|---|
| 23 | find-skills (vercel-labs/skills) | 20/100 | CAUTION de uso | Gratis, sin tarjeta | Laboratorio: descubrir candidatas |
| 24 | muse-active-learning | 0/100 | SAFE | Gratis, sin tarjeta | Alto: ya es nuestra regla de aprendizaje |
| 25 | HyperFrames (HeyGen) | 100/100 en superficie | DO NOT INSTALL el paquete entero | Núcleo gratis; Pro/créditos en funciones | Vídeo, pero pesado y con nube |
| 26 | Lieflat Less AI Tone | 17/100 | CAUTION por licencia y encaje | Gratis no comercial; comercial de pago | Bajo en español |
| 27 | Agent Reach | 100/100 | DO NOT INSTALL | Gratis local; claves/proxies opcionales | Investigación, con sesiones ajenas |
| 28 | Microsoft MarkItDown | 31/100 | CAUTION | Gratis, sin tarjeta | Alto: laboratorio y pymes |
| 29 | muse-video-prompt-skill | 20/100 | SAFE | Gratis, sin tarjeta | Alto: vídeos funny |
| 30 | Chatterbox (extra) | 34/100 | CAUTION, no instalado | Gratis MIT, sin tarjeta | Voz ES/EN, pero no viable hoy aquí |

## 23. find-skills — el buscador que instala lo que encuentra

Qué promete: descubrir e instalar skills del ecosistema abierto con `npx skills find/add/check/update` y el leaderboard de skills.sh. Solo es un `SKILL.md` de 145 líneas, sin scripts. SkillSpector: **20/100**; sus 15 avisos son el mismo riesgo real repetido: `npx skills` sin versión fijada, es decir, cada uso puede ejecutar la última versión publicada. La propia skill manda tratar los resultados como metadatos no fiables y verificar instalaciones, reputación y estrellas antes de recomendar, lo cual encaja con este laboratorio. Riesgo real: automatizar «buscar e instalar» salta justo el paso que aquí es obligatorio, escanear en cuarentena. Licencia MIT. Commit auditado: `cf40f6eb937e8ec9212250622e95d59b276f6802`. Decisión: usable como fuente de descubrimiento con versión fijada y sin `add` automático; no instalar tal cual sin aprobación.

## 24. muse-active-learning — aprendizaje autónomo con confirmación

Qué promete: cuando Muse se atasca, buscar primero en memoria y después en documentación oficial o GitHub, quitar secretos y datos personales de las búsquedas, proponer la solución y usarla solo tras confirmación del usuario; si funciona y el usuario queda satisfecho, guardarla como método y, tras reutilizarla, proponer convertirla en skill. Solo texto y plantillas, sin scripts. SkillSpector: **0/100, SAFE**. Es casi literalmente el mecanismo que ya usamos aquí, con dos diferencias: está en chino y su umbral de «convertir en skill» es más conservador. Licencia MIT. Commit: `368da72afaf21b1b34bb2b603318d2a4eac06626`. Decisión: la candidata más limpia de la lista; si se adopta, mejor adaptada al español y a nuestras reglas (SkillSpector previo, sin tarjeta) que instalada tal cual. No probada en uso.

## 25. HyperFrames — vídeo desde HTML, con letra pequeña de plataforma

Qué promete: escribir HTML/CSS/JS y renderizar MP4 determinista, con CLI, skills para agentes y Studio. Repo enorme (12.283 archivos en la copia auditada); se escaneó la superficie instalable (README, `package.json` raíz y de paquetes, scripts) y salió **100/100**, muy inflado por tests y artefactos de catálogo que un usuario no ejecuta. El escaneo solo de `skills/` no terminó en 300 s en esta máquina, así que el veredicto es parcial y se dice. Riesgos reales leídos en sus skills: `npx hyperframes` sin versión fijada, aviso de uso («beacon») que se envía salvo que digas no, inicio de sesión HeyGen, funciones Pro y créditos para plantillas, media generada y render en nube, con comandos `billing` que la skill pide ejecutar a la persona. El núcleo local es Apache 2.0 y gratis; la plataforma que lo rodea no. Commit: `1534b242dbb62075e0b7e5c0a03e8c6ecceb045c`. Decisión: **no instalar el paquete entero**; si algún día encaja para vídeos funny, reauditar una skill concreta y el CLI con versión fijada, sin cuenta ni créditos. No probado: ni render ni Studio.

## 26. Lieflat Less AI Tone — quitar el tono de IA, en chino y no comercial

Qué promete: detectar rasgos de «tono IA» en textos chinos con un corpus de 5,2 millones de caracteres, informar con citas y reescribir solo tras respuesta del usuario. Trae 5 scripts Python de análisis local; en la inspección no aparecieron llamadas de red en scripts ni en `SKILL.md`. SkillSpector: **17/100**; los avisos son el `npx skills` de su README y falta de alcance de herramientas declarado. El problema no es el código: la licencia es **CC BY-NC 4.0** y la propia skill manda a comprar licencia comercial para uso comercial, clientes o producto; además el estudio y las reglas son para chino, no para español. Commit: `fe77df00a27cf94428632ad449a4aecdcb83db41`. Decisión: SAFE en código, **CAUTION** por licencia y encaje; no sirve tal cual para artículos ni Telegram en español. No probada con textos reales.

## 27. Agent Reach — leer X, Reddit, YouTube y GitHub con tus sesiones

Qué promete: que el agente lea Xiaohongshu, Bilibili, YouTube, Reddit y más, instalando herramientas locales y reutilizando sesiones. SkillSpector: **100/100, DO NOT INSTALL**, con 123 avisos. Parte es el precio de su trabajo (subprocesos, red, scraping), pero los riesgos reales son de diseño: reutiliza cookies de sesión de sitios en un navegador controlado, guarda claves (Groq/OpenAI), proxy y token de GitHub en `~/.agent-reach/config.yaml`, y su README promociona proxies residenciales y desbloqueadores anti-bot de patrocinadores. También hay defensas: bloquea que una herramienta lea cookies de tu navegador personal y su skill prohíbe pedir contraseñas o cookies. Aun así, para nuestras reglas es demasiado: cuentas y sesiones son justo lo que no se entrega a una herramienta viral. Licencia MIT. Commit: `6b0b283ef90c6078ba1e49d84bfd8b1b24b05722`. Decisión: no instalar. Para investigar ya tenemos búsqueda sin sesiones y yt-dlp local. No probado.

## 28. Microsoft MarkItDown — archivos a Markdown, con extras que salen a la red

Qué promete: convertir PDF, Word, PowerPoint, Excel, imágenes, audio, HTML, ZIP, YouTube y ePub a Markdown eficiente en tokens. Se escaneó el paquete principal (`packages/markitdown`, código y manifiesto): **31/100, CAUTION**. Avisos: subproceso a `exiftool` si está presente, `docker run markitdown:latest` sin fijar en el README y accesos dinámicos menores. Riesgo real y bien documentado por Microsoft: trabaja con los privilegios del proceso, hay que sanear entradas no fiables y usar la función de conversión más estrecha; imagen y audio pueden apoyarse en servicios web, y los extras `az-*` y de transcripción salen a Azure o a servicios externos con tus claves. La conversión local de documentos no pide tarjeta ni cuenta. Licencia MIT. Commit: `3ad018d01cdd2227f8e0942c18b199df547503b5`. Decisión: candidata seria para el laboratorio y para automatización de pymes, instalando solo extras necesarios (por ejemplo `pdf,docx,xlsx`), sin `[all]`, sin Docker `latest` y sin extras de nube. No instalada ni probada en esta entrega.

## 29. muse-video-prompt-skill — prompts de vídeo con verificación por fotogramas

Qué promete: flujo para Muse Video 2, hasta 30 s en una generación si declaras la duración, plantilla de seis partes, unión de segmentos y verificación extrayendo fotogramas. Trae un helper de 30 líneas que solo llama a `ffprobe`/`ffmpeg` locales; sin red ni credenciales en la inspección. SkillSpector: **20/100, SAFE**; los avisos son ese subproceso y falta de alcance declarado. Encaja directamente con los vídeos funny: duración declarada, remate y comprobación con ffprobe antes de publicar. Licencia MIT. Commit: `fa972597fb282f396078c84d54709ec4e88291e5`. Decisión: recomendable adoptar/adaptar con aprobación; ojo, sus casos son del autor y no los hemos reproducido, y no promete fijar caras entre segmentos.

## 30. Chatterbox — voz en español que hoy no cabe en esta máquina

Extra pedido el mismo día. Qué promete: TTS y clonación de voz abiertos de Resemble AI; Multilingual V3 de 500M parámetros con 23+ idiomas incluido español (`es`, y finetune `es-es`), Turbo de 350M y Nano de 110M solo en inglés. SkillSpector: **34/100, CAUTION**. Riesgos reales: `torch.load()` sin `weights_only=True` en conversión de voz, dependencia `resemble-perth` desde GitHub `@master` sin fijar, y descarga de pesos desde Hugging Face al primer uso. Además el README avisa de que desde agosto de 2026 es investigación retirada y sin mantenimiento. Viabilidad: el español exige el modelo multilingüe de 500M, no Turbo/Nano; la máquina auditada tiene 4 CPU y 7,8 GiB de RAM total, con solo unos 0,2–0,8 GiB disponibles durante la auditoría, y la pila es PyTorch + transformers + gradio. Con veredicto CAUTION y esa RAM, **no se instaló y no se generó audio**, conforme a la regla de no instalar sin aprobación con el informe delante. Licencia MIT, sin tarjeta. Commit: `cc812d31d4a9b05452a1b906b086f5417a4cbd4a`. Si se retoma: entorno aislado, pesos fijados por revisión, voz sintética propia sin clonar personas reales y prueba corta verificada con ffprobe.

## Qué recomendamos

- **Adoptar/adaptar con aprobación:** muse-active-learning (0/100) y muse-video-prompt-skill (20/100).
- **Instalar solo acotado y con aprobación:** MarkItDown con extras mínimos locales; find-skills solo para descubrir, con versión fijada y escaneo previo de cada candidata.
- **No instalar tal cual:** HyperFrames entero, Agent Reach y Chatterbox en esta máquina hoy.
- **Descartado por encaje/licencia:** Lieflat para español comercial.

Nada de lo anterior se instaló en esta entrega. Los veredictos valen para los commits citados; si el proyecto cambia, toca reauditar.
