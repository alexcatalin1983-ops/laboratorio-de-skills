# Registro de auditorías


## Cómo leer este registro

- **SkillSpector** puntúa el riesgo de 0 a 100: **cuanto más alto, peor**. SAFE es riesgo bajo, CAUTION exige leer el informe antes de instalar y DO NOT INSTALL significa no instalar tal cual.
- La **rúbrica de utilidad** (cuando aparece) puntúa de 0 a 100 lo contrario: **cuanto más alto, más útil**. No mezclar ambas cifras.
- Un veredicto vale para la versión revisada en esa fecha. Si el proyecto cambia, hay que reauditar.
- Método: descarga en cuarentena, escaneo estático con SkillSpector, inspección de lo que el escáner marca (separando falsos positivos de riesgos reales), comprobación de coste y tarjeta, y prueba real solo tras aprobación.

## Registro

| # | Nombre | Tipo y fuente | Fecha | SkillSpector | Veredicto | Decisión y estado | Coste / tarjeta | Prueba real |
|---|---|---|---|---|---|---|---|---|
| 1 | gemini-frontend-design | Skill de diseño de Google | 2026-12-27 | 0/100 | SAFE | Instalada | Gratis | Verificada en el catálogo de skills |
| 2 | enhance-prompt | Skill de diseño de Google | 2026-12-27 | 7/100 | SAFE | Instalada | Gratis | Verificada en el catálogo |
| 3 | a11y-debugging | Skill de diseño de Google | 2026-12-27 | 0/100 | SAFE | Instalada, sin Chrome DevTools MCP: se aplica con navegador y capturas | Gratis | Verificada en el catálogo |
| 4 | extract-design-md | Skill de diseño de Google | 2026-12-27 | 44/100 | CAUTION | No instalada tal cual, por su script de extracción en vivo; se hizo versión segura propia dentro de diseno_google | Gratis | No |
| 5 | modern-web-guidance | Skill de diseño de Google | 2026-12-27 | 100/100 | DO NOT INSTALL | No instalada: ordena ejecutar su paquete con npx y etiqueta latest sin versión fijada | Gratis | No |
| 6 | GPT-code-video-skills (repo completo) | Repositorio de zhenbai123, MIT | 2026-12-27 | 95/100 | DO NOT INSTALL | No instalado tal cual; gran parte eran falsos positivos, pero incluía skill_finder.py buscando en vivo en la API de GitHub | Gratis, local | No |
| 7 | video_code_studio (versión reducida) | Skill derivada del anterior, sin skill_finder.py y en español | 2026-12-28 | 46/100 | CAUTION | Instalada con aprobación tras ver el informe | Gratis, local con ffmpeg | Sí: analizó en español un vídeo de prueba de 6 s; fusionó dos escenas claras en un clip, así que su detección de cortes debe revisarse con vídeos reales |
| 8 | Pexels | Conector del catálogo awesome-muse-connectors | 2026-12-28 | 7/100 (utilidad 88/100) | SAFE | Aparcado: Pexels pausó la emisión de claves nuevas en diciembre | Gratis, pero sin clave nueva | No se pudo verificar sin clave |
| 9 | Brave Search | Conector del catálogo awesome-muse-connectors | 2026-12-28 | 14/100 (utilidad 84/100) | SAFE | Descartado: eliminó el plan gratuito y su crédito mensual exige tarjeta. Sustituido por Exa (7/100 SAFE, verificado con búsqueda real, sin tarjeta) | Exige tarjeta | No |
| 10 | GetYouTubeTranscript | Conector del catálogo awesome-muse-connectors | 2026-12-28 | 7/100 (utilidad 82/100) | SAFE | Descartado por pedir tarjeta. Sustituido por yt-dlp en local, probado bajando subtítulos en español | Exige tarjeta | Sustituto sí probado |
| 11 | OpenRouter | Conector del catálogo awesome-muse-connectors | 2026-12-28 | 16/100 (utilidad 78/100) | SAFE | Conectado como descargador de texto con modelos gratuitos | Gratis, sin tarjeta | Sí: cuenta gratuita verificada y generación de prueba correcta |
| 12 | DeepL | Conector del catálogo awesome-muse-connectors | 2026-12-28 | 14/100 (utilidad 72/100) | SAFE | La vía de clave personalizada falló repetidamente; resuelto con el conector oficial de DeepL en Muse | Gratis, sin tarjeta | Sí: traducción real verificada con el conector oficial |
| 13 | FFmpeg Skill | Candidata de Skill Harbor, desde su repo original | 2026-12-28 | 7/100 | SAFE | Instalada adaptada: recetas con el ffmpeg local, sin el binario propio ni el npx sin fijar que pedía la original | Gratis, local | Sí: cortó 3 s de un vídeo y ffprobe confirmó la duración |
| 14 | Last 30 Days Research | Candidata de Skill Harbor | 2026-12-28 | 15/100 en su SKILL.md | CAUTION (parcial) | No instalada: escaneo completo sin terminar (carpeta de 20 MB y 216 archivos) | Por confirmar | No |
| 15 | Caveman Learn | Candidata de Skill Harbor | 2026-12-28 | 20/100 | CAUTION | No instalada sin informe adicional | Por confirmar | No |
| 16 | Home Assistant Gateways | Candidata de Skill Harbor | 2026-12-28 | 38/100 | CAUTION | No instalada; controla dispositivos reales, exige informe y límites claros | Por confirmar | No |
| 17 | mage-space/skills (muestra) | 30 skills creativas vía conector MCP de Mage | 2026-12-28 | 0/100 en la muestra | SAFE en código, descartado por coste | No instalado: cada generación se paga en Gems de una cuenta Mage. En cuarentena, sin ejecutar su npx | De pago por uso | No |
| 18 | muse2api | Puente que convierte la web de Muse en API compatible con OpenAI, por ingeniería inversa | 2026-12-28 | Sin escaneo: revisado solo como texto | Descartado por diseño | No instalado ni probado: navegador sin cabeza, gestión de sesiones y cookies, pool de múltiples cuentas con rotación para esquivar límites y keepalive de sesiones. Pone en riesgo la cuenta | Gratis, pero con riesgo de cuenta | No |
| 19 | Pixabay (conector propio) | Sustituto de Pexels para fotos y vídeos de stock | 2026-12-28 | 0/100 | SAFE | Aparcado sin verificar: su servidor rechazó la clave guardada, también regenerada | Gratis, sin tarjeta | No: verificaciones reales rechazadas |
| 20 | Remotion Agent Skills (14 skills oficiales) | Skills oficiales de Remotion para vídeo con código | 2026-12-28 | 0–12/100 en 11 skills; 67, 99 y 100/100 en maps, best-practices y markup | CAUTION selectivo | No instalado el paquete entero: instalar solo las necesarias. Markup añade paquetes con `npx remotion add`, las técnicas de mapas piden claves de API en código y la skill de licencia puede iniciar una compra. [Artículo](articulos/remotion-skills-oficiales-no-instales-el-paquete-entero.md) | Gratis para personas y equipos de hasta 3; licencia de pago para organizaciones mayores | No: auditoría documental y escaneo, sin ejecutar npx |
| 21 | xlsx (Anthropic) | Skill oficial de Anthropic para hojas de cálculo | 2026-12-28 | 42/100 | CAUTION | No instalada: 12 scripts, recalcula con LibreOffice como subproceso y en entornos restringidos compila un shim en C; sin llamadas de red encontradas. [Artículo](articulos/xlsx-de-anthropic-la-hoja-de-calculo-que-compila-c.md) | Gratis, Apache 2.0, sin tarjeta | No: scripts leídos, no ejecutados |
| 22 | token-optimization | Skill de bm629/agent-skills para ahorrar tokens | 2026-12-28 | 75/100 | CAUTION | No instalada tal cual: el 75/100 es casi todo falso positivo (solo texto, sin scripts ni red), pero pesa casi 8.000 palabras y puede comerse su propio ahorro. [Artículo](articulos/token-optimization-la-skill-para-ahorrar-tokens-que-pesa-8000-palabras.md) | Gratis, MIT, sin tarjeta | Documental y de medición: tamaño contado, sin medir ahorro real |

