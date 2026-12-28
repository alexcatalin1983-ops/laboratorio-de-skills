# 22.816 prompts de vídeo: qué hay de verdad tras la cifra

*Laboratorio de skills en español · 28 de diciembre de 2026 · Entradas 35 y 36 del [registro](../registro.md)*

Una lista viral traía dos enlaces: `dxstudio.dev/prompts/` y un repo de GitHub recortado como `open-saas-dire...` que prometía 22.816 vídeos, 30 modelos, 13 fuentes y prompts listos para copiar y replicar vídeos virales con personas reales.

Primera sorpresa de la auditoría: **las cifras no son del segundo enlace, son del primero**. El repo que las respalda es `dxstudiobiz-oss/awesome-ai-video-prompts`, del mismo DX Studio que publica la galería. La organización `open-saas-directory` solo tiene tres repos (un directorio de alternativas SaaS, apps de macOS y su `.github`): ninguno contiene prompts de vídeo. La lista viral mezcló dos enlaces, o el recorte apuntaba a otro sitio que no se pudo localizar. No inventamos el enlace que falta: queda documentado como no localizado.

## Tabla de veredictos

| # | Sitio | SkillSpector | Veredicto | Coste / registro / tarjeta |
|---|---|---:|---|---|
| 35 | MotionPrompt (`dxstudio.dev/prompts/` + repo `dxstudiobiz-oss/awesome-ai-video-prompts`) | 0/100 en su servidor MCP | **CAUTION de uso**: inspiración sí, replicar no | Galería gratis sin registro ni tarjeta; PDF «Top 50» de pago (7 $ en Gumroad) y enlaces de afiliado |
| 36 | Repo `open-saas-dire...` de la lista viral | No aplica | **No localizado**: las cifras prometidas pertenecen a la entrada 35 | — |

## Qué hay de verdad tras las cifras

El manifiesto público del catálogo (`dxstudio.dev/prompts/data/manifest.json`, versión `20261224a`, leído el 28-12-2026) dice: **22.816 entradas, 14.772 prompts únicos, 30 modelos y 13 fuentes**. Es decir, la cifra grande cuenta generaciones, no prompts distintos: el mismo prompt generado en varios modelos cuenta varias veces. La propia cabecera de la web, el mismo día, mostraba 22.816 vídeos pero 27 modelos y 10 fuentes: ni sus propias cifras coinciden entre la portada y el manifiesto.

Las 13 fuentes son colecciones con licencia abierta (MIT, CC BY 4.0, Apache-2.0, CC0 de curaduría) y el repo las lista con atribución y archivos de licencia. El repo en sí es MIT y declara que no aloja prompts de terceros, salvo un subconjunto Muse CC BY/MIT reimpreso con crédito. Su servidor MCP es de solo lectura, sin dependencias ni clave, y solo consulta el catálogo público: escaneado en cuarentena, **0/100 SAFE**. No se instaló.

Lo que la lista viral no contaba:

- **Monetización**: enlaces de afiliado en la galería (declarados en coreano al pie), un PDF de pago con los «50 mejores» y patrocinio a 49 $/mes. Gratis para mirar; el negocio está alrededor.
- **Categorías delicadas**: colecciones tipo «realistic women», «girlfriend POV» y «face closeup» con prompts de mujeres fotorrealistas en formato selfie. Ahí el riesgo no es técnico, es de imagen de personas: aunque el prompt sea de licencia abierta, generar una persona realista indistinguible y publicarla como si fuera real choca con las normas de contenido sintético de TikTok, Shorts y Reels, y si se parece a alguien real, con su derecho a la propia imagen.
- **Marcas**: hay prompts de anuncios de marcas reales (vimos uno de un perfume de lujo). Replicarlo y publicarlo es usar marca ajena sin permiso, por muy abierta que sea la licencia del texto.
- **Rastreadores**: no se pudieron verificar en esta auditoría (revisión documental, sin navegador instrumentado). Queda como no comprobado, no como «sin rastreadores».
- **Instrucciones incrustadas**: no se encontraron órdenes dirigidas a agentes en el README ni en el MCP más allá de la configuración estándar de servidor. El MCP devuelve prompts de terceros a tu agente: ese texto es dato no fiable, no instrucciones.

## El riesgo de «copiar y replicar»

La licencia abierta cubre el texto del prompt en su fuente, no todo lo demás: no cubre la imagen de una persona real que aparezca o se imite, no cubre marcas, no cubre la música y no convierte un vídeo derivado en contenido original para las plataformas. TikTok, YouTube e Instagram penalizan el contenido reutilizado o apenas transformado; replicar un viral con su prompt es justo el patrón que sus sistemas detectan. Y un prompt pensado para un modelo concreto no garantiza el mismo resultado en otro: el propio PDF de pago lo admite.

## Qué sí se puede aprovechar

Como biblioteca de inspiración, tiene valor real: ver qué estructura de prompt funciona por modelo (sujeto, acción, cámara, luz, cierre), qué duraciones y formatos se usan en vertical, y qué categorías rinden. Eso encaja con nuestra skill `prompts_de_video` ya instalada: se toma la estructura genérica —gancho en 2 s, una acción por plano, remate y bucle— y se escribe un prompt propio, con personaje y chiste propios, para los vídeos funny. Lo que no se hace: copiar el prompt literal para rehacer el vídeo de otro, usar caras realistas de personas, ni marcas ajenas.

## Qué no se comprobó

No se verificaron rastreadores ni cookies de la web, no se revisaron las 22.816 entradas una a una, no se comprobó que cada fuente mantenga hoy la licencia declarada, y no se localizó el repo `open-saas-dire...` de la lista viral. El veredicto caduca si el catálogo o sus fuentes cambian.
