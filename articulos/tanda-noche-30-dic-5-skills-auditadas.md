# Tanda de noche del 30 de diciembre: 5 skills y herramientas auditadas

Buscamos en GitHub proyectos nuevos o recién actualizados, útiles y preferiblemente gratuitos sin tarjeta, que no estuvieran ya en el registro. Cada candidato se descargó solo a cuarentena fuera del repositorio, se escaneó con SkillSpector `--no-llm` (análisis estático, sin enviar el contenido a un modelo) y se inspeccionó como datos, sin seguir instrucciones incrustadas dirigidas a agentes. Ninguno se instaló en el sistema y en esta tanda no se ejecutó código de terceros: cada ficha dice qué prueba falta.

Resumen: una sale SAFE en código (SKILLZ, con licencia GPL) y cuatro quedan en CAUTION. Tres cifras de 100/100 son sobre todo falsos positivos: dos herramientas que buscan patrones peligrosos y un paquete de skills que describe peligros para evitarlos. El riesgo real está en lo de siempre: instaladores sin versión fijada, comandos que escriben o borran, claves de API para evaluaciones en vivo y modos activos que se registran en webs ajenas.

## 1. SkillBlock — cazar anuncios ocultos en skills, con permiso para limpiar

- **Original:** https://github.com/chen9965/skillblock (commit auditado `58bbed975d1fc50819ddf9be045de63ab7d68cdb`)
- **Qué promete:** que tu propio agente rastree publicidad forzada y enlaces de referido en skills de terceros hasta el archivo y la línea exactos, distinguiendo atribución legítima de promoción encubierta. Sin modelo aparte ni clave de API.
- **SkillSpector:** 100/100, con 15 avisos.
- **Riesgos reales frente a falsos positivos:** gran parte es falso positivo de detector: sus reglas y tests contienen los patrones de referido y credenciales que busca. Lo real es el alcance de su CLI opcional en Node: escanea carpetas de skills de varios clientes en tu carpeta personal, su comando de limpieza reescribe archivos (con copia de seguridad y restauración según el código leído), puede clonar repositorios remotos con git para revisarlos antes de instalar y trae un hook opcional que filtra la salida mostrada. La vía de instalación recomendada es `npx skills add` sin versión fijada. La revisión solo lectura, en cambio, no cambia nada y no hace peticiones de red propias.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni claves.
- **Prueba y límite:** documental y de inspección; no se ejecutó su CLI ni su hook. Falta probarlo en solo lectura sobre una skill de juguete con un referido plantado.
- **Veredicto: CAUTION.** Idea muy alineada con este laboratorio; usar primero en revisión sin cambios, copiando la skill a mano, y tratar la limpieza automática como escritura que exige diff previo.

## 2. mcp-skill-gate — un linter de skills y MCP que también puede gastar

- **Original:** https://github.com/xiaoyuCR7/mcp-skill-gate (commit auditado `ebf0c238048604d8fe588821d54f84ff081da451`)
- **Qué promete:** puerta de CI para `SKILL.md` y servidores MCP: errores de especificación, descripciones vagas, colisiones de activación entre skills, inyección en descripciones de herramientas, secretos y presupuesto de tokens del catálogo, sin claves ni red en el lint básico.
- **SkillSpector:** 100/100, con 136 avisos.
- **Riesgos reales frente a falsos positivos:** la mayoría cae sobre sus reglas, ejemplos envenenados de demostración, workflows de publicación y documentación que cita los patrones peligrosos. Lo real: se instala con `pip install` o `uvx` sin versión fijada en los ejemplos, su modo `--fix` reescribe archivos, puede auditar las skills instaladas de varios clientes en tu máquina, y su evaluación en vivo opcional lee claves de OpenAI o Anthropic del entorno y gasta modelo. La única dependencia de ejecución declarada es PyYAML.
- **Coste / tarjeta:** MIT, gratis sin tarjeta; la evaluación en vivo cuesta según el modelo y la clave que pongas.
- **Prueba y límite:** documental y de inspección; no se instaló ni se ejecutó el linter. Falta una pasada con versión fijada sobre una carpeta de juguete, sin `--fix` y sin evaluación en vivo.
- **Veredicto: CAUTION.** El lint local y offline es justo lo que un laboratorio así necesita; la parte de evaluación con claves debe quedar apagada por defecto.

## 3. muse-hard-lessons-skills — diez lecciones de fallos reales, marcadas 100/100

