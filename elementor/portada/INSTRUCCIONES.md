# Portada · textos nuevos (widget HTML de Elementor)

- `widget-html-nuevo.html`: código completo para pegar en el widget **HTML** de la portada.
- `widget-html-original-respaldo.html`: el código que hay hoy en la web (copia de respaldo).

## Cómo aplicarlo
1. WordPress → Páginas → Portada → **Editar con Elementor**.
2. Haz clic en el único widget **HTML** de la página (contiene toda la animación 3D).
3. Selecciona todo el contenido del campo *Código HTML* (Ctrl+A) y bórralo.
4. Pega el contenido completo de `widget-html-nuevo.html`.
5. **Actualizar**. Si usas caché (LiteSpeed, WP Rocket, Cloudflare…), púrgala.

Para volver atrás, pega `widget-html-original-respaldo.html` de la misma forma.

## Qué cambia
- Hero: nuevo titular y subtítulo, 3 frases que rotan (packaging / campaña / web) y CTA «Agenda tu diagnóstico».
- Capítulos 01–05 y el bloque de contacto: títulos y textos nuevos. Se eliminaron las listas abstractas y las etiquetas que se repetían.
- Animación 3D: se quitaron los paneles «Qué muestra» y las etiquetas de biología (Soma, Sinapsis…). Las etiquetas ahora dicen Mirada / Rostro / Piel y Packaging / Campaña / Web / Marca.
- Formulario: el botón dice «Enviar» y el asunto del correo, «Solicitud de diagnóstico».
- La animación, los colores, el formulario y el botón «Pausar animación» siguen funcionando igual. Las frases que rotan también se detienen con la pausa.

## Ajustes responsive (versión 2)
Probado en 320×568, 360×640, 360×740, 390×844, 414×896, 768×1024, 1024×768, 1280×720, 1440×900, 1920×1080 y celular en horizontal (667×375, 844×390). Ningún elemento queda encima de otro.
- Celular en horizontal: texto a la izquierda y figura a la derecha, solo con lo esencial. Antes el texto quedaba encima de la figura.
- Etiquetas de las figuras 3D: ya no se pisan entre ellas, no salen de la pantalla y no entran en la columna de texto.
- Figura 3D en celular: más pequeña, para que no toque el texto.
- Bolsa (demo eye tracking):
  - La tarjeta toma su tamaño de la altura de la pantalla. En celular es más grande y el título va en una sola línea.
  - Las etiquetas (Marca 21%, Zona ciega…) siempre quedan dentro de la imagen y sin chocar entre sí.
  - En escritorio ya no toca el botón «Pausar animación».
- Notebooks de poca altura (720–900 px): textos y listas más compactos, sin tocar el indicador de capítulo ni el botón de pausa.

## Lista de servicios (versión 3)
- La sección 04 muestra los 6 servicios con nombre y descripción en todos los dispositivos. Antes, en celular solo aparecían como etiquetas y en pantallas bajas no aparecían.
- Descripciones (basadas en la página /servicios/):
  - Branding: Marca probada con personas antes de lanzarla
  - Business Intelligence: Estudios y datos de venta en un solo tablero
  - E-commerce: Menos fricción en el camino a la compra
  - Marketing digital: Piezas probadas antes de invertir en medios
  - SEO: Visible en buscadores y en respuestas de IA
  - Desarrollo web: Sitios y aplicaciones con IA integrada
- Celular y tablet: lista en 2 columnas. Escritorio: lista en filas con código S·01–S·06.

## Capítulo 02 «Qué medimos»: lentes de eye tracking (versión 4)
- La animación de corrientes de señales se reemplazó por unos lentes de eye tracking en vista explosionada, hechos con las mismas partículas que el resto de la escena (no usa imágenes).
- Marco y patillas en verde lima para que se distingan sobre el fondo oscuro.
- Piezas separadas: lente, placa de circuito, batería (ámbar) y tapa de la carcasa.
- Cable flexible naranja por el que viajan pulsos de señal en lima.
- Etiquetas: «Cámara ocular · mirada», «Cámara de escena» y «Sensor de piel». En celular son más cortas: «Mirada», «Escena» y «Piel».
- Los lentes giran levemente y se detienen con «Pausar animación».

