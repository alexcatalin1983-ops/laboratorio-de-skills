# Tanda de noche del 1 de enero: 2 prompts listos para copiar y 3 noticias de IA verificadas

Las tandas traen prompts para las IA y noticias de IA buscados en GitHub, en la red y en X, verificados en la fuente original antes de publicar. Nada de rumores sin confirmar ni titulares inflados; si algo no se puede confirmar, se dice. Los prompts se adaptan al español cuando la licencia lo permite y se prueban de forma inocua cuando se puede, diciendo el límite de la prueba.

Resumen de esta noche: Anthropic reconoce que envió títulos de chats de Claude a un proveedor antifraude, OpenAI apaga modelos de voz el 6 de enero y GPT-4o/GPT-4.1 en su API el 14, y Ant Group libera un modelo de voz abierto que escucha mientras habla (solo chino e inglés). Más dos prompts en dominio público CC0 probados: entrevistador de trabajo y hoja de cálculo de texto.

## Noticias

### 1. Anthropic: títulos de chats de Claude fueron a parar a Sift, su proveedor antifraude (aviso actualizado el 1 de enero de 2027)

- **Fuente original:** https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider (centro de ayuda de Claude, actualizado el 1 de enero de 2027; leído de vuelta esta noche)
- **Qué cambia:** Anthropic dice que descubrió recientemente que envió sin querer títulos de chats, proyectos y artefactos a Sift, la empresa que usa para detectar cuentas falsas y fraude, y en casos limitados también datos de ubicación móvil. Su frase es clara: Sift no necesita todos esos datos y no debían haberlos enviado. Están corrigiéndolo para todos los usuarios y Sift trabaja con ellos para borrar los datos de sus sistemas; la investigación sigue abierta y actualizarán la página si encuentran más envíos erróneos.
- **Alcance según el aviso:** en Claude web y Claude Desktop, en todos los planes, los títulos se enviaron de junio de 2024 a diciembre de 2026; también hubo periodos en Claude Code y Claude Duet durante 2026. Un título suele ser un resumen automático, pero puede citar tu prompt palabra por palabra. Anthropic afirma que no se compartieron conversaciones completas ni peticiones de la API, y que Sift le ha asegurado que no usa los títulos para entrenar sus modelos. La ubicación solo pudo recogerse si diste permiso de ubicación a la app móvil, en versiones publicadas entre septiembre de 2025 y julio de 2026.
- **Qué hacer y para quién importa:** si usas Claude en iOS o Android, comprueba que la app sea la versión 1.260709 o posterior; en web, refresca las pestañas abiertas y reinicia Claude Desktop. Importa a cualquiera que use Claude, también gratis: el título de un chat puede nombrar un cliente, un proyecto o un tema sensible aunque la conversación entera no saliera.

### 2. OpenAI apaga su voz antigua el 6 de enero y GPT-4o/GPT-4.1 en la API el 14 (calendario oficial, leído el 1 de enero de 2027)

- **Fuente original:** https://platform.openai.com/docs/deprecations/ (página oficial de retiradas de la API de OpenAI, leída esta noche)
- **Qué cambia:** el 6 de enero de 2027 dejan de aceptar peticiones `tts-1`, `tts-1-hd` y `gpt-4o-mini-tts` (con sus versiones fechadas). El sustituto recomendado, `gpt-realtime-2.1-mini`, **no** funciona en el endpoint actual `/v1/audio/speech`: hay que migrar a la Realtime API, así que no es cambiar una línea, es reescribir la llamada, y OpenAI avisa de que la voz generada puede no coincidir palabra por palabra con el texto. El 14 de enero se apagan en la API `gpt-4o`, `gpt-4o-mini`, `gpt-4.1` y `gpt-4.1-mini` con sus versiones fechadas y los modelos afinados sobre ellos; el sustituto recomendado es `gpt-6-luna`. El 20 de enero sigue otra oleada de modelos realtime y de audio antiguos.
- **Lo que no cambia:** esto es el calendario de la **API**. La propia página aclara que un aviso de retirada que solo cubra ChatGPT o Codex no fija fecha de apagado en la API, y al revés: estas fechas no anuncian cuándo salen esos modelos de ChatGPT. Si solo usas ChatGPT en la web o la app, el 6 y el 14 no te apagan nada.
- **Para quién importa:** para quien tenga automatizaciones pagando la API de OpenAI con esos identificadores: quedan 5 días para la voz y 13 para GPT-4o/4.1. Busca esos nombres en tu código hoy, no el día del apagado.

### 3. LLaDA3.0-Live: voz abierta que escucha mientras habla, pero solo en chino e inglés (pesos publicados el 28 de diciembre de 2026)

