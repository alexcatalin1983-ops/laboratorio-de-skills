# Tanda de noche del 29 de diciembre: 5 skills y herramientas auditadas antes de instalar nada

Buscamos en GitHub proyectos nuevos o recién actualizados, útiles y preferiblemente gratuitos sin tarjeta, que no estuvieran ya en el registro. Cada candidato se descargó solo a cuarentena fuera del repositorio, se escaneó con SkillSpector `--no-llm` (análisis estático, sin enviar el contenido a un modelo) y se inspeccionó como datos, sin seguir instrucciones incrustadas dirigidas a agentes. Ninguno se instaló. Ningún código de las candidatas se ejecutó en esta tanda: las pruebas fueron documentales y de inspección, y en cada ficha se dice qué prueba falta.

Resumen: ninguna sale SAFE limpia para instalar tal cual. Las cinco quedan en CAUTION, cada una por un motivo distinto: falsos positivos de un escáner que se escanea a sí mismo, una licencia que prohíbe adaptar, una skill sin licencia que ordena raspar marcas ajenas, un instalador `npx` sin versión fijada y un marco de evaluación que gasta claves de modelos de pago.

## 1. SkillAnvil — el escáner que SkillSpector marca 100/100

- **Original:** https://github.com/TheGhost-s/skillanvil (commit auditado `8d8292aa01cdc07035b5ccd9d945ba8b7dc4577c`, creado el mismo 29 de diciembre)
- **Qué promete:** auditar, comprimir, sincronizar y empaquetar skills `SKILL.md` entre seis agentes, con CLI sin dependencias, extensión de Chrome y acción de GitHub.
- **SkillSpector:** 100/100 en la superficie completa del repositorio; 0/100 en su skill de ejemplo `examples/safe-pr-checklist`.
- **Riesgos reales frente a falsos positivos:** casi todo el 100/100 es falso positivo esperable: sus reglas, su documentación y sus tests contienen literalmente los patrones que un escáner busca (rutas de credenciales, comandos de tubería a shell, frases de inyección) porque su trabajo es detectarlos. Lo real es otra cosa: la CLI escribe archivos (sincroniza, comprime con `--write`, empaqueta ZIP y borra el ZIP anterior si existe), la extensión de Chrome pide acceso a varios dominios de catálogos de skills, la documentación sugiere `npx skillanvil` sin versión fijada y hay una parte comercial (Pro Skill Vault, 19 $ individual y 129 $ equipo) con licencia comercial separada del MIT de la CLI.
- **Coste / tarjeta:** CLI MIT gratis sin tarjeta; el paquete Pro es de pago. No se pidió tarjeta para auditar.
- **Prueba y límite:** documental y de inspección del código como texto. No se ejecutó la CLI; falta una prueba inocua aislada auditando una skill de juguete en una carpeta desechable, con aprobación previa.
- **Veredicto: CAUTION.** Interesante como segundo escáner junto a SkillSpector, pero es un proyecto de un día, escribe en disco y no se instala sin informe y aprobación.

## 2. Cognitive Fusion free checks — 14 comprobaciones de gobernanza, con embudo de pago

- **Original:** https://github.com/djaredj/cognitive-fusion-free-checks (commit auditado `99f6725f30bcfabad57b4aa23eaca844573c367d`)
- **Qué promete:** 14 autocomprobaciones gratuitas de riesgos de IA (agentes huérfanos, procedencia de conectores, supervisión humana…) como skills de solo texto.
- **SkillSpector:** máximo 7/100 entre las 14 skills; 13 salen a 0/100.
- **Riesgos reales frente a falsos positivos:** en código, casi nada: son 14 archivos `SKILL.md` sin scripts ni red. El aviso es de licencia y de embudo: CC BY-NC-ND 4.0 prohíbe uso comercial y obras derivadas, así que no se pueden traducir ni adaptar al español para este laboratorio, y cada comprobación termina enlazando un kit de pago de 97 a 197 $. Su README además propone instalar con `npx skills add` sin versión fijada; copiar la carpeta a mano evita ese paso.
- **Coste / tarjeta:** gratis sin tarjeta; kits completos de pago opcionales.
- **Prueba y límite:** documental: se contaron y leyeron las 14 skills. No se ejecutó ninguna comprobación contra un sistema real; falta probarla con datos ficticios.
- **Veredicto: CAUTION por licencia.** Segura en código, pero no reutilizable ni adaptable aquí.

## 3. SaaS Website Redesign Skill — rediseñar raspando la marca ajena, y sin licencia

