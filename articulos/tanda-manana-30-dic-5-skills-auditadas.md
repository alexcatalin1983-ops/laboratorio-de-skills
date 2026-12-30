# Tanda de mañana del 30 de diciembre: 5 skills y herramientas auditadas, con tres pruebas reales

Buscamos en GitHub proyectos nuevos o recién actualizados, útiles y preferiblemente gratuitos sin tarjeta, que no estuvieran ya en el registro. Cada candidato se descargó solo a cuarentena fuera del repositorio, se escaneó con SkillSpector `--no-llm` (análisis estático, sin enviar el contenido a un modelo) y se inspeccionó como datos, sin seguir instrucciones incrustadas dirigidas a agentes. Ninguno se instaló en el sistema. En tres casos la inspección permitió además una prueba inocua aislada en cuarentena, sin cuentas, sin datos privados y sin gasto; en los otros dos se dice qué prueba falta.

Resumen: ninguna sale SAFE limpia para instalar tal cual con su instalador recomendado. Las cinco quedan en CAUTION, pero ojo con las cifras: tres marcan 84-100/100 sobre todo por falsos positivos de herramientas que buscan justo los patrones peligrosos. La lección de hoy es que la cifra sin inspección engaña en las dos direcciones.

## 1. Fine-Print Radar — cazar la letra pequeña antes de pagar

- **Original:** https://github.com/jyj117/fine-print-radar (commit auditado `fd4494bacedcb83e3c0f8c9b5471e1f8cb34f9e6`, creado el mismo 30 de diciembre)
- **Qué promete:** una skill que audita páginas de precios, pruebas gratuitas y términos buscando cargos ocultos, renovaciones automáticas, reembolsos imposibles y cláusulas de entrenamiento de IA con tus datos, citando la frase exacta de la página.
- **SkillSpector:** 12/100, con 3 avisos medios.
- **Riesgos reales frente a falsos positivos:** la skill es solo texto (606 palabras de `SKILL.md` y 876 de lista de comprobación), sin scripts ni red. Los avisos vienen de la vía de instalación recomendada en su README, `npx skills add` sin versión fijada, y de descargar un ZIP de la última release sin fijar. Copiando la carpeta a mano tras auditarla, ese riesgo desaparece. Otro límite: su ejemplo sugiere usar una tarjeta virtual, algo que aquí no hace falta ni se recomienda como paso necesario.
- **Coste / tarjeta:** MIT, gratis, sin tarjeta ni registro.
- **Prueba y límite:** documental y de medición: se leyeron la skill y su lista de 6 dimensiones. No se instaló ni se probó contra una página de precios real; falta esa prueba con una página pública y sus citas literales.
- **Veredicto: CAUTION de uso.** Segura en código; candidata clara a adaptar al español copiándola a mano, nunca con el `npx` sin fijar.

## 2. Undertext — ver las instrucciones ocultas que lee tu agente

- **Original:** https://github.com/xyvara/undertext (commit auditado `140e0280df2199306d3c5eaac4f271f04c5983cc`, creado el mismo 30 de diciembre)
- **Qué promete:** pegar un `SKILL.md`, `AGENTS.md`, README o correo y revelar instrucciones invisibles: Unicode oculto, HTML escondido y blobs en Base64 decodificados, con nota A-F y copia limpia. Dice funcionar 100 % en el navegador, sin subir nada.
- **SkillSpector:** 100/100 en el repositorio completo.
- **Riesgos reales frente a falsos positivos:** casi todo el 100/100 es falso positivo esperable de un escáner: sus reglas, sus tests y su ejemplo envenenado contienen literalmente los patrones que busca (tuberías a shell, rutas de credenciales, «no se lo digas al usuario»). En el código inspeccionado no encontramos llamadas de red (`fetch`, WebSocket ni beacon) ni dependencias. Lo real es de confianza: es un proyecto de un día, sus cifras de campañas maliciosas no las verificamos, y pegar texto privado en su demo alojada por terceros exige confiar en que de verdad no sale del navegador; la copia local elimina esa duda.
- **Coste / tarjeta:** MIT, 0 $, sin registro ni tarjeta; su página de precios compara con APIs de pago ajenas.
- **Prueba y límite:** prueba inocua aislada en cuarentena: su batería de tests pasó 12/12 sin instalar nada ni usar red. No se probó la demo web ni se verificó con un navegador que la página alojada no envíe datos.
- **Veredicto: CAUTION.** Muy alineado con este laboratorio como segundo escáner local; usar la copia local auditada, no pegar nada privado en la demo.

## 3. Skills Radar — un registro de cambios de skills, sin licencia

