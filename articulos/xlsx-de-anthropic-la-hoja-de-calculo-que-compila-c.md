# La skill xlsx de Anthropic: la hoja de cálculo que compila C en tu máquina

**Veredicto: CAUTION. SkillSpector: 42/100.**

Anthropic publicó en abierto las skills que, según la empresa, están detrás de las capacidades de documentos de Claude. La de hojas de cálculo, `xlsx`, promete lo que cualquiera que lleve contabilidad quiere oír: crear y editar Excel con fórmulas de verdad, cero errores de fórmula y recálculo obligatorio antes de entregar. Es probablemente la skill de documentos más útil que puedes darle a un agente. También trae 12 scripts en Python, y uno de ellos compila código C en tu máquina. Vamos por partes.

## Qué revisamos

Descargamos el repositorio oficial `anthropics/skills` en cuarentena el 2026-12-28, en el commit `719bc4d770751e89b8937629f83a2f87bcdef070`, y auditamos la carpeta `skills/xlsx` completa: su `SKILL.md`, su licencia y sus 12 scripts. Escaneo estático con SkillSpector (`--no-llm`, cobertura del 90,6 %; el resto son esquemas XML estándar de Office que el escáner no pudo evaluar del todo) e inspección manual de los scripts.

## Qué salió

El escáner marca 42/100 con seis avisos: ejecución de código peligrosa, exfiltración de datos y exceso de privilegios. Inspeccionados uno a uno:

- **Ejecución de código: real, pero es su trabajo.** La skill recalcula las fórmulas lanzando LibreOffice (`soffice`) como subproceso. Sin eso, un Excel generado por un agente muestra fórmulas sin valores calculados. Es ejecución local de una herramienta conocida, no código remoto.
- **El shim en C: lo más llamativo.** En entornos donde los sockets Unix están bloqueados, `scripts/office/soffice.py` escribe un pequeño programa en C, lo compila y lo precarga para que LibreOffice arranque. Es una solución ingeniosa y está a la vista, pero «la skill de Excel compila código nativo» es exactamente el tipo de cosa que hay que saber antes de instalar, no después. En una máquina normal ese camino ni se activa.
- **Exfiltración: falso positivo.** No encontramos llamadas de red en los scripts; el aviso viene de patrones de texto, no de conexiones reales.
- **`pip install` de reserva.** La skill dice que `openpyxl`, `pandas` y `markitdown` vienen preinstalados y que no se instale nada salvo que un import falle. Razonable, pero si tu agente sigue la instrucción al pie de la letra en un entorno sin esos paquetes, instalará desde PyPI sin fijar versiones.

## Coste y tarjeta

Gratis y sin tarjeta. La carpeta `xlsx` trae licencia Apache 2.0 en su `LICENSE.txt`, así que se puede usar y adaptar. Ojo con el matiz general del repositorio: Anthropic avisa de que las skills son de demostración y educación, y de que el comportamiento en Claude puede diferir. No hay versiones publicadas: el repositorio cambia por commits, así que el veredicto vale para el commit auditado.

## Prueba real y sus límites

No ejecutamos los scripts en esta auditoría. Instalar una skill CAUTION exige informe delante y aprobación, y el laboratorio no se salta su propio método ni con Anthropic. Lo comprobado: contenido íntegro, scripts leídos, licencia y escaneo. Lo no comprobado: que el recálculo con LibreOffice funcione en tu entorno y que las hojas resultantes abran sin errores en Excel. Si la instalas, la primera prueba sensata es una hoja pequeña con fórmulas conocidas —una suma de asientos, por ejemplo— y verificar los totales antes de confiarle la contabilidad de verdad.

## Para quién sirve

Para quien trabaja con hojas de cálculo y quiere que el agente entregue fórmulas vivas y verificadas, no valores pegados. En contabilidad eso marca la diferencia entre una hoja auditable y una foto de números. El precio es aceptar que trae scripts que ejecutan LibreOffice y, en entornos restringidos, compilan un shim en C. Con esa información delante, es una instalación defendible; a ciegas, no.

**Fuente original:** https://github.com/anthropics/skills/tree/main/skills/xlsx
