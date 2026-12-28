# La skill para ahorrar tokens que pesa casi 8.000 palabras

**Veredicto: CAUTION. SkillSpector: 75/100, casi todo falso positivo. El problema real no es de seguridad: es de aritmética.**

Si vives en el plan gratuito de un agente, una skill llamada `token-optimization` suena a dinero encontrado. Promete reducir el consumo de tokens con un método por capas: medir dónde se van, hacer cacheable el prefijo estable, adelgazar el contexto que se carga siempre, comprimir el historial, enrutar cada tarea al modelo adecuado y recortar la salida. Todo eso es sensato. Lo auditamos porque el ahorro de cuota es justo el tipo de promesa que conviene verificar antes de creer.

## Qué revisamos

Descargamos el repositorio `bm629/agent-skills` en cuarentena el 2026-12-28, en el commit `7f3a7ecc18621deac40b5c366bcceeb84089d912`, y auditamos la carpeta `skills/token-optimization`: un `SKILL.md` de 417 líneas y cinco archivos de referencia. Solo texto: ningún script, ningún ejecutable, ninguna llamada de red. Licencia MIT.

## El 75/100 que no es lo que parece

SkillSpector le da 75/100 y recomienda no instalar, con avisos de «espionaje del agente», «envenenamiento de memoria» y «fuga del prompt del sistema». Inspeccionados, son falsos positivos de manual: la skill habla *de* prompts del sistema y archivos de memoria porque su trabajo es recortarlos, y de hecho ordena lo contrario de lo que el escáner teme: «nunca recortes el prompt del sistema ni las restricciones de seguridad». No hay instrucciones de exfiltrar nada ni de saltarse reglas. Aquí la cifra sola habría descartado una skill inofensiva, y por eso el método del laboratorio inspecciona los avisos en vez de obedecer el número.

## El problema real: se come su propio ahorro

Contamos las palabras: el `SKILL.md` tiene unas 3.000 y las referencias unas 4.900. Casi 8.000 palabras en total. Las referencias se cargan bajo demanda, que es la práctica correcta, pero el archivo principal ya es un bloque grande de instrucciones que el agente debe leer para aprender a ahorrar. La propia skill lo sabe: su paso 3 dice que los archivos que se cargan siempre deben quedarse por debajo de unos 1.500 tokens y que los ejemplos van a referencias. Ella misma no cumple su consejo en el archivo principal.

Eso no la hace inútil. Hace que su valor dependa de cómo la uses:

- **Como lectura y lista de comprobación, vale mucho.** Las ideas —prefijo estable para caché, medir antes de comprimir, tokens por tarea y no por petición, descargar trabajo repetitivo a modelos baratos o gratuitos— son las que de verdad estiran una cuota gratuita.
- **Como skill instalada tal cual, su coste de entrada puede superar el ahorro** en sesiones cortas. Si la instalas, recórtala a lo que tu agente no hace ya.

## Coste y tarjeta

Gratis, MIT, sin tarjeta y sin servicios externos. El único coste es el contexto que ocupa.

## Prueba real y sus límites

La prueba fue documental y de medición: contenido íntegro leído, avisos inspeccionados y tamaño contado palabra a palabra. No la instalamos ni medimos ahorro en sesiones reales, así que no afirmamos ningún porcentaje de ahorro. Las cifras de ahorro que circulan para estas técnicas (caché de prefijo, enrutado por complejidad) dependen del proveedor y de tu patrón de uso; quien te prometa un número exacto sin medir tu caso te está vendiendo algo.

## Para quién sirve

Para quien exprime un plan gratuito y quiere un mapa ordenado de dónde se van los tokens. Léela, quédate con tres o cuatro tácticas aplicables a tu flujo y descarta el resto. Instalarla entera para ahorrar tokens es como comprar un libro de minimalismo de 800 páginas: la idea es buena, el formato se contradice.

**Fuente original:** https://github.com/bm629/agent-skills/tree/main/skills/token-optimization