## Neurona más grande y lentes que se explican solos (versión 5)
- Capítulo 01: la neurona ocupa más espacio (hasta 80 % del alto) sin invadir la columna de texto. En pantallas de poca altura mantiene el tamaño anterior.
- Capítulo 02: una persona con los lentes, y cada medición se ve en acción:
  - Mirada: los ojos detrás de los cristales se mueven; un rayo lima sale de ellos hasta un punto de fijación que se desplaza.
  - Rostro: una cámara facial frente a la cara, con su campo de visión; una línea de escaneo recorre el rostro y enciende los puntos faciales (cejas, nariz, pómulos, boca, mentón).
  - Piel: junto al sensor de la patilla corre una curva de respuesta electrodérmica.
- Etiquetas: «Mirada · eye tracking», «Rostro · cámara facial» y «Piel · sensor EDA». En celular: «Mirada», «Rostro» y «Piel».

## Capítulo 03: diagrama del método (versión 6)
- La lista de 4 pasos se reemplazó por un diagrama propio:
  - Entradas: Mirada · Rostro · Piel y «Tus datos de negocio».
  - Flujo: 01 Sincroniza → 02 Depura → 03 Cruza → 04 Predice. Un pulso lima recorre los pasos y se detiene con «Pausar animación».
  - Resultado: «Probabilidad de funcionar» con barras por alternativa y el «Por qué», marcado como ejemplo ilustrativo.
