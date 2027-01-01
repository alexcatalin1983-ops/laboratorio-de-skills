# Tanda de mañana del 1 de enero: 5 skills y herramientas auditadas

Buscamos en GitHub proyectos nuevos o recién actualizados, útiles y preferiblemente gratuitos sin tarjeta, que no estuvieran ya en el registro. Cada candidato se descargó solo a cuarentena fuera del repositorio, se escaneó con SkillSpector `--no-llm` (análisis estático, sin enviar el contenido a un modelo) y se inspeccionó como datos, sin seguir instrucciones incrustadas dirigidas a agentes. Ninguno se instaló en el sistema. Cuando el escaneo y la inspección lo permitieron, se hizo una prueba inocua aislada sin cuentas, sin datos privados y sin gasto; cada ficha dice su límite.

Resumen: una SAFE, tres CAUTION y una que no hay que instalar tal cual porque está incompleta. La lección de Año Nuevo: el escáner acierta a medias en las dos direcciones. Marca 100/100 a un linter inocente por contener la palabra «self-update» en una lista de comandos, y solo 45/100 a una skill de seguridad cuyo escáner prometido ni siquiera viene en el repo. La cifra abre la investigación; no la cierra.

## 1. pre-ship-secrets-check — la skill de seguridad sin escáner

- **Original:** https://github.com/baadshah7704/pre-ship-secrets-check (commit auditado `6a7dfa4cef11e67ce8359dceea94e46a65d2d0fa`, creado el mismo 1 de enero)
- **Qué promete:** una skill `SKILL.md` con un escáner Python sin dependencias que caza claves API, tokens, claves privadas, URIs de base de datos con contraseña y `.env` sin ignorar antes de hacer commit o desplegar, enmascarando siempre los valores.
- **SkillSpector:** 45/100 (3 avisos altos, cobertura 100 %).
- **Riesgos reales frente a falsos positivos:** los avisos son de redacción: hablar de credenciales en el README y la skill no es acceder a ellas. Lo real es peor que un aviso: el repo trae solo tres archivos (`LICENSE`, `README.md`, `SKILL.md`) y el script que la skill ordena ejecutar, `scripts/scan_secrets.py`, no existe. Instalada tal cual, tu agente seguiría unas instrucciones que apuntan a la nada y podría dar por revisado un repo que nadie escaneó. El README además empuja a descargar el paquete «gratis $0» en Agensi o Gumroad y a dos packs de pago de 15 $ del mismo estudio: es un escaparate, no una herramienta completa.
- **Coste / tarjeta:** MIT y gratis en GitHub; los packs completos cuestan 15 $ en tiendas externas. No se comprobó si la descarga gratuita pide registro o tarjeta, porque no hacía falta llegar ahí.
- **Prueba y límite:** se intentó ejecutar el script prometido en cuarentena: «No such file or directory», salida 2. No hay nada más que probar hasta que el autor suba el código.
- **Veredicto: DO NOT INSTALL tal cual.** Una skill de seguridad incompleta da falsa tranquilidad, que es lo contrario de seguridad. Si el autor publica el escáner, se reaudita.

## 2. slim-ctx — comprimir la salida de comandos, con instalador que toca 18 herramientas

- **Original:** https://github.com/GreatJack12/slim-ctx (commit auditado `46416026e8f5d98980e079990f1e3db840e4dfec`)
- **Qué promete:** CLI y MCP sin dependencias (Node 20+) que recorta la salida ruidosa de tests, builds, git y logs antes de que la lea tu agente, conservando errores, rutas, líneas y resúmenes. Ahorro de tokens medido por el autor en su propio `npm test`: 444 → 43 tokens.
- **SkillSpector:** 27/100 (15 avisos medios, cobertura parcial del 51,5 %: la cifra es un suelo, no un techo).
- **Riesgos reales frente a falsos positivos:** casi todo el ruido es «npx sin versión fijada» repetido en README e `index.html`. Lo real: el instalador recomendado (`npx github:GreatJack12/slim-ctx init`, sin fijar commit) escribe en la configuración de hasta 18 herramientas de IA —con copia `.bak`, eso sí—, puede instalar un hook que envuelve automáticamente tus comandos Bash en Claude Code, guarda la última salida en `~/.slim-ctx` (modo 0600) y su actualizador consulta la API de GitHub y limpia su caché de npx para bajar lo último. Ejecutar el comando que le pases es su trabajo, no un abuso; que lo haga también vía hook automático ya es una decisión tuya que conviene tomar a sabiendas.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni cuenta; sin telemetría según el código inspeccionado.
- **Prueba y límite:** se le pasó por tubería una salida de juguete con un error, con `HOME` de juguete y guardado desactivado: la devolvió íntegra con su cabecera de estadísticas y salida 0. No se probó el instalador, ni el hook, ni el MCP, ni el ahorro en una salida grande real.
- **Veredicto: CAUTION.** La idea ahorra tokens de verdad; úsalo primero como tubería manual desde un clon fijado, y el instalador automático solo tras revisar qué escribe en cada config.

## 3. agentlint — un 100/100 que es un diccionario

