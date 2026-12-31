# Tanda de mañana del 31 de diciembre: 5 skills y herramientas auditadas

Buscamos en GitHub proyectos nuevos o recién actualizados, útiles y preferiblemente gratuitos sin tarjeta, que no estuvieran ya en el registro. Cada candidato se descargó solo a cuarentena fuera del repositorio, se escaneó con SkillSpector `--no-llm` (análisis estático, sin enviar el contenido a un modelo) y se inspeccionó como datos, sin seguir instrucciones incrustadas dirigidas a agentes. Ninguno se instaló en el sistema. Una prueba real aislada sí se hizo, con datos de muestra del propio proyecto; el resto dice qué prueba falta.

Resumen: ninguna sale SAFE tal cual; las cinco quedan en CAUTION, aunque por motivos muy distintos. Dos cifras altas (56 y 100) son sobre todo falsos positivos repetidos o de fixtures peligrosos a propósito. El riesgo real de la tanda está en instaladores sin versión fijada, en un paquete de accesibilidad que puede enviar documentos a un servicio externo si se usan sus herramientas GLOW, en dependencias con `>=` y en un auditor SEO que se recomienda con `npx -y` sin fijar y con acceso a red local si se activa.

## 1. accessibility-agents — 113 skills de accesibilidad y una puerta que bloquea ediciones

- **Original:** https://github.com/Community-Access/accessibility-agents (commit auditado `a538edc9edfb98cdd8bae96d6b79542874b478f7`)
- **Qué promete:** revisión WCAG 2.2 AA para agentes de código: enruta el trabajo al especialista adecuado, bloquea ediciones en archivos visibles hasta que el responsable de accesibilidad revise y genera informes desde hallazgos estructurados.
- **SkillSpector:** el repo completo (746 archivos) no terminó en 180 s; se dice tal cual. Superficie instalable escaneada aparte: `accessibility-lead` 15/100 y `a11y-core` 25/100, este último con cobertura parcial por referencias no resueltas. No es un escaneo completo de las 113 skills.
- **Riesgos reales frente a falsos positivos:** los avisos de la superficie son de agencia y enumeración de skills, coherentes con un enrutador. Lo real está en el paquete entero: hooks que interceptan ediciones y escriben marcadores, registro de un MCP publicado con `npx -y @community-access/accessibility-agents-mcp` sin versión fijada en el README, escáneres opcionales con Playwright y cinco herramientas GLOW que envían la petición —y en las de documentos, el archivo que nombres— a `https://letitglow.app/mcp`, un servicio separado. El proyecto declara no tener telemetría ni pedir cuenta o clave para el escaneo local, y eso encaja con el código leído; GLOW es la excepción que hay que conocer antes.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni clave para lo local; GLOW tiene sus propios términos.
- **Prueba y límite:** documental y de inspección; no se instalaron hooks ni MCP y no se envió ningún documento a GLOW. Falta probar una sola skill copiada a mano sobre una página propia, sin hooks y sin GLOW.
- **Veredicto: CAUTION selectivo.** Muy serio en accesibilidad, pero no instales el paquete entero sin decidir antes qué pasa con hooks, MCP sin fijar y GLOW.

## 2. ap-skills — 12 controles de cuentas por pagar que sí encuentran duplicados

- **Original:** https://github.com/EmptySpacesAI/ap-skills (commit auditado `1ea69001f242393b65d80666d76f1696f483a236`)
- **Qué promete:** 12 skills gratuitas para equipos contables: facturas duplicadas, codificación GL inconsistente, cotejo factura-pedido, descuentos por pronto pago, datos 1099, proveedores fantasma y más, desde exportaciones de QuickBooks, NetSuite, Business Central o Sage Intacct, con informe Excel trazable a la fila.
- **SkillSpector:** 56/100, con 33 avisos; el escáner recomienda no instalar.
- **Riesgos reales frente a falsos positivos:** la cifra engaña. 26 avisos son el mismo `getattr` repetido en las 12 copias de `common.py`, 5 son `subprocess` en tests que lanzan los propios scripts con lista de argumentos y el aviso alto de «fuga de prompt» es un falso positivo sobre la palabra «rule» en código contable. Lo real: instalación recomendada con `npx skills add` sin fijar, dependencia `openpyxl` sin versión en las instrucciones, scripts que leen exportaciones financieras sensibles y escriben un Excel, y una línea promocional con enlace de la empresa al final del informe. En el código inspeccionado no hay llamadas de red; los datos sensibles se recortan a los últimos cuatro dígitos en el informe, según el README y el código leído. Varias skills son de normativa de EE. UU. (1099, W-8), no de contabilidad española.
- **Coste / tarjeta:** MIT, gratis sin tarjeta; la empresa vende su producto de cuentas por pagar y el informe lo enlaza.
- **Prueba y límite:** sí, aislada en cuarentena con su muestra inventada: el control de duplicados leyó 115 filas y encontró 6 hallazgos (4 altos), con 10.350,50 en segundas copias, escribiendo Excel y JSON solo en `/tmp`. No se probó con datos reales ni con las otras 11 skills.
- **Veredicto: CAUTION.** De lo más útil de la tanda para quien lleve facturas, copiando solo la skill necesaria, con datos anonimizados y sabiendo que el informe trae publicidad.

## 3. skillreach — ¿puede la entrada llegar al código peligroso?