| 23 | find-skills | Skill de vercel-labs/skills para descubrir e instalar skills | 2026-12-28 | 20/100 | CAUTION de uso | No instalada tal cual: solo texto, pero ordena npx skills sin versión fijada e instalar candidatas; usar solo para descubrir y escanear antes. [Artículo](articulos/lista-viral-7-proyectos-mas-chatterbox-auditados.md) | Gratis, MIT, sin tarjeta | No: auditoría documental y escaneo |
| 24 | muse-active-learning | Skill de shuo4476-ship-it para aprendizaje autónomo con confirmación | 2026-12-28 | 0/100 | SAFE | No instalada: solo texto y plantillas; candidata a adaptar al español y a nuestras reglas. [Artículo](articulos/lista-viral-7-proyectos-mas-chatterbox-auditados.md) | Gratis, MIT, sin tarjeta | No: auditoría documental y escaneo |
| 25 | HyperFrames | Framework y skills de heygen-com para vídeo desde HTML | 2026-12-28 | 100 en superficie instalable; escaneo de skills sin terminar en 300 s | DO NOT INSTALL el paquete entero | No instalado: npx sin fijar, aviso de uso, cuenta HeyGen, Pro y créditos en plantillas/media/nube; reauditar pieza concreta si encaja. [Artículo](articulos/lista-viral-7-proyectos-mas-chatterbox-auditados.md) | Núcleo Apache 2.0 gratis; Pro/créditos en funciones | No: escaneo parcial documentado |
| 26 | Lieflat Less AI Tone | Skill de larashero3-dotcom para quitar tono de IA en chino | 2026-12-28 | 17/100 | CAUTION por licencia y encaje | No instalada: código local sin red encontrada, pero CC BY-NC 4.0 con licencia comercial de pago y reglas para chino, no español. [Artículo](articulos/lista-viral-7-proyectos-mas-chatterbox-auditados.md) | Gratis no comercial; comercial de pago | No: scripts leídos, no ejecutados |
| 27 | Agent Reach | Herramienta de Panniantong para leer redes y plataformas con sesiones | 2026-12-28 | 100/100 | DO NOT INSTALL | No instalado: reutiliza cookies de sesión, guarda claves/proxy/token y promociona proxies anti-bot. [Artículo](articulos/lista-viral-7-proyectos-mas-chatterbox-auditados.md) | Gratis MIT local; claves/proxies opcionales | No |
| 28 | Microsoft MarkItDown | Utilidad de Microsoft para convertir archivos a Markdown | 2026-12-28 | 31 en paquete principal/100 | CAUTION | No instalado: candidato con extras mínimos locales, sin [all], sin Docker latest y sin extras de nube; sanear entradas. [Artículo](articulos/lista-viral-7-proyectos-mas-chatterbox-auditados.md) | Gratis, MIT, sin tarjeta; Azure opcional de pago | No: código leído, no ejecutado |
| 29 | muse-video-prompt-skill | Skill de masonmosen para prompts de Muse Video 2 | 2026-12-28 | 20/100 | SAFE | No instalada: helper solo ffprobe/ffmpeg local; candidata para vídeos funny con aprobación. [Artículo](articulos/lista-viral-7-proyectos-mas-chatterbox-auditados.md) | Gratis, MIT, sin tarjeta | No: casos del autor no reproducidos |
| 30 | Chatterbox | TTS multilingüe de resemble-ai con Turbo/Nano en inglés | 2026-12-28 | 34/100 | CAUTION | No instalado y sin audio: proyecto retirado sin mantenimiento, torch.load sin weights_only, dependencia git @master, pesos de Hugging Face y modelo ES de 500M no viable con la RAM disponible auditada. [Artículo](articulos/lista-viral-7-proyectos-mas-chatterbox-auditados.md) | Gratis, MIT, sin tarjeta | No: no se generó muestra |
| 31 | google-colab-cli | CLI oficial de Google para Colab CPU/GPU/TPU | 2026-12-28 | 100 superficie; 22 la skill sola | CAUTION | No instalado: scopes OAuth amplios (cloud-platform, drive.file), código y datos salen a Google, GPU gratuita no garantizada y SSH en gratuito prohibido por la FAQ. [Artículo](articulos/otra-lista-viral-4-proyectos-auditados.md) | Gratis sin tarjeta; Pro opcional de pago | No: ni login ni petición de GPU |
| 32 | chrome-devtools-mcp | MCP oficial de ChromeDevTools para controlar Chrome | 2026-12-28 | 100 superficie | CAUTION condicionado | No instalado: control total del navegador, telemetría y CrUX activos por defecto y npx @latest en sus skills; solo fijado, aislado y con telemetría apagada. [Artículo](articulos/otra-lista-viral-4-proyectos-auditados.md) | Gratis, sin cuenta ni tarjeta | No: servidor no ejecutado |
| 33 | muse-xkit | Lectura de X sin cuenta vía intermediarios | 2026-12-28 | 100 | CAUTION | No instalado tal cual: sin cookies de X, pero lee vía FxEmbed/Nitter y niveles sin clave de terceros, difunde cada búsqueda a 7+ servicios y choca con los términos de X. [Artículo](articulos/otra-lista-viral-4-proyectos-auditados.md) | Gratis sin tarjeta; gastos ocultos opt-in | No: no ejecutado contra X |
| 34 | ui-ux-pro-max-skill | Skill de diseño anti estética IA con base de datos local | 2026-12-28 | 58 principal; 100 subskill design | DO NOT INSTALL el paquete | No instalado: el instalador mete 7 skills, una pide claves de APIs de imagen y el repo trae MCP @latest preaprobados; solo la principal reducida sería CAUTION. [Artículo](articulos/otra-lista-viral-4-proyectos-auditados.md) | Principal gratis MIT; design con claves de pago potencial | No: buscador no ejecutado |