- **Original:** https://github.com/rahulloyal/saas-website-redesign-skill (commit auditado `059595a8bc15655227a9ec4f863060cad9af3c87`, creado el 29 de diciembre)
- **Qué promete:** una skill que primero raspa la identidad real de cualquier web (colores, logo, favicon, fotografía, datos de fundadores, métricas y textos) y luego la rediseña con un sistema visual editorial.
- **SkillSpector:** 34/100.
- **Riesgos reales frente a falsos positivos:** los avisos del escáner son rutas de configuración de agentes en su guía de compatibilidad, es decir, dónde instalar la skill, no robo de credenciales. Lo real: el repositorio no trae archivo de licencia, así que por defecto no concede permiso de reutilización, y la instrucción central es extraer y reutilizar activos de marca, fotos y textos de terceros, con el riesgo legal y de derechos que eso implica si la web no es tuya. Son solo texto y capturas (29 MB de imágenes), sin scripts.
- **Coste / tarjeta:** gratis sin tarjeta, pero sin licencia clara.
- **Prueba y límite:** documental y de inspección. No se raspó ninguna web; falta, si acaso, una prueba sobre una web propia con permiso.
- **Veredicto: CAUTION.** Como inspiración de diseño puede valer; como instrucción de copiar marcas ajenas, no.

## 4. Three.js game rendering skills — 14 skills de juegos, instalador sin fijar

- **Original:** https://github.com/marginsystems/threejs-game-rendering (commit auditado `2406012a70f9e6839942035ef25893f9e13da339`)
- **Qué promete:** 14 skills de desarrollo de juegos con Three.js (renderizado, animación, físicas, multijugador, rendimiento…) nacidas de juegos reales en el navegador.
- **SkillSpector:** entre 0/100 y 22/100 en las 14 skills de `skills/` (superficie instalable; el repo completo pesa 67 MB).
- **Riesgos reales frente a falsos positivos:** los avisos de «exfiltración» son descargas declaradas de activos de Poly Haven y de Hugging Face en dos skills concretas, con procedencia y licencia que hay que acreditar. Lo real: la instalación recomendada es `npx threejs-skills` sin versión fijada, varias skills traen scripts Python que escriben archivos y descargan activos, una menciona un MCP de GPU en la nube al que se subiría el árbol de trabajo, y hay un paquete opcional de animaciones de 29 $.
- **Coste / tarjeta:** MIT gratis sin tarjeta; paquete opcional de pago y activos de terceros con sus licencias.
- **Prueba y límite:** documental y de inspección de las 14 skills. No se ejecutó el instalador ni ningún script; falta probar una skill suelta copiada a mano en un proyecto de juguete.
- **Veredicto: CAUTION selectivo.** Copiar a mano solo la skill necesaria, nunca el instalador sin fijar.

## 5. Coder Eval — probar skills de verdad, gastando claves de modelos

- **Original:** https://github.com/UiPath/coder_eval (commit auditado `ceeb2c153f88fd2583ec030a9d7a560d28e8f2bb`)
- **Qué promete:** un marco para evaluar agentes y skills con tareas YAML, sandbox, puntuación ponderada y puerta en CI; «Playwright para agentes de código».
- **SkillSpector:** entre 0/100 y 21/100 en las 6 skills de su plugin `plugins/coder-eval/skills` (superficie instalable; el repo completo tiene 1.739 archivos y 44 MB, no se escaneó entero).
- **Riesgos reales frente a falsos positivos:** los avisos son frases de ejemplo en las skills, no exfiltración. Lo real es el coste y el alcance: para evaluar hay que instalar el paquete Python, darle claves de API del agente que se pruebe y pagar cada ejecución del modelo; el sandbox puede ser carpeta temporal o Docker, y solo Docker es la frontera fuerte según su propia documentación.
- **Coste / tarjeta:** Apache 2.0 gratis sin tarjeta para el código; las ejecuciones cuestan lo que cueste el modelo elegido, con su clave.
- **Prueba y límite:** documental y de inspección de las skills del plugin. No se instaló ni se ejecutó ninguna evaluación; falta una prueba con un agente gratuito y una tarea ficticia, con aprobación de gasto si lo hubiera.
- **Veredicto: CAUTION.** Muy alineado con este laboratorio en idea, pero no se adopta sin decidir antes qué modelo paga las pruebas.

## Qué haríamos con cada una

Nada se instala sin aprobación con este informe delante. Si hubiera que elegir una para probar primero, SkillAnvil como segundo escáner en una carpeta desechable es la prueba más barata y sin gasto; Coder Eval es la más ambiciosa y exige decidir presupuesto de modelos. Las otras tres quedan como lectura: gobernanza que no se puede adaptar, diseño que no se debe copiar de marcas ajenas y Three.js solo a piezas sueltas.
