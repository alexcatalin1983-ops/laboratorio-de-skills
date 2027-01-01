# Tanda de tarde del 1 de enero: 2 prompts listos para copiar y 3 noticias de IA verificadas

Desde hoy las tandas ya no buscan skills ni conectores: traen prompts para las IA y noticias de IA, buscados en GitHub, en la red y en X, y verificados en la fuente original antes de publicar. Nada de rumores sin confirmar ni titulares inflados; si algo no se puede confirmar, se dice. Los prompts se adaptan al español cuando la licencia lo permite, con atribución, y se prueban de forma inocua cuando se puede, diciendo el límite de la prueba.

Resumen de hoy: Grok 5 entra en beta cerrada, River AI libera los pesos de un modelo base gigante que no es un chat, y la API de pago de Gemini Flash cuesta el doble desde hoy. Más dos prompts MIT probados: revisar código como un senior y explicar conceptos difíciles sin jerga.

## Noticias

### 1. Grok 5 entra en beta (31 de diciembre de 2026)

- **Fuente original:** https://x.ai/news/grok-5 (SpaceX Super Intelligence, publicado el 31 de diciembre de 2026; leído de vuelta el 1 de enero)
- **Qué cambia:** nuevo modelo frontera orientado a código, ingeniería y trabajo de conocimiento. La empresa lo describe como un transformer en bucle de 1,8 billones de parámetros entrenado con 100 billones de tokens en 220.000 GPU NVIDIA durante 11 días, y afirma que supera a los demás modelos públicos en sus benchmarks internos de ingeniería de SpaceX y Tesla. Esas cifras de rendimiento son de la propia empresa; el anuncio no da fecha de disponibilidad general.
- **Acceso y coste:** beta cerrada con solicitud de acceso; empresas, vía su equipo de cuenta. Precio de lista de la API: 2 $ por millón de tokens de entrada, 6 $ de salida y 0,2 $ en caché, con un 50 % de descuento durante la beta. El contexto largo de 1M llegará tras la beta a 3 veces el precio estándar. No es gratis ni está abierto a todo el mundo hoy: quien no esté en la beta no puede usarlo todavía.
- **Para quién importa:** para quien programa o hace ingeniería con IA y compara coste por tarea; para el usuario gratuito, de momento, solo como referencia de hacia dónde va el mercado.

### 2. River-1-Base: pesos abiertos de 2,66 billones de parámetros, pero no es un asistente (31 de diciembre de 2026)

- **Fuente original:** https://huggingface.co/riverai-org/River-1-Base (ficha del modelo y licencia, leídas el 1 de enero)
- **Qué cambia:** River AI publicó los pesos completos de un modelo base MoE de 2,66 billones de parámetros totales (52.800 millones activos por token), contexto nativo de 1M de tokens y 15,42 billones de tokens de entrenamiento, según su ficha. Ojo a la letra pequeña: es un checkpoint base preentrenado, **no** un modelo de chat ni ajustado a instrucciones. Los pesos ocupan 5,32 TB en 254 archivos: «abierto» no significa «ejecutable en casa».
- **Licencia y coste:** River Open Model License Agreement (vigente desde el 31 de diciembre de 2026), basada en Apache 2.0 con dos añadidos: si publicas un modelo creado o mejorado con él, su nombre debe incluir «River», y hay una política de uso aceptable. Descargar los pesos es gratis; ejecutarlos exige un clúster de GPU de centro de datos.
- **Para quién importa:** para equipos con infraestructura que quieran una base enorme sobre la que entrenar; para el resto, es una señal de que los pesos abiertos siguen escalando, no una herramienta de hoy.

### 3. La API de pago de Gemini 3.8 Flash y 3.6 Flash cuesta el doble desde hoy (1 de enero de 2027)

