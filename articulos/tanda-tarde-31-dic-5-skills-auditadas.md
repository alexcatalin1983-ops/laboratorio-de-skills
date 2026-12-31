# Tanda de tarde del 31 de diciembre: 5 skills y herramientas auditadas

Buscamos en GitHub proyectos nuevos o recién actualizados, útiles y preferiblemente gratuitos sin tarjeta, que no estuvieran ya en el registro. Cada candidato se descargó solo a cuarentena fuera del repositorio, se escaneó con SkillSpector `--no-llm` (análisis estático, sin enviar el contenido a un modelo) y se inspeccionó como datos, sin seguir instrucciones incrustadas dirigidas a agentes. Ninguno se instaló en el sistema y en esta tanda no se ejecutó código de terceros: las pruebas son documentales y cada ficha dice qué prueba falta.

Resumen: ninguna sale SAFE tal cual; las cinco quedan en CAUTION. Tres cifras de 97-100 son en gran parte falsos positivos de ejemplos, fixtures y catálogos, pero el riesgo real también está claro: hooks que bloquean herramientas, una skill opt-in que mueve dinero en un mercado de predicción, un despliegue que clona otros repositorios y escribe en carpetas de agentes, y diseños «gratis» cuyo media no es MIT y que empujan a una suscripción.

## 1. skillhawk — otro escáner de skills, marcado por sus propios ejemplos peligrosos

- **Original:** https://github.com/Berserk-hub150/skillhawk (commit auditado `fe385ff46a294fdd2c46a4fadd2cefb47b4a39a8`)
- **Qué promete:** escáner de seguridad sin dependencias para skills, configuraciones MCP e instrucciones de agente, con salida SARIF para GitHub Actions y un laboratorio de retos.
- **SkillSpector:** 100/100 en el repo completo (77 avisos, cobertura 90,5 %); su código fuente `src/` aparte da 9/100 con un solo aviso medio.
- **Riesgos reales frente a falsos positivos:** la cifra alta cae sobre todo en `benchmark/`, `lab/`, `test/` y `examples/`: fixtures y retos que contienen a propósito comandos peligrosos para que el escáner los cace, igual que nos pasa con otros detectores. Lo real: escanear una URL de GitHub clona ese repo en tu máquina (con `execFile`, sin shell, según el código leído), escribe el informe SARIF si se lo pides y su GitHub Action corre en tu CI. No pide clave de API.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni clave.
- **Prueba y límite:** documental y de inspección; no se ejecutó el escáner. Falta correrlo en cuarentena contra una skill de juguete segura y otra insegura y comparar con SkillSpector.
- **Veredicto: CAUTION.** El código es pequeño y sin dependencias, que es justo lo que quieres en un escáner; no copies sus ejemplos peligrosos como si fueran skills.

## 2. ratchet — tus reglas de AGENTS.md convertidas en hooks que bloquean

- **Original:** https://github.com/itsthecsguy/ratchet (commit auditado `5073dbd52b30805ee511efd364f9bf625ce5c146`)
- **Qué promete:** compilar las reglas en prosa de `CLAUDE.md`, `AGENTS.md` y `SKILL.md` a reglas deterministas que los hooks nativos del agente (`PreToolUse`, `PostToolUse`, `Stop`) hacen cumplir sin gastar tokens ni claves.
- **SkillSpector:** el repo completo (295 archivos, Rust) no terminó en 240 s; se dice tal cual. Superficie escaneada aparte: `examples/` 97/100 y `scripts/` 100/100 con cobertura parcial del 44,4 %.
- **Riesgos reales frente a falsos positivos:** casi todo es ruido de detector: los ejemplos prohíben `npx` y el escáner lo marca como si lo recomendaran, y el script de pruebas e2e toca carpetas de configuración de agentes porque ese es su trabajo. Lo real: instala hooks que pueden denegar herramientas por defecto (`enforce`), escribe en la configuración de hasta 9 arneses, su instalador recomendado es `curl | sh` desde `main` —aunque verifica SHA-256 y, si puede, la atestación de procedencia— y trae autoactualización que descarga y sustituye el binario. Declara funcionar offline y sin claves, y eso encaja con lo leído.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni cuenta.
- **Prueba y límite:** documental; no se instaló el binario ni ningún hook. Falta probarlo en modo `shadow` o `warn` en un repo de juguete antes de dejarle denegar nada.
- **Veredicto: CAUTION.** La idea es excelente para reglas que no deben depender de que el modelo se acuerde; el precio es darle a un binario poder de veto sobre tu agente.

## 3. sports-skills — datos deportivos sin clave, con una puerta al dinero

