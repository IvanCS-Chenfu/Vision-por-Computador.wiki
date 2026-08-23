<a id="inicio"></a>

# OpenCV — Visión por Computador 2D, geometría de cámara y reconstrucción

> Esta hoja reúne los fundamentos de visión por computador que se trabajan principalmente con **OpenCV**. El objetivo no es presentar una colección de comandos, sino construir una explicación progresiva de cómo una escena física se convierte en una imagen, cómo se procesa esa imagen, cómo se extrae geometría y cómo se conectan esos resultados con percepción 3D, SLAM y robótica.
>
> La página reestructura y amplía el material histórico de esta wiki. Las explicaciones antiguas se han utilizado como referencia de contenido, pero la organización, la redacción, las conexiones entre temas y la bibliografía se han replanteado para formar un temario único y coherente.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador / Percepción Robótica |
| Tema | OpenCV, procesamiento de imagen, geometría multivista y reconstrucción |
| Nivel | Básico → Intermedio → Avanzado |
| Requisitos | Álgebra lineal, geometría analítica, probabilidad básica y programación |
| Herramientas | OpenCV 4.x, NumPy en Python, C++17 y CMake |
| Lenguajes previstos | Python y C++ |
| Aplicaciones | Inspección, navegación, calibración, estimación de pose, estéreo, odometría visual y SLAM |
| Continuación natural | [[Open3D]], [[SLAM]] y [[ORB-SLAM3]] |

---

## 🧭 Antes de leer esta hoja

Conviene conocer las bases de programación y transformaciones geométricas. Cuando una explicación pertenezca realmente a esas materias, aquí se recordará solo lo imprescindible y se enlazará a la fuente canónica:

- [Python — Wiki de Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
- [C++ — Wiki de Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Matrices de Transformación — Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n)

En particular, las matrices homogéneas, composición de transformaciones, inversión, sistemas de referencia y representación de poses no se vuelven a desarrollar desde cero en esta hoja. Se utilizan directamente en el contexto de cámaras y reconstrucción.

---

<a id="indice"></a>

## 📑 Índice general

El índice muestra únicamente **apartados y subapartados** (`X` y `X.Y`). Dentro del texto se utilizan niveles `X.Y.Z` cuando ayudan a organizar una explicación extensa.

- [1. Fundamentos de visión por computador y adquisición](#1-fundamentos)
  - [1.1. De la escena física a la imagen digital](#1-1-escena-imagen)
  - [1.2. Imagen digital, píxeles, canales y tipos de datos](#1-2-imagen-digital)
  - [1.3. Iluminación, exposición y formación radiométrica](#1-3-iluminacion-exposicion)
  - [1.4. Sensores, color, muestreo y cuantificación](#1-4-sensores-color)
  - [1.5. Entrada, salida y organización de datos en OpenCV](#1-5-opencv-datos)
  - [1.6. Diseño y diagnóstico de un sistema de captura](#1-6-diseno-captura)
- [2. Formación geométrica de la imagen](#2-formacion-geometrica)
  - [2.1. Sistemas de referencia y modelo pinhole](#2-1-pinhole)
  - [2.2. Parámetros intrínsecos, extrínsecos y matriz de proyección](#2-2-parametros-camara)
  - [2.3. Óptica real, enfoque y distorsión](#2-3-optica-distorsion)
  - [2.4. Homografías y transformaciones proyectivas](#2-4-homografias)
  - [2.5. Convenciones y modelos de cámara en una pipeline real](#2-5-convenciones-modelos)
- [3. Calibración y estimación de pose](#3-calibracion-pose)
  - [3.1. Qué se estima al calibrar una cámara](#3-1-que-es-calibrar)
  - [3.2. Patrones, observaciones y error de reproyección](#3-2-datos-calibracion)
  - [3.3. DLT, método de Zhang y refinamiento no lineal](#3-3-dlt-zhang)
  - [3.4. Validación, incertidumbre y calibración práctica](#3-4-validacion-calibracion)
  - [3.5. PnP y estimación de la pose de cámara](#3-5-pnp)
  - [3.6. Calibración estéreo y sistemas multicámara](#3-6-multicamara)
- [4. Herramientas matemáticas para procesar imágenes](#4-herramientas)
  - [4.1. Vecindades, histogramas y LUT](#4-1-vecindades-histogramas)
  - [4.2. Convolución, correlación y filtrado lineal](#4-2-convolucion)
  - [4.3. Transformada de Fourier y dominio frecuencial](#4-3-fourier)
  - [4.4. Transformaciones geométricas y remapeo](#4-4-transformaciones-imagen)
  - [4.5. Precisión numérica, rendimiento y diseño de pipelines](#4-5-precision-rendimiento)
- [5. Restauración, realce y detección de discontinuidades](#5-restauracion-realce)
  - [5.1. Modelos de ruido y degradación](#5-1-ruido)
  - [5.2. Suavizado espacial y filtros preservadores de bordes](#5-2-suavizado)
  - [5.3. Contraste, histogramas y realce](#5-3-realce)
  - [5.4. Derivadas, gradiente, Laplaciana y Canny](#5-4-bordes)
  - [5.5. Cómo diseñar y validar un preprocesado](#5-5-diseno-preprocesado)
- [6. Segmentación y morfología matemática](#6-segmentacion)
  - [6.1. Qué significa segmentar una imagen](#6-1-fundamentos-segmentacion)
  - [6.2. Umbralización global, Otsu y umbralización adaptativa](#6-2-umbralizacion)
  - [6.3. Contornos, Hough y segmentación basada en fronteras](#6-3-fronteras-hough)
  - [6.4. Regiones, watershed, clustering y superpíxeles](#6-4-regiones)
  - [6.5. Erosión, dilatación, apertura, cierre y transformaciones morfológicas](#6-5-morfologia)
  - [6.6. Componentes conexas, medidas y postprocesado](#6-6-componentes)
- [7. Representación y descripción de formas y regiones](#7-representacion)
  - [7.1. Contornos, código cadena y aproximación poligonal](#7-1-contornos)
  - [7.2. Descriptores geométricos, momentos y forma](#7-2-descriptores-forma)
  - [7.3. Esqueletos, topología y cerco convexo](#7-3-esqueleto-topologia)
  - [7.4. Textura y descriptores de región](#7-4-textura)
  - [7.5. Invariancia, normalización y selección de descriptores](#7-5-invariancia)
- [8. Puntos de interés, descriptores locales y correspondencias](#8-features)
  - [8.1. Harris, Shi–Tomasi y seguimiento KLT](#8-1-harris-klt)
  - [8.2. SIFT y SURF](#8-2-sift-surf)
  - [8.3. FAST, BRIEF, ORB, BRISK y AKAZE](#8-3-orb-familia)
  - [8.4. Matching: fuerza bruta, KNN, FLANN y ratio test](#8-4-matching)
  - [8.5. Verificación geométrica robusta y RANSAC](#8-5-ransac)
  - [8.6. Flujo óptico y correspondencias temporales](#8-6-flujo-optico)
  - [8.7. Diseño de una pipeline de features robusta](#8-7-pipeline-features)
- [9. Geometría epipolar, estéreo y profundidad](#9-estereo)
  - [9.1. Geometría de dos vistas y restricción epipolar](#9-1-geometria-epipolar)
  - [9.2. Matriz esencial, matriz fundamental y pose relativa](#9-2-esencial-fundamental)
  - [9.3. Rectificación estéreo](#9-3-rectificacion)
  - [9.4. Correspondencia densa, Block Matching y SGBM](#9-4-disparidad)
  - [9.5. Triangulación, profundidad e incertidumbre](#9-5-triangulacion)
  - [9.6. Diseño de un sistema estéreo y análisis de error](#9-6-diseno-estereo)
- [10. Reconstrucción multivista y conexión con percepción 3D](#10-reconstruccion)
  - [10.1. Reconstrucción desde dos vistas](#10-1-dos-vistas)
  - [10.2. Reconstrucción multivista y bundle adjustment](#10-2-multivista)
  - [10.3. Degeneraciones, escala y calidad geométrica](#10-3-degeneraciones)
  - [10.4. De profundidad a nube de puntos](#10-4-nube-puntos)
  - [10.5. Puente hacia Open3D, odometría visual y SLAM](#10-5-puente)
  - [10.6. Reproducibilidad y criterios de aceptación](#10-6-reproducibilidad)

---

## 🧠 Mapa general de la hoja

```mermaid
flowchart LR
    A["Escena física"] --> B["Adquisición"]
    B --> C["Imagen digital"]
    C --> D["Procesamiento y segmentación"]
    C --> E["Features y matching"]
    B --> F["Modelo de cámara"]
    F --> G["Calibración"]
    G --> H["Geometría multivista"]
    E --> H
    H --> I["Estéreo y triangulación"]
    I --> J["Reconstrucción 3D"]
    J --> K["Open3D"]
    H --> L["Odometría visual"]
    L --> M["SLAM / ORB-SLAM3"]
```

La progresión no es estrictamente lineal. Por ejemplo, la calibración depende del modelo de cámara, pero a su vez condiciona la calidad de cualquier algoritmo estéreo, PnP o reconstrucción. Del mismo modo, los descriptores locales se pueden estudiar como herramientas 2D independientes, aunque después se conviertan en la base de correspondencias geométricas y SLAM.

---

<a id="1-fundamentos"></a>

# 1. Fundamentos de visión por computador y adquisición

La visión por computador intenta recuperar información útil del mundo a partir de medidas visuales. Esa definición parece sencilla, pero contiene una dificultad central: una cámara no entrega directamente "objetos", "distancias" o "superficies". Entrega una señal discretizada cuyo valor depende simultáneamente de la geometría de la escena, la iluminación, las propiedades ópticas, el sensor, la electrónica y el procesamiento aplicado antes de que los datos lleguen al algoritmo.

Por eso es peligroso tratar una imagen como si fuese una matriz abstracta desconectada del proceso físico que la produjo. Dos píxeles con el mismo valor pueden proceder de materiales distintos bajo iluminaciones diferentes; una misma superficie puede cambiar drásticamente de intensidad si se modifica la exposición; y una medida geométrica aparentemente precisa puede estar sesgada por distorsión, rolling shutter o una calibración incorrecta.

En robótica esta relación con el mundo físico es especialmente importante. El objetivo final suele ser tomar una decisión o estimar un estado: localizar un robot, seguir un objeto, detectar un obstáculo, inspeccionar una pieza, medir una distancia o construir un mapa. La imagen es una observación intermedia, no el objetivo final.

## Bibliografía y enlaces de interés

- [Richard Szeliski — *Computer Vision: Algorithms and Applications*](https://szeliski.org/Book/): referencia general para formación de imagen, procesamiento, features, estéreo y reconstrucción.
- [OpenCV Documentation](https://docs.opencv.org/4.x/): referencia de la API utilizada en los ejemplos futuros.
- [Rafael C. Gonzalez & Richard E. Woods — *Digital Image Processing*](https://www.imageprocessingplace.com/): referencia clásica para digitalización, histogramas, filtrado, frecuencia, segmentación y morfología.
- [EMVA — conceptos de cámaras y sensores](https://www.emva.org/standards-technology/emva-1288/): contexto útil para interpretar ruido, sensibilidad y rendimiento de sensores de visión.

<a id="1-1-escena-imagen"></a>


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Fundamentos de visión por computador y adquisición"]
    A --> S1["1.1. De la escena física a la imagen digital"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-1-escena-imagen" "Ir a 1.1. De la escena física a la imagen…"
    A --> S2["1.2. Imagen digital, píxeles, canales y tipos de datos"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-2-imagen-digital" "Ir a 1.2. Imagen digital, píxeles, canales…"
    A --> S3["1.3. Iluminación, exposición y formación radiométrica"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-3-iluminacion-exposicion" "Ir a 1.3. Iluminación, exposición y formac…"
    A --> S4["1.4. Sensores, color, muestreo y cuantificación"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-4-sensores-color" "Ir a 1.4. Sensores, color, muestreo y cuan…"
    A --> S5["1.5. Entrada, salida y organización de datos en OpenCV"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-5-opencv-datos" "Ir a 1.5. Entrada, salida y organización d…"
    A --> S6["1.6. Diseño y diagnóstico de un sistema de captura"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-6-diseno-captura" "Ir a 1.6. Diseño y diagnóstico de un siste…"
```

<a id="1-1-de-la-escena-fisica-a-la-imagen-digital"></a>

## 1.1. De la escena física a la imagen digital

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.1. De la escena física a la imagen digital"]
    A --> I1["1.1.1. La imagen es una medida indirecta"]
    A --> I2["1.1.2. Pérdida de profundidad al proyectar 3D sobre 2D"]
    A --> I3["1.1.3. Niveles de procesamiento"]
    A --> I4["1.1.4. Percepción como problema de inferencia"]
    A --> I5["Aplicaciones en robótica"]
    A --> I6["Implementación práctica prevista — pipeline mínima de a…"]
```


### 1.1.1. La imagen es una medida indirecta

Una cámara proyecta energía procedente de una escena sobre un sensor. En el caso visible, esa energía suele ser radiación electromagnética reflejada o emitida por los objetos. La señal registrada depende de una cadena de transformaciones:

1. una fuente ilumina la escena;
2. la superficie absorbe, refleja o transmite parte de esa energía;
3. una fracción de la radiación entra en el sistema óptico;
4. la lente forma una distribución de irradiancia sobre el sensor;
5. cada fotodetector integra carga durante el tiempo de exposición;
6. la electrónica convierte esa carga en una señal digital;
7. el procesado de cámara puede aplicar demosaicing, balance de blancos, corrección gamma, reducción de ruido, compresión u otras operaciones;
8. finalmente, OpenCV recibe una matriz de valores.

Esta cadena explica por qué el mismo algoritmo puede comportarse de forma distinta con dos cámaras aunque ambas entreguen imágenes de igual resolución. La resolución espacial es solo una de muchas variables.

Una forma útil de separar el problema es distinguir tres capas:

- **Geometría:** dónde se proyecta un punto de la escena.
- **Radiometría/fotometría:** qué intensidad y color produce.
- **Digitalización:** cómo se discretiza y codifica esa señal.

Los capítulos 2 y 3 se concentran en geometría; los capítulos 4–6 estudian principalmente el procesamiento de la señal ya digitalizada.

### 1.1.2. Pérdida de profundidad al proyectar 3D sobre 2D

Una cámara monocular convencional transforma un mundo tridimensional en una superficie bidimensional. El proceso elimina información: todos los puntos de un mismo rayo de proyección pueden generar el mismo píxel ideal. Por tanto, con una sola imagen y sin conocimiento adicional, la profundidad absoluta no se puede recuperar de forma única.

La visión humana resuelve parte de esta ambigüedad utilizando dos ojos, movimiento, conocimiento previo, perspectiva, tamaño aparente, oclusiones y otras señales. La visión por computador utiliza ideas análogas: estéreo, movimiento de cámara, profundidad activa, modelos geométricos o aprendizaje.

<img height="150" alt="Dos vistas permiten introducir una línea base y recuperar profundidad" src="https://github.com/user-attachments/assets/254cbf06-c933-42a1-8aa7-d8747c2c134a" />

> **Idea clave:** una imagen monocular aporta direcciones de observación; la profundidad aparece cuando se añade una restricción adicional. En estéreo esa restricción procede de una segunda cámara con pose conocida. En PnP procede de puntos 3D conocidos. En SLAM aparece al combinar múltiples observaciones y movimiento.

### 1.1.3. Niveles de procesamiento

Una pipeline de visión puede organizarse de forma aproximada en niveles:

- **Nivel de adquisición:** captura, sincronización, exposición, calibración y transporte de datos.
- **Nivel bajo:** operaciones por píxel o vecindad, reducción de ruido, gradientes, cambios de color y correcciones geométricas.
- **Nivel medio:** segmentación, contornos, keypoints, descriptores, matching, flujo óptico y estimación geométrica.
- **Nivel alto:** interpretación de escena, reconocimiento, seguimiento semántico, planificación o decisión.

La separación no es absoluta. Un detector de esquinas utiliza gradientes de bajo nivel pero produce entidades geométricas de nivel medio; una reconstrucción estéreo utiliza correspondencias locales pero termina generando estructura 3D.

<img height="300" alt="Etapas de un sistema de visión por computador" src="https://github.com/user-attachments/assets/0a3589ba-473e-4c59-a254-4cddad870d4e" />

### 1.1.4. Percepción como problema de inferencia

Conviene pensar en visión como un problema inverso. La formación de imagen describe un proceso directo:

```math
\text{escena} + \text{cámara} + \text{iluminación} \longrightarrow \text{imagen}
```

La visión intenta recorrer el camino contrario:

```math
\text{imagen} \longrightarrow \text{propiedades de la escena}
```

El proceso inverso suele ser ambiguo. Para resolverlo se introducen hipótesis: suavidad, rigidez, planitud, constancia fotométrica, continuidad, distribución del ruido, restricciones de movimiento o modelos previos. Comprender qué hipótesis utiliza un algoritmo es tan importante como conocer su nombre.

### Aplicaciones en robótica

En un robot móvil, una misma cámara puede participar en tareas muy diferentes:

| Tarea | Información extraída |
|---|---|
| Seguimiento de línea | posición de una región o contorno |
| Detección de marcadores | esquinas y pose relativa |
| Estéreo | disparidad y profundidad |
| Odometría visual | movimiento relativo entre frames |
| SLAM | pose del sensor y mapa |
| Manipulación | pose 6D de objetos o puntos de agarre |
| Inspección | defectos, medidas y clasificación |

La elección del procesamiento debe estar condicionada por la tarea. No existe un filtro o descriptor universalmente mejor.

### Implementación práctica prevista — pipeline mínima de adquisición y diagnóstico

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. abrir una cámara o un vídeo y registrar resolución, frecuencia nominal y tipo de imagen recibido
2. mostrar de forma simultánea la imagen original, una representación en gris y los canales de color
3. medir cómo cambian histograma, saturación y desenfoque cuando varían exposición e iluminación
4. guardar metadatos de la captura junto con cada resultado para que el experimento sea reproducible
5. diferenciar claramente problemas de adquisición de problemas introducidos por el procesamiento posterior

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- capturas con buena y mala exposición
- histogramas comparativos
- mosaico de canales y escala de grises
- tabla final con parámetros de captura y observaciones

**Vídeo previsto:**

Un vídeo corto variará progresivamente la exposición o utilizará una secuencia previamente grabada para mostrar cómo una misma escena puede producir entradas muy distintas para el algoritmo.

**Criterios de validación:**

- la lectura debe conservar las dimensiones y el tipo de datos esperado
- los cambios observados deben poder relacionarse con parámetros físicos de captura
- la salida guardada debe permitir repetir la comparación sin necesidad de la cámara original

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Una cámara proyecta energía procedente de una escena sobre un sensor.

### ➡️ Siguiente lectura recomendada

Continúa con [1.2. Imagen digital, píxeles, canales y tipos de datos](#1-2-imagen-digital).

<a id="1-2-imagen-digital"></a>

## 1.2. Imagen digital, píxeles, canales y tipos de datos

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.2. Imagen digital, píxeles, canales y tipos de datos"]
    A --> I1["1.2.1. Una imagen como función discreta"]
    A --> I2["1.2.2. Coordenadas: fila-columna frente a x-y"]
    A --> I3["1.2.3. Tipos de datos y rango dinámico"]
    A --> I4["1.2.4. Regiones de interés y memoria"]
    A --> I5["1.2.5. BGR, RGB y conversiones de color"]
    A --> I6["Implementación práctica prevista — representación, tipo…"]
```


### 1.2.1. Una imagen como función discreta

Una imagen monocroma ideal puede representarse como una función discreta

```math
I : \Omega \subset \mathbb{Z}^2 \rightarrow \mathbb{R}
```

que asigna un valor de intensidad a cada posición $`(x,y)`$. En una imagen en color, cada posición contiene un vector, por ejemplo

```math
I(x,y)=\begin{bmatrix}B(x,y)&G(x,y)&R(x,y)\end{bmatrix}.
```

La representación concreta depende del espacio de color y del tipo numérico. Una imagen RGB de 8 bits utiliza normalmente tres valores enteros en $`[0,255]`$, mientras que una imagen de profundidad puede utilizar enteros de 16 bits o números de coma flotante expresados en metros.

<img height="350" alt="Imagen digital en escala de grises representada mediante una matriz" src="https://github.com/user-attachments/assets/19f152bf-e8c2-4093-874d-9c730b5c42df" />

<img height="350" alt="Imagen de color representada mediante varios canales" src="https://github.com/user-attachments/assets/23f5d2e6-5e92-4cc2-8b62-8c02ce3149a5" />

### 1.2.2. Coordenadas: fila-columna frente a x-y

Una fuente frecuente de errores es mezclar notación matricial y notación geométrica. Matemáticamente suele escribirse $`(x,y)`$` con `$`x`$` horizontal e `$`y`$ vertical. Una matriz se indexa normalmente como `[fila, columna]`, es decir, `[y, x]`.

Además, el origen de una imagen digital suele estar en la esquina superior izquierda, con $`x`$` aumentando hacia la derecha e `$`y`$ hacia abajo. Esta convención no coincide con el eje vertical positivo habitual de un plano cartesiano.

La diferencia parece trivial hasta que se combinan imágenes con geometría proyectiva, se dibujan epipolares o se convierten coordenadas de píxel en rayos 3D. En esos casos conviene documentar explícitamente el convenio utilizado.

### 1.2.3. Tipos de datos y rango dinámico

El número de bits determina cuántos niveles distintos puede representar un canal. Con $`b`$ bits sin signo hay

```math
L=2^b
```

niveles posibles. Ocho bits producen 256 niveles; doce bits, 4096; dieciséis bits, 65536.

Más niveles no significan automáticamente más información útil. Si el sensor tiene mucho ruido o el rango óptico no aprovecha esos niveles, una profundidad de bits mayor puede almacenar principalmente ruido. Sin embargo, en calibración, HDR, cámaras científicas y procesamiento intermedio es habitual utilizar rangos superiores a 8 bits para evitar saturación y pérdidas por cuantificación.

También importa distinguir entre:

- **rango numérico**, por ejemplo $`[0,255]`$;
- **rango físico**, por ejemplo profundidad en milímetros;
- **rango normalizado**, por ejemplo intensidad en $`[0,1]`$;
- **rango visualizado**, que puede reescalarse solo para mostrar datos.

Nunca debe inferirse una magnitud física a partir del color de una visualización sin conocer la transformación utilizada.

### 1.2.4. Regiones de interés y memoria

Muchas operaciones no necesitan toda la imagen. Una región de interés (ROI) reduce coste computacional y puede excluir zonas irrelevantes. Desde el punto de vista geométrico, recortar una imagen modifica el origen de coordenadas; si después se utilizan puntos de la ROI con una matriz intrínseca calculada para la imagen completa, es necesario compensar el desplazamiento.

Al cambiar de resolución ocurre algo parecido. Si una imagen se escala por factores $`s_x`$` y `$`s_y`$, los parámetros intrínsecos expresados en píxeles deben adaptarse:

```math
f'_x=s_x f_x, \qquad f'_y=s_y f_y,
```

```math
c'_x=s_x c_x, \qquad c'_y=s_y c_y.
```

Este detalle es crítico cuando se ejecuta un algoritmo a menor resolución para aumentar la frecuencia de procesamiento.

### 1.2.5. BGR, RGB y conversiones de color

OpenCV utiliza históricamente el orden **BGR** en muchas operaciones de entrada/salida, mientras que otras librerías y convenciones utilizan RGB. El error típico consiste en interpretar una matriz BGR como RGB y obtener colores intercambiados.

La conversión a gris tampoco debería entenderse como "eliminar dos canales". Normalmente se calcula una combinación ponderada de los canales para aproximar luminancia. Del mismo modo, transformar a HSV o CIELAB cambia la representación del color para facilitar determinadas operaciones; no crea información nueva.

### Implementación práctica prevista — representación, tipos de datos y regiones de interés

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. cargar una imagen con diferentes modos y mostrar tamaño, número de canales, profundidad y rango numérico
2. comparar una imagen de 8 bits con conversiones a 16 bits y coma flotante explicando qué operaciones conservan o pierden información
3. extraer una ROI y demostrar la diferencia entre coordenadas locales y coordenadas de la imagen completa
4. redimensionar la imagen y mostrar cómo deberían escalarse los parámetros intrínsecos si la imagen fuese calibrada
5. comparar BGR, RGB, gris, HSV y CIELAB sin presentar ninguna conversión como universalmente superior

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- mosaico de espacios de color
- tabla de tipos y rangos
- imagen con coordenadas de ROI locales y globales
- ejemplo visual de intercambio BGR/RGB

**Criterios de validación:**

- los valores de ida y vuelta entre representaciones compatibles deben respetar las tolerancias numéricas esperadas
- las coordenadas recuperadas desde una ROI deben coincidir con las de la imagen original al sumar el desplazamiento

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Una imagen monocroma ideal puede representarse como una función discreta

### ➡️ Siguiente lectura recomendada

Continúa con [1.3. Iluminación, exposición y formación radiométrica](#1-3-iluminacion-exposicion).

<a id="1-3-iluminacion-exposicion"></a>

## 1.3. Iluminación, exposición y formación radiométrica

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.3. Iluminación, exposición y formación radiométrica"]
    A --> I1["1.3.1. Por qué la iluminación forma parte del sistema d…"]
    A --> I2["1.3.2. Exposición: apertura, tiempo y ganancia"]
    A --> I3["1.3.3. Iluminación frontal, lateral, campo oscuro y con…"]
    A --> I4["1.3.4. Fuentes de iluminación"]
    A --> I5["1.3.5. Saturación y rango dinámico"]
    A --> I6["1.3.6. Constancia de brillo y sus límites"]
    A --> I7["Implementación práctica prevista — iluminación y exposi…"]
```


### 1.3.1. Por qué la iluminación forma parte del sistema de visión

En visión industrial es frecuente mejorar más un algoritmo cambiando la iluminación que añadiendo procesamiento. Si una grieta produce un contraste fuerte mediante iluminación rasante, su detección puede reducirse a una operación simple; si se ilumina frontalmente una superficie especular, el reflejo puede saturar la región y destruir información.

La iluminación controla qué propiedades del objeto se hacen observables. Por eso no debe considerarse un elemento decorativo del escenario, sino parte del diseño del sensor.

### 1.3.2. Exposición: apertura, tiempo y ganancia

La cantidad de energía registrada depende, entre otros factores, de la apertura del objetivo y del tiempo de exposición. Una exposición más larga aumenta señal, pero también hace más visible el movimiento durante la integración. Una apertura mayor permite más luz, aunque modifica profundidad de campo y puede afectar a la calidad óptica.

La ganancia electrónica aumenta la amplitud de la señal después de la captura, pero también amplifica el ruido. Por tanto, subir ganancia no equivale a disponer de más fotones.

<img height="250" alt="Relación entre apertura y velocidad de obturación" src="https://github.com/user-attachments/assets/a3f4d282-a113-447e-b26e-0c35f5b51dcb" />

Para percepción robótica aparecen dos compromisos habituales:

- exposición demasiado larga: *motion blur* en cámaras móviles;
- exposición demasiado corta: señal débil y ruido elevado.

Un algoritmo de features puede fallar en ambos extremos: el desenfoque elimina gradientes y una señal muy ruidosa produce respuestas inestables.

### 1.3.3. Iluminación frontal, lateral, campo oscuro y contraluz

La geometría de la iluminación cambia el aspecto de la escena:

- **Frontal:** reduce sombras y suele producir una apariencia homogénea. Es útil en superficies mates, pero puede generar reflejos directos.
- **Lateral o rasante:** resalta relieve, arañazos y discontinuidades mediante sombras locales.
- **Campo oscuro:** ilumina con ángulos que hacen que la superficie plana permanezca oscura y las irregularidades dispersen luz hacia la cámara.
- **Contraluz:** coloca la fuente detrás del objeto. Es excelente para siluetas y metrología de contorno.
- **Coaxial:** introduce luz aproximadamente por el mismo eje óptico, útil en superficies planas reflectantes.
- **Domo difuso:** distribuye la luz en muchas direcciones para reducir reflejos puntuales en objetos brillantes o curvos.
- **Luz estructurada:** proyecta un patrón conocido cuya deformación codifica información geométrica.

<img height="250" alt="Ejemplo de iluminación frontal" src="https://github.com/user-attachments/assets/4c6fe7a4-de85-4cd5-91ce-e413f0b667ed" />

<img height="250" alt="Ejemplo de iluminación de campo oscuro" src="https://github.com/user-attachments/assets/aebdb879-96af-4027-8372-0c15bf6ed23b" />

<img height="250" alt="Ejemplo de iluminación estructurada" src="https://github.com/user-attachments/assets/4cff8513-e7e3-465e-88bb-d892fb59f8d3" />

### 1.3.4. Fuentes de iluminación

Los LED dominan muchos sistemas modernos por su eficiencia, tamaño, rapidez y posibilidad de seleccionar espectros concretos. Sin embargo, otras fuentes pueden ser adecuadas según intensidad, uniformidad, longitud de onda o necesidades de sincronización.

En aplicaciones de alta velocidad, la iluminación puede pulsarse durante intervalos muy cortos para congelar movimiento. En visión multiespectral o infrarroja interesa además conocer la respuesta espectral del sensor y de los filtros ópticos.

### 1.3.5. Saturación y rango dinámico

Un píxel saturado ha alcanzado el máximo representable y ya no conserva información sobre incrementos adicionales de irradiancia. En 8 bits, todos los valores físicos por encima del máximo pueden terminar codificados como 255. Una zona saturada puede destruir gradientes, esquinas y textura.

En el extremo contrario, regiones cercanas al suelo de ruido contienen una relación señal/ruido pobre. Un buen ajuste de exposición intenta utilizar una parte amplia del rango disponible sin recortar las zonas relevantes.

### 1.3.6. Constancia de brillo y sus límites

Muchos algoritmos de flujo óptico y correspondencia asumen aproximadamente que un mismo punto mantiene su intensidad entre dos imágenes:

```math
I(x,y,t) \approx I(x+\Delta x,y+\Delta y,t+\Delta t).
```

La hipótesis falla con autoexposición, sombras, reflejos especulares, parpadeo, cambios de luz y superficies no lambertianas. Por eso los algoritmos basados en apariencia deben interpretarse en relación con las condiciones de captura.

### Implementación práctica prevista — iluminación y exposición controladas

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. capturar o reproducir una misma escena bajo varias estrategias de iluminación y comparar el contraste de la característica que se desea detectar
2. variar exposición y ganancia de forma independiente para evidenciar la diferencia entre captar más luz y amplificar electrónicamente
3. calcular porcentajes de píxeles saturados y subexpuestos como métricas simples de diagnóstico
4. evaluar la estabilidad de un detector de bordes o puntos de interés bajo cambios fotométricos
5. documentar cuándo la mejora física de la escena reduce la necesidad de procesamiento posterior

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- serie de imágenes con iluminación frontal, lateral y contraluz
- gráficas de histograma para varias exposiciones
- mapa de saturación
- comparación de features detectadas en cada condición

**Vídeo previsto:**

Secuencia con parámetros de exposición o iluminación cambiantes y superposición de métricas de saturación, contraste y número de features.

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- En visión industrial es frecuente mejorar más un algoritmo cambiando la iluminación que añadiendo procesamiento.

### ➡️ Siguiente lectura recomendada

Continúa con [1.4. Sensores, color, muestreo y cuantificación](#1-4-sensores-color).

<a id="1-4-sensores-color"></a>

## 1.4. Sensores, color, muestreo y cuantificación

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.4. Sensores, color, muestreo y cuantificación"]
    A --> I1["1.4.1. CCD y CMOS"]
    A --> I2["1.4.2. Global shutter y rolling shutter"]
    A --> I3["1.4.3. Obtención de color y mosaico Bayer"]
    A --> I4["1.4.4. Espacios de color"]
    A --> I5["1.4.5. Muestreo espacial"]
    A --> I6["1.4.6. Cuantificación"]
    A --> I7["1.4.7. Resolución espacial, temporal y radiométrica"]
    A --> I8["Implementación práctica prevista — sensor, Bayer, color…"]
```


### 1.4.1. CCD y CMOS

Los sensores de estado sólido convierten fotones en carga eléctrica. Aunque CCD y CMOS comparten el principio de detección fotoeléctrica, difieren en cómo se lee y procesa la carga.

Los CCD tradicionales transfieren la carga a través del sensor hacia una etapa de lectura; históricamente destacaron por uniformidad y bajo ruido en determinadas aplicaciones. Los CMOS integran más electrónica por píxel o columna, permiten lecturas rápidas, bajo consumo y alta integración, y dominan actualmente la mayoría de cámaras de consumo y robótica.

<img height="250" alt="Estructura conceptual de un sensor de estado sólido" src="https://github.com/user-attachments/assets/07d862e6-3ed1-4e41-a2c1-36be734030dc" />

La clasificación tecnológica por sí sola no determina la calidad. Para seleccionar una cámara importan también tamaño de píxel, *full well capacity*, ruido de lectura, eficiencia cuántica, rango dinámico, resolución, velocidad, obturador y electrónica.

### 1.4.2. Global shutter y rolling shutter

En un **global shutter**, todos los píxeles representan aproximadamente el mismo intervalo temporal. En un **rolling shutter**, diferentes filas se exponen en instantes distintos. Si la cámara o la escena se mueve durante la lectura, la imagen deja de corresponder a una única pose geométrica.

Esto puede producir inclinación de objetos, deformaciones y errores en estimación de pose. Para aplicaciones de SLAM o visión de alta dinámica, el modelo temporal del sensor puede ser tan importante como la distorsión de lente.

### 1.4.3. Obtención de color y mosaico Bayer

Un fotodiodo por sí solo mide energía dentro de su sensibilidad espectral; no entrega directamente tres canales RGB independientes. Muchas cámaras de color colocan un mosaico de filtros —frecuentemente Bayer— sobre el sensor, de modo que diferentes píxeles son sensibles principalmente a rojo, verde o azul.

<img height="250" alt="Patrón de filtros de color sobre el sensor" src="https://github.com/user-attachments/assets/dafc9fde-1472-41f8-a308-801426f27749" />

El **demosaicing** estima los canales que faltan en cada posición a partir de vecinos. El resultado implica interpolación y puede introducir artefactos, especialmente en bordes finos o patrones de alta frecuencia. Esto explica por qué una imagen RGB ya procesada no siempre debe tratarse como una medida cruda del sensor.

### 1.4.4. Espacios de color

**RGB/BGR** representa la imagen mediante intensidades de primarios. Es natural para visualización y adquisición, pero no separa de forma explícita luminancia y cromaticidad.

**HSV/HSL** reorganiza el color en torno a tono, saturación y brillo. Puede facilitar segmentaciones por color porque el tono suele ser más interpretable que una condición simultánea sobre R, G y B. Sin embargo, el tono es inestable cuando la saturación es baja.

**CIELAB** intenta aproximar una geometría perceptualmente uniforme: distancias similares corresponden aproximadamente a diferencias visuales similares. Es útil para comparación de color y clustering, aunque la transformación depende del modelo de color de origen.

**YCrCb** separa una componente de luminancia de crominancias y es frecuente en vídeo y compresión.

<img height="220" alt="Representación HSV" src="https://github.com/user-attachments/assets/7d13c554-f6a6-4540-a735-e46415752052" />

> No existe un espacio "mejor" para todas las tareas. El espacio debe elegirse porque hace más simple la propiedad que se quiere medir.

### 1.4.5. Muestreo espacial

Muestrear significa representar una señal continua mediante posiciones discretas. Si la frecuencia espacial presente en la escena supera lo que la malla de píxeles puede representar, aparece **aliasing**: patrones falsos, moiré o cambios aparentes de frecuencia.

<img height="225" alt="Efecto del muestreo espacial" src="https://github.com/user-attachments/assets/90288804-42fd-42ae-b2c6-9441f9177811" />

El teorema de Nyquist proporciona una condición ideal para señales limitadas en banda, pero una escena real puede contener frecuencias arbitrariamente altas. Por eso los sistemas ópticos y filtros antialias ayudan a limitar el contenido antes del muestreo.

### 1.4.6. Cuantificación

Cuantificar significa aproximar una amplitud continua mediante un conjunto finito de niveles. La cuantificación introduce un error que puede verse como ruido bajo determinadas hipótesis. Con pocos niveles aparecen bandas visibles y se pierden gradientes suaves.

<img height="225" alt="Efecto de la cuantificación" src="https://github.com/user-attachments/assets/7a3fcee8-0a18-4458-87ef-31c6518ac9b0" />

La reducción de bits puede ser aceptable si el algoritmo necesita categorías gruesas, pero es peligrosa antes de operaciones que amplifican pequeñas diferencias, como derivadas o calibración fotométrica.

### 1.4.7. Resolución espacial, temporal y radiométrica

Una cámara no tiene una única "resolución". Conviene distinguir:

- **espacial:** número y tamaño efectivo de muestras en la imagen;
- **temporal:** frecuencia y exposición de cada frame;
- **radiométrica:** número de niveles y relación señal/ruido;
- **espectral:** bandas o longitudes de onda medidas.

Aumentar una puede perjudicar otra. Por ejemplo, elevar la frecuencia de captura reduce el tiempo disponible para exposición, lo que puede obligar a aumentar iluminación o ganancia.

### Implementación práctica prevista — sensor, Bayer, color y digitalización

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. comparar una imagen RGB/BGR con sus representaciones HSV, CIELAB y YCrCb en una escena con colores controlados
2. simular cuantificación a diferentes profundidades de bits y medir el error introducido
3. reducir resolución con y sin filtrado previo para hacer visible el aliasing
4. mostrar de forma didáctica un patrón Bayer y reconstruir conceptualmente el color mediante demosaicing
5. si se dispone de una secuencia rolling-shutter, visualizar su deformación respecto a una referencia estática o global-shutter

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- mosaico de espacios de color
- comparación de cuantificación a 8, 6, 4 y 2 bits
- ejemplo de aliasing y prefiltrado
- diagrama Bayer y resultado demosaiced

**Criterios de validación:**

- las transformaciones de color deben documentar rango y convención
- la reducción y posterior ampliación no debe presentarse como recuperación de detalle perdido

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Los sensores de estado sólido convierten fotones en carga eléctrica.

### ➡️ Siguiente lectura recomendada

Continúa con [1.5. Entrada, salida y organización de datos en OpenCV](#1-5-opencv-datos).

<a id="1-5-opencv-datos"></a>

## 1.5. Entrada, salida y organización de datos en OpenCV

Esta sección no pretende sustituir a la wiki de Programación. Su objetivo es establecer los conceptos de datos que condicionan los algoritmos de visión.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.5. Entrada, salida y organización de datos en OpenCV"]
    A --> I1["1.5.1. Imágenes estáticas"]
    A --> I2["1.5.2. Vídeo y tiempo"]
    A --> I3["1.5.3. Cámara y propiedades de captura"]
    A --> I4["1.5.4. Organización de experimentos"]
    A --> I5["Implementación práctica prevista — lectura, escritura,…"]
```

### 1.5.1. Imágenes estáticas

Al cargar una imagen debe comprobarse:

- que la ruta existe y la lectura ha sido correcta;
- número de filas, columnas y canales;
- tipo y profundidad;
- orden de canales;
- si se ha aplicado conversión implícita;
- si los metadatos de orientación han sido interpretados por la herramienta utilizada.

Guardar una imagen también puede modificar los datos. JPEG es con pérdida; PNG es sin pérdida para imágenes enteras; formatos científicos o de profundidad pueden requerir TIFF, EXR o almacenamiento específico. Nunca debería validarse un algoritmo comparando numéricamente una imagen original con una versión JPEG como si fuesen idénticas.

### 1.5.2. Vídeo y tiempo

Un vídeo añade una dimensión temporal. Los frames deben interpretarse junto con timestamps, frecuencia real de captura y posible latencia. En robótica, asumir simplemente que $`\Delta t=1/fps`$ puede ser incorrecto si se pierden frames o el reloj no es uniforme.

Además, los codecs pueden introducir compresión inter-frame. Para ciertos experimentos geométricos conviene trabajar con secuencias de imágenes o formatos que no alteren excesivamente la textura.

### 1.5.3. Cámara y propiedades de captura

Una API puede permitir solicitar resolución, FPS, exposición o ganancia, pero el dispositivo no está obligado a aceptar todos los valores. Por eso un programa robusto debe leer de vuelta las propiedades efectivamente utilizadas.

En sistemas con varias cámaras también importa la sincronización. Dos imágenes capturadas con varios milisegundos de diferencia pueden violar el modelo estéreo si la escena se mueve.

### 1.5.4. Organización de experimentos

Los ejemplos futuros del repositorio seguirán una regla común: separar **datos de entrada**, **programa**, **parámetros** y **resultados**. Un resultado visual útil para la wiki debería poder regenerarse sin editar el código manualmente.

También se documentarán las versiones de OpenCV y los parámetros relevantes. Esta disciplina es especialmente importante cuando se comparan detectores, calibraciones o algoritmos de estéreo, donde pequeñas diferencias de configuración producen resultados diferentes.

### Implementación práctica prevista — lectura, escritura, vídeo y reproducibilidad

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. leer imágenes y vídeo mostrando comprobaciones explícitas de errores y tipos
2. guardar resultados en formatos adecuados y demostrar por qué JPEG no debe usarse para datos de profundidad o máscaras exactas
3. registrar timestamps en una secuencia y calcular el intervalo real entre frames
4. consultar propiedades de cámara solicitadas y propiedades finalmente aceptadas por el dispositivo
5. crear una carpeta de resultados con parámetros y un pequeño manifiesto que permita reproducir el experimento

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- captura original y copia guardada en varios formatos
- gráfica de intervalos temporales entre frames
- tabla de propiedades de cámara
- estructura de directorios de un experimento reproducible

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Esta sección no pretende sustituir a la wiki de Programación.

### ➡️ Siguiente lectura recomendada

Continúa con [1.6. Diseño y diagnóstico de un sistema de captura](#1-6-diseno-captura).

<a id="1-6-diseno-captura"></a>

## 1.6. Diseño y diagnóstico de un sistema de captura

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.6. Diseño y diagnóstico de un sistema de captura"]
    A --> I1["1.6.1. Diseñar desde la magnitud que se quiere medir"]
    A --> I2["1.6.2. Resolución física sobre el objeto"]
    A --> I3["1.6.3. Nyquist óptico y resolución útil"]
    A --> I4["1.6.4. Profundidad de campo frente a precisión"]
    A --> I5["1.6.5. Latencia"]
    A --> I6["1.6.6. Sincronización multicámara"]
    A --> I7["1.6.7. Checklist de diagnóstico de una imagen mala"]
    A --> I8["1.6.8. Datos crudos frente a ISP"]
```


### 1.6.1. Diseñar desde la magnitud que se quiere medir

Una cámara no debería seleccionarse empezando por "cuántos megapíxeles tiene", sino por la magnitud que el sistema necesita observar. Si se quiere medir una pieza con precisión de décimas de milímetro, hay que relacionar campo de visión, distancia de trabajo, tamaño de píxel efectivo, óptica, contraste, estabilidad mecánica y error admisible. Si se quiere hacer SLAM a alta velocidad, aparecen otros criterios: rolling/global shutter, frecuencia, sincronización, campo de visión, sensibilidad y latencia.

Una especificación razonable parte de preguntas como:

- ¿qué tamaño físico mínimo debe distinguirse?;
- ¿qué rango de distancias existe?;
- ¿a qué velocidad se mueve cámara/objeto?;
- ¿qué iluminación puede controlarse?;
- ¿qué precisión temporal se necesita?;
- ¿hay varias cámaras que deban sincronizarse?;
- ¿se requiere color o bastaría luminancia?;
- ¿qué ancho de banda y coste computacional admite la plataforma?;

A partir de estas preguntas se deriva el sensor, no al revés.

### 1.6.2. Resolución física sobre el objeto

Si una dimensión horizontal de $`W`$` píxeles cubre un campo físico aproximado `$`L`$ sobre un plano, una primera estimación de escala es

```math
s\approx\frac{L}{W}\quad [\text{unidad física/píxel}].
```

Esta relación solo es aproximadamente constante sobre un plano frontal. Con perspectiva, la escala cambia con profundidad; por eso una medición precisa debe utilizar calibración y geometría, no una regla fija de mm/píxel tomada en una sola zona.

Además, para detectar una característica de tamaño $`d`$ no basta con que ocupe un único píxel. Según ruido, contraste y algoritmo pueden necesitarse varios píxeles para localizarla con estabilidad.

### 1.6.3. Nyquist óptico y resolución útil

El número nominal de píxeles no garantiza la misma cantidad de detalle resoluble. Lente, enfoque, difracción, movimiento y demosaicing limitan la MTF del sistema. Dos cámaras de 12 MP pueden producir niveles de detalle muy distintos con ópticas diferentes.

Por eso, en metrología o inspección conviene medir resolución del **sistema completo** mediante patrones o bordes, no inferirla solo del datasheet del sensor.

### 1.6.4. Profundidad de campo frente a precisión

Una gran profundidad de campo ayuda cuando objetos aparecen a diferentes distancias, pero suele requerir cerrar apertura. Eso reduce fotones y puede aumentar exposición o ganancia. Si la escena se mueve, aumentar exposición provoca blur. El diseño debe equilibrar estas variables físicamente.

### 1.6.5. Latencia

En control robótico importa cuándo se tomó la imagen, no solo cuándo llega al programa. La latencia total puede incluir:

```text
exposición -> lectura sensor -> ISP -> transporte -> buffer -> decodificación -> procesamiento
```

Una cámara a 60 FPS puede tener latencia superior a varios periodos si buffers o codecs acumulan frames. Para control visual se deben medir timestamps y latencia end-to-end.

### 1.6.6. Sincronización multicámara

En estéreo, una diferencia temporal $`\Delta t`$` sobre un objeto que se mueve a velocidad proyectada `$`v_{px}`$ produce aproximadamente un desplazamiento adicional

```math
\Delta u\approx v_{px}\Delta t.
```

Ese desplazamiento se interpreta erróneamente como disparidad y contamina profundidad. Con cámaras en movimiento, la desincronización también viola la pose relativa usada para ambas observaciones.

La sincronización hardware es preferible cuando se busca geometría precisa. Una sincronización por software puede ser suficiente para escenas lentas, pero debe evaluarse.

### 1.6.7. Checklist de diagnóstico de una imagen mala

Antes de cambiar algoritmos conviene revisar, en este orden aproximado:

1. ¿hay saturación o subexposición?;
2. ¿hay desenfoque estático?;
3. ¿hay motion blur?;
4. ¿la lente/sensor están limpios?;
5. ¿el rango dinámico es suficiente?;
6. ¿existe flicker de iluminación?;
7. ¿la compresión introduce bloques?;
8. ¿la resolución efectiva es coherente con el detalle?;
9. ¿el color/ganancia/exposición automáticos cambian entre frames?;
10. ¿los timestamps son fiables?;
11. ¿la calibración corresponde a esa resolución y foco?;
12. ¿se ha convertido correctamente BGR/RGB y rango numérico?

Este checklist evita que una pipeline de veinte filtros intente corregir un problema que debería resolverse en adquisición.

### 1.6.8. Datos crudos frente a ISP

Muchas cámaras entregan vídeo ya procesado por un Image Signal Processor. Auto white balance, denoising, sharpening o tone mapping pueden cambiar frame a frame. Para algoritmos que dependen de constancia fotométrica, esas operaciones pueden introducir variación no física.

Cuando el hardware lo permite, conviene fijar parámetros automáticos después de estabilizar la escena o trabajar con datos crudos en experimentos fotométricos. En aplicaciones generales no siempre es necesario; lo importante es saber qué procesamiento existe.

### 1.6.9. Dataset mínimo de caracterización

Antes de desarrollar una aplicación compleja, merece la pena grabar un pequeño dataset que incluya:

- escena estática con varias exposiciones;
- movimiento lento y rápido;
- zonas brillantes y oscuras;
- textura fina;
- patrón geométrico recto para observar distorsión;
- timestamps;
- parámetros de cámara.

Ese dataset permite comprobar cambios de configuración sin depender de que el mundo real sea exactamente reproducible.


### 📝 Mini resumen

- Una cámara no debería seleccionarse empezando por "cuántos megapíxeles tiene", sino por la magnitud que el sistema necesita observar.


## 📝 Mini resumen del apartado 1

- **1.1. De la escena física a la imagen digital**
- **1.2. Imagen digital, píxeles, canales y tipos de datos**
- **1.3. Iluminación, exposición y formación radiométrica**
- **1.4. Sensores, color, muestreo y cuantificación**
- **1.5. Entrada, salida y organización de datos en OpenCV**
- **1.6. Diseño y diagnóstico de un sistema de captura**

<a id="2-formacion-geometrica"></a>

# 2. Formación geométrica de la imagen

La formación geométrica de una imagen responde a una pregunta distinta de la radiometría: **dado un punto del mundo, ¿en qué píxel aparece?**. Esta relación es la base de calibración, PnP, estéreo, reconstrucción, odometría visual y SLAM.

El modelo de cámara no pretende reproducir cada detalle físico de una lente. Su función es proporcionar una transformación suficientemente precisa entre coordenadas 3D y observaciones 2D. El modelo pinhole constituye el punto de partida; después se añaden intrínsecos, distorsión y, cuando es necesario, modelos ópticos más complejos.

## Bibliografía y enlaces de interés

- [Hartley & Zisserman — *Multiple View Geometry in Computer Vision*](https://www.robots.ox.ac.uk/~vgg/hzbook/): referencia fundamental para geometría proyectiva, cámaras, homografías y geometría multivista.
- [Szeliski — *Computer Vision: Algorithms and Applications*](https://szeliski.org/Book/): tratamiento moderno y didáctico del modelo de cámara y transformaciones de imagen.
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html): API de matrices de cámara, distorsión, PnP, homografías, estéreo y triangulación.
- [Matrices de Transformación — Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n): fuente canónica del proyecto para transformaciones, frames, composición e inversión.

<a id="2-1-pinhole"></a>


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. Formación geométrica de la imagen"]
    A --> S1["2.1. Sistemas de referencia y modelo pinhole"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-pinhole" "Ir a 2.1. Sistemas de referencia y modelo…"
    A --> S2["2.2. Parámetros intrínsecos, extrínsecos y matriz de pr…"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-2-parametros-camara" "Ir a 2.2. Parámetros intrínsecos, extrínse…"
    A --> S3["2.3. Óptica real, enfoque y distorsión"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-3-optica-distorsion" "Ir a 2.3. Óptica real, enfoque y distorsión"
    A --> S4["2.4. Homografías y transformaciones proyectivas"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-4-homografias" "Ir a 2.4. Homografías y transformaciones p…"
    A --> S5["2.5. Convenciones y modelos de cámara en una pipeline r…"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-5-convenciones-modelos" "Ir a 2.5. Convenciones y modelos de cámara…"
```

<a id="2-1-sistemas-de-referencia-y-modelo-pinhole"></a>

## 2.1. Sistemas de referencia y modelo pinhole

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.1. Sistemas de referencia y modelo pinhole"]
    A --> I1["2.1.1. Del mundo a la cámara"]
    A --> I2["2.1.2. Centro óptico y plano imagen"]
    A --> I3["2.1.3. Plano imagen real y plano virtual"]
    A --> I4["2.1.4. El rayo de retroproyección"]
    A --> I5["2.1.5. Puntos detrás de la cámara y dominio válido"]
    A --> I6["2.1.6. Campo de visión"]
    A --> I7["2.1.7. Escala proyectiva y coordenadas homogéneas"]
    A --> I8["Interpretación geométrica"]
```


### 2.1.1. Del mundo a la cámara

Un punto 3D no tiene coordenadas absolutas: sus coordenadas dependen del sistema de referencia. Sea

```math
\mathbf{P}_w=\begin{bmatrix}X_w&Y_w&Z_w\end{bmatrix}^T
```

un punto expresado en el frame del mundo. Para proyectarlo necesitamos sus coordenadas en el frame de la cámara:

```math
\mathbf{P}_c=\begin{bmatrix}X_c&Y_c&Z_c\end{bmatrix}^T.
```

La relación entre ambos frames es rígida:

```math
\mathbf{P}_c=R\mathbf{P}_w+\mathbf{t}.
```

La notación exacta depende de qué transformación se esté representando. En esta wiki se especificará siempre si $`R,\mathbf t`$ transforman **mundo → cámara** o **cámara → mundo**, porque invertir esa convención cambia el significado de la traslación.

Para el desarrollo algebraico de matrices homogéneas, composición e inversión debe consultarse la hoja de [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n).

<img width="900" alt="Transformación entre sistema del mundo, cámara y plano imagen" src="https://github.com/user-attachments/assets/205f767d-af5d-4930-856b-94f3ff71efa1" />

### 2.1.2. Centro óptico y plano imagen

El modelo pinhole idealiza la cámara como un punto —el centro óptico— por el que pasan todos los rayos que forman la imagen. Si el plano imagen se coloca a distancia focal $`f`$ frente al centro óptico en una construcción virtual, un punto

```math
\mathbf P_c=(X_c,Y_c,Z_c)
```

se proyecta en coordenadas métricas del plano normalizado como

```math
x=\frac{X_c}{Z_c}, \qquad y=\frac{Y_c}{Z_c}.
```

Si se conserva explícitamente la focal en unidades métricas,

```math
x_s=f\frac{X_c}{Z_c}, \qquad y_s=f\frac{Y_c}{Z_c}.
```

<img width="700" alt="Modelo pinhole y proyección de un punto 3D" src="https://github.com/user-attachments/assets/23a08aaf-d2bd-4923-93a0-3004f014b2ef" />

La división por $`Z_c`$ es la esencia de la perspectiva. Objetos más alejados producen proyecciones más pequeñas aunque tengan el mismo tamaño físico. La transformación es no lineal en coordenadas euclídeas por esa división, pero se expresa linealmente hasta escala en coordenadas homogéneas.

### 2.1.3. Plano imagen real y plano virtual

En una cámara estenopeica física el plano de formación puede imaginarse detrás del orificio y la imagen aparece invertida. Para evitar signos innecesarios, visión por computador suele utilizar un plano virtual delante del centro óptico. Ambos modelos describen la misma geometría proyectiva si se mantiene una convención coherente.

<img width="700" alt="Plano imagen real y plano virtual en el modelo pinhole" src="https://github.com/user-attachments/assets/773873e7-49fa-4a38-a3eb-c519aa341405" />

### 2.1.4. El rayo de retroproyección

La proyección 3D→2D pierde una dimensión. Si conocemos $`(x,y)`$ normalizado, no conocemos un punto 3D único, sino un rayo:

```math
\lambda\begin{bmatrix}x\\y\\1\end{bmatrix}, \qquad \lambda>0.
```

La variable $`\lambda`$ representa profundidad. Este hecho conecta directamente el modelo de cámara con estéreo: una segunda vista introduce otra restricción y permite calcular la intersección —o mejor aproximación— entre rayos.

### 2.1.5. Puntos detrás de la cámara y dominio válido

El modelo algebraico puede producir coordenadas para $`Z_c<0`$`, pero esos puntos se encuentran detrás del plano de observación y no son físicamente visibles por una cámara pinhole orientada hacia `$`+Z`$. En triangulación y PnP aparece por ello la **restricción de quiralidad**: una solución geométrica válida debe situar los puntos observados delante de las cámaras correspondientes.

### 2.1.6. Campo de visión

La focal y el tamaño del sensor determinan el campo de visión. Para una dimensión del sensor $`S`$` y focal `$`f`$:

```math
\mathrm{FOV}=2\arctan\left(\frac{S}{2f}\right).
```

Una focal larga produce un campo estrecho y mayor aumento aparente; una focal corta produce un campo amplio. En píxeles, el mismo concepto se expresa mediante $`f_x,f_y`$ y la resolución. El campo de visión no debe confundirse con resolución: una cámara puede tener muchos píxeles y un campo muy estrecho.

### 2.1.7. Escala proyectiva y coordenadas homogéneas

En coordenadas homogéneas, vectores no nulos proporcionales representan el mismo punto proyectivo:

```math
\begin{bmatrix}u\\v\\1\end{bmatrix}
\sim
\begin{bmatrix}\lambda u\\\lambda v\\\lambda\end{bmatrix}.
```

El símbolo $`\sim`$ indica igualdad hasta escala. Esta propiedad permite escribir la proyección mediante matrices, pero obliga a recordar que el tercer componente debe normalizarse para volver a coordenadas euclídeas.

### Interpretación geométrica

El modelo pinhole puede resumirse en tres ideas:

1. transformar el punto al frame de cámara;
2. dividir sus coordenadas laterales por la profundidad;
3. convertir el plano normalizado a coordenadas de píxel.

Cada etapa tiene una interpretación y unos parámetros distintos. Separarlas ayuda a diagnosticar errores de calibración y a comprender qué parte de la ecuación cambia al recortar, escalar o mover la cámara.

### Implementación práctica prevista — proyección pinhole y rayos de retroproyección

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. definir varios puntos 3D en el frame de cámara y proyectarlos manualmente con las ecuaciones pinhole
2. visualizar cómo cambia la proyección cuando se modifica únicamente la profundidad
3. retroproyectar píxeles a rayos 3D normalizados y mostrar que un solo píxel no fija la profundidad
4. rechazar o marcar puntos con profundidad negativa o prácticamente nula
5. comparar la implementación algebraica manual con las funciones equivalentes de OpenCV cuando corresponda

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- diagrama 3D de cámara, rayos y plano imagen
- gráfica tamaño aparente frente a profundidad
- tabla de puntos 3D y píxeles proyectados
- visualización de rayos de retroproyección para una rejilla de píxeles

**Criterios de validación:**

- la proyección manual y la matricial deben coincidir numéricamente
- un punto escalado sobre el mismo rayo debe mantener el mismo píxel ideal

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Un punto 3D no tiene coordenadas absolutas: sus coordenadas dependen del sistema de referencia.

### ➡️ Siguiente lectura recomendada

Continúa con [2.2. Parámetros intrínsecos, extrínsecos y matriz de proyección](#2-2-parametros-camara).

<a id="2-2-parametros-camara"></a>

## 2.2. Parámetros intrínsecos, extrínsecos y matriz de proyección

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.2. Parámetros intrínsecos, extrínsecos y matriz de pr…"]
    A --> I1["2.2.1. Parámetros extrínsecos"]
    A --> I2["2.2.2. Coordenadas normalizadas"]
    A --> I3["2.2.3. Matriz intrínseca"]
    A --> I4["2.2.4. Punto principal"]
    A --> I5["2.2.5. Matriz de proyección"]
    A --> I6["2.2.6. Qué cambia al redimensionar o recortar"]
    A --> I7["2.2.7. Pirámides de imagen y calibración"]
    A --> I8["2.2.8. Matrices de cámara para fisheye y otros modelos"]
```


### 2.2.1. Parámetros extrínsecos

Los extrínsecos describen la pose del mundo respecto a la cámara —o viceversa según convenio—. En la formulación mundo→cámara:

```math
\mathbf P_c = R\mathbf P_w+\mathbf t.
```

$`R\in SO(3)`$ es una rotación válida, por lo que

```math
R^TR=I, \qquad \det(R)=1.
```

La traslación $`\mathbf t`$` no debe interpretarse automáticamente como "posición de la cámara en el mundo". Si `$`R,\mathbf t`$ transforman mundo→cámara, el centro de cámara en coordenadas del mundo es

```math
\mathbf C_w=-R^T\mathbf t.
```

Esta distinción es una de las fuentes más comunes de signos incorrectos en reconstrucción y SLAM.

### 2.2.2. Coordenadas normalizadas

Tras transformar un punto al frame de cámara se proyecta al plano $`Z=1`$:

```math
x_n=\frac{X_c}{Z_c}, \qquad y_n=\frac{Y_c}{Z_c}.
```

Las coordenadas normalizadas son independientes de la resolución de imagen y separan la geometría pinhole de los parámetros del sensor. También son el espacio natural donde se aplican muchos modelos de distorsión.

### 2.2.3. Matriz intrínseca

La matriz intrínseca convierte coordenadas normalizadas en coordenadas de píxel:

```math
K=
\begin{bmatrix}
f_x & s & c_x\\
0   & f_y & c_y\\
0   & 0   & 1
\end{bmatrix}.
```

Sus parámetros son:

- $`f_x,f_y`$: focal efectiva expresada en píxeles;
- $`(c_x,c_y)`$: punto principal;
- $`s`$: *skew* entre ejes, normalmente cero en cámaras modernas.

La focal en píxeles incorpora tanto la focal física como el tamaño de píxel. Si $`f`$` está en milímetros y el tamaño de píxel horizontal es `$`p_x`$ mm/píxel, entonces aproximadamente

```math
f_x=\frac{f}{p_x}.
```

### 2.2.4. Punto principal

El punto principal es la intersección del eje óptico con el plano imagen en el modelo ideal. Suele estar cerca del centro de la imagen, pero no debe imponerse exactamente en el centro salvo que exista una razón. Un montaje imperfecto, recortes del sensor o procesamiento interno pueden desplazarlo.

### 2.2.5. Matriz de proyección

Combinando intrínsecos y extrínsecos:

```math
\lambda\tilde{\mathbf p}=K[R\mid\mathbf t]\tilde{\mathbf P}_w.
```

La matriz

```math
P=K[R\mid\mathbf t]
```

es una matriz $`3\times4`$ de proyección. Contiene la transformación rígida y la conversión a píxeles, pero **no** incluye en general la distorsión no lineal de lente.

<img width="950" alt="Descomposición conceptual de la matriz de proyección" src="https://github.com/user-attachments/assets/54ab5116-1c12-4796-9d1f-f41b64731d0f" />

### 2.2.6. Qué cambia al redimensionar o recortar

Si se redimensiona una imagen, $`f_x,f_y,c_x,c_y`$ deben escalarse. Si se recorta una ROI sin escalar, focales permanecen iguales pero el punto principal cambia respecto al nuevo origen:

```math
c'_x=c_x-x_0, \qquad c'_y=c_y-y_0.
```

Esta regla es fundamental en pipelines que detectan features sobre imágenes reducidas o procesan solo regiones.

### 2.2.7. Pirámides de imagen y calibración

Una pirámide de escala contiene varias resoluciones de la misma imagen. Cada nivel posee una matriz intrínseca equivalente escalada. Algunos algoritmos gestionan esta relación internamente; si se implementan ecuaciones manuales, debe utilizarse la calibración correspondiente al nivel actual.

### 2.2.8. Matrices de cámara para fisheye y otros modelos

La matriz $`K`$ sigue siendo útil en modelos gran angular, pero la relación entre coordenadas normalizadas y píxel deja de estar descrita únicamente por la proyección pinhole más distorsión radial simple. OpenCV proporciona un módulo específico `fisheye` con ecuaciones y parámetros diferentes.

> **Criterio de modelado:** no añadir parámetros por costumbre. Debe usarse el modelo más simple capaz de explicar los residuos de calibración sin sobreajustar los datos.

### Implementación práctica prevista — matriz intrínseca, extrínsecos y transformaciones de resolución

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. construir una matriz K a partir de parámetros configurables y proyectar una nube sintética de puntos
2. aplicar una pose R,t y distinguir explícitamente la transformación mundo→cámara de la pose cámara→mundo
3. redimensionar y recortar una imagen simulando el cambio correspondiente en K
4. demostrar el efecto de modificar focal y punto principal por separado
5. comparar coordenadas normalizadas, métricas y de píxel en una misma observación

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- rejilla 3D proyectada para varias focales
- esquema de pose y centro de cámara
- comparación antes/después de redimensionar y recortar
- tabla con K original y matrices adaptadas

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Los extrínsecos describen la pose del mundo respecto a la cámara —o viceversa según convenio—.

### ➡️ Siguiente lectura recomendada

Continúa con [2.3. Óptica real, enfoque y distorsión](#2-3-optica-distorsion).

<a id="2-3-optica-distorsion"></a>

## 2.3. Óptica real, enfoque y distorsión

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.3. Óptica real, enfoque y distorsión"]
    A --> I1["2.3.1. Modelo de lente delgada"]
    A --> I2["2.3.2. Apertura y profundidad de campo"]
    A --> I3["2.3.3. Distorsión radial"]
    A --> I4["2.3.4. Distorsión tangencial"]
    A --> I5["2.3.5. Distorsión no es homografía"]
    A --> I6["2.3.6. Undistort y remapeo"]
    A --> I7["2.3.7. Fisheye"]
    A --> I8["Implementación práctica prevista — distorsión, correcci…"]
```


### 2.3.1. Modelo de lente delgada

El pinhole ignora el hecho de que una cámara real necesita captar suficiente luz. Las lentes permiten concentrar rayos y formar una imagen con una apertura mucho mayor. Una aproximación clásica es la lente delgada:

```math
\frac{1}{f}=\frac{1}{z_o}+\frac{1}{z_i},
```

con $`f`$` focal, `$`z_o`$` distancia al objeto y `$`z_i`$ distancia al plano imagen. La ecuación explica por qué el plano de enfoque depende de la distancia al objeto.

En visión geométrica suele simplificarse el sistema a una cámara central, pero fenómenos como profundidad de campo, desenfoque o aberraciones pueden afectar a la calidad de features y bordes.

### 2.3.2. Apertura y profundidad de campo

Reducir la apertura aumenta la profundidad de campo, pero reduce la luz disponible y puede exigir mayor exposición o iluminación. Una apertura excesivamente pequeña también puede introducir difracción. El ajuste óptico es, por tanto, un compromiso entre nitidez, luz y rango de distancias enfocadas.

### 2.3.3. Distorsión radial

Una lente real desvía los rayos respecto al pinhole ideal. Un modelo habitual expresa coordenadas normalizadas distorsionadas mediante el radio

```math
r^2=x^2+y^2.
```

La distorsión radial puede aproximarse como

```math
x_d=x(1+k_1r^2+k_2r^4+k_3r^6+\cdots),
```

```math
y_d=y(1+k_1r^2+k_2r^4+k_3r^6+\cdots).
```

Los coeficientes $`k_i`$ controlan la deformación. En **barril** las líneas rectas se curvan hacia fuera; en **cojín** se curvan en sentido contrario.

<img width="500" alt="Distorsión radial observada sobre la imagen" src="https://github.com/user-attachments/assets/f7d789bc-af33-4a74-9703-7e6b69b48ad9" />

<img width="450" alt="Ejemplo de distorsión de cojín" src="https://github.com/user-attachments/assets/e5346803-11e9-4447-b238-0b3e8161926b" />

### 2.3.4. Distorsión tangencial

Si los elementos ópticos no están perfectamente alineados, puede aparecer distorsión tangencial. Un modelo común incluye parámetros $`p_1,p_2`$:

```math
x_d=x_r+2p_1xy+p_2(r^2+2x^2),
```

```math
y_d=y_r+p_1(r^2+2y^2)+2p_2xy,
```

siendo $`(x_r,y_r)`$ las coordenadas tras aplicar la parte radial.

### 2.3.5. Distorsión no es homografía

Una homografía es una transformación proyectiva 2D representable por una matriz $`3\times3`$ hasta escala. La distorsión radial depende de la distancia al centro y es no lineal en las coordenadas. Por eso no se puede "corregir la lente" mediante una homografía general.

Este punto es importante porque ambas transformaciones pueden curvar o desplazar estructuras visualmente, pero matemáticamente pertenecen a modelos diferentes.

### 2.3.6. Undistort y remapeo

Corregir distorsión significa construir una nueva imagen en la que cada píxel se obtiene muestreando otra posición de la imagen original. El proceso requiere interpolación y puede dejar zonas sin información o recortar campo de visión.

No existe una corrección gratuita: al rectificar la geometría se redistribuye la información disponible. Por eso OpenCV permite elegir compromisos entre mantener todos los píxeles y recortar regiones inválidas.

### 2.3.7. Fisheye

Las lentes fisheye buscan campos de visión muy amplios y no deberían forzarse a un modelo pinhole con muchos coeficientes si el modelo deja de representar adecuadamente la proyección. Modelos equidistantes y otras proyecciones angulares describen mejor su geometría.

En robótica, fisheye es atractivo porque aumenta solapamiento visual y reduce pérdidas de features durante giros, pero exige calibración y proyección coherentes en toda la pipeline.

### Implementación práctica prevista — distorsión, corrección y comparación de modelos ópticos

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. partir de una rejilla ideal y aplicar artificialmente varios coeficientes radiales y tangenciales
2. mostrar por separado barril, cojín y tangencial para relacionar cada parámetro con su efecto visual
3. corregir una imagen calibrada y visualizar las regiones válidas e inválidas introducidas por el remapeo
4. comparar el modelo pinhole clásico con el módulo fisheye sobre datos apropiados
5. medir cómo una corrección incorrecta afecta a la rectitud de líneas y al error de reproyección

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- rejillas ideal, distorsionada y corregida
- superposición de líneas antes/después
- mapa de desplazamiento de píxeles
- comparación de campo de visión conservado

**Criterios de validación:**

- una imagen sintética distorsionada con parámetros conocidos debe poder recuperarse aproximadamente
- la corrección no debe evaluarse solo visualmente: se utilizarán errores geométricos sobre puntos o líneas

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- El pinhole ignora el hecho de que una cámara real necesita captar suficiente luz.

### ➡️ Siguiente lectura recomendada

Continúa con [2.4. Homografías y transformaciones proyectivas](#2-4-homografias).

<a id="2-4-homografias"></a>

## 2.4. Homografías y transformaciones proyectivas

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.4. Homografías y transformaciones proyectivas"]
    A --> I1["2.4.1. Homografía entre planos"]
    A --> I2["2.4.2. Transformaciones como casos particulares"]
    A --> I3["2.4.3. DLT para estimar H"]
    A --> I4["2.4.4. Configuraciones degeneradas"]
    A --> I5["2.4.5. Homografía inducida por un plano"]
    A --> I6["2.4.6. Rectificación de perspectiva"]
    A --> I7["2.4.7. Homografía de rectas"]
    A --> I8["2.4.8. Puntos en el infinito"]
```


### 2.4.1. Homografía entre planos

Una homografía transforma puntos de un plano proyectivo en otro:

```math
\tilde{\mathbf x}' \sim H\tilde{\mathbf x},
```

con $`H\in\mathbb{R}^{3\times3}`$ no singular y definida hasta escala. Tiene ocho grados de libertad.

La homografía aparece de forma natural cuando:

- la escena observada es plana;
- la cámara rota alrededor de su centro óptico;
- se relacionan dos planos imagen bajo ciertas condiciones;
- se desea rectificar una superficie plana o construir un mosaico.

No existe una homografía global que relacione dos vistas generales de una escena 3D con traslación de cámara. En ese caso la disparidad depende de la profundidad.

### 2.4.2. Transformaciones como casos particulares

Traslación, rotación 2D, similitud y transformación afín pueden interpretarse como subconjuntos con restricciones adicionales. La homografía es más general y permite convergencia de paralelas, pero esa flexibilidad implica también que necesita más datos y puede deformar con facilidad una imagen si las correspondencias son malas.

### 2.4.3. DLT para estimar H

Cada correspondencia puntual proporciona dos ecuaciones lineales en los elementos de $`H`$. Con cuatro correspondencias no degeneradas existe información mínima para estimar una homografía hasta escala. En práctica se utilizan más puntos y se resuelve por mínimos cuadrados/SVD.

Sin normalización, el sistema puede estar mal condicionado porque las coordenadas de píxel tienen magnitudes y escalas distintas. La normalización de Hartley centra y escala los puntos antes de construir el sistema, mejorando estabilidad numérica.

### 2.4.4. Configuraciones degeneradas

Cuatro puntos no bastan si están en una configuración degenerada, por ejemplo todos colineales. Además, si las correspondencias contienen outliers, una estimación de mínimos cuadrados puede quedar completamente sesgada. Por eso las homografías de visión real suelen estimarse con RANSAC u otro método robusto.

### 2.4.5. Homografía inducida por un plano

Si dos cámaras observan un plano, las proyecciones de los puntos de ese plano están relacionadas por una homografía que depende de intrínsecos, pose relativa y ecuación del plano. Los puntos fuera del plano no siguen exactamente esa transformación.

Esta propiedad se utiliza para separar movimiento de cámara y parallax, estimar pose respecto a marcadores planos o rectificar documentos.

### 2.4.6. Rectificación de perspectiva

Si se conocen cuatro esquinas de una superficie plana, puede definirse una homografía que transforme ese cuadrilátero en un rectángulo. El resultado permite medir o procesar la superficie en una vista frontal virtual.

### 2.4.7. Homografía de rectas

Las rectas también se transforman. Si los puntos obedecen

```math
\mathbf x'\sim H\mathbf x,
```

las rectas obedecen

```math
\mathbf l'\sim H^{-T}\mathbf l.
```

Esta dualidad es útil en geometría proyectiva y recuerda que puntos y líneas deben transformarse con reglas diferentes.

### 2.4.8. Puntos en el infinito

En coordenadas proyectivas, una dirección del plano puede representarse mediante un punto con último componente cero. Las homografías permiten razonar sobre líneas de fuga y puntos de fuga, conceptos importantes para calibración basada en estructura arquitectónica y rectificación.

### 2.4.9. Homografía frente a matriz fundamental

Una homografía relaciona directamente puntos cuando existe una relación planar. La matriz fundamental, en cambio, relaciona un punto con una **línea epipolar** en una segunda imagen para escenas 3D generales. Confundir ambos modelos puede producir estimaciones incorrectas de movimiento.

### Implementación práctica prevista — homografía, rectificación planar y mosaico

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. seleccionar correspondencias sobre un objeto plano y estimar H con y sin normalización
2. rectificar el plano a una vista frontal virtual
3. inyectar correspondencias erróneas y comparar una estimación directa con RANSAC
4. comprobar el error de transferencia de los puntos usados y de puntos de validación independientes
5. mostrar un caso no plano donde una única homografía no puede alinear simultáneamente objetos a distintas profundidades

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- imagen original con correspondencias
- plano rectificado
- inliers y outliers de RANSAC
- mosaico o warp entre dos vistas
- ejemplo de parallax residual en una escena 3D

**Criterios de validación:**

- H debe ser no singular y normalizada de forma consistente
- el error debe evaluarse fuera del conjunto mínimo utilizado para estimar cuando sea posible
- se documentará explícitamente si la validez del modelo depende de planitud o rotación pura

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Una homografía transforma puntos de un plano proyectivo en otro:

### ➡️ Siguiente lectura recomendada

Continúa con [2.5. Convenciones y modelos de cámara en una pipeline real](#2-5-convenciones-modelos).

<a id="2-5-convenciones-modelos"></a>

## 2.5. Convenciones y modelos de cámara en una pipeline real

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.5. Convenciones y modelos de cámara en una pipeline r…"]
    A --> I1["2.5.1. Documentar frames explícitamente"]
    A --> I2["2.5.2. Frame óptico y frames robóticos"]
    A --> I3["2.5.3. Convención de píxel"]
    A --> I4["2.5.4. Distorsionar o desdistorsionar puntos"]
    A --> I5["2.5.5. Nueva matriz de cámara"]
    A --> I6["2.5.6. Normalized coordinates en APIs"]
    A --> I7["2.5.7. Pinhole, fisheye y omnidireccional"]
    A --> I8["2.5.8. Modelo temporal de cámara"]
```


### 2.5.1. Documentar frames explícitamente

La mayoría de errores graves en geometría no proceden de SVD ni de RANSAC, sino de multiplicar transformaciones en el orden incorrecto. Una convención recomendable es etiquetar cada transformación con origen y destino:

```math
{}^{c}T_w
```

para indicar que transforma coordenadas del mundo a cámara. Entonces

```math
{}^{c}p={}^cT_w\,{}^wp.
```

Aunque OpenCV use `R` y `t`, el código futuro deberá nombrar las variables de forma que su dirección sea inequívoca.

### 2.5.2. Frame óptico y frames robóticos

En visión es común $`x`$` hacia la derecha, `$`y`$` hacia abajo y `$`z`$` hacia delante. En robótica pueden utilizarse otras convenciones —por ejemplo `$`x`$` hacia delante, `$`y`$` izquierda, `$`z`$ arriba—. Integrar cámara y robot exige una transformación fija entre frame óptico y frame mecánico.

No se explicará TF/ROS 2 aquí, pero los ejemplos que usen simulación deberán expresar claramente en qué frame están los datos.

### 2.5.3. Convención de píxel

Hay que fijar si las coordenadas representan centros de píxel y qué origen se usa. En la práctica de OpenCV, puntos 2D se expresan en coordenadas continuas compatibles con centros subpíxel. Mezclar índices enteros de matriz con coordenadas geométricas puede introducir offsets de medio píxel en derivaciones teóricas, aunque muchas APIs abstraigan ese detalle.

### 2.5.4. Distorsionar o desdistorsionar puntos

Hay dos estrategias válidas:

- corregir toda la imagen y después detectar features;
- detectar en imagen original y convertir únicamente coordenadas de puntos al modelo ideal.

La segunda evita remuestrear toda la textura y puede ser más eficiente; la primera simplifica visualización y algoritmos que esperan geometría pinhole. Se elegirá según pipeline.

### 2.5.5. Nueva matriz de cámara

Al corregir distorsión puede definirse una nueva $`K'`$ que cambie focal y punto principal virtuales. Si después se utiliza PnP o triangulación sobre la imagen corregida, debe emplearse la matriz asociada a esa imagen, no necesariamente la K original.

### 2.5.6. Normalized coordinates en APIs

Algunas funciones esperan píxeles + K; otras pueden trabajar con puntos ya normalizados y una matriz identidad. Ambas opciones son equivalentes si la conversión y distorsión se manejan correctamente. El código debe evitar aplicar $`K^{-1}`$ dos veces o corregir distorsión duplicada.

### 2.5.7. Pinhole, fisheye y omnidireccional

La selección del modelo debe basarse en campo de visión y residuos. Un pinhole con coeficientes radiales puede ser excelente para una cámara normal; un fisheye extremo necesita una proyección angular. Sobreparametrizar un pinhole para forzar el borde de 180° puede producir parámetros sin interpretación estable.

### 2.5.8. Modelo temporal de cámara

La cámara central pinhole supone que todos los rayos corresponden a la misma pose. Rolling shutter rompe esta hipótesis: cada fila puede tener una pose ligeramente distinta. Para movimientos rápidos, el modelo completo sería

```math
p(y)=\pi(T(t_0+y\Delta t),P),
```

donde la pose depende del tiempo de lectura de la fila. OpenCV básico no modela normalmente este efecto en sus funciones de calibración estándar.

### 2.5.9. Modelo radiométrico y geometría

La geometría idealmente es independiente de brillo, pero el punto 2D se detecta usando intensidades. Cambiar exposición altera precisión de corners; blur altera posición aparente; chromatic aberration puede desplazar bordes por canal. Por eso "calibración geométrica" sigue dependiendo de calidad fotométrica.

### 2.5.10. Regla de consistencia

Toda pipeline geométrica debería poder responder, para cualquier conjunto de puntos:

- ¿están distorsionados o idealizados?;
- ¿están en píxeles o coordenadas normalizadas?;
- ¿qué K corresponde?;
- ¿qué resolución?;
- ¿en qué frame está el 3D?;
- ¿qué transformación se aplica y en qué dirección?;

Si alguna respuesta no está clara, el error suele aparecer más adelante como "pose rara" o "nube deformada".


### 📝 Mini resumen

- La mayoría de errores graves en geometría no proceden de SVD ni de RANSAC, sino de multiplicar transformaciones en el orden incorrecto.


## 📝 Mini resumen del apartado 2

- **2.1. Sistemas de referencia y modelo pinhole**
- **2.2. Parámetros intrínsecos, extrínsecos y matriz de proyección**
- **2.3. Óptica real, enfoque y distorsión**
- **2.4. Homografías y transformaciones proyectivas**
- **2.5. Convenciones y modelos de cámara en una pipeline real**

<a id="3-calibracion-pose"></a>

# 3. Calibración y estimación de pose

Calibrar una cámara significa estimar los parámetros que permiten relacionar observaciones de píxel con geometría. La calibración no es un trámite previo que se realiza una vez y se olvida: condiciona directamente la precisión de PnP, estéreo, triangulación, reconstrucción y SLAM.

Una buena calibración requiere tres cosas simultáneas: un modelo adecuado, datos informativos y una validación que detecte errores. Obtener un RMS pequeño sin revisar la geometría de los datos no garantiza una calibración útil.

## Bibliografía y enlaces de interés

- [Zhengyou Zhang — *A Flexible New Technique for Camera Calibration*](https://www.microsoft.com/en-us/research/publication/a-flexible-new-technique-for-camera-calibration/): referencia clásica del método planar utilizado por OpenCV.
- [OpenCV — Camera Calibration](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html): introducción práctica a calibración y distorsión.
- [OpenCV calib3d](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html): funciones de calibración, PnP, estéreo y geometría 3D.
- [Hartley & Zisserman — Multiple View Geometry](https://www.robots.ox.ac.uk/~vgg/hzbook/): tratamiento geométrico y numérico de cámaras y estimación.

<a id="3-1-que-es-calibrar"></a>


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Calibración y estimación de pose"]
    A --> S1["3.1. Qué se estima al calibrar una cámara"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#3-1-que-es-calibrar" "Ir a 3.1. Qué se estima al calibrar una cá…"
    A --> S2["3.2. Patrones, observaciones y error de reproyección"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#3-2-datos-calibracion" "Ir a 3.2. Patrones, observaciones y error…"
    A --> S3["3.3. DLT, método de Zhang y refinamiento no lineal"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#3-3-dlt-zhang" "Ir a 3.3. DLT, método de Zhang y refinamie…"
    A --> S4["3.4. Validación, incertidumbre y calibración práctica"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#3-4-validacion-calibracion" "Ir a 3.4. Validación, incertidumbre y cali…"
    A --> S5["3.5. PnP y estimación de la pose de cámara"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#3-5-pnp" "Ir a 3.5. PnP y estimación de la pose de c…"
    A --> S6["3.6. Calibración estéreo y sistemas multicámara"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#3-6-multicamara" "Ir a 3.6. Calibración estéreo y sistemas m…"
```

<a id="3-1-que-se-estima-al-calibrar-una-camara"></a>

## 3.1. Qué se estima al calibrar una cámara

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.1. Qué se estima al calibrar una cámara"]
    A --> I1["3.1.1. Intrínsecos, distorsión y extrínsecos por vista"]
    A --> I2["3.1.2. Modelo de observación"]
    A --> I3["3.1.3. Calibración métrica y escala"]
    A --> I4["3.1.4. Qué no puede compensar una calibración"]
    A --> I5["3.1.5. Parámetros fijos y parámetros libres"]
```


### 3.1.1. Intrínsecos, distorsión y extrínsecos por vista

En una calibración monocular típica se estiman:

- parámetros intrínsecos compartidos por todas las imágenes, como $`f_x,f_y,c_x,c_y`$;
- coeficientes de distorsión compartidos por todas las imágenes;
- una pose distinta $`(R_i,t_i)`$ del patrón respecto a la cámara para cada captura.

Es importante separar estos grupos. Los extrínsecos de las imágenes de calibración no son una propiedad permanente de la cámara; describen dónde estaba el patrón en cada fotografía. Los intrínsecos sí caracterizan la geometría interna mientras no cambien enfoque, zoom, resolución efectiva o configuración relevante.

### 3.1.2. Modelo de observación

Para un punto conocido $`\mathbf P_j`$` del patrón y una vista `$`i`$, el modelo ideal predice un píxel

```math
\hat{\mathbf p}_{ij}=\pi(K,\boldsymbol\kappa,R_i,t_i,\mathbf P_j),
```

siendo $`\boldsymbol\kappa`$` los coeficientes de distorsión y `$`\pi`$ la función completa de proyección.

La calibración busca parámetros que hagan las predicciones cercanas a las observaciones detectadas $`\mathbf p_{ij}`$.

### 3.1.3. Calibración métrica y escala

Si las coordenadas del patrón están expresadas en milímetros, las traslaciones estimadas tendrán esa misma unidad. Si solo se usa una cuadrícula abstracta con separación 1, las traslaciones quedarán expresadas en "unidades de cuadrícula". Los intrínsecos en píxeles no dependen de esa escala, pero las poses métricas sí.

### 3.1.4. Qué no puede compensar una calibración

Una calibración geométrica no corrige:

- desenfoque;
- motion blur;
- rolling shutter no modelado;
- cambios de focal entre capturas;
- sincronización deficiente entre cámaras;
- deformación física del patrón;
- errores sistemáticos en la detección de esquinas.

Si los datos violan el modelo, el optimizador intentará repartir el error entre parámetros y puede producir números plausibles pero físicamente sesgados.

### 3.1.5. Parámetros fijos y parámetros libres

Los algoritmos de calibración permiten fijar relaciones como aspect ratio, punto principal o determinados coeficientes. Fijar parámetros reduce grados de libertad y puede estabilizar la estimación, pero solo si la restricción es verdadera. Fijar incorrectamente el punto principal o forzar una distorsión insuficiente puede aumentar errores sistemáticos.

> **Regla práctica:** liberar parámetros porque "el algoritmo puede estimarlos" no siempre es mejor. Cada parámetro adicional necesita datos capaces de observarlo.


### 📝 Mini resumen

- En una calibración monocular típica se estiman:

### ➡️ Siguiente lectura recomendada

Continúa con [3.2. Patrones, observaciones y error de reproyección](#3-2-datos-calibracion).

<a id="3-2-datos-calibracion"></a>

## 3.2. Patrones, observaciones y error de reproyección

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.2. Patrones, observaciones y error de reproyección"]
    A --> I1["3.2.1. Patrones de calibración"]
    A --> I2["3.2.2. Cobertura de la imagen"]
    A --> I3["3.2.3. Precisión subpíxel"]
    A --> I4["3.2.4. Error de reproyección"]
    A --> I5["3.2.5. Visualizar residuos"]
    A --> I6["3.2.6. Separar calibración y validación"]
    A --> I7["3.2.7. Tamaño físico del patrón"]
    A --> I8["Implementación práctica prevista — dataset de calibraci…"]
```


### 3.2.1. Patrones de calibración

Los patrones más habituales son:

- tablero de ajedrez;
- círculos simétricos o asimétricos;
- ChArUco, que combina marcadores ArUco con esquinas de tablero;
- dianas especializadas para cámaras gran angular o calibración industrial.

Un patrón planar es cómodo porque puede imprimirse y medirse fácilmente. El método de Zhang explota precisamente el hecho de que todos los puntos pertenezcan a un plano conocido.

<img width="760" alt="Patrón de calibración planar observado desde distintas poses" src="https://github.com/user-attachments/assets/603e633d-b949-40a3-a1ad-8595c5404a6f" />

### 3.2.2. Cobertura de la imagen

Capturar muchas imágenes casi idénticas aporta menos información que capturar menos imágenes con poses variadas. Para estimar bien intrínsecos y distorsión conviene que el patrón:

- ocupe distintas zonas de la imagen, incluidas esquinas;
- aparezca con inclinaciones variadas;
- cambie de distancia;
- conserve esquinas bien enfocadas;
- no esté tan lejos que la detección tenga gran error de subpíxel.

<img width="700" alt="Esquinas detectadas en un patrón de calibración" src="https://github.com/user-attachments/assets/0befb038-2df5-4d3c-b25b-38690bdd97c3" />

Si todas las observaciones se concentran en el centro, los coeficientes de distorsión periférica quedan débilmente observados.

### 3.2.3. Precisión subpíxel

Una esquina digital no suele caer exactamente en el centro de un píxel. Refinar la detección a precisión subpíxel reduce ruido de medida y mejora calibración. Sin embargo, "subpíxel" no significa precisión física arbitraria: el límite real depende de contraste, desenfoque, ruido, modelo de patrón y condiciones ópticas.

### 3.2.4. Error de reproyección

Para cada correspondencia se define el residuo

```math
\mathbf r_{ij}=\mathbf p_{ij}-\hat{\mathbf p}_{ij}.
```

Un error RMS puede resumir el conjunto:

```math
\mathrm{RMS}=\sqrt{\frac{1}{N}\sum_{i,j}\|\mathbf r_{ij}\|^2}.
```

Pero una única cifra oculta estructura. Dos calibraciones pueden tener RMS similar y comportarse de forma diferente: una puede tener residuos aleatorios distribuidos y otra un patrón radial sistemático.

### 3.2.5. Visualizar residuos

Una validación útil dibuja vectores desde el punto observado al reproyectado. Si los vectores muestran una estructura coherente —por ejemplo todos apuntando radialmente en los bordes— el modelo de distorsión probablemente es insuficiente o incorrecto.

También conviene calcular error por imagen y por región del sensor. Una captura desenfocada puede tener un error mucho mayor y sesgar la solución global.

### 3.2.6. Separar calibración y validación

Siempre que sea posible, algunas imágenes deben reservarse para validación. Ajustar parámetros y evaluar sobre exactamente las mismas observaciones mide capacidad de ajuste, no necesariamente generalización geométrica.

### 3.2.7. Tamaño físico del patrón

Un error del 1 % en el tamaño declarado de los cuadrados produce aproximadamente un error del 1 % en las traslaciones métricas estimadas. Para aplicaciones de metrología, imprimir un patrón doméstico sin medirlo puede ser insuficiente.

### Implementación práctica prevista — dataset de calibración y análisis de reproyección

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. detectar automáticamente un patrón en un conjunto de imágenes y refinar las esquinas a precisión subpíxel
2. mostrar la cobertura espacial de todos los puntos detectados sobre un lienzo que represente el sensor
3. calcular métricas de nitidez y descartar de forma justificable capturas claramente deficientes
4. después de calibrar, reproyectar todos los puntos y calcular error global, por imagen y por región del sensor
5. reservar varias imágenes como validación y comparar el error con el conjunto utilizado para estimar

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- mosaico de imágenes con esquinas detectadas
- heatmap de cobertura del sensor
- vectores de error de reproyección
- gráfica de RMS por imagen
- tabla final de imágenes aceptadas y rechazadas con motivo

**Criterios de validación:**

- las imágenes con detección incompleta no deben entrar silenciosamente en la calibración
- la escala física del patrón debe quedar registrada en los metadatos del experimento

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Los patrones más habituales son:

### ➡️ Siguiente lectura recomendada

Continúa con [3.3. DLT, método de Zhang y refinamiento no lineal](#3-3-dlt-zhang).

<a id="3-3-dlt-zhang"></a>

## 3.3. DLT, método de Zhang y refinamiento no lineal

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.3. DLT, método de Zhang y refinamiento no lineal"]
    A --> I1["3.3.1. DLT para estimar una cámara proyectiva"]
    A --> I2["3.3.2. Normalización de datos"]
    A --> I3["3.3.3. Descomposición de P"]
    A --> I4["3.3.4. Idea de Zhang"]
    A --> I5["3.3.5. Por qué se necesitan varias vistas"]
    A --> I6["3.3.6. Solución cerrada inicial"]
    A --> I7["3.3.7. Estimación de distorsión"]
    A --> I8["3.3.8. Refinamiento no lineal"]
```


### 3.3.1. DLT para estimar una cámara proyectiva

La **Direct Linear Transform (DLT)** estima una matriz de proyección $`P`$` a partir de correspondencias 3D↔2D. Para un punto homogéneo `$`\mathbf X`$` y una observación `$`(u,v)`$:

```math
\lambda\begin{bmatrix}u\\v\\1\end{bmatrix}=P\mathbf X.
```

El producto vectorial entre ambos lados elimina $`\lambda`$` y genera ecuaciones lineales sobre los elementos de `$`P`$. Apilando correspondencias se obtiene

```math
A\mathbf p=0,
```

que se resuelve tomando el vector singular asociado al menor valor singular de $`A`$.

DLT es muy útil conceptualmente porque muestra cómo convertir una relación proyectiva en un sistema homogéneo. Sin embargo, una cámara real no es una matriz arbitraria: $`P`$ debe poder descomponerse en intrínsecos y una rotación válida. Además, el modelo lineal no maneja directamente distorsión.

### 3.3.2. Normalización de datos

DLT sin normalizar puede ser numéricamente inestable. Hartley mostró la importancia de trasladar y escalar puntos para que sus coordenadas tengan magnitudes comparables antes de construir $`A`$. El mismo principio aparece en estimación de homografías y matriz fundamental.

La idea general es que un algoritmo algebraicamente correcto puede producir resultados pobres si el sistema está mal condicionado.

### 3.3.3. Descomposición de P

La submatriz izquierda de $`P`$` puede factorizarse mediante una descomposición RQ para recuperar aproximadamente `$`K`$` y `$`R`$`. Deben corregirse signos de forma coherente para obtener diagonales positivas en `$`K`$ y una rotación con determinante +1.

Esta descomposición ayuda a entender calibración, pero en sistemas modernos no suele ser el final del proceso: después se refinan parámetros con un modelo físico y un coste geométrico.

### 3.3.4. Idea de Zhang

Zhang aprovecha un patrón planar. Si fijamos el plano del patrón como $`Z=0`$`, la proyección entre coordenadas del patrón `$`(X,Y)`$ y la imagen queda descrita por una homografía:

```math
\lambda\mathbf x = H\begin{bmatrix}X\\Y\\1\end{bmatrix}.
```

Cada vista proporciona una homografía $`H_i`$`. Las columnas de esa homografía están relacionadas con `$`K`$`, `$`R_i`$` y `$`t_i`$`. Las propiedades ortonormales de las primeras columnas de `$`R_i`$ generan restricciones sobre los intrínsecos compartidos.

### 3.3.5. Por qué se necesitan varias vistas

Una sola homografía no contiene suficiente información independiente para recuperar todos los intrínsecos de una cámara general. Varias inclinaciones del patrón aportan restricciones diferentes. Si las vistas son demasiado parecidas, las ecuaciones pueden quedar mal condicionadas aunque el número formal de imágenes sea suficiente.

### 3.3.6. Solución cerrada inicial

El método construye primero una solución algebraica para los intrínsecos a partir de las homografías. Con $`K`$ estimada, se recuperan las poses de cada vista. Esta solución es solo inicial porque:

- las esquinas tienen ruido;
- las homografías se estiman con error;
- la rotación recuperada puede no ser perfectamente ortonormal;
- la distorsión todavía no se ha explicado completamente.

### 3.3.7. Estimación de distorsión

Una vez existe una estimación razonable de la geometría pinhole, los residuos de proyección pueden utilizarse para estimar parámetros de distorsión. Es importante que el patrón cubra zonas alejadas del centro, donde el efecto radial es más observable.

### 3.3.8. Refinamiento no lineal

La etapa final minimiza directamente el error de reproyección respecto a todos los parámetros:

```math
\min_{K,\boldsymbol\kappa,\{R_i,t_i\}}
\sum_{i,j}\left\|
\mathbf p_{ij}-\pi(K,\boldsymbol\kappa,R_i,t_i,\mathbf P_j)
\right\|^2.
```

Este es un problema de mínimos cuadrados no lineales. El optimizador parte de la solución cerrada y ajusta conjuntamente intrínsecos, distorsión y poses.

<img width="850" alt="Refinamiento no lineal de parámetros de calibración" src="https://github.com/user-attachments/assets/d29c8010-91fe-43bb-b7bc-839d2662640f" />

### 3.3.9. Funciones de pérdida y outliers

En una calibración controlada las esquinas deberían ser fiables, pero puede haber detecciones incorrectas. Un optimizador de cuadrados penaliza mucho los residuos grandes y puede ser sensible a outliers. La práctica habitual es detectar y eliminar observaciones anómalas con criterios geométricos antes de confiar ciegamente en el refinamiento.

### 3.3.10. DLT frente a Zhang

| Aspecto | DLT proyectivo | Zhang planar |
|---|---|---|
| Datos | puntos 3D generales | patrón 2D observado en varias poses |
| Modelo inicial | matriz P general | intrínsecos + pose por vista |
| Distorsión | no incluida en DLT básico | se integra en refinamiento |
| Uso didáctico | excelente para entender proyección lineal | excelente para calibración práctica |
| Sensibilidad | alta sin normalización | depende mucho de diversidad de poses |

No deben verse como métodos rivales equivalentes. DLT es una herramienta proyectiva general; Zhang está diseñado específicamente para facilitar una calibración práctica con patrones planos.

### Implementación práctica prevista — DLT, Zhang y refinamiento

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. implementar de forma didáctica un DLT normalizado para estimar una matriz de proyección a partir de correspondencias sintéticas
2. descomponer la matriz estimada y comparar los parámetros recuperados con los valores usados para generar los datos
3. simular ruido para mostrar la diferencia entre DLT normalizado y no normalizado
4. realizar una calibración planar con OpenCV y exponer las homografías iniciales, K, distorsión y poses por vista
5. comparar el error antes y después del refinamiento no lineal

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- gráfica error frente a nivel de ruido
- tabla de parámetros verdaderos y estimados
- residuos antes/después de optimización
- visualización de los frames del patrón estimados para varias vistas

**Criterios de validación:**

- el DLT se probará con una configuración no degenerada y con una degenerada para mostrar el fallo
- las rotaciones recuperadas deberán cumplir aproximadamente RᵀR=I y det(R)=1 después de la corrección correspondiente

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- La Direct Linear Transform (DLT) estima una matriz de proyección $`P`$ a partir de correspondencias 3D↔2D.

### ➡️ Siguiente lectura recomendada

Continúa con [3.4. Validación, incertidumbre y calibración práctica](#3-4-validacion-calibracion).

<a id="3-4-validacion-calibracion"></a>

## 3.4. Validación, incertidumbre y calibración práctica

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.4. Validación, incertidumbre y calibración práctica"]
    A --> I1["3.4.1. Un RMS pequeño no es suficiente"]
    A --> I2["3.4.2. Estabilidad de parámetros"]
    A --> I3["3.4.3. Calibración a la resolución de uso"]
    A --> I4["3.4.4. Enfoque y zoom"]
    A --> I5["3.4.5. Temperatura y estabilidad mecánica"]
    A --> I6["3.4.6. Calibración estéreo"]
    A --> I7["3.4.7. Checklist de una calibración reproducible"]
    A --> I8["Implementación práctica prevista — auditoría y validaci…"]
```


### 3.4.1. Un RMS pequeño no es suficiente

La primera comprobación suele ser el error RMS, pero no debe ser la única. Una calibración puede sobreajustar un conjunto poco variado y fallar en otras regiones del sensor. Conviene revisar:

- distribución espacial de residuos;
- error por imagen;
- estabilidad de parámetros al retirar algunas imágenes;
- plausibilidad de focal y punto principal;
- rectitud de líneas tras `undistort`;
- comportamiento sobre imágenes no usadas para calibrar.

### 3.4.2. Estabilidad de parámetros

Una forma sencilla de evaluar robustez es recalibrar con subconjuntos de las imágenes. Si $`f_x`$`, `$`f_y`$ o los coeficientes cambian mucho al retirar una sola captura, los datos pueden ser insuficientes o mal condicionados.

También pueden realizarse *bootstrap* o análisis de covarianza más formales para estimar incertidumbre, aunque no siempre estén disponibles directamente en una API básica.

### 3.4.3. Calibración a la resolución de uso

La calibración debe corresponder a la geometría efectiva de la imagen procesada. Si el driver entrega una imagen recortada, escalada o binning respecto al sensor, los intrínsecos cambian. Es preferible calibrar en la configuración real de trabajo o adaptar matemáticamente K cuando la transformación sea conocida.

### 3.4.4. Enfoque y zoom

En objetivos con foco manual, mover el anillo puede modificar ligeramente focal efectiva y distorsión. En cámaras con autofocus, los parámetros pueden variar durante ejecución. Para metrología o estéreo preciso conviene fijar foco y zoom durante calibración y uso.

### 3.4.5. Temperatura y estabilidad mecánica

En sistemas exigentes, temperatura y tensiones mecánicas pueden alterar muy ligeramente la geometría. Una plataforma robótica que sufre golpes o desmontajes puede necesitar recalibración estéreo aunque cada cámara individual siga funcionando.

### 3.4.6. Calibración estéreo

En un par estéreo se necesitan intrínsecos y distorsión de ambas cámaras, además de la transformación rígida entre ellas. Si la estructura es rígida, esa transformación debe ser constante.

La calibración conjunta puede refinar la relación relativa. Para evaluar el resultado es útil revisar error epipolar después de rectificar y comprobar que puntos correspondientes quedan en las mismas filas.

### 3.4.7. Checklist de una calibración reproducible

Una calibración debería guardar:

- resolución exacta;
- modelo de cámara y orden de coeficientes;
- K y distorsión;
- tamaño físico del patrón;
- imágenes originales o referencia al dataset;
- criterio de descarte;
- error global y por imagen;
- fecha y configuración óptica;
- si aplica, transformación estéreo y convención de frames.

Esto evita que meses después aparezca un fichero YAML con números sin contexto.

### Implementación práctica prevista — auditoría y validación de una calibración

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. leer un fichero de calibración y generar automáticamente un informe de parámetros, resolución y modelo
2. recalibrar retirando distintas imágenes para estimar estabilidad de los parámetros
3. representar residuos de reproyección como vectores y como heatmap sobre el sensor
4. corregir varias imágenes con undistort y evaluar rectitud de líneas largas
5. en estéreo, rectificar un par y medir el desplazamiento vertical de correspondencias verificadas

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- informe HTML o Markdown con la calibración
- boxplots de intrínsecos entre subconjuntos
- heatmap de error
- imágenes originales y corregidas
- par estéreo con líneas horizontales de control

**Criterios de validación:**

- el programa debe advertir si la resolución de entrada no coincide con la resolución de calibración
- la convención de la transformación estéreo debe imprimirse de forma explícita

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- La primera comprobación suele ser el error RMS, pero no debe ser la única.

### ➡️ Siguiente lectura recomendada

Continúa con [3.5. PnP y estimación de la pose de cámara](#3-5-pnp).

<a id="3-5-pnp"></a>

## 3.5. PnP y estimación de la pose de cámara

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.5. PnP y estimación de la pose de cámara"]
    A --> I1["3.5.1. Problema Perspective-n-Point"]
    A --> I2["3.5.2. Casos mínimos y familias de algoritmos"]
    A --> I3["3.5.3. Puntos coplanares"]
    A --> I4["3.5.4. RANSAC para PnP"]
    A --> I5["3.5.5. Vector de Rodrigues"]
    A --> I6["3.5.6. Refinamiento de pose"]
    A --> I7["3.5.7. Calidad geométrica de los puntos"]
    A --> I8["3.5.8. Pose de objeto frente a pose de cámara"]
```


### 3.5.1. Problema Perspective-n-Point

PnP estima la pose de una cámara a partir de correspondencias entre puntos 3D conocidos y sus observaciones 2D. Dada $`K`$, distorsión y pares

```math
\mathbf P_i \leftrightarrow \mathbf p_i,
```

se busca $`R,t`$ que minimicen la reproyección.

A diferencia de calibración, aquí los intrínsecos suelen considerarse conocidos y el objetivo es la pose actual.

### 3.5.2. Casos mínimos y familias de algoritmos

Existen algoritmos diferentes según número de puntos, planitud y precisión deseada. P3P utiliza tres correspondencias 3D–2D y puede producir varias soluciones; EPnP maneja eficientemente conjuntos mayores; métodos iterativos refinan una inicialización minimizando reproyección.

OpenCV ofrece diferentes flags porque no existe un único PnP óptimo para todas las geometrías.

### 3.5.3. Puntos coplanares

Los puntos sobre un plano son frecuentes en marcadores y tableros. La geometría planar tiene propiedades especiales y puede resolverse mediante homografía seguida de descomposición, aunque existen ambigüedades y algoritmos específicos como IPPE para objetivos planos.

### 3.5.4. RANSAC para PnP

Si las correspondencias provienen de matching, puede haber outliers. `solvePnPRansac` combina una estimación PnP con selección robusta de inliers. El umbral se expresa en error de reproyección y debe elegirse en relación con resolución, precisión de features y ruido esperado.

### 3.5.5. Vector de Rodrigues

OpenCV representa a menudo una rotación mediante un vector de Rodrigues. Su dirección indica el eje de rotación y su norma el ángulo. Es una parametrización compacta de tres variables, pero no debe confundirse con los tres ángulos de Euler.

Para interpretar poses en robótica conviene convertir explícitamente a una matriz o transformación homogénea y documentar la convención de frames.

### 3.5.6. Refinamiento de pose

Una estimación robusta puede utilizar RANSAC para seleccionar inliers y después refinar la pose con todos esos inliers mediante optimización no lineal. El resultado suele ser mejor que aceptar directamente la hipótesis mínima ganadora.

### 3.5.7. Calidad geométrica de los puntos

La precisión de PnP depende fuertemente de la distribución 3D. Puntos muy concentrados producen menor capacidad para observar ciertos movimientos. Una base geométrica amplia y profundidad variada suele ser preferible, siempre que el modelo 3D sea preciso.

### 3.5.8. Pose de objeto frente a pose de cámara

Si los puntos 3D están expresados en el frame de un objeto, PnP devuelve la transformación objeto→cámara bajo la convención habitual de OpenCV. Para obtener cámara→objeto es necesario invertirla. Este cambio es crítico al integrar con sistemas de coordenadas robóticos.

### 3.5.9. Validación

La pose debe validarse mediante:

- reproyección de puntos;
- número y distribución de inliers;
- quiralidad;
- estabilidad temporal si se procesa vídeo;
- coherencia con otras fuentes de pose cuando existan.

Un resultado numérico de `solvePnP` no garantiza que la correspondencia geométrica sea correcta.

### Implementación práctica prevista — estimación de pose con PnP

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. utilizar un conjunto 3D conocido y detectar o proporcionar sus correspondencias 2D
2. comparar P3P, EPnP e iterativo cuando la configuración permita hacerlo
3. inyectar outliers y mostrar la utilidad de PnP+RANSAC
4. representar ejes 3D del objeto reproyectados sobre la imagen
5. convertir de objeto→cámara a cámara→objeto y comprobar la inversión mediante una matriz homogénea
6. procesar una secuencia para estudiar jitter y estabilidad temporal de la pose

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- imagen con puntos 2D, inliers y outliers
- ejes XYZ proyectados
- gráfica de error de reproyección por frame
- trayectoria simple de la pose estimada

**Vídeo previsto:**

Secuencia en la que un patrón o un objeto rígido se mueve mientras se dibujan sus ejes 3D y el error de reproyección en tiempo real.

**Criterios de validación:**

- la pose invertida y recompuesta debe aproximar la identidad
- los puntos reproyectados deben coincidir con las observaciones dentro del umbral definido
- se descartarán soluciones con puntos relevantes detrás de la cámara

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- PnP estima la pose de una cámara a partir de correspondencias entre puntos 3D conocidos y sus observaciones 2D.

### ➡️ Siguiente lectura recomendada

Continúa con [3.6. Calibración estéreo y sistemas multicámara](#3-6-multicamara).

<a id="3-6-multicamara"></a>

## 3.6. Calibración estéreo y sistemas multicámara

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.6. Calibración estéreo y sistemas multicámara"]
    A --> I1["3.6.1. Intrínsecos por cámara y extrínseco común"]
    A --> I2["3.6.2. Calibrar intrínsecos primero o conjuntamente"]
    A --> I3["3.6.3. Capturas simultáneas"]
    A --> I4["3.6.4. Cobertura compartida"]
    A --> I5["3.6.5. Consistencia de baseline"]
    A --> I6["3.6.6. Error epipolar como validación independiente"]
    A --> I7["3.6.7. Más de dos cámaras"]
    A --> I8["3.6.8. Calibración cámara–sensor"]
```


### 3.6.1. Intrínsecos por cámara y extrínseco común

Un rig estéreo rígido se describe por dos calibraciones intrínsecas y una transformación relativa fija. Si se expresa punto de cámara izquierda a derecha:

```math
P_R=R_{RL}P_L+t_{RL}.
```

La norma de $`t_{RL}`$ es la baseline métrica. Un error en esa norma escala la profundidad estéreo directamente.

### 3.6.2. Calibrar intrínsecos primero o conjuntamente

Una práctica robusta es obtener buenos intrínsecos individuales y después estimar/refinar el extrínseco estéreo. También es posible optimizar conjuntamente todos los parámetros. Fijar intrínsecos durante stereoCalibrate reduce grados de libertad si ya son fiables.

### 3.6.3. Capturas simultáneas

El mismo patrón debe observarse simultáneamente desde ambas cámaras. Para un rig rígido, una pareja de imágenes aporta una pose común del patrón y restricciones sobre la relación entre cámaras. Si las capturas no son simultáneas y el patrón se mueve, el algoritmo intentará explicar movimiento temporal como extrínseco.

### 3.6.4. Cobertura compartida

El patrón debe aparecer en zonas variadas de **ambas** imágenes. Si una cámara solo observa el patrón cerca del centro mientras la otra cubre bordes, la calidad de distorsión queda desequilibrada. Además, para una baseline grande puede ser difícil mantener solapamiento a distancias cortas.

### 3.6.5. Consistencia de baseline

Una forma de validación es repetir la calibración con subconjuntos y comprobar estabilidad de longitud/dirección de baseline. Si la transformación cambia apreciablemente, puede haber flexión mecánica, mala sincronización o datos insuficientes.

### 3.6.6. Error epipolar como validación independiente

Después de calibrar y rectificar, puntos correspondientes deberían cumplir $`v_L\approx v_R`$. Medir error vertical en features que **no** se usaron en la calibración ofrece una validación intuitiva y directamente relacionada con el objetivo estéreo.

### 3.6.7. Más de dos cámaras

Un sistema multicámara puede modelarse como un conjunto de transformaciones respecto a un frame de rig. Elegir una cámara como raíz es sencillo, pero acumular calibraciones pairwise en cadena propaga error. Una optimización conjunta sobre todas las observaciones puede mejorar consistencia global.

### 3.6.8. Calibración cámara–sensor

En robótica pueden existir IMU, LiDAR o brazo manipulador. La calibración extrínseca entre cámara y otro sensor es conceptualmente otra estimación de transformación rígida. No se desarrolla aquí porque excede OpenCV, pero debe respetar exactamente las mismas reglas de frames, unidades y validación.

### 3.6.9. Hand–eye calibration

El problema $`AX=XB`$ aparece al estimar la transformación entre cámara y efector/robot a partir de movimientos conocidos. OpenCV incluye herramientas relacionadas. La teoría completa pertenece a calibración robótica; aquí basta entender que los movimientos deben excitar múltiples ejes y que movimientos degenerados no observan todos los grados de libertad.

### 3.6.10. Guardar calibraciones de rig

Un fichero serio debería incluir:

```text
camera_left:
  resolution
  model
  K
  distortion
camera_right:
  resolution
  model
  K
  distortion
T_right_left:
  R
  t
metadata:
  baseline_unit
  date
  focus/exposure mode
  reprojection statistics
```

El formato exacto puede ser YAML, pero el concepto clave es conservar significado junto a los números.


### 📝 Mini resumen

- Un rig estéreo rígido se describe por dos calibraciones intrínsecas y una transformación relativa fija.


## 📝 Mini resumen del apartado 3

- **3.1. Qué se estima al calibrar una cámara**
- **3.2. Patrones, observaciones y error de reproyección**
- **3.3. DLT, método de Zhang y refinamiento no lineal**
- **3.4. Validación, incertidumbre y calibración práctica**
- **3.5. PnP y estimación de la pose de cámara**
- **3.6. Calibración estéreo y sistemas multicámara**

<a id="4-herramientas"></a>

# 4. Herramientas matemáticas para procesar imágenes

Antes de estudiar filtros concretos conviene entender unas pocas operaciones que reaparecen constantemente: relaciones entre píxeles, histogramas, tablas de consulta, convolución, correlación y transformada de Fourier. No son algoritmos aislados; forman el lenguaje básico del procesamiento de imagen.

## Bibliografía y enlaces de interés

- [Gonzalez & Woods — *Digital Image Processing*](https://www.imageprocessingplace.com/): referencia extensa sobre histogramas, filtrado espacial y frecuencial.
- [OpenCV imgproc](https://docs.opencv.org/4.x/d7/dbd/group__imgproc.html): operaciones de procesamiento de imagen, filtros, geometría y morfología.
- [OpenCV core](https://docs.opencv.org/4.x/d0/de1/group__core.html): tipos de datos, operaciones matriciales y transformada discreta de Fourier.
- [Szeliski — Image processing chapters](https://szeliski.org/Book/): interpretación de convolución, pirámides y filtrado en visión.

<a id="4-1-vecindades-histogramas"></a>


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Herramientas matemáticas para procesar imágenes"]
    A --> S1["4.1. Vecindades, histogramas y LUT"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#4-1-vecindades-histogramas" "Ir a 4.1. Vecindades, histogramas y LUT"
    A --> S2["4.2. Convolución, correlación y filtrado lineal"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#4-2-convolucion" "Ir a 4.2. Convolución, correlación y filtr…"
    A --> S3["4.3. Transformada de Fourier y dominio frecuencial"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#4-3-fourier" "Ir a 4.3. Transformada de Fourier y domini…"
    A --> S4["4.4. Transformaciones geométricas y remapeo"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#4-4-transformaciones-imagen" "Ir a 4.4. Transformaciones geométricas y r…"
    A --> S5["4.5. Precisión numérica, rendimiento y diseño de pipeli…"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#4-5-precision-rendimiento" "Ir a 4.5. Precisión numérica, rendimiento…"
```

<a id="4-1-vecindades-histogramas-y-lut"></a>

## 4.1. Vecindades, histogramas y LUT

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.1. Vecindades, histogramas y LUT"]
    A --> I1["4.1.1. Vecindad de un píxel"]
    A --> I2["4.1.2. Bordes de imagen"]
    A --> I3["4.1.3. Histograma"]
    A --> I4["4.1.4. Interpretación de histogramas"]
    A --> I5["4.1.5. Histogramas de color"]
    A --> I6["4.1.6. Histogramas acumulados"]
    A --> I7["4.1.7. LUT: tabla de consulta"]
    A --> I8["4.1.8. Gamma y linealidad"]
```


### 4.1.1. Vecindad de un píxel

Muchas operaciones deciden el nuevo valor de un píxel observando un conjunto local alrededor de él. Para una posición $`(x,y)`$`, una vecindad de radio `$`r`$ puede escribirse como

```math
\mathcal N_r(x,y)=\{(x+i,y+j): -r\le i,j\le r\}.
```

En una cuadrícula existen distintas nociones de conectividad. La **4-conectividad** considera vecinos arriba, abajo, izquierda y derecha; la **8-conectividad** añade diagonales. Esta diferencia parece pequeña, pero afecta a componentes conexas, seguimiento de contornos y topología digital.

La antigua separación entre "relaciones de píxeles" y "morfología" se integra aquí de forma progresiva: primero se define la vecindad y más adelante se utilizará para describir regiones y operaciones binarias.

### 4.1.2. Bordes de imagen

Cuando una ventana llega al borde faltan muestras. Un filtro debe decidir qué hacer:

- rellenar con cero;
- replicar el valor de borde;
- reflejar la imagen;
- envolver periódicamente;
- reducir la región válida.

La elección afecta al resultado. Rellenar con cero puede crear un borde artificial de gran contraste; reflejar suele producir una transición más suave. Por eso dos implementaciones del "mismo" filtro pueden diferir cerca de los límites.

### 4.1.3. Histograma

Para una imagen discreta de niveles $`0,\ldots,L-1`$, el histograma cuenta cuántos píxeles toman cada valor:

```math
h(k)=\#\{(x,y):I(x,y)=k\}.
```

Normalizando por el número total de píxeles se obtiene una distribución empírica de intensidades.

Un histograma describe la frecuencia de valores, pero **pierde su posición espacial**. Dos imágenes totalmente diferentes pueden compartir exactamente el mismo histograma.

<img height="260" alt="Ejemplo de histograma de intensidades" src="https://github.com/user-attachments/assets/87de2c20-593a-48f8-9069-0c0878b35785" />

### 4.1.4. Interpretación de histogramas

Un histograma concentrado en intensidades bajas puede indicar una imagen oscura, pero no necesariamente subexpuesta: una escena nocturna correcta también debe ser oscura. Del mismo modo, un histograma ancho no implica automáticamente buen contraste.

Conviene observar:

- ocupación del rango;
- recorte en 0 o máximo;
- número de modos;
- distribución por canales;
- histograma de una ROI, no solo de toda la imagen.

Los histogramas son diagnósticos, no criterios universales de calidad.

### 4.1.5. Histogramas de color

En color pueden calcularse histogramas por canal o histogramas multidimensionales. Un histograma 2D de tono-saturación, por ejemplo, conserva relaciones que se pierden si cada canal se procesa por separado.

La dimensionalidad crece rápidamente: un histograma RGB con 256 bins por canal tendría $`256^3`$ celdas. Por eso se cuantiza el espacio de color en un número menor de bins.

### 4.1.6. Histogramas acumulados

La función acumulativa

```math
H(k)=\sum_{i=0}^{k}h(i)
```

permite construir transformaciones de igualación y calcular percentiles. En una versión normalizada se aproxima a la CDF de la intensidad.

### 4.1.7. LUT: tabla de consulta

Una **Look-Up Table** sustituye cada valor de entrada por otro valor precomputado:

```math
I'(x,y)=T[I(x,y)].
```

Cuando la transformación depende solo del valor del píxel —por ejemplo una corrección gamma cuantizada— una LUT evita recalcular la función para cada muestra.

<img height="220" alt="Ejemplo conceptual de una tabla LUT" src="https://github.com/user-attachments/assets/94fd790e-6a59-4f76-b894-5075fa1f5765" />

### 4.1.8. Gamma y linealidad

Las imágenes destinadas a visualización suelen usar una codificación no lineal. Aplicar operaciones fotométricas suponiendo que los valores son lineales con energía puede ser incorrecto. Para tareas geométricas basadas en intensidad, el efecto puede ser pequeño o importante según el algoritmo; para fotometría rigurosa debe conocerse la respuesta de cámara.

### 4.1.9. Percentiles y normalización robusta

Escalar automáticamente una imagen usando mínimo y máximo puede ser muy sensible a outliers. Utilizar percentiles —por ejemplo 1 % y 99 %— proporciona una visualización robusta, pero modifica los valores. La visualización normalizada nunca debe sobrescribir silenciosamente los datos originales usados para cálculo.

### Implementación práctica prevista — histogramas, LUT y diagnóstico radiométrico

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. calcular histogramas globales y por ROI para imágenes de gris y color
2. comparar histogramas por canal con un histograma 2D de tono-saturación
3. construir LUT para inversión, contraste por tramos y corrección gamma
4. mostrar que dos imágenes con el mismo histograma pueden tener estructura espacial distinta
5. detectar saturación mediante percentiles y bins extremos sin confundir una escena oscura con una mala exposición

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- histogramas y CDF
- gráficas de funciones LUT
- imagen original y varias transformaciones puntuales
- ejemplo de dos imágenes con histograma igual o similar pero diferente disposición espacial

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Muchas operaciones deciden el nuevo valor de un píxel observando un conjunto local alrededor de él.

### ➡️ Siguiente lectura recomendada

Continúa con [4.2. Convolución, correlación y filtrado lineal](#4-2-convolucion).

<a id="4-2-convolucion"></a>

## 4.2. Convolución, correlación y filtrado lineal

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.2. Convolución, correlación y filtrado lineal"]
    A --> I1["4.2.1. Operador lineal e invariante a traslación"]
    A --> I2["4.2.2. Convolución frente a correlación"]
    A --> I3["4.2.3. Kernel de media"]
    A --> I4["4.2.4. Separabilidad"]
    A --> I5["4.2.5. Correlación cruzada"]
    A --> I6["4.2.6. Normalización de kernels"]
    A --> I7["4.2.7. Efecto del tamaño de ventana"]
    A --> I8["4.2.8. Convolución multicanal"]
```


### 4.2.1. Operador lineal e invariante a traslación

Muchos filtros espaciales se modelan mediante una convolución discreta:

```math
(I*K)(x,y)=\sum_i\sum_j I(x-i,y-j)K(i,j).
```

$`K`$ es el **kernel** o máscara. El nuevo valor de cada píxel combina una vecindad ponderada.

<img height="250" alt="Convolución de una máscara sobre una imagen" src="https://github.com/user-attachments/assets/e9f88a32-8400-4c32-aab3-85c0fc3d616d" />

La convolución es lineal:

```math
K*(aI_1+bI_2)=a(K*I_1)+b(K*I_2).
```

Y si el mismo kernel se utiliza en toda la imagen, el operador es aproximadamente invariante a traslación salvo por el tratamiento de bordes.

### 4.2.2. Convolución frente a correlación

En correlación el kernel no se invierte. Muchas bibliotecas implementan una operación denominada "filter" que matemáticamente es correlación. Para kernels simétricos —gaussiano, media— no hay diferencia; para derivadas orientadas sí puede cambiar el signo.

La distinción es importante al comparar una implementación manual con una función de biblioteca.

### 4.2.3. Kernel de media

Un filtro de media $`n\times n`$ utiliza pesos iguales:

```math
K=\frac{1}{n^2}\mathbf 1.
```

Reduce variaciones locales y ruido de alta frecuencia, pero difumina bordes. Su sencillez lo convierte en una buena referencia para entender el compromiso entre suavizado y detalle.

### 4.2.4. Separabilidad

Un kernel 2D es separable si puede expresarse como producto exterior de dos kernels 1D:

```math
K=\mathbf k_y\mathbf k_x^T.
```

Entonces una convolución 2D de coste aproximadamente $`O(n^2)`$` por píxel puede realizarse mediante dos convoluciones 1D de coste `$`O(2n)`$. El gaussiano es el ejemplo más importante.

### 4.2.5. Correlación cruzada

La correlación mide similitud entre un patrón y regiones de una imagen. Una forma normalizada compensa cambios de escala de intensidad:

```math
\mathrm{NCC}=\frac{\sum (I-\bar I)(T-\bar T)}
{\sqrt{\sum(I-\bar I)^2\sum(T-\bar T)^2}}.
```

La NCC aparece en *template matching* y también como idea didáctica para correspondencia estéreo. Su principal limitación es asumir que la apariencia local cambia poco.

<img height="230" alt="Ejemplo de correlación cruzada normalizada" src="https://github.com/user-attachments/assets/a1974fb5-b5b8-4479-981e-7177e8de7973" />

### 4.2.6. Normalización de kernels

Un kernel de suavizado suele normalizarse para que la suma de coeficientes sea 1 y una región constante permanezca constante. Un kernel de derivada suele sumar 0 para eliminar la componente DC y responder a cambios.

Revisar la suma del kernel es una forma rápida de interpretar qué hará sobre una zona uniforme.

### 4.2.7. Efecto del tamaño de ventana

Ventanas grandes integran más contexto y suavizan más, pero mezclan estructuras separadas. La elección de escala debe relacionarse con el tamaño de la estructura relevante y del ruido, no con un valor fijo tomado de un ejemplo.

### 4.2.8. Convolución multicanal

Aplicar el mismo filtro por separado a B,G,R suele ser correcto para suavizado básico. Sin embargo, algunas operaciones de color deberían realizarse en un espacio adecuado; derivar cada canal puede producir bordes cromáticos distintos. Convertir a luminancia es frecuente cuando solo interesa estructura geométrica.

### Implementación práctica prevista — convolución y correlación desde primeros principios

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. implementar una convolución didáctica con bucles para entender ventana, bordes y kernel, sin buscar rendimiento
2. comparar convolución y correlación con un kernel asimétrico
3. comparar la implementación manual con las funciones optimizadas de OpenCV
4. demostrar la separabilidad de un gaussiano midiendo tiempo y diferencia numérica
5. implementar NCC sobre una plantilla y representar el mapa de respuesta

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- animación o secuencia de la ventana deslizándose
- mapas de respuesta para varios kernels
- gráfica de coste frente a tamaño de kernel
- mapa de NCC y localización del máximo

**Criterios de validación:**

- las diferencias respecto a OpenCV deben explicarse por bordes, correlación/convolución o precisión numérica
- se comprobará la suma de los kernels y su respuesta sobre una imagen constante

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Muchos filtros espaciales se modelan mediante una convolución discreta:

### ➡️ Siguiente lectura recomendada

Continúa con [4.3. Transformada de Fourier y dominio frecuencial](#4-3-fourier).

<a id="4-3-fourier"></a>

## 4.3. Transformada de Fourier y dominio frecuencial

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.3. Transformada de Fourier y dominio frecuencial"]
    A --> I1["4.3.1. De espacio a frecuencia"]
    A --> I2["4.3.2. Frecuencias espaciales"]
    A --> I3["4.3.3. Centrar el espectro"]
    A --> I4["4.3.4. Magnitud logarítmica"]
    A --> I5["4.3.5. Teorema de convolución"]
    A --> I6["4.3.6. Filtro ideal y ringing"]
    A --> I7["4.3.7. Gaussiano en frecuencia"]
    A --> I8["4.3.8. Filtros notch"]
```


### 4.3.1. De espacio a frecuencia

Una imagen puede describirse como suma de componentes sinusoidales de distintas frecuencias y orientaciones. La transformada discreta de Fourier 2D es

```math
F(u,v)=\sum_{x=0}^{M-1}\sum_{y=0}^{N-1}
I(x,y)e^{-j2\pi(ux/M+vy/N)}.
```

$`F`$ es complejo y contiene magnitud y fase. La magnitud indica cuánto contribuye cada frecuencia; la fase codifica gran parte de la estructura espacial.

### 4.3.2. Frecuencias espaciales

Variaciones lentas de intensidad corresponden a bajas frecuencias; cambios rápidos y bordes contribuyen a altas frecuencias. Esta interpretación conecta el dominio frecuencial con suavizado y detección de bordes.

Una imagen no tiene una sola frecuencia: cada textura, orientación y escala aporta componentes distintas.

### 4.3.3. Centrar el espectro

La DFT suele producir la componente DC en una esquina. Para visualizar se intercambian cuadrantes y se lleva el origen de frecuencia al centro. Esto es una operación de representación; no modifica el contenido matemático.

### 4.3.4. Magnitud logarítmica

El espectro puede tener un rango enorme. Para mostrarlo se utiliza frecuentemente

```math
S=\log(1+|F|).
```

La transformación logarítmica es solo para visualización. No debe utilizarse como si fuese el espectro original en una reconstrucción inversa.

### 4.3.5. Teorema de convolución

La convolución espacial corresponde a multiplicación en frecuencia:

```math
\mathcal F\{I*K\}=\mathcal F\{I\}\,\mathcal F\{K\}.
```

Esta igualdad permite entender filtros paso bajo y paso alto, y puede ser computacionalmente ventajosa para kernels grandes.

### 4.3.6. Filtro ideal y ringing

Un filtro paso bajo ideal recorta bruscamente frecuencias, pero su respuesta espacial tiene oscilaciones infinitas. En imágenes aparecen artefactos de **ringing** cerca de bordes. La lección es importante: una transición extremadamente abrupta en frecuencia produce una respuesta extensa en espacio.

<img height="260" alt="Interpretación de un filtro en el dominio frecuencial" src="https://github.com/user-attachments/assets/fbbae6c2-97a5-4dc3-907f-c07744fa6288" />

### 4.3.7. Gaussiano en frecuencia

El gaussiano es especial porque su transformada también es gaussiana. Produce una transición suave y evita el ringing severo del filtro ideal.

### 4.3.8. Filtros notch

Ruido periódico puede manifestarse como picos localizados en frecuencia. Un filtro *notch* elimina bandas pequeñas alrededor de esos picos. Es una aplicación donde el dominio frecuencial ofrece una interpretación mucho más clara que un filtro espacial genérico.

### 4.3.9. Fase frente a magnitud

Experimentos clásicos intercambian magnitud y fase entre imágenes y muestran que la fase conserva gran parte de la estructura. Esto ayuda a evitar la idea simplista de que "el espectro de magnitud es la imagen en frecuencia". La representación completa es compleja.

### 4.3.10. FFT

La Fast Fourier Transform no es una transformada distinta: es una familia de algoritmos eficientes para calcular la DFT. El coste típico baja de un cálculo directo cuadrático a aproximadamente $`O(N\log N)`$ en 1D, con extensiones separables a 2D.

### 4.3.11. Padding

Al aplicar convolución mediante DFT, la multiplicación corresponde naturalmente a convolución circular. Para obtener la convolución lineal esperada hay que rellenar adecuadamente las señales. Olvidar padding produce contaminación de bordes.

### Implementación práctica prevista — DFT, filtrado frecuencial y ruido periódico

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. calcular DFT compleja, visualizar magnitud y fase por separado y reconstruir la imagen mediante transformada inversa
2. comparar filtros paso bajo ideal, Butterworth y gaussiano sobre una misma imagen
3. mostrar ringing producido por cortes bruscos
4. inyectar ruido sinusoidal y detectar sus picos en el espectro para diseñar un notch
5. comparar convolución espacial y frecuencial con padding correcto para kernels de varios tamaños

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- magnitud logarítmica y fase
- comparación de filtros en espacio y frecuencia
- imagen con ringing
- espectro antes/después del notch
- gráfica de tiempos para convolución espacial y FFT

**Criterios de validación:**

- la reconstrucción DFT→IDFT sin filtrado debe reproducir la entrada dentro del error numérico
- se demostrará la diferencia entre convolución circular y lineal

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Una imagen puede describirse como suma de componentes sinusoidales de distintas frecuencias y orientaciones.

### ➡️ Siguiente lectura recomendada

Continúa con [4.4. Transformaciones geométricas y remapeo](#4-4-transformaciones-imagen).

<a id="4-4-transformaciones-imagen"></a>

## 4.4. Transformaciones geométricas y remapeo

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.4. Transformaciones geométricas y remapeo"]
    A --> I1["4.4.1. Transformación hacia delante e inversa"]
    A --> I2["4.4.2. Interpolación nearest, bilinear y bicubic"]
    A --> I3["4.4.3. Resize"]
    A --> I4["4.4.4. Rotación y afinidad"]
    A --> I5["4.4.5. Perspectiva"]
    A --> I6["4.4.6. Remap"]
    A --> I7["4.4.7. Composición de warps"]
    A --> I8["4.4.8. Transformar imágenes no equivale a transformar g…"]
```


### 4.4.1. Transformación hacia delante e inversa

Si conocemos una transformación geométrica de origen a destino, podría parecer natural recorrer píxeles de origen y escribir su nueva posición. Este **forward mapping** deja huecos porque las posiciones transformadas no suelen caer exactamente sobre una rejilla de píxeles.

La estrategia habitual es **inverse mapping**: para cada píxel de destino se calcula de qué coordenada continua del origen procede y se interpola allí.

### 4.4.2. Interpolación nearest, bilinear y bicubic

- **Nearest neighbour:** elige la muestra más cercana. Conserva etiquetas discretas, pero produce bloques.
- **Bilinear:** interpola cuatro vecinos. Es rápida y suave para imágenes naturales.
- **Bicubic:** utiliza más contexto y puede producir mayor nitidez, a mayor coste.
- **Area:** resulta útil al reducir resolución porque integra contribuciones sobre áreas.

No debe usarse interpolación lineal sobre una máscara de clases si se quieren conservar etiquetas exactas; en ese caso suele utilizarse nearest.

### 4.4.3. Resize

Cambiar tamaño es una transformación geométrica. Al reducir sin prefiltrado pueden aparecer aliasing y pérdida estructurada. Al aumentar se interpolan muestras, pero no se recupera información física que no existía.

### 4.4.4. Rotación y afinidad

Una transformación afín en 2D se expresa como

```math
\begin{bmatrix}x'\\y'\end{bmatrix}
=A\begin{bmatrix}x\\y\end{bmatrix}+\mathbf t.
```

Conserva paralelismo y ratios sobre una misma línea, pero no perspectiva general. Rotación, traslación, escala y cizallamiento son casos particulares.

### 4.4.5. Perspectiva

Una homografía permite `warpPerspective`, mientras una transformación afín utiliza `warpAffine`. Elegir un modelo más general de lo necesario no aporta automáticamente mejor resultado y puede introducir grados de libertad mal determinados.

### 4.4.6. Remap

`remap` representa una idea general: cada píxel destino tiene unas coordenadas origen. Corrección de distorsión, rectificación estéreo y transformaciones no lineales terminan frecuentemente convertidas en mapas de remuestreo precomputados.

Precalcular los mapas evita repetir geometría costosa para cada frame de una cámara con calibración fija.

### 4.4.7. Composición de warps

Aplicar varias transformaciones secuenciales implica varias interpolaciones y puede degradar la imagen. Cuando sea posible, conviene componer matemáticamente las transformaciones y remuestrear una sola vez.

### 4.4.8. Transformar imágenes no equivale a transformar geometría 3D

Rotar una imagen 2D no es lo mismo que rotar la cámara en 3D. En el caso especial de rotación pura de cámara existe una homografía inducida por intrínsecos y rotación, pero una transformación 2D arbitraria no tiene necesariamente una interpretación física 3D.

### Implementación práctica prevista — warps, interpolación y remapeo

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. comparar forward mapping e inverse mapping en una transformación sencilla
2. redimensionar una misma imagen con nearest, bilinear, bicubic y area para estudiar artefactos
3. transformar tanto una imagen natural como una máscara de etiquetas y justificar la interpolación usada
4. componer rotación, escala y perspectiva antes de remuestrear y comparar con una secuencia de warps
5. precalcular un mapa no lineal y aplicarlo repetidamente a una secuencia de vídeo

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- ejemplo de huecos en forward mapping
- zoom de bordes para comparar interpoladores
- máscara transformada correctamente e incorrectamente
- comparación una interpolación frente a varias

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Si conocemos una transformación geométrica de origen a destino, podría parecer natural recorrer píxeles de origen y escribir su nueva posición.

### ➡️ Siguiente lectura recomendada

Continúa con [4.5. Precisión numérica, rendimiento y diseño de pipelines](#4-5-precision-rendimiento).

<a id="4-5-precision-rendimiento"></a>

## 4.5. Precisión numérica, rendimiento y diseño de pipelines

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.5. Precisión numérica, rendimiento y diseño de pipeli…"]
    A --> I1["4.5.1. Saturación frente a overflow"]
    A --> I2["4.5.2. Convertir a float: cuándo y por qué"]
    A --> I3["4.5.3. Normalización para visualización"]
    A --> I4["4.5.4. Memoria y copias"]
    A --> I5["4.5.5. Continuidad de memoria"]
    A --> I6["4.5.6. SIMD, threads y GPU"]
    A --> I7["4.5.7. Medir rendimiento correctamente"]
    A --> I8["4.5.8. Complejidad en función de resolución"]
```


### 4.5.1. Saturación frente a overflow

En imágenes `uint8`, sumar o restar puede saturar o desbordar según la operación/API. Por ejemplo, una resta matemática que debería producir -20 no puede representarse sin signo. Para derivadas se utilizan tipos con signo o float.

No comprender el tipo numérico puede convertir una derivada correcta en una imagen donde todos los valores negativos han desaparecido.

### 4.5.2. Convertir a float: cuándo y por qué

Filtros, normalizaciones, FFT, optimización y ecuaciones geométricas se benefician de coma flotante. Pero convertir toda una pipeline a `float64` duplica memoria respecto a `float32` y puede reducir rendimiento sin mejorar resultado perceptible.

El tipo debe elegirse por rango, precisión necesaria y coste.

### 4.5.3. Normalización para visualización

Una matriz de gradiente puede contener valores negativos y grandes. Para mostrarla, a veces se toma valor absoluto y se normaliza a 0–255. Esa copia visual no es el dato original. El código deberá usar nombres distintos (`grad_x` vs `grad_x_vis`) para evitar utilizar accidentalmente la versión visual en cálculos posteriores.

### 4.5.4. Memoria y copias

Una imagen 1920×1080×3 de uint8 ocupa unos 6 MB. A 60 FPS, copiarla varias veces por frame consume un ancho de banda considerable. ROIs y referencias pueden compartir memoria; determinadas funciones escriben en un destino separado.

En C++ debe entenderse la semántica superficial/profunda de `cv::Mat`; en Python, NumPy views/copies. La explicación de lenguaje estará enlazada a Programación, pero la consecuencia de rendimiento sí pertenece a visión.

### 4.5.5. Continuidad de memoria

Algunas operaciones optimizadas asumen datos contiguos. Una ROI puede tener stride mayor que su ancho. OpenCV maneja este caso en sus APIs, pero código manual que trate el buffer como un array lineal debe comprobar `isContinuous()` o pasos de memoria.

### 4.5.6. SIMD, threads y GPU

OpenCV utiliza optimizaciones internas (SIMD, TBB/OpenMP según build, OpenCL/UMat en contextos concretos). Reescribir un filtro simple con bucles de Python casi siempre será mucho más lento. Los ejemplos manuales existirán para enseñar teoría, no como versión de producción.

### 4.5.7. Medir rendimiento correctamente

Para comparar tiempos:

- calentar la pipeline;
- medir varias iteraciones;
- separar lectura/visualización del algoritmo;
- usar la misma resolución;
- informar hardware y build;
- evitar incluir escritura a disco salvo que sea parte de la tarea;
- reportar media/mediana y dispersión.

Un tiempo aislado de una ejecución no es benchmarking.

### 4.5.8. Complejidad en función de resolución

Muchas operaciones por píxel escalan $`O(W H)`$. Duplicar anchura y altura multiplica píxeles por cuatro. Algoritmos de matching pueden crecer además con número de features, rango de disparidad o tamaño de ventana.

Esta relación permite tomar decisiones de arquitectura: procesar pirámides, ROI o frecuencias diferentes según tarea.

### 4.5.9. Orden de operaciones

Operaciones no conmutan. Por ejemplo:

```text
resize -> Canny
```

no produce exactamente lo mismo que

```text
Canny -> resize.
```

Una pipeline debe justificar el orden y, si cambia resolución, adaptar parámetros (sigma, kernels, thresholds) a la nueva escala.

### 4.5.10. Reproducibilidad numérica

Versiones distintas de librerías, paralelismo, estimadores aleatorios y optimizaciones pueden producir pequeñas diferencias. RANSAC debe permitir fijar semillas cuando se comparen variantes. Las tolerancias de validación serán numéricas, no igualdad bit a bit salvo en operaciones deterministas exactas.


### 📝 Mini resumen

- En imágenes uint8, sumar o restar puede saturar o desbordar según la operación/API.


## 📝 Mini resumen del apartado 4

- **4.1. Vecindades, histogramas y LUT**
- **4.2. Convolución, correlación y filtrado lineal**
- **4.3. Transformada de Fourier y dominio frecuencial**
- **4.4. Transformaciones geométricas y remapeo**
- **4.5. Precisión numérica, rendimiento y diseño de pipelines**

<a id="5-restauracion-realce"></a>

# 5. Restauración, realce y detección de discontinuidades

Procesar una imagen no significa simplemente "hacerla más bonita". Restauración y realce persiguen objetivos distintos: la restauración intenta compensar un modelo de degradación; el realce modifica la imagen para facilitar observación o procesamiento posterior. Un filtro útil para un humano puede perjudicar una estimación geométrica, y viceversa.

## Bibliografía y enlaces de interés

- [Gonzalez & Woods — Digital Image Processing](https://www.imageprocessingplace.com/): ruido, restauración, realce y detección de bordes.
- [OpenCV Image Filtering](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html): filtros espaciales y derivadas.
- [OpenCV Histogram functions](https://docs.opencv.org/4.x/d6/dc7/group__imgproc__hist.html): histogramas, ecualización y comparación.
- [Canny, 1986 — *A Computational Approach to Edge Detection*](https://doi.org/10.1109/TPAMI.1986.4767851): artículo original del detector de Canny.

<a id="5-1-ruido"></a>


## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    A["5. Restauración, realce y detección de discontinuidades"]
    A --> S1["5.1. Modelos de ruido y degradación"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#5-1-ruido" "Ir a 5.1. Modelos de ruido y degradación"
    A --> S2["5.2. Suavizado espacial y filtros preservadores de bord…"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#5-2-suavizado" "Ir a 5.2. Suavizado espacial y filtros pre…"
    A --> S3["5.3. Contraste, histogramas y realce"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#5-3-realce" "Ir a 5.3. Contraste, histogramas y realce"
    A --> S4["5.4. Derivadas, gradiente, Laplaciana y Canny"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#5-4-bordes" "Ir a 5.4. Derivadas, gradiente, Laplaciana…"
    A --> S5["5.5. Cómo diseñar y validar un preprocesado"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#5-5-diseno-preprocesado" "Ir a 5.5. Cómo diseñar y validar un prepro…"
```

<a id="5-1-modelos-de-ruido-y-degradacion"></a>

## 5.1. Modelos de ruido y degradación

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.1. Modelos de ruido y degradación"]
    A --> I1["5.1.1. Señal observada"]
    A --> I2["5.1.2. Shot noise"]
    A --> I3["5.1.3. Ruido de lectura"]
    A --> I4["5.1.4. Sal y pimienta"]
    A --> I5["5.1.5. Ruido periódico"]
    A --> I6["5.1.6. Fixed-pattern noise"]
    A --> I7["5.1.7. Blur como degradación"]
    A --> I8["5.1.8. Métricas PSNR y SSIM"]
```


### 5.1.1. Señal observada

Un modelo simple aditivo es

```math
I_{obs}=I_{ideal}+n,
```

pero no todo ruido es aditivo ni independiente. En sensores reales aparecen fuentes distintas antes y después de la conversión digital.

<img height="250" alt="Ejemplo visual de degradación por ruido" src="https://github.com/user-attachments/assets/e275fc00-5fee-43b2-914f-092283455cf9" />

### 5.1.2. Shot noise

La llegada de fotones es un proceso discreto que se modela aproximadamente como Poisson. Su varianza crece con la señal. En condiciones de poca luz domina la incertidumbre relativa porque se reciben pocos fotones.

A diferencia del ruido gaussiano aditivo con varianza constante, el shot noise es **signal dependent**.

### 5.1.3. Ruido de lectura

La electrónica introduce ruido incluso sin luz. Puede aproximarse como gaussiano en muchos modelos. Su importancia relativa aumenta cuando la señal es débil.

### 5.1.4. Sal y pimienta

El ruido impulsivo sustituye algunas muestras por valores extremos. Puede proceder de errores de transmisión, sensores defectuosos o simulaciones académicas. El filtro de mediana es particularmente adecuado porque no promedia el impulso con toda la vecindad.

<img height="260" alt="Ejemplos de diferentes modelos de ruido" src="https://github.com/user-attachments/assets/a0335c68-eb97-4793-9719-b64e43dad355" />

### 5.1.5. Ruido periódico

Interferencias eléctricas o patrones repetitivos pueden crear componentes periódicas. En frecuencia aparecen picos y pueden eliminarse con filtros notch si la frecuencia está claramente separada del contenido útil.

### 5.1.6. Fixed-pattern noise

Diferencias sistemáticas entre píxeles generan patrones que permanecen entre frames. Si son estables, pueden calibrarse mediante corrección de offset y ganancia.

### 5.1.7. Blur como degradación

El desenfoque también puede modelarse:

```math
I_{obs}=I_{ideal}*h+n,
```

con $`h`$ una Point Spread Function. Motion blur y desenfoque óptico tienen PSF diferentes. Deconvolución intenta invertir ese proceso, pero el problema es inestable cuando hay ruido o frecuencias fuertemente atenuadas.

### 5.1.8. Métricas PSNR y SSIM

Si existe una referencia limpia, PSNR mide error cuadrático en escala logarítmica. SSIM intenta aproximar diferencias estructurales. Ninguna métrica sustituye a evaluar la tarea final: una imagen con PSNR ligeramente inferior puede producir mejores keypoints si preserva bordes relevantes.

### 5.1.9. Ruido en geometría

En visión geométrica, el ruido de intensidad se transforma en ruido de posición cuando se detectan esquinas o correspondencias. El objetivo de un preprocesado no es eliminar toda variación, sino aumentar la estabilidad de la medida geométrica sin borrar la estructura que queremos localizar.

### Implementación práctica prevista — generador y analizador de ruido

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. añadir de forma controlada ruido gaussiano, Poisson, impulsivo y periódico a una imagen de referencia
2. mostrar histogramas y espectros para diferenciar estadísticamente los modelos
3. medir PSNR y SSIM cuando exista referencia limpia
4. evaluar cómo cada ruido afecta a gradientes y a un detector de esquinas
5. separar parámetros del generador de ruido de los parámetros del algoritmo que intentará reducirlo

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- mosaico de modelos de ruido con igual apariencia global aproximada
- histogramas de residuo
- espectro del ruido periódico
- gráficas de PSNR/SSIM y estabilidad de features

**Criterios de validación:**

- el generador utilizará semillas reproducibles
- las métricas se calcularán sobre datos lineales y rangos coherentes

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Un modelo simple aditivo es

### ➡️ Siguiente lectura recomendada

Continúa con [5.2. Suavizado espacial y filtros preservadores de bordes](#5-2-suavizado).

<a id="5-2-suavizado"></a>

## 5.2. Suavizado espacial y filtros preservadores de bordes

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.2. Suavizado espacial y filtros preservadores de bord…"]
    A --> I1["5.2.1. Filtro de media"]
    A --> I2["5.2.2. Gaussiano"]
    A --> I3["5.2.3. Mediana"]
    A --> I4["5.2.4. Bilateral"]
    A --> I5["5.2.5. Non-local Means"]
    A --> I6["5.2.6. Promediado temporal"]
    A --> I7["5.2.7. Filtro adaptativo"]
    A --> I8["5.2.8. Elegir filtro según ruido y tarea"]
```


### 5.2.1. Filtro de media

El filtro de media reduce variaciones locales promediando vecinos. Funciona razonablemente con ruido aproximadamente gaussiano, pero difumina discontinuidades porque no distingue entre ruido y borde.

<img height="250" alt="Efecto de un filtro de media" src="https://github.com/user-attachments/assets/f77da63e-ab62-401e-8a8a-e49ca4028bbc" />

### 5.2.2. Gaussiano

El kernel gaussiano 2D ideal es

```math
G(x,y;\sigma)=\frac{1}{2\pi\sigma^2}
\exp\left(-\frac{x^2+y^2}{2\sigma^2}\right).
```

$`\sigma`$ controla la escala de suavizado. Un kernel discreto debe ser suficientemente grande para representar la distribución; truncarlo demasiado altera su respuesta.

<img height="240" alt="Kernel y efecto del suavizado gaussiano" src="https://github.com/user-attachments/assets/a6151b99-2f64-4889-b6bb-b0a8080eac00" />

La separabilidad del gaussiano permite implementaciones muy eficientes.

### 5.2.3. Mediana

El filtro de mediana sustituye el valor central por la mediana de la vecindad. Es no lineal y excelente contra ruido impulsivo. Preserva ciertos bordes mejor que la media, aunque con ventanas grandes puede eliminar detalles finos.

<img height="240" alt="Filtro de mediana sobre ruido impulsivo" src="https://github.com/user-attachments/assets/01f03a50-9b56-463d-b8b3-ab3e1b3a8e7f" />

### 5.2.4. Bilateral

El bilateral combina proximidad espacial y similitud radiométrica:

```math
I'(p)=\frac{1}{W_p}\sum_{q\in\Omega}
G_{\sigma_s}(\|p-q\|)
G_{\sigma_r}(|I(p)-I(q)|)I(q).
```

Los píxeles cercanos pero con intensidad muy distinta —posible borde— pesan menos. Esto permite suavizar regiones preservando discontinuidades.

El coste es mayor y puede producir *staircasing* o resultados poco naturales si los parámetros no se ajustan correctamente.

### 5.2.5. Non-local Means

NLM compara parches completos en lugar de solo píxeles. La idea es aprovechar repetición de textura: regiones parecidas pueden contribuir al denoising aunque no sean vecinas inmediatas. Es más costoso pero potente para determinados tipos de ruido.

### 5.2.6. Promediado temporal

Si la cámara y la escena están quietas y el ruido es independiente entre frames, promediar $`N`$` capturas reduce desviación aproximadamente como `$`1/\sqrt{N}`$. Si existe movimiento, el promedio produce ghosting y blur.

### 5.2.7. Filtro adaptativo

Un filtro puede variar su comportamiento según estadísticas locales. Por ejemplo, suavizar intensamente regiones homogéneas y menos cerca de bordes. El concepto general es importante: el mejor filtro puede depender del contenido local, no solo de un kernel fijo.

### 5.2.8. Elegir filtro según ruido y tarea

| Situación | Opción inicial razonable |
|---|---|
| ruido gaussiano leve | gaussiano |
| sal y pimienta | mediana |
| suavizar preservando bordes | bilateral / edge-aware |
| secuencia estática con ruido aleatorio | promedio temporal |
| textura repetitiva y ruido | NLM |

La tabla no sustituye pruebas. Si el objetivo final es estimar bordes, features o disparidad, debe evaluarse el filtro por su efecto sobre esa salida.

### Implementación práctica prevista — comparación sistemática de filtros de suavizado

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. aplicar media, gaussiano, mediana, bilateral y NLM sobre varios modelos de ruido
2. permitir barrer automáticamente tamaño de kernel y parámetros sigma
3. medir calidad respecto a referencia y también estabilidad de bordes/features
4. incluir un caso temporal para comparar promedio de frames estáticos frente a una escena con movimiento
5. explicar visualmente por qué mediana y bilateral son no lineales

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- rejilla comparativa filtro×ruido
- gráficas de métrica frente a parámetro
- zoom de bordes para estudiar preservación
- secuencia con ghosting producido por promedio temporal

**Vídeo previsto:**

Vídeo con sliders de sigma/tamaño de ventana y métricas superpuestas para observar en tiempo real el compromiso entre reducción de ruido y pérdida de detalle.

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- El filtro de media reduce variaciones locales promediando vecinos.

### ➡️ Siguiente lectura recomendada

Continúa con [5.3. Contraste, histogramas y realce](#5-3-realce).

<a id="5-3-realce"></a>

## 5.3. Contraste, histogramas y realce

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.3. Contraste, histogramas y realce"]
    A --> I1["5.3.1. Transformación lineal de intensidad"]
    A --> I2["5.3.2. Stretching de contraste"]
    A --> I3["5.3.3. Ecualización de histograma"]
    A --> I4["5.3.4. CLAHE"]
    A --> I5["5.3.5. Especificación o matching de histograma"]
    A --> I6["5.3.6. Unsharp masking"]
    A --> I7["5.3.7. Realce local"]
    A --> I8["5.3.8. Color y ecualización"]
```


### 5.3.1. Transformación lineal de intensidad

Una transformación básica es

```math
I'=\alpha I+\beta.
```

$`\alpha`$` modifica contraste global y `$`\beta`$ desplaza brillo. Si el resultado sale del rango representable, aparece saturación. En enteros conviene distinguir entre saturación y overflow modular.

### 5.3.2. Stretching de contraste

Si una imagen ocupa solo un intervalo $`[a,b]`$`, puede expandirse a `$`[0,L-1]`$. Esta operación aumenta contraste global, pero los valores extremos o outliers pueden dominar. Percentiles robustos suelen ser una alternativa práctica.

### 5.3.3. Ecualización de histograma

En continuo, la CDF de la intensidad puede utilizarse como transformación para aproximar una distribución uniforme. En discreto, la ecualización redistribuye niveles según el histograma acumulado.

<img height="250" alt="Ejemplo de ecualización de histograma" src="https://github.com/user-attachments/assets/07c20340-267d-4a81-812b-524a9c92b43b" />

La ecualización aumenta contraste global, pero puede amplificar ruido y producir un aspecto artificial. No garantiza mejor rendimiento en una tarea de visión.

### 5.3.4. CLAHE

Contrast Limited Adaptive Histogram Equalization divide la imagen en regiones y limita la amplificación del histograma antes de interpolar entre tiles. Mejora contraste local y evita parte de la amplificación extrema de AHE.

Es útil en escenas con iluminación no uniforme, pero sus parámetros —tamaño de tile y clip limit— deben relacionarse con la escala de las estructuras.

### 5.3.5. Especificación o matching de histograma

En vez de buscar una distribución uniforme, puede transformarse una imagen para aproximar el histograma de una referencia. Esto es útil para normalizar apariencia entre capturas, aunque no garantiza constancia local ni corrige diferencias complejas de iluminación.

### 5.3.6. Unsharp masking

Una forma de realzar detalle es restar una versión suavizada:

```math
M=I-G_\sigma*I,
```

```math
I'=I+\alpha M.
```

El método aumenta componentes de alta frecuencia y puede mejorar nitidez aparente, pero también amplifica ruido y halos.

### 5.3.7. Realce local

El contraste local puede calcularse en vecindades y variar espacialmente. Esto permite tratar regiones oscuras y claras de forma diferente. De nuevo, un realce útil para visualización no necesariamente es adecuado antes de calibración o matching.

### 5.3.8. Color y ecualización

Ecualizar cada canal RGB por separado cambia cromaticidad. Para preservar mejor color suele transformarse a un espacio que separe luminancia y ecualizar solo esa componente, por ejemplo Y de YCrCb o L de CIELAB.

### Implementación práctica prevista — contraste global, CLAHE y realce

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. comparar ajuste lineal, stretching, ecualización global y CLAHE sobre imágenes con iluminación uniforme y no uniforme
2. ecualizar incorrectamente canales RGB por separado y compararlo con ecualización sobre luminancia
3. implementar unsharp masking y estudiar halos y amplificación de ruido
4. medir el efecto del realce sobre una tarea posterior, por ejemplo Canny o detección de features
5. guardar tanto resultados visuales como histogramas para evitar conclusiones puramente subjetivas

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- comparación de histogramas antes/después
- mosaico de métodos de realce
- zoom de artefactos por sobre-realce
- resultado de un algoritmo posterior con y sin realce

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Una transformación básica es

### ➡️ Siguiente lectura recomendada

Continúa con [5.4. Derivadas, gradiente, Laplaciana y Canny](#5-4-bordes).

<a id="5-4-bordes"></a>

## 5.4. Derivadas, gradiente, Laplaciana y Canny

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.4. Derivadas, gradiente, Laplaciana y Canny"]
    A --> I1["5.4.1. Discontinuidades"]
    A --> I2["5.4.2. Derivada discreta"]
    A --> I3["5.4.3. Sobel y Scharr"]
    A --> I4["5.4.4. Orientación del borde"]
    A --> I5["5.4.5. Laplaciana"]
    A --> I6["5.4.6. Canny como pipeline"]
    A --> I7["5.4.7. Supresión de no máximos"]
    A --> I8["5.4.8. Histéresis"]
```


### 5.4.1. Discontinuidades

Un borde ideal es un cambio brusco de intensidad. En una imagen real el cambio se extiende sobre varios píxeles debido a óptica, muestreo y ruido. Las derivadas resaltan variaciones, pero también amplifican ruido de alta frecuencia.

### 5.4.2. Derivada discreta

Una derivada simple horizontal puede aproximarse con

```math
[-1,\;0,\;1].
```

La respuesta es casi cero en una región constante y grande donde la intensidad cambia. Sin suavizado previo, pequeñas fluctuaciones también producen respuesta.

<img height="230" alt="Respuesta de una derivada discreta" src="https://github.com/user-attachments/assets/0d240f75-818a-4f19-9714-e5f97b9e6ea7" />

### 5.4.3. Sobel y Scharr

Sobel combina derivada y un suavizado perpendicular. Los kernels $`G_x,G_y`$ estiman componentes del gradiente:

```math
\nabla I=\begin{bmatrix}I_x\\I_y\end{bmatrix}.
```

La magnitud y orientación son

```math
\|\nabla I\|=\sqrt{I_x^2+I_y^2},
\qquad
\theta=\operatorname{atan2}(I_y,I_x).
```

<img height="250" alt="Magnitud y dirección de gradiente" src="https://github.com/user-attachments/assets/58aeb25e-3833-4f34-8d70-e339594baf92" />

Scharr mejora isotropía para kernels pequeños, especialmente 3×3.

### 5.4.4. Orientación del borde

El gradiente apunta en la dirección de máximo incremento de intensidad, **normal al borde**. La dirección tangente del borde está rotada 90°. Esta diferencia es importante en Hough, descriptores orientados y non-maximum suppression.

### 5.4.5. Laplaciana

La Laplaciana suma segundas derivadas:

```math
\nabla^2 I=I_{xx}+I_{yy}.
```

Responde a cambios de gradiente y es muy sensible al ruido. Los cruces por cero de una Laplaciana suavizada pueden localizar bordes; el Laplacian of Gaussian combina ambas ideas.

<img height="240" alt="Respuesta de la Laplaciana" src="https://github.com/user-attachments/assets/5e5c4d8f-8aea-4ad1-b457-242ad8c48796" />

### 5.4.6. Canny como pipeline

Canny no es simplemente "un filtro de bordes". Consta de varias etapas:

1. suavizado gaussiano;
2. cálculo de gradiente;
3. supresión de no máximos en la dirección del gradiente;
4. doble umbral;
5. histéresis para conectar bordes débiles ligados a bordes fuertes.

El diseño busca tres objetivos clásicos: buena detección, buena localización y respuesta única por borde.

<img height="280" alt="Resultado del detector de Canny" src="https://github.com/user-attachments/assets/b5378117-f031-4963-8889-063953138641" />

### 5.4.7. Supresión de no máximos

Una cresta ancha de magnitud de gradiente se reduce comprobando si cada píxel es un máximo local a lo largo de la dirección normal al borde. Esta etapa produce bordes más finos.

### 5.4.8. Histéresis

Un umbral único obliga a elegir entre perder bordes débiles o aceptar demasiado ruido. Canny utiliza umbral alto y bajo: respuestas fuertes inician bordes y respuestas débiles se conservan si están conectadas a ellos.

### 5.4.9. Escala del borde

El sigma del suavizado define la escala a la que se observan discontinuidades. Un sigma grande ignora detalle fino y estabiliza bordes grandes. Por eso no existe un conjunto universal de umbrales de Canny independiente de resolución y escala de escena.

### 5.4.10. Bordes no son objetos

Un mapa de Canny indica discontinuidades, no regiones semánticas. Antes de medir un objeto puede ser necesario cerrar contornos, seleccionar componentes o combinar información de color, textura y geometría.

### Implementación práctica prevista — gradientes, Laplaciana y Canny paso a paso

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. calcular Sobel/Scharr en x e y y visualizar componentes, magnitud y orientación
2. demostrar la sensibilidad de derivadas al ruido con y sin suavizado previo
3. implementar de forma didáctica las etapas de Canny hasta obtener un resultado comparable con OpenCV
4. variar sigma y umbrales para observar cambios de escala y conectividad
5. comparar Laplaciana, LoG y Canny sin afirmar que todos detectan el mismo tipo de estructura

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- mapas Ix, Iy, magnitud y orientación codificada en color
- resultado tras cada etapa de Canny
- comparación de escalas gaussianas
- gráfica número de píxeles de borde frente a umbral

**Vídeo previsto:**

Animación interactiva de Canny mostrando cómo sigma, umbral bajo y alto afectan a un mismo frame.

**Criterios de validación:**

- la orientación visualizada debe ser coherente con la normal a bordes conocidos
- se controlará el tipo numérico para no perder derivadas negativas

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Un borde ideal es un cambio brusco de intensidad.

### ➡️ Siguiente lectura recomendada

Continúa con [5.5. Cómo diseñar y validar un preprocesado](#5-5-diseno-preprocesado).

<a id="5-5-diseno-preprocesado"></a>

## 5.5. Cómo diseñar y validar un preprocesado

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.5. Cómo diseñar y validar un preprocesado"]
    A --> I1["5.5.1. Preprocesar para una tarea, no para una estética"]
    A --> I2["5.5.2. Pipeline mínima primero"]
    A --> I3["5.5.3. No eliminar el ruido que contiene la señal"]
    A --> I4["5.5.4. Parámetros en unidades relativas"]
    A --> I5["5.5.5. Dataset de validación"]
    A --> I6["5.5.6. Métricas sin referencia"]
    A --> I7["5.5.7. Propagación de incertidumbre"]
    A --> I8["5.5.8. Evitar doble procesamiento"]
```


### 5.5.1. Preprocesar para una tarea, no para una estética

El objetivo de un preprocesado es aumentar la información útil **para el siguiente algoritmo**. Si un filtro hace la imagen visualmente suave pero reduce precisión de esquinas, es perjudicial para calibración. Si CLAHE hace visibles detalles a un humano pero crea ruido que dispara Canny, puede ser contraproducente.

La comparación debe terminar en una métrica de tarea: error de pose, precisión de segmentación, número de inliers o estabilidad temporal.

### 5.5.2. Pipeline mínima primero

Antes de encadenar filtros conviene ejecutar una baseline mínima. Después se añade una operación cada vez y se mide si mejora. Esto permite atribuir cambios a una causa concreta.

Una pipeline del tipo

```text
denoise -> CLAHE -> sharpen -> bilateral -> threshold -> morphology
```

puede funcionar, pero si no se justifica cada etapa será difícil mantenerla o adaptar parámetros.

### 5.5.3. No eliminar el ruido que contiene la señal

En inspección, el defecto puede ser precisamente una textura de alta frecuencia. Un gaussiano grande puede eliminar ruido y defecto a la vez. En estéreo, suavizar demasiado reduce textura necesaria para matching. En features, blur disminuye gradientes.

El concepto correcto es **separar según modelos/escala**, no maximizar suavidad.

### 5.5.4. Parámetros en unidades relativas

Un kernel 5×5 tiene significado diferente en 640×480 y 4K. Cuando sea posible, parámetros deberían relacionarse con escala de objeto, sigma físico o resolución. Si se redimensiona la imagen, revisar kernels y umbrales.

### 5.5.5. Dataset de validación

Un filtro elegido sobre una única imagen tiende a sobreajustarse. El dataset debería incluir:

- iluminación mínima/máxima;
- blur esperado;
- distintos fondos;
- objetos representativos;
- casos negativos;
- rangos de distancia.

La elección final debe funcionar de forma estable en toda la variabilidad relevante.

### 5.5.6. Métricas sin referencia

Cuando no hay imagen limpia, se pueden usar métricas indirectas: contraste local, gradiente en bordes conocidos, ruido en regiones planas, estabilidad temporal o salida de la tarea. No existe una métrica universal no-reference que sustituya juicio físico.

### 5.5.7. Propagación de incertidumbre

Cada transformación puede modificar la distribución del ruido. Un promedio vuelve muestras correlacionadas; un resize mezcla vecinos; un sharpen amplifica componentes. Los modelos posteriores que asumen ruido independiente pueden dejar de ser exactos.

### 5.5.8. Evitar doble procesamiento

Muchas cámaras ya aplican denoise y sharpening. Añadir otro denoise agresivo puede degradar. De nuevo, conviene saber qué entrega el ISP y fijar parámetros cuando sea posible.

### 5.5.9. Debug visual por etapas

En una aplicación real se deben poder guardar imágenes intermedias bajo demanda. Un error detectado solo en la salida final puede proceder de cualquiera de diez etapas. Guardar/visualizar etapas con nombres y parámetros reduce enormemente tiempo de diagnóstico.

### 5.5.10. Criterio de aceptación

Un preprocesado se considerará justificado si:

1. mejora una métrica definida;
2. no introduce un fallo relevante en otro subconjunto;
3. tiene coste compatible con tiempo real;
4. sus parámetros son estables;
5. puede reproducirse a partir de datos originales.


### 📝 Mini resumen

- El objetivo de un preprocesado es aumentar la información útil para el siguiente algoritmo.


## 📝 Mini resumen del apartado 5

- **5.1. Modelos de ruido y degradación**
- **5.2. Suavizado espacial y filtros preservadores de bordes**
- **5.3. Contraste, histogramas y realce**
- **5.4. Derivadas, gradiente, Laplaciana y Canny**
- **5.5. Cómo diseñar y validar un preprocesado**

<a id="6-segmentacion"></a>

# 6. Segmentación y morfología matemática

Segmentar significa dividir una imagen en regiones que sean útiles para la tarea. Una segmentación no es correcta porque "se vea bonita": debe producir entidades coherentes con el objetivo posterior. En una inspección puede interesar separar defecto/fondo; en navegación, suelo/obstáculo; en metrología, una silueta precisa.

Las técnicas clásicas explotan discontinuidades, similitud de intensidad/color, conectividad, forma o estadísticas regionales. Muchas pipelines combinan varias: umbralizan, limpian morfológicamente, extraen componentes y finalmente seleccionan regiones mediante geometría.

## Bibliografía y enlaces de interés

- [Gonzalez & Woods — Digital Image Processing](https://www.imageprocessingplace.com/): segmentación clásica, regiones y morfología.
- [OpenCV — Structural Analysis and Shape Descriptors](https://docs.opencv.org/4.x/d3/dc0/group__imgproc__shape.html): contornos, componentes, momentos y formas.
- [OpenCV — Miscellaneous Image Transformations](https://docs.opencv.org/4.x/d7/d1b/group__imgproc__misc.html): threshold, adaptiveThreshold, floodFill, distance transform y watershed.
- [OpenCV — Morphological Transformations](https://docs.opencv.org/4.x/d9/d61/tutorial_py_morphological_ops.html): introducción práctica a erosión, dilatación, apertura y cierre.

<a id="6-1-fundamentos-segmentacion"></a>


## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    A["6. Segmentación y morfología matemática"]
    A --> S1["6.1. Qué significa segmentar una imagen"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#6-1-fundamentos-segmentacion" "Ir a 6.1. Qué significa segmentar una imag…"
    A --> S2["6.2. Umbralización global, Otsu y umbralización adaptat…"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#6-2-umbralizacion" "Ir a 6.2. Umbralización global, Otsu y umb…"
    A --> S3["6.3. Contornos, Hough y segmentación basada en fronteras"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#6-3-fronteras-hough" "Ir a 6.3. Contornos, Hough y segmentación…"
    A --> S4["6.4. Regiones, watershed, clustering y superpíxeles"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#6-4-regiones" "Ir a 6.4. Regiones, watershed, clustering…"
    A --> S5["6.5. Erosión, dilatación, apertura, cierre y transforma…"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#6-5-morfologia" "Ir a 6.5. Erosión, dilatación, apertura, c…"
    A --> S6["6.6. Componentes conexas, medidas y postprocesado"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#6-6-componentes" "Ir a 6.6. Componentes conexas, medidas y p…"
```

<a id="6-1-que-significa-segmentar-una-imagen"></a>

## 6.1. Qué significa segmentar una imagen

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.1. Qué significa segmentar una imagen"]
    A --> I1["6.1.1. Partición del dominio"]
    A --> I2["6.1.2. Segmentación binaria y multiclase"]
    A --> I3["6.1.3. Frontera frente a región"]
    A --> I4["6.1.4. Conectividad"]
    A --> I5["6.1.5. Preprocesado y postprocesado"]
    A --> I6["6.1.6. Evaluación"]
    A --> I7["Implementación práctica prevista — pipeline completa de…"]
```


### 6.1.1. Partición del dominio

Idealmente, una segmentación produce regiones $`R_1,\ldots,R_n`$ que cubren el dominio de imagen y no se solapan:

```math
\bigcup_i R_i=\Omega,
\qquad
R_i\cap R_j=\varnothing\;\;\text{si}\;i\ne j.
```

La propiedad que define cada región depende de la aplicación: intensidad similar, color, textura, conectividad o pertenencia semántica.

<img height="300" alt="Ejemplo de imagen y regiones segmentadas" src="https://github.com/user-attachments/assets/8d66eea6-d538-4b0a-8d90-a7250149156a" />

### 6.1.2. Segmentación binaria y multiclase

Una máscara binaria distingue foreground/background. Una segmentación multiclase asigna una etiqueta discreta a cada píxel. En ambos casos conviene mantener las etiquetas como enteros, no como colores interpolados destinados únicamente a visualización.

### 6.1.3. Frontera frente a región

Hay dos enfoques complementarios:

- detectar **fronteras** donde cambia la señal;
- buscar **regiones** internamente homogéneas.

Un borde fuerte no garantiza una región cerrada, y una región puede existir aunque algunas partes de su frontera tengan poco contraste. Las pipelines robustas pueden integrar ambos criterios.

### 6.1.4. Conectividad

Después de producir una máscara, la conectividad determina qué píxeles pertenecen al mismo componente. Con 4-conectividad dos regiones que solo se tocan diagonalmente permanecen separadas; con 8-conectividad pueden considerarse un único objeto.

La elección debe ser consistente con la topología que se quiere representar.

### 6.1.5. Preprocesado y postprocesado

Filtrado, corrección de iluminación y cambio de espacio de color pueden hacer una segmentación mucho más estable. Después, morfología y análisis de componentes permiten eliminar ruido o rellenar huecos.

El riesgo es construir una cadena de parches. Cada etapa debe justificar qué problema corrige y cómo afecta a la geometría de la máscara.

### 6.1.6. Evaluación

Si existe ground truth pueden utilizarse métricas como IoU o Dice:

```math
\mathrm{IoU}=\frac{|A\cap B|}{|A\cup B|},
```

```math
\mathrm{Dice}=\frac{2|A\cap B|}{|A|+|B|}.
```

Para metrología también importan errores de frontera, área, centroide o dimensiones, no solo solapamiento global.

### Implementación práctica prevista — pipeline completa de segmentación clásica

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. partir de varias imágenes con condiciones de iluminación diferentes y definir una tarea concreta de foreground/background
2. probar preprocesados razonables y justificar qué variabilidad intentan reducir
3. generar máscaras mediante al menos dos familias de técnicas y compararlas con una referencia
4. etiquetar componentes conexas y filtrar regiones por tamaño o geometría
5. calcular IoU/Dice y también error de medidas geométricas relevantes

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- imagen original, preprocesada, máscara cruda y máscara final
- componentes coloreadas
- tabla de métricas por imagen
- ejemplos de fallos con explicación de la causa

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Idealmente, una segmentación produce regiones $`R1,\ldots,Rn`$ que cubren el dominio de imagen y no se solapan:

### ➡️ Siguiente lectura recomendada

Continúa con [6.2. Umbralización global, Otsu y umbralización adaptativa](#6-2-umbralizacion).

<a id="6-2-umbralizacion"></a>

## 6.2. Umbralización global, Otsu y umbralización adaptativa

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.2. Umbralización global, Otsu y umbralización adaptat…"]
    A --> I1["6.2.1. Umbral global"]
    A --> I2["6.2.2. Histogramas bimodales"]
    A --> I3["6.2.3. Otsu"]
    A --> I4["6.2.4. Umbral adaptativo"]
    A --> I5["6.2.5. Umbralización por color"]
    A --> I6["6.2.6. Histeresis"]
    A --> I7["6.2.7. Umbral como modelo de decisión"]
    A --> I8["Implementación práctica prevista — umbralización y segm…"]
```


### 6.2.1. Umbral global

La regla más sencilla es

```math
B(x,y)=
\begin{cases}
1,& I(x,y)>T\\
0,& \text{en otro caso}.
\end{cases}
```

Funciona bien cuando las clases ocupan rangos de intensidad claramente separados. Su principal ventaja es interpretabilidad; su principal debilidad, asumir que un único $`T`$ es válido en toda la imagen.

<img height="250" alt="Umbralización global de una imagen" src="https://github.com/user-attachments/assets/1d469086-e2a6-47a2-b7bc-cf78c11f8d95" />

### 6.2.2. Histogramas bimodales

Si foreground y background generan dos modos diferenciados, el valle entre ambos puede sugerir un umbral. Con distribuciones solapadas, el histograma global no contiene suficiente información para separar perfectamente las clases.

### 6.2.3. Otsu

Otsu elige un umbral que maximiza separabilidad entre dos clases, equivalente a minimizar varianza intraclase bajo su formulación. Para cada candidato se evalúan pesos y medias de los dos grupos.

<img height="240" alt="Selección de umbral mediante Otsu" src="https://github.com/user-attachments/assets/7820b8ae-b01b-4ebc-af7b-5ba2acfb4179" />

Otsu no "entiende objetos". Si el histograma no es aproximadamente compatible con dos poblaciones, el umbral óptimo estadístico puede no tener significado útil.

### 6.2.4. Umbral adaptativo

Cuando la iluminación varía espacialmente, se calcula un umbral local $`T(x,y)`$ a partir de una vecindad. Puede basarse en media, gaussiano local u otras estadísticas.

<img height="240" alt="Umbralización adaptativa ante iluminación no uniforme" src="https://github.com/user-attachments/assets/0b03465d-44e1-4061-a188-348defa34a99" />

El tamaño de ventana determina la escala de iluminación que se considera "fondo". Una ventana demasiado pequeña puede seguir detalles del propio objeto; una demasiado grande se aproxima de nuevo a un umbral global.

### 6.2.5. Umbralización por color

En segmentación cromática se definen intervalos en un espacio de color. HSV puede hacer más interpretable una condición sobre tono y saturación, pero el tono circular necesita cuidado cerca de 0/360 grados. En CIELAB puede usarse distancia a un color de referencia.

### 6.2.6. Histeresis

La idea de doble umbral de Canny también puede aplicarse a regiones: valores claramente pertenecientes a foreground actúan como semillas y valores ambiguos se incorporan según conectividad. Es un ejemplo de cómo añadir contexto espacial mejora una decisión puramente puntual.

### 6.2.7. Umbral como modelo de decisión

La umbralización es un clasificador extremadamente simple sobre una o pocas características. Su sencillez es una ventaja cuando la física de adquisición produce una separación clara. No conviene sustituirla por métodos complejos si una iluminación bien diseñada resuelve el problema.

### Implementación práctica prevista — umbralización y segmentación por color

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. comparar umbral manual, Otsu y adaptativo sobre imágenes con iluminación homogénea y con gradiente de iluminación
2. visualizar el histograma y el umbral seleccionado automáticamente
3. barrer el tamaño de ventana del umbral adaptativo y cuantificar su efecto
4. segmentar un color en HSV y CIELAB incluyendo casos de baja saturación
5. comparar cada máscara con ground truth sintético o manual

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- histograma con T superpuesto
- rejilla de máscaras para varios métodos
- mapa espacial del umbral adaptativo
- métricas IoU/Dice frente a parámetros

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- La regla más sencilla es

### ➡️ Siguiente lectura recomendada

Continúa con [6.3. Contornos, Hough y segmentación basada en fronteras](#6-3-fronteras-hough).

<a id="6-3-fronteras-hough"></a>

## 6.3. Contornos, Hough y segmentación basada en fronteras

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.3. Contornos, Hough y segmentación basada en fronteras"]
    A --> I1["6.3.1. De bordes a contornos"]
    A --> I2["6.3.2. Jerarquía de contornos"]
    A --> I3["6.3.3. Orientación y área firmada"]
    A --> I4["6.3.4. Transformada de Hough para líneas"]
    A --> I5["6.3.5. Hough probabilística"]
    A --> I6["6.3.6. Hough para círculos"]
    A --> I7["6.3.7. Hough y discretización"]
    A --> I8["6.3.8. Fronteras incompletas"]
```


### 6.3.1. De bordes a contornos

Canny produce píxeles de borde; `findContours` espera típicamente una imagen binaria y construye curvas ordenadas alrededor de componentes. Un contorno incorpora orden y conectividad, lo que permite calcular perímetro, área, momentos o aproximaciones poligonales.

<img height="260" alt="Seguimiento de contornos en una imagen binaria" src="https://github.com/user-attachments/assets/761e3bb1-3834-4386-bf5d-3ddd1ace5167" />

### 6.3.2. Jerarquía de contornos

Un objeto puede contener agujeros. OpenCV puede recuperar contornos externos solamente o una jerarquía padre-hijo. Ignorar esa jerarquía puede hacer que el área de una arandela se interprete igual que la de un disco sólido.

### 6.3.3. Orientación y área firmada

Según el orden de los puntos, un contorno puede tener orientación horaria o antihoraria. El área firmada permite detectar esa orientación y aparece en algoritmos geométricos.

### 6.3.4. Transformada de Hough para líneas

Una recta puede parametrizarse como

```math
\rho=x\cos\theta+y\sin\theta.
```

Cada píxel de borde vota en un espacio $`(\rho,\theta)`$. Intersecciones o máximos de votos indican rectas compatibles con muchos puntos.

<img height="260" alt="Transformada de Hough: espacio imagen y espacio de parámetros" src="https://github.com/user-attachments/assets/387af1b6-ed50-4aec-9e0d-cfcc5697db6b" />

La formulación normal evita la singularidad de pendiente infinita que tendría $`y=mx+b`$.

### 6.3.5. Hough probabilística

La variante probabilística utiliza una muestra de puntos y devuelve segmentos en lugar de rectas infinitas. Parámetros como longitud mínima y gap máximo afectan a la agrupación de evidencias.

### 6.3.6. Hough para círculos

Un círculo tiene parámetros $`(a,b,r)`$ y un espacio de votación 3D sería costoso. Implementaciones eficientes explotan gradiente y estrategias multietapa. La calidad depende mucho de bordes y rango de radios.

### 6.3.7. Hough y discretización

El acumulador está cuantizado. Bins muy finos aumentan coste y dispersan votos; bins muy gruesos reducen precisión y mezclan estructuras. Por tanto, la resolución del espacio de parámetros es parte del modelo.

### 6.3.8. Fronteras incompletas

La principal fortaleza de Hough es integrar evidencia distribuida: una línea puede detectarse aunque tenga huecos. Sin embargo, texturas y múltiples bordes paralelos generan picos espurios. Conviene restringir ROI y rango de parámetros usando conocimiento de la tarea.

### 6.3.9. De líneas a geometría

Una línea detectada en imagen es una entidad proyectiva 2D. Para convertirla en una restricción 3D se necesita calibración y conocimiento adicional —por ejemplo que corresponde a una línea del suelo o a la intersección de dos planos—.

### Implementación práctica prevista — contornos y Hough

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. extraer contornos con diferentes modos de jerarquía y visualizar padre-hijo
2. comparar perímetro y área antes y después de suavizado o morfología
3. implementar un acumulador Hough didáctico para líneas sobre una imagen pequeña
4. comparar Hough estándar y probabilística
5. detectar círculos dentro de un rango de radios y estudiar falsos positivos

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- contornos coloreados por nivel jerárquico
- visualización del acumulador Hough
- líneas y segmentos detectados
- gráfica de detecciones frente a resolución de bins

**Criterios de validación:**

- las mediciones de contorno se harán en una máscara cuya resolución esté documentada
- se distinguirá explícitamente recta infinita de segmento detectado

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Canny produce píxeles de borde; findContours espera típicamente una imagen binaria y construye curvas ordenadas alrededor de componentes.

### ➡️ Siguiente lectura recomendada

Continúa con [6.4. Regiones, watershed, clustering y superpíxeles](#6-4-regiones).

<a id="6-4-regiones"></a>

## 6.4. Regiones, watershed, clustering y superpíxeles

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.4. Regiones, watershed, clustering y superpíxeles"]
    A --> I1["6.4.1. Crecimiento de regiones"]
    A --> I2["6.4.2. Flood fill"]
    A --> I3["6.4.3. División y fusión"]
    A --> I4["6.4.4. Watershed"]
    A --> I5["6.4.5. Transformada de distancia"]
    A --> I6["6.4.6. K-means para segmentación de color"]
    A --> I7["6.4.7. Superpíxeles"]
    A --> I8["6.4.8. Regiones de interés"]
```


### 6.4.1. Crecimiento de regiones

Partiendo de semillas, una región crece incorporando vecinos que cumplen un criterio de similitud. El resultado depende de semillas, conectividad y umbral. Un criterio demasiado permisivo produce *leakage* a través de bordes débiles.

### 6.4.2. Flood fill

Flood fill es un caso práctico de expansión conectada. Puede utilizar tolerancias respecto a la semilla o a vecinos. Es útil para seleccionar regiones conectadas y rellenar fondos, pero no sustituye un modelo de segmentación si hay conexiones accidentales.

### 6.4.3. División y fusión

Un enfoque top-down divide recursivamente regiones que no cumplen homogeneidad; después puede fusionar vecinas similares. Quadtrees representan naturalmente la fase de división.

La definición de homogeneidad determina la segmentación. Varianza de intensidad, textura o color producen resultados diferentes.

### 6.4.4. Watershed

Watershed interpreta una imagen —frecuentemente un mapa de gradiente o distancia— como una superficie topográfica. Las cuencas crecen hasta encontrarse en líneas divisorias.

Es potente para separar objetos tocándose, pero sin marcadores tiende a sobresegmentar debido a mínimos locales. La variante **marker-controlled watershed** utiliza semillas de foreground y background para estabilizar el resultado.

### 6.4.5. Transformada de distancia

En una máscara binaria, la transformada de distancia asigna a cada píxel foreground la distancia al background más cercano. Los máximos interiores pueden servir como semillas para objetos convexos o aproximadamente compactos.

### 6.4.6. K-means para segmentación de color

Cada píxel puede representarse como un vector de características, por ejemplo $`(L,a,b)`$`, y agruparse en `$`K`$ clusters minimizando distancias intra-cluster. El resultado no incorpora por sí mismo conectividad espacial: píxeles lejanos con color parecido reciben la misma clase.

Añadir $`(x,y)`$ escalados a las características introduce preferencia espacial, pero modifica el significado de la distancia y requiere elegir pesos.

### 6.4.7. Superpíxeles

Los superpíxeles agrupan píxeles vecinos visualmente similares en regiones pequeñas. Reducen el número de elementos de procesamiento y preservan mejor fronteras que una rejilla regular.

<img height="260" alt="Agrupación de una imagen en superpíxeles" src="https://github.com/user-attachments/assets/930ef7e2-d4ed-49d6-8f72-d217e5c31605" />

SLIC, por ejemplo, agrupa en un espacio combinado de color y posición. El parámetro de compactness controla el compromiso entre seguir color y mantener regiones regulares.

### 6.4.8. Regiones de interés

Una ROI puede definirse manualmente, por geometría conocida, por tracking o por una etapa previa de detección. Restringir el problema reduce falsos positivos y coste. En robótica es frecuente utilizar conocimiento del campo de visión o del plano del suelo para excluir zonas imposibles.

### Implementación práctica prevista — segmentación por regiones y watershed

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. separar objetos en contacto mediante distancia, semillas y watershed controlado por marcadores
2. comparar con una segmentación simple por componentes que no puede separar objetos tocándose
3. aplicar K-means en color y luego color+posición para hacer visible la ausencia/presencia de restricción espacial
4. generar superpíxeles SLIC y estudiar número de regiones y compactness
5. utilizar una ROI geométrica para mostrar cómo el conocimiento de tarea reduce ambigüedad

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- mapa de distancia y semillas
- líneas de watershed
- clusters de color
- superpíxeles para varios parámetros
- comparación de segmentación completa y restringida a ROI

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Partiendo de semillas, una región crece incorporando vecinos que cumplen un criterio de similitud.

### ➡️ Siguiente lectura recomendada

Continúa con [6.5. Erosión, dilatación, apertura, cierre y transformaciones morfológicas](#6-5-morfologia).

<a id="6-5-morfologia"></a>

## 6.5. Erosión, dilatación, apertura, cierre y transformaciones morfológicas

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.5. Erosión, dilatación, apertura, cierre y transforma…"]
    A --> I1["6.5.1. Elemento estructurante"]
    A --> I2["6.5.2. Erosión"]
    A --> I3["6.5.3. Dilatación"]
    A --> I4["6.5.4. Apertura"]
    A --> I5["6.5.5. Cierre"]
    A --> I6["6.5.6. Gradiente morfológico"]
    A --> I7["6.5.7. Top-hat y black-hat"]
    A --> I8["6.5.8. Hit-or-miss"]
```


### 6.5.1. Elemento estructurante

La morfología estudia formas mediante un **elemento estructurante** $`B`$. En binario, puede interpretarse como una pequeña figura que se desplaza por la máscara y comprueba relaciones de inclusión o intersección.

La forma y tamaño de $`B`$ expresan qué escala y orientación se consideran relevantes. Un disco, una línea horizontal y una cruz producen efectos distintos.

### 6.5.2. Erosión

La erosión conserva posiciones donde el elemento estructurante cabe completamente dentro del foreground. Intuitivamente reduce regiones, elimina salientes pequeños y puede separar conexiones estrechas.

```math
A\ominus B=\{z: B_z\subseteq A\}.
```

### 6.5.3. Dilatación

La dilatación conserva posiciones donde el elemento estructurante intersecta el foreground:

```math
A\oplus B=\{z:(\hat B)_z\cap A\ne\varnothing\}.
```

Expande regiones, rellena pequeños huecos y conecta componentes cercanos.

### 6.5.4. Apertura

```math
A\circ B=(A\ominus B)\oplus B.
```

Elimina estructuras que no pueden contener $`B`$ y después recupera aproximadamente el tamaño de las restantes. Es útil para retirar ruido foreground pequeño.

### 6.5.5. Cierre

```math
A\bullet B=(A\oplus B)\ominus B.
```

Tiende a rellenar huecos pequeños y cerrar discontinuidades estrechas.

### 6.5.6. Gradiente morfológico

La diferencia entre dilatación y erosión resalta una banda alrededor de la frontera:

```math
G=(A\oplus B)-(A\ominus B).
```

### 6.5.7. Top-hat y black-hat

Top-hat resta una apertura a la imagen original para extraer estructuras brillantes pequeñas. Black-hat compara cierre y original para resaltar estructuras oscuras pequeñas. Son útiles para corregir fondos lentos antes de umbralizar.

### 6.5.8. Hit-or-miss

Hit-or-miss busca una configuración exacta de foreground y background. Es una herramienta básica de morfología binaria y la base conceptual de muchos algoritmos de adelgazamiento.

### 6.5.9. Morfología en escala de grises

Erosión y dilatación se generalizan a intensidad mediante mínimos y máximos locales. Ya no se modifica solo geometría binaria: también cambia la señal. Conviene distinguir claramente ambos usos.

### 6.5.10. Métrica geométrica y sesgo

Aplicar morfología antes de medir dimensiones puede sesgar la geometría. Si se erosiona una máscara para eliminar ruido y luego se mide diámetro, el objeto queda sistemáticamente más pequeño. Para metrología debe cuantificarse ese efecto o medir sobre una representación más cercana a los datos originales.

### Implementación práctica prevista — morfología como herramienta geométrica

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. aplicar erosión, dilatación, apertura y cierre con elementos estructurantes de varias formas y tamaños
2. mostrar un ejemplo donde una línea horizontal preserve estructuras distintas de un disco
3. utilizar top-hat/black-hat para compensar una iluminación no uniforme antes de umbralizar
4. comparar gradiente morfológico con Canny sobre una máscara y sobre una imagen de gris
5. medir cómo la morfología altera área y perímetro de objetos para evitar usarla sin evaluar sesgo

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- rejilla operación×elemento estructurante
- resultados top-hat/black-hat
- curva área/perímetro frente a iteraciones
- ejemplo de conexión o separación de componentes

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- La morfología estudia formas mediante un elemento estructurante $`B`$.

### ➡️ Siguiente lectura recomendada

Continúa con [6.6. Componentes conexas, medidas y postprocesado](#6-6-componentes).

<a id="6-6-componentes"></a>

## 6.6. Componentes conexas, medidas y postprocesado

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.6. Componentes conexas, medidas y postprocesado"]
    A --> I1["6.6.1. Etiquetado de componentes"]
    A --> I2["6.6.2. Estadísticas por componente"]
    A --> I3["6.6.3. Filtrado por área"]
    A --> I4["6.6.4. Filtrado por posición"]
    A --> I5["6.6.5. Agujeros"]
    A --> I6["6.6.6. Separar objetos pegados"]
    A --> I7["6.6.7. Medición en píxeles y en unidades físicas"]
    A --> I8["6.6.8. Máscara y original"]
```


### 6.6.1. Etiquetado de componentes

Después de una máscara binaria, `connectedComponents` asigna un identificador a cada región conectada. A diferencia de contornos, la representación se basa directamente en pertenencia de píxeles.

El resultado depende de conectividad 4/8. La misma máscara puede tener distinto número de objetos según la elección.

### 6.6.2. Estadísticas por componente

Para cada componente pueden calcularse:

- área en píxeles;
- bounding box;
- centroide;
- posición relativa;
- relación de aspecto;
- solidez/circularidad al extraer contorno;
- intensidad media sobre la imagen original.

Esto permite convertir una máscara ruidosa en una lista de candidatos estructurados.

### 6.6.3. Filtrado por área

Eliminar componentes menores de $`A_{min}`$` es una técnica simple de denoising. Pero `$`A_{min}`$ debe relacionarse con resolución y tamaño mínimo del objeto. Un valor fijo copiado de otra cámara puede eliminar objetos reales.

### 6.6.4. Filtrado por posición

En sistemas conocidos, ciertas regiones son físicamente imposibles: detecciones por encima de un horizonte, fuera de una bandeja o lejos de una línea de producción. Una ROI geométrica puede ser más robusta que ajustar thresholds de intensidad para evitar falsos positivos.

### 6.6.5. Agujeros

Una componente puede contener agujeros. Para determinadas tareas deben rellenarse; para otras, el agujero es una característica discriminativa. `floodFill`, jerarquía de contornos o operaciones morfológicas permiten manejarlos, pero la decisión depende del objeto.

### 6.6.6. Separar objetos pegados

Cuando dos objetos se tocan, connected components devuelve uno. Watershed, transformada de distancia o análisis de concavidades pueden separarlos. El postprocesado debe distinguir "ruido que conecta" de "contacto real".

### 6.6.7. Medición en píxeles y en unidades físicas

Área de píxeles no es área física constante bajo perspectiva. Para una superficie plana calibrada puede rectificarse o aplicar una homografía para medir en un plano métrico. Para objetos 3D, una medida 2D necesita un modelo de profundidad.

### 6.6.8. Máscara y original

La máscara suele indicar **dónde** medir, pero la característica puede extraerse del original. Por ejemplo, segmentar una pieza y después medir color promedio en CIELAB sobre los píxeles originales. No es necesario destruir información convirtiendo toda la pipeline a binario.

### 6.6.9. Tracking de componentes

En vídeo, componentes pueden asociarse entre frames mediante proximidad, IoU o modelos de movimiento. Este tracking por blobs es distinto de KLT/features, aunque ambos resuelven correspondencias temporales a niveles diferentes.

### 6.6.10. Criterios de error

Para una segmentación aplicada a metrología conviene guardar no solo IoU, sino:

- error de centroide;
- error de área;
- error de diámetro/longitud;
- tasa de split (un objeto→varios);
- tasa de merge (varios→uno);
- falsos componentes por frame.


### 📝 Mini resumen

- Después de una máscara binaria, connectedComponents asigna un identificador a cada región conectada.


## 📝 Mini resumen del apartado 6

- **6.1. Qué significa segmentar una imagen**
- **6.2. Umbralización global, Otsu y umbralización adaptativa**
- **6.3. Contornos, Hough y segmentación basada en fronteras**
- **6.4. Regiones, watershed, clustering y superpíxeles**
- **6.5. Erosión, dilatación, apertura, cierre y transformaciones morfológicas**
- **6.6. Componentes conexas, medidas y postprocesado**

<a id="7-representacion"></a>

# 7. Representación y descripción de formas y regiones

Después de segmentar aparece una pregunta distinta: **¿cómo representamos lo obtenido?**. Una máscara completa puede ser demasiado grande; un contorno conserva frontera pero no textura interna; un vector de descriptores resume propiedades y permite comparar objetos.

La representación adecuada depende de qué invariancias se desean. Si la tarea debe ignorar traslación, rotación o escala, el descriptor debería diseñarse o normalizarse en consecuencia.

## Bibliografía y enlaces de interés

- [OpenCV — Structural Analysis and Shape Descriptors](https://docs.opencv.org/4.x/d3/dc0/group__imgproc__shape.html): contornos, momentos, convexidad y componentes.
- [Gonzalez & Woods — Digital Image Processing](https://www.imageprocessingplace.com/): representación de fronteras, regiones, momentos y morfología.
- [OpenCV ximgproc](https://docs.opencv.org/4.x/df/d2d/group__ximgproc.html): algoritmos adicionales como thinning y superpíxeles según instalación.
- [Hu, 1962 — Visual Pattern Recognition by Moment Invariants](https://doi.org/10.1109/TIT.1962.1057692): origen de los invariantes de Hu.

<a id="7-1-contornos"></a>


## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    A["7. Representación y descripción de formas y regiones"]
    A --> S1["7.1. Contornos, código cadena y aproximación poligonal"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#7-1-contornos" "Ir a 7.1. Contornos, código cadena y aprox…"
    A --> S2["7.2. Descriptores geométricos, momentos y forma"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#7-2-descriptores-forma" "Ir a 7.2. Descriptores geométricos, moment…"
    A --> S3["7.3. Esqueletos, topología y cerco convexo"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#7-3-esqueleto-topologia" "Ir a 7.3. Esqueletos, topología y cerco co…"
    A --> S4["7.4. Textura y descriptores de región"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#7-4-textura" "Ir a 7.4. Textura y descriptores de región"
    A --> S5["7.5. Invariancia, normalización y selección de descript…"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#7-5-invariancia" "Ir a 7.5. Invariancia, normalización y sel…"
```

<a id="7-1-contornos-codigo-cadena-y-aproximacion-poligonal"></a>

## 7.1. Contornos, código cadena y aproximación poligonal

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.1. Contornos, código cadena y aproximación poligonal"]
    A --> I1["7.1.1. Representar una frontera"]
    A --> I2["7.1.2. Código cadena de Freeman"]
    A --> I3["7.1.3. Perímetro digital"]
    A --> I4["7.1.4. Douglas–Peucker"]
    A --> I5["7.1.5. División y fusión"]
    A --> I6["7.1.6. Signatura de una forma"]
    A --> I7["7.1.7. Ajuste de rectas, elipses y primitivas"]
    A --> I8["7.1.8. Contorno y resolución"]
```


### 7.1.1. Representar una frontera

Un contorno puede almacenarse como secuencia ordenada de puntos. Una representación densa conserva detalle, pero ocupa más memoria y contiene irregularidades de píxel. Una aproximación simplificada reduce puntos y puede ser más útil para geometría.

### 7.1.2. Código cadena de Freeman

En una rejilla, el desplazamiento entre puntos consecutivos puede codificarse mediante una dirección discreta. En 8-conectividad se utilizan ocho símbolos. El código depende del punto inicial y orientación; diferencias entre símbolos consecutivos pueden proporcionar invariancia aproximada a rotación discreta.

<img height="200" alt="Direcciones de un código cadena" src="https://github.com/user-attachments/assets/2b3fb718-de6a-4165-9426-843f8b4ce3fe" />

El código cadena es compacto, pero muy sensible a ruido de frontera: un píxel adicional puede insertar varios cambios de dirección.

### 7.1.3. Perímetro digital

Contar puntos no equivale a medir longitud euclídea. En un contorno 8-conexo, pasos horizontales/verticales miden 1 y diagonales $`\sqrt2`$ en unidades de píxel. La estimación sigue estando sesgada por discretización.

### 7.1.4. Douglas–Peucker

`approxPolyDP` utiliza una variante del algoritmo Douglas–Peucker. Dada una tolerancia $`\epsilon`$, sustituye una polilínea por menos segmentos manteniendo la desviación máxima acotada.

Un $`\epsilon`$ fijo en píxeles no es invariante a escala de imagen; suele relacionarse con el perímetro o con una magnitud física esperada.

### 7.1.5. División y fusión

Los métodos clásicos de split-and-merge alternan dos operaciones: dividir segmentos cuya aproximación lineal produce demasiado error y fusionar segmentos vecinos compatibles. La idea sigue siendo relevante para simplificar contornos y detectar estructuras lineales.

<img height="250" alt="Aproximación de un contorno por división de segmentos" src="https://github.com/user-attachments/assets/c4bd1342-f8f7-4063-be3f-848137d7ad3c" />

### 7.1.6. Signatura de una forma

Una signatura convierte una frontera 2D en una función 1D, por ejemplo distancia radial desde el centroide frente al ángulo. Puede facilitar comparación, pero una forma muy cóncava puede intersectar un mismo rayo varias veces y hacer la representación ambigua.

<img height="250" alt="Signatura radial de una forma" src="https://github.com/user-attachments/assets/19567464-1c70-440d-b3cc-33a879466906" />

### 7.1.7. Ajuste de rectas, elipses y primitivas

En vez de conservar todo el contorno, una región puede aproximarse mediante una primitiva paramétrica. Ajustar una elipse proporciona centro, ejes y orientación. El modelo es extremadamente compacto, pero solo es válido si la forma se aproxima razonablemente a esa primitiva.

### 7.1.8. Contorno y resolución

La frontera observada depende de resolución, antialiasing y umbralización. Antes de comparar perímetros entre cámaras o escalas distintas se deben convertir medidas a unidades coherentes y analizar el error de discretización.

### Implementación práctica prevista — representaciones de contorno y aproximación poligonal

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. extraer un contorno y representarlo como puntos, código cadena y polígono simplificado
2. variar epsilon de Douglas–Peucker y medir número de vértices y error de aproximación
3. calcular una signatura radial y mostrar un caso convexo y uno cóncavo donde aparezcan limitaciones
4. ajustar recta, círculo y elipse a datos adecuados y comparar residuos
5. repetir las medidas después de cambiar resolución para estudiar discretización

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- contorno original y aproximaciones superpuestas
- gráfica error vs número de vértices
- código cadena visualizado por colores de dirección
- signaturas de varias formas

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Un contorno puede almacenarse como secuencia ordenada de puntos.

### ➡️ Siguiente lectura recomendada

Continúa con [7.2. Descriptores geométricos, momentos y forma](#7-2-descriptores-forma).

<a id="7-2-descriptores-forma"></a>

## 7.2. Descriptores geométricos, momentos y forma

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.2. Descriptores geométricos, momentos y forma"]
    A --> I1["7.2.1. Descriptores escalares básicos"]
    A --> I2["7.2.2. Momentos geométricos"]
    A --> I3["7.2.3. Momentos centrales"]
    A --> I4["7.2.4. Invariantes de Hu"]
    A --> I5["7.2.5. Descriptores de Fourier de frontera"]
    A --> I6["7.2.6. Convexidad y defectos de convexidad"]
    A --> I7["7.2.7. Descriptor y discriminación"]
    A --> I8["7.2.8. Normalización antes de comparar"]
```


### 7.2.1. Descriptores escalares básicos

A partir de una región pueden calcularse:

- área;
- perímetro;
- bounding box;
- diámetro equivalente;
- aspect ratio;
- extensión $`A/A_{bbox}`$;
- solidez $`A/A_{hull}`$;
- circularidad.

Una circularidad habitual es

```math
C=\frac{4\pi A}{P^2},
```

que vale 1 para un círculo continuo ideal y disminuye para formas menos compactas. En imágenes discretas puede alejarse de 1 incluso para un círculo rasterizado.

### 7.2.2. Momentos geométricos

Los momentos de una imagen binaria o función $`I(x,y)`$ son

```math
m_{pq}=\sum_x\sum_y x^p y^q I(x,y).
```

El área es $`m_{00}`$ y el centroide:

```math
\bar x=\frac{m_{10}}{m_{00}},\qquad
\bar y=\frac{m_{01}}{m_{00}}.
```

### 7.2.3. Momentos centrales

Para eliminar dependencia de traslación se calculan respecto al centroide:

```math
\mu_{pq}=\sum_x\sum_y(x-\bar x)^p(y-\bar y)^q I(x,y).
```

Momentos normalizados reducen además dependencia de escala.

### 7.2.4. Invariantes de Hu

Hu combinó momentos normalizados en siete expresiones invariantes bajo traslación, escala y rotación en el modelo continuo. Los valores pueden cubrir muchos órdenes de magnitud, por lo que suele utilizarse una transformación logarítmica para comparación.

En imágenes discretas e imperfectas la invariancia es aproximada; ruido de segmentación puede afectar especialmente a momentos de orden alto.

### 7.2.5. Descriptores de Fourier de frontera

Si una frontera se representa como secuencia compleja

```math
z(k)=x(k)+jy(k),
```

su DFT produce coeficientes que describen frecuencias de la forma. Coeficientes de baja frecuencia capturan geometría global y altas frecuencias detalle fino.

Normalizar traslación, escala y rotación permite comparar formas independientemente de pose 2D. La elección de cuántos coeficientes conservar actúa como control de complejidad.

### 7.2.6. Convexidad y defectos de convexidad

El **convex hull** es el menor conjunto convexo que contiene una región. Comparar el contorno con su hull permite detectar entrantes. Los defectos de convexidad son útiles para analizar formas articuladas o huecos entre salientes.

### 7.2.7. Descriptor y discriminación

Un descriptor debe conservar diferencias relevantes y descartar variaciones irrelevantes. Área sola puede distinguir objetos de tamaños diferentes, pero falla si la escala cambia. Hu puede soportar rotación, pero quizá no distinga texturas. La selección depende del problema.

### 7.2.8. Normalización antes de comparar

Al combinar varios descriptores en un vector, sus escalas numéricas pueden ser muy distintas. Una distancia euclídea sin normalización hará que la característica de mayor rango domine. Esta consideración enlaza con reconocimiento de patrones, cuya teoría completa se mantiene en la hoja independiente correspondiente.

### Implementación práctica prevista — descriptores de forma e invariancia

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. calcular descriptores básicos, momentos, Hu y hull sobre un conjunto de formas
2. aplicar traslación, rotación y escala conocidas para estudiar qué descriptores permanecen aproximadamente invariantes
3. introducir ruido de frontera y evaluar sensibilidad
4. reconstruir aproximadamente una frontera usando distintos números de coeficientes de Fourier
5. comparar distancias entre vectores normalizados y sin normalizar

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- tabla de descriptores para cada transformación
- gráfica de error de invariancia
- hull y defectos de convexidad
- reconstrucciones con 4, 8, 16 y más coeficientes de Fourier

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- A partir de una región pueden calcularse:

### ➡️ Siguiente lectura recomendada

Continúa con [7.3. Esqueletos, topología y cerco convexo](#7-3-esqueleto-topologia).

<a id="7-3-esqueleto-topologia"></a>

## 7.3. Esqueletos, topología y cerco convexo

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.3. Esqueletos, topología y cerco convexo"]
    A --> I1["7.3.1. Esqueleto medial"]
    A --> I2["7.3.2. Adelgazamiento"]
    A --> I3["7.3.3. Sensibilidad al ruido"]
    A --> I4["7.3.4. Puntos finales y bifurcaciones"]
    A --> I5["7.3.5. Número de Euler"]
    A --> I6["7.3.6. Convex hull"]
    A --> I7["7.3.7. Poda"]
    A --> I8["Implementación práctica prevista — esqueleto, topología…"]
```


### 7.3.1. Esqueleto medial

El eje medial representa centros de discos máximos inscritos en una región. Intuitivamente recoge la estructura "central" y el grosor local.

<img height="260" alt="Transformación de eje medial de una región" src="https://github.com/user-attachments/assets/769ba80d-2d18-45b7-b5fc-d7947116f419" />

La transformada de distancia es una vía natural para obtenerlo: los puntos del esqueleto aparecen asociados a crestas o posiciones equidistantes de múltiples puntos de frontera.

### 7.3.2. Adelgazamiento

Algoritmos como Zhang–Suen eliminan iterativamente píxeles de borde cumpliendo reglas locales que intentan preservar conectividad. El resultado busca líneas de un píxel de anchura.

El adelgazamiento no es idéntico al eje medial euclídeo; son conceptos relacionados pero con criterios diferentes.

### 7.3.3. Sensibilidad al ruido

Una pequeña irregularidad de frontera puede crear una rama larga en el esqueleto. Por ello suele ser necesario suavizar contorno o podar ramas cortas basándose en longitud, persistencia o significado geométrico.

### 7.3.4. Puntos finales y bifurcaciones

En un esqueleto binario, el número de vecinos permite detectar extremos y bifurcaciones. Estos puntos convierten la forma en un grafo. Si posteriormente se necesita teoría de grafos, la fuente canónica es la wiki de [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos).

### 7.3.5. Número de Euler

Una característica topológica es

```math
\chi=C-H,
```

con $`C`$` número de componentes conexas y `$`H`$ número de agujeros. Dos regiones pueden tener forma geométrica distinta pero misma topología, o viceversa.

### 7.3.6. Convex hull

El cerco convexo simplifica una forma ignorando concavidades. Es útil como referencia para solidez, defectos de convexidad y normalización de signaturas, pero elimina información que puede ser precisamente la que distingue objetos.

### 7.3.7. Poda

Podar un esqueleto elimina ramas consideradas espurias. Un criterio puramente de longitud puede borrar estructuras reales pequeñas; conviene relacionar el umbral con escala física o persistencia durante varias etapas de suavizado.

### Implementación práctica prevista — esqueleto, topología y representación como grafo

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. calcular transformada de distancia y esqueleto de varias regiones binarias
2. comparar skeleton medial con thinning iterativo
3. detectar extremos y bifurcaciones y convertir el esqueleto en un grafo simple
4. añadir ruido de frontera para mostrar aparición de ramas espurias y aplicar poda controlada
5. calcular número de Euler y convex hull para varias formas

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- mapa de distancia coloreado
- esqueleto superpuesto a la forma
- grafo con nodos de bifurcación y extremos
- comparación antes/después de poda

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- El eje medial representa centros de discos máximos inscritos en una región.

### ➡️ Siguiente lectura recomendada

Continúa con [7.4. Textura y descriptores de región](#7-4-textura).

<a id="7-4-textura"></a>

## 7.4. Textura y descriptores de región

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.4. Textura y descriptores de región"]
    A --> I1["7.4.1. Qué es textura"]
    A --> I2["7.4.2. Estadísticas de primer orden"]
    A --> I3["7.4.3. Matriz de co-ocurrencia"]
    A --> I4["7.4.4. Local Binary Patterns"]
    A --> I5["7.4.5. Filtros de Gabor"]
    A --> I6["7.4.6. Textura multiescala"]
    A --> I7["7.4.7. PCA/Hotelling"]
    A --> I8["7.4.8. Textura en robótica"]
```


### 7.4.1. Qué es textura

La textura describe organización local de intensidades o colores: rugosidad, periodicidad, orientación, granularidad o repetición. No existe una única definición matemática porque diferentes tareas consideran relevantes propiedades distintas.

### 7.4.2. Estadísticas de primer orden

El histograma de una ROI permite calcular media, varianza, entropía, asimetría y curtosis. Estas medidas ignoran posición espacial. Dos texturas con el mismo histograma pero patrones diferentes son indistinguibles mediante estadísticas de primer orden.

### 7.4.3. Matriz de co-ocurrencia

Una GLCM cuenta con qué frecuencia aparecen pares de niveles separados por un desplazamiento. De ella se derivan contraste, homogeneidad, energía y correlación. Al cambiar distancia y orientación se exploran estructuras a distintas escalas.

La cuantificación de niveles es importante: una GLCM 256×256 puede ser dispersa y sensible al ruido; reducir niveles estabiliza estimación pero pierde detalle radiométrico.

### 7.4.4. Local Binary Patterns

LBP compara vecinos con el píxel central y codifica un patrón binario. Es sencillo y relativamente robusto a transformaciones monotónicas de intensidad. Histogramas de LBP sobre regiones se utilizan como descriptor de textura.

La variante uniforme reduce dimensionalidad agrupando patrones con pocas transiciones.

### 7.4.5. Filtros de Gabor

Un banco de Gabor responde a frecuencias y orientaciones concretas. Se aproxima a detectores locales de textura orientada y conecta la interpretación espacial con frecuencia.

### 7.4.6. Textura multiescala

Una textura que parece granular a alta resolución puede parecer uniforme a baja resolución. Por ello los descriptores deben indicar la escala de análisis. Pirámides y bancos de filtros permiten integrar varias.

### 7.4.7. PCA/Hotelling

La transformada de Hotelling o PCA encuentra direcciones ortogonales de máxima varianza en un conjunto de vectores. Puede reducir dimensionalidad de descriptores de región, pero sus componentes dependen del dataset y del preprocesado. La teoría estadística detallada corresponde mejor a Métodos Matemáticos/IA; aquí se utiliza como herramienta de representación.

### 7.4.8. Textura en robótica

Textura puede distinguir materiales, mejorar segmentación de suelo o aportar puntos a métodos de correspondencia. Sin embargo, las texturas cambian con iluminación, escala y perspectiva; un descriptor debe evaluarse en las condiciones reales de operación.

### Implementación práctica prevista — descriptores clásicos de textura

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. construir un pequeño dataset de ROIs con texturas distintas y condiciones de iluminación controladas
2. comparar histogramas, GLCM, LBP y respuestas de un banco de Gabor
3. variar escala y orientación para estudiar invariancia
4. reducir dimensionalidad con PCA únicamente como visualización del espacio de características
5. relacionar los descriptores con una tarea simple de comparación o clustering sin convertir esta sección en una explicación de clasificación

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- ROIs de textura
- matrices GLCM y estadísticas
- histogramas LBP
- respuestas Gabor por orientación
- proyección PCA 2D de las características

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- La textura describe organización local de intensidades o colores: rugosidad, periodicidad, orientación, granularidad o repetición.

### ➡️ Siguiente lectura recomendada

Continúa con [7.5. Invariancia, normalización y selección de descriptores](#7-5-invariancia).

<a id="7-5-invariancia"></a>

## 7.5. Invariancia, normalización y selección de descriptores

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.5. Invariancia, normalización y selección de descript…"]
    A --> I1["7.5.1. Invariante frente a covariante"]
    A --> I2["7.5.2. Traslación"]
    A --> I3["7.5.3. Escala"]
    A --> I4["7.5.4. Rotación"]
    A --> I5["7.5.5. Reflexión"]
    A --> I6["7.5.6. Perspectiva"]
    A --> I7["7.5.7. Sensibilidad frente a discriminación"]
    A --> I8["7.5.8. Escalado de características"]
```


### 7.5.1. Invariante frente a covariante

Un descriptor **invariante** produce aproximadamente el mismo valor tras una transformación. Un detector puede ser **covariante**: la posición detectada se transforma de manera predecible con la imagen. En visión local, primero se detecta una región covariante y después se normaliza para calcular un descriptor más invariante.

### 7.5.2. Traslación

Momentos centrales eliminan traslación porque se expresan respecto al centroide. Descriptores locales eliminan posición global al trabajar en un parche centrado en el keypoint.

### 7.5.3. Escala

Dividir longitudes por una medida de tamaño —perímetro, diámetro, escala del keypoint— puede producir invariancia a escala. Pero si esa medida es ruidosa, el error afecta a todos los descriptores normalizados.

### 7.5.4. Rotación

Puede eliminarse alineando la forma con un eje principal o expresando magnitudes respecto a una orientación estimada. Para formas simétricas, el eje puede ser ambiguo o cambiar 180°, por lo que la normalización debe considerar simetrías.

### 7.5.5. Reflexión

Muchos invariantes a rotación no son invariantes a espejo. Según la tarea, una forma reflejada puede ser la misma clase o no. Debe decidirse explícitamente.

### 7.5.6. Perspectiva

Un descriptor de forma 2D no suele ser invariante a perspectiva fuerte de un objeto 3D. Si el objeto es plano, una homografía puede rectificar antes de describir. Si es 3D, se necesitan vistas múltiples o modelos más complejos.

### 7.5.7. Sensibilidad frente a discriminación

Hacer un descriptor muy invariante elimina variación, pero puede eliminar también información necesaria para distinguir clases. Si dos objetos solo se diferencian por orientación, normalizar orientación los vuelve indistinguibles.

### 7.5.8. Escalado de características

Antes de una distancia multivariable, cada componente puede estandarizarse:

```math
z_i=\frac{x_i-\mu_i}{\sigma_i}.
```

La media/desviación deben estimarse sobre un conjunto de entrenamiento/referencia y conservarse para datos futuros. Normalizar cada muestra de forma independiente cambia el significado.

### 7.5.9. Correlación entre descriptores

Área, perímetro y diámetro pueden estar fuertemente correlacionados. Añadir todos no proporciona necesariamente más información. PCA o análisis de correlación ayudan a detectar redundancia, aunque la selección final debe considerar interpretabilidad.

### 7.5.10. Robustez a segmentación

Los descriptores de forma dependen de la máscara. Antes de compararlos, se debe perturbar la frontera dentro del error esperado y observar cuánto cambian. Un descriptor teóricamente invariante pero extremadamente sensible a un píxel puede ser poco útil.

### 7.5.11. Descriptor compacto vs representación completa

Un vector de diez números es fácil de almacenar y comparar, pero no permite reconstruir la forma original. Un contorno denso preserva más información. La representación debe elegirse según si se busca reconocimiento, medición, visualización o procesamiento posterior.

### 7.5.12. Conexión con Reconocimiento de Patrones

Una vez se dispone de vectores de características y se desea entrenar clasificadores, clustering o fronteras de decisión, el tema deja de ser principalmente descripción de imagen y pasa a [[Reconocimiento-de-Patrones]]. Esta separación evita duplicar teoría estadística/IA en OpenCV.


### 📝 Mini resumen

- Un descriptor invariante produce aproximadamente el mismo valor tras una transformación.


## 📝 Mini resumen del apartado 7

- **7.1. Contornos, código cadena y aproximación poligonal**
- **7.2. Descriptores geométricos, momentos y forma**
- **7.3. Esqueletos, topología y cerco convexo**
- **7.4. Textura y descriptores de región**
- **7.5. Invariancia, normalización y selección de descriptores**

<a id="8-features"></a>

# 8. Puntos de interés, descriptores locales y correspondencias

Los puntos de interés permiten reemplazar millones de píxeles por un conjunto mucho menor de observaciones distintivas. Para que sean útiles en geometría multivista deben cumplir dos propiedades diferentes:

1. **detectabilidad/repetibilidad:** la misma estructura debería volver a detectarse en otra imagen;
2. **descriptividad:** su entorno debería poder distinguirse de otros candidatos.

Por eso conviene separar siempre **detector** y **descriptor**, aunque algunos algoritmos —SIFT u ORB— proporcionen ambos dentro de una misma familia.

Los features son esenciales en panoramas, seguimiento, PnP, reconstrucción y SLAM. Sin embargo, una gran cantidad de features no implica buena geometría: importa su distribución, precisión de localización, tasa de outliers y diversidad espacial.

## Bibliografía y enlaces de interés

- [Harris & Stephens, 1988 — *A Combined Corner and Edge Detector*](https://www.bmva-archive.org.uk/bmvc/1988/avc-88-023.pdf): detector clásico de esquinas.
- [Lowe, 2004 — SIFT](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf): artículo de referencia de SIFT.
- [Rosten & Drummond — FAST](https://www.edwardrosten.com/work/fast.html): detector FAST y desarrollos asociados.
- [Rublee et al., 2011 — ORB](https://doi.org/10.1109/ICCV.2011.6126544): ORB como alternativa binaria rápida a SIFT/SURF.
- [OpenCV features2d](https://docs.opencv.org/4.x/d0/d13/classcv_1_1Feature2D.html): API común de detectores, descriptores y matching.

<a id="8-1-harris-klt"></a>


## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    A["8. Puntos de interés, descriptores locales y correspond…"]
    A --> S1["8.1. Harris, Shi–Tomasi y seguimiento KLT"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#8-1-harris-klt" "Ir a 8.1. Harris, Shi–Tomasi y seguimiento…"
    A --> S2["8.2. SIFT y SURF"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#8-2-sift-surf" "Ir a 8.2. SIFT y SURF"
    A --> S3["8.3. FAST, BRIEF, ORB, BRISK y AKAZE"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#8-3-orb-familia" "Ir a 8.3. FAST, BRIEF, ORB, BRISK y AKAZE"
    A --> S4["8.4. Matching: fuerza bruta, KNN, FLANN y ratio test"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#8-4-matching" "Ir a 8.4. Matching: fuerza bruta, KNN, FLA…"
    A --> S5["8.5. Verificación geométrica robusta y RANSAC"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#8-5-ransac" "Ir a 8.5. Verificación geométrica robusta…"
    A --> S6["8.6. Flujo óptico y correspondencias temporales"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#8-6-flujo-optico" "Ir a 8.6. Flujo óptico y correspondencias…"
    A --> S7["8.7. Diseño de una pipeline de features robusta"]
    click S7 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#8-7-pipeline-features" "Ir a 8.7. Diseño de una pipeline de featur…"
```

<a id="8-1-harris-shi-tomasi-y-seguimiento-klt"></a>

## 8.1. Harris, Shi–Tomasi y seguimiento KLT

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.1. Harris, Shi–Tomasi y seguimiento KLT"]
    A --> I1["8.1.1. Qué hace una esquina útil"]
    A --> I2["8.1.2. Error de desplazamiento"]
    A --> I3["8.1.3. Interpretación mediante autovalores"]
    A --> I4["8.1.4. Respuesta de Harris"]
    A --> I5["8.1.5. Supresión de no máximos"]
    A --> I6["8.1.6. Shi–Tomasi"]
    A --> I7["8.1.7. Subpixel corner refinement"]
    A --> I8["8.1.8. KLT/Lucas–Kanade"]
```


### 8.1.1. Qué hace una esquina útil

Si una pequeña ventana se desplaza sobre una región plana, su apariencia cambia poco en cualquier dirección. Sobre un borde cambia mucho al moverse perpendicularmente, pero poco al desplazarse a lo largo del borde. Cerca de una esquina cambia en ambas direcciones.

<img height="180" alt="Respuesta conceptual de región plana, borde y esquina" src="https://github.com/user-attachments/assets/e8d6fdde-6548-4b78-abb7-5089ffc588df" />

Esta idea permite definir un detector a partir de cambios locales de intensidad.

### 8.1.2. Error de desplazamiento

Para una ventana $`w`$:

```math
E(u,v)=\sum_{x,y}w(x,y)
\left[I(x+u,y+v)-I(x,y)\right]^2.
```

Usando Taylor de primer orden:

```math
I(x+u,y+v)\approx I(x,y)+I_xu+I_yv.
```

Se obtiene

```math
E(u,v)\approx
\begin{bmatrix}u&v\end{bmatrix}
M
\begin{bmatrix}u\\v\end{bmatrix},
```

con

```math
M=\sum w(x,y)
\begin{bmatrix}
I_x^2&I_xI_y\\
I_xI_y&I_y^2
\end{bmatrix}.
```

$`M`$ es el tensor de segundo momento o *structure tensor*.

### 8.1.3. Interpretación mediante autovalores

Sean $`\lambda_1,\lambda_2`$` los autovalores de `$`M`$:

- ambos pequeños → región plana;
- uno grande y otro pequeño → borde;
- ambos grandes → esquina.

<img height="230" alt="Interpretación de autovalores del tensor de estructura" src="https://github.com/user-attachments/assets/b861426b-da60-48f9-bbbd-2d6ea70aae6c" />

El análisis de autovalores conecta Harris con KLT y Shi–Tomasi: todos aprovechan la misma geometría local de gradientes.

### 8.1.4. Respuesta de Harris

Harris evita calcular explícitamente autovalores mediante

```math
R=\det(M)-k\,\operatorname{tr}(M)^2.
```

Esquinas producen respuestas positivas grandes, bordes suelen producir respuestas negativas y regiones planas valores pequeños.

El parámetro $`k`$ controla el compromiso y suele estar alrededor de 0.04–0.06, pero el umbral final depende de escala e intensidad.

### 8.1.5. Supresión de no máximos

Una respuesta continua produce grupos de píxeles alrededor de una esquina. La supresión de no máximos conserva máximos locales y evita múltiples detecciones de la misma estructura.

<img height="240" alt="Respuesta local y supresión de no máximos en Harris" src="https://github.com/user-attachments/assets/8163112b-d344-4753-9b3a-97b0dd31db8a" />

### 8.1.6. Shi–Tomasi

Shi–Tomasi propone como puntuación

```math
R=\min(\lambda_1,\lambda_2).
```

La interpretación es directa: una característica es buena si el cambio es fuerte en las dos direcciones. OpenCV utiliza esta idea en `goodFeaturesToTrack`.

### 8.1.7. Subpixel corner refinement

La localización entera de una esquina limita precisión geométrica. Refinar subpíxel mejora PnP, calibración y tracking. La precisión real sigue dependiendo de ruido, blur y textura.

### 8.1.8. KLT/Lucas–Kanade

Lucas–Kanade asume constancia de brillo y desplazamiento pequeño. Para un punto en movimiento:

```math
I(x+u,y+v,t+\Delta t)\approx I(x,y,t).
```

Linealizando:

```math
I_xu+I_yv+I_t=0.
```

Una sola ecuación no determina $`(u,v)`$. Se resuelve sobre una ventana suponiendo movimiento aproximadamente común, lo que conduce de nuevo a un sistema cuya matriz normal contiene el structure tensor.

### 8.1.9. Problema de apertura

Sobre un borde recto solo se observa el movimiento perpendicular al borde; la componente tangencial es ambigua. Una esquina proporciona gradientes en varias direcciones y permite resolver mejor el flujo. Por eso Shi–Tomasi selecciona puntos adecuados para KLT.

### 8.1.10. Flujo piramidal

La linealización supone desplazamientos pequeños. Una pirámide de imagen estima primero el movimiento en baja resolución y lo refina en niveles más finos, permitiendo desplazamientos mayores.

### 8.1.11. Forward-backward check

Puede seguirse un punto $`t\rightarrow t+1`$` y después volver `$`t+1\rightarrow t`$. Si el punto final queda lejos del original, el tracking es sospechoso. Es una verificación simple y efectiva.

### 8.1.12. Distribución espacial

Seleccionar únicamente las esquinas de mayor respuesta puede concentrar todos los puntos en una zona muy texturada. Para estimación de pose suele ser mejor una distribución amplia. Se pueden imponer celdas espaciales o distancias mínimas entre features.

### Implementación práctica prevista — Harris, Shi–Tomasi y KLT

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. calcular explícitamente gradientes, tensor de estructura, autovalores y respuesta Harris sobre una imagen
2. visualizar cómo regiones planas, bordes y esquinas ocupan zonas distintas en el plano λ1–λ2
3. comparar Harris y Shi–Tomasi y aplicar supresión de no máximos
4. seguir features Shi–Tomasi con Lucas–Kanade piramidal en una secuencia
5. aplicar forward-backward check y eliminar tracks incoherentes
6. comparar selección global de mejores puntos con selección distribuida por celdas

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- mapa Harris y puntos finales
- diagrama λ1–λ2
- tracks dibujados sobre vídeo
- errores forward-backward coloreados
- mapa de densidad espacial de features

**Vídeo previsto:**

Vídeo con tracks KLT, longitud de trayectoria y estado válido/rechazado de cada feature.

**Criterios de validación:**

- el programa debe conservar derivadas con signo y precisión suficiente
- los tracks rechazados se visualizarán para entender el criterio

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Si una pequeña ventana se desplaza sobre una región plana, su apariencia cambia poco en cualquier dirección.

### ➡️ Siguiente lectura recomendada

Continúa con [8.2. SIFT y SURF](#8-2-sift-surf).

<a id="8-2-sift-surf"></a>

## 8.2. SIFT y SURF

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.2. SIFT y SURF"]
    A --> I1["8.2.1. Por qué necesitamos escala"]
    A --> I2["8.2.2. Difference of Gaussians"]
    A --> I3["8.2.3. Octavas"]
    A --> I4["8.2.4. Extremos 3D en escala-espacio"]
    A --> I5["8.2.5. Refinamiento de localización"]
    A --> I6["8.2.6. Rechazo de respuestas tipo borde"]
    A --> I7["8.2.7. Asignación de orientación"]
    A --> I8["8.2.8. Descriptor SIFT"]
```


### 8.2.1. Por qué necesitamos escala

Un detector basado en una ventana fija observa estructuras distintas cuando un objeto se acerca o aleja. SIFT busca features en un **espacio de escalas**, de modo que cada keypoint lleva asociada una escala característica.

La construcción ideal utiliza una familia gaussiana:

```math
L(x,y,\sigma)=G(x,y,\sigma)*I(x,y).
```

### 8.2.2. Difference of Gaussians

SIFT aproxima la Laplaciana de Gauss mediante diferencias entre imágenes suavizadas:

```math
D(x,y,\sigma)=L(x,y,k\sigma)-L(x,y,\sigma).
```

Los extremos de $`D`$ se buscan comparando cada muestra con vecinos en su misma escala y escalas adyacentes.

<img height="280" alt="Pirámide de escala y Difference of Gaussians en SIFT" src="https://github.com/user-attachments/assets/ef9309e9-1cfd-4ae9-b2a2-51636b6c7d9c" />

### 8.2.3. Octavas

Al aumentar $`\sigma`$ llega un punto en que puede submuestrearse la imagen y continuar en una nueva octava. Esto reduce coste y permite cubrir un rango grande de escalas.

### 8.2.4. Extremos 3D en escala-espacio

Un candidato se compara con 26 vecinos: 8 de su imagen, 9 de la escala inferior y 9 de la superior. Un máximo o mínimo local es un candidato de keypoint.

### 8.2.5. Refinamiento de localización

Los candidatos se refinan mediante una aproximación local para estimar posición y escala submuestreo. Puntos de bajo contraste se descartan porque son inestables frente a ruido.

### 8.2.6. Rechazo de respuestas tipo borde

DoG puede producir extremos sobre bordes. SIFT analiza la Hessiana local y descarta puntos con curvatura principal muy desequilibrada, de modo similar a distinguir esquinas de bordes mediante autovalores.

### 8.2.7. Asignación de orientación

Alrededor del keypoint se calcula un histograma de orientaciones de gradiente. La orientación dominante define un marco local. Si existen varios picos relevantes, pueden generarse keypoints con la misma posición/escala y orientaciones distintas.

<img height="260" alt="Asignación de orientación local en SIFT" src="https://github.com/user-attachments/assets/36d8dbd0-f7dc-493e-87cf-a51e0813d6a1" />

### 8.2.8. Descriptor SIFT

El entorno se divide típicamente en una cuadrícula 4×4 y cada celda acumula un histograma de 8 orientaciones. El resultado tiene 128 componentes.

Los gradientes se expresan en el marco orientado del keypoint, proporcionando invariancia aproximada a rotación. El descriptor se normaliza y recorta para reducir sensibilidad a grandes cambios de contraste.

### 8.2.9. Distancia de descriptores

SIFT produce vectores de coma flotante; suele utilizarse distancia L2. Esto contrasta con ORB/BRIEF, cuyos descriptores binarios se comparan mediante Hamming.

### 8.2.10. Fortalezas y limitaciones de SIFT

Fortalezas:

- alta distintividad;
- buena invariancia a escala y rotación;
- robustez a cambios moderados de iluminación y perspectiva.

Limitaciones:

- más coste y memoria que descriptores binarios;
- no es invariante a deformaciones arbitrarias;
- repetición de textura puede producir matches ambiguos;
- blur, reflejos o cambios de viewpoint fuertes pueden reducir repetibilidad.

### 8.2.11. SURF

SURF fue diseñado para acelerar ideas similares usando filtros de caja y la imagen integral. Detecta blobs mediante aproximaciones de la Hessiana y construye descriptores basados en respuestas Haar.

<img height="260" alt="Aproximación de filtros de SURF" src="https://github.com/user-attachments/assets/dad17718-9268-43ac-9e12-a8bfcd572e9e" />

Su historia incluye restricciones de patente en versiones antiguas, por lo que en OpenCV puede depender de módulos contrib/nonfree y configuración. Para proyectos nuevos, SIFT —actualmente ampliamente disponible— y alternativas binarias suelen ser más prácticas.

### 8.2.12. No comparar detectores solo por número de puntos

Un detector que produce 5000 puntos no es necesariamente mejor que uno que produce 1000. Deben compararse:

- repetibilidad;
- precisión de localización;
- distribución;
- matches correctos;
- tiempo;
- memoria;
- calidad de la geometría estimada con ellos.

### Implementación práctica prevista — SIFT y comparación multiescala

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. visualizar explícitamente una pirámide gaussiana y varias imágenes DoG
2. mostrar candidatos antes y después de eliminar bajo contraste y respuestas de borde
3. dibujar keypoints con tamaño proporcional a escala y orientación
4. comparar matching SIFT bajo cambios de escala, rotación, iluminación y perspectiva
5. si SURF está disponible legal/técnicamente en el entorno, compararlo; si no, explicar la razón y mantener el ejemplo como opcional
6. medir no solo keypoints sino inliers geométricos y tiempo de cálculo

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- pirámide de escala
- keypoints antes/después de filtrado
- matches SIFT con inliers/outliers
- gráfica de repetibilidad/inliers frente a transformación
- tabla de coste y memoria

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Un detector basado en una ventana fija observa estructuras distintas cuando un objeto se acerca o aleja.

### ➡️ Siguiente lectura recomendada

Continúa con [8.3. FAST, BRIEF, ORB, BRISK y AKAZE](#8-3-orb-familia).

<a id="8-3-orb-familia"></a>

## 8.3. FAST, BRIEF, ORB, BRISK y AKAZE

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.3. FAST, BRIEF, ORB, BRISK y AKAZE"]
    A --> I1["8.3.1. FAST como detector de esquinas"]
    A --> I2["8.3.2. FAST no aporta descriptor"]
    A --> I3["8.3.3. Umbral FAST"]
    A --> I4["8.3.4. Non-maximum suppression en FAST"]
    A --> I5["8.3.5. BRIEF"]
    A --> I6["8.3.6. Sensibilidad de BRIEF a rotación"]
    A --> I7["8.3.7. ORB: Oriented FAST and Rotated BRIEF"]
    A --> I8["8.3.8. Centroide de intensidad"]
```


### 8.3.1. FAST como detector de esquinas

FAST evalúa un círculo de 16 píxeles alrededor de un candidato. Se considera esquina si existe un arco contiguo suficientemente largo cuyos píxeles son todos claramente más brillantes o más oscuros que el centro respecto a un umbral.

<img height="240" alt="Círculo de 16 píxeles utilizado por FAST" src="https://github.com/user-attachments/assets/497e07f2-f525-43fd-9518-ac92627a1f44" />

Su gran ventaja es velocidad. Las versiones optimizadas aprenden un árbol de decisión para comprobar primero posiciones más informativas y rechazar candidatos rápidamente.

### 8.3.2. FAST no aporta descriptor

FAST solo localiza puntos. Para correspondencias necesita combinarse con un descriptor, como BRIEF, o utilizarse dentro de una familia como ORB.

### 8.3.3. Umbral FAST

Un umbral pequeño detecta más puntos pero también respuestas débiles; uno grande conserva esquinas fuertes. En escenas con iluminación cambiante un valor fijo puede alterar mucho la densidad de features.

### 8.3.4. Non-maximum suppression en FAST

Varios píxeles cercanos pueden cumplir el test. Una puntuación de esquina y supresión de no máximos seleccionan representantes locales.

### 8.3.5. BRIEF

BRIEF convierte un parche en una cadena binaria mediante comparaciones de intensidad:

```math
\tau(p;a,b)=
\begin{cases}
1,&I(p+a)<I(p+b)\\
0,&\text{en otro caso}.
\end{cases}
```

Concatenando cientos de tests se obtiene un descriptor compacto. La comparación usa distancia de Hamming —número de bits diferentes— y puede implementarse muy eficientemente con XOR + popcount.

### 8.3.6. Sensibilidad de BRIEF a rotación

Si el parche rota, los pares $`(a,b)`$ ya no comparan las mismas estructuras. BRIEF básico no es invariante a rotación. ORB resuelve este problema orientando el patrón.

### 8.3.7. ORB: Oriented FAST and Rotated BRIEF

ORB combina:

1. una pirámide de imagen para escala;
2. FAST para detectar candidatos;
3. una puntuación tipo Harris para seleccionar buenos puntos;
4. orientación basada en centroide de intensidad;
5. BRIEF rotado según esa orientación;
6. un patrón de tests optimizado para alta varianza y baja correlación.

<img height="260" alt="Orientación y descriptor binario en ORB" src="https://github.com/user-attachments/assets/fc2f8af3-5911-47f9-9603-e65a29bcb46b" />

### 8.3.8. Centroide de intensidad

Los momentos de un parche permiten estimar una dirección desde el centro geométrico hacia el centroide de intensidad:

```math
m_{pq}=\sum x^p y^q I(x,y),
```

```math
\theta=\operatorname{atan2}(m_{01},m_{10}).
```

La orientación funciona bien cuando la distribución de intensidad tiene una dirección estable, pero puede ser ruidosa en parches simétricos o poco texturados.

### 8.3.9. WTA_K y norma Hamming

ORB puede generar tests que comparan más de dos posiciones dependiendo de `WTA_K`. Para configuraciones estándar se utiliza Hamming; otras requieren `NORM_HAMMING2`. La norma debe corresponder al formato del descriptor.

### 8.3.10. Distribución por niveles de pirámide

`scaleFactor` y `nlevels` determinan las escalas representadas. Un `scaleFactor` cercano a 1 produce niveles más densos pero aumenta coste; pocos niveles reducen rango de escala.

### 8.3.11. ORB y ORB-SLAM3

ORB-SLAM3 utiliza features ORB porque ofrecen un compromiso favorable entre velocidad, repetibilidad, memoria y matching binario. Sin embargo, la implementación concreta de ORB-SLAM3 incluye decisiones adicionales sobre distribución por rejilla, niveles y matching. Esos detalles se estudiarán en la hoja [[ORB-SLAM3]], no se duplican aquí.

### 8.3.12. BRISK

BRISK utiliza un patrón circular multiescala y tests binarios, con estimación de orientación a partir de pares de larga distancia. Ofrece invariancia a escala y rotación con descriptor binario.

### 8.3.13. AKAZE

AKAZE construye un espacio de escalas no lineal, que suaviza dentro de regiones preservando mejor fronteras que una difusión gaussiana lineal. Puede usar descriptor binario MLDB.

Es especialmente interesante didácticamente porque muestra que "espacio de escalas" no tiene que ser exclusivamente gaussiano.

### 8.3.14. Comparación conceptual

| Familia | Detector | Descriptor | Tipo | Escala | Rotación |
|---|---|---|---|---|---|
| FAST | FAST | — | — | no por sí solo | no |
| BRIEF | — | BRIEF | binario | depende del detector | no básico |
| ORB | FAST+pirámide | rBRIEF | binario | sí | sí |
| BRISK | AGAST/escala | BRISK | binario | sí | sí |
| AKAZE | no lineal | MLDB/KAZE | binario o float | sí | sí |
| SIFT | DoG | SIFT | float | sí | sí |

La tabla resume diseño, no calidad absoluta. El rendimiento depende de escena, plataforma y tarea geométrica.

### Implementación práctica prevista — FAST, BRIEF, ORB, BRISK y AKAZE

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. visualizar el test circular de FAST sobre puntos concretos y mostrar por qué algunos se aceptan o rechazan
2. construir un BRIEF didáctico con un patrón pequeño y representar cada test binario
3. mostrar cómo rotar el patrón BRIEF con la orientación de ORB
4. comparar ORB, BRISK y AKAZE bajo cambios de escala, rotación y blur
5. medir tiempo de detección, tiempo de descriptor, tamaño de descriptor, número de matches e inliers
6. estudiar el efecto de nfeatures, scaleFactor, nlevels y fastThreshold en ORB

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- círculo FAST con intensidades y arco aceptado
- patrón de tests BRIEF
- keypoint ORB con orientación
- matches por detector/descriptor
- gráficas rendimiento/precisión frente a parámetros

**Criterios de validación:**

- la distancia utilizada debe corresponder al descriptor (Hamming/L2)
- las comparaciones usarán la misma pareja de imágenes y criterios geométricos para ser justas

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- FAST evalúa un círculo de 16 píxeles alrededor de un candidato.

### ➡️ Siguiente lectura recomendada

Continúa con [8.4. Matching: fuerza bruta, KNN, FLANN y ratio test](#8-4-matching).

<a id="8-4-matching"></a>

## 8.4. Matching: fuerza bruta, KNN, FLANN y ratio test

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.4. Matching: fuerza bruta, KNN, FLANN y ratio test"]
    A --> I1["8.4.1. Problema de correspondencia local"]
    A --> I2["8.4.2. Fuerza bruta"]
    A --> I3["8.4.3. Cross-check"]
    A --> I4["8.4.4. KNN"]
    A --> I5["8.4.5. Ratio test de Lowe"]
    A --> I6["8.4.6. FLANN"]
    A --> I7["8.4.7. Matching aproximado"]
    A --> I8["8.4.8. Repetición de patrones"]
```


### 8.4.1. Problema de correspondencia local

Dado un descriptor $`d_i`$ en la imagen A, buscamos el descriptor más compatible en B. La operación produce candidatos, no correspondencias geométricamente garantizadas.

Un match contiene normalmente índices de query/train, distancia y, a veces, información adicional. La distancia debe interpretarse según descriptor.

### 8.4.2. Fuerza bruta

Brute Force compara cada descriptor de A con todos los de B. Si hay $`N`$` y `$`M`$` descriptores, el coste es aproximadamente `$`O(NM)`$. Para conjuntos moderados y descriptores binarios puede ser muy rápido gracias a Hamming optimizado.

### 8.4.3. Cross-check

El cross-check exige que A→B y B→A se elijan mutuamente como mejores. Aumenta precisión pero elimina matches cuando existen varios candidatos similares. Es útil para ejemplos simples, aunque no sustituye verificación geométrica.

### 8.4.4. KNN

En KNN se recuperan los $`k`$` vecinos más cercanos. Con `$`k=2`$ puede evaluarse si el mejor match es claramente mejor que el segundo.

### 8.4.5. Ratio test de Lowe

SIFT introduce el criterio

```math
\frac{d_1}{d_2}<\tau.
```

Si el mejor candidato y el segundo son casi igual de buenos, la correspondencia es ambigua y se rechaza. El umbral típico de ejemplos puede rondar 0.7–0.8, pero no debe convertirse en constante universal.

El ratio test se basa en **distintividad local**, no en geometría.

### 8.4.6. FLANN

FLANN selecciona estructuras de búsqueda aproximada según tipo de descriptor. KD-trees se adaptan a vectores float; LSH puede utilizarse para binarios. Configurar incorrectamente FLANN para el tipo de descriptor produce resultados pobres o conversiones innecesarias.

### 8.4.7. Matching aproximado

Una búsqueda aproximada sacrifica exactitud de vecino más cercano por velocidad. Esto puede ser razonable si después se aplica ratio test y geometría robusta, pero debe medirse el impacto sobre inliers finales.

### 8.4.8. Repetición de patrones

Fachadas, baldosas, ventanas y texturas periódicas producen descriptores localmente similares en posiciones distintas. Ninguna distancia de descriptor puede decidir correctamente sin contexto geométrico adicional.

### 8.4.9. Distribución de matches

Un conjunto de 100 matches correctos concentrados en una esquina puede estimar peor una homografía o pose que 50 bien distribuidos. El número bruto no mide condición geométrica.

### 8.4.10. Simetría y unicidad

Además de cross-check, pueden imponerse reglas de unicidad para evitar que muchos features de A se asignen al mismo feature de B. Estas heurísticas dependen de la tarea y no son obligatorias en todos los casos.

### 8.4.11. Visualización responsable

Dibujar todos los matches con líneas cruzadas produce imágenes llamativas pero poco informativas. Es mejor diferenciar:

- matches candidatos;
- rechazados por ratio;
- inliers geométricos;
- outliers geométricos.

Así puede diagnosticarse en qué etapa falla la pipeline.

### Implementación práctica prevista — matching y filtrado de correspondencias

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. comparar BF cross-check, BF+KNN+ratio y FLANN sobre SIFT y ORB
2. barrer el umbral ratio y construir curvas de candidatos e inliers geométricos
3. crear una escena con patrón repetitivo para mostrar ambigüedad de apariencia
4. analizar distribución espacial de matches mediante una rejilla
5. separar visualmente matches de descriptor de inliers después de la verificación geométrica

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- matches coloreados por etapa
- curva inliers/outliers frente a ratio
- histograma de distancias
- mapa de densidad de correspondencias

**Criterios de validación:**

- se usará Hamming para descriptores binarios y L2 para float salvo justificación
- las métricas finales se calcularán sobre correspondencias verificadas geométricamente, no solo sobre distancias

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Dado un descriptor $`di`$ en la imagen A, buscamos el descriptor más compatible en B.

### ➡️ Siguiente lectura recomendada

Continúa con [8.5. Verificación geométrica robusta y RANSAC](#8-5-ransac).

<a id="8-5-ransac"></a>

## 8.5. Verificación geométrica robusta y RANSAC

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.5. Verificación geométrica robusta y RANSAC"]
    A --> I1["8.5.1. De apariencia a geometría"]
    A --> I2["8.5.2. Por qué mínimos cuadrados falla con outliers"]
    A --> I3["8.5.3. RANSAC"]
    A --> I4["8.5.4. Número de iteraciones"]
    A --> I5["8.5.5. Umbral de inlier"]
    A --> I6["8.5.6. Error de Sampson"]
    A --> I7["8.5.7. LO-RANSAC, USAC y variantes"]
    A --> I8["8.5.8. Modelo incorrecto"]
```


### 8.5.1. De apariencia a geometría

Dos descriptores parecidos no garantizan que las observaciones sean compatibles con el movimiento de cámara. La verificación geométrica estima un modelo —homografía, matriz fundamental, esencial o PnP— y comprueba qué correspondencias lo obedecen.

Este paso es el puente entre features 2D y geometría multivista.

### 8.5.2. Por qué mínimos cuadrados falla con outliers

El coste cuadrático da mucho peso a residuos grandes. Un conjunto pequeño de matches incorrectos puede desplazar fuertemente la solución. Los métodos robustos intentan separar datos compatibles de outliers.

### 8.5.3. RANSAC

Random Sample Consensus repite:

1. escoger un subconjunto mínimo aleatorio;
2. estimar un modelo;
3. calcular residuos de todos los datos;
4. clasificar inliers según un umbral;
5. conservar la mejor hipótesis;
6. refinar usando sus inliers.

### 8.5.4. Número de iteraciones

Si la probabilidad de que una correspondencia sea inlier es $`w`$` y el modelo necesita `$`s`$` puntos, la probabilidad de un conjunto mínimo completamente correcto es `$`w^s`$`. Para una confianza `$`p`$:

```math
N=\frac{\log(1-p)}{\log(1-w^s)}.
```

La fórmula muestra por qué modelos con muestras mínimas grandes sufren cuando hay muchos outliers.

### 8.5.5. Umbral de inlier

El umbral debe corresponder al residuo utilizado. En una homografía puede medirse error de transferencia en píxeles; para matriz fundamental se utiliza frecuentemente distancia punto-línea o Sampson. Un valor copiado sin considerar resolución y ruido puede aceptar outliers o rechazar datos válidos.

### 8.5.6. Error de Sampson

Para correspondencias $`\mathbf x,\mathbf x'`$` y matriz fundamental `$`F`$`, el error algebraico `$`\mathbf x'^TF\mathbf x`$ no está normalizado. La distancia de Sampson aproxima de primer orden el error geométrico y es más adecuada para evaluación.

### 8.5.7. LO-RANSAC, USAC y variantes

RANSAC clásico tiene numerosas mejoras: refinamiento local, muestreo guiado, terminación adaptativa y estimadores como MAGSAC. OpenCV integra variantes bajo la familia USAC en determinadas funciones/versiones. La teoría central sigue siendo separar hipótesis y consenso.

### 8.5.8. Modelo incorrecto

RANSAC no puede arreglar un modelo equivocado. Si una escena 3D general con traslación se fuerza a homografía, puede encontrar un gran subconjunto aproximadamente planar y etiquetar el resto como outliers aunque sean observaciones correctas de otra profundidad.

### 8.5.9. Inliers no son necesariamente verdaderos

Una correspondencia incorrecta puede coincidir por casualidad con el modelo. Por eso conviene evaluar distribución, residuos y coherencia temporal. RANSAC reduce outliers; no certifica verdad absoluta.

### 8.5.10. Reestimación final

Después de identificar inliers, debe recalcularse el modelo utilizando el conjunto completo de consenso —y, cuando corresponda, refinarlo no linealmente—. La hipótesis mínima inicial no aprovecha toda la precisión disponible.

### Implementación práctica prevista — RANSAC y verificación geométrica

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. generar correspondencias sintéticas con un modelo conocido, ruido gaussiano y porcentaje controlado de outliers
2. implementar RANSAC didáctico para una transformación sencilla antes de usar las variantes de OpenCV
3. medir el efecto de confianza, umbral, proporción de outliers y tamaño mínimo
4. aplicar homografía y matriz fundamental a pares reales y comparar el patrón espacial de inliers
5. refinar el modelo con todos los inliers y mostrar la reducción de residuo

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- inliers/outliers sintéticos
- gráfica iteraciones teóricas frente a proporción de inliers
- residuos antes/después de refinamiento
- comparación homografía vs fundamental en escena plana y escena 3D

**Criterios de validación:**

- se documentará exactamente qué residuo y unidad utiliza el umbral
- la semilla aleatoria podrá fijarse para reproducibilidad

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Dos descriptores parecidos no garantizan que las observaciones sean compatibles con el movimiento de cámara.

### ➡️ Siguiente lectura recomendada

Continúa con [8.6. Flujo óptico y correspondencias temporales](#8-6-flujo-optico).

<a id="8-6-flujo-optico"></a>

## 8.6. Flujo óptico y correspondencias temporales

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.6. Flujo óptico y correspondencias temporales"]
    A --> I1["8.6.1. Flujo óptico disperso y denso"]
    A --> I2["8.6.2. Ecuación de flujo"]
    A --> I3["8.6.3. Lucas–Kanade"]
    A --> I4["8.6.4. Farnebäck"]
    A --> I5["8.6.5. Pirámides"]
    A --> I6["8.6.6. Oclusiones"]
    A --> I7["8.6.7. Movimiento de cámara frente a movimiento de obje…"]
    A --> I8["8.6.8. Tiempo real"]
```


### 8.6.1. Flujo óptico disperso y denso

El flujo disperso estima movimiento solo en puntos seleccionados —por ejemplo KLT—. El flujo denso asigna un vector a muchos o todos los píxeles.

La elección depende de la tarea. Odometría visual basada en features puede necesitar unos cientos de tracks fiables; segmentación de movimiento puede beneficiarse de flujo denso.

### 8.6.2. Ecuación de flujo

Partiendo de constancia de brillo y Taylor:

```math
I_xu+I_yv+I_t=0.
```

Es una ecuación para dos incógnitas; aparece el problema de apertura. Los métodos introducen regularidad local o global.

### 8.6.3. Lucas–Kanade

Asume flujo aproximadamente constante en una ventana y resuelve mínimos cuadrados. La matriz normal es el tensor de estructura; si está mal condicionada, el flujo no puede estimarse de forma estable.

### 8.6.4. Farnebäck

Farnebäck aproxima vecindades mediante polinomios cuadráticos y estima un campo denso multiescala. Es una opción clásica disponible en OpenCV para visualizar movimiento, aunque no debe confundirse con un estimador de pose 3D.

### 8.6.5. Pirámides

Como en KLT, las pirámides permiten manejar desplazamientos grandes. El movimiento se estima en escala gruesa y se propaga/refina.

### 8.6.6. Oclusiones

Un punto visible en $`t`$` puede desaparecer en `$`t+1`$. No existe correspondencia válida. Las oclusiones violan constancia de brillo y pueden detectarse parcialmente mediante consistencia forward-backward o análisis de campos.

### 8.6.7. Movimiento de cámara frente a movimiento de objetos

El flujo observado mezcla ambos. Una cámara en traslación produce un patrón de expansión dependiente de profundidad; una rotación produce movimiento incluso sin traslación. Para separar objetos móviles se necesita modelar el movimiento global o utilizar profundidad.

### 8.6.8. Tiempo real

En vídeo, el error acumulado de tracking puede aumentar. Es común detectar nuevos features cuando se pierden tracks y conservar identificadores temporales para formar trayectorias.

### 8.6.9. De flujo a geometría

Un track 2D entre frames puede convertirse en correspondencia para matriz esencial/fundamental o PnP si existe estructura 3D. Por tanto, flujo óptico es una fuente de correspondencias, no una estimación completa de movimiento 3D por sí misma.

### Implementación práctica prevista — flujo óptico disperso y denso

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. seguir features con KLT y mantener identificadores de track durante varios frames
2. detectar automáticamente nuevos puntos cuando la densidad caiga
3. calcular flujo Farnebäck y visualizar magnitud/orientación mediante HSV
4. crear una oclusión para analizar fallos y forward-backward consistency
5. separar conceptualmente flujo global de cámara y regiones con movimiento independiente usando un modelo robusto simple

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- trayectorias KLT multiframe
- campo denso coloreado
- mapa de error forward-backward
- residuo de movimiento tras ajustar un modelo global

**Vídeo previsto:**

Secuencia con tracks dispersos y campo denso alternables, mostrando oclusiones y renovación de features.

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- El flujo disperso estima movimiento solo en puntos seleccionados —por ejemplo KLT—.

### ➡️ Siguiente lectura recomendada

Continúa con [8.7. Diseño de una pipeline de features robusta](#8-7-pipeline-features).

<a id="8-7-pipeline-features"></a>

## 8.7. Diseño de una pipeline de features robusta

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.7. Diseño de una pipeline de features robusta"]
    A --> I1["8.7.1. Separar etapas y métricas"]
    A --> I2["8.7.2. Repetibilidad"]
    A --> I3["8.7.3. Matching score"]
    A --> I4["8.7.4. Distribución espacial"]
    A --> I5["8.7.5. Features dinámicas"]
    A --> I6["8.7.6. Features cerca de bordes de imagen"]
    A --> I7["8.7.7. Cambios de exposición"]
    A --> I8["8.7.8. Blur"]
```


### 8.7.1. Separar etapas y métricas

Una pipeline local puede dividirse en:

```text
detectar -> describir -> buscar candidatos -> filtrar apariencia -> verificar geometría
```

Cada etapa necesita una métrica diferente:

- detector: repetibilidad/distribución;
- descriptor: discriminación;
- matcher: recall/tiempo;
- ratio/cross-check: precisión de candidatos;
- RANSAC: inliers y residuo;
- modelo final: error geométrico de tarea.

Medir solo el resultado final impide saber por qué un método falla.

### 8.7.2. Repetibilidad

Si conocemos una transformación entre dos imágenes, un keypoint es repetible si su posición transformada cae cerca de una detección en la segunda. La tasa de repetibilidad evalúa detector sin depender completamente del descriptor.

### 8.7.3. Matching score

Puede definirse la proporción de correspondencias correctas entre regiones detectadas simultáneamente. Exige ground truth geométrico o una homografía para escenas planas.

### 8.7.4. Distribución espacial

Para pose se puede dividir la imagen en celdas y limitar features por celda. Esto reduce concentración en textura dominante. ORB-SLAM utiliza estrategias de distribución espacial por motivos similares.

### 8.7.5. Features dinámicas

En robótica, puntos sobre personas, coches u objetos móviles no obedecen al movimiento rígido de cámara. RANSAC puede descartarlos si son minoría, pero una gran región dinámica puede dominar. Integrar máscaras semánticas sería una estrategia futura de IA; OpenCV clásico puede usar consistencia temporal/geometría.

### 8.7.6. Features cerca de bordes de imagen

Un descriptor necesita un parche alrededor del keypoint. Cerca del borde parte del parche queda fuera. Los detectores suelen imponer un margen (`edgeThreshold`) o padding. Ese margen debe ser coherente con tamaño de descriptor y niveles de escala.

### 8.7.7. Cambios de exposición

Descriptores de gradiente como SIFT son relativamente robustos a cambios lineales de intensidad por normalización. BRIEF compara orden relativo y también tolera ciertas transformaciones monotónicas. Ninguno es inmune a saturación, sombras o reflejos fuertes.

### 8.7.8. Blur

Blur desplaza/elimina extremos y reduce alta frecuencia. Al comparar cámaras o resoluciones, la nitidez óptica puede afectar tanto como el algoritmo. Un benchmark de features debe controlar calidad de imagen.

### 8.7.9. Parámetros adaptativos

Mantener un número objetivo de features puede requerir ajustar umbral FAST dinámicamente. Sin embargo, cambiar umbral frame a frame puede afectar repetibilidad. Sistemas reales equilibran densidad y estabilidad.

### 8.7.10. Vida de un track

En vídeo, la duración de tracks es una métrica útil. Features que sobreviven muchos frames aportan restricciones multivista fuertes. Se pueden registrar estadísticas de edad y descartar features recién creadas en determinadas optimizaciones.

### 8.7.11. Benchmark recomendado

La segunda pasada debería crear un benchmark reproducible con transformaciones controladas:

- rotación 2D;
- escala;
- blur;
- ruido;
- cambio de brillo/contraste;
- perspectiva sobre plano;
- movimiento real entre frames.

Para cada familia se guardarán tiempo, keypoints, matches, inliers, error de modelo y distribución espacial.

### 8.7.12. Elegir para la tarea

- Panorama plano/rotación: SIFT/ORB + homografía.
- Tiempo real embebido: ORB/BRISK/AKAZE según hardware.
- Precisión/repetibilidad alta sin fuerte restricción de coste: SIFT.
- Tracking entre frames próximos: Shi–Tomasi + KLT.
- SLAM ORB-SLAM3: ORB con la configuración propia del sistema.

Esta tabla orienta, no sustituye benchmark en datos de la aplicación.


### 📝 Mini resumen

- Una pipeline local puede dividirse en:


## 📝 Mini resumen del apartado 8

- **8.1. Harris, Shi–Tomasi y seguimiento KLT**
- **8.2. SIFT y SURF**
- **8.3. FAST, BRIEF, ORB, BRISK y AKAZE**
- **8.4. Matching: fuerza bruta, KNN, FLANN y ratio test**
- **8.5. Verificación geométrica robusta y RANSAC**
- **8.6. Flujo óptico y correspondencias temporales**
- **8.7. Diseño de una pipeline de features robusta**

<a id="9-estereo"></a>

# 9. Geometría epipolar, estéreo y profundidad

La visión estéreo añade una segunda cámara y convierte la ambigüedad de profundidad de un único rayo en un problema de intersección entre rayos. La dificultad se desplaza: si conocemos la geometría de ambas cámaras, **¿qué punto de la segunda imagen corresponde a cada punto de la primera?**

La geometría epipolar reduce el espacio de búsqueda y proporciona restricciones para detectar correspondencias incorrectas. La rectificación transforma el problema general en uno especialmente cómodo: buscar sobre la misma fila.

## Bibliografía y enlaces de interés

- [Hartley & Zisserman — Multiple View Geometry](https://www.robots.ox.ac.uk/~vgg/hzbook/): referencia principal para geometría epipolar, esencial, fundamental y triangulación.
- [Szeliski — Computer Vision](https://szeliski.org/Book/): estéreo, matching y reconstrucción multivista.
- [OpenCV calib3d](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html): `findFundamentalMat`, `findEssentialMat`, `recoverPose`, `stereoRectify`, `triangulatePoints`.
- [OpenCV StereoSGBM](https://docs.opencv.org/4.x/d2/d85/classcv_1_1StereoSGBM.html): algoritmo de correspondencia estéreo semiglobal disponible en OpenCV.

<a id="9-1-geometria-epipolar"></a>


## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    A["9. Geometría epipolar, estéreo y profundidad"]
    A --> S1["9.1. Geometría de dos vistas y restricción epipolar"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#9-1-geometria-epipolar" "Ir a 9.1. Geometría de dos vistas y restri…"
    A --> S2["9.2. Matriz esencial, matriz fundamental y pose relativa"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#9-2-esencial-fundamental" "Ir a 9.2. Matriz esencial, matriz fundamen…"
    A --> S3["9.3. Rectificación estéreo"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#9-3-rectificacion" "Ir a 9.3. Rectificación estéreo"
    A --> S4["9.4. Correspondencia densa, Block Matching y SGBM"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#9-4-disparidad" "Ir a 9.4. Correspondencia densa, Block Mat…"
    A --> S5["9.5. Triangulación, profundidad e incertidumbre"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#9-5-triangulacion" "Ir a 9.5. Triangulación, profundidad e inc…"
    A --> S6["9.6. Diseño de un sistema estéreo y análisis de error"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#9-6-diseno-estereo" "Ir a 9.6. Diseño de un sistema estéreo y a…"
```

<a id="9-1-geometria-de-dos-vistas-y-restriccion-epipolar"></a>

## 9.1. Geometría de dos vistas y restricción epipolar

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.1. Geometría de dos vistas y restricción epipolar"]
    A --> I1["9.1.1. Dos centros de cámara y un punto 3D"]
    A --> I2["9.1.2. Reducción de búsqueda"]
    A --> I3["9.1.3. Epipolos"]
    A --> I4["9.1.4. Baseline"]
    A --> I5["9.1.5. Correspondencia y triangulación son inseparables"]
    A --> I6["9.1.6. Restricciones adicionales"]
    A --> I7["9.1.7. Distancia punto-línea"]
    A --> I8["9.1.8. Epipolaridad no determina el match"]
```


### 9.1.1. Dos centros de cámara y un punto 3D

Sean $`C_1`$` y `$`C_2`$` los centros ópticos de dos cámaras y `$`P`$ un punto 3D. Los tres puntos definen un **plano epipolar**. Ese plano intersecta cada plano imagen en una línea epipolar.

<img width="850" alt="Plano epipolar y líneas epipolares en dos cámaras" src="https://github.com/user-attachments/assets/c5de3efb-67f3-4981-94ad-b52a0533b8c8" />

Si observamos $`p_1`$` en la primera imagen, el punto 3D debe pertenecer al rayo `$`C_1p_1`$`. Proyectar ese rayo en la segunda imagen produce una línea `$`l_2`$`. La correspondencia `$`p_2`$ debe estar sobre esa línea.

### 9.1.2. Reducción de búsqueda

Sin geometría, buscar una correspondencia es un problema 2D sobre toda la imagen. Con geometría epipolar se reduce a una línea 1D. En estéreo rectificado, esa línea coincide con una fila y la búsqueda se reduce aún más a un rango horizontal de disparidad.

### 9.1.3. Epipolos

El epipolo $`e_2`$` es la proyección del centro `$`C_1`$` en la segunda cámara. Todas las líneas epipolares de la segunda imagen pasan por `$`e_2`$.

<img width="600" alt="Epipolo como intersección común de líneas epipolares" src="https://github.com/user-attachments/assets/37e216dc-350e-457e-a429-5b6041f3066e" />

Si la traslación entre cámaras es paralela al plano imagen y no existe convergencia, el epipolo puede estar en el infinito. Entonces las líneas epipolares son paralelas; esta es la situación ideal de un par estéreo rectificado.

### 9.1.4. Baseline

La línea entre centros de cámara es la **baseline**. Su longitud $`B`$ determina la sensibilidad geométrica a profundidad. Una baseline mayor produce más disparidad para la misma profundidad, mejorando precisión a larga distancia, pero también aumenta cambios de apariencia, oclusiones y dificultad de correspondencia.

### 9.1.5. Correspondencia y triangulación son inseparables

Una correspondencia incorrecta genera rayos que se cruzan en una posición sin relación con la escena. El problema de reconstrucción no puede evaluarse únicamente por la fórmula de triangulación: la calidad de matching es igual de importante.

<img width="700" alt="Correspondencias correctas e incorrectas en reconstrucción estéreo" src="https://github.com/user-attachments/assets/acab146e-5c55-4940-a025-679bea884524" />

### 9.1.6. Restricciones adicionales

Además de epipolaridad pueden utilizarse:

- rango de disparidad/profundidad;
- unicidad;
- continuidad de superficies;
- ordenación en escenas adecuadas;
- similitud fotométrica;
- consistencia izquierda-derecha;
- regularidad espacial.

Ninguna es universal. Oclusiones violan unicidad bidireccional; superficies inclinadas hacen variar disparidad; patrones repetitivos rompen distintividad local.

### 9.1.7. Distancia punto-línea

Si una matriz fundamental predice una línea $`l'=(a,b,c)^T`$` para un punto `$`x`$`, una distancia geométrica aproximada de un punto observado `$`(u',v')`$ a esa línea es

```math
d=\frac{|au'+bv'+c|}{\sqrt{a^2+b^2}}.
```

Esta medida permite visualizar cuánto viola una correspondencia la restricción epipolar.

### 9.1.8. Epipolaridad no determina el match

Muchos puntos pueden estar sobre la misma línea epipolar. La geometría restringe el conjunto de candidatos, pero hace falta apariencia, contexto o regularización para elegir cuál corresponde.

### Implementación práctica prevista — geometría epipolar visual

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. utilizar un par de imágenes con correspondencias verificadas y estimar o cargar la geometría de cámara
2. dibujar para cada punto su línea epipolar en la otra imagen
3. medir distancia punto-línea y colorear las correspondencias según error
4. mostrar cómo un outlier de descriptor puede violar claramente la epipolaridad
5. representar en 3D los dos centros, baseline, punto y plano epipolar para varios ejemplos

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- par de imágenes con líneas epipolares de colores
- histograma de error punto-línea
- diagrama 3D de plano epipolar
- comparación antes/después de RANSAC

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Sean $`C1`$ y $`C2`$ los centros ópticos de dos cámaras y $`P`$ un punto 3D.

### ➡️ Siguiente lectura recomendada

Continúa con [9.2. Matriz esencial, matriz fundamental y pose relativa](#9-2-esencial-fundamental).

<a id="9-2-esencial-fundamental"></a>

## 9.2. Matriz esencial, matriz fundamental y pose relativa

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.2. Matriz esencial, matriz fundamental y pose relativa"]
    A --> I1["9.2.1. Matriz esencial"]
    A --> I2["9.2.2. Estructura de E"]
    A --> I3["9.2.3. Matriz fundamental"]
    A --> I4["9.2.4. Epipolos como espacios nulos"]
    A --> I5["9.2.5. Ocho puntos"]
    A --> I6["9.2.6. Siete puntos"]
    A --> I7["9.2.7. Cinco puntos para E"]
    A --> I8["9.2.8. Recuperar R y t desde E"]
```


### 9.2.1. Matriz esencial

En coordenadas normalizadas y para dos cámaras calibradas, la pose relativa puede expresarse mediante $`R,t`$. La matriz esencial es

```math
E=[t]_\times R,
```

donde $`[t]_\times`$ es la matriz antisimétrica que representa el producto vectorial.

Las correspondencias normalizadas cumplen

```math
\mathbf x_2^TE\mathbf x_1=0.
```

### 9.2.2. Estructura de E

Una matriz esencial válida tiene rango 2 y dos valores singulares no nulos iguales en el caso ideal. Una estimación ruidosa no cumple exactamente esas restricciones; algoritmos de recuperación las imponen o proyectan hacia el espacio de matrices esenciales válidas.

### 9.2.3. Matriz fundamental

En coordenadas de píxel:

```math
\mathbf p_2^TF\mathbf p_1=0.
```

Si las cámaras están calibradas:

```math
F=K_2^{-T}EK_1^{-1}.
```

$`F`$ combina pose relativa e intrínsecos. Es una entidad proyectiva y está definida hasta escala.

### 9.2.4. Epipolos como espacios nulos

Los epipolos satisfacen

```math
Fe_1=0,
\qquad
F^Te_2=0
```

según convención de vectores. Esta propiedad ofrece una forma algebraica de recuperar los puntos por los que pasan las líneas epipolares.

### 9.2.5. Ocho puntos

El algoritmo de ocho puntos genera un sistema lineal a partir de $`x_2^TFx_1=0`$. La normalización de coordenadas es fundamental para estabilidad. Después se fuerza rango 2 anulando el menor valor singular.

### 9.2.6. Siete puntos

Con siete correspondencias existen restricciones adicionales sobre determinante y pueden aparecer hasta tres soluciones. Es un algoritmo mínimo útil dentro de RANSAC, aunque la implementación práctica suele estar encapsulada en librerías.

### 9.2.7. Cinco puntos para E

Una matriz esencial tiene menos grados de libertad porque intrínsecos son conocidos y $`R,t`$ poseen estructura física. El problema mínimo de cinco puntos es más complejo algebraicamente, pero muy utilizado en estimación robusta de movimiento relativo.

### 9.2.8. Recuperar R y t desde E

Descomponer $`E`$ produce cuatro combinaciones candidatas de rotación y dirección de traslación. La restricción de quiralidad —puntos triangulados delante de ambas cámaras— selecciona la solución físicamente válida en condiciones normales.

### 9.2.9. Escala de la traslación

Desde correspondencias monoculares entre dos vistas se recupera la dirección de $`t`$, no su magnitud métrica absoluta. Multiplicar toda la estructura y la traslación por una misma escala produce las mismas proyecciones.

Esta ambigüedad reaparece en odometría visual y SLAM monocular.

### 9.2.10. Homografía vs esencial

En escenas planas o rotación pura, una homografía puede explicar los datos y la estimación de esencial puede quedar degenerada o poco informativa respecto a traslación. Una pipeline robusta debe reconocer que diferentes modelos compiten según la geometría de escena.

### 9.2.11. Error algebraico, geométrico y Sampson

El valor $`p_2^TFp_1`$ depende de escala de F y no es una distancia en píxeles. Para RANSAC y evaluación se utilizan residuos geométricos o aproximaciones como Sampson.

### 9.2.12. Calibración imperfecta

Si K es incorrecta, convertir píxeles a coordenadas normalizadas introduce sesgo y E deja de representar correctamente la pose. Por eso una buena calibración es parte de la estimación de movimiento, aunque el algoritmo se ejecute mucho después.

### Implementación práctica prevista — matrices E/F y recuperación de pose relativa

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. estimar F con correspondencias de píxel y RANSAC, dibujando inliers y líneas epipolares
2. normalizar puntos con K, estimar E y recuperar pose relativa
3. triangular inliers para aplicar la restricción de quiralidad y elegir la descomposición correcta
4. comparar F obtenida directamente con la construida a partir de E y K
5. mostrar la ambigüedad de escala multiplicando t y la nube triangulada por un mismo factor

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- líneas epipolares e inliers
- cuatro hipótesis de descomposición de E con conteo de puntos delante
- nube 3D a varias escalas con idéntica reproyección
- valores singulares de E estimada antes/después de imponer estructura

**Criterios de validación:**

- se utilizará error Sampson o distancia geométrica documentada para evaluar
- la convención de R,t entre cámara 1 y 2 quedará escrita junto al resultado

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- En coordenadas normalizadas y para dos cámaras calibradas, la pose relativa puede expresarse mediante $`R,t`$.

### ➡️ Siguiente lectura recomendada

Continúa con [9.3. Rectificación estéreo](#9-3-rectificacion).

<a id="9-3-rectificacion"></a>

## 9.3. Rectificación estéreo

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.3. Rectificación estéreo"]
    A --> I1["9.3.1. Objetivo"]
    A --> I2["9.3.2. Rectificación calibrada"]
    A --> I3["9.3.3. Matriz Q"]
    A --> I4["9.3.4. Rectificación no calibrada"]
    A --> I5["9.3.5. Región válida"]
    A --> I6["9.3.6. Validar la rectificación"]
    A --> I7["9.3.7. Errores de sincronización"]
    A --> I8["9.3.8. Rigidez del montaje"]
```


### 9.3.1. Objetivo

En un par general, las líneas epipolares tienen direcciones distintas. La rectificación define cámaras virtuales cuyas imágenes hacen que las epipolares sean horizontales y correspondientes al mismo valor de $`v`$.

<img width="750" alt="Rectificación de un par estéreo" src="https://github.com/user-attachments/assets/82e9f2f6-7891-4f1c-970b-18536ca364e3" />

Después de rectificar:

```math
v_L\approx v_R,
```

y la disparidad se mide principalmente como

```math
d=u_L-u_R.
```

### 9.3.2. Rectificación calibrada

Si se conocen $`K_1,K_2`$, distorsiones y pose relativa, `stereoRectify` calcula rotaciones de rectificación y matrices de proyección virtuales. `initUndistortRectifyMap` genera mapas para remuestrear cada frame.

La operación combina corrección de distorsión y cambio de orientación virtual.

### 9.3.3. Matriz Q

OpenCV puede generar una matriz $`Q`$` que re-proyecta coordenadas `$`(u,v,d)`$ a 3D en el frame rectificado. La fórmula encapsula focal, punto principal y baseline según la configuración devuelta.

Usar $`Q`$ exige respetar la escala de disparidad que entrega el matcher. Algunos algoritmos codifican disparidad con factor fijo —por ejemplo multiplicada por 16— y debe convertirse antes de reproyectar.

### 9.3.4. Rectificación no calibrada

Si solo se conoce F, pueden estimarse homografías de rectificación no métrica que alinean epipolares. Esto facilita correspondencia, pero no proporciona directamente profundidad métrica sin información adicional.

### 9.3.5. Región válida

Al rectificar aparecen zonas sin datos. Puede elegirse conservar más campo de visión a costa de bordes negros o recortar a la región común. La decisión afecta a resolución útil y a los intrínsecos virtuales.

### 9.3.6. Validar la rectificación

Una forma práctica es dibujar líneas horizontales sobre ambas imágenes y comprobar que los mismos puntos aparecen a alturas semejantes. De forma cuantitativa se mide

```math
|v_L-v_R|
```

para correspondencias verificadas.

### 9.3.7. Errores de sincronización

Aunque la geometría esté perfectamente calibrada, dos cámaras no sincronizadas observando movimiento pueden producir correspondencias con desplazamiento vertical después de rectificar. Ese residuo no se arregla recalibrando intrínsecos.

### 9.3.8. Rigidez del montaje

Una calibración estéreo supone transformación relativa fija. Si la baseline cambia por vibración o flexión, los mapas de rectificación dejan de ser correctos. En robots, la rigidez mecánica forma parte de la precisión del sistema de visión.

### Implementación práctica prevista — rectificación estéreo y validación epipolar

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. leer una calibración estéreo completa y construir mapas de rectificación reutilizables
2. rectificar un par y dibujar líneas horizontales de referencia
3. detectar/matchear features antes y medir el error vertical después de rectificar
4. comparar varios valores del parámetro alpha o estrategia de recorte para visualizar campo válido
5. demostrar el efecto de una baseline o rotación relativa deliberadamente incorrecta

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- par original y rectificado
- líneas horizontales de control
- histograma de error vertical
- máscaras de región válida
- comparación calibración correcta/perturbada

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- En un par general, las líneas epipolares tienen direcciones distintas.

### ➡️ Siguiente lectura recomendada

Continúa con [9.4. Correspondencia densa, Block Matching y SGBM](#9-4-disparidad).

<a id="9-4-disparidad"></a>

## 9.4. Correspondencia densa, Block Matching y SGBM

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.4. Correspondencia densa, Block Matching y SGBM"]
    A --> I1["9.4.1. Disparidad"]
    A --> I2["9.4.2. Coste local"]
    A --> I3["9.4.3. Block Matching"]
    A --> I4["9.4.4. Tamaño de bloque"]
    A --> I5["9.4.5. Semi-Global Matching"]
    A --> I6["9.4.6. Rango de disparidad"]
    A --> I7["9.4.7. Consistencia izquierda-derecha"]
    A --> I8["9.4.8. Uniqueness ratio"]
```


### 9.4.1. Disparidad

En estéreo rectificado, para un punto visible en ambas imágenes:

```math
d=u_L-u_R.
```

La disparidad es inversamente proporcional a profundidad. Objetos cercanos producen mayor desplazamiento horizontal.

<img width="850" alt="Interpretación de disparidad en un par estéreo" src="https://github.com/user-attachments/assets/3da020e8-42c7-4f46-8ca0-a0d7b2d88e09" />

### 9.4.2. Coste local

Un matcher local compara ventanas para cada disparidad candidata. Costes posibles incluyen SAD, SSD, NCC o transformaciones más robustas. Elegir una ventana introduce el supuesto de que los píxeles de la ventana tienen disparidad similar.

### 9.4.3. Block Matching

StereoBM busca el mejor desplazamiento de bloques. Es rápido y didáctico, pero sufre en:

- regiones sin textura;
- discontinuidades de profundidad;
- reflejos;
- patrones repetitivos;
- oclusiones;
- cambios fotométricos.

### 9.4.4. Tamaño de bloque

Bloques grandes ofrecen más textura y reducen ruido, pero mezclan profundidades en bordes. Bloques pequeños preservan detalle pero son más ambiguos. Este compromiso aparece claramente cerca de siluetas.

<img width="700" alt="Efecto del tamaño de ventana en correspondencia estéreo" src="https://github.com/user-attachments/assets/e587dae8-cc55-4545-b85f-2d915a2514ed" />

### 9.4.5. Semi-Global Matching

SGM formula un coste global aproximado agregando caminos 1D en múltiples direcciones. Penaliza cambios de disparidad:

- $`P_1`$ para cambios pequeños;
- $`P_2`$ para cambios mayores.

StereoSGBM es una variante práctica de esta idea. Produce mapas más suaves y coherentes que BM en muchas escenas, a mayor coste.

### 9.4.6. Rango de disparidad

`minDisparity` y `numDisparities` deben cubrir la profundidad esperada. Buscar un rango enorme aumenta coste y ambigüedad. Si se conocen $`f`$`, `$`B`$` y rango de profundidad `$`[Z_{min},Z_{max}]`$:

```math
d_{max}\approx\frac{fB}{Z_{min}},
\qquad
d_{min}\approx\frac{fB}{Z_{max}}.
```

Esto permite elegir parámetros a partir de geometría física.

### 9.4.7. Consistencia izquierda-derecha

Calcular disparidad L→R y R→L permite detectar correspondencias inconsistentes. Las oclusiones producen naturalmente regiones sin correspondencia válida.

### 9.4.8. Uniqueness ratio

Si varios candidatos tienen costes similares, la correspondencia es ambigua. Un criterio de unicidad rechaza píxeles cuyo mejor coste no destaca suficientemente.

### 9.4.9. Speckle filtering

Pequeñas islas de disparidad incoherente pueden eliminarse por conectividad y variación máxima. Es un postprocesado, no una corrección de la geometría original.

### 9.4.10. Subpíxel

La disparidad puede estimarse con precisión subpíxel ajustando localmente la curva de coste. Esto mejora profundidad, especialmente a larga distancia, pero la precisión está limitada por textura y calibración.

### 9.4.11. Visualizar disparidad

Para mostrar un mapa se normaliza a 8 bits o se aplica un colormap. Esa representación no debe sustituir la matriz de disparidad original usada para profundidad. Los valores inválidos deben conservar una máscara separada.

### 9.4.12. Zonas sin textura

Una pared uniforme produce costes parecidos para muchas disparidades. Los métodos globales propagan información desde vecinos, pero la profundidad sigue teniendo mayor incertidumbre. Pintar un mapa suave no significa que exista evidencia local fuerte.

<img width="700" alt="Limitación de estéreo en regiones sin textura" src="https://github.com/user-attachments/assets/5e1d5f12-550a-4f92-bf97-4c2781438bc5" />

### Implementación práctica prevista — mapa de disparidad con StereoBM y StereoSGBM

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. rectificar un par calibrado y calcular mapas con BM y SGBM
2. derivar el rango de disparidad inicial a partir de focal, baseline y profundidad esperada
3. barrer blockSize, numDisparities, P1, P2 y uniqueness ratio de forma controlada
4. calcular consistencia izquierda-derecha y construir una máscara de confianza
5. conservar disparidad original y crear una copia separada únicamente para visualización
6. comparar resultados en textura, borde de profundidad, oclusión y región uniforme

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- mapas BM/SGBM
- máscara de consistencia/confianza
- curvas de coste para varios píxeles
- zoom en discontinuidades de profundidad
- gráfica de tiempo y porcentaje válido frente a parámetros

**Vídeo previsto:**

Vídeo o GIF que permita variar el tamaño de bloque/rango y observe cómo cambian detalle, ruido y zonas inválidas.

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- En estéreo rectificado, para un punto visible en ambas imágenes:

### ➡️ Siguiente lectura recomendada

Continúa con [9.5. Triangulación, profundidad e incertidumbre](#9-5-triangulacion).

<a id="9-5-triangulacion"></a>

## 9.5. Triangulación, profundidad e incertidumbre

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.5. Triangulación, profundidad e incertidumbre"]
    A --> I1["9.5.1. Estéreo ideal"]
    A --> I2["9.5.2. Sensibilidad a disparidad"]
    A --> I3["9.5.3. Efecto de baseline"]
    A --> I4["9.5.4. Triangulación general"]
    A --> I5["9.5.5. Rayos que no se cortan"]
    A --> I6["9.5.6. Triangulación óptima"]
    A --> I7["9.5.7. Quilaridad"]
    A --> I8["9.5.8. Ángulo de triangulación"]
```


### 9.5.1. Estéreo ideal

Para cámaras rectificadas con focal $`f`$` y baseline `$`B`$:

```math
Z=\frac{fB}{d}.
```

Esta ecuación resume la relación estéreo clásica. Si $`(u,v)`$ es un píxel de la cámara izquierda:

```math
X=\frac{(u-c_x)Z}{f_x},
\qquad
Y=\frac{(v-c_y)Z}{f_y}.
```

<img width="850" alt="Triangulación en configuración estéreo ideal" src="https://github.com/user-attachments/assets/355fea41-0d90-4e29-9c52-d1193d7a5a31" />

### 9.5.2. Sensibilidad a disparidad

Derivando:

```math
\frac{\partial Z}{\partial d}=-\frac{fB}{d^2}.
```

Como $`d=fB/Z`$:

```math
|\delta Z|\approx\frac{Z^2}{fB}|\delta d|.
```

El error de profundidad crece aproximadamente con $`Z^2`$. Esta es una conclusión fundamental: un estéreo de baseline fija pierde precisión rápidamente a larga distancia.

### 9.5.3. Efecto de baseline

Aumentar $`B`$ aumenta disparidad y mejora precisión, pero empeora solapamiento, oclusiones y similitud de apariencia. El diseño de un rig estéreo es un compromiso físico, no un parámetro que pueda optimizarse después en software.

<img width="750" alt="Efecto de la baseline sobre precisión de triangulación" src="https://github.com/user-attachments/assets/22ea8ccd-f875-4103-8685-4384a7115571" />

### 9.5.4. Triangulación general

Con matrices de proyección $`P_1,P_2`$` y observaciones `$`x_1,x_2`$`, se busca un punto homogéneo `$`X`$ compatible con ambas proyecciones. Una triangulación lineal construye ecuaciones derivadas de

```math
x_i\times(P_iX)=0.
```

y resuelve mediante SVD.

### 9.5.5. Rayos que no se cortan

Con ruido, dos rayos retroproyectados suelen ser oblicuos y no intersectan exactamente. Triangular significa encontrar una solución que minimiza algún error. Existen diferentes criterios: algebraico, distancia entre rayos, error de reproyección.

### 9.5.6. Triangulación óptima

La solución lineal es una inicialización conveniente, pero no minimiza necesariamente error geométrico en imagen. Un refinamiento puede ajustar el punto 3D para minimizar reproyección en ambas vistas.

### 9.5.7. Quilaridad

Un punto triangulado debe quedar delante de ambas cámaras. Muchos puntos detrás indican pose incorrecta, correspondencias erróneas o convención de transformación invertida.

### 9.5.8. Ángulo de triangulación

Si los dos rayos son casi paralelos, una pequeña perturbación produce un gran cambio de profundidad. El ángulo entre rayos es una medida directa de condicionamiento. Features muy lejanos pueden ser excelentes para estimar rotación pero malos para profundidad.

### 9.5.9. Covarianza aproximada

Si se conoce incertidumbre en píxeles, puede propagarse a 3D mediante Jacobianos. Aunque la segunda pasada no necesita implementar una estimación probabilística completa, es útil comprender que la nube triangulada no tiene precisión uniforme.

### 9.5.10. Profundidad inválida

Disparidad 0 implica profundidad infinita en el modelo ideal. Disparidades negativas o valores marcados como inválidos no deben convertirse a 3D sin filtrado. Una división ciega puede producir puntos gigantes o NaN.

### Implementación práctica prevista — triangulación y propagación de error

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. triangular correspondencias sintéticas con geometría conocida y añadir ruido subpíxel controlado
2. comparar fórmula rectificada Z=fB/d con triangulación general matricial
3. variar baseline y profundidad para medir error 3D frente a error de disparidad
4. calcular ángulo entre rayos y relacionarlo con estabilidad de profundidad
5. reproyectar todos los puntos triangulados y rechazar por error/quilaridad

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- nube triangulada y ground truth
- gráfica error Z frente a profundidad
- gráfica error frente a baseline
- ángulo de triangulación coloreado sobre puntos
- histograma de error de reproyección

**Criterios de validación:**

- se controlarán unidades de f y B para que Z salga en la unidad esperada
- los valores inválidos de disparidad no se convertirán silenciosamente a puntos 3D

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Para cámaras rectificadas con focal $`f`$ y baseline $`B`$:

### ➡️ Siguiente lectura recomendada

Continúa con [9.6. Diseño de un sistema estéreo y análisis de error](#9-6-diseno-estereo).

<a id="9-6-diseno-estereo"></a>

## 9.6. Diseño de un sistema estéreo y análisis de error

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.6. Diseño de un sistema estéreo y análisis de error"]
    A --> I1["9.6.1. Relacionar requisitos con baseline"]
    A --> I2["9.6.2. Focal y campo de visión"]
    A --> I3["9.6.3. Rango de profundidad"]
    A --> I4["9.6.4. Resolución y subpíxel"]
    A --> I5["9.6.5. Error de calibración extrínseca"]
    A --> I6["9.6.6. Error de baseline"]
    A --> I7["9.6.7. Textura artificial"]
    A --> I8["9.6.8. Oclusiones"]
```


### 9.6.1. Relacionar requisitos con baseline

Si se desea una precisión aproximada $`\sigma_Z`$` a distancia `$`Z`$` y se espera error de disparidad `$`\sigma_d`$:

```math
\sigma_Z\approx\frac{Z^2}{fB}\sigma_d.
```

Reorganizando,

```math
B\approx\frac{Z^2\sigma_d}{f\sigma_Z}.
```

Esta relación da una baseline mínima teórica, pero después hay que comprobar solapamiento, tamaño físico y matching.

### 9.6.2. Focal y campo de visión

Una focal mayor aumenta $`f`$ en píxeles y mejora sensibilidad de disparidad, pero reduce FOV para un sensor fijo. En robótica, un FOV estrecho puede perder features durante giros. El diseño debe equilibrar profundidad y cobertura.

### 9.6.3. Rango de profundidad

El mínimo $`Z_{min}`$` determina máxima disparidad. Si el matcher no cubre ese rango, los objetos cercanos quedan inválidos. El máximo `$`Z_{max}`$ puede producir disparidad menor que un píxel, donde la incertidumbre relativa de profundidad es enorme.

### 9.6.4. Resolución y subpíxel

Duplicar resolución aproximadamente duplica focal en píxeles si FOV se mantiene, aumentando disparidad. Pero también aumenta coste y no mejora si la óptica/sensor no resuelven el detalle. El matching subpíxel puede recuperar una fracción de píxel, pero depende de textura y curva de coste.

### 9.6.5. Error de calibración extrínseca

Un pequeño error angular entre cámaras crea disparidad vertical residual y sesgo de profundidad. La rectificación puede ocultar visualmente parte del problema mediante warping, pero la matriz de proyección virtual seguirá derivada de una geometría incorrecta.

### 9.6.6. Error de baseline

Si se utiliza $`B'=B(1+\epsilon)`$, la profundidad estimada se escala aproximadamente por el mismo factor:

```math
Z'\approx Z(1+\epsilon).
```

Por eso medir físicamente o estimar bien la baseline importa en aplicaciones métricas.

### 9.6.7. Textura artificial

Sensores de profundidad activos proyectan IR para crear textura donde el estéreo pasivo fallaría. Conceptualmente siguen resolviendo correspondencias, pero la iluminación estructurada introduce sus propias limitaciones: interferencia, sol, rango y materiales.

### 9.6.8. Oclusiones

Una región visible en la izquierda puede estar oculta en la derecha. No tiene disparidad válida. Los bordes de objeto generan zonas de oclusión cuya anchura aumenta con baseline y diferencia de profundidad.

Una pipeline no debería "rellenar" todas las oclusiones y después tratarlas como medidas igualmente fiables.

### 9.6.9. Reflectividad y superficies problemáticas

Vidrio, espejos, superficies uniformes y patrones repetitivos violan las hipótesis de matching. Un mapa denso suave sobre cristal puede ser una alucinación algorítmica. Más filtros no sustituyen evidencia física.

### 9.6.10. Consistencia temporal

En vídeo, profundidad puede estabilizarse temporalmente, pero solo después de compensar movimiento. Promediar disparidades de píxeles fijos cuando cámara/objetos se mueven mezcla puntos 3D diferentes.

### 9.6.11. Métricas de un mapa de disparidad

Además de error respecto a ground truth, conviene medir:

- porcentaje válido;
- consistencia L/R;
- error en regiones de borde;
- densidad por distancia;
- tiempo por frame;
- estabilidad temporal;
- error de profundidad por bins de Z.

### 9.6.12. Dataset real y sintético

Un dataset sintético permite ground truth perfecto y barrer geometría. Un dataset real revela problemas de sensor que el simulador no reproduce. La validación ideal utiliza ambos.


### 📝 Mini resumen

- Si se desea una precisión aproximada $`\sigmaZ`$ a distancia $`Z`$ y se espera error de disparidad $`\sigmad`$:


## 📝 Mini resumen del apartado 9

- **9.1. Geometría de dos vistas y restricción epipolar**
- **9.2. Matriz esencial, matriz fundamental y pose relativa**
- **9.3. Rectificación estéreo**
- **9.4. Correspondencia densa, Block Matching y SGBM**
- **9.5. Triangulación, profundidad e incertidumbre**
- **9.6. Diseño de un sistema estéreo y análisis de error**

<a id="10-reconstruccion"></a>

# 10. Reconstrucción multivista y conexión con percepción 3D

Una reconstrucción 3D no es solo ejecutar `triangulatePoints`. Requiere una cadena coherente: calibración, correspondencias, estimación de poses, triangulación, selección de inliers y optimización conjunta. En dos vistas la escala monocular es ambigua; con múltiples vistas aparecen además decisiones sobre qué frames utilizar, qué puntos mantener y cómo corregir deriva.

Este capítulo termina deliberadamente en el punto donde el problema deja de ser principalmente una colección de operaciones 2D de OpenCV y pasa a convertirse en procesamiento de nube de puntos, odometría visual o SLAM. El tratamiento geométrico de nubes continúa en [[Open3D]]; la estimación de trayectoria y mapa persistente continúa en [[SLAM]] y [[ORB-SLAM3]].

## Bibliografía y enlaces de interés

- [Hartley & Zisserman — Multiple View Geometry](https://www.robots.ox.ac.uk/~vgg/hzbook/): reconstrucción proyectiva/métrica, triangulación y geometría multivista.
- [Szeliski — Computer Vision](https://szeliski.org/Book/): Structure from Motion y reconstrucción.
- [Triggs et al., 2000 — Bundle Adjustment: A Modern Synthesis](https://hal.inria.fr/inria-00548290/document): referencia clásica para bundle adjustment.
- [OpenCV calib3d](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html): herramientas geométricas utilizadas antes de pasar a Open3D/SLAM.

<a id="10-1-dos-vistas"></a>


## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    A["10. Reconstrucción multivista y conexión con percepción…"]
    A --> S1["10.1. Reconstrucción desde dos vistas"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-1-dos-vistas" "Ir a 10.1. Reconstrucción desde dos vistas"
    A --> S2["10.2. Reconstrucción multivista y bundle adjustment"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-2-multivista" "Ir a 10.2. Reconstrucción multivista y bun…"
    A --> S3["10.3. Degeneraciones, escala y calidad geométrica"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-3-degeneraciones" "Ir a 10.3. Degeneraciones, escala y calida…"
    A --> S4["10.4. De profundidad a nube de puntos"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-4-nube-puntos" "Ir a 10.4. De profundidad a nube de puntos"
    A --> S5["10.5. Puente hacia Open3D, odometría visual y SLAM"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-5-puente" "Ir a 10.5. Puente hacia Open3D, odometría…"
    A --> S6["10.6. Reproducibilidad y criterios de aceptación"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-6-reproducibilidad" "Ir a 10.6. Reproducibilidad y criterios de…"
```

<a id="10-1-reconstruccion-desde-dos-vistas"></a>

## 10.1. Reconstrucción desde dos vistas

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.1. Reconstrucción desde dos vistas"]
    A --> I1["10.1.1. Pipeline mínima"]
    A --> I2["10.1.2. Sistema de referencia de la reconstrucción"]
    A --> I3["10.1.3. Filtrado de puntos"]
    A --> I4["10.1.4. Color de los puntos"]
    A --> I5["10.1.5. Escenas planas"]
    A --> I6["10.1.6. Rotación pura"]
    A --> I7["10.1.7. Bajo parallax"]
    A --> I8["10.1.8. Correspondencias repetitivas"]
```


### 10.1.1. Pipeline mínima

Una reconstrucción sparse de dos vistas calibradas puede organizarse así:

1. detectar y describir features;
2. obtener matches candidatos;
3. estimar E con un método robusto;
4. recuperar pose relativa;
5. triangular inliers;
6. aplicar quiralidad, error de reproyección y ángulo de triangulación;
7. visualizar la estructura resultante.

<img width="800" alt="Pipeline conceptual de reconstrucción desde correspondencias" src="https://github.com/user-attachments/assets/e9a5a9c8-9e16-4567-be96-959eef7aaed0" />

### 10.1.2. Sistema de referencia de la reconstrucción

Habitualmente se fija la primera cámara como origen:

```math
P_1=K[I\mid0],
```

```math
P_2=K[R\mid t].
```

La nube queda expresada en el frame de la primera cámara y la norma de $`t`$ es arbitraria en monocular. Esta elección debe documentarse antes de exportar puntos a Open3D.

### 10.1.3. Filtrado de puntos

No todos los inliers de RANSAC producen triangulaciones fiables. Puede filtrarse por:

- profundidad positiva en ambas cámaras;
- error de reproyección;
- ángulo mínimo entre rayos;
- rango de profundidad plausible;
- consistencia de descriptor;
- parallax mínimo.

### 10.1.4. Color de los puntos

Una nube sparse puede colorearse tomando el valor del píxel en una de las imágenes. Si hay iluminación distinta, ambos colores pueden diferir. El color es una propiedad visual de la reconstrucción, no una garantía de precisión geométrica.

### 10.1.5. Escenas planas

Una escena casi plana puede producir una homografía muy buena y una esencial poco condicionada. La reconstrucción de profundidad será débil. Detectar esta degeneración evita crear una nube aparentemente válida con estructura arbitraria.

### 10.1.6. Rotación pura

Sin traslación no hay baseline, por lo que no existe triangulación métrica de puntos estáticos. Pueden alinearse imágenes mediante una homografía de rotación, pero no recuperar profundidad por parallax.

### 10.1.7. Bajo parallax

Incluso con traslación, si el movimiento es pequeño respecto a la profundidad de escena, los rayos son casi paralelos. La estimación de profundidad se vuelve muy sensible a error de píxel.

### 10.1.8. Correspondencias repetitivas

Una matriz esencial robusta puede descartar muchas, pero una fachada repetitiva puede generar clusters de matches geométricamente plausibles. La distribución espacial y consistencia multiframe serán más fuertes que una pareja aislada.

### Implementación práctica prevista — reconstrucción sparse de dos vistas

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. construir de principio a fin la pipeline feature→matching→E→pose→triangulación
2. mostrar el número de datos que sobreviven en cada etapa
3. filtrar por quiralidad, reproyección y ángulo de triangulación
4. colorear la nube con la imagen de referencia y exportarla a PLY para visualizarla después con Open3D
5. incluir casos de rotación pura, escena plana y bajo parallax para demostrar degeneraciones

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- diagrama de conteo de matches por etapa
- par de imágenes con inliers finales
- nube sparse 3D
- histogramas de reproyección y ángulo
- comparación de caso bien condicionado y degenerado

**Criterios de validación:**

- la escala monocular se etiquetará explícitamente como arbitraria
- el fichero PLY guardará el frame de referencia y unidades/escala conocidas o desconocidas en un README asociado

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Una reconstrucción sparse de dos vistas calibradas puede organizarse así:

### ➡️ Siguiente lectura recomendada

Continúa con [10.2. Reconstrucción multivista y bundle adjustment](#10-2-multivista).

<a id="10-2-multivista"></a>

## 10.2. Reconstrucción multivista y bundle adjustment

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.2. Reconstrucción multivista y bundle adjustment"]
    A --> I1["10.2.1. Añadir una tercera vista"]
    A --> I2["10.2.2. Landmarks"]
    A --> I3["10.2.3. Track multivista"]
    A --> I4["10.2.4. Bundle adjustment"]
    A --> I5["10.2.5. Gauge freedom"]
    A --> I6["10.2.6. Estructura dispersa del problema"]
    A --> I7["10.2.7. Local vs global BA"]
    A --> I8["10.2.8. Pérdidas robustas"]
```


### 10.2.1. Añadir una tercera vista

Con una reconstrucción inicial de dos vistas, una nueva imagen puede incorporarse de dos maneras:

- usar correspondencias 3D↔2D con PnP para estimar su pose;
- triangular nuevos puntos con una cámara ya localizada.

Esta alternancia es la base de muchos sistemas de Structure from Motion incremental.

### 10.2.2. Landmarks

Un punto 3D observado en varias imágenes se convierte en un landmark. Debe mantener asociaciones a las features 2D que lo observan. Una misma observación no debería asociarse a múltiples landmarks incompatibles.

### 10.2.3. Track multivista

Matches pairwise deben encadenarse de forma consistente. Si feature A1 corresponde a B7 y B7 a C4, se forma un track. Errores de asociación se propagan a la reconstrucción; por eso la consistencia de tracks es crítica.

### 10.2.4. Bundle adjustment

BA optimiza simultáneamente poses de cámaras y posiciones 3D minimizando reproyección:

```math
\min_{\{T_i\},\{X_j\}}
\sum_{(i,j)\in\mathcal O}
\rho\left(\left\|p_{ij}-\pi(T_i,X_j)\right\|^2\right).
```

$`\mathcal O`$` es el conjunto de observaciones y `$`\rho`$ puede ser una pérdida robusta.

La diferencia respecto a optimizar cada par de cámaras por separado es que todas las observaciones se vuelven coherentes de forma conjunta.

### 10.2.5. Gauge freedom

En monocular existe libertad global de pose y escala. Para que el problema tenga solución numérica única se fija una gauge, por ejemplo primera cámara en identidad y una escala de referencia.

### 10.2.6. Estructura dispersa del problema

Cada observación conecta una cámara con un landmark, no con todos. El Jacobiano es disperso y los optimizadores especializados explotan esa estructura mediante Schur complement y álgebra sparse.

No desarrollaremos aquí g2o/Ceres; este apartado solo establece la teoría necesaria para comprender por qué SLAM y SfM utilizan optimización de grafos.

### 10.2.7. Local vs global BA

Optimizar todas las cámaras y puntos ofrece coherencia global pero es costoso. Sistemas en tiempo real optimizan ventanas locales y reservan ajustes globales para momentos concretos. Esta idea aparecerá de nuevo en ORB-SLAM3.

### 10.2.8. Pérdidas robustas

Huber, Cauchy y otras pérdidas reducen influencia de residuos grandes. No sustituyen la eliminación de outliers extremos, pero estabilizan la optimización frente a observaciones imperfectas.

### 10.2.9. Re-triangulación

Después de actualizar poses, puntos triangulados con geometría antigua pueden refinarse. BA realiza esa corrección conjuntamente, pero una pipeline didáctica puede mostrar primero el efecto por separado.

### 10.2.10. Incremental vs global SfM

- **Incremental:** inicializa un par, añade cámaras y optimiza repetidamente. Robusto pero puede acumular coste y sesgo de inicialización.
- **Global:** estima relaciones y resuelve muchas poses de forma más conjunta. Puede ser más eficiente a gran escala, pero exige relaciones pairwise fiables.

La wiki de OpenCV se centra en fundamentos. El diseño de un sistema SfM completo merece un proyecto propio o conexión con SLAM.

### Implementación práctica prevista — mini Structure-from-Motion multivista

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. partir de tres a cinco imágenes de una escena estática con suficiente parallax
2. inicializar dos vistas y crear landmarks
3. localizar una tercera vista mediante PnP 3D↔2D y triangular nuevos landmarks
4. mantener tracks multivista con identificadores consistentes
5. preparar los datos para un bundle adjustment posterior, aunque la optimización completa pueda delegarse a una biblioteca en una fase avanzada
6. comparar error de reproyección antes y después de un refinamiento disponible

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- cámaras y landmarks en una vista 3D
- tracks multivista sobre las imágenes
- gráfica de reproyección por cámara
- diagrama bipartito cámara-landmark para explicar sparsity

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Con una reconstrucción inicial de dos vistas, una nueva imagen puede incorporarse de dos maneras:

### ➡️ Siguiente lectura recomendada

Continúa con [10.3. Degeneraciones, escala y calidad geométrica](#10-3-degeneraciones).

<a id="10-3-degeneraciones"></a>

## 10.3. Degeneraciones, escala y calidad geométrica

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.3. Degeneraciones, escala y calidad geométrica"]
    A --> I1["10.3.1. Qué es una degeneración"]
    A --> I2["10.3.2. Escena planar"]
    A --> I3["10.3.3. Rotación pura"]
    A --> I4["10.3.4. Traslación hacia delante"]
    A --> I5["10.3.5. Puntos a gran distancia"]
    A --> I6["10.3.6. Escala monocular"]
    A --> I7["10.3.7. Drift"]
    A --> I8["10.3.8. Calidad de calibración"]
```


### 10.3.1. Qué es una degeneración

Una configuración es degenerada cuando los datos no permiten observar de forma única o estable todos los parámetros del modelo. Un algoritmo puede devolver una matriz numérica aunque el problema geométrico sea irresoluble.

### 10.3.2. Escena planar

Con puntos coplanares, una homografía puede explicar las correspondencias entre vistas. Determinados movimientos no aportan suficiente información para recuperar estructura general. La estimación de fundamental/esencial puede volverse inestable.

### 10.3.3. Rotación pura

Como no hay cambio de centro óptico, no existe baseline. Las direcciones cambian, pero no aparece parallax translacional para triangular profundidad.

### 10.3.4. Traslación hacia delante

Cuando la cámara avanza en dirección de visión, muchas trayectorias apuntan al foco de expansión. Los puntos cercanos al eje óptico tienen poco movimiento lateral y profundidad débil. Además, el epipolo cae dentro de la imagen y las líneas epipolares convergen.

### 10.3.5. Puntos a gran distancia

Se comportan aproximadamente como puntos en el infinito y son muy útiles para rotación, pero aportan poca información de traslación métrica. Una escena dominada por fondo lejano puede producir pose con traslación ruidosa.

### 10.3.6. Escala monocular

Sin una medida métrica externa, una reconstrucción monocular es equivalente bajo transformación de similitud:

```math
X'_j=sRX_j+t.
```

Para fijar escala puede utilizarse:

- baseline estéreo conocida;
- IMU y gravedad/acceleraciones bajo un modelo adecuado;
- tamaño conocido de un objeto;
- sensor de profundidad;
- odometría métrica externa.

### 10.3.7. Drift

En una cadena incremental, pequeños errores de pose se acumulan. Bundle adjustment local reduce error, pero una trayectoria larga puede deformarse globalmente. El cierre de bucle en SLAM añade restricciones entre lugares revisitados.

### 10.3.8. Calidad de calibración

Errores de focal o distorsión pueden parecer movimiento o profundidad. En estéreo, un error de baseline escala directamente la profundidad. La reconstrucción debe entenderse como el resultado de toda la cadena de incertidumbres.

### 10.3.9. Error de feature

La incertidumbre de localización no es igual para todos los puntos. Una esquina nítida subpíxel puede tener error muy pequeño; una feature sobre textura borrosa o un borde, mayor. RANSAC usa a menudo umbrales uniformes por simplicidad, pero un modelo probabilístico ideal ponderaría observaciones según incertidumbre.

### 10.3.10. Condición geométrica

Además de número de puntos, importa su disposición: cobertura amplia, profundidad diversa y suficiente parallax. Una pipeline debería producir métricas de condición para saber cuándo confiar en la reconstrucción.

### 10.3.11. Diagnóstico antes de exportar

Antes de tratar una nube como geometría válida, conviene revisar:

- fracción de inliers;
- reproyección;
- profundidad positiva;
- parallax/ángulo;
- distribución de puntos;
- estabilidad de pose;
- escala y frame.

Esta disciplina evita convertir errores 2D en objetos 3D aparentemente convincentes.

### Implementación práctica prevista — laboratorio de degeneraciones geométricas

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. generar escenas sintéticas con puntos 3D y cámaras configurables para controlar exactamente la geometría
2. comparar traslación lateral, avance frontal, rotación pura, escena planar y puntos muy lejanos
3. medir singular values o métricas de condición de los sistemas lineales junto con error final
4. visualizar parallax y ángulo de triangulación
5. mostrar cómo un error pequeño de focal o baseline sesga la profundidad

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- cinco configuraciones 3D comparables
- gráficas de error/condición
- vectores de flujo proyectado
- nubes trianguladas con incertidumbre coloreada

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Una configuración es degenerada cuando los datos no permiten observar de forma única o estable todos los parámetros del modelo.

### ➡️ Siguiente lectura recomendada

Continúa con [10.4. De profundidad a nube de puntos](#10-4-nube-puntos).

<a id="10-4-nube-puntos"></a>

## 10.4. De profundidad a nube de puntos

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.4. De profundidad a nube de puntos"]
    A --> I1["10.4.1. Retroproyección métrica"]
    A --> I2["10.4.2. Depth vs range"]
    A --> I3["10.4.3. Unidades"]
    A --> I4["10.4.4. Píxeles inválidos"]
    A --> I5["10.4.5. Color"]
    A --> I6["10.4.6. Frame de la nube"]
    A --> I7["10.4.7. Densidad no uniforme"]
    A --> I8["10.4.8. Bordes de profundidad"]
```


### 10.4.1. Retroproyección métrica

Dado un mapa de profundidad $`Z(u,v)`$ y una cámara pinhole:

```math
X=\frac{(u-c_x)Z}{f_x},
\qquad
Y=\frac{(v-c_y)Z}{f_y},
\qquad
Z=Z.
```

Cada píxel válido genera un punto 3D en el frame de cámara.

### 10.4.2. Depth vs range

Algunos sensores llaman "depth" a distancia sobre el eje $`Z`$; otros pueden representar distancia euclídea a lo largo del rayo. Las fórmulas anteriores suponen profundidad Z. Confundir ambas definiciones produce deformaciones crecientes hacia los bordes de imagen.

### 10.4.3. Unidades

Sensores RGB-D pueden guardar profundidad en milímetros como `uint16`, o aplicar un factor de escala. Antes de convertir a metros debe conocerse la especificación. Un factor 1000 olvidado crea una nube con geometría relativa correcta pero tamaño absurdo.

### 10.4.4. Píxeles inválidos

Cero, NaN o valores especiales pueden representar ausencia de medida. Deben filtrarse antes de generar la nube. También se aplican rangos mínimos y máximos físicos del sensor.

### 10.4.5. Color

Si RGB y profundidad están ya registrados en el mismo frame, puede asignarse el color del mismo píxel. Si proceden de cámaras diferentes, hace falta una calibración extrínseca y reproyección entre sensores.

### 10.4.6. Frame de la nube

La retroproyección produce puntos en el frame de la cámara de profundidad. Para fusionar varias capturas se transforman a un frame común mediante poses:

```math
P_w=T_{wc}P_c.
```

La teoría de estas transformaciones pertenece a Matrices de Transformación; aquí solo se aplica.

### 10.4.7. Densidad no uniforme

Una imagen tiene muestras uniformes en ángulo/píxel, no en superficie 3D. La separación métrica entre puntos aumenta con profundidad. Una nube RGB-D es por tanto mucho más densa cerca de la cámara que lejos.

### 10.4.8. Bordes de profundidad

Cerca de una discontinuidad, el píxel puede mezclar foreground/background o la correspondencia estéreo puede equivocarse. Se producen *flying pixels*. Filtrado 3D posterior ayuda, pero la causa se encuentra en la medida original.

### 10.4.9. Exportación

PLY/PCD almacenan puntos y opcionalmente color/normales. La wiki de [[Open3D]] explicará lectura, filtrado, normales, registro y mallas. OpenCV llega hasta generar una nube geométricamente correcta y bien documentada.

### Implementación práctica prevista — profundidad a nube de puntos

> Esta implementación se realizará en la **segunda pasada**. En esta primera fase no se desarrolla todavía el programa; se deja especificado qué debe demostrar para que el código futuro tenga una finalidad pedagógica clara.

El ejemplo deberá:
1. convertir un mapa de profundidad calibrado a XYZ utilizando K
2. distinguir mediante un ejemplo profundidad Z y range radial
3. filtrar valores inválidos y rangos físicamente imposibles
4. asignar RGB cuando los datos estén registrados y documentar el frame de la nube
5. exportar PLY y abrirlo con una herramienta de visualización/Open3D sin realizar todavía procesamiento 3D avanzado

**Implementaciones previstas:**

- Python 3 + OpenCV.
- C++17 + OpenCV, con CMake.

**Recursos visuales que deberá generar:**

- mapa de profundidad original
- nube coloreada
- vista lateral que muestre densidad con distancia
- visualización de puntos inválidos/flying pixels

**Criterios de validación:**

- se comprobará la unidad de profundidad mediante una distancia conocida
- el README del resultado indicará K, factor de escala y frame

El programa completo se enlazará desde este apartado cuando se implemente. La explicación de sintaxis de Python o C++ se mantendrá breve y se remitirá a la wiki de Programación.


### 📝 Mini resumen

- Dado un mapa de profundidad $`Z(u,v)`$ y una cámara pinhole:

### ➡️ Siguiente lectura recomendada

Continúa con [10.5. Puente hacia Open3D, odometría visual y SLAM](#10-5-puente).

<a id="10-5-puente"></a>

## 10.5. Puente hacia Open3D, odometría visual y SLAM

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.5. Puente hacia Open3D, odometría visual y SLAM"]
    A --> I1["10.5.1. Qué termina aquí"]
    A --> I2["10.5.2. Open3D"]
    A --> I3["10.5.3. Odometría visual"]
    A --> I4["10.5.4. SLAM"]
    A --> I5["10.5.5. ORB-SLAM3"]
    A --> I6["10.5.6. Ejemplo robótico con Gazebo/ROS 2"]
    A --> I7["10.5.7. Qué debe poder hacer el lector al terminar Open…"]
```


### 10.5.1. Qué termina aquí

OpenCV proporciona herramientas excelentes para:

- imagen y vídeo;
- calibración;
- features y matching;
- PnP;
- homografías;
- matrices E/F;
- rectificación y estéreo;
- triangulación;
- operaciones 2D y geometría multivista básica.

A partir de una nube 3D, muchas tareas pasan a ser geométricas en espacio tridimensional y encajan mejor en Open3D.

### 10.5.2. Open3D

La hoja [[Open3D]] continuará con:

- representación de point clouds;
- voxel downsampling;
- eliminación de outliers;
- KD-trees y vecinos;
- estimación de normales;
- FPFH;
- registro global;
- ICP;
- pose graphs;
- RGB-D/TSDF;
- reconstrucción de superficies.

La conexión natural es:

```text
OpenCV: píxel/depth -> XYZ
                 ↓
Open3D: nube -> filtrado -> registro -> reconstrucción
```

### 10.5.3. Odometría visual

Visual Odometry estima movimiento incremental de cámara a partir de imágenes. Puede utilizar:

- 2D–2D: esencial + triangulación;
- 3D–2D: PnP cuando ya existen landmarks;
- RGB-D/estéreo: correspondencias con escala métrica.

Este capítulo ha construido todas esas piezas, pero no desarrolla una arquitectura completa de odometría. Esa arquitectura se estudia en [[SLAM]].

### 10.5.4. SLAM

SLAM añade al movimiento local un mapa persistente, optimización y mecanismos para controlar deriva. Conceptos como keyframes, landmarks, bundle adjustment, pose graph, loop closure y relocalización se explican en [[SLAM]].

La hoja SLAM está marcada como contenido migrable al futuro repositorio de Robótica. OpenCV no duplicará esa teoría.

### 10.5.5. ORB-SLAM3

[[ORB-SLAM3]] estudia una implementación concreta y su código C++. Allí se verá cómo ORB-SLAM3 conecta:

- ORB;
- matching;
- modelos de movimiento;
- inicialización monocular;
- tracking;
- local mapping;
- bundle adjustment;
- place recognition;
- loop closing;
- Atlas y mapas múltiples;
- integración visual-inercial.

La teoría genérica permanece en SLAM y las primitivas visuales en OpenCV. De esta forma cada concepto tiene una fuente canónica y evitamos repetir explicaciones.

### 10.5.6. Ejemplo robótico con Gazebo/ROS 2

En futuras fases algunos ejemplos podrán obtener datos desde sensores simulados en Gazebo y transportarlos mediante ROS 2. Esa infraestructura se utilizará **sin enseñar ROS 2 en esta wiki**. La explicación empezará en la información perceptiva recibida: imágenes, calibración, profundidad o nubes.

Un ejemplo completo podría simular una cámara estéreo o RGB-D en Gazebo, guardar un dataset reproducible y ejecutar sobre él las mismas pipelines de OpenCV/Open3D que sobre un sensor real.

### 10.5.7. Qué debe poder hacer el lector al terminar OpenCV

Al terminar esta hoja, el lector debería ser capaz de razonar sobre una pipeline y responder:

- qué representa realmente cada píxel;
- qué efectos de cámara pueden sesgar el algoritmo;
- cómo se proyecta un punto 3D;
- cómo se calibra y valida una cámara;
- qué filtro es coherente con un tipo de ruido;
- cómo pasar de píxeles a regiones y formas;
- por qué un feature se detecta y cómo se describe;
- cómo distinguir match de inlier geométrico;
- qué significan E y F;
- cómo se obtiene disparidad y profundidad;
- cuándo una triangulación es poco fiable;
- cómo exportar estructura 3D sin perder frame, escala y unidades;
- qué conceptos deben continuar en Open3D o SLAM.


### 📝 Mini resumen

- OpenCV proporciona herramientas excelentes para:

### ➡️ Siguiente lectura recomendada

Continúa con [10.6. Reproducibilidad y criterios de aceptación](#10-6-reproducibilidad).

<a id="10-6-reproducibilidad"></a>

## 10.6. Reproducibilidad y criterios de aceptación

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.6. Reproducibilidad y criterios de aceptación"]
    A --> I1["10.6.1. Una reconstrucción es un experimento"]
    A --> I2["10.6.2. Métricas por etapa"]
    A --> I3["10.6.3. Error de reproyección no es error 3D"]
    A --> I4["10.6.4. Visualización de cámaras"]
    A --> I5["10.6.5. Convención de trayectoria"]
    A --> I6["10.6.6. Ground truth"]
    A --> I7["10.6.7. Separar salida de cálculo y salida visual"]
    A --> I8["10.6.8. Criterio de aceptación de un ejemplo"]
```


### 10.6.1. Una reconstrucción es un experimento

Para repetir una reconstrucción hacen falta más datos que las imágenes finales. Deben conservarse:

- imágenes originales;
- calibración y resolución;
- timestamps;
- parámetros del detector/matcher;
- semilla del estimador robusto cuando sea relevante;
- convención de poses;
- criterios de filtrado;
- versiones de software;
- resultados intermedios.

Sin esto, una nube PLY aislada es difícil de auditar.

### 10.6.2. Métricas por etapa

Una pipeline geométrica debería registrar como mínimo:

```text
features A/B
matches candidatos
matches tras ratio/cross-check
inliers RANSAC
error de modelo
puntos triangulados
puntos con quiralidad válida
puntos tras reproyección/parallax
```

Una caída brusca entre etapas identifica el cuello de botella.

### 10.6.3. Error de reproyección no es error 3D

Un punto muy lejano puede tener una reproyección excelente y profundidad muy incierta. Por eso deben combinarse reproyección y ángulo de triangulación. Cuando haya ground truth 3D, se evaluará directamente error métrico.

### 10.6.4. Visualización de cámaras

Las poses deben mostrarse con frustums orientados, no solo puntos. Un error de convención mundo→cámara se detecta inmediatamente cuando todos los frustums apuntan en sentido contrario.

### 10.6.5. Convención de trayectoria

Se indicará si una pose almacenada es $`T_{cw}`$` o `$`T_{wc}`$. Para comparar trayectorias, ambas deben convertirse a la misma convención y frame. En monocular también hace falta alineación de escala/similitud.

### 10.6.6. Ground truth

Datasets como EuRoC/TUM/KITTI tienen diferentes sensores, frames y formatos. La segunda pasada no copiará datasets grandes al repositorio; proporcionará scripts/instrucciones y adaptadores. El ground truth se interpretará según documentación original.

### 10.6.7. Separar salida de cálculo y salida visual

La nube usada para métricas no debe reescalarse para visualización. La disparidad original no debe sustituirse por el colormap. Las poses no deben redondearse para imprimir y después reutilizarse. Cada representación visual será derivada de datos de cálculo inmutables.

### 10.6.8. Criterio de aceptación de un ejemplo

Un ejemplo futuro se considerará completo cuando:

1. tenga objetivo pedagógico definido;
2. exista en Python y C++ cuando corresponda;
3. produzca los mismos conceptos/resultados dentro de tolerancias razonables;
4. tenga datos de entrada reproducibles;
5. guarde resultados de forma automática;
6. incluya casos correctos y al menos un fallo significativo;
7. documente parámetros;
8. tenga una métrica o comprobación numérica;
9. genere los assets utilizados por la wiki;
10. enlace teoría ↔ código ↔ resultado sin duplicar explicaciones de programación.

### 10.6.9. Arquitectura futura de código

Los ejemplos se organizarán por apartados conceptuales, no como una carpeta genérica con decenas de scripts sueltos. Una estructura posible será:

```text
OpenCV/
  01_fundamentos_adquisicion/
  02_modelo_camara/
  03_calibracion_pose/
  ...
  assets/
    01_.../
    02_.../
  utils/
  legacy/
```

Dentro de cada apartado se decidirá si un programa grande o varios pequeños son más didácticos. No se forzará una estructura idéntica si el concepto no la necesita.

### 10.6.10. Legacy

El código histórico seguirá en `legacy` como referencia. No se enlazará como implementación oficial de la nueva wiki. Cuando un ejemplo nuevo reemplace funcionalidad antigua, se podrá comparar y, en una fase futura, decidir qué material legacy merece conservarse.

### 10.6.11. Recursos visuales

Las imágenes históricas útiles se conservan temporalmente en esta revisión. En la segunda pasada se priorizarán resultados generados por nuestros propios ejemplos y `utils`, de forma que una figura importante pueda reproducirse. Diagramas puramente conceptuales podrán mantenerse o rediseñarse si aportan claridad.

### 10.6.12. Gazebo y sensores simulados

Los ejemplos que necesiten una escena controlada podrán usar Gazebo y ROS 2 para transportar datos. Esa infraestructura no será materia de esta hoja. Los assets deberán poder generarse con un comando documentado, y la explicación empezará desde la imagen/profundidad recibida.

---

## Resumen global

---

## Resumen global

La visión por computador clásica puede entenderse como una cadena de modelos que reducen progresivamente la ambigüedad:

1. **Adquisición:** controlar qué señal se mide.
2. **Modelo de cámara:** relacionar mundo 3D y píxel 2D.
3. **Procesamiento:** mejorar o transformar la señal sin perder de vista el objetivo.
4. **Segmentación/representación:** convertir píxeles en estructuras.
5. **Features:** crear correspondencias dispersas reproducibles.
6. **Geometría multivista:** imponer restricciones físicas a esas correspondencias.
7. **Triangulación/estéreo:** recuperar profundidad.
8. **Reconstrucción:** integrar observaciones en estructura 3D.
9. **Open3D/SLAM:** procesar esa geometría y estimar mapas/trajectorias a mayor escala.

La segunda pasada de esta wiki desarrollará los programas Python/C++ y los recursos visuales especificados en cada apartado. La prioridad será que cada ejemplo demuestre una idea concreta y genere resultados reproducibles, no aumentar el número de scripts sin propósito.

---

[⬆️ Volver al índice](#indice)

### 📝 Mini resumen

- Para repetir una reconstrucción hacen falta más datos que las imágenes finales.


## 📝 Mini resumen del apartado 10

- **10.1. Reconstrucción desde dos vistas**
- **10.2. Reconstrucción multivista y bundle adjustment**
- **10.3. Degeneraciones, escala y calidad geométrica**
- **10.4. De profundidad a nube de puntos**
- **10.5. Puente hacia Open3D, odometría visual y SLAM**
- **10.6. Reproducibilidad y criterios de aceptación**

---

## 🔗 Conexiones de la hoja

- [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D) continúa desde profundidad y nubes de puntos hacia registro, superficies e integración 3D.
- [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM) reutiliza geometría multivista, asociación y estimación de movimiento para localización y mapeado.
- [ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3) muestra una implementación concreta de muchas piezas estudiadas en los apartados 8–10.
- [Proyecto Final](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final) integra adquisición, calibración, frontend visual, reconstrucción y evaluación.

[⬆️ Volver al índice](#indice)  
[🏠 Volver a la Home de Visión por Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki)
