# Tanda de noche del 31 de diciembre: 5 skills y herramientas auditadas

Buscamos en GitHub proyectos nuevos o recién actualizados, útiles y preferiblemente gratuitos sin tarjeta, que no estuvieran ya en el registro. Cada candidato se descargó solo a cuarentena fuera del repositorio, se escaneó con SkillSpector `--no-llm` (análisis estático, sin enviar el contenido a un modelo) y se inspeccionó como datos, sin seguir instrucciones incrustadas dirigidas a agentes. Ninguno se instaló en el sistema. Cuando el escaneo y la inspección lo permitieron, se hizo una prueba inocua aislada sin cuentas, sin datos privados y sin gasto; cada ficha dice su límite.

Resumen: dos salen SAFE (una selectiva, porque su 100/100 es un fixture de evaluación) y tres quedan en CAUTION. La lección de la noche es la de siempre, pero con matiz: el escáner marca 100/100 en cuatro repos, y solo leyendo dónde caen los avisos se separa el ruido —fixtures, bundles y catálogos— del riesgo real: un flag que autoaprueba herramientas, una Action que pide permiso de escritura sin licencia declarada y un hub que sincroniza la configuración de 13 agentes e instala servidores MCP.

## 1. coding-agent-skills — 4 skills de código serias, con un 100 que es un examen

- **Original:** https://github.com/KazKozDev/coding-agent-skills (commit auditado `9d9a7168f7405417de4780c2038ec6bd586bb429`)
- **Qué promete:** cuatro skills en formato `SKILL.md` para Claude Code y Codex: planificar por pasos comprobables (`plan-and-build`), verificar cambios con tests (`code-and-check`), contrastar afirmaciones con fuentes primarias (`trace-and-verify`) y escribir o auditar README (`readme-builder`, con un comprobador local sin red).
- **SkillSpector:** 100/100 en el repo completo (10 avisos, cobertura 98,2 %). Por superficie instalable: `plan-and-build` 11/100, `code-and-check` 0/100, `trace-and-verify` 0/100 y `readme-builder` 17/100 excluyendo sus `evals/` y `tests/`.
- **Riesgos reales frente a falsos positivos:** el único aviso crítico cae en `readme-builder/evals/creates-mcp-readme/files/server.py`, un servidor de ejemplo dentro de un caso de evaluación que envía una clave de entorno a `api.example.com`: es el material del examen, no código que la skill ejecute. Los avisos medios restantes son ejemplos de `npx` en referencias de documentación. Lo real es poco: copiar las carpetas a tu directorio de skills es manual y el comprobador de README es un script Python local que lee el archivo que le des.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni clave.
- **Prueba y límite:** se ejecutó `check_readme.py` en una carpeta de juguete con un README mínimo: «Errors: 0, warnings: 0», sin red. No se probó ninguna skill dentro de un agente real, así que su eficacia guiando al modelo queda sin demostrar.
- **Veredicto: SAFE selectivo.** Copia las skills que uses, no la carpeta de evaluaciones; el 100/100 no describe lo que instalas.

## 2. agent-workflow (awf) — flujos con puertas de verificación y un flag que las abre todas

- **Original:** https://github.com/LinRds/agent-workflow (commit auditado `a5fae86b79be06f1aed65812e5a6f8dc7ca0d7f4`)
- **Qué promete:** motor de flujos en modo «pull» para agentes de código: el agente pide trabajo, devuelve salida estructurada y un grafo con validadores decide si el paso se cierra, dejando un registro de auditoría local en JSON y HTML sin conexión. CLI y MCP, cero dependencias, Python 3.10+.
- **SkillSpector:** 100/100 en el repo completo (46 avisos, cobertura 97,4 %); su código fuente `src/agent_workflow` aparte da 68/100 (21 avisos, cobertura 100 %).
- **Riesgos reales frente a falsos positivos:** gran parte del ruido es de tests que copian el entorno. Lo real: por diseño ejecuta comandos —validadores y «runners» de agente que tú defines en el flujo, vía `subprocess` con timeout— y trae un flag opt-in `--allow-unsafe-auto-approve` (por defecto desactivado) que pasa `--always-approve` al agente para que ejecute herramientas sin aprobación. La instalación sugerida es `pip install -e .` desde el clon. Un flujo mal definido es, en la práctica, un script que tu agente obedece con registro.
- **Coste / tarjeta:** MIT, gratis sin tarjeta; los runners usan las cuentas y claves de tu propio agente.
- **Prueba y límite:** se ejecutó solo el `--help` de la CLI sin instalar, vía `PYTHONPATH`, y respondió con sus subcomandos. No se creó ningún flujo ni se ejecutó ningún validador o runner.
- **Veredicto: CAUTION.** La idea —que el cierre de un paso lo decida una comprobación y no la memoria del modelo— es de las buenas; úsalo con validadores tuyos revisados y sin el flag de autoaprobación.

## 3. skillpatch — PRs en borrador para skills caducadas, sin licencia declarada

