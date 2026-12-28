# Las skills oficiales de Remotion: no instales el paquete entero

**Veredicto: CAUTION selectivo. SkillSpector: 0–12/100 en 11 de las 14 skills, pero 67/100 en `remotion-maps`, 99/100 en `remotion-best-practices` y 100/100 en `remotion-markup`.**

Remotion es de lo más serio que hay para hacer vídeo con código: React, render local y automatización. Sus skills oficiales prometen que tu agente sepa crear, subtitular, renderizar y desplegar vídeos sin reinventar la rueda. La promesa es buena. El problema es el envoltorio: el README te ofrece instalarlas todas de golpe con `npx skills add remotion-dev/skills`, y dentro del paquete no todo merece la misma confianza.

## Qué revisamos

Descargamos el repositorio oficial en cuarentena el 2026-12-28, en el commit `2d814248b8204fd4ee081ec67a8d334f020a3b88`, sin ejecutar ninguno de sus comandos. Escaneamos las 14 skills con SkillSpector en modo estático (`--no-llm`) y después inspeccionamos a mano los avisos y los comandos que las skills ordenan ejecutar.

El resultado se parte en dos:

| Grupo | Skills | SkillSpector |
|---|---|---|
| Tranquilas | docs, license, multimedia (0/100); interactivity (7/100); create, studio, upgrade (10/100); captions, elements, render, saas (12/100) | 0–12/100 |
| Para leer con lupa | maps (67/100), best-practices (99/100), markup (100/100) | 67–100/100 |

## Riesgos reales frente a falsos positivos

Gran parte de la puntuación alta es ruido del escáner: 110 avisos de «MCP Rug Pull» sobre textos que simplemente describen herramientas y referencias. Eso no es un ataque; es documentación extensa que el escáner no sabe distinguir de instrucciones cambiantes.

Pero hay tres cosas reales que conviene saber antes de instalar:

1. **Instala paquetes.** `remotion-markup` ordena repetidamente `npx remotion add @remotion/...` para añadir dependencias según la técnica (fuentes, GIF, 3D, efectos). Es el flujo normal de Remotion y usa el gestor del proyecto, pero significa que la skill modifica tu proyecto e instala código de terceros. Eso se aprueba caso a caso, no en bloque.
2. **Claves de API en el código de ejemplo.** Las técnicas de mapas piden pegar claves de MapTiler, Mapbox o Google en archivos del proyecto, y la skill de render muestra pasar la clave de licencia de Remotion como argumento de línea de comandos. Una clave en un archivo que luego se sube a GitHub, o en un comando que queda en el historial, es una fuga esperando ocurrir. Si las usas, variables de entorno y `.gitignore` desde el primer minuto.
3. **La skill de licencia puede venderte.** `remotion-license` no solo explica la licencia: incluye el flujo completo para comprar una a través de un servidor MCP y Stripe Checkout. Remotion es gratis para personas y organizaciones de hasta 3 personas, según su propia skill; para equipos mayores hay licencia de pago. Que una skill pueda iniciar una compra exige que ninguna compra se haga sin tu confirmación explícita del precio final, aunque la skill lo presente como un paso más del flujo.

## Coste y tarjeta

Las skills son gratuitas y Remotion también para uso individual y equipos de hasta 3 personas. Sin tarjeta para empezar. El coste aparece si tu organización supera ese tamaño o si renderizas en la nube (AWS Lambda, con su cuenta y su factura). La skill `remotion-saas` describe ese despliegue: útil, pero ya no es «gratis y local».

## Prueba real y sus límites

No instalamos el paquete ni renderizamos con él en esta auditoría: hacerlo habría exigido ejecutar `npx` e instalar dependencias, justo lo que el método del laboratorio no hace sin aprobación e informe delante. Lo comprobado es el contenido completo de las 14 skills, sus comandos y el escaneo. Lo no comprobado: que el render funcione en tu máquina, la calidad del vídeo resultante y el comportamiento de las dependencias que `remotion add` instale.

## Para quién sirve

Para quien hace vídeo con código y quiere que su agente siga las prácticas oficiales de Remotion. La forma sensata de usarlo no es «instala las 14», sino elegir: `remotion-create`, `remotion-render`, `remotion-captions` y `remotion-docs` cubren el flujo básico con puntuaciones bajas. `remotion-markup` es la más útil y también la que más toca tu proyecto: instálala sabiendo que pedirá añadir paquetes. Las de mapas, solo si necesitas mapas y gestionas las claves fuera del código.

**Fuente original:** https://github.com/remotion-dev/skills