- Cita: «Flujo basado en Usman et al., 2025, Frontiers in Computational Neuroscience» (https://doi.org/10.3389/fncom.2024.1516440). No se copió la figura del paper: el diagrama es propio.
- En celular el diagrama se compacta: pasos sin descripción y cita corta.
- En celular, la figura 3D se achica cuando hace falta para no tocar nunca el texto.
- Captura de referencia: diagrama-capitulo-03.png

## Sección final: logo de Neurogenomic (versión 7)
- El círculo amarillo (retícula y mapa de calor) se reemplazó por el logo de Neurogenomic del «Sistema de logos v2», armado con las mismas partículas:
  - Anillo de 8 segmentos en lima de marca #7FB125.
  - Segmento de arriba a la derecha desplazado hacia afuera, en blanco (versión sobre fondo oscuro).
  - Triángulo blanco al centro.
- Animación: el logo se balancea suave en 3D y el segmento desplazado «late» hacia afuera. Se detiene con «Pausar animación».

## Capítulo 01: neurona de extremo a extremo (versión 8)
- La neurona cruza la pantalla:
  - Soma y dendritas a la derecha, hasta el borde.
  - Axón largo con vaina de mielina y nodos de Ranvier.
  - Sinapsis con una segunda neurona en el borde izquierdo.
- El axón pasa siempre por debajo del texto: su altura se calcula según dónde termina el párrafo en cada pantalla.
- Si no hay altura suficiente (pantallas muy grandes con el titular en 4 líneas), la neurona se achica un poco y queda anclada al borde derecho, sin tocar el texto.
- En celular ocupa todo el ancho, arriba del texto.
- El velo oscuro del capítulo 01 se concentra detrás de las letras, para que el axón se vea completo.

## Versión 9: dendritas visibles, animaciones más grandes, Ley 21.719 y datos legales
- Neurona:
  - Dendritas más gruesas, más densas y más brillantes.
  - La neurona entra completa en pantalla, sin salirse por arriba ni por los lados.
  - No toca el texto ni el indicador de capítulo.
- Lentes (capítulo 02) y servicios (capítulo 04): animaciones más grandes en escritorio, tablet y celular.
- Ley 21.719 (texto oficial en BCN, https://www.bcn.cl/leychile/navegar?idNorma=1209272):
  - Capítulo 02: los datos biométricos son datos sensibles (art. 2 g) y solo se registran con consentimiento expreso (art. 16).
  - Formulario: «Acepto que Genomic Complexity SpA (Neurogenomic) use este correo solo para responder mi solicitud, conforme a la Ley 21.719».
  - Contacto: bloque legal con los derechos del titular (acceso, rectificación, supresión, oposición, portabilidad y bloqueo) y los datos del responsable.
  - No se publica fecha de entrada en vigencia. El texto vigente en BCN (versión del 05-02-2026) indica el 15 de octubre de 2027, no el 1 de diciembre.
- Datos legales, tomados del certificado de estatuto:
  - Razón social: Genomic Complexity SpA. RUT: 77.958.319-8. Dirección: Laurel 120, Copiapó, Región de Atacama.
  - Aparecen en el pie, en el bloque legal y en los datos estructurados (schema.org: legalName, taxID, address).
- Celular: el logo de la sección final se ve completo y se desvanece cuando el texto de contacto sube hacia él.

## Versión 10: marca más brillante y plantilla .json de Elementor
- Inicio: los puntos de «NEUROGENOMIC» son más brillantes (blanco puro, lima más intenso y puntos algo más grandes).
- Nuevo archivo `portada-neurogenomic.json`: plantilla de página de Elementor lista para importar. Contiene:
  - un contenedor a ancho completo, sin márgenes, con la clase `lx-el`;
  - el widget HTML con la versión 10 completa;
  - el ajuste de página «Elementor Canvas» y el título oculto.

### Cómo importar el .json
1. WordPress → Plantillas → Plantillas guardadas → «Importar plantillas» → elegir `portada-neurogenomic.json` → «Importar ahora».
2. Abrir la portada con Elementor → ícono de carpeta («Añadir plantilla») → pestaña «Mis plantillas» → «Portada Neurogenomic» → «Insertar».
3. Borrar el contenedor antiguo para que no quede duplicado.
4. Verificar que el diseño de página sea «Elementor Canvas» (Configuración de página → Diseño). Pulsar «Actualizar» y purgar la caché.

El archivo pesa ~0,95 MB. Si el sitio rechaza la subida por tamaño, sube el límite de carga (upload_max_filesize) o usa el método de pegar el HTML en el widget.

## Versión 12: el .json se importa idéntico al archivo
- Causa: al importar plantillas, Elementor/WordPress puede borrar las barras invertidas (\) del código. El HTML tenía 6.788, casi todas en la librería 3D (Three.js). Sin ellas, la librería falla: no aparecen las partículas ni las figuras y la marca queda en letras sólidas.
- Solución:
  - Los 3 scripts van codificados en base64, con un cargador mínimo. El HTML ya no tiene ninguna barra invertida y la importación no puede dañarlo.
  - El fondo oscuro de la página va dentro del propio HTML y también en los ajustes de página del .json (#050607, Elementor Canvas, título oculto).
  - El contenedor y el widget tienen margen y relleno en cero, igual que la portada original.
- Verificado con capturas, sección por sección, en 1280×720 y 390×844: igual a la versión anterior. También funciona simulando el borrado de barras y abriendo el archivo solo en el navegador.

## Versión 13: responsive revisado en 16 dispositivos
- Encuadre de las figuras 3D: ahora se calcula con la extensión real de cada figura (99 % de las partículas, antes 96 %), así que las puntas (batería y curva de la piel de los lentes, dendritas, órbitas) ya no rozan el texto.
- Escritorio: separación fija de 72 px entre la figura y la columna de texto. Las figuras se escalan algo menos (92 % del espacio libre; antes 97 %).
- Celular en horizontal: «NEUROGENOMIC» deja libre la esquina del botón de pausa.
- Revisión nueva: oculta el texto, mide si la figura 3D pasa por esa zona (con 14 px de margen) y además revisa los choques entre textos y etiquetas.
  - Celulares: 360×800, 390×844, 412×915.
  - Tablets: 768×1024, 820×1180, 1024×768.
  - Notebooks y monitores: 1280×720, 1280×800, 1366×768, 1440×900, 1536×864, 1920×1080, 2560×1440.
  - Celular en horizontal: 667×375, 844×390, 915×412.
  - Resultado: sin superposiciones. La única alerta, en el formulario, es el texto de ejemplo «tu@empresa.cl» dentro del campo, no una figura.

## Versión 14: neurona más grande y menos brillante, bolsa y «Cómo trabajamos» más limpios
- Neurona:
  - Menos brillo, para que se distingan las dendritas, el soma y el axón.
  - Más grande: el axón se ubica a la altura que deja la neurona más grande y entera en pantalla, siempre bajo el texto.
  - El texto del capítulo 01 se alinea arriba en escritorio, para dejar más espacio a la neurona.
  - La escena casi no gira en este capítulo, ni con el mouse, así que la neurona ya no se sale por los bordes.
  - En celular horizontal deja libre la esquina del botón de pausa.
- Bolsa: se eliminó la descripción de abajo («Cada círculo es una fijación…»). En pantallas de escritorio bajas la tarjeta es más compacta y no toca el indicador ni el botón de pausa.
- Cómo trabajamos:
  - Se eliminó la cita «Flujo basado en…».
  - El párrafo es más corto: «La IA ordena tus señales, las cruza con tus datos de negocio y te dice qué alternativa funcionará mejor y por qué.»
  - Los pasos quedan solo con su nombre: Sincroniza, Depura, Cruza, Predice.
- Revisado sin superposiciones en 19 tamaños, incluidos los de las capturas del cliente (1149×718, 1497×700 y 1774×769), con el mouse en los extremos.

## Versión 15: auditoría UX/responsive y rendimiento
- Rendimiento:
  - Three.js r128 se carga desde cdnjs en vez de ir dentro del HTML. El widget baja de 1,17 MB a 0,36 MB.
  - La marca NEUROGENOMIC se ve desde el primer pintado (LCP).
  - CLS 0: tamaño inicial de la marca igual al final, fuentes incrustadas con font-display:block y el inicio se muestra cuando su fuente ya cargó (máximo 1,2 s).
- Táctil: todos los enlaces y botones con un área de 44 px o más (servicios, pie, correo, «Método», «Alcance», casilla de aceptación, botón «Enviar»).
- Accesibilidad:
  - El botón «Enviar» tiene nombre accesible en celular.
  - Etiquetas informativas en 12 px como mínimo.
- Conversión: botón «Agenda tu diagnóstico» después de «Qué puedes poner a prueba» (escritorio y tablet horizontal).
- Tablet vertical: la propuesta de valor del inicio es más grande.
- CSS agregado: css-auditoria-v15.css.
- Ajustes recomendados fuera del widget (WordPress/Elementor):
  - Desactivar Google Fonts de Elementor (Roboto y Roboto Slab no se usan).
  - Agregar una meta description.

## Versión 16: coherencia entre texto y animación (Fase 2 aprobada)
1. Celular: la figura se apoya sobre el texto. La separación medida es de 16 a 40 px; antes había 135–184 px vacíos. Las figuras son más grandes y el velo oscuro cubre solo el texto, así que se ven con brillo pleno.
2. Texto y figura se encienden juntos con el scroll:
   - 02 Qué medimos: «el movimiento de los ojos», «las expresiones faciales» y «la respuesta electrodérmica» se subrayan en lima junto con su etiqueta (Mirada / Rostro / Piel), y esa parte del dibujo brilla más.
   - 03 Cómo trabajamos: Sincroniza → Depura → Cruza → Predice avanzan con el scroll (antes, un ciclo de 4 s), con 4 etiquetas nuevas en la esfera y la parte correspondiente destacada.
   - 04 Servicios: la fila activa (línea lima y nombre en lima) coincide con el punto encendido de la rueda. Al pasar el mouse o el foco por una fila, se enciende su punto.
   - 05 Qué puedes evaluar: Packaging → Campañas → Web → Marca, con su etiqueta en la órbita.
3. Escritorio: cada figura queda a 64 px de la columna de texto y centrada en altura con el texto, sin salirse de la pantalla.
4. Menos scroll vacío: capítulos de 160vh (antes 210vh) e inicio de 140vh (antes 175vh). El texto del inicio sigue visible mientras la marca se desarma.
5. Consistencia:
   - La demo usa el mismo margen que el resto; su subtítulo pasa a «02 / 05 Demostración · eye tracking».
   - El indicador flotante muestra solo el número y el avance, y ya no dice «Neurona».
   - Un solo término: «respuesta electrodérmica».
   - El botón de contacto que lleva a /contacto/ dice «Elegir fecha y hora»; los demás siguen como «Agenda tu diagnóstico» (#lx-cta).
- Con movimiento reducido activado, los resaltados cambian sin transición.
- CSS agregado: css-coherencia-v16.css.

## Versión 17: signo Ψ de Neurogenomic y logos del grupo
- Sección final: el anillo con triángulo pasa a ser el signo de Neurogenomic, la letra griega Ψ (psi):
  - Hecho con partículas blancas: asta, cuenco en U y remates de serifa.
  - Mantiene el balanceo suave en 3D.
  - En escritorio queda centrado con el título, con 60 px de aire arriba.
- Nueva franja «Genomic Industries · Empresas del grupo» sobre el pie, con los 7 logos de la propuesta de rediseño:
  - Genomic Industries, Neurogenomic, Metal Genomic, Scalagenomic, AllFirstDiscovery, Genoticias y Outly.
  - Recortados de la imagen de la propuesta, en WebP (38 KB en total), incrustados en el HTML y con texto alternativo.
  - 7 columnas en escritorio, 4 en tablet y 2 en celular (el último, centrado).
  - Los archivos sueltos están en elementor/portada/logos/.