| 35 | MotionPrompt (dxstudio.dev/prompts) | Galería y repo dxstudiobiz-oss/awesome-ai-video-prompts de prompts de vídeo | 2026-12-28 | 0/100 en su MCP | CAUTION de uso | No instalado ni copiado: 22.816 entradas pero 14.772 prompts únicos según su manifiesto; inspiración de estructuras sí, replicar virales, personas realistas o marcas no. [Artículo](articulos/prompts-de-video-22816-que-hay-de-verdad.md) | Galería gratis sin registro ni tarjeta; PDF Top 50 de pago y enlaces de afiliado | Documental: manifiesto y repo leídos; rastreadores no verificados |
| 36 | Repo open-saas-dire... de la lista viral | Enlace recortado que prometía 22.816 vídeos, 30 modelos y 13 fuentes | 2026-12-28 | No aplica | No localizado | La organización open-saas-directory no tiene repos de prompts; las cifras pertenecen a la entrada 35. [Artículo](articulos/prompts-de-video-22816-que-hay-de-verdad.md) | — | No |

| 37 | SkillAnvil | CLI y extensión de TheGhost-s para auditar skills SKILL.md | 2026-12-29 | 100 superficie; 0 ejemplo | CAUTION | No instalado: el 100 es casi todo falso positivo de sus reglas/tests/docs; escribe al sincronizar/comprimir/empaquetar, extensión con acceso a catálogos, npx sin fijar y Pro de pago. [Artículo](articulos/tanda-noche-29-dic-5-skills-auditadas.md) | CLI MIT gratis sin tarjeta; Pro 19/129 $ | Documental e inspección; CLI no ejecutada |
| 38 | Cognitive Fusion free checks | 14 skills de gobernanza IA de djaredj | 2026-12-29 | 7 máximo (14 skills) | CAUTION por licencia | No instaladas: solo texto sin scripts ni red, pero CC BY-NC-ND prohíbe adaptar/traducir y cada check enlaza kit de pago; npx skills add sin fijar en README. [Artículo](articulos/tanda-noche-29-dic-5-skills-auditadas.md) | Gratis sin tarjeta; kits 97-197 $ | Documental: 14 skills leídas; ninguna ejecutada |
| 39 | SaaS Website Redesign Skill | Skill de rahulloyal para rediseñar webs raspando la marca | 2026-12-29 | 34 | CAUTION | No instalada: sin archivo de licencia y ordena extraer logo/fotos/textos de terceros; solo texto y capturas. [Artículo](articulos/tanda-noche-29-dic-5-skills-auditadas.md) | Gratis sin tarjeta, sin licencia clara | Documental; ninguna web raspada |
| 40 | Three.js game rendering skills | 14 skills de marginsystems para juegos Three.js | 2026-12-29 | 0-22 (14 skills) | CAUTION selectivo | No instalado el paquete: npx threejs-skills sin fijar, scripts que descargan activos Poly Haven/Hugging Face y mención a MCP GPU en nube; copiar solo la necesaria. [Artículo](articulos/tanda-noche-29-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta; paquete opcional 29 $ | Documental; instalador y scripts no ejecutados |
| 41 | Coder Eval | Marco de UiPath para evaluar agentes y skills | 2026-12-29 | 0-21 (6 skills del plugin) | CAUTION | No instalado: superficie del plugin escaneada, no el repo entero; exige claves de API y pagar ejecuciones del modelo, sandbox fuerte solo con Docker. [Artículo](articulos/tanda-noche-29-dic-5-skills-auditadas.md) | Apache 2.0 gratis sin tarjeta; ejecuciones según modelo | Documental; ninguna evaluación ejecutada |

| 42 | Fine-Print Radar | Skill de jyj117 para cazar letra pequeña antes de pagar | 2026-12-30 | 12 | CAUTION de uso | No instalada: solo texto sin scripts ni red; el aviso es el npx skills add sin fijar y el ZIP latest de su README. Candidata a adaptar al español copiando la carpeta a mano. [Artículo](articulos/tanda-manana-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | Documental y de medición; no probada contra una página real |
| 43 | Undertext | Escáner local de xyvara de instrucciones ocultas en skills | 2026-12-30 | 100 | CAUTION | No instalado: el 100 es casi todo falso positivo de sus reglas/tests/ejemplo; sin red ni dependencias en el código inspeccionado. Usar copia local, no pegar texto privado en su demo. [Artículo](articulos/tanda-manana-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | Sí, aislada en cuarentena: tests 12/12 sin red; demo web no probada |
| 44 | Skills Radar | Vigilante de cambios SKILL.md de yoonj-dev con RSS | 2026-12-30 | 84 | CAUTION por licencia | No instalado: 434 de 452 avisos son ruido sobre su JSON de cambios; sin archivo de licencia y su Actions pide escritura y usa token. Leer su feed sí, copiar código no. [Artículo](articulos/tanda-manana-30-dic-5-skills-auditadas.md) | Gratis sin tarjeta | Sí, aislada: tests fixture 6/6 sin red; vigilante contra API no ejecutado |
| 45 | ai-site-check | CLI y MCP de kenblack322 para revisar webs antes de lanzar | 2026-12-30 | 100 | CAUTION | No instalado: falsos positivos de detector, pero npx sin fijar, descarga Playwright, peticiones a la web y DNS, cabeceras con secretos opcionales y MCP remoto de terceros. [Artículo](articulos/tanda-manana-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta ni clave | No: documental; falta prueba con versión fijada en web propia |
| 46 | agent-migrations | Skills de AJambla para migrar Pydantic 1-2 y React 18-19 | 2026-12-30 | 100 | CAUTION selectivo | No instalado: ruido de docs/fixtures; detectores stdlib de solo lectura, pero codemods npx @latest que reescriben código e instalación sin fijar. [Artículo](articulos/tanda-manana-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | Sí, aislada: detector halló 11 errores y 4 avisos en su fixture; ningún codemod ejecutado |

| 47 | data-broker-opt-out | Skill de ghostayame para borrar datos personales de brokers | 2026-12-30 | 21 | CAUTION | No instalada: solo texto, pero envía datos personales a brokers, carga la lista de un tercero sin fijar y pide navegador/correo con sesión; pensada para EE. UU. [Artículo](articulos/tanda-tarde-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta; Chrome recomendado de pago según README | No: documental; falta prueba con datos ficticios |
| 48 | repo-ready | CLI de AtiaAbk para auditar carpetas y repos antes de abrirlos | 2026-12-30 | 100 | CAUTION | No instalado: 100 casi todo falso positivo de detector; cero dependencias, pero descarga ZIP de GitHub, UI local 127.0.0.1 y botón que crea archivos. [Artículo](articulos/tanda-tarde-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | No: documental; falta prueba en carpeta de juguete |
| 49 | no-slop | Skill de ItzYourHacker de respuestas cortas y cambios pequeños | 2026-12-30 | 40 | CAUTION de uso | No instalada: skill solo texto de 547 palabras; avisos por npx skills sin fijar en README. Candidata a adaptar copiando a mano. [Artículo](articulos/tanda-tarde-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | No: documental; benchmark del autor no reproducido |
| 50 | agent-ablate | CLI de portdeveloper de ablación A/B de AGENTS.md y SKILL.md | 2026-12-30 | 100 | CAUTION | No instalado: mayoría de avisos sobre informes de benchmark; lanza agentes autenticados, shell del verificador, worktrees y gasta modelo por ensayo. [Artículo](articulos/tanda-tarde-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta; ejecuciones según modelo | No: documental; falta prueba con presupuesto cerrado |
| 51 | elemental-agent-skills | 3 skills de frankchu91: principios, objetivos e investigación | 2026-12-30 | 85 | CAUTION | No instalado: avisos sobre README/tests; instalador con rm -rf de destino, comprobador stdlib sin red. Copiar a mano. [Artículo](articulos/tanda-tarde-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | No: documental; instalador y comprobador no ejecutados |

| 52 | SkillBlock | Skill y CLI de chen9965 para cazar anuncios ocultos en skills | 2026-12-30 | 100 | CAUTION | No instalado: falsos positivos de detector; CLI que escanea carpetas de skills, limpia reescribiendo con copia, clona remotos y hook que filtra salida; npx sin fijar. [Artículo](articulos/tanda-noche-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta ni claves | No: documental; falta prueba solo lectura |
| 53 | mcp-skill-gate | Linter y puerta CI de xiaoyuCR7 para SKILL.md y MCP | 2026-12-30 | 100 | CAUTION | No instalado: avisos sobre reglas/ejemplos/workflows; pip/uvx sin fijar, --fix que reescribe y evaluación en vivo con claves y gasto. [Artículo](articulos/tanda-noche-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta; eval según modelo | No: documental |
| 54 | muse-hard-lessons-skills | 10 skills de OatruDev nacidas de fallos reales | 2026-12-30 | 100 | CAUTION de uso | No instaladas: solo texto sin código ni instalador, 100 casi todo falso positivo; uso con otros modelos y correo exige adaptar. Copiar a mano. [Artículo](articulos/tanda-noche-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | No: documental y medición |
| 55 | SKILLZ | Skill de stevefaulkner de ARIA en HTML según W3C | 2026-12-30 | 12 | SAFE | No instalada: solo texto y corredor local stdlib que lee; licencia GPL-3.0. [Artículo](articulos/tanda-noche-30-dic-5-skills-auditadas.md) | Gratis sin tarjeta, GPL-3.0 | No: documental; falta contraste real |
| 56 | is-agent-ready | CLI Rust y skill de erkamyaman para webs legibles por agentes | 2026-12-30 | 0 skill / 10 npm (repo completo sin terminar) | CAUTION | No instalado: npx sin fijar con binario nativo, peticiones y DNS a terceros, modo activo que se registra y citas con claves de pago. [Artículo](articulos/tanda-noche-30-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta; citas según proveedor | No: documental, escaneo parcial |

| 57 | accessibility-agents | 113 skills WCAG de Community-Access con hooks y MCP | 2026-12-31 | 15-25 superficie (repo completo sin terminar en 180 s) | CAUTION selectivo | No instalado el paquete: hooks que bloquean ediciones, MCP con npx -y sin fijar y herramientas GLOW que envían documentos a letitglow.app; copiar una skill sin hooks ni GLOW. [Artículo](articulos/tanda-manana-31-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta; GLOW con términos propios | No: documental, escaneo parcial |
| 58 | ap-skills | 12 skills contables de EmptySpacesAI para cuentas por pagar | 2026-12-31 | 56 | CAUTION | No instaladas: 56 casi todo falso positivo repetido; npx sin fijar, openpyxl sin fijar, datos financieros sensibles y línea promocional en el informe; varias de normativa de EE. UU. [Artículo](articulos/tanda-manana-31-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | Sí, aislada: duplicados en muestra, 6 hallazgos y 10.350,50 en segundas copias |
| 59 | skillreach | Auditor de alcanzabilidad de Gabzkk para skills | 2026-12-31 | 100 | CAUTION | No instalado: 100 sobre todo fixtures y especificación; consulta OSV, caché en carpeta personal, Bun y sandbox opt-in que ejecuta código ajeno enjaulado. [Artículo](articulos/tanda-manana-31-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | No: documental; falta pasada offline |
| 60 | e-rechnung-de | Skill de Vanish-pixel para factura electrónica alemana | 2026-12-31 | 33 | CAUTION | No instalada: dependencias >= sin fijar y primera validación clona reglas (una sin etiqueta) a ~/.cache; offline solo después; no es factura española. [Artículo](articulos/tanda-manana-31-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | No: documental |
| 61 | seo-audit-skill (SEOmator) | CLI, app y skill SEO de seo-skills | 2026-12-31 | 37 superficie skill | CAUTION | No instalado: repo de 1.562 archivos sin escaneo completo; npx -y sin fijar, peticiones y render de webs, MCP --allow-private y token local del panel. [Artículo](articulos/tanda-manana-31-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | No: documental, escaneo parcial |
| 62 | skillhawk | Escáner sin dependencias de Berserk-hub150 para skills y MCP | 2026-12-31 | 100 repo / 9 src | CAUTION | No instalado: 100 sobre fixtures/lab peligrosos a propósito; src pequeño sin dependencias, clona repos remotos al escanear URL y escribe SARIF si se pide. [Artículo](articulos/tanda-tarde-31-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta ni clave | No: documental; falta prueba en skill de juguete |
| 63 | ratchet | Compilador de reglas AGENTS.md a hooks de itsthecsguy | 2026-12-31 | 97 examples / 100 scripts (repo sin terminar) | CAUTION | No instalado: falsos positivos por prohibir npx; hooks que deniegan por defecto, curl|sh con SHA-256/atestación y autoactualización. [Artículo](articulos/tanda-tarde-31-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | No: documental; falta modo shadow en repo de juguete |
| 64 | sports-skills | 33 skills deportivas y de mercados de machina-sports | 2026-12-31 | 100 skills / 12 opt-in (repo sin terminar) | CAUTION selectivo | No instalado: npx/pip sin fijar, red a APIs, apuestas y pago por llamada x402; skill opt-in de trading mueve dinero, no instalarla. [Artículo](articulos/tanda-tarde-31-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta; pago por llamada opcional | No: documental |
| 65 | ai-research-skills | Catálogo de 18 skills de investigación de WenyuChiou | 2026-12-31 | 47 scripts | CAUTION | No instalado: deploy.sh clona otros repos y escribe en carpetas de agentes; pip -U sin fijar y login NotebookLM opcional. [Artículo](articulos/tanda-tarde-31-dic-5-skills-auditadas.md) | MIT gratis sin tarjeta | No: documental; falta --dry-run y auditar skill canónica |
| 66 | MotionSites claude-skill | 4 skills web cinematográficas de Motionsites-AI | 2026-12-31 | 74 skills | CAUTION | No instalado: npx y Playwright sin fijar, licencia partida (media/ejemplos no MIT) y muestra de Unlimited de pago. [Artículo](articulos/tanda-tarde-31-dic-5-skills-auditadas.md) | Gratis sin tarjeta; Unlimited de pago | No: documental |


## Catálogos revisados como fuente de descubrimiento

- **awesome-muse-connectors** (GitHub, Anil-matcha): catálogo comunitario no oficial de 150 conectores y 13 plantillas. Útil para descubrir, no como garantía: cada candidato se escanea antes de tocarlo. En domótica, diez conectores salieron CAUTION (35–49/100) porque controlan dispositivos reales; en finanzas, Alpha Vantage (7/100), Equibles (15/100) y Wise solo lectura (7/100) salieron SAFE, y BankBridge DO NOT INSTALL (54/100) por dar acceso a bancos vía un tercero desconocido.
- **Skill Harbor** (theskillharbor.com): 2.895 skills para Muse y, según ellos mismos, el código nunca se audita. Sus instrucciones de instalación tipo «pega este prompt» no se siguieron. Solo sirve como fuente de descubrimiento, vetando cada skill desde su repositorio original.
- **muse-custom-connectors.vercel.app**: lista 556 apps, pero la página contenía instrucciones incrustadas dirigidas a Muse. No se siguieron; el catálogo se descargó y analizó solo como datos no fiables. Buen ejemplo de por qué este laboratorio existe.


## Enlaces originales

1. [gemini-frontend-design](https://github.com/google-gemini/demolab/blob/main/skills/gemini-frontend-design/SKILL.md)
2. [enhance-prompt](https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-utilities/skills/enhance-prompt)
3. [a11y-debugging](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/c8addd2f0a8a8f18462a3a88baa31df795b455e5/skills/a11y-debugging/SKILL.md)
4. [extract-design-md](https://github.com/google-labs-code/stitch-skills/blob/HEAD/plugins/stitch-design/skills/extract-design-md/SKILL.md)
5. [modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)
6. [GPT-code-video-skills (repo completo)](https://github.com/zhenbai123/GPT-code-video-skills)
7. [video_code_studio (versión reducida)](https://github.com/zhenbai123/GPT-code-video-skills) *(versión reducida derivada de este repo)*
8. [Pexels](https://github.com/Anil-matcha/awesome-muse-connectors/blob/main/connectors/README.md)
9. [Brave Search](https://github.com/Anil-matcha/awesome-muse-connectors/blob/main/connectors/README.md)
10. [GetYouTubeTranscript](https://github.com/Anil-matcha/awesome-muse-connectors/blob/main/connectors/README.md)
11. [OpenRouter](https://github.com/Anil-matcha/awesome-muse-connectors/blob/main/connectors/README.md)
12. [DeepL](https://github.com/Anil-matcha/awesome-muse-connectors/blob/main/connectors/README.md)
13. [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill)
14. [Last 30 Days Research](https://github.com/mvanhorn/last30days-skill) *(enlace por confirmar contra la carpeta de cuarentena de la auditoría)*
15. [Caveman Learn](https://github.com/juliusbrussee/caveman) *(enlace por confirmar contra la carpeta de cuarentena de la auditoría)*
16. [Home Assistant Gateways](https://github.com/amanthakkar/musecases/tree/main/skills/gadget-home-assistant-gateways)
17. [mage-space/skills (muestra)](https://github.com/mage-space/skills)
18. [muse2api](https://github.com/czg86389-hub/muse2api)
19. [Pixabay (conector propio)](https://pixabay.com/api/docs/) *(conector propio; enlace a la documentación oficial de la API)*
20. [Remotion Agent Skills](https://github.com/remotion-dev/skills) *(commit auditado: `2d814248b8204fd4ee081ec67a8d334f020a3b88`)*
21. [xlsx (Anthropic)](https://github.com/anthropics/skills/tree/main/skills/xlsx) *(commit auditado: `719bc4d770751e89b8937629f83a2f87bcdef070`)*
22. [token-optimization](https://github.com/bm629/agent-skills/tree/main/skills/token-optimization) *(commit auditado: `7f3a7ecc18621deac40b5c366bcceeb84089d912`)*

23. [find-skills](https://github.com/vercel-labs/skills/tree/main/skills/find-skills) *(commit auditado: `cf40f6eb937e8ec9212250622e95d59b276f6802`)*
24. [muse-active-learning](https://github.com/shuo4476-ship-it/muse-active-learning) *(commit auditado: `368da72afaf21b1b34bb2b603318d2a4eac06626`)*
25. [HyperFrames](https://github.com/heygen-com/hyperframes) *(commit auditado: `1534b242dbb62075e0b7e5c0a03e8c6ecceb045c`)*
26. [Lieflat Less AI Tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) *(commit auditado: `fe77df00a27cf94428632ad449a4aecdcb83db41`)*
27. [Agent Reach](https://github.com/Panniantong/Agent-Reach) *(commit auditado: `6b0b283ef90c6078ba1e49d84bfd8b1b24b05722`)*
28. [Microsoft MarkItDown](https://github.com/microsoft/markitdown) *(commit auditado: `3ad018d01cdd2227f8e0942c18b199df547503b5`)*
29. [muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) *(commit auditado: `fa972597fb282f396078c84d54709ec4e88291e5`)*
30. [Chatterbox](https://github.com/resemble-ai/chatterbox) *(commit auditado: `cc812d31d4a9b05452a1b906b086f5417a4cbd4a`)*

31. [google-colab-cli](https://github.com/googlecolab/google-colab-cli) *(commit auditado: `8ba63ff1702dc15a7ac47bf68d187ca826f1d9b7`)*
32. [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) *(commit auditado: `82a3d7e4468ecdb07bdbb6e53fcf49a0188776f8`)*
33. [muse-xkit](https://github.com/Jonnyhlkw/muse-xkit) *(commit auditado: `72602c6dbecf3ae7927119e6e5e00788a8701705`)*
34. [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) *(commit auditado: `336a501bafa5d34c3d91f39b45d35636d410252b`)*
35. [MotionPrompt](https://dxstudio.dev/prompts/) y su repo [dxstudiobiz-oss/awesome-ai-video-prompts](https://github.com/dxstudiobiz-oss/awesome-ai-video-prompts) *(commit auditado: `ada0817f818aee8c9a2eb58530556b14fe055863`; manifiesto del catálogo `20261224a`)*
36. Repo `open-saas-dire...` no localizado; la organización [open-saas-directory](https://github.com/open-saas-directory/awesome-saas-directory) no contiene prompts de vídeo

37. [SkillAnvil](https://github.com/TheGhost-s/skillanvil) *(commit auditado: `8d8292aa01cdc07035b5ccd9d945ba8b7dc4577c`)*
38. [Cognitive Fusion free checks](https://github.com/djaredj/cognitive-fusion-free-checks) *(commit auditado: `99f6725f30bcfabad57b4aa23eaca844573c367d`)*
39. [SaaS Website Redesign Skill](https://github.com/rahulloyal/saas-website-redesign-skill) *(commit auditado: `059595a8bc15655227a9ec4f863060cad9af3c87`)*
40. [Three.js game rendering skills](https://github.com/marginsystems/threejs-game-rendering) *(commit auditado: `2406012a70f9e6839942035ef25893f9e13da339`)*
41. [Coder Eval](https://github.com/UiPath/coder_eval) *(commit auditado: `ceeb2c153f88fd2583ec030a9d7a560d28e8f2bb`)*

42. [Fine-Print Radar](https://github.com/jyj117/fine-print-radar) *(commit auditado: `fd4494bacedcb83e3c0f8c9b5471e1f8cb34f9e6`)*
43. [Undertext](https://github.com/xyvara/undertext) *(commit auditado: `140e0280df2199306d3c5eaac4f271f04c5983cc`)*
44. [Skills Radar](https://github.com/yoonj-dev/skills-radar) *(commit auditado: `43b67178a3391dba12033252d06f934a11225f03`)*
45. [ai-site-check](https://github.com/kenblack322/ai-site-check) *(commit auditado: `8b89de49d6b462cc6af2a41036811bd5a7ff45eb`)*
46. [agent-migrations](https://github.com/AJambla/agent-migrations) *(commit auditado: `a1760c3c2ef65aa70135684e77b6dd8263d0d5b2`)*


47. [data-broker-opt-out](https://github.com/ghostayame/data-broker-opt-out-skill) *(commit auditado: `49c5d88bd4df0e4bacc684add8b2eced01d14f06`)*
48. [repo-ready](https://github.com/AtiaAbk/repo-ready) *(commit auditado: `937d6746469b21bb4328c7dfb709c6ba43f96b43`)*
49. [no-slop](https://github.com/ItzYourHacker/no-slop) *(commit auditado: `95c371b740c6e2e8bc2ec3d80d419aec3b253e37`)*
50. [agent-ablate](https://github.com/portdeveloper/agent-ablate) *(commit auditado: `40554c934fe46150856c15962156a8eb9f9aab01`)*
51. [elemental-agent-skills](https://github.com/frankchu91/elemental-agent-skills) *(commit auditado: `0f5c49a581be891b50426ff5b3d81a0001ae62b2`)*

52. [SkillBlock](https://github.com/chen9965/skillblock) *(commit auditado: `58bbed975d1fc50819ddf9be045de63ab7d68cdb`)*
53. [mcp-skill-gate](https://github.com/xiaoyuCR7/mcp-skill-gate) *(commit auditado: `ebf0c238048604d8fe588821d54f84ff081da451`)*
54. [muse-hard-lessons-skills](https://github.com/OatruDev/muse-hard-lessons-skills) *(commit auditado: `76235cf9e19d985601e0b6d46398565101628499`)*
55. [SKILLZ](https://github.com/stevefaulkner/SKILLZ) *(commit auditado: `0add56dc08b10a6c26f6ca91c3fbbcd2e1cbfeb9`)*
56. [is-agent-ready](https://github.com/erkamyaman/is-agent-ready) *(commit auditado: `db6e84204fd3c9e1daa1d13e287480e17aae6883`)*

57. [accessibility-agents](https://github.com/Community-Access/accessibility-agents) *(commit auditado: `a538edc9edfb98cdd8bae96d6b79542874b478f7`)*
58. [ap-skills](https://github.com/EmptySpacesAI/ap-skills) *(commit auditado: `1ea69001f242393b65d80666d76f1696f483a236`)*
59. [skillreach](https://github.com/Gabzkk/skillreach) *(commit auditado: `cd41e717975982f8137d4f45f95044f054a0e240`)*
60. [e-rechnung-de](https://github.com/Vanish-pixel/e-rechnung-de) *(commit auditado: `5faf6edb4ee183f1509f1f2ecbdc98596492fd79`)*
61. [seo-audit-skill](https://github.com/seo-skills/seo-audit-skill) *(commit auditado: `7bcc4653399b53040c1653e78e480f4999b0be2b`)*

62. [skillhawk](https://github.com/Berserk-hub150/skillhawk) *(commit auditado: `fe385ff46a294fdd2c46a4fadd2cefb47b4a39a8`)*
63. [ratchet](https://github.com/itsthecsguy/ratchet) *(commit auditado: `5073dbd52b30805ee511efd364f9bf625ce5c146`)*
64. [sports-skills](https://github.com/machina-sports/sports-skills) *(commit auditado: `7f23ce078b9d993dcdf041343a7032db75fc69b2`)*
65. [ai-research-skills](https://github.com/WenyuChiou/ai-research-skills) *(commit auditado: `8f7cca4b42d7bbf1ffec07ac2329e7d8535d8ffb`)*
66. [MotionSites claude-skill](https://github.com/Motionsites-AI/claude-skill) *(commit auditado: `325d8ba22464cd21de405968d17f7bf1e4ab22ac`)*

## Pendiente de completar

1. Confirmar los enlaces de las entradas 14 y 15 contra la cuarentena y completar la versión o commit exacto de cada entrada.
2. Adjuntar o enlazar el informe de SkillSpector de cada auditoría, no solo la cifra.
3. Revisar que ninguna ficha prometa más de lo que la prueba real demostró.