- **Fuente original:** https://ai.google.dev/gemini-api/docs/pricing (página oficial de precios de Google, leída el 1 de enero)
- **Qué cambia:** terminó el precio introductorio. En el nivel estándar de pago, Gemini 3.8 Flash y Gemini 3.6 Flash pasan de 0,75 a 1,50 $ por millón de tokens de entrada y de 3,75 a 7,50 $ por millón de salida (tokens de razonamiento incluidos). La entrada en caché pasa de 0,075 a 0,15 $ y su almacenamiento de 0,50 a 1,00 $ por millón de tokens y hora. Batch y Flex quedan a mitad de precio: 0,75 / 3,75 $.
- **Lo que no cambia:** el nivel gratuito sigue listado como gratuito en la misma página. Si usas Gemini gratis, hoy no pagas más; si pagas API, la misma factura de diciembre se duplica en enero sin cambiar de modelo.
- **Para quién importa:** para quien tenga automatizaciones pagando la API de Gemini: conviene revisar el consumo antes de que llegue la factura, y valorar Batch/Flex para lo que no urge.

## Prompts listos para copiar

Ambos salen de la colección Awesome Generative AI Prompts de gunjanjaswal en GitHub (https://github.com/gunjanjaswal/Awesome-Generative-AI-Prompts, actualizada el 27 de diciembre de 2026), con licencia MIT: se pueden copiar, adaptar y usar también comercialmente conservando el aviso de copyright. Aquí van adaptados al español. Sirven para ChatGPT, Claude y Gemini según la propia colección, y en general para cualquier IA de texto; usarlos en los planes gratuitos de esas IA no cuesta nada ni pide tarjeta por el prompt en sí.

### 4. Prompt: revisor de código experto

```
Actúa como un revisor de código senior con más de 15 años de experiencia. Revisa el siguiente código buscando:

1. Errores potenciales y casos límite
2. Optimizaciones de rendimiento
3. Vulnerabilidades de seguridad
4. Legibilidad y mantenibilidad
5. Incumplimientos de buenas prácticas

Da sugerencias concretas con ejemplos.

[PEGA TU CÓDIGO AQUÍ]
```

- **Prueba y límite:** probado en esta misma tanda aplicándolo a una función de juguete en Python que calcula una media sin comprobar la lista vacía: la revisión señaló la división por cero como caso límite principal y propuso la corrección con ejemplo, que es justo lo que el prompt pide en su punto 1. Límite: la prueba la hizo Muse, no ChatGPT, Claude ni Gemini, y con un fragmento diminuto; en código real la calidad dependerá del modelo y de cuánto contexto le des. No pegues código con claves ni datos privados en una IA externa sin pensar antes qué sale de tu máquina.

### 5. Prompt: explicador de conceptos sin jerga

```
Explica [CONCEPTO DIFÍCIL] como si yo fuera [PÚBLICO: un niño de 5 años / un principiante / alguien de otra profesión]:

Usa:
1. Analogías sencillas de la vida diaria
2. Nada de jerga (o explica los términos imprescindibles)
3. Ejemplos del mundo real
4. Descripciones visuales
5. Complejidad progresiva (empieza simple y sube)

Después añade:
- Una explicación un poco más técnica
- Errores comunes sobre el tema
- Por qué importa
- Recursos para seguir aprendiendo
```

- **Prueba y límite:** probado en esta tanda pidiendo explicar «la caché» como si el lector fuera cocinero: la respuesta siguió la estructura pedida (analogía de cocina primero, parte técnica después y errores comunes al final) sin colar jerga sin explicar. Límite: un solo concepto y un solo público; con temas donde la analogía engaña, el apartado de errores comunes es el que hay que leer con más ojo.

## Qué haríamos con esto

Si pagas la API de Gemini, hoy es el día de mirar tu consumo: el precio se ha duplicado sin cambiar el modelo, y el nivel gratuito sigue ahí para lo pequeño. Grok 5 y River-1-Base son dos caras de la misma semana —beta cerrada de pago frente a pesos abiertos impracticables en casa— y ninguno de los dos cambia lo que puedes hacer gratis hoy. Los dos prompts, en cambio, sí: cópialos, adapta las variables y úsalos en la IA que ya tengas.
