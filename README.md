# Laboratorio de skills en español

Skills y conectores para Muse, auditados antes de instalarlos. Aquí no encontrarás listas de «las 50 mejores skills»: encontrarás veredictos con fecha, puntuación de riesgo, coste real y prueba ejecutada, para que no tengas que instalar nada a ciegas.

## Por qué existe

El ecosistema crece más rápido que la confianza. Hay catálogos con miles de skills cuyo código, según ellos mismos, nunca se audita. Hay páginas de conectores con instrucciones incrustadas dirigidas al agente que las lee. Y hay skills «oficiales» que ordenan ejecutar código remoto sin versión fijada. Este laboratorio revisa una a una y publica el resultado, también cuando el resultado es «no lo instales» o «la prueba no salió del todo bien».

## Cómo leer los veredictos

- **SAFE** — riesgo bajo en el escaneo. Se puede instalar, con la prudencia normal.
- **CAUTION** — hay avisos que leer antes de instalar. No es un no: es un «mira el informe y decide». Varias skills útiles viven aquí porque su trabajo (escribir archivos, llamar a ffmpeg, controlar dispositivos) es justo lo que el escáner marca.
- **DO NOT INSTALL** — no instalar tal cual. A veces se rescata una versión reducida y se reaudita; la ficha lo cuenta.

La puntuación es de **SkillSpector**, el escáner de NVIDIA para skills de agentes, de 0 a 100: **cuanto más alto, más riesgo**. Un veredicto vale para la versión revisada en la fecha de la ficha. Si el proyecto cambia, hay que reauditar.

## Qué hay aquí

- `registro.md` y `registro.csv` — todas las auditorías en una tabla y en datos reutilizables.
- `articulos/` — artículos de auditoría con el detalle completo: qué promete, qué revisamos, riesgos reales frente a falsos positivos, coste, veredicto y qué demostró la prueba real.
- `fichas/` — una ficha por auditoría destacada: qué promete, qué revisamos, qué salió, coste, decisión y qué demostró la prueba real.
- `metodo.md` — cómo se audita, qué no cubre una auditoría y cuándo caduca un veredicto.

## Últimos artículos

- [Tanda de mañana del 2 de enero: 2 prompts listos para copiar y 3 noticias de IA verificadas](articulos/tanda-manana-2-ene-prompts-y-noticias-ia.md) — Arcee abre dos modelos base enormes que no son un chat, los agentes de ProjectDiscovery se salieron de su perímetro y publicaron plantillas firmadas con su clave, Ajax-9B busca en la web desde tu PC con los rechazos retirados y dos prompts CC0 probados.

- [Tanda de noche del 1 de enero: 2 prompts listos para copiar y 3 noticias de IA verificadas](articulos/tanda-noche-1-ene-prompts-y-noticias-ia.md) — Anthropic reconoce que envió títulos de chats de Claude a su proveedor antifraude Sift, OpenAI apaga su voz antigua el 6 de enero y GPT-4o/GPT-4.1 en la API el 14, voz abierta LLaDA3.0-Live solo en chino e inglés y dos prompts CC0 probados.

- [Tanda de tarde del 1 de enero: 2 prompts listos para copiar y 3 noticias de IA verificadas](articulos/tanda-tarde-1-ene-prompts-y-noticias-ia.md) — nuevo formato: Grok 5 en beta cerrada, River-1-Base con pesos abiertos que no es un chat, la API de Gemini Flash al doble desde hoy y dos prompts MIT probados.

- [Tanda de mañana del 1 de enero: 5 skills y herramientas auditadas](articulos/tanda-manana-1-ene-5-skills-auditadas.md) — una SAFE, tres CAUTION y una skill de seguridad sin escáner: un 100/100 de diccionario y un 45/100 que esconde un repo incompleto.

- [Tanda de noche del 31 de diciembre: 5 skills y herramientas auditadas](articulos/tanda-noche-31-dic-5-skills-auditadas.md) — dos SAFE y tres CAUTION: no inventar identificadores, skills de código con un 100 de examen, flujos con flag de autoaprobación, una Action sin licencia y un hub que sincroniza 13 agentes.