- **Original:** https://github.com/oskerine/agentlint (commit auditado `b73ed180d786f43a54e1f16a29f23cfe3f781398`)
- **Qué promete:** lint para `AGENTS.md`, `CLAUDE.md` y `SKILL.md` como si fueran código: rutas rotas, comandos y scripts que no existen, reglas duplicadas o contradictorias y desperdicio de tokens, en local y en CI, con implementaciones Node y Python sin dependencias y los mismos IDs de regla.
- **SkillSpector:** 100/100 (17 avisos, cobertura 87,8 %).
- **Riesgos reales frente a falsos positivos:** los cuatro avisos altos son falsos positivos de manual: «self-update» aparece dentro de una lista de subcomandos de gestores de paquetes que el linter reconoce, y «Return instruction» es el docstring «Return instruction files and warnings…». Los medios de enumeración caen en tests. Lo real es lo de siempre: la instalación recomendada es `npx --yes @oskerine/agentlint` o `uvx --from oskerine-agentlint`, sin versión fijada, y también se ofrece desde el repo de GitHub en movimiento. A su favor: sin claves API, sin cuentas y sin telemetría, y el código inspeccionado no hace llamadas de red.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni cuenta.
- **Prueba y límite:** se ejecutó la implementación Python desde la cuarentena, sin instalar, sobre una carpeta de juguete con un `AGENTS.md` que citaba una ruta y un script inexistentes: cazó los dos errores con su arreglo sugerido y salida 1. No se probó la versión Node, ni la Action de GitHub, ni reglas de duplicados y contradicciones en un repo grande.
- **Veredicto: CAUTION selectivo.** El 100 no describe el riesgo; el riesgo es instalar sin fijar. Desde un clon o con versión fijada, es de las herramientas útiles de esta tanda.

## 4. sawalgate — que la skill hable el idioma del usuario

- **Original:** https://github.com/techaurah/sawalgate (commit auditado `900c1ab6fbac99c957e8a2c15a996b5d9c185f0c`, creado el mismo 1 de enero)
- **Qué promete:** auditor de solo lectura, en Python de biblioteca estándar, que revisa una carpeta de skills y comprueba si cada una ordena responder en el idioma y la escritura del usuario: espejo de idioma, roman urdu, urdu en Nastaliq con RTL, hindi en devanagari, cambio de código e identificadores sin traducir.
- **SkillSpector:** 13/100 (2 avisos medios, cobertura 100 %).
- **Riesgos reales frente a falsos positivos:** los dos avisos caen en su archivo de tests, que lanza el propio auditor como subproceso. El auditor en sí no hace llamadas de red, no edita tus skills y no pide claves ni permisos: lee Markdown y puntúa. Su límite no es de seguridad sino de alcance: está centrado en urdu e hindi; para español no comprueba nada específico, aunque la regla general —responder en el idioma del usuario— sí la caza.
- **Coste / tarjeta:** MIT, gratis sin tarjeta ni cuenta.
- **Prueba y límite:** se ejecutó sobre sus ejemplos en cuarentena: la carpeta buena pasó con 0 hallazgos y la mala dio 2 altos, 4 medios y 3 bajos en JSON, con su resumen en roman urdu. No se probó contra un pack grande de skills reales.
- **Veredicto: SAFE.** Pequeño, legible y de solo lectura. Si tus skills atienden a usuarios que no hablan inglés, la pregunta que hace es la correcta; ojalá alguien haga la versión para español.

## 5. freekithub-skill — 80 herramientas gratis, y la duda de dónde corre cada una

- **Original:** https://github.com/richardor/freekithub-skill (commit auditado `c77db3a3c833b73af5c5d9ad8f4331b8b806a03d`)
- **Qué promete:** skill y servidor MCP oficial de FreeKitHub: 80 herramientas de navegador gratis (imagen, PDF, texto, datos) en 19 idiomas, con 22 herramientas MCP sin dependencias para formatear JSON, base64, SHA-256, JWT, CSV, traducción de subtítulos y más. MCP remoto sin instalar o local por stdio.
- **SkillSpector:** 52/100 (6 avisos, cobertura 86,7 %).
- **Riesgos reales frente a falsos positivos:** el aviso alto cae en una ruta de configuración citada en la documentación del MCP, no en un acceso real. Lo real es de arquitectura: si conectas el MCP remoto `https://freekithub.com/mcp`, los argumentos de cada herramienta viajan a su servidor, así que «los archivos nunca se suben» vale para las herramientas web locales, no para lo que tu agente mande por MCP. La skill además sugiere `npx freekithub-mcp` sin versión fijada y no declara alcance de herramientas. El servidor local, en cambio, es código legible sin dependencias y sin llamadas salientes en lo inspeccionado.
- **Coste / tarjeta:** MIT y gratis según su README, sin cuenta; no se verificó el servicio remoto ni si alguna herramienta web pide registro.
- **Prueba y límite:** se ejecutó su suite local en cuarentena: 8 de 8 tests en verde, incluido el servidor stdio respondiendo por entrada/salida estándar, sin red. No se probó el MCP remoto ni las 80 herramientas web.
- **Veredicto: CAUTION.** En local por stdio, razonable; el remoto, solo para datos que te dé igual que salgan de tu máquina, y nunca con el `npx` sin fijar.

## Qué haríamos con cada una

Nada se instala sin aprobación con este informe delante. Si hubiera que quedarse con dos: sawalgate tal cual para auditar packs, y agentlint desde un clon fijado para vigilar los `AGENTS.md` y `SKILL.md` propios —el 100/100 es ruido de diccionario—. slim-ctx merece una prueba como tubería manual antes de dejarle tocar configuraciones. freekithub, solo en local. Y pre-ship-secrets-check, a esperar a que su autor suba el escáner que promete.