- **Original:** https://github.com/yoonj-dev/skills-radar (commit auditado `43b67178a3391dba12033252d06f934a11225f03`)
- **Qué promete:** seguir a coste cero los cambios en archivos `SKILL.md` de repositorios oficiales y comunitarios, con registro de cambios estático y RSS, actualizado a diario por GitHub Actions.
- **SkillSpector:** 84/100, con 452 avisos.
- **Riesgos reales frente a falsos positivos:** 434 de los avisos son «Agent Snooping» sobre su propio registro de cambios en JSON, es decir, metadatos de skills ajenas que el escáner interpreta como vigilancia; es ruido. Lo real: el repositorio no trae archivo de licencia, así que su código no se puede reutilizar con permiso claro, y su flujo de Actions pide permiso de escritura de contenidos y usa el token de GitHub para consultar la API y commitear los datos. Leer su RSS público no exige nada de eso.
- **Coste / tarjeta:** gratis sin tarjeta; el token solo lo usa su propio flujo en GitHub Actions.
- **Prueba y límite:** prueba inocua aislada en cuarentena: sus tests con fixtures pasaron 6/6, sin red. No se ejecutó el vigilante contra la API de GitHub ni se comprobó la frescura del sitio publicado.
- **Veredicto: CAUTION por licencia.** Útil como fuente de descubrimiento leyendo su feed; no copiar su código sin licencia.

## 4. ai-site-check — revisar tu web antes de lanzarla, con MCP remoto

- **Original:** https://github.com/kenblack322/ai-site-check (commit auditado `8b89de49d6b462cc6af2a41036811bd5a7ff45eb`, versión 0.4.6)
- **Qué promete:** una CLI y servidor MCP gratuitos que revisan webs hechas con constructores de IA: backend caído, formularios que no envían nada, claves secretas expuestas en el navegador, rastreadores sin consentimiento, `llms.txt` y más, con informe y prompts de arreglo.
- **SkillSpector:** 100/100 en el repositorio completo.
- **Riesgos reales frente a falsos positivos:** gran parte es falso positivo de un detector: sus patrones de claves expuestas y rastreadores contienen las cadenas que busca. Lo real es el alcance: la instalación recomendada es `npx ai-site-check` sin versión fijada, el escaneo completo descarga un navegador Playwright, la herramienta hace peticiones a la web revisada y a un DNS público, acepta cabeceras con secretos para entornos protegidos (dice limitarlas al origen revisado) y ofrece un MCP remoto en `misharin.dev` al que enviarías la URL a revisar. Nada de eso es malicioso por sí mismo, pero es mucho permiso para una primera prueba.
- **Coste / tarjeta:** MIT, gratis, sin clave ni tarjeta también en el MCP remoto según su README.
- **Prueba y límite:** documental y de inspección; no se ejecutó contra ninguna web ni se conectó al MCP remoto. Falta una prueba fijando versión contra una web propia o de juguete, sin cabeceras secretas.
- **Veredicto: CAUTION.** Prometedor para revisar webs propias; primero en local con versión fijada, nunca con secretos en la primera pasada.

## 5. agent-migrations — migrar de versión con detector de solo lectura

- **Original:** https://github.com/AJambla/agent-migrations (commit auditado `a1760c3c2ef65aa70135684e77b6dd8263d0d5b2`)
- **Qué promete:** skills ejecutables para subir de versión mayor (hoy Pydantic 1→2 y React 18→19) con detector de solo lectura, codemods oficiales, lista de cambios incompatibles y puerta de verificación con fixtures.
- **SkillSpector:** 100/100 en el repositorio completo.
- **Riesgos reales frente a falsos positivos:** buena parte es ruido de documentación, fixtures con código obsoleto a propósito y scripts internos de CI. Sus detectores son Python de solo biblioteca estándar y se prohíben a sí mismos red y subprocesos. Lo real está en la fase de arreglo: la skill de React ordena `npx codemod@latest` y `npx types-react-codemod@latest`, es decir, ejecutar código remoto sin fijar que reescribe tu proyecto, y la instalación recomendada es `npx skills add` sin fijar. Detectar es seguro; migrar exige rama, versión fijada y revisión del diff.
- **Coste / tarjeta:** MIT, gratis, sin tarjeta ni claves.
- **Prueba y límite:** prueba inocua aislada en cuarentena: su detector de Pydantic sobre la fixture del propio repo encontró 11 errores y 4 avisos en 1 archivo, sin escribir nada. No se ejecutó ningún codemod ni migración real.
- **Veredicto: CAUTION selectivo.** El detector, copiado a mano, es de lo más limpio de la tanda; los codemods `@latest`, no sin fijar.

## Qué haríamos con cada una

Nada se instala sin aprobación con este informe delante. Si hubiera que elegir, Fine-Print Radar adaptada al español y Undertext en local como segundo escáner son las dos candidatas más útiles para este laboratorio, ambas sin gasto. Skills Radar queda como lectura de su feed, ai-site-check para cuando haya una web propia que revisar con versión fijada, y agent-migrations solo su detector hasta que exista una migración real que hacer.