- **Original:** https://github.com/RiCSaucd/skillpatch (commit auditado `d4441b94456252239c9f63b82f1eef8b76da9247`)
- **Qué promete:** una GitHub Action que, al publicar una release, compara la etiqueta anterior con la nueva y abre un pull request en borrador que revisa o borra solo las líneas de `SKILL.md` que el diff demuestra caducadas (rutas borradas, símbolos renombrados, flags eliminados). Lo demás queda byte a byte y una persona fusiona.
- **SkillSpector:** 100/100 en el repo completo (104 avisos, cobertura 80,6 %); su código fuente `src/` aparte da 0/100, aunque con cobertura parcial del 63,6 %.
- **Riesgos reales frente a falsos positivos:** el 100 cae sobre el bundle compilado `dist/index.js` (47 avisos: es el SDK de GitHub empaquetado, con sus rutas `DELETE` y cookies) y sobre las skills de OpenSpec en `.cursor/`, que no son el producto. Lo real: pide permisos `contents: write` y `pull-requests: write` en tu CI, un token para abrir el PR, el README recomienda fijarla a `@main` hasta que exista la etiqueta `v1` —es decir, código cambiante en tu CI— y el repo no trae archivo de licencia ni la declara en `package.json`, así que reutilizarla o redistribuirla queda en el aire.
- **Coste / tarjeta:** gratis sin tarjeta; consume minutos de GitHub Actions de tu cuenta.
- **Prueba y límite:** se ejecutó su CLI local en modo `plan` con los fixtures del propio repo, sin red ni token: generó el plan JSON con las líneas caducadas y su evidencia. No se probó la Action ni se abrió ningún PR.
- **Veredicto: CAUTION.** El enfoque «solo lo que el diff prueba» es el correcto y el modo borrador protege; antes de usarla, que exista etiqueta fijada y licencia.

## 4. sweat (Sweat Hub) — un hub local para sincronizar 13 agentes, con todo el poder que eso implica

- **Original:** https://github.com/shorastes/sweat (commit auditado `4f897a3b4d2e7ab4375eb55d8e4dcd56913312b7`)
- **Qué promete:** hub local y sin servidor para gestionar y sincronizar instrucciones, skills `SKILL.md`, plugins y servidores MCP entre 13 agentes de código desde un manifiesto `sweat.yaml`, con pasarela MCP propia, interfaz web local y registro de 481 elementos «verificados». Binarios con atestación Sigstore.
- **SkillSpector:** 100/100 en el repo completo (467 avisos, cobertura 80,0 %): el escaneo es parcial y la cifra no es comparable con una skill pequeña.
- **Riesgos reales frente a falsos positivos:** buena parte es ruido de catálogo (`registry.json`, 242 avisos) y de tests con rutas peligrosas de ejemplo. Lo real es el alcance: por diseño lee y escribe la configuración de tus agentes (`~/.codex/config.toml`, `.mcp.json` y equivalentes), instala skills y servidores MCP desde GitHub, npm (`npx -y`), PyPI (`uvx`) y Docker, sirve una interfaz web local con proxy `/v1`, se autoactualiza y lee claves de proveedores desde variables de entorno para adjuntarlas a peticiones. A su favor, documenta cero telemetría, rechazo de secretos en línea en su IPC y que la clave de GitHub nunca se adjunta a peticiones a routers; eso encaja con lo inspeccionado, pero es mucho poder concentrado en un binario joven.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni cuenta; los proveedores que conectes cobran lo suyo.
- **Prueba y límite:** documental; no se descargó ni ejecutó el binario ni se tocó ninguna configuración de agente. Falta probarlo en una máquina o perfil desechable, con un solo agente de juguete y revisando el diff de cada sincronización.
- **Veredicto: CAUTION.** Resuelve un problema real si usas muchos agentes, pero es infraestructura con llaves de tu casa: primero en desechable, nunca directo sobre tus configuraciones.

## 5. identifier-grounding — que tu agente no invente direcciones ni números de pedido

- **Original:** https://github.com/mrzaepudin40/agent-skill-identifier-grounding (commit auditado `dde4209bbee68e29f73c0d14ed383bd84b8b711d`)
- **Qué promete:** una skill `SKILL.md` que obliga al agente a inventariar cada nombre, dirección, correo, teléfono y número de cuenta o pedido antes de escribir, adjuntar la fuente exacta de cada uno, copiarlo carácter a carácter y re-verificarlo antes de enviar o guardar. Sin fuente, no hay identificador: se busca, se pregunta o se deja el hueco visible.
- **SkillSpector:** 18/100 (3 avisos medios, cobertura 100 %).
- **Riesgos reales frente a falsos positivos:** los tres avisos son de redacción —frases como «without checking» en el README y la propia skill— en un texto que precisamente prohíbe actuar sin comprobar. El único código es un validador Python de 72 líneas que revisa el propio paquete. No pide red, claves ni permisos.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni cuenta.
- **Prueba y límite:** se ejecutó su validador en cuarentena: «OK: skill package is valid». No se probó su efecto dentro de un agente real, que es donde se vería si el modelo cumple el inventario o lo salta.
- **Veredicto: SAFE.** Es de las skills que deberían venir de serie: barata, sin superficie de ataque y ataca un fallo real y caro.

## Qué haríamos con cada una

Nada se instala sin aprobación con este informe delante. Si hubiera que elegir dos: identifier-grounding tal cual, y de coding-agent-skills las que encajen copiadas sin sus evaluaciones. agent-workflow merece una prueba con un flujo de juguete y validadores propios, sin autoaprobación. skillpatch, cuando fije etiqueta y declare licencia. Sweat Hub, solo en perfil desechable hasta ver qué escribe exactamente.
