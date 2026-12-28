# Fichas de veredicto


---

## Ficha 1 · SAFE — gemini-frontend-design

**Veredicto: SAFE · SkillSpector 0/100 · Auditada el 27 de diciembre de 2026**

**Qué promete.** Es la skill principal de diseño de Google para agentes: dirección visual, tipografía, color, imagen y movimiento para construir webs e interfaces pulidas siguiendo el encargo, en lugar de que cada resultado parezca de un sitio distinto.

**Qué revisamos.** La lista que circulaba como «11 habilidades de diseño oficiales de Google» no eran 11 skills: eran 5 skills y 6 recursos de otro tipo. Esta es una de las 5. Se descargó en cuarentena y se escaneó con SkillSpector en modo estático antes de instalar nada.

**Qué salió.** 0/100, sin avisos. No pide ejecutar código remoto, no lee credenciales y no envía datos fuera: es guía de diseño, no un programa que actúe por su cuenta.

**Coste.** Gratis. Sin tarjeta, sin cuenta de pago, sin claves.

**Decisión.** Instalada, junto a enhance-prompt (7/100 SAFE) y a11y-debugging (0/100 SAFE), y verificada en el catálogo de skills. De la misma lista, extract-design-md (44/100 CAUTION) y modern-web-guidance (100/100 DO NOT INSTALL) no se instalaron tal cual: que una skill sea «oficial» no exime de auditarla.

**Para quién.** Para quien construya webs o interfaces con un agente y quiera un criterio visual consistente. No sustituye a un diseñador: ordena el trabajo del agente.

**Límite de esta ficha.** El 0/100 habla de riesgo del código y las instrucciones, no de calidad estética. La calidad se comprueba usándola, proyecto a proyecto.

---

## Ficha 2 · CAUTION — video_code_studio (versión reducida)

**Veredicto: CAUTION · SkillSpector 46/100 · Auditada el 27–28 de diciembre de 2026**

**Qué promete.** Analizar un vídeo de referencia en local con Python y ffmpeg, sin dependencias ni APIs de pago: detección de cortes, paleta de colores, forma de onda, BPM y fotogramas por plano, con un dossier en tres niveles pensado para ahorrar tokens. Original en chino, con soporte de español, licencia MIT.

**Qué revisamos.** El repositorio completo (zhenbai123/GPT-code-video-skills) escaneó **95/100, DO NOT INSTALL**. Al inspeccionar los avisos, gran parte eran falsos positivos: el repo advierte contra `curl | bash` en seis idiomas y el escáner lo marcó como si lo ejecutara, además de penalizar el uso de subprocess para llamar a ffmpeg, que es justo su trabajo. Pero había un punto real: `skill_finder.py` buscaba en vivo en la API de GitHub, es decir, código que sale a la red sin que lo pidas.

**Qué hicimos.** En lugar de instalar el repo tal cual o descartarlo entero, se preparó una versión reducida: fuera `skill_finder.py`, fuera los README en otros idiomas y la skill traducida al español. La reducida escaneó **46/100, CAUTION**, por avisos inherentes a lo que hace: escribir archivos de salida y llamar a ffmpeg por subprocess. Sin lectura de credenciales, sin envío de datos y sin código ofuscado detectados.

**Coste.** Gratis y local. Sin tarjeta y sin APIs de pago.

**Decisión.** Instalada con aprobación expresa tras ver el informe, que es lo que CAUTION significa en este laboratorio: no es un no, es un «léelo antes». Y se probó de verdad: analizó en español un vídeo de prueba de 6 segundos generado con ffmpeg.

**Lo que la prueba no demostró.** Fusionó dos escenas claras en un solo clip (detectó 2 cortes en vez de 3). Su detección de cortes debe revisarse con vídeos reales antes de fiarse para trabajo fino. Publicamos también eso: un veredicto que solo cuenta lo bueno no es un veredicto.

**Para quién.** Para quien analice vídeos de referencia y quiera el dossier sin pagar APIs. Si necesitas detección de cortes precisa al fotograma, verifica cada resultado.

---

## Ficha 3 · DO NOT INSTALL — modern-web-guidance

**Veredicto: DO NOT INSTALL · SkillSpector 100/100 · Auditada el 27 de diciembre de 2026**

**Qué promete.** Guía web moderna de Google para agentes: cómo construir webs actuales con las prácticas recomendadas. Sobre el papel, exactamente lo que querrías instalar.

**Qué revisamos.** Descarga en cuarentena y escaneo estático con SkillSpector, igual que el resto de la lista de diseño de Google. Sus compañeras salieron SAFE o CAUTION; esta salió **100/100**, la puntuación máxima de riesgo.

**El problema.** La skill ordena ejecutar su paquete con `npx` y la etiqueta `latest`, sin versión fijada. Traducido: cada vez que se usa, descarga y ejecuta el código más reciente que haya publicado quien controle ese paquete, sin que nadie lo haya revisado. Hoy puede ser código legítimo de Google; el mecanismo sigue siendo «ejecuta lo que haya, sin mirar». Eso es justo lo que una auditoría intenta evitar, y ningún contenido de guía compensa ese patrón.

**Coste.** Gratis, pero el coste no es el problema: es el mecanismo de ejecución.

**Decisión.** No instalada tal cual. El contenido útil se rescató en una skill propia (`diseno_google`, 7/100 SAFE) con versiones seguras de la guía web moderna y de la extracción de estilo, sin el `npx` sin fijar.

**Para quién.** Para nadie, en su forma original. Si el proyecto fija una versión concreta y verificable, se reaudita y se actualiza esta ficha: el veredicto es sobre la versión revisada, no una condena eterna.

**La lección.** «Oficial» y «seguro de instalar» son cosas distintas. Tres skills de la misma lista oficial salieron SAFE y esta salió 100/100. Por eso se audita una a una.

---

## Plantilla de ficha

- **Veredicto y cifra:** SAFE / CAUTION / DO NOT INSTALL · SkillSpector X/100 · fecha de auditoría.
- **Qué promete:** en lenguaje llano, sin copiar el marketing.
- **Qué revisamos:** origen, cuarentena, escaneo e inspección de los avisos.
- **Qué salió:** riesgos reales separados de falsos positivos.
- **Coste:** gratis, de pago, tarjeta exigida o riesgo para la cuenta.
- **Decisión:** instalada, adaptada, aparcada o descartada, y por qué.
- **Prueba real:** qué se ejecutó de verdad y qué no demostró.
- **Para quién:** y para quién no.
- **Límite:** qué no cubre esta ficha y cuándo hay que reauditar.
