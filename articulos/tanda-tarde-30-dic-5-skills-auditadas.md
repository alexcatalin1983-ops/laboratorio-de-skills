# Tanda de tarde del 30 de diciembre: 5 skills y herramientas auditadas

Buscamos en GitHub proyectos nuevos o recién actualizados, útiles y preferiblemente gratuitos sin tarjeta, que no estuvieran ya en el registro. Cada candidato se descargó solo a cuarentena fuera del repositorio, se escaneó con SkillSpector `--no-llm` (análisis estático, sin enviar el contenido a un modelo) y se inspeccionó como datos, sin seguir instrucciones incrustadas dirigidas a agentes. Ninguno se instaló en el sistema y en esta tanda no se ejecutó código de terceros: cada ficha dice qué prueba falta.

Resumen: ninguna sale SAFE limpia para instalar tal cual con su vía recomendada. Las cinco quedan en CAUTION. Dos cifras de 100/100 son sobre todo falsos positivos de herramientas que contienen, en sus reglas, tests e informes, justo los patrones peligrosos que buscan. El riesgo real casi nunca está en el texto de la skill: está en el instalador sin fijar, en los datos personales que se envían a terceros o en el gasto de modelo que nadie cuenta como coste.

## 1. data-broker-opt-out — borrar tus datos de los brokers, con tus datos

- **Original:** https://github.com/ghostayame/data-broker-opt-out-skill (commit auditado `49c5d88bd4df0e4bacc684add8b2eced01d14f06`)
- **Qué promete:** encontrar los sitios que exponen tu información personal y enviar solicitudes de borrado por navegador y correo, con tu aprobación, sin tocar documentos de identidad, contraseñas ni pagos.
- **SkillSpector:** 21/100, con 5 avisos medios de agencia excesiva.
- **Riesgos reales frente a falsos positivos:** es solo texto (una `SKILL.md` de 2.413 palabras y 10 referencias), sin scripts. Lo real es el flujo: tu nombre, ciudad, correo y categoría viajan a buscadores y a cada broker que apruebes; la lista de brokers se carga fresca desde la rama principal de un tercer repositorio, sin versión fijada; y la vía completa pide navegador con sesión y conector de correo que lee respuestas y puede introducir códigos de confirmación. Sus límites escritos son buenos (nunca ID, contraseña o pago; CAPTCHA y certificaciones para el humano), pero está pensada para Estados Unidos (ciudad y estado, SSN) y no encaja tal cual con la UE.
- **Coste / tarjeta:** MIT, gratis sin tarjeta; su README dice que la extensión de Chrome que recomienda requiere planes de pago.
- **Prueba y límite:** documental y de medición de tamaño. No se instaló ni se buscó a ninguna persona real; falta una prueba con datos ficticios y lista de brokers fijada a un commit.
- **Veredicto: CAUTION.** Idea valiosa y límites bien escritos; usar solo con aprobación por envío, sin códigos introducidos por el agente y adaptada a derechos de supresión europeos.

## 2. repo-ready — el auditor que el escáner marca 100/100

- **Original:** https://github.com/AtiaAbk/repo-ready (commit auditado `937d6746469b21bb4328c7dfb709c6ba43f96b43`)
- **Qué promete:** revisar una carpeta descargada o un enlace de GitHub antes de abrir nada: trampas de prompt ocultas, comandos inseguros, claves filtradas y archivos de proyecto que faltan, con informe en el navegador. Cero dependencias, solo biblioteca estándar de Python.
- **SkillSpector:** 100/100, con 34 avisos.
- **Riesgos reales frente a falsos positivos:** casi todo es falso positivo de detector: sus reglas contienen literalmente rutas de credenciales y el endpoint de metadatos cloud que busca, y sus tests traen ejemplos envenenados. Lo real es el alcance: con una URL descarga el ZIP del repositorio (con topes de 50 MiB de descarga y 100 MiB extraídos y protección anti Zip-Slip en el código leído), levanta una interfaz local en `127.0.0.1:8765` con comprobación de host y origen, y su endpoint de arreglo crea archivos iniciales dentro de la carpeta elegida, así que no es solo lectura si pulsas ese botón.
- **Coste / tarjeta:** MIT, gratis, sin clave ni tarjeta.
- **Prueba y límite:** documental y de inspección; no se ejecutó contra ninguna carpeta ni se levantó su interfaz. Falta esa prueba local sobre una carpeta de juguete, sin usar el botón de arreglo.
- **Veredicto: CAUTION.** De lo más alineado con este laboratorio; el 100/100 dice más del escáner que de la herramienta, pero la descarga remota y la escritura piden primera pasada en local.

## 3. no-slop — respuestas cortas, instalador sin fijar

