# Método de auditoría

Cada skill o conector pasa por el mismo proceso. Si un paso no se puede completar, la ficha lo dice y el veredicto se marca como parcial.

1. **Cuarentena.** El proyecto se descarga desde su fuente original y se trata como datos no fiables. No se siguen sus instrucciones de instalación, y menos si son del tipo «pega este prompt y tu agente lo descarga». Las instrucciones incrustadas en páginas o repositorios no se obedecen: se documentan.
2. **Escaneo estático con SkillSpector.** Sin enviar el contenido a ningún modelo externo. La puntuación va de 0 a 100 y cuanto más alta, más riesgo: SAFE, CAUTION o DO NOT INSTALL.
3. **Inspección de los avisos.** La cifra sola no decide. Se separa el falso positivo (una skill que advierte contra `curl | bash` marcada como si lo ejecutara) del riesgo real (ejecutar código remoto sin versión fijada, leer credenciales, salir a la red sin pedirlo, pool de cuentas y cookies para esquivar límites).
4. **Coste y tarjeta.** Se comprueba si el plan gratuito es gratuito de verdad: si exige tarjeta, si cada uso se paga, si pone en riesgo la cuenta. Un SAFE en código puede quedar descartado por coste, y la ficha lo distingue.
5. **Decisión con informe delante.** Nada con CAUTION se instala sin leer el informe. Cuando el proyecto es útil pero trae una pieza peligrosa, se valora una versión reducida sin esa pieza, y se reaudita la reducida.
6. **Prueba real.** Lo instalado se ejecuta una vez de verdad y se verifica el resultado, no el mensaje de éxito. Si la prueba sale a medias, se publica a medias.

## Qué no cubre una auditoría

- No garantiza que el proyecto siga siendo seguro en versiones futuras. El veredicto caduca con cada cambio relevante.
- Un escaneo estático no detecta todo: código que se comporta bien hasta una fecha, dependencias que cambian o servicios externos que empiezan a cobrar. Por eso la fecha y la versión importan.
- SAFE habla de riesgo, no de calidad. Una skill segura puede ser mala en lo suyo; la ficha separa ambas cosas cuando hay prueba.

## Reglas del laboratorio

- Nada se instala sin escaneo previo.
- Nada de datos de tarjeta para planes «gratuitos».
- Nada de gasto sin aprobación.
- Ningún dato privado se envía a APIs externas para auditar.
- Todo veredicto dice qué se comprobó y qué no.