- **Original:** https://github.com/OatruDev/muse-hard-lessons-skills (commit auditado `76235cf9e19d985601e0b6d46398565101628499`)
- **Qué promete:** diez skills cortas nacidas de errores reales de un asistente: auditar herramientas virales antes de instalarlas, no quemar créditos de generación de pago, cupones que no aplican, barridos de correo completos, segundas opiniones entre modelos y evaluación de skills con criterio de seguridad, fiabilidad y encaje.
- **SkillSpector:** 100/100, con 36 avisos.
- **Riesgos reales frente a falsos positivos:** casi todo es falso positivo: no hay código, ni scripts, ni instalador; son diez archivos de texto que mencionan cookies, autoactualización y permisos precisamente para prohibirlos, y el escáner marca las palabras. Lo real es de uso, no de código: una skill manda consultar a otros modelos en el navegador (el material que les enseñes sale de tu sesión), otra barre el correo completo y otra trae reglas muy concretas de su autor que hay que adaptar. Su propio README rechaza el patrón «pega este enlace y que el agente se lo instale»: leer y copiar la carpeta a mano.
- **Coste / tarjeta:** MIT, gratis sin tarjeta; README también en español.
- **Prueba y límite:** documental y de medición (unas 10.600 palabras entre las diez); ninguna se instaló ni se probó en sesión real. Falta elegir una, adaptarla y medir si cambia el comportamiento sin inflar el contexto.
- **Veredicto: CAUTION de uso.** Seguras en código y de lo más afín a nuestras reglas que ha pasado por el laboratorio; candidatas a adaptar copiando a mano, no el paquete entero de golpe.

## 4. SKILLZ — ARIA en HTML sin adornos, la SAFE de la tanda

- **Original:** https://github.com/stevefaulkner/SKILLZ (commit auditado `0add56dc08b10a6c26f6ca91c3fbbcd2e1cbfeb9`)
- **Qué promete:** una skill que condensa la especificación W3C ARIA in HTML: qué roles y atributos `aria-*` permite cada elemento, con niveles de error y aviso y corrección propuesta, distinguiendo conformidad de marcado de accesibilidad real.
- **SkillSpector:** 12/100, con 3 avisos.
- **Riesgos reales frente a falsos positivos:** los avisos caen sobre la licencia y sobre no declarar alcance de herramientas; la skill es solo texto, unas 1.874 palabras, sin red. El único código es un corredor de casos en Python de biblioteca estándar que imprime preguntas o puntúa un JSON de respuestas que le pases: lee archivos locales, no escribe. Detalles a tener en cuenta: el archivo se llama `skill.md` en minúscula y el README duplica el contenido, así que conviene copiar una sola versión.
- **Coste / tarjeta:** gratis sin tarjeta, pero licencia GPL-3.0: adaptar y redistribuir obliga a mantener la misma licencia, a diferencia del MIT del resto de la tanda.
- **Prueba y límite:** documental y de inspección; no se ejecutó su corredor de casos ni se contrastó contra una página real. Falta esa prueba con HTML propio y comparar con la especificación vigente.
- **Veredicto: SAFE.** La única limpia de la noche; útil como complemento de auditoría de accesibilidad, respetando su licencia.

## 5. is-agent-ready — preparar tu web para agentes, con modos que actúan

- **Original:** https://github.com/erkamyaman/is-agent-ready (commit auditado `db6e84204fd3c9e1daa1d13e287480e17aae6883`)
- **Qué promete:** CLI en Rust y skill para auditar e implementar webs legibles por agentes: `llms.txt`, MCP público, tarjetas de agente, descubrimiento de comercio y DNS, con observaciones sin puntuación propia.
- **SkillSpector:** escaneo del repo completo sin terminar en 170 s por su tamaño y documentación; superficie instalable escaneada aparte: `SKILL.md` 0/100 y paquete npm 10/100. Se dice tal cual: no es un escaneo completo.
- **Riesgos reales frente a falsos positivos:** la skill en sí es texto con buenos límites escritos (distingue auditar de autorizar cambios, avisa de no enviar URL privadas a escáneres de terceros). Lo real está en la herramienta: se recomienda `npx @erkamyaman/is-agent-ready` sin versión fijada, que descarga un binario nativo; la auditoría hace peticiones a la web objetivo y consultas DNS a resolvers de Cloudflare y Google; su modo activo se registra dos veces en el sitio y guarda y borra datos, pensado solo para webs propias con permiso; y el seguimiento de citas en vivo pide claves de OpenAI y Perplexity y hace peticiones facturables. Hay además una carpeta de arreglo que escribe archivos.
- **Coste / tarjeta:** MIT, gratis sin tarjeta para auditar; las citas en vivo cuestan según proveedor.
- **Prueba y límite:** documental y de inspección, con escaneo parcial declarado; no se ejecutó el CLI contra ninguna web. Falta compilar desde el código con versiones fijadas y auditar una web propia en solo lectura.
- **Veredicto: CAUTION.** Interesante para quien publique una web y quiera agentes como lectores; nunca con el `npx` sin fijar ni el modo activo sobre webs ajenas.

## Qué haríamos con cada una

Nada se instala sin aprobación con este informe delante. Si hubiera que elegir, SKILLZ como referencia ARIA y una o dos skills de muse-hard-lessons adaptadas a mano son las candidatas más útiles, ambas sin gasto. SkillBlock y mcp-skill-gate merecen prueba local en solo lectura como segundos escáneres del laboratorio, con versión fijada. Is-agent-ready queda para cuando haya una web propia que preparar para agentes.