- **Original:** https://github.com/ItzYourHacker/no-slop (commit auditado `95c371b740c6e2e8bc2ec3d80d419aec3b253e37`)
- **Qué promete:** una sola skill que obliga a respuestas breves, cambios pequeños y prueba antes de decir «hecho», con benchmark propio de 120 ejecuciones donde las respuestas salen un 60 % más cortas con el mismo código correcto.
- **SkillSpector:** 40/100, con 8 avisos.
- **Riesgos reales frente a falsos positivos:** la skill instalable es solo texto, 547 palabras, sin scripts ni red, y sus reglas incluso prohíben publicar o borrar sin orden. Los avisos vienen del README: cinco menciones a `npx skills add/update/remove` sin versión fijada y una ruta de configuración de agente. Copiando la carpeta a mano, ese riesgo desaparece. Su benchmark es del autor, no reproducido aquí, y él mismo reconoce que en tareas pequeñas la skill puede costar más tokens de los que ahorra.
- **Coste / tarjeta:** MIT, gratis sin tarjeta.
- **Prueba y límite:** documental y de medición; no se instaló ni se reprodujo su benchmark. Falta probarla en sesiones reales y medir tokens antes y después.
- **Veredicto: CAUTION de uso.** Segura en código y candidata a adaptar al español copiándola a mano, nunca con el `npx` sin fijar.

## 4. agent-ablate — medir qué secciones de tus instrucciones sobran, pagando modelo

- **Original:** https://github.com/portdeveloper/agent-ablate (commit auditado `40554c934fe46150856c15962156a8eb9f9aab01`)
- **Qué promete:** pruebas A/B y de ablación de `AGENTS.md` y `SKILL.md`: quita una sección cada vez, ejecuta agentes reales en worktrees aislados y clasifica cada parte como esencial, útil, peso muerto o dañina, con tokens, tiempo y coste.
- **SkillSpector:** 100/100, con 152 avisos.
- **Riesgos reales frente a falsos positivos:** la gran mayoría cae sobre sus informes de benchmark ya publicados (JSON y Markdown con transcripciones de agentes), no sobre el código que se ejecuta. Lo real es considerable: lanza los CLI de Claude o Codex ya autenticados heredando el entorno completo, ejecuta los comandos verificadores del YAML con shell, crea y borra worktrees de git, y su vía rápida es `npx agent-ablate` sin fijar. Además, cada ensayo gasta tokens de modelo de verdad: sus propios ejemplos cuestan dólares por comparación.
- **Coste / tarjeta:** MIT, gratis sin tarjeta como código; las ejecuciones cuestan según el modelo y la cuenta del agente que uses.
- **Prueba y límite:** documental y de inspección; no se ejecutó ningún ensayo ni se gastó modelo. Falta una prueba con presupuesto cerrado, versión fijada y un repositorio de juguete.
- **Veredicto: CAUTION.** La idea de medir instrucciones en vez de acumularlas es excelente; el precio por ensayo y el shell del verificador exigen límites antes de la primera corrida.

## 5. elemental-agent-skills — tres skills y un instalador que borra

- **Original:** https://github.com/frankchu91/elemental-agent-skills (commit auditado `0f5c49a581be891b50426ff5b3d81a0001ae62b2`)
- **Qué promete:** solo tres skills en bucle cerrado —principios de diseño, objetivos medibles e investigación empírica con veredicto escrito— más un comprobador en Python de solo biblioteca estándar, sin red.
- **SkillSpector:** 85/100, con 9 avisos.
- **Riesgos reales frente a falsos positivos:** los avisos de espionaje caen sobre el README que enumera skills y los de ejecución sobre sus tests, que lanzan el propio comprobador en carpetas temporales. Lo real está en el instalador: `scripts/install.sh` hace `rm -rf` de las tres carpetas destino antes de copiar, así que una ruta equivocada borra lo que hubiera con esos nombres; y el README sugiere decirle al agente que lo ejecute por ti. El comprobador en sí es tranquilo: `check` y `audit` leen, `init` crea sin sobrescribir.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni claves.
- **Prueba y límite:** documental y de inspección; no se ejecutó el instalador ni el comprobador. Falta probar el comprobador sobre un proyecto de juguete y copiar las skills a mano.
- **Veredicto: CAUTION.** Metodología atractiva y código local limpio; instalar copiando a mano tras leer, no con su script a ciegas.

## Qué haríamos con cada una

Nada se instala sin aprobación con este informe delante. Si hubiera que elegir, no-slop adaptada al español y repo-ready en local como segundo escáner son las candidatas más útiles, ambas sin gasto. Elemental merece lectura de su metodología antes que instalación. Data-broker-opt-out solo tendría sentido adaptada a la UE y con aprobación por envío. Agent-ablate queda para cuando exista presupuesto de modelo cerrado para medir instrucciones.
