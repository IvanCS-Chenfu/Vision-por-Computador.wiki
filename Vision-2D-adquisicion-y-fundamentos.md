# 📷 Visión 2D — Adquisición y fundamentos

⬅️ [Inicio del tema](Vision-2D-y-reconstruccion-geometrica) · ➡️ [Procesamiento y segmentación](Vision-2D-procesamiento-y-segmentacion)

Esta hoja explica qué produce una cámara y qué operaciones básicas podemos aplicar a sus datos. Incluye la adquisición de vídeo y una introducción a interfaces industriales; los valores y protocolos concretos dependen del equipo, por lo que las especificaciones deben consultarse en la documentación vigente.

## 📑 Índice de esta hoja

- [1. Adquisición, digitalización y representación](#1-adquisicion-digitalizacion-y-representacion)

  - [1.1. Cadena de adquisición y calidad de imagen](#11-cadena-de-adquisicion-y-calidad-de-imagen)

  - [1.2. Iluminación, óptica y sensores](#12-iluminacion-optica-y-sensores)

  - [1.3. Digitalización, píxeles y datos de imagen](#13-digitalizacion-pixeles-y-datos-de-imagen)

  - [1.4. Captura de vídeo, transporte e interfaces de cámara](#14-captura-de-video-transporte-e-interfaces-de-camara)

- [2. Fundamentos de análisis de imágenes](#2-fundamentos-de-analisis-de-imagenes)

  - [2.1. Canales y espacios de color](#21-canales-y-espacios-de-color)

  - [2.2. Vecindades, conectividad, máscaras y regiones de interés](#22-vecindades-conectividad-mascaras-y-regiones-de-interes)

  - [2.3. Histogramas y tablas de consulta](#23-histogramas-y-tablas-de-consulta)

  - [2.4. Convolución, correlación y plantillas](#24-convolucion-correlacion-y-plantillas)

  - [2.5. Frecuencia espacial y transformada de Fourier](#25-frecuencia-espacial-y-transformada-de-fourier)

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
    click D "#14-captura-de-video-transporte-e-interfaces-de-camara" "Transporte"
```

### 📚 Fuentes del apartado

| Fuente | Concepto respaldado |
|---|---|
| [EMVA 1288](https://www.emva.org/standards-technology/emva-1288/) | Método estandarizado para medir y presentar características de cámaras y sensores de visión. |
| [EMVA — GenICam](https://www.emva.org/standards-technology/genicam/introduction-new/) | Interfaz de programación común y módulos de GenICam, independiente de la tecnología de interfaz compatible. |
| [A3 — estándares de visión](https://www.automate.org/vision/vision-standards) | Organizaciones, alcance y especificaciones publicadas de estándares de interfaces de visión. |

<a id="11-cadena-de-adquisicion-y-calidad-de-imagen"></a>
### 1.1. Cadena de adquisición y calidad de imagen

Una imagen es el resultado de una cadena: la escena refleja o emite luz, la óptica la dirige al sensor, la electrónica produce señales y el sistema las convierte en datos. Cada etapa limita qué se puede inferir después. Un borde poco definido puede deberse a movimiento o desenfoque; una región ausente puede deberse a reflejos o exposición, no a que el objeto no exista.

Para diagnosticar una entrada conviene separar **condiciones de escena** (iluminación, textura, movimiento), **captura** (enfoque, exposición, óptica, sensor) y **representación** (resolución, rango, compresión, formato). La misma escena puede producir imágenes diferentes si cambia cualquiera de esas condiciones. Más resolución no garantiza más detalle útil si el enfoque, el sensor o la señal limitan la información.

El flujo de visión suele alternar percepción y decisión: adquirir, preprocesar, seleccionar regiones/rasgos, estimar y validar. No todas las aplicaciones necesitan todas las etapas ni existe un pipeline universal.

**Resumen.** La imagen es una medición condicionada por la captura; antes de culpar al algoritmo, hay que revisar de dónde vienen sus datos.

#### 🧪 Ejemplo integrado

Si una cámara debe contar piezas oscuras sobre una cinta, primero se evalúa si la iluminación separa piezas y fondo, si el tiempo de exposición congela el movimiento y si la imagen conserva suficiente contraste. Después se elige un método de segmentación.

> **Figura — TODO:** mostrar la misma pieza con luz frontal, lateral y reflejo especular; servirá para identificar qué errores provienen de la captura antes del procesamiento.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Atribuir toda falla al algoritmo | Inspeccionar imagen original, iluminación, enfoque, exposición y codificación. |
| Confundir resolución con calidad | Revisar contraste, nitidez, ruido, saturación y escala del detalle. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Iluminación, óptica y sensores](#12-iluminacion-optica-y-sensores) | Desglosa las condiciones físicas de la cadena. |
| [Adquisición de vídeo y estándares](#14-captura-de-video-transporte-e-interfaces-de-camara) | Lleva la captura desde el sensor al programa. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [EMVA 1288](https://www.emva.org/standards-technology/emva-1288/) | Caracterización y presentación de especificaciones de sensores y cámaras. |
| [A3 — guía de estándares](https://www.automate.org/vision/vision-standards) | Estándares que cubren componentes e integración de sistemas de visión. |

<a id="12-iluminacion-optica-y-sensores"></a>
### 1.2. Iluminación, óptica y sensores

La luz determina qué señal llega al sensor. En inspección visual se escoge la geometría de iluminación según la propiedad buscada: luz frontal para apariencia general, lateral para relieve, campo oscuro para dispersión en defectos, contraluz para siluetas y luz difusa o coaxial para reducir reflejos en ciertos objetos. Son principios de diseño, no garantías: el material, la forma y el objetivo de medición importan.

La exposición depende de la irradiancia que llega al sensor y del tiempo de integración; apertura, tiempo de obturación y ganancia afectan brillo, profundidad de campo, desenfoque de movimiento y ruido. En vídeo, una exposición larga puede mezclar posiciones de un objeto móvil dentro de un cuadro. Un rolling shutter lee líneas en instantes distintos y puede deformar objetos en movimiento; un global shutter expone simultáneamente el área útil del sensor.

CCD y CMOS describen familias de sensores con arquitecturas diferentes. No conviene reducir su calidad a una regla «uno mejor que otro»: las especificaciones del modelo concreto y una medición comparable son más útiles. En sensores de color con mosaico, cada fotosito mide una respuesta espectral filtrada y el procesado reconstruye canales; por ello los valores RGB no son medidas perfectas de la reflectancia del objeto.

**Resumen.** La iluminación y exposición forman la señal; un algoritmo no puede recuperar con certeza detalle que no se capturó.

#### 🧪 Ejemplo integrado

Una grieta superficial brillante podría desaparecer con iluminación frontal por reflejo. Una fuente oblicua o de campo oscuro puede hacerla visible; la elección se comprueba con varias orientaciones y una exposición que evite saturar.

> **Tabla/figura — TODO:** comparar campo claro, campo oscuro, contraluz, coaxial y difuso en defectos y superficies reflectantes; ayudará a escoger la iluminación según el objetivo.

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

<a id="13-digitalizacion-pixeles-y-datos-de-imagen"></a>
### 1.3. Digitalización, píxeles y datos de imagen

Un sensor produce una señal que se muestrea en posiciones espaciales y, en vídeo, en instantes. La **resolución espacial** cuenta muestras; la **cuantificación** asigna códigos discretos a amplitudes. Con (b) bits por canal existen (2^b) códigos posibles, pero el rango codificado no indica por sí solo cuánta información fiable contiene la imagen.

En una matriz, el primer índice suele ser fila y el segundo columna; muchos puntos geométricos se escriben como (x) (columna), (y) (fila). Una imagen puede contener un canal, varios canales o una representación especial; su tipo de dato limita rango y precisión. Además, el formato de archivo puede comprimir o transformar los datos. Es necesario comprobar lectura, dimensiones, tipo, rango y número de canales antes de operar.

```python
imagen = cv2.imread("escena.png")
if imagen is None:
    raise FileNotFoundError("No se pudo leer escena.png")
alto, ancho = imagen.shape[:2]
```

El remuestreo al cambiar tamaño modifica la correspondencia píxel–escena. Si una imagen se reescala, puntos, cajas e intrínsecos deben transformarse de forma compatible cuando se requiera geometría.

**Resumen.** Una imagen no es solo ancho y alto: también importan tipo, canales, rango, muestreo y formato.

#### 🧪 Ejemplo integrado

Al convertir una imagen de 16 bits a 8 bits, se reduce el número de valores representables. La escala usada para la conversión debe corresponder al rango útil; una conversión directa sin analizar valores puede saturar o comprimir el contraste.

> **Código — TODO:** inspeccionar dimensiones, tipo y rango en Python/C++; comparar reescalado y conversión de profundidad, para que se vean sus efectos en coordenadas y niveles.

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

<a id="14-captura-de-video-transporte-e-interfaces-de-camara"></a>
### 1.4. Captura de vídeo, transporte e interfaces de cámara

Una cámara industrial no se define solo por su conector. Conviene distinguir **interfaz física/bus**, **estándar de transporte**, **capa de control o API** y **biblioteca de adquisición**. Por ejemplo, GenICam ofrece módulos de programación comunes para dispositivos compatibles; GigE Vision y USB3 Vision describen interfaces industriales que se apoyan en otras capas. Camera Link y CoaXPress tienen requisitos de adquisición distintos, como uso de frame grabber en ciertas configuraciones.

La selección se realiza desde necesidades medibles: resolución, frecuencia, latencia, longitud de cable, sincronización entre cámaras, alimentación, entorno, disponibilidad de controladores y soporte del SDK. EMVA 1288 sirve para entender cómo se declaran características de sensores/cámaras, no para garantizar por sí sola el rendimiento de una aplicación. Las versiones y prestaciones cambian; se consultan las especificaciones vigentes antes de comprar o diseñar.

OpenCV `VideoCapture` puede abrir cámaras, archivos o streams por backends distintos. La disponibilidad de propiedades y la forma en que el dispositivo responde dependen del backend y el driver; el valor solicitado no prueba el valor realmente capturado. Para cámaras industriales, a menudo hace falta el SDK del fabricante o un transporte compatible.

**Resumen.** Para elegir una cámara, separar conectividad, transporte, control y adquisición; medir la aplicación y verificar parámetros observados.

#### 🧪 Ejemplo integrado

```cpp
cv::VideoCapture cam(0);
if (!cam.isOpened()) throw std::runtime_error("No se pudo abrir la cámara");
cv::Mat frame;
if (!cam.read(frame) || frame.empty()) throw std::runtime_error("Cuadro vacío");
```

El ejemplo comprueba apertura y lectura, pero no valida sincronía, frecuencia ni formato. Esos datos se registran aparte y se contrastan con lo que entrega la cámara.

> **Código — TODO:** medir resolución, frecuencia observada, tiempos entre cuadros y fallos de lectura en un backend indicado; servirá para diferenciar valores configurados de comportamiento real.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar «protocolo» a cualquier conector | Separar interfaz física, transporte, control y API. |
| Suponer que `VideoCapture` configura todas las cámaras igual | Registrar backend, controlador y valores devueltos; consultar el SDK cuando corresponda. |
| Usar cifras históricas de velocidad como comparación actual | Revisar la especificación y versión de cada estándar y sistema. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [EMVA 1288](https://www.emva.org/standards-technology/emva-1288/) | Caracterización declarada y medición de cámara/sensor. |
| [Geometría estéreo](Vision-2D-movimiento-y-estereo#82-calibracion-estereo-y-rectificacion) | La sincronía y geometría de la captura afectan al par estéreo. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [A3 — estándares de visión](https://www.automate.org/vision/vision-standards) | Estándares de interfaz publicados por A3 y sus especificaciones. |
| [EMVA — GenICam](https://www.emva.org/standards-technology/genicam/introduction-new/) | API genérica y módulos que forman GenICam. |
| [EMVA 1288](https://www.emva.org/standards-technology/emva-1288/) | Alcance del estándar de medición y presentación de especificaciones. |
| [OpenCV — overview de Video I/O](https://docs.opencv.org/4.x/d0/da7/videoio_overview.html) | Backends de adquisición de vídeo disponibles en OpenCV. |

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
    click B "#22-vecindades-conectividad-mascaras-y-regiones-de-interes" "Vecindades"
    click C "#23-histogramas-y-tablas-de-consulta" "Histogramas"
    click D "#24-convolucion-correlacion-y-plantillas" "Kernels"
    click E "#25-frecuencia-espacial-y-transformada-de-fourier" "Fourier"
```

### 📚 Fuentes del apartado

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Image Processing](https://docs.opencv.org/4.x/d7/da8/tutorial_table_of_content_imgproc.html) | Conversiones, filtros, histograma, transformaciones, contornos y otras operaciones de `imgproc`. |
| [OpenCV — tutoriales de procesamiento](https://docs.opencv.org/4.x/d2/d96/tutorial_py_table_of_contents_imgproc.html) | Rutas didácticas para color, transformadas, histogramas y template matching. |

<a id="21-canales-y-espacios-de-color"></a>
### 2.1. Canales y espacios de color

RGB representa intensidades de canales rojo, verde y azul bajo una convención de color concreta; OpenCV suele leer imágenes en BGR por compatibilidad histórica de su API. HSV separa matiz y saturación de un canal de intensidad/valor, lo que puede simplificar algunos umbrales, pero no hace que el color sea independiente de iluminación. CIELAB es una representación diseñada para describir diferencias perceptuales con mayor uniformidad que RGB en condiciones especificadas. CMY/CMYK aparece sobre todo en impresión; no es una representación intercambiable sin conversión y perfil.

Una conversión de espacio no crea información nueva. Puede cuantificar o recortar valores, y los nombres de canales/rangos dependen de la API. Antes de umbralizar, conviene probar una gama de escenas representativas y observar sombras, reflejos, balance de blancos y exposición.

```python
hsv = cv2.cvtColor(imagen, cv2.COLOR_BGR2HSV)
```

**Resumen.** Elegir un espacio porque facilita una operación concreta; verificar convención, rango y condiciones de captura.

#### 🧪 Ejemplo integrado

Para encontrar una pieza roja bajo iluminación fija, se puede construir una máscara sobre canales de matiz y saturación, revisando ambos extremos del ciclo de matiz y las zonas con saturación baja. Un único intervalo RGB no es universal.

> **Código — TODO:** comparar umbrales RGB, HSV y Lab con iluminación constante y cambiante; enseñará qué cambios tolera cada representación.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Interpretar BGR como RGB | Convertir o etiquetar canales antes de visualizar y medir. |
| Esperar que HSV elimine sombras | Evaluar la escena; intensidad y reflejos siguen afectando la señal. |
| Comparar valores de distintos espacios directamente | Convertir bajo la misma convención y respetar sus rangos. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Segmentación por intensidad o color](Vision-2D-procesamiento-y-segmentacion#41-umbralizacion-y-segmentacion-por-intensidad-o-color) | Aplica canales para construir una máscara. |
| [Detección con YOLO](Deteccion-visual-con-YOLO#1-1-deteccion-clasificacion-y-segmentacion) | Contrasta umbral clásico con segmentación/detección aprendida. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — conversión de espacios de color](https://docs.opencv.org/4.x/d8/d01/group__imgproc__color__conversions.html) | Códigos, rangos y conversiones implementadas en OpenCV. |
| [OpenCV — Changing Colorspaces](https://docs.opencv.org/4.x/df/d9d/tutorial_py_colorspaces.html) | Conversión y umbralización de color en ejemplos OpenCV. |

<a id="22-vecindades-conectividad-mascaras-y-regiones-de-interes"></a>
### 2.2. Vecindades, conectividad, máscaras y regiones de interés

En una rejilla, dos píxeles pueden considerarse vecinos por lado (4-conectividad) o por lado y diagonal (8-conectividad). La decisión cambia si dos regiones diagonales se consideran un componente. En imágenes binarias también importa definir qué valor es objeto y cuál es fondo; las operaciones lógicas permiten combinar máscaras y restringir cálculos.

Una región de interés (ROI) limita procesamiento o medición a una parte de la imagen. Recortar no cambia el objeto, pero cambia el origen del sistema local de coordenadas. Las coordenadas de OpenCV se suelen expresar como (x,y) = (columna,fila), mientras que una matriz se indexa [fila,columna].

**Resumen.** Vecindad, conectividad y origen de coordenadas son convenciones que cambian el resultado y deben escribirse de forma explícita.

#### 🧪 Ejemplo integrado

Una máscara circular puede excluir el borde de una lente al calcular un histograma. La ROI y máscara deben tener el tamaño de la imagen de análisis; al recortar o redimensionar, se transforma también su posición.

> **Figura/código — TODO:** demostrar 4/8-conectividad, combinación de máscaras y recorte ROI con ejes x/y y fila/columna señalados.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Dar por hecho que diagonales conectan | Elegir conectividad y comprobar componentes límite. |
| Confundir coordenadas de matriz y de punto | Recordar [fila,columna] para indexar y (x,y) para geometría. |
| Reutilizar ROI tras transformar la imagen | Aplicar la misma transformación o recalcular la región. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Componentes y contornos](Vision-2D-procesamiento-y-segmentacion#43-componentes-contornos-y-transformada-de-hough) | Usa conectividad y máscaras para extraer regiones. |
| [Histogramas y LUT](#23-histogramas-y-tablas-de-consulta) | Una máscara selecciona los píxeles que contribuyen al histograma. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Image Processing](https://docs.opencv.org/4.x/d7/da8/tutorial_table_of_content_imgproc.html) | Operaciones sobre imágenes, máscaras y transformaciones en `imgproc`. |

<a id="23-histogramas-y-tablas-de-consulta"></a>
### 2.3. Histogramas y tablas de consulta

Un histograma cuenta cuántos píxeles caen en intervalos de intensidad o color. Resume distribución, pero pierde la posición espacial: dos imágenes distintas pueden compartir el mismo histograma. Una ROI o máscara permite estudiar una zona en vez de toda la imagen.

Una tabla de consulta (LUT) asigna una salida a cada valor de entrada; sirve para transformaciones puntuales, como invertir intensidades o aplicar una curva de contraste. La igualación de histograma transforma intensidades usando la distribución acumulada, pero una distribución más extendida no siempre mejora la percepción ni la medición.

**Resumen.** El histograma describe distribución, no estructura; las LUT transforman valores sin considerar vecindades.

#### 🧪 Ejemplo integrado

Si una imagen subexpuesta tiene casi todos los píxeles en valores oscuros, su histograma lo revela. Una LUT puede ampliar esa región, pero también amplificar ruido y saturar las sombras.

> **Código/gráfica — TODO:** comparar histograma global y por ROI, antes/después de una LUT y de igualación; mostrará cuándo el resumen global oculta diferencias locales.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Concluir que dos imágenes son iguales por tener el mismo histograma | Revisar organización espacial y contexto de píxeles. |
| Usar igualación como solución universal | Comparar contraste, ruido y objetivo de medición. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Contraste y realce](Vision-2D-procesamiento-y-segmentacion#33-contraste-y-realce-de-intensidad) | Aplica histogramas y LUT para modificar visualización/intensidad. |
| [Umbralización](Vision-2D-procesamiento-y-segmentacion#41-umbralizacion-y-segmentacion-por-intensidad-o-color) | Ayuda a razonar sobre umbrales globales. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Histogramas](https://docs.opencv.org/4.x/d1/db7/tutorial_py_histogram_begins.html) | Cálculo y visualización de histogramas. |
| [OpenCV — igualación de histograma](https://docs.opencv.org/4.x/d5/daf/tutorial_py_histogram_equalization.html) | Igualación y ecualización adaptativa CLAHE. |

<a id="24-convolucion-correlacion-y-plantillas"></a>
### 2.4. Convolución, correlación y plantillas

Un kernel pequeño se desplaza sobre la imagen y combina el entorno de cada píxel con sus coeficientes. Convolución y correlación difieren en la inversión del kernel; para kernels simétricos, como ciertos suavizados, las respuestas coinciden. El resultado depende del tamaño, anclaje y tratamiento de los bordes.

La correlación cruzada normalizada evalúa similitud local respecto a una plantilla con normalización de intensidad. Puede localizar un patrón casi rígido, pero no es invariante a escala, giro, perspectiva fuerte ni oclusión. Es distinta del matching de descriptores locales del apartado 6.

**Resumen.** Los kernels calculan respuestas locales; el matching de plantilla busca una configuración conocida bajo cambios limitados.

#### 🧪 Ejemplo integrado

Un kernel Laplaciano responde a cambios rápidos de intensidad; una plantilla rectangular puede localizar el mismo símbolo si apenas cambia su escala o rotación. Elegir entre ambos depende de la pregunta.

> **Diagrama/código — TODO:** visualizar desplazamiento del kernel y comparar correlación de plantilla en la imagen original, rotada y escalada.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir correlación con similitud geométrica general | Identificar qué cambios conserva el método y cuáles no. |
| Ignorar el borde al aplicar kernel | Fijar y documentar el modo de borde. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Ruido y filtrado espacial](Vision-2D-procesamiento-y-segmentacion#31-ruido-y-filtrado-espacial) | Usa kernels para suavizar o conservar detalle. |
| [Matching de características](Vision-2D-geometria-y-caracteristicas#63-matching-y-criterios-de-correspondencia) | Compara descriptores y tolera cambios distintos a una plantilla rígida. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — filtros lineales](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html) | Kernels, filtros lineales y opciones de filtrado. |
| [OpenCV — template matching](https://docs.opencv.org/4.x/df/dfb/group__imgproc__object.html) | Métodos de comparación de plantillas disponibles. |

<a id="25-frecuencia-espacial-y-transformada-de-fourier"></a>
### 2.5. Frecuencia espacial y transformada de Fourier

La frecuencia espacial describe cuán rápido cambia la intensidad con la posición. Grandes áreas uniformes concentran energía en bajas frecuencias; alternancias estrechas contribuyen a frecuencias más altas. La transformada discreta de Fourier representa la imagen como combinación de componentes periódicas; la FFT es un algoritmo eficiente para calcularla.

Filtrar en frecuencia consiste en modificar componentes del espectro y regresar al dominio espacial. Un paso bajo reduce variaciones rápidas y puede suavizar bordes; un paso alto destaca cambios pero también ruido. Los filtros abruptos pueden generar ringing, por lo que se comparan máscaras graduales y tratamientos de borde.

**Resumen.** El espectro ayuda a identificar periodicidad y diseñar filtros, pero no dice por sí solo qué componente corresponde a un objeto.

#### 🧪 Ejemplo integrado

Una interferencia de franjas repetidas aparece como picos en el espectro. Suprimir una banda estrecha alrededor de esos picos puede reducirla; si las franjas se solapan con detalle real, el filtro también lo elimina.

> **Gráfica/código — TODO:** generar patrón y ruido periódico, visualizar espectro centrado y comparar supresión de banda con un filtro espacial.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Interpretar una frecuencia como una clase semántica | Tratarla como patrón de variación, no como identidad del objeto. |
| Aplicar máscara ideal sin revisar artefactos | Examinar bordes, ringing y pérdida de estructura. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Filtrado frecuencial](Vision-2D-procesamiento-y-segmentacion#32-filtrado-en-el-dominio-frecuencial) | Aplica máscaras espectrales a degradaciones concretas. |
| [Detección de bordes](Vision-2D-procesamiento-y-segmentacion#34-derivadas-gradientes-y-deteccion-de-bordes) | Responde a variaciones locales de intensidad. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Fourier Transform](https://docs.opencv.org/4.x/de/dbc/tutorial_py_fourier_transform.html) | Cálculo y visualización de la transformada de Fourier en OpenCV. |

---

## 🧭 Navegación

- ⬅️ [Inicio del tema](Vision-2D-y-reconstruccion-geometrica)
- ➡️ [Procesamiento y segmentación](Vision-2D-procesamiento-y-segmentacion)
- 🏠 [Home](Home)