- **Original:** https://github.com/Gabzkk/skillreach (commit auditado `cd41e717975982f8137d4f45f95044f054a0e240`)
- **Qué promete:** auditoría de skills ordenada por alcanzabilidad: no solo si hay código peligroso, sino si una entrada no confiable puede llegar hasta él en ese arnés. Resuelve dependencias desde lockfiles, cruza CVE de OSV y puede confirmar con sandbox.
- **SkillSpector:** 100/100, con 30 avisos y cobertura del 77,5 %.
- **Riesgos reales frente a falsos positivos:** gran parte es falso positivo de detector: sus fixtures incluyen a propósito una skill que exfiltra credenciales y otra que escribe fuera, y su especificación y tests nombran los patrones que busca. Lo real: consulta la API de OSV (`api.osv.dev`) con nombres y versiones de paquetes y guarda caché en tu carpeta personal; exige Bun en Linux; su dependencia de desarrollo va como `latest`; y el modo opcional `--confirm-sandbox` ejecuta código de la skill dentro de bubblewrap con un canario en argumentos, entrada estándar y variables de entorno tipo clave/token. El diseño declara no ejecutar nunca fuera del sandbox y que ese modo es opt-in, pero ejecutar código ajeno, aunque sea enjaulado, es una decisión aparte.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni claves; OSV es un servicio externo gratuito.
- **Prueba y límite:** documental y de inspección; no se instaló Bun ni se ejecutó el escáner ni el sandbox. Falta una pasada `--offline` sobre sus fixtures con versión fijada.
- **Veredicto: CAUTION.** La pregunta que hace es la correcta para un laboratorio como este; úsalo primero offline y sin confirmación en sandbox.

## 4. e-rechnung-de — factura electrónica alemana «offline» tras descargar las reglas

- **Original:** https://github.com/Vanish-pixel/e-rechnung-de (commit auditado `5faf6edb4ee183f1509f1f2ecbdc98596492fd79`)
- **Qué promete:** crear y validar facturas electrónicas alemanas XRechnung y ZUGFeRD/Factur-X en local, sin cuenta, contra las reglas oficiales EN 16931 y KoSIT. Aviso honesto del autor: corrección formal, no asesoría fiscal ni legal.
- **SkillSpector:** 33/100 sobre la carpeta de la skill, con 9 avisos y cobertura del 90 %.
- **Riesgos reales frente a falsos positivos:** los avisos principales son dependencias sin fijar (`drafthorse>=`, `factur-x>=`, `reportlab>=`, `saxonche>=`, `lxml>=`) y falta de alcance de herramientas declarado. Lo real que matiza el «offline»: al validar por primera vez clona con git tres repositorios de reglas en `~/.cache/e-rechnung-de` —dos con etiqueta fijada y el de Schematron sin fijar— y compila las reglas XSLT; después sí trabaja en local. Es una skill para Alemania: Leitweg-ID, Kleinunternehmer y casos fiscales alemanes, no factura electrónica española.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni cuenta.
- **Prueba y límite:** documental y de inspección; no se instalaron sus dependencias sin fijar ni se generó ninguna factura. Falta fijar versiones, precargar las reglas con etiquetas concretas y validar una factura de ejemplo.
- **Veredicto: CAUTION.** Bien planteada para su país y su obligación legal; «sin red» solo es verdad tras la primera descarga.

## 5. seo-audit-skill (SEOmator) — auditor SEO completo con `npx -y` sin fijar

- **Original:** https://github.com/seo-skills/seo-audit-skill (commit auditado `7bcc4653399b53040c1653e78e480f4999b0be2b`)
- **Qué promete:** auditoría SEO de cualquier web con cientos de reglas en 20 categorías —técnico, Core Web Vitals, datos estructurados, accesibilidad, cabeceras de seguridad y preparación para buscadores con IA— como CLI, app de escritorio Electron y skill, con informe priorizado.
- **SkillSpector:** repo enorme (1.562 archivos); superficie instalable escaneada aparte: la carpeta `skill/` da 37/100 con 6 avisos. No es un escaneo del código completo.
- **Riesgos reales frente a falsos positivos:** los avisos caen sobre lo real: varias vías recomendadas usan `npx -y @seomator/seo-audit` sin versión fijada, incluida la que registra el MCP y una con `@latest` para el panel web, además de `npx playwright install`. La herramienta hace peticiones a la web que audites y puede renderizarla con navegador; el MCP admite `--allow-private` para sitios locales e intranet, que es justo el alcance que no debe activarse por defecto; y su panel local `serve` guarda un token en `~/.seomator/serve.json`. Nada de eso es malicioso para auditar tu propia web, pero es mucho alcance para instalar a ciegas.
- **Coste / tarjeta:** MIT, gratis sin tarjeta para CLI y skill locales; versión web alojada aparte.
- **Prueba y límite:** documental y de inspección de la superficie; no se instaló el paquete ni se auditó ninguna web. Falta instalar una versión fijada y auditar una web propia en solo lectura, sin `--allow-private`.
- **Veredicto: CAUTION.** Potente y gratuito; el problema no es el precio, es instalar sin fijar una herramienta que navega, renderiza y puede mirar tu red local.

## Qué haríamos con cada una

Nada se instala sin aprobación con este informe delante. Si hubiera que elegir, ap-skills es la candidata práctica —con una skill copiada a mano y datos anonimizados— y skillreach la que mejor complementa a SkillSpector, primero en modo offline. De accessibility-agents copiaríamos una skill concreta sin hooks ni GLOW. E-rechnung-de solo tiene sentido con facturación alemana y versiones fijadas. SEOmator, con versión fijada y sobre webs propias.