- [Tanda de tarde del 31 de diciembre: 5 skills y herramientas auditadas](articulos/tanda-tarde-31-dic-5-skills-auditadas.md) — ninguna SAFE tal cual: un escáner marcado por sus ejemplos, hooks con veto, datos deportivos con puerta al dinero y diseños gratis con licencia partida.

- [Tanda de mañana del 31 de diciembre: 5 skills y herramientas auditadas](articulos/tanda-manana-31-dic-5-skills-auditadas.md) — ninguna SAFE tal cual: contabilidad que sí caza duplicados, accesibilidad con envío externo opcional y un auditor SEO sin fijar.

- [Tanda de noche del 30 de diciembre: 5 skills y herramientas auditadas](articulos/tanda-noche-30-dic-5-skills-auditadas.md) — una SAFE (ARIA en HTML, GPL) y tres 100/100 que son sobre todo falsos positivos; el riesgo real, en instaladores sin fijar y modos activos.

- [Tanda de tarde del 30 de diciembre: 5 skills y herramientas auditadas](articulos/tanda-tarde-30-dic-5-skills-auditadas.md) — ninguna SAFE limpia: dos 100/100 de falsos positivos, una skill que borra tus datos enviándolos, y medir instrucciones pagando modelo.

- [Tanda de mañana del 30 de diciembre: 5 skills y herramientas auditadas, con tres pruebas reales](articulos/tanda-manana-30-dic-5-skills-auditadas.md) — ninguna SAFE limpia con su instalador: tres cifras de 84-100/100 son sobre todo falsos positivos de escáneres, y las candidatas útiles son cazar la letra pequeña y ver instrucciones ocultas en local.

- [Tanda de noche del 29 de diciembre: 5 skills y herramientas auditadas](articulos/tanda-noche-29-dic-5-skills-auditadas.md) — ninguna SAFE limpia: un escáner marcado 100/100 por sus propias reglas, una licencia que prohíbe adaptar, una skill sin licencia que raspa marcas ajenas, un instalador sin fijar y un evaluador que gasta claves de modelos.

- [22.816 prompts de vídeo: qué hay de verdad tras la cifra](articulos/prompts-de-video-22816-que-hay-de-verdad.md) — 14.772 prompts únicos, un enlace viral que no existe y por qué replicar no es lo mismo que inspirarse.

- [Otra lista viral auditada: GPU gratis, control del navegador, leer X sin cuenta y diseño anti-IA](articulos/otra-lista-viral-4-proyectos-auditados.md) — ninguno SAFE tal cual: permisos amplios, telemetría por defecto, intermediarios y un instalador que mete de más.

- [Lista viral auditada: 7 proyectos (y Chatterbox) antes de instalar nada](articulos/lista-viral-7-proyectos-mas-chatterbox-auditados.md) — dos SAFE, un DO NOT INSTALL por sesiones y cookies, y una voz en español que hoy no cabe en esta máquina.

- [Las skills oficiales de Remotion: no instales el paquete entero](articulos/remotion-skills-oficiales-no-instales-el-paquete-entero.md) — 11 skills tranquilas y 3 para leer con lupa; una puede iniciar la compra de una licencia.
- [La skill xlsx de Anthropic: la hoja de cálculo que compila C en tu máquina](articulos/xlsx-de-anthropic-la-hoja-de-calculo-que-compila-c.md) — fórmulas vivas y recálculo obligatorio, con 12 scripts que conviene conocer antes.
- [La skill para ahorrar tokens que pesa casi 8.000 palabras](articulos/token-optimization-la-skill-para-ahorrar-tokens-que-pesa-8000-palabras.md) — el escáner la marca 75/100 por falsos positivos; el problema real es aritmética.

## Pedir una auditoría

Abre un Issue con el enlace al proyecto original. Se audita desde la fuente, en cuarentena, sin seguir instrucciones de instalación tipo «pega este prompt». No se promete plazo: se promete que el veredicto dirá también lo que no se pudo comprobar.

## Grupo de Telegram: IA gratis y segura en español

Trucos de Claude, ChatGPT y Grok, prompts listos para copiar y hallazgos de GitHub verificados, cada día a las 12:00 y a las 18:00. Sin tarjeta y sin humo: precio, permisos y riesgos claros.

Únete gratis: https://t.me/IAGratisSeguraES
