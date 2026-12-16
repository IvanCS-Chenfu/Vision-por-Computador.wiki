# 📷 Visión 2D — Adquisición y fundamentos

⬅️ [Inicio del tema](Vision-2D-y-reconstruccion-geometrica) · ➡️ [Procesamiento y segmentación](Vision-2D-procesamiento-y-segmentacion)

Esta hoja explica qué produce una cámara y qué operaciones básicas podemos aplicar a sus datos. Incluye la adquisición de vídeo y una introducción a interfaces industriales; los valores y protocolos concretos dependen del equipo, por lo que las especificaciones deben consultarse en la documentación vigente.

## 📑 Índice de esta hoja

- [1. Adquisición, digitalización y representación](#1-adquisicion-digitalizacion-y-representacion)

  - [1.1. Cadena de adquisición y calidad de imagen](#11-cadena-de-adquisicion-y-calidad-de-imagen)

  - [1.2. Iluminación, óptica y sensores](#12-iluminacion-optica-y-sensores)

  - [1.3. Digitalización, píxeles y datos de imagen](#13-digitalizacion-pixeles-y-datos-de-imagen)

  - [1.4. Captura de vídeo, transporte e interfaces de cámara](#14-captura-de-vídeo-transporte-e-interfaces-de-cámara)

- [2. Fundamentos de análisis de imágenes](#2-fundamentos-de-analisis-de-imagenes)

  - [2.1. Canales y espacios de color](#21-canales-y-espacios-de-color)

  - [2.2. Vecindades, conectividad, máscaras y regiones de interés](#user-content-22-vecindades-conectividad-mascaras-y-regiones-de-interes)

  - [2.3. Histogramas y tablas de consulta](#user-content-23-histogramas-y-tablas-de-consulta)

  - [2.4. Convolución, correlación y plantillas](#user-content-24-convolucion-correlacion-y-plantillas)

  - [2.5. Frecuencia espacial y transformada de Fourier](#user-content-25-frecuencia-espacial-y-transformada-de-fourier)

<a id="1-adquisicion-digitalizacion-y-representacion"></a>
## 1. Adquisición, digitalización y representación

La captura establece qué información está disponible para el procesamiento. Las técnicas de esta hoja empiezan con datos ya codificados, pero una interpretación correcta requiere conocer cómo se formaron, cuantificaron y transportaron.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["1.1 Cadena de adquisición"] --> B["1.2 Iluminación, óptica y sensor"]
    B --> C["1.3 Digitalización y datos"]
    C --> D["1.4 Vídeo e interfaces"]
    click A "#11-cadena-de-adquisicion-y-calidad-de-imagen" "Cadena"
    click B "#12-iluminacion-optica-y-sensores" "Captura física"
    click C "#13-digitalizacion-pixeles-y-datos-de-imagen" "Digitalización"
    click D "#14-captura-de-vídeo-transporte-e-interfaces-de-cámara" "Transporte"
```

### 📚 Fuentes del apartado

| Fuente | Concepto respaldado |
|---|---|
| [EMVA 1288](https://www.emva.org/standards-technology/emva-1288/) | Método estandarizado para medir y presentar características de cámaras y sensores de visión. |
| [EMVA — GenICam](https://www.emva.org/standards-technology/genicam/introduction-new/) | Interfaz de programación común y módulos de GenICam, independiente de la tecnología de interfaz compatible. |
| [A3 — estándares de visión](https://www.automate.org/vision/vision-standards) | Organizaciones, alcance y especificaciones publicadas de estándares de interfaces de visión. |

<a id="11-cadena-de-adquisicion-y-calidad-de-imagen"></a>
### 1.1. Cadena de adquisición y calidad de imagen

Una imagen es una **medición indirecta** de la escena. La forma simplificada de la cadena es:

1. Una fuente ilumina la escena; los materiales absorben, reflejan o transmiten parte de la energía, y algunos objetos también emiten luz.
2. La óptica recoge una fracción de esa luz y la proyecta sobre el sensor. Enfoque, apertura, aberraciones y movimiento afectan a la imagen formada.
3. Los fotodetectores convierten la luz recibida en carga eléctrica durante el tiempo de exposición. La respuesta depende del sensor, del espectro recibido y de la exposición.
4. La lectura y la conversión electrónica producen valores digitales. Según la cámara, la salida puede conservar datos cercanos a la medición del sensor o incluir procesado como demosaicing, balance de blancos, corrección tonal, reducción de ruido y compresión.
5. El programa recibe una matriz con dimensiones, canales, tipo numérico y rango determinados por el formato de salida; esa matriz es la entrada efectiva del algoritmo.

La cadena concreta cambia entre dispositivos: por ejemplo, una cámara puede entregar datos RAW mientras otra aplica parte del procesado internamente. Por eso dos cámaras con igual resolución pueden producir entradas distintas. También conviene separar **condiciones de escena** (iluminación, materiales, textura y movimiento), **captura** (óptica, enfoque, exposición y sensor) y **representación** (muestreo, rango, canales y compresión). Más resolución no garantiza más detalle útil si el enfoque, el movimiento o la señal limitan la información.

La formación de imagen se puede examinar desde tres aspectos relacionados. La **geometría** determina dónde se proyecta un punto; la **radiometría** describe la energía luminosa que llega al sensor; la **digitalización** convierte la señal en muestras espaciales y códigos numéricos. Cambiar cualquiera de ellos puede modificar los píxeles aunque el objeto sea el mismo. Estos aspectos se desarrollan en [iluminación, óptica y sensores](#12-iluminacion-optica-y-sensores), [digitalización y píxeles](#13-digitalizacion-pixeles-y-datos-de-imagen) y el [modelo de cámara](Vision-2D-geometria-y-caracteristicas#52-formacion-de-imagen-y-modelo-de-camara).

La cámara resuelve el problema directo —escena, iluminación y cámara producen una imagen—; el algoritmo aborda el problema inverso e infiere propiedades de esa imagen. Esa inferencia requiere hipótesis sobre la escena o la señal, como continuidad, rigidez o constancia de apariencia, y puede admitir más de una explicación. Por ejemplo, una región oscura podría corresponder a un material oscuro, una sombra o una zona subexpuesta: los valores por sí solos no identifican cuál causa la produjo.

Una sola imagen monocular tampoco determina por sí sola la profundidad de cada punto: un píxel representa una dirección de observación y varios puntos sobre el mismo rayo pueden proyectarse en la misma posición. La geometría del apartado [5.2](Vision-2D-geometria-y-caracteristicas#52-formacion-de-imagen-y-modelo-de-camara) y el estéreo del [apartado 8](Vision-2D-movimiento-y-estereo#8-geometria-multivista-estereo-y-profundidad) muestran qué información adicional permite acotar esa ambigüedad.

Como mapa general, un sistema puede combinar adquisición, operaciones de bajo nivel (por píxel o vecindad), extracción de regiones o características, estimación geométrica e interpretación o decisión. Estas categorías describen tipos de trabajo, no una secuencia obligatoria: una aplicación puede omitir etapas o volver a una anterior para validar una hipótesis. No existe un pipeline universal.

**Resumen.** La imagen es una medición condicionada por la captura; antes de culpar al algoritmo, hay que revisar de dónde vienen sus datos.

#### 🧪 Ejemplo integrado

Si una cámara debe contar piezas oscuras sobre una cinta, primero se evalúa si la iluminación separa piezas y fondo, si el tiempo de exposición congela el movimiento y si la imagen conserva suficiente contraste. Después se elige un método de segmentación.

![Cadena de adquisición: etapas, fuentes de variación y comprobaciones](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/01_fundamentos/1_Cadena_Adquisicion.svg)

*En cada etapa puede originarse una variación. Las comprobaciones ayudan a distinguir problemas de escena, captura y representación.*

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Atribuir toda falla al algoritmo | Inspeccionar imagen original, iluminación, enfoque, exposición y codificación. |
| Confundir resolución con calidad | Revisar contraste, nitidez, ruido, saturación y escala del detalle. |
| Interpretar directamente un valor de píxel como propiedad del objeto | Considerar iluminación, óptica, sensor y procesado; una misma apariencia puede tener causas distintas. |
| Suponer que todas las cámaras entregan datos sin procesar | Consultar el formato de salida y qué transformaciones aplica la cámara o su controlador. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Iluminación, óptica y sensores](#12-iluminacion-optica-y-sensores) | Desglosa las condiciones físicas de la cadena. |
| [Digitalización, píxeles y datos](#13-digitalizacion-pixeles-y-datos-de-imagen) | Explica cómo la señal se convierte en muestras y valores que recibe el programa. |
| [Adquisición de vídeo y estándares](#14-captura-de-vídeo-transporte-e-interfaces-de-cámara) | Lleva la captura desde el sensor al programa. |
| [Formación de imagen y modelo de cámara](Vision-2D-geometria-y-caracteristicas#52-formacion-de-imagen-y-modelo-de-camara) | Formaliza la proyección geométrica y sus límites. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [EMVA 1288](https://www.emva.org/standards-technology/emva-1288/) | Caracterización y presentación de especificaciones de sensores y cámaras. |
| [A3 — guía de estándares](https://www.automate.org/vision/vision-standards) | Estándares que cubren componentes e integración de sistemas de visión. |
| [Szeliski — Computer Vision: Algorithms and Applications](https://szeliski.org/Book/) | Formación de imágenes como proceso directo y visión como inferencia de propiedades a partir de medidas. |

<a id="12-iluminacion-optica-y-sensores"></a>
### 1.2. Iluminación, óptica y sensores

La luz determina qué señal llega al sensor. En inspección visual se escoge la geometría de iluminación según la propiedad buscada: luz frontal para una apariencia general, lateral para relieve, campo oscuro para resaltar defectos que dispersan la luz y contraluz para siluetas. La iluminación difusa suaviza reflejos; la coaxial puede iluminar de manera uniforme superficies planas y reflectantes, donde las desviaciones de orientación o los defectos cambian la luz que vuelve a la cámara. Son principios de diseño, no garantías: importan el material, la forma, la orientación y el objetivo de medición.

| Qué se quiere observar | Configuración inicial | Efecto que se busca | Límite que conviene comprobar |
|---|---|---|---|
| Apariencia general de una superficie mate | Luz frontal amplia o difusa | Iluminación relativamente uniforme | En superficies brillantes aún pueden aparecer reflejos; comprobar uniformidad y saturación. |
| Relieve, rebabas o grabados | Luz lateral de ángulo bajo | Sombras y cambios de brillo alrededor del relieve | El contraste depende de la dirección; probar otra orientación si el rasgo queda alineado con la luz. |
| Arañazos o defectos que dispersan luz | Campo oscuro con luz rasante | Fondo oscuro y defectos brillantes cuando dispersan luz hacia la cámara | La respuesta depende de la orientación, el acabado y la transparencia del material. |
| Contorno, huecos o dimensiones exteriores | Contraluz | Silueta de alto contraste | Se pierde información de textura y color de la superficie. |
| Marcas o defectos en una superficie plana y reflectante | Luz coaxial | Retorno intenso en zonas planas alineadas y contraste en inclinaciones o discontinuidades | No equivale a eliminar reflejos: importa qué superficies reflejan luz hacia la cámara. |
| Superficie brillante, curva o con relieve complejo | Luz difusa tipo domo | Reflejos más suaves desde varios ángulos | Puede reducir el contraste de detalles pequeños que dependían de una reflexión direccional. |

La exposición depende de la irradiancia que llega al sensor y del tiempo de integración; apertura, tiempo de obturación y ganancia afectan brillo, profundidad de campo, desenfoque de movimiento y ruido. En vídeo, una exposición larga puede mezclar posiciones de un objeto móvil dentro de un cuadro. Un rolling shutter lee líneas en instantes distintos y puede deformar objetos en movimiento; un global shutter expone simultáneamente el área útil del sensor.

CCD y CMOS describen familias de sensores con arquitecturas diferentes. No conviene reducir su calidad a una regla «uno mejor que otro»: las especificaciones del modelo concreto y una medición comparable son más útiles. En sensores de color con mosaico, cada fotosito mide una respuesta espectral filtrada y el procesado reconstruye canales; por ello los valores RGB no son medidas perfectas de la reflectancia del objeto.

La exposición también tiene un compromiso temporal y espacial: aumentar el tiempo de integración recoge más señal, pero puede mezclar posiciones de una escena móvil; cerrar la apertura puede aumentar la zona enfocada, pero reduce la luz recibida. El nivel digital puede saturarse en luces altas o quedar cerca del ruido en sombras. Conviene distinguir esos límites físicos de una transformación posterior aplicada por la cámara, como balance de blancos, demosaicing o reducción de ruido.

**Resumen.** La iluminación y exposición forman la señal; un algoritmo no puede recuperar con certeza detalle que no se capturó.

#### 🧪 Ejemplo integrado

Una grieta superficial brillante podría desaparecer con iluminación frontal por reflejo. Una fuente oblicua o de campo oscuro puede hacerla visible; la elección se comprueba con varias orientaciones y una exposición que evite saturar.

![Esquemas de seis configuraciones de iluminación y los efectos que se busca producir](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/01_fundamentos/2_Comparativa_Iluminacion.svg)

*Esquema didáctico: muestra la geometría y el efecto esperado, no resultados fotométricos universales. La respuesta real depende de la superficie y de la orientación de la luz.*

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Subir ganancia para corregir mala iluminación | Mejorar primero la luz o la exposición; la ganancia también puede amplificar ruido. |
| Tratar CCD/CMOS como indicador suficiente de calidad | Comparar sensibilidad, ruido, rango, obturador y condiciones de medida del modelo. |
| Suponer que el color capturado es color físico directo | Considerar espectro, filtros, balance de blancos e iluminación. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Ruido y filtrado espacial](Vision-2D-procesamiento-y-segmentacion#31-ruido-y-filtrado-espacial) | Trata degradaciones que pueden originarse en captura. |
| [Calibración](Vision-2D-geometria-y-caracteristicas#53-calibracion-y-correccion-de-distorsion) | Modela la geometría óptica, no la iluminación. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [EMVA 1288](https://www.emva.org/standards-technology/emva-1288/) | Medición comparable de características de cámara/sensor. |
| [EMVA 1288, Release 4.0 Linear](https://www.emva.org/wp-content/uploads/EMVA1288Linear_4.0Release.pdf) | Sensibilidad, ruido, linealidad y configuración de medición para el modelo lineal. |
| [Szeliski — Computer Vision: Algorithms and Applications](https://szeliski.org/Book/) | Formación óptica de imagen, exposición y relación entre escena, luz y sensor. |
| [Basler — Light in Machine Vision](https://www.baslerweb.com/en-us/learning/illumination/) | Principios de iluminación frontal, transmitida, campo oscuro y selección según superficie y rasgo. |
| [KEYENCE — Machine Vision Lighting Selection Guide](https://www.keyence.com/products/vision/resources/vision-resources/basics-of-lighting-selection.jsp) | Selección de iluminación especular, difusa o transmitida según el objeto y el objetivo de inspección. |

<a id="13-digitalizacion-pixeles-y-datos-de-imagen"></a>
### 1.3. Digitalización, píxeles y datos de imagen

#### Muestreo espacial y temporal

El sensor registra la señal en posiciones espaciales discretas y, en vídeo, en instantes discretos. La **resolución espacial** indica cuántas muestras cubren la imagen; la frecuencia de captura describe cuántos cuadros se toman por unidad de tiempo. Son límites distintos.

Si una textura o un borde cambia más rápido que la rejilla puede representar, patrones diferentes pueden producir muestras parecidas: aparece **aliasing**. Antes de reducir una imagen se filtra para atenuar el detalle espacial que la nueva rejilla no podrá representar. El patrón resultante puede verse como bandas más anchas o formas falsas; el filtrado reduce ese efecto, aunque también suaviza detalle.

#### Cuantificación y profundidad de bits

La cuantificación asigna cada muestra a uno de un conjunto finito de códigos. Con `b` bits por canal hay `2^b` códigos posibles; esto establece una resolución de intensidad, pero no garantiza por sí solo más información útil ni más rango dinámico. También importan el ruido, el rango de señal y las transformaciones aplicadas antes de guardar.

Convertir una imagen de 16 a 8 bits requiere definir qué intervalo de intensidades se asigna a los 256 códigos de salida. Una escala basada en los mínimos y máximos de cada imagen puede ser útil para visualizarla, pero hace que imágenes distintas dejen de compartir una escala absoluta de brillo.

#### Matrices, canales y formatos

Una imagen leída por OpenCV es una matriz: el primer índice suele ser fila y el segundo columna, mientras que las coordenadas geométricas se escriben `(x, y) = (columna, fila)`. Puede haber un canal, varios canales o alfa; el tipo de dato determina qué valores son representables. El archivo, además, puede comprimir o transformar los datos almacenados.

Para inspeccionar la entrada sin pedir una conversión de color o profundidad, OpenCV ofrece `IMREAD_UNCHANGED`; el códec y el formato siguen determinando qué representación puede decodificarse. [OpenCV — modos de lectura](https://docs.opencv.org/4.5.3/d8/d6a/group__imgcodecs__flags.html).

```python
imagen = cv2.imread("escena.png", cv2.IMREAD_UNCHANGED)
if imagen is None:
    raise FileNotFoundError("No se pudo leer escena.png")
alto, ancho = imagen.shape[:2]
print(imagen.shape, imagen.dtype, imagen.min(), imagen.max())
```

El remuestreo al cambiar tamaño modifica la correspondencia píxel–escena. Si una imagen se reescala, puntos, cajas e intrínsecos deben transformarse de forma compatible cuando se requiera geometría.

**Resumen.** Una imagen no es solo ancho y alto: también importan tipo, canales, rango, muestreo y formato.

#### 🧪 Ejemplo integrado

Al convertir una imagen de 16 bits a 8 bits, se reduce el número de valores representables. La escala usada para la conversión debe corresponder al rango útil; una conversión directa sin analizar valores puede saturar o comprimir el contraste.

Los programas equivalentes en [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/01_fundamentos/python/3_inspeccionar_imagen.py) y [C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/01_fundamentos/cpp/3_inspeccionar_imagen.cpp) informan dimensiones, canales, tipo y rango, y guardan una conversión lineal a 8 bits basada en el intervalo observado. La conversión es para visualización; no reemplaza ni modifica el archivo original. La entrada de ejemplo es sintética: tiene 320 × 240 píxeles, tipo `uint16` y rango `[7000, 23024]`. La salida se mapea a `uint8` con rango `[0, 255]` usando esos extremos.

| Imagen utilizada: `uint16` | Resultado: conversión a `uint8` |
|---|---|
| ![Entrada sintética de 16 bits, 320 por 240 píxeles](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/01_fundamentos/3_Entrada_16bits.png) | ![Resultado de convertir linealmente la entrada a 8 bits](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/01_fundamentos/3_Resultado_8bits.png) |

*El resultado mostrado se generó ejecutando la versión C++; la versión Python produjo la misma matriz píxel a píxel. La conversión usa `x₈ = (x − 7000) × 255 / (23024 − 7000)`. Al usar el rango de esta imagen, el resultado mejora su contraste de visualización, pero los valores ya no son comparables directamente con los de otra imagen normalizada por separado.*

![Esquema de muestreo espacial, cuantificación y aliasing al reducir resolución](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/01_fundamentos/3_Muestreo_Cuantificacion.svg)

*El diagrama separa la discretización de posiciones de la discretización de amplitudes y muestra cómo el aliasing puede introducir un patrón aparente.*

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Asumir que todas las imágenes son `uint8` | Revisar tipo y rango antes de normalizar, mostrar o convertir. |
| Intercambiar fila/columna con x/y | Documentar cada convención y comprobar puntos sobre la imagen. |
| Redimensionar sin actualizar coordenadas | Aplicar la misma transformación a puntos e intrínsecos relevantes. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Canales y espacios de color](#21-canales-y-espacios-de-color) | Interpreta cómo se organizan los canales. |
| [Coordenadas y transformaciones](Vision-2D-geometria-y-caracteristicas#51-coordenadas-y-transformaciones-de-imagen) | Explica cómo cambian las posiciones al transformar una imagen. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — lectura y escritura de imágenes](https://docs.opencv.org/4.x/d4/da8/group__imgcodecs.html) | API de codecs y operaciones de entrada/salida de imágenes. |
| [OpenCV — transformaciones geométricas](https://docs.opencv.org/4.x/da/d6e/tutorial_py_geometric_transformations.html) | Reescalado, traslación, rotación y transformaciones de imagen. |
| [OpenCV — modos de lectura](https://docs.opencv.org/4.5.3/d8/d6a/group__imgcodecs__flags.html) | Efectos de `IMREAD_UNCHANGED`, conversión a color y conservación de profundidad según el modo de lectura. |
| [MIT — Image Sampling and Aliasing](https://visionbook.mit.edu/sampling_and_aliasing.html) | Muestreo de señales de imagen y aparición de aliasing. |
| [Szeliski — Computer Vision: Algorithms and Applications](https://szeliski.org/Book/) | Muestreo de imágenes, resolución y aliasing. |

<a id="14-captura-de-video-transporte-e-interfaces-de-camara"></a>
### 1.4. Captura de vídeo, transporte e interfaces de cámara

Una cámara industrial no se define solo por su conector. En la ruta de adquisición conviene preguntar por separado qué medio conecta los dispositivos, qué reglas transportan los cuadros, qué controlador o SDK los recibe y qué API usa la aplicación. Algunas normas abarcan varias capas, así que la tabla sirve para distinguir funciones y no para imponer una pila universal.

| Capa o función | Qué determina | Ejemplos y matices |
|---|---|---|
| Enlace físico y bus | Cableado, conectores, topología y límites eléctricos | USB 3.x, Ethernet y coaxial son tecnologías físicas/de comunicación; el nombre del conector no garantiza que dos cámaras compartan el mismo protocolo de visión. |
| Interfaz/estándar de visión | Reglas de transferencia de imágenes y, según el estándar, control, disparo o señales | GigE Vision se apoya en Ethernet; USB3 Vision en USB; Camera Link y CoaXPress conectan cámaras con un host de adquisición, que puede ser un frame grabber. |
| Control genérico | Cómo describir y configurar funciones de cámaras compatibles | GenICam reúne módulos como GenApi, GenTL y convenciones de nombres/formato; facilita interfaces comunes, pero no es el cable ni sustituye al transporte. |
| Backend, driver o SDK | Cómo el sistema operativo o fabricante enumera y recibe cuadros | OpenCV puede usar backends del sistema; algunas cámaras industriales requieren el SDK del fabricante o un productor GenTL. |
| API de la aplicación | Qué llamadas usa el programa para abrir y leer la fuente | `cv.VideoCapture` unifica varias fuentes compatibles; la API disponible no implica que todos los parámetros sean configurables en todos los dispositivos. |

![Esquema de las capas entre el sensor de la cámara y la aplicación](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/01_fundamentos/4_Capas_Captura_Camara.svg)

*El esquema muestra una ruta frecuente. Los estándares pueden cubrir más de una capa; GenICam es una familia de interfaces y convenciones para dispositivos compatibles, no un protocolo de transporte de píxeles.*

La elección se basa en necesidades medibles: resolución y formato, frecuencia de cuadros, latencia, longitud y flexibilidad del cableado, sincronización y disparo, alimentación, entorno, controladores y soporte del SDK. Hay que calcular el caudal de datos de la configuración real y verificar que lo sostengan la cámara, el enlace, el host y la aplicación. EMVA 1288 define métodos para caracterizar y presentar ciertas propiedades del sensor o la cámara; no certifica que un sistema completo cumpla la frecuencia o latencia de una aplicación. La Release 4 separa documentos para respuestas lineales y generales, por lo que también importa qué versión y modalidad declara una ficha.

OpenCV `VideoCapture` puede abrir cámaras, archivos o streams mediante backends diferentes. El backend determina qué propiedades están disponibles y cómo se interpretan. Un `set()` que devuelve éxito o una frecuencia leída con `get()` no demuestra por sí solo el modo producido: se comprueban las dimensiones de los cuadros entregados y se miden tiempos en el sistema que ejecutará la aplicación. Para cámaras industriales, puede hacer falta el SDK del fabricante o un transporte compatible.

Conviene distinguir tres medidas temporales. La **frecuencia configurada o declarada** es el valor solicitado o informado por la cámara/backend; el **intervalo de llegada al programa** se mide con el reloj del host cuando `read()` entrega cada cuadro; las **marcas temporales de adquisición** describen cuándo se expuso o disparó el sensor, si el dispositivo las proporciona. No son intercambiables: buffering, decodificación y planificación del sistema pueden separar la llegada del cuadro de su instante de captura. Para movimiento, disparos o sincronización entre cámaras se necesitan las marcas y señales pertinentes y una validación con el equipo concreto.

**Resumen.** Separa conexión, transporte, driver/SDK y API; luego comprueba cuadros y tiempos observados en la configuración real.

#### 🧪 Ejemplo integrado

El [programa de captura y medición en Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/01_fundamentos/python/4_medicion_captura_video.py) acepta un índice de cámara o una ruta de vídeo. Para probar una cámara puede solicitar un modo y compara lo solicitado con las propiedades informadas y las dimensiones reales de los cuadros; también cuenta lecturas fallidas, calcula intervalos de entrega al proceso y puede guardar un CSV.

Desde la raíz del repositorio, con el entorno Python preparado según [`OpenCV/README.md`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/README.md):

```bash
# Cámara por defecto: solicita modo y registra una secuencia acotada
OpenCV/.venv/bin/python OpenCV/01_fundamentos/python/4_medicion_captura_video.py \
  0 --frames 300 --width 1280 --height 720 --fps 30 --csv captura.csv

# Archivo: comprueba la lectura y las dimensiones; su ritmo no mide el de captura original
OpenCV/.venv/bin/python OpenCV/01_fundamentos/python/4_medicion_captura_video.py \
  muestra.mp4 --frames 300 --csv lectura.csv
```

Las solicitudes de ancho, alto y FPS son orientativas: se comparan con los cuadros obtenidos. Los tiempos se toman con un reloj monotónico del host alrededor de `read()`. En una cámara muestran la entrega al bucle de la aplicación, que puede incluir buffering; no sustituyen las marcas temporales del sensor ni prueban latencia extremo a extremo. En un archivo, el lector puede decodificar más rápido o más lento que la reproducción, así que el ritmo medido es de lectura/decodificación, no la frecuencia grabada. El CSV conserva el índice, el tiempo de llegada, el intervalo y las dimensiones para análisis posterior.

En este entorno no hay una cámara física conectada. Por eso se valida el programa con un vídeo de prueba y no se presenta una gráfica de rendimiento como si fuera una medición de cámara; para una instalación real, el CSV permite generar esa figura con los datos observados.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar «protocolo» a cualquier conector | Identificar la función de la conexión, el estándar de visión, el driver/SDK y la API. |
| Interpretar que `set()` confirma el modo real | Inspeccionar las dimensiones de los cuadros y registrar el backend y sus valores informados. |
| Llamar FPS de cámara al ritmo de lectura de un vídeo | Separar frecuencia declarada, entrega al programa y marca temporal de adquisición. |
| Usar cifras históricas de velocidad como comparación actual | Revisar la versión de la especificación y medir el sistema completo. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [EMVA 1288](https://www.emva.org/standards-technology/emva-1288/) | Caracterización declarada y medición de cámara/sensor. |
| [Geometría estéreo](Vision-2D-movimiento-y-estereo#82-calibracion-estereo-y-rectificacion) | La sincronía y geometría de la captura afectan al par estéreo. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [A3 — estándares de visión](https://www.automate.org/vision/vision-standards/vision-standards) | Estándares de interfaz que mantiene A3 y sus especificaciones vigentes. |
| [A3 — Camera Link](https://www.automate.org/vision/vision-standards/vision-standards-camera-link) | Alcance del estándar Camera Link y sus componentes compatibles. |
| [A3 — USB3 Vision](https://www.automate.org/vision/vision-standards/usb3-vision-standard) | Relación entre USB 3.x, el estándar USB3 Vision y GenICam. |
| [EMVA — GenICam](https://www.emva.org/standards-technology/genicam/introduction-new/) | Propósito de GenICam y módulos de API/control independientes de la tecnología de interfaz compatible. |
| [JIIA — CoaXPress 2.1](https://jiia.org/wp/wp-content/themes/jiia/pdf/standard_dl/coaxpress/CXP-001-2021.pdf) | Relación dispositivo-host, transporte, control y señales de CoaXPress. |
| [EMVA 1288 — Release 4 Linear](https://www.emva.org/wp-content/uploads/EMVA1288Linear_4.0Release.pdf) | Alcance de la modalidad lineal y presentación comparable de mediciones de sensores/cámaras. |
| [OpenCV — overview de Video I/O](https://docs.opencv.org/4.x/d0/da7/videoio_overview.html) | Arquitectura por backends, diferencias en propiedades y uso de cámaras con SDK externo. |

<a id="2-fundamentos-de-analisis-de-imagenes"></a>
## 2. Fundamentos de análisis de imágenes

Los datos se procesan con operaciones puntuales y locales. El mismo valor puede significar algo distinto según el canal, el rango y la vecindad analizada.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["2.1 Color"] --> B["2.2 Vecindades y máscaras"]
    B --> C["2.3 Histogramas y LUT"]
    B --> D["2.4 Convolución y correlación"]
    D --> E["2.5 Frecuencia de imagen"]
    click A "#21-canales-y-espacios-de-color" "Color"
    click B "#user-content-22-vecindades-conectividad-mascaras-y-regiones-de-interes" "Vecindades"
    click C "#user-content-23-histogramas-y-tablas-de-consulta" "Histogramas"
    click D "#user-content-24-convolucion-correlacion-y-plantillas" "Kernels"
    click E "#user-content-25-frecuencia-espacial-y-transformada-de-fourier" "Fourier"
```

### 📚 Fuentes del apartado

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Image Processing](https://docs.opencv.org/4.x/d7/da8/tutorial_table_of_content_imgproc.html) | Conversiones, filtros, histograma, transformaciones, contornos y otras operaciones de `imgproc`. |
| [OpenCV — tutoriales de procesamiento](https://docs.opencv.org/4.x/d2/d96/tutorial_py_table_of_contents_imgproc.html) | Rutas didácticas para color, transformadas, histogramas y template matching. |

<a id="21-canales-y-espacios-de-color"></a>
### 2.1. Canales y espacios de color

Una imagen en **RGB** almacena tres componentes rojo, verde y azul bajo una convención concreta. OpenCV suele entregar las imágenes leídas como **BGR**, por lo que invertir R y B antes de mostrar o interpretar los canales evita colores intercambiados. Una conversión a **gris** combina los canales en un valor de intensidad; pierde la información cromática y no separa por sí sola objetos que solo difieren en color.

**HSV** organiza los valores como matiz (H), saturación (S) y valor (V). En OpenCV, para la conversión habitual de una imagen `uint8`, H toma valores de 0 a 179 y S y V de 0 a 255; otras bibliotecas pueden usar escalas diferentes. H es circular: los rojos cercanos a 0° quedan en los dos extremos numéricos, así que una máscara roja puede combinar dos intervalos. Con S baja, pequeñas variaciones entre canales pueden producir matices arbitrarios; un límite mínimo de saturación evita aceptar esos píxeles grises por su H.

**CIELAB (Lab)** usa L* para luminosidad y a*/b* como ejes cromáticos verde–rojo y azul–amarillo. Puede facilitar algunas comparaciones de color, pero el resultado depende de la conversión y de las condiciones de entrada. En OpenCV, los canales `uint8` a* y b* se codifican con un desplazamiento, por lo que sus bytes no son directamente los valores físicos con signo. **CMY/CMYK** se encuentra sobre todo en impresión; sus valores dependen de la separación de tintas y no se leen como canales RGB equivalentes.

La conversión solo reorganiza o cuantifica los datos disponibles. Sombras, reflejos, exposición, balance de blancos y respuesta de la cámara siguen afectando a los canales. Un umbral se ajusta y valida con escenas representativas, incluyendo cambios de iluminación; ningún rango de color funciona universalmente.

```python
gris = cv2.cvtColor(imagen_bgr, cv2.COLOR_BGR2GRAY)
hsv = cv2.cvtColor(imagen_bgr, cv2.COLOR_BGR2HSV)
lab = cv2.cvtColor(imagen_bgr, cv2.COLOR_BGR2LAB)
```

**Resumen.** Elige la representación por la operación que vas a hacer; comprueba el orden de canales, los rangos de la API y las condiciones de captura.

#### 🧪 Ejemplo integrado

El [programa de comparación en Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/05_color_histogramas/python/1_comparar_espacios_color.py) genera una escena sintética reproducible con una pieza roja de dos tonos próximos a los extremos de H, un parche gris con pequeñas variaciones entre canales, objetos azul y verde, una sombra y un reflejo. También crea una variante con iluminación desigual y dominante cálido. Así se compara la misma escena antes y después del cambio de iluminación sin depender de una cámara o de una descarga externa.

| Escena utilizada: iluminación constante | La misma escena: luz desigual y dominante cálido |
|---|---|
| ![Escena sintética de color con una pieza roja, un parche gris, objetos azul y verde, sombra y reflejo](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/1_Escena_Luz_Constante.png) | ![La escena sintética bajo iluminación desigual y dominante cálido](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/1_Escena_Luz_Variable.png) |

En las dos filas del resultado se comparan una caja de umbral BGR, H de HSV sin filtrar saturación, H combinado con un mínimo de S y un límite sencillo sobre a* de Lab. La escena gris, con ruido de pocos niveles, puede recibir matices espurios; la máscara H sola muestra algunos, y el límite de S los descarta en este ejemplo. Las sombras y el cambio de luz siguen modificando los demás resultados. Los umbrales se eligieron para esta ilustración y no son valores recomendados para otras escenas.

![Resultados de umbral BGR, HSV y Lab sobre la escena con dos condiciones de iluminación](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/1_Resultados_Umbrales_Color.png)

La figura de canales muestra la entrada BGR, gris, H/S/V y L*/a*/b*. H se colorea para hacer visible el ciclo; S, V y los canales Lab se muestran como intensidades para poder inspeccionarlos. El [diagrama de canales y espacios de color](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/1_Canales_Y_Espacios_Color.svg) resume las conversiones y recuerda que estas no corrigen sombras ni reflejos.

![Canales de la escena en BGR, gris, HSV y Lab](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/1_Canales_Espacios_Color.png)

Desde la raíz del repositorio, con el entorno descrito en [`OpenCV/README.md`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/README.md):

```bash
OpenCV/.venv/bin/python OpenCV/05_color_histogramas/python/1_comparar_espacios_color.py
```

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Interpretar BGR como RGB | Convertir o etiquetar canales antes de visualizar y medir. |
| Aplicar un solo intervalo para el rojo en H | Separar los intervalos a ambos lados del ciclo del matiz. |
| Aceptar H con S casi nula | Excluir o tratar aparte zonas grises en las que el matiz es inestable. |
| Esperar que HSV o Lab eliminen sombras | Evaluar la escena; luminosidad, reflejos y captura siguen afectando la señal. |
| Comparar valores de distintos espacios directamente | Convertir bajo la misma convención y respetar sus rangos. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Segmentación por intensidad o color](Vision-2D-procesamiento-y-segmentacion#41-umbralizacion-y-segmentacion-por-intensidad-o-color) | Aplica canales para construir una máscara. |
| [Detección con YOLO](Deteccion-visual-con-YOLO#1-1-deteccion-clasificacion-y-segmentacion) | Contrasta umbral clásico con segmentación/detección aprendida. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Color conversions](https://docs.opencv.org/4.x/de/d25/imgproc_color_conversions.html) | Escalas de HSV, conversión RGB–gris y codificación de Lab. |
| [OpenCV — Changing Colorspaces](https://docs.opencv.org/4.x/df/d9d/tutorial_py_colorspaces.html) | Convención BGR, rangos de HSV, conversiones y umbralización con `inRange`. |

<a id="22-vecindades-conectividad-mascaras-y-regiones-de-interes"></a>
### 2.2. Vecindades, conectividad, máscaras y regiones de interés

Este subapartado responde a dos preguntas prácticas: ¿qué píxeles cuentan como parte de la misma región y sobre qué parte de la imagen debe operar un cálculo? Las respuestas dependen de la vecindad elegida, de cómo se combinan las máscaras y de si una ROI se recorta o se conserva como máscara sobre la imagen completa.

#### Vecindad y conectividad

En una rejilla, la **4-conectividad** considera vecinos los píxeles que comparten un lado; la **8-conectividad** añade los que se tocan por una esquina. Una vez creada una máscara binaria, `connectedComponents` agrupa los píxeles no nulos según esa regla. Por eso la misma máscara puede representar uno o varios componentes: no basta con mirar el dibujo, también hay que saber cuál conectividad se usó.

![La máscara tiene dos bloques que se tocan en diagonal: con conectividad 4 son dos componentes y con conectividad 8 forman uno](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/2_Conectividad_4_y_8.png)

#### Máscaras y operaciones lógicas

Una operación **puntual** transforma cada píxel por separado, sin consultar sus vecinos; un filtro con ventana, en cambio, necesita valores de alrededor. Una máscara binaria selecciona cuáles píxeles participan en una operación puntual. En OpenCV suele ser una matriz de un canal, del mismo alto y ancho que la imagen; el valor cero excluye y un valor distinto de cero incluye. `bitwise_and`, `bitwise_or` y `bitwise_not` permiten combinar o invertir máscaras. Aplicar una máscara a una imagen, por ejemplo `cv2.bitwise_and(imagen, imagen, mask=mascara)`, conserva los píxeles seleccionados dentro del marco original y deja los demás a cero.

![Máscaras A y B, su intersección, unión y complemento](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/2_Mascaras_Logicas.png)

La operación lógica tiene una interpretación espacial concreta: AND exige que un píxel pertenezca a ambas máscaras; OR acepta que pertenezca a cualquiera; NOT invierte la selección. Si las máscaras proceden de umbralizar canales o detectar formas, primero comprueba que estén alineadas con la imagen que vas a filtrar.

#### Recorte, ROI y coordenadas

Una **región de interés (ROI)** limita el cálculo a una zona. Puede expresarse como una máscara sobre el marco completo o como un recorte. La máscara mantiene las coordenadas originales; el recorte reduce el tamaño de la matriz y crea un origen local nuevo. En NumPy se accede como `imagen[y0:y1, x0:x1]`, es decir, primero fila (`y`) y después columna (`x`). En puntos y rectángulos de OpenCV, normalmente se escribe `(x, y)`, donde `x` es columna y `y` es fila.

Si una ROI comienza en `(x0, y0)` y un punto dentro del recorte es `(u, v)`, su posición en la imagen original es `(x0 + u, y0 + v)`. Si se redimensiona la ROI, también se deben transformar las coordenadas con la misma escala y convención geométrica; las posiciones anteriores no se reutilizan sin ajuste.

![La ROI mantiene el marco si se aplica como máscara; al recortar, el punto local (52, 48) corresponde al punto global (182, 120)](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/2_ROI_Coordenadas.png)

#### Qué ocurre en el borde

Una operación que consulta vecinos puede llegar al borde y encontrar posiciones fuera de la imagen. Hay que decidir cómo completar esos valores: con una constante, replicando el píxel del borde o reflejando muestras. La figura muestra la ventana 3 × 3 sobre el mismo píxel del borde superior con `BORDER_CONSTANT`, `BORDER_REPLICATE` y `BORDER_REFLECT_101`. El modo cambia los valores de entrada que recibe la operación; no existe una política intercambiable para todos los usos. Este detalle afecta sobre todo a los filtros locales del [subapartado 2.4](#user-content-24-convolucion-correlacion-y-plantillas).

![La vecindad 3 por 3 del píxel superior central cambia con la política de borde](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/2_Tratamiento_del_Borde.png)

**Resumen.** La conectividad determina cómo se cuentan regiones; las máscaras seleccionan píxeles; una ROI puede conservar el marco o crear coordenadas locales; y el tratamiento del borde completa las muestras que faltan.

#### 🧪 Ejemplo integrado

El [programa de conectividad, máscaras y ROI en Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/05_color_histogramas/python/2_vecindades_mascaras_roi.py) construye todos sus datos de entrada de forma sintética y reproducible. Genera componentes diagonales para comparar conectividad 4/8, combina dos máscaras con AND/OR/NOT, marca una ROI con sus ejes y muestra cómo pasar coordenadas locales a globales. También compara tres formas de completar una vecindad que cruza el borde.

Desde la raíz del repositorio, con el entorno descrito en [`OpenCV/README.md`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/README.md):

```bash
OpenCV/.venv/bin/python OpenCV/05_color_histogramas/python/2_vecindades_mascaras_roi.py
```

Las figuras se guardan en `OpenCV/assets/05_color_histogramas/`. El programa comprueba que el patrón diagonal genera dos componentes con conectividad 4 y uno con conectividad 8, y que el punto indicado en la ROI corresponde al mismo píxel de la imagen de origen.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Dar por hecho que diagonales conectan | Elegir conectividad y comprobar componentes límite. |
| Confundir coordenadas de matriz y de punto | Recordar [fila,columna] para indexar y (x,y) para geometría. |
| Interpretar una ROI recortada como si mantuviera el marco global | Sumar el origen del recorte a las coordenadas locales antes de volver a la imagen. |
| Reutilizar ROI tras transformar la imagen | Aplicar la misma transformación o recalcular la región. |
| Aplicar una máscara de otro tamaño o posición | Alinear máscara e imagen y verificar sus dimensiones antes de combinarlas. |
| Suponer que los bordes se completan igual en todas las operaciones | Revisar el modo de borde del filtro y comprobar su efecto en píxeles limítrofes. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Canales y espacios de color](#21-canales-y-espacios-de-color) | Los umbrales sobre canales pueden producir máscaras que después se combinan o restringen con una ROI. |
| [Componentes y contornos](Vision-2D-procesamiento-y-segmentacion#43-componentes-contornos-y-transformada-de-hough) | Usa conectividad y máscaras para extraer regiones. |
| [Histogramas y LUT](#user-content-23-histogramas-y-tablas-de-consulta) | Una máscara selecciona los píxeles que contribuyen al histograma. |
| [Convolución, correlación y plantillas](#user-content-24-convolucion-correlacion-y-plantillas) | Profundiza en operaciones locales y sus políticas de borde. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Structural Analysis and Shape Descriptors](https://docs.opencv.org/4.x/d3/dc0/group__imgproc__shape.html) | `connectedComponents` y elección entre conectividad 4 y 8. |
| [OpenCV — Operations on arrays](https://docs.opencv.org/4.x/d2/de8/group__core__array.html) | Operaciones bitwise, argumento de máscara y modos de borde `BORDER_CONSTANT`, `BORDER_REPLICATE` y `BORDER_REFLECT_101`. |
| [OpenCV — Basic Operations on Images](https://docs.opencv.org/4.x/d3/df2/tutorial_py_basic_ops.html) | Acceso a ROI en imágenes y `copyMakeBorder` para completar bordes. |
| [OpenCV — Adding borders to your images](https://docs.opencv.org/4.x/dc/da3/tutorial_copyMakeBorder.html) | Construcción de bordes constantes y replicados para operaciones locales. |
| [OpenCV — Filter operations](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html) | Tratamiento de bordes disponible para filtros espaciales. |

<a id="23-histogramas-y-tablas-de-consulta"></a>
### 2.3. Histogramas y tablas de consulta

Este subapartado enseña a resumir la distribución de los valores de una imagen y a transformar cada píxel con una regla basada en su valor. Responde a dos preguntas distintas: ¿qué intensidades predominan en una imagen o región?, y ¿qué salida asigna una transformación a cada intensidad de entrada?

#### Qué representa un histograma

Para una imagen gris de 8 bits, un histograma puede contar cuántos píxeles hay en cada nivel entre 0 y 255. Si se agrupan varios niveles en **bins**, cada barra cuenta los píxeles que caen dentro de ese intervalo. Por eso hay que conocer el rango y el número de bins antes de comparar histogramas: cambiar cualquiera de los dos cambia la representación.

El histograma global reúne toda la imagen; una máscara permite contar solo un conjunto de píxeles, como una ROI. Los conteos absolutos dependen del tamaño de la región. Al dividir cada bin por el total de píxeles seleccionados se obtiene una distribución normalizada cuya suma es 1, útil para comparar regiones de distinto tamaño. En color se puede calcular un histograma para cada canal; esos histogramas separados no conservan por sí solos las relaciones entre canales.

![Escena sintética de intensidad gris con la ROI marcada en rojo](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/3_Escena_Gris_ROI.png)

![Comparación de las distribuciones normalizadas global y dentro de la ROI](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/3_Histogramas_Global_y_ROI.png)

Un histograma resume cuántos valores aparecen, no dónde aparecen. Las franjas y el mosaico de la figura tienen exactamente los mismos niveles y cantidades, pero una organización espacial distinta; sus histogramas coinciden.

![Dos imágenes con histogramas idénticos y distinta disposición espacial de las intensidades](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/3_Mismo_Histograma_Distinta_Estructura.png)

Un histograma puede ayudar a observar ocupación del rango y acumulación en los extremos, pero no diagnostica por sí solo la exposición. Una escena nocturna puede tener muchos píxeles oscuros y estar bien capturada; un histograma más ancho tampoco garantiza una medida mejor. Conviene mirar el contexto de la escena, las zonas saturadas y la región relevante para la tarea.

#### LUT: asignar una salida a cada valor

Una **tabla de consulta** (*look-up table*, LUT) almacena el valor de salida para cada posible entrada. Para una imagen de 8 bits, una tabla de 256 elementos puede representar una inversión, una curva de brillo o un cambio de contraste. OpenCV aplica la tabla con `cv2.LUT`; al ser una transformación puntual, cada píxel se modifica según su intensidad, sin consultar su ubicación ni sus vecinos.

El ejemplo usa una LUT lineal por tramos que estira el intervalo de entrada `[45, 200]` hasta `[0, 255]`. Los valores por debajo y por encima se recortan en los extremos: aumenta el contraste en ese tramo, pero también se pueden perder diferencias entre píxeles oscuros o claros. La gráfica de salida incluye la curva, las imágenes antes y después y sus histogramas.

![Aplicación de una LUT de contraste y cambio resultante en la imagen y el histograma](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/3_LUT_Contraste.png)

La igualación de histograma obtiene un remapeo a partir de la distribución acumulada para expandir el uso del rango. Puede mejorar la visibilidad de ciertos detalles, pero no es una corrección universal: también puede realzar ruido o alterar valores que se usan para medir. El realce y sus variantes se desarrollan en [Contraste y realce](Vision-2D-procesamiento-y-segmentacion#33-contraste-y-realce-de-intensidad).

**Resumen.** El histograma describe frecuencias, no la disposición espacial; una ROI cambia qué píxeles se cuentan; y una LUT transforma valores sin consultar vecindades, con posibles recortes en los extremos.

#### 🧪 Ejemplo integrado

El [programa de histogramas, ROI y LUT en Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/05_color_histogramas/python/3_histogramas_roi_lut.py) crea escenas sintéticas reproducibles. Calcula y normaliza histogramas global y de ROI, construye dos imágenes con histogramas exactamente iguales pero distinta estructura espacial y aplica una LUT lineal por tramos.

Desde la raíz del repositorio, con el entorno descrito en [`OpenCV/README.md`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/README.md):

```bash
OpenCV/.venv/bin/python OpenCV/05_color_histogramas/python/3_histogramas_roi_lut.py
```

El programa comprueba que las dos imágenes comparadas tienen conteos idénticos para todos los niveles aunque sus matrices sean distintas, que ambos histogramas normalizados suman 1 y que la LUT implementada se aplica según su tabla.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Concluir que dos imágenes son iguales por tener el mismo histograma | Revisar organización espacial y contexto de píxeles. |
| Comparar conteos sin considerar tamaños de ROI diferentes | Normalizar por la cantidad de píxeles cuando se comparan distribuciones. |
| Confundir número de bins con cantidad de niveles representables | Indicar el rango y la anchura de bin de cada histograma. |
| Usar igualación como solución universal | Comparar contraste, ruido y objetivo de medición. |
| Estirar el contraste sin revisar los extremos | Comprobar cuántos valores se recortan y conservar la imagen original. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Contraste y realce](Vision-2D-procesamiento-y-segmentacion#33-contraste-y-realce-de-intensidad) | Aplica histogramas y LUT para modificar visualización/intensidad. |
| [Umbralización](Vision-2D-procesamiento-y-segmentacion#41-umbralizacion-y-segmentacion-por-intensidad-o-color) | Ayuda a razonar sobre umbrales globales. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Histogramas: cálculo, bins, canales y máscara](https://docs.opencv.org/4.x/d1/db7/tutorial_py_histogram_begins.html) | `calcHist`, rango, bins, canales y cálculo restringido por máscara. |
| [OpenCV — Operations on arrays](https://docs.opencv.org/4.x/d2/de8/group__core__array.html) | Funcionamiento de `LUT` como transformación por tabla. |
| [OpenCV — Histogram Equalization](https://docs.opencv.org/4.x/d4/d1b/tutorial_histogram_equalization.html) | Uso de la distribución acumulada para remapear intensidades y límites de la igualación. |

<a id="24-convolucion-correlacion-y-plantillas"></a>
### 2.4. Convolución, correlación y plantillas

Este subapartado conecta dos operaciones que recorren ventanas locales. Un **filtro** combina los píxeles de la ventana con un kernel y produce una respuesta en cada posición. La **búsqueda de plantillas** compara un recorte conocido con las ventanas de otra imagen y produce un mapa de puntuaciones. El primero transforma la imagen; el segundo busca una aparición.

#### Kernel, respuesta y suma de coeficientes

Para cada posición del ancla, un filtro lineal calcula una suma ponderada de las muestras que caen bajo el kernel. El ancla indica qué posición del kernel queda alineada con el píxel de salida; en OpenCV se usa el centro por defecto. En los kernels impares del ejemplo, esto equivale a centrar la ventana en el píxel actual.

La suma de los coeficientes orienta la interpretación, siempre considerando también el ancla, el tipo de salida y el borde:

| Kernel | Respuesta esperada en una zona constante |
|---|---|
| Suma 1, como un promedio normalizado | Conserva aproximadamente el nivel constante lejos del borde. |
| Suma 0, como un Laplaciano | Da respuesta cero en una zona constante ideal y resalta variaciones locales. |

Un kernel de suma cero puede producir valores positivos y negativos. Por eso el ejemplo calcula en coma flotante; guardar directamente en `uint8` puede recortar valores negativos y ocultar la polaridad de la respuesta. El signo también depende de la orientación y convención del kernel.

#### Correlación y convolución

En la **correlación**, la ventana y el kernel se multiplican siguiendo la orientación dada. En la **convolución**, el kernel se invierte horizontal y verticalmente antes de calcular la suma. En notación de matrices, la respuesta de correlación en una posición es `sum(ventana * K)`; la de convolución es `sum(ventana * flip(K))`.

Si el kernel es simétrico respecto a ambos ejes, la inversión no lo altera y ambas respuestas coinciden. Si es asimétrico, pueden cambiar la magnitud, la orientación o el signo. La figura usa un kernel direccional de suma cero y una ventana pequeña; se obtiene `-4` con correlación y `+4` con convolución.

La API `filter2D` se presenta como un filtro que “convoluciona”, pero su operación aplica el kernel sin invertirlo: matemáticamente calcula correlación. Para obtener la convolución se pasa el kernel invertido. La demostración se limita a kernels impares centrados, para mantener el ancla igual al invertirlos; con anclas no centradas también hay que reflejar la posición del ancla. [La documentación de OpenCV especifica esta convención](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html).

![Una misma ventana y un kernel asimétrico dan respuestas opuestas; invertir el kernel no cambia un kernel simétrico](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/4_Kernel_Correlacion_Convolucion.png)

#### Qué revelan kernels sencillos

Un kernel de promedio con suma 1 suaviza variaciones pequeñas, pero también difumina contornos. El Laplaciano del ejemplo suma cero y responde a cambios en distintas direcciones. El kernel direccional compara lados opuestos de su ventana y por eso sus signos cambian al invertir la orientación del borde. Estas respuestas no identifican por sí solas objetos: muestran propiedades locales de intensidad.

![Escena sintética y respuestas de suavizado, Laplaciano y kernel direccional](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/4_Respuestas_De_Kernels.png)

Un kernel gaussiano 2D puede separarse en el producto de un vector vertical y uno horizontal. Aplicarlo en dos pasadas produce la misma respuesta que el kernel 2D, salvo el redondeo numérico. El programa comprueba esa equivalencia con el mismo borde y datos `float32`; no presenta una medición de tiempo como garantía de rendimiento, pues depende de la implementación y del equipo.

#### El borde forma parte del cálculo

En los píxeles próximos al marco, parte de la ventana cae fuera de la imagen. OpenCV necesita una regla de extrapolación: por ejemplo, completar con ceros (`BORDER_CONSTANT`), repetir el borde (`BORDER_REPLICATE`) o reflejar sin duplicar la muestra del extremo (`BORDER_REFLECT_101`). Estas reglas fabrican vecindades distintas y, por tanto, pueden cambiar la respuesta. La imagen compara la ventana 3 × 3 y el promedio de la esquina superior izquierda para los tres modos.

![Ventanas extrapoladas en una esquina y respuesta de un kernel de promedio para tres políticas de borde](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/4_Tratamiento_De_Borde.png)

El borde no es un detalle cosmético: puede añadir una discontinuidad, repetir estructuras o cambiar promedios cerca del marco. Al comparar dos implementaciones hay que mantener iguales el tipo numérico, el tamaño y ancla del kernel y la política de borde.

#### Buscar una plantilla con correlación normalizada

`matchTemplate` coloca la plantilla sobre todas las ventanas compatibles de la imagen y devuelve un mapa de respuesta. En los métodos de correlación, un máximo alto es una coincidencia más fuerte; en los métodos de diferencia (`TM_SQDIFF` y `TM_SQDIFF_NORMED`), interesa un mínimo. Hay que interpretar la respuesta según el método elegido.

El ejemplo usa `TM_CCOEFF_NORMED`: resta la media de cada parche antes de normalizar la correlación. En la escena controlada conserva la ubicación frente a un cambio afín global de brillo sin recorte. No convierte el método en invariante universal a iluminación: sombras locales, saturación, cambios de contraste no uniformes, ruido u oclusiones pueden alterar la puntuación. Tampoco busca automáticamente a otras escalas o rotaciones. En la variante girada y escalada, el máximo cae y se desplaza a un distractor; el marco rojo señala el objetivo transformado y el verde el máximo encontrado.

![Mapas TM_CCOEFF_NORMED para la plantilla original, un cambio global de brillo y una plantilla girada y escalada](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/4_Mapas_De_Correlacion_De_Plantilla.png)

La correlación de plantilla supone que la apariencia local se mantiene suficientemente parecida. Si se esperan transformaciones geométricas más amplias, el [matching de descriptores locales](Vision-2D-geometria-y-caracteristicas#63-matching-y-criterios-de-correspondencia) ofrece otra representación y otros compromisos; tampoco es una solución sin límites.

**Resumen.** El kernel determina qué combinación local se calcula; suma, simetría y tipo numérico ayudan a interpretar su respuesta; la política de borde cambia las muestras disponibles. El matching produce un mapa de similitud y puede localizar cambios de brillo global moderados con `TM_CCOEFF_NORMED`, pero un giro o escala pueden romper la coincidencia.

#### 🧪 Ejemplo integrado

El [programa Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/05_color_histogramas/python/4_convolucion_y_plantillas.py) genera cuatro figuras a partir de escenas y matrices sintéticas. Comprueba la respuesta con kernel simétrico/asimétrico, tres modos de borde, equivalencia entre un gaussiano 2D y su forma separable, y localización de una plantilla con cambio de brillo, giro y escala. El [ejemplo C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/05_color_histogramas/cpp/4_convolucion_y_plantillas.cpp) comprueba por separado la convolución/correlación manual frente a `filter2D`, la equivalencia del gaussiano separable y los resultados de `matchTemplate`.

Desde la raíz del repositorio, con el entorno del proyecto:

```bash
OpenCV/.venv/bin/python OpenCV/05_color_histogramas/python/4_convolucion_y_plantillas.py
```

Para compilar y ejecutar C++ en una carpeta temporal:

```bash
cmake -S OpenCV/05_color_histogramas/cpp -B /tmp/cv-2-4
cmake --build /tmp/cv-2-4
/tmp/cv-2-4/convolucion_y_plantillas
```

Las figuras se guardan en `OpenCV/assets/05_color_histogramas/`. Ambos programas usan únicamente escenas creadas por el propio código; no necesitan imágenes externas ni abren ventanas gráficas.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Creer que `filter2D` invierte el kernel por llamarse convolución | Verificar la convención; invierte el kernel explícitamente si se necesita la convolución matemática. |
| Usar un kernel de suma cero y guardar la salida directamente como `uint8` | Mantener una salida con signo o visualizarla con una transformación que preserve cero y ambas polaridades. |
| Comparar filtros con bordes o anclas distintos | Igualar y documentar `borderType`, tamaño y ancla antes de comparar resultados. |
| Suponer que `TM_CCOEFF_NORMED` es invariante a cualquier iluminación | Distinguir el cambio global controlado de sombras, recorte, contraste local, oclusión y ruido. |
| Interpretar el mapa de plantilla sin saber si se busca máximo o mínimo | Revisar el método de `matchTemplate`; los métodos SQDIFF se minimizan. |
| Esperar que una plantilla única compense giro o escala | Probar las transformaciones esperadas o considerar características locales. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Vecindades, conectividad, máscaras y ROI](#user-content-22-vecindades-conectividad-mascaras-y-regiones-de-interes) | Define el entorno local y las reglas de borde que necesitan los filtros. |
| [Ruido y filtrado espacial](Vision-2D-procesamiento-y-segmentacion#31-ruido-y-filtrado-espacial) | Aplica kernels para reducir ruido y estudia el compromiso con el detalle. |
| [Matching de características](Vision-2D-geometria-y-caracteristicas#63-matching-y-criterios-de-correspondencia) | Contrasta búsqueda rígida de una plantilla con correspondencias basadas en descriptores. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Image Filtering](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html) | Definición de `filter2D`, ancla, profundidad de salida, extrapolación y aclaración de que aplica correlación sin invertir el kernel. |
| [OpenCV — Object Detection / Template Matching](https://docs.opencv.org/4.x/df/dfb/group__imgproc__object.html) | Métodos de `matchTemplate`, fórmula de `TM_CCOEFF_NORMED` y puntuación que debe minimizarse en `TM_SQDIFF`. |
| [OpenCV — Smoothing Images](https://docs.opencv.org/4.x/d4/d13/tutorial_py_filtering.html) | Ejemplo de filtros espaciales y kernel aplicado sobre vecindades. |

<a id="25-frecuencia-espacial-y-transformada-de-fourier"></a>
### 2.5. Frecuencia espacial y transformada de Fourier

La **frecuencia espacial** describe cómo cambia la intensidad según la posición. Una superficie que varía lentamente aporta sobre todo bajas frecuencias; franjas estrechas que alternan claro y oscuro aportan frecuencias más altas. Los contornos también contienen cambios rápidos, así que las altas frecuencias no equivalen automáticamente a ruido.

La **transformada discreta de Fourier (DFT)** expresa una imagen muestreada como suma de patrones sinusoidales de distintas frecuencias y orientaciones. La **FFT** (*Fast Fourier Transform*) es una familia de algoritmos para calcular esa transformada con eficiencia; no es una transformada diferente. En OpenCV se aplica normalmente a una matriz de punto flotante mediante `dft`, que representa cada coeficiente complejo con sus partes real e imaginaria. La transformada inversa recupera la señal si se conservan ambos componentes y se aplican los factores de escala correctos.

#### Leer el espectro

Cada punto del espectro corresponde a una frecuencia horizontal y vertical. El centro representa la componente constante o **DC**; al alejarse del centro aumenta la frecuencia. Dos picos simétricos suelen representar las dos componentes conjugadas de una sinusoide real. El vector desde el centro hasta el pico señala la dirección de variación, que es perpendicular a las franjas; su longitud indica la frecuencia. Por ello, franjas más juntas producen picos más alejados del centro.

Los coeficientes son complejos. Su **magnitud** indica cuánto contribuye una frecuencia y su **fase** conserva el desplazamiento de sus ciclos; ambas participan en la reconstrucción. Para mostrar magnitudes se suele usar `log(1 + |F|)`, porque el componente DC puede ser mucho mayor que el resto. La fase puede visualizarse mediante el ángulo complejo. `fftshift` mueve las frecuencias bajas al centro para facilitar la lectura; es solo una reorganización para visualizar o diseñar una máscara y hay que deshacerla antes de la inversa.

![Patrones de baja y alta frecuencia con sus pares de picos en espectros centrados](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/5_Patrones_y_espectros.png)

*Las imágenes superiores cambian en orientación y frecuencia. Los círculos marcan los pares de picos esperados en bins de la DFT centrada; desplazarse más desde el centro corresponde a más ciclos por imagen.*

![Imagen sintética, magnitud logarítmica, fase y reconstrucción por transformada inversa](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/5_Magnitud_y_fase.png)

*La reconstrucción conserva magnitud y fase: en este ejemplo el error absoluto máximo tras DFT/IDFT es menor que `3.1 × 10⁻⁵` niveles de intensidad.*

#### Filtrar en frecuencia

Una máscara multiplica los coeficientes de cada frecuencia. Un **paso bajo** conserva las bajas frecuencias y atenúa las altas; puede suavizar ruido fino, pero también redondea bordes. Un **paso alto** atenúa la iluminación lentamente variable y destaca transiciones, pero amplifica ruido y textura. Un **rechazo de banda** elimina una franja de frecuencias, y un **notch** suprime vecindades de picos concretos. Para una imagen real, la máscara debe tratar de forma simétrica los pares conjugados.

El ejemplo añade a una escena sintética una interferencia sinusoidal. En el espectro aparece un par de picos localizados; un notch gaussiano simétrico atenúa ese patrón. En esta escena el RMSE respecto a la entrada limpia baja de `19.05` a `1.25` niveles; un suavizado gaussiano espacial deja más interferencia y detalle borroso (RMSE `16.57`). Son mediciones de este ejemplo controlado, no una garantía de que un notch sea mejor para cualquier ruido.

![Escena limpia, ruido periódico, espectro, máscara notch y comparaciones de resultados](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/5_Ruido_periodico_y_notch.png)

*El residuo muestra la diferencia absoluta frente a la escena limpia. Si el ruido comparte frecuencias con detalles reales, eliminarlos también puede borrar estructura útil.*

#### Bordes, periodicidad y artefactos

La DFT trata la matriz como un periodo que se repite en ambas direcciones. Si los bordes opuestos no coinciden, esa repetición introduce una discontinuidad y distribuye energía entre bins (fuga espectral). El filtrado circular también puede mezclar información de lados opuestos; para aproximar una convolución lineal se suele rellenar con ceros hasta el tamaño adecuado y tratar por separado el borde de la imagen.

Una máscara rectangular ideal corta frecuencias de forma brusca. Su respuesta espacial tiene oscilaciones que pueden aparecer como halos o **ringing** cerca de un borde. Una transición gaussiana atenúa esas oscilaciones, a cambio de una selección de frecuencias menos abrupta. El ejemplo mide una sobreoscilación de unos `12.30` niveles con el paso bajo ideal y prácticamente cero con el gaussiano para este borde sintético.

![Comparación de un filtro paso bajo ideal y gaussiano sobre una arista](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/05_color_histogramas/5_Bordes_y_ringing.png)

#### Resumen

- La distancia al centro del espectro representa frecuencia; la dirección representa orientación de variación.
- Magnitud y fase son necesarias para describir completamente la transformada y reconstruir la imagen.
- Las máscaras permiten filtrar patrones globales, pero las suposiciones de periodicidad y los bordes importan.
- Hay que revisar la imagen filtrada: supresión de ruido, pérdida de detalle y ringing dependen de la máscara.

#### 🧪 Ejemplo integrado

El [programa Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/05_color_histogramas/python/5_transformada_fourier.py) genera gratings con frecuencias conocidas, verifica la localización simétrica de sus picos, reconstruye una escena por DFT/IDFT, elimina una interferencia periódica con un notch y compara máscaras de paso bajo. Produce las cuatro figuras anteriores. El [ejemplo C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/05_color_histogramas/cpp/5_transformada_fourier.cpp) ejecuta comprobaciones equivalentes e informa sus métricas.

Desde la raíz del repositorio principal:

```bash
OpenCV/.venv/bin/python OpenCV/05_color_histogramas/python/5_transformada_fourier.py --output-dir OpenCV/assets/05_color_histogramas
cmake -S OpenCV/05_color_histogramas/cpp -B /tmp/cv-2-5
cmake --build /tmp/cv-2-5
/tmp/cv-2-5/transformada_fourier
```

El código y los detalles para reproducir los resultados están en el [README de ejemplos de OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/05_color_histogramas/README.md). El C++ usa las bibliotecas de desarrollo de OpenCV instaladas en el sistema; no forma parte del entorno virtual Python.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Leer la dirección del pico como orientación de las franjas | El pico apunta hacia la dirección en que varía la señal, perpendicular a las franjas. |
| Mostrar magnitud lineal sin escala logarítmica | Comprimir el rango solo para visualizar; conservar los coeficientes originales al filtrar o reconstruir. |
| Descartar la fase al invertir la DFT | Mantener las dos componentes complejas y aplicar la inversa con escala. |
| Filtrar con una máscara no simétrica | Mantener simetría conjugada si se espera una salida real. |
| Interpretar el espectro como semántica del objeto | La frecuencia describe variación, no la identidad de lo que aparece. |
| Aplicar una máscara ideal sin revisar artefactos | Examinar ringing, bordes y pérdida de estructura; considerar una transición gradual. |
| Olvidar que la DFT supone repetición periódica | Revisar discontinuidades de borde y usar padding cuando se requiere aproximar convolución lineal. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Convolución, correlación y plantillas](#user-content-24-convolucion-correlacion-y-plantillas) | Relaciona el filtrado espacial con el teorema de convolución y el dominio frecuencial. |
| [Filtrado frecuencial](Vision-2D-procesamiento-y-segmentacion#32-filtrado-en-el-dominio-frecuencial) | Aplica máscaras espectrales a degradaciones concretas. |
| [Derivadas, gradientes y detección de bordes](Vision-2D-procesamiento-y-segmentacion#34-derivadas-gradientes-y-deteccion-de-bordes) | Responde a variaciones locales y compara el énfasis espacial con las altas frecuencias. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Fourier Transform](https://docs.opencv.org/4.x/de/dbc/tutorial_py_fourier_transform.html) | DFT 2D, magnitud logarítmica, centrado de frecuencias y artefactos de máscaras ideales. |
| [OpenCV — operaciones de arrays: `dft` e `idft`](https://docs.opencv.org/4.x/d2/de8/group__core__array.html) | Tipos de entrada, salida compleja, inversa y opciones de escala en las funciones de OpenCV. |

---

## 🧭 Navegación

- ⬅️ [Inicio del tema](Vision-2D-y-reconstruccion-geometrica)
- ➡️ [Procesamiento y segmentación](Vision-2D-procesamiento-y-segmentacion)
- 🏠 [Home](Home)