- **Fuente original:** https://github.com/inclusionAI/LLaDA3.0-Live (repositorio de Inclusion AI, AntAfu y Venus Team, de Ant Group; licencia Apache 2.0, leído esta noche)
- **Qué cambia:** un modelo de voz a voz full-duplex de código abierto: sigue escuchando mientras habla, aguanta un «ajá» breve sin cortarse y se pausa si le interrumpes; según sus autores, se detuvo 600 ms después de empezar una interrupción y respondió 990 ms después de terminar, de media, en Full-Duplex-Bench v1.5, con 94,3/100 en la prueba de dinámica conversacional de Artificial Analysis. Esas cifras son de los propios autores, sin reproducción independiente que hayamos podido confirmar. Por dentro: un Thinker MoE de 7.900 millones de parámetros que activa 1.300 millones por token y un Talker que genera audio a 24 kHz. También puede delegar tareas a un agente en segundo plano y aceptar cambios de instrucción por voz mientras trabaja.
- **Licencia, coste y límites:** Apache 2.0, uso comercial incluido; descargar los pesos es gratis y no hay API alojada oficial que pagar. Pero no es un asistente en español: solo chino e inglés. La demo web pide Linux, Python 3.12 y una GPU NVIDIA con BF16; hay versión GGUF para ejecutarlo en local con llama.cpp (CPU incluida) y el Talker suelto sirve como síntesis de voz. El checkpoint incluye código Python personalizado que se ejecuta al cargar: revísalo antes de activar `trust_remote_code`.
- **Para quién importa:** para quien experimente con voz en local y quiera un modelo abierto de verdad, con licencia permisiva. Para usarlo hoy en español, no: es una señal de hacia dónde va la voz abierta, no una herramienta para tu casa todavía.

## Prompts listos para copiar

Ambos salen de prompts.chat (antes Awesome ChatGPT Prompts), https://github.com/f/prompts.chat, cuya colección de prompts está dedicada al dominio público con CC0 1.0: se pueden copiar, adaptar y usar también comercialmente sin pedir permiso. Aquí van adaptados al español. Según la propia colección sirven para ChatGPT, Claude, Gemini, Llama, Mistral y en general cualquier IA de texto; usarlos en los planes gratuitos de esas IA no cuesta nada ni pide tarjeta por el prompt en sí.

### 4. Prompt: entrevistador de trabajo

```
Quiero que actúes como entrevistador. Yo seré el candidato y tú me harás las preguntas de la entrevista para el puesto de [PUESTO: por ejemplo, técnico de mantenimiento industrial].

Haz solo de entrevistador: no escribas toda la conversación de golpe. Hazme las preguntas de una en una, como en una entrevista real, y espera mi respuesta antes de seguir. No escribas explicaciones fuera de la entrevista.

Mi primera frase es: «Hola».
```

- **Prueba y límite:** probado en esta tanda con el puesto de técnico de mantenimiento industrial: la respuesta fue solo el saludo y la primera pregunta (experiencia previa), sin adelantar el resto de preguntas ni colar explicaciones, que es justo lo que el prompt pide. Límite: la prueba la hizo Muse, no ChatGPT, Claude ni Gemini, y solo el arranque; en una entrevista larga algunos modelos tienden a resumir o a dar consejos sin que se los pidas. Si quieres corrección al final, pídela al terminar, no en el prompt inicial.

### 5. Prompt: hoja de cálculo de texto

```
Quiero que actúes como una hoja de cálculo de texto. Me responderás solo con la tabla de texto de 10 filas, con los números de fila y las letras de columna de la A a la L. La primera cabecera de columna irá vacía, para referenciar el número de fila.

Yo te diré qué escribir en las celdas y tú responderás solo con el resultado de la tabla como texto, nada más. Sin explicaciones. Te escribiré fórmulas y las ejecutarás, respondiendo solo con la tabla resultante.

Primero, respóndeme con la hoja vacía.
```

- **Prueba y límite:** probado en esta tanda metiendo 12 en A1, 30 en A2 y la fórmula de suma en A3: la tabla devuelta trajo el 42 en A3 y nada de texto fuera de la tabla. Límite: una suma de dos celdas es lo más fácil que hay; una IA de texto no es una hoja de cálculo de verdad y puede fallar en aritmética larga, fechas o referencias cruzadas sin avisar. Úsalo para borradores y para aprender fórmulas, no para contabilidad real: eso, a una hoja de cálculo de verdad.

## Qué haríamos con esto

Si usas Claude, actualiza la app y refresca pestañas hoy: es gratis y es lo que pide el propio aviso. Si pagas la API de OpenAI, busca `tts-1` y `gpt-4o` en tu código antes del 6 y del 14 de enero. LLaDA3.0-Live es la buena noticia de fondo —voz abierta con Apache 2.0— aunque todavía no hable español. Y los dos prompts CC0 se copian tal cual en la IA que ya tengas.