- **Original:** https://github.com/machina-sports/sports-skills (commit auditado `7f23ce078b9d993dcdf041343a7032db75fc69b2`)
- **Qué promete:** 33 skills y un SDK en Python de resultados, estadísticas, noticias y mercados de predicción (fútbol, F1, NBA, Kalshi, Polymarket y más), sin claves para lo público de solo lectura.
- **SkillSpector:** el repo completo (1.024 archivos) no terminó en 240 s. Superficie escaneada aparte: `skills/` 100/100 (59 avisos, cobertura 100 %) y la skill opt-in de trading 12/100.
- **Riesgos reales frente a falsos positivos:** gran parte del 100 es enumeración de skills en su catálogo, ruido típico. Lo real pesa más: instalación con `npx skills add` y `pip install` sin versión fijada y dependencias con `>=`; llamadas de red a muchas APIs deportivas y de mercados; análisis de apuestas y arbitraje; servicios de pago por llamada con monedero x402/MPP; y una skill opt-in separada, `polymarket-trading`, que coloca y cancela órdenes con un monedero y credenciales CLOB. El proyecto la mantiene fuera de los plugins por defecto y exige confirmación explícita, y eso está bien hecho, pero sigue siendo mover dinero desde un agente.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni cuenta para lo de solo lectura; pago por llamada opcional y trading con fondos propios.
- **Prueba y límite:** documental; no se instaló el paquete ni se consultó ninguna API. Falta una consulta de solo lectura con versión fijada y sin la skill de trading en el sistema.
- **Veredicto: CAUTION selectivo.** Para resultados sin clave puede valer copiando una skill; la de trading no se instala, y las de apuestas no son consejo financiero aunque lo parezcan.

## 4. ai-research-skills — 18 skills de investigación que viven en otros repositorios

- **Original:** https://github.com/WenyuChiou/ai-research-skills (commit auditado `8f7cca4b42d7bbf1ffec07ac2329e7d8535d8ffb`)
- **Qué promete:** flujo de investigación en 8 etapas para estudiantes de posgrado: revisión de literatura, diseño, memoria de proyecto y escritura de manuscritos, con integraciones opcionales de Zotero, Obsidian y NotebookLM.
- **SkillSpector:** 47/100 sobre `scripts/` (16 archivos, cobertura 100 %); el repo es sobre todo catálogo y documentación, y las skills canónicas viven en repositorios hermanos del mismo autor.
- **Riesgos reales frente a falsos positivos:** los avisos de `subprocess` son en su mayoría comprobaciones entre repos del propio proyecto. Lo real: su `deploy.sh` clona desde GitHub y escribe las 18 skills en las carpetas de tus agentes (tiene `--dry-run` y `--check`, úsalos), la vía de integraciones instala `research-hub-pipeline` con `pip install -U` sin fijar y su asistente de configuración incluye inicio de sesión en NotebookLM, es decir, tu cuenta y tus documentos en un servicio externo si lo activas.
- **Coste / tarjeta:** MIT, gratis sin tarjeta; NotebookLM y demás integraciones con sus propias cuentas y términos.
- **Prueba y límite:** documental; no se ejecutó el despliegue ni se instaló el pipeline. Falta un `--dry-run` revisado y auditar el repo canónico de la skill concreta que se quiera usar.
- **Veredicto: CAUTION.** Serio y bien documentado, pero auditar este catálogo no audita las skills que despliega: cada una necesita su propia pasada.

## 5. MotionSites claude-skill — 39 diseños «de película» como aperitivo de pago

- **Original:** https://github.com/Motionsites-AI/claude-skill (commit auditado `325d8ba22464cd21de405968d17f7bf1e4ab22ac`)
- **Qué promete:** 4 skills para que Claude construya webs cinematográficas con scroll, 3D y landings de premio, partiendo de 39 diseños completos con sus prompts.
- **SkillSpector:** 74/100 sobre la carpeta de skills (64 de 69 componentes, cobertura 92,8 %).
- **Riesgos reales frente a falsos positivos:** parte es ruido sobre prompts enormes que el escáner lee como relleno de contexto. Lo real: referencias que ordenan `npx` sin fijar (`@gltf-transform/cli`, `serve`, `gltf-transform`), captura de pantalla con `pip install playwright` sin fijar y un script `shoot.py` con subprocesos, media y vídeos enlazados desde su CDN, y una licencia partida: instrucciones y prompts de tres skills son MIT, pero los ejemplos y el media del Web Builder son © MotionSites, usables en webs que construyas y no redistribuibles como colección. Los 39 diseños son, en sus palabras, una muestra gratis de MotionSites Unlimited, de pago, con su MCP.
- **Coste / tarjeta:** gratis sin tarjeta la muestra; Unlimited y su MCP son de pago.
- **Prueba y límite:** documental; no se construyó ninguna web ni se descargó media. Falta probar una skill en un proyecto de juguete sin Playwright y revisando qué media entra.
- **Veredicto: CAUTION.** Como inspiración de diseño es vistoso; como instalación, lee la licencia partida y fija cada `npx` antes de que tu agente lo ejecute.

## Qué haríamos con cada una

Nada se instala sin aprobación con este informe delante. Si hubiera que elegir, skillhawk es el candidato práctico como segundo escáner sin dependencias, y ratchet el más interesante a largo plazo, primero en modo sombra. De sports-skills, solo lectura y sin trading. De ai-research-skills, auditar antes la skill canónica concreta. MotionSites, como inspiración con la licencia clara, no como paquete a ciegas.
