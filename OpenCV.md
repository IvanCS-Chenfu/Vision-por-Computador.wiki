<a id="inicio"></a>

# OpenCV

> Hoja extensa de **Visión por Computador con OpenCV** orientada a robótica. Esta versión reconstruye y amplía el contenido histórico de la wiki: conserva sus explicaciones e imágenes útiles, corrige conceptos cuando es necesario y reorganiza la materia en una progresión única desde la adquisición de una señal visual hasta la geometría multivista y la reconstrucción 3D.
>
> **Estado de esta fase:** la teoría y la estructura quedan preparadas. Los nuevos programas Python/C++, imágenes reproducibles y vídeos se desarrollarán en una segunda pasada. Cada apartado práctico contiene una especificación explícita de lo que deberá implementar y mostrar ese material.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador / Percepción robótica |
| Tema | OpenCV y fundamentos de visión clásica |
| Nivel | Básico → Intermedio → Avanzado |
| Requisitos | Álgebra lineal, geometría, probabilidad básica y programación |
| Herramientas objetivo | OpenCV 4.x, NumPy, C++17, CMake; Gazebo/ROS 2 solo como infraestructura de algunos ejemplos |
| Lenguajes de los futuros ejemplos | Python y C++ |
| Aplicaciones | Cámaras, inspección, percepción móvil, matching, estéreo, reconstrucción 3D, frontend visual de SLAM |
| Conexiones | Open3D, SLAM, ORB-SLAM3, Métodos Matemáticos, Programación |

---

## 🧭 Antes de leer esta hoja

La geometría de rotaciones, traslaciones, frames y matrices homogéneas se considera contenido canónico de [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n). Cuando estos conceptos aparezcan aquí se recordará únicamente lo necesario para aplicarlos a una cámara.

Para sintaxis y fundamentos de lenguaje se debe consultar [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) y [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). Aquí solo se comentarán detalles de programación que afecten directamente al procesamiento de imágenes o a las estructuras de OpenCV.

---

<a id="indice"></a>

## 📑 Índice general

- [1. Fundamentos, adquisición y señal visual](#1-fundamentos)
  - [1.1. Visión por computador e imagen digital](#1-1-fundamentos)
  - [1.2. Adquisición, iluminación, color, sensores y digitalización](#1-2-adquisicion)
- [2. Formación de imagen, óptica y calibración](#2-geometria-camara)
  - [2.1. Formación geométrica de la imagen y modelo de cámara](#2-1-formacion)
  - [2.2. Calibración monocular, distorsión y validación](#2-2-calibracion)
  - [2.3. Estimación de pose con PnP y relación entre frames](#2-3-pnp)
- [3. Herramientas matemáticas y procesamiento digital](#3-procesamiento)
  - [3.1. Relaciones de píxeles, histogramas, LUT, convolución, correlación y Fourier](#3-1-herramientas)
  - [3.2. Ruido, suavizado, realce, gradientes, bordes y transformaciones](#3-2-procesamiento)
- [4. Segmentación, regiones, representación y morfología](#4-segmentacion-representacion)
  - [4.1. Segmentación por frontera, umbral y regiones](#4-1-segmentacion)
  - [4.2. Representación, descriptores de forma, textura y morfología](#4-2-representacion)
- [5. Características locales, descriptores, matching y seguimiento](#5-caracteristicas)
  - [5.1. Harris, KLT, SIFT, SURF, FAST, BRIEF, ORB y emparejamiento](#5-1-caracteristicas)
  - [5.2. Matching robusto, homografías, RANSAC y flujo óptico](#5-2-matching)
- [6. Geometría multivista, estéreo y reconstrucción 3D](#6-multivista)
  - [6.1. Geometría epipolar, matrices esencial y fundamental](#6-1-epipolar)
  - [6.2. Rectificación, correspondencias, disparidad y profundidad](#6-2-estereo)
  - [6.3. Triangulación y reconstrucción desde varias vistas](#6-3-triangulacion)
- [7. Diseño de una tubería de percepción reproducible](#7-ingenieria)
  - [7.1. Validación, rendimiento, datasets y depuración](#7-1-validacion)
  - [7.2. Plan de ejemplos integradores y conexión con Open3D/SLAM](#7-2-integracion)

> El índice muestra únicamente **apartados y subapartados** (`X` y `X.Y`). Los niveles `X.Y.Z` aparecen dentro de la explicación para estructurar la materia sin hacer ilegible el índice.

---

## 🧠 Mapa general

```mermaid
flowchart LR
    A[Escena y luz] --> B[Sensor / cámara]
    B --> C[Imagen digital]
    C --> D[Calibración]
    C --> E[Procesamiento]
    E --> F[Segmentación]
    E --> G[Features]
    G --> H[Matching / tracking]
    D --> I[Geometría multivista]
    H --> I
    I --> J[Estéreo / triangulación]
    J --> K[Nube / reconstrucción 3D]
    K --> L[Open3D]
    H --> M[SLAM]
    click L "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D"
    click M "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM"
```

---

<a id="1-fundamentos"></a>

# 1. Fundamentos, adquisición y señal visual

Una tubería de visión no comienza en `cv::Mat` ni en un `numpy.ndarray`: comienza en una escena física iluminada, una óptica, un sensor y un proceso de muestreo. Esta distinción evita tratar como “errores del algoritmo” fenómenos que ya nacen en la adquisición: saturación, blur de movimiento, rolling shutter, aliasing, cuantificación, cambios de exposición o balance de blancos.

Una imagen es una **medida**, no una copia perfecta del mundo. Dos cámaras observando la misma escena pueden producir valores distintos aun cuando tengan la misma resolución. Del mismo modo, una única cámara pierde directamente la componente de profundidad: cada píxel identifica un rayo de observación y no un punto 3D único. Esta ambigüedad es la razón geométrica por la que aparecen estéreo, triangulación, movimiento de cámara y SLAM.

### Bibliografía y enlaces de interés

- [OpenCV 4.x documentation](https://docs.opencv.org/4.x/) — referencia de la biblioteca y convenciones de las estructuras de imagen.
- [Computer Vision: Algorithms and Applications — Richard Szeliski](https://szeliski.org/Book/) — adquisición, formación de imagen, procesamiento y geometría.
- [Digital Image Processing — Gonzalez & Woods](https://www.pearson.com/en-us/subject-catalog/p/digital-image-processing/P200000003224) — muestreo, cuantificación y procesamiento digital.
- [Apuntes históricos: Tema 1](https://github.com/user-attachments/files/25093461/Tema.1.pdf) — material utilizado en la versión anterior de esta wiki.
- [Apuntes históricos: Tema 2](https://github.com/user-attachments/files/25093907/Tema.2.pdf) — adquisición e iluminación.

<a id="1-1-fundamentos"></a>

## 1.1. Visión por computador e imagen digital


La visión por computador intenta inferir propiedades del mundo a partir de señales visuales. Dependiendo del problema, la salida puede ser una medida geométrica —posición, orientación, distancia, velocidad—, una descripción de forma, una máscara de regiones, una correspondencia entre vistas o una representación tridimensional. En robótica interesan especialmente las salidas que pueden mantenerse consistentes entre frames y relacionarse con un sistema de coordenadas.

### 1.1.1. Imagen como función discreta

Una imagen monocroma se puede representar como una función discreta $I(u,v)$ definida sobre una rejilla de píxeles. Una imagen de color añade una dimensión de canales. En OpenCV el origen de la imagen se encuentra en la esquina superior izquierda; la coordenada horizontal suele escribirse $u$ o $x$ y aumenta hacia la derecha, mientras la vertical $v$ o $y$ aumenta hacia abajo. Esta convención no es un frame cartesiano 3D y no debe mezclarse con los ejes del mundo o de la cámara.

La matriz contiene **muestras** de una señal. La resolución espacial indica cuántas muestras se almacenan, pero no determina por sí sola la resolución física del sistema. El detalle observable depende también de la óptica, el tamaño de píxel, el enfoque, el movimiento, el contraste, el ruido y la distancia al objeto.

### 1.1.2. Profundidad de dato, canales y rango

Una imagen `uint8` puede representar valores de 0 a 255; una imagen `uint16` permite un rango entero mayor; una imagen de punto flotante puede almacenar valores normalizados, radiancia, disparidad, profundidad u otras magnitudes. Convertir el tipo no cambia automáticamente el significado físico: pasar de `uint8` a `float32` produce, salvo una escala explícita, valores flotantes entre 0 y 255.

OpenCV representa habitualmente una imagen en C++ mediante `cv::Mat` y en Python la expone como un `numpy.ndarray`. El número de filas corresponde normalmente a la altura y el número de columnas al ancho. En imágenes de color aparece una tercera dimensión de canales. OpenCV usa por defecto el orden **BGR** para muchas funciones históricas; otras librerías de visualización suelen esperar RGB.

### 1.1.3. Regiones de interés, copias y memoria

Una ROI permite trabajar sobre una parte de la imagen sin copiar todos sus píxeles. Esta eficiencia tiene una consecuencia: una vista puede compartir memoria con la imagen de origen. En C++, `cv::Mat` usa conteo de referencias y `clone()`/`copyTo()` permiten crear copias independientes. En Python, muchos slices de NumPy son vistas. Esta distinción se vuelve importante cuando varias etapas de una tubería comparten imágenes.

### 1.1.4. Bajo, medio y alto nivel

La frontera no es rígida, pero resulta útil distinguir: adquisición/preprocesamiento de bajo nivel; segmentación, features y geometría de nivel intermedio; interpretación semántica o toma de decisiones de nivel alto. OpenCV cubre especialmente bien visión clásica de bajo e intermedio nivel y proporciona infraestructura para integrar otros modelos. El reconocimiento aprendido se mantiene, por ahora, en la hoja independiente [Reconocimiento de Patrones](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones).


### 1.1.11. De una imagen 2D a información del entorno
- Error: Plasma una imagen 2D de un espacio 3D. No tenemos profundidad.
- Solución: Si ponemos dos cámaras separadas, realizamos 2 fotos y nos enfocamos en el mismo objeto en ambas fotos, si sabemos la distancia entre ambas cámaras podremos saber la distancia a la que las cámaras están de dicho objeto.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/254cbf06-c933-42a1-8aa7-d8747c2c134a" />
</p>

### 1.1.12. Imagen digitalizada
#### 1.1.12.1. Blanco y Negro
- Cámara: El sensor utilizado es sensible a la cantidad de luz que entra. Si entra poca luz (píxel negro), la señal dada es pequeña. Si entra mucha luz (píxel blanco), la señal dada es alta.

- Explicación Digital: Se divide la imagen en Pixeles. A cada píxel se le asigna un valor desde el 0 (ausencia de luz o negro absoluto) al 255 (luz máxima o blanco absoluto). Finalmente se crea una matriz bidimensional (cada celda representa a un píxel) en la cual se escriben dichos valores.

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/19f152bf-e8c2-4093-874d-9c730b5c42df" />
</p>

#### 1.1.12.2. Color
- Cámara: El sensor utilizado es sensible a la cantidad de rojo, azul y verde que entra. Esto se puede conseguir de varias formas las cuales veremos en [Adquisición de Imagenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-2-adquisicion).

- Explicación Digital: El mecanismo es prácticamente igual que utilizando. Como la cámara es sensible a 3 colores en vez de a la cantidad de luz, en vez de tener un valor para cada pixel tendremos 3 valores (tendremos finalmente 3 matrices bidimensionales para cada imagen).

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/23f5d2e6-5e92-4cc2-8b62-8c02ce3149a5" />
</p>

### 1.1.13. Factores que intervienen en una imagen
#### 1.1.13.1. Al Obtener la Imagen

- Iluminación de la Escena.
- La Geometría del Objeto.
- Color y Textura del Objeto.
- Distorsión de los Sistemas de Adquisición: En algunas lentes se puede apreciar un error y alargar los extremos al realizar la fotografía (por eso las fotos se hacen desde el centro).
- Ruido Externo.

#### 1.1.13.2. Al Procesar la Imagen
- Gran Cantidad de Datos: Una imagen muy simple puede ocupar más que 100 páginas de texto.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/ba48b830-7762-419e-ac49-13b866fc6b6d" />
</p>

- Gran Capacidad de Procesamiento: Puede obtener información muy precisa en grandes cantidades y a una gran velocidad. El ojo humano procesa una imagen de forma relativa, sin embargo, un ordenador lo hace de forma absoluta.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/be756e85-37e9-442f-a514-3d08c1e7ad3a" />
</p>

- Espectro de la Luz: Nosotros solo observamos en el espectro visible, sin embargo, una cámara puede ser sensible a cualquier frecuencia del espectro de la luz. 

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/f708e6c6-cc79-42d5-aaf4-cd0cecc3314a" />
</p>

### 1.1.14. Etapas de un sistema de visión por computador
- Todos los Niveles

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/0a3589ba-473e-4c59-a254-4cddad870d4e" />
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/4bb1a1ad-0205-4690-829a-ba3a3fffa1d4" />
</p>

- Nivel Bajo (Adquisición y Digitalización)

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/9106d3c2-ff6c-49f9-a697-65be21f64724" />
</p>


# [Bibliografía](https://github.com/user-attachments/files/25093461/Tema.1.pdf)

### Profundización: qué información contiene realmente una imagen digital

**Resolución, campo de visión y detalle no son sinónimos.** Dos cámaras de 1920×1080 pueden observar cantidades de detalle muy diferentes si cambian la focal, el tamaño de sensor, la calidad óptica o el enfoque. El tamaño angular aproximado cubierto por un píxel depende del campo de visión; por eso un objeto de diez píxeles de ancho en una cámara no representa necesariamente el mismo tamaño angular que diez píxeles en otra. Cuando un algoritmo usa umbrales medidos en píxeles —radio de una operación morfológica, tamaño de una ventana, desplazamiento máximo de un track— esos parámetros dejan de ser equivalentes al cambiar resolución o focal.

**Rango dinámico y saturación.** Un píxel saturado ha perdido información sobre la cantidad de luz que excede el máximo representable. Reducir posteriormente el brillo no recupera esa información. En el extremo opuesto, una región casi negra puede quedar dominada por ruido de lectura/cuantificación. Para visión geométrica, una imagen “bien expuesta” no significa necesariamente estética fotográfica: interesa conservar gradientes y textura en las regiones donde se tomarán medidas.

**Gamma y linealidad.** Muchas imágenes de consumo están codificadas con una curva no lineal aproximada a sRGB. Operaciones como promediar intensidades, modelar brillo o comparar fotométricamente imágenes tienen una interpretación física distinta si se realizan sobre valores gamma-compressed o lineales. Para filtros geométricos clásicos la diferencia puede ser tolerable; para visión directa/fotométrica puede ser crítica.

**Orden y semántica de canales.** Una matriz de tres canales no garantiza que represente BGR. Puede ser RGB, HSV, Lab, una normal codificada, un mapa de flujo o cualquier tensor de tres componentes. Las funciones deben documentar la semántica de entrada/salida y no deducirla únicamente del `shape`/tipo.

**Tiempo como dimensión de los datos.** En vídeo, cada frame debería entenderse como una observación en un instante. Duplicar, saltar o reordenar frames cambia velocidades aparentes y puede invalidar integración temporal. Para futuras prácticas de tracking se conservará el índice/timestamp y no se asumirá que `waitKey` define el tiempo físico de captura.

| Confusión frecuente | Por qué es incorrecta | Qué comprobar |
|---|---|---|
| “Más megapíxeles = más precisión” | La óptica, blur y FOV pueden dominar | Tamaño angular del píxel, MTF/enfoque, SNR |
| “`float32` significa valores 0–1” | El tipo no fija la escala | rango y unidades documentadas |
| “Una imagen gris pierde solo color” | Puede cambiar también contraste si la conversión no es la adecuada | pesos/espacio de color de la conversión |
| “El frame 100 ocurrió exactamente a 100/FPS” | cámaras/backends pueden tener jitter o frames perdidos | timestamps reales cuando existan |


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **fundamentos de imagen, lectura y vídeo**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. cargar imágenes de varios formatos y comprobar explícitamente los errores de lectura;
2. mostrar tamaño, tipo, número de canales, mínimo/máximo y memoria aproximada;
3. comparar BGR y RGB y demostrar cómo una interpretación errónea de canales altera el color;
4. crear y modificar ROIs mostrando la diferencia entre vista y copia;
5. leer un vídeo y una cámara conservando FPS y timestamps disponibles, sin mezclar adquisición y procesamiento;
6. guardar resultados sin recomprimir innecesariamente datos que deban compararse píxel a píxel.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- panel con una imagen original, sus canales y una ROI;
- captura que muestre BGR frente a RGB;
- vídeo corto donde se visualicen metadatos y número de frame.

**Criterios de validación:**
- verificar que el resultado sea idéntico conceptualmente en Python y C++;
- comprobar qué operaciones comparten memoria y cuáles realizan copia.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="1-2-adquisicion"></a>

## 1.2. Adquisición, iluminación, color, sensores y digitalización


La calidad de una percepción depende de que la señal de entrada contenga información suficiente. Antes de elegir un detector, conviene preguntarse si el contraste, la exposición, la longitud de onda, el enfoque y la geometría de iluminación hacen observable aquello que se pretende medir. En aplicaciones industriales, cambiar la iluminación suele ser más efectivo que encadenar filtros para reparar una captura deficiente.

### 1.2.1. Exposición, apertura, ganancia y movimiento

La exposición integra luz durante un intervalo. Aumentar el tiempo de exposición mejora la cantidad de señal disponible, pero incrementa el blur cuando hay movimiento relativo. La apertura controla el flujo luminoso y también influye en profundidad de campo y difracción. La ganancia electrónica —frecuentemente presentada como ISO en fotografía— amplifica la señal y el ruido; no sustituye a captar más fotones.

Para vídeo, FPS y tiempo de exposición son magnitudes relacionadas pero diferentes: una cámara puede entregar 30 frames/s con exposiciones mucho menores que $1/30$ s. En percepción dinámica importa además la sincronización entre cámaras, IMU u otros sensores.

### 1.2.2. Rolling shutter y global shutter

Un global shutter expone idealmente todos los píxeles durante el mismo intervalo. Un rolling shutter lee/exhibe filas en instantes distintos; con movimiento rápido la imagen ya no corresponde a una única pose de cámara. Esta deformación no debe confundirse con una distorsión radial: depende del tiempo y del movimiento. Para geometría multivista precisa, este detalle puede dominar el error aunque la calibración intrínseca sea buena.

### 1.2.3. Muestreo, cuantificación y aliasing

La digitalización convierte una señal espacial/temporal continua en muestras y niveles discretos. Si existen frecuencias espaciales por encima de lo que la rejilla puede representar, aparecen aliasing, moiré o patrones falsos. Un filtro óptico de paso bajo y un muestreo adecuado reducen el problema. La cuantificación introduce un error adicional cuya importancia depende del número de bits y del ruido de la señal.

### 1.2.4. Color como representación

RGB/BGR es natural para adquisición y visualización; HSV/HSL separan matiz y componentes relacionadas con saturación/brillo y resultan útiles para reglas de color; CIE Lab busca una representación más próxima a diferencias perceptuales; escalas de gris reducen dimensionalidad cuando la cromaticidad no aporta información. Ningún cambio de espacio de color crea información nueva, pero puede hacer lineal o separable una decisión que era incómoda en RGB.

Debe recordarse que una cámara real aplica respuesta espectral, demosaicing, balance de blancos, gamma y procesamiento del ISP. Por eso “RGB = intensidad física” solo es una aproximación. Para fotometría rigurosa se necesita caracterizar la respuesta radiométrica.


### 1.2.11. Adquisición de la Imagen
<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/b82c756c-cbde-4495-9e77-d48ae07cacfa" />
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/83821f3d-f736-4497-85ee-5aea5464061b" />
</p>

### 1.2.12. Técnicas de Iluminación
#### 1.2.12.1. Explicación
Las cámaras captan la luz reflejada de los objetos. Si controlamos la luz, controlamos la forma en la que la cámara va a ver ese objeto. Al ojo humano le es fácil ver un objeto de la misma forma teniendo distintas fuentes de luz, sin embargo, a una cámara le es mucho más difícil y costoso (muchos filtros de software).

#### 1.2.12.2. Apertura y Velocidad de Obturación
Dependiendo de la cantidad de luz que entre en la cámara y de las fotos que pueda hacer por segundo, se verá mejor o peor la imagen.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/a3f4d282-a113-447e-b26e-0c35f5b51dcb" />
</p>

#### 1.2.12.3. Tipos de Iluminación
- Iluminación Frontal: Es útil en superficies con pocos reflejos (papel, tela…)

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/4c6fe7a4-de85-4cd5-91ce-e413f0b667ed" />
</p>

- Iluminación Lateral: Útil para ciertos detalles de piezas que solo se ven orientando la luz de dicha forma (los pequeños objetos y las hendiduras aparecen en negro).

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/dc203630-de37-4f03-820b-aa60348afcdc" />
</p>

- Iluminación por Campo Oscuro: Útil para resaltar los defectos superficiales (grietas, surcos.)

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/aebdb879-96af-4027-8372-0c15bf6ed23b" />
</p>

- Iluminación por Contraste: Útil para reconocer la silueta del objeto y realizar mediciones muy precisas. Si el material es transparente o translucido, se pueden ver manchas, rayas y grietas.

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/f8f54e78-0a9b-4e70-9e9e-743855c0f9bd" />
</p>

- Iluminación Difusa sobre el Mismo eje (Iluminación Coaxial): Utilizada para iluminar objetos reflectantes. 

<p align="center">
   <img  height="350" alt="image" src="https://github.com/user-attachments/assets/d79935d4-468f-4bf5-87b9-7c8a5404971b" />
</p>

- Iluminación Difusa tipo Domo: Ofrece el máximo nivel de rendimiento en cuanto a iluminación difusa. Útil para objetos reflectantes complejos.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/47b8413b-a5c9-4333-af72-e76e1dd48ec5" />
</p>

- Iluminación Difusa tipo Domo Plano: Es igual que el anterior, pero ocupa menos espacio. Tiene una lámina de material que difracta la luz perpendicularmente.

<p align="center">
   <img  height="300" alt="image" src="https://github.com/user-attachments/assets/fda48f69-1116-4c10-a715-788f25436994" />
</p>

- Iluminación Estructurada: Es utilizado para determinar la tercera dimensión de un objeto. Se utiliza una fuente de luz (generalmente un láser) en un ángulo conocido de forma que, viendo la distorsión con la luz, se puede medir la profundidad. 

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/4cff8513-e7e3-465e-88bb-d892fb59f8d3" />
</p>

#### 1.2.12.4. Tipos de Fuentes
- LED: Debido a la polarización directa de un diodo, circula por él una corriente eléctrica que emite luz. La longitud de onda de esta luz depende del material semiconductor del diodo. Es eficiente energéticamente, barato y con larga vida, sin embargo, no tienen gran intensidad comparado con otros. El espectro es desde el ultravioleta hasta el infrarrojo.

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/b8c1a227-6415-4c3b-88d7-57ef7b099c2f" />
</p>

- Fibra Óptica: Por ahora proporciona la luz más intensa. Más que una fuente es una forma de enfocar y conducir una luz creada por otra fuente. Proporciona luz fría, así que es ideal para sistemas en los que el calor sea un inconveniente. 

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/a738d7b1-c9b5-4f22-b36f-0b897051c928" />
</p>

- Fluorescentes: Utilizan vapor de mercurio a baja presión para iluminar, produciendo que sean eficientes energéticamente. Es muy frágil y las lámparas creadas no pueden ser de todas las formas que queramos. Estas lámparas funcionan a una frecuencia determinada y, si esta es baja, este parpadeo se puede apreciar en las cámaras (en industria se necesita que funcionen a mínimo 25kHz).

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/61c437b5-6aad-41e3-b9bf-0fbfc549ec31" />
</p>

- Láser: Utilizadas para la iluminación estructurada.

<p align="center">
   <img  height="250" alt="image" src="https://github.com/user-attachments/assets/fa19edbf-a4a8-43ab-b76b-1483c3cef320" />
</p>

### 1.2.13. Representación del Color
#### 1.2.13.1. RGB
Está basado en cómo nuestro ojo interpreta el color. Se pinta sobre un fondo negro (todo a 0).
- R: Nivel de Rojo del pixel.
- G: Nivel de Verde del pixel.
- B: Nivel de Azul del pixel.

<p align="center">
   <img height="300" alt="RGB" src="https://github.com/user-attachments/assets/cc9eed6d-d4cd-4b24-bb9d-a13aa89b59cf" />
</p>

- Intensidad: $0.3 ∗ R + 0.59 ∗ G + 0.11 ∗ B$

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/5fba20e2-4cff-45b3-9689-abb0d6effdba" />
</p>


#### 1.2.13.2. CMY
Es útil para impresoras ya que se pinta sobre un fondo blanco (todo a 0).
- C: Nivel de Cian del pixel.
- M: Nivel de Magenta del pixel.
- Y: Nivel de Amarillo del pixel. 

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/c03cc582-dabd-4344-9cee-e32fda22b8e0" />
</p>
```math
\begin{bmatrix}
C \\
Y \\
M
\end{bmatrix}
= 1-
\begin{bmatrix}
R \\
G \\
B
\end{bmatrix}
```
#### 1.2.13.3. HSV
Es lo más útil para procesar la imagen a color en un computador.
- H (Matiz): Clasifica los colores, es decir, la variación de esta característica hace que el pixel pase de un color a otro (pasa por todos los colores).
- S (Saturación): Cuanto menor sea el valor, más se acercará al gris (escala del negro al blanco) dicho pixel y menos se acercará al color dado por el parámetro "H".
- V (Valor): Cuanto mayor sea más claro será y menos oscuro, es decir, determina qué escala de gris es dicho color. 

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/7d13c554-f6a6-4540-a735-e46415752052" />
</p>

#### 1.2.13.4. LAB
- L: Nivel de Gris del pixel.
- A: Moverse por el eje verde-rojo.
- B: Moverse por el eje amarillo-azul. 

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/88e61bc6-82a3-4cdb-903c-9cc86246b516" />
</p>

### 1.2.14. Tipos de Cámaras
#### 1.2.14.1. Explicación
Captura una imagen que se proyecta en el sensor (elemento fotosensible). Mediante una electrónica de lectura, un acondicionamiento de la señal y un conversor analógico digital, obtenemos la imagen digital.

#### 1.2.14.2. De Tubo de Vacío
#### 1.2.14.3. De Estado Sólido
Características a Tener en Cuenta: Control de disparo, Velocidad de Obturación, Sensibilidad espectral (rango de frecuencias), Factor de relleno (porcentaje de elementos que se utilizan tanto como sensor como registro), linealidad (entre la luz recibida y la señal dada), Blooming (cuando un registro de un elemento se llena pasa su valor de la señal a los elementos vecinos, cosa que no queremos), color o blanco y negro, lineal o espacial, salida digital o analógica, resolución...

<p align="center">
  <img height="300" alt="image" src="https://github.com/user-attachments/assets/07d862e6-3ed1-4e41-a2c1-36be734030dc" />
</p>

- Obturador (Shutter): Muchas veces, cuando se toma una foto, la cámara no emplea todo el tiempo para tomar una foto, si no un pequeño instante. Eso es debido a que si hay un objeto en movimiento y la cámara emplea mucho tiempo en obtener la información del entorno, el objeto en movimiento saldrá movido.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/77c4e82a-1321-4620-af24-78a76c0796de" />
</p>

Esta es la gráfica de tiempo de un video a 25 fps.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/e005e08c-363c-477b-b644-325271389881" />
</p>

- Apertura (número F): cuanto menor sea el número (denominador mayor), menor será la apertura.

<p align="center">
   <img width="829" height="100" alt="image" src="https://github.com/user-attachments/assets/24da82ed-9de1-440f-a985-fc34d9ffeb1a" />
</p>

- ISO (ganancia de los sensores): Subir el ISO aumenta la ganancia del sensor haciendo que se vea más los puntos de más luz. También amplifica imperfecciones.

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/b9463d7e-77d7-41f8-a965-1f672c814fb7" />
</p>

##### 1.2.14.3.1. CCD (Charge Coupled Device)
- Funcionamiento: Tiene elementos fotosensibles capaces de acumular carga eléctrica en función de la cantidad de luz que reciben. Estos elementos también actúan como registros, es decir, a parte de actuar como sensor, guardan la información. Las cámaras matriciales tienen una relación o 4:3 o 16:9 (normalmente 16:9).

<p align="center">
   <img height="125" alt="image" src="https://github.com/user-attachments/assets/e7b7e246-87ec-433a-bb59-cd2488b1b7f3" />
   <img height="125" alt="image" src="https://github.com/user-attachments/assets/30fec3c9-3187-4d23-8ba3-60d9b58257d2" />
</p>

- Procesos de lectura:
   - Full Frame: Hacen una foto y empiezan a leer pixel tras pixel de la siguiente forma. Debido al paso de la información de los pixeles de arriba hacia los de abajo, se puede producir un proceso de “smearing” en con los objetos brillantes (con un obturador se puede evitar).

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/74725b36-df91-4980-9015-395b76c01231" />
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/12910d52-12a0-410b-af8f-d498d4c78be5" />
</p>

   - Frame Transfert: Utiliza la mitad de los elementos como registros en vez de como registros y sensores. Con los sensores obtiene la información. Esta información se copia en los elementos que solo actúan como registros y se liberan los que actúan como sensores para poder hacer fotos con mayor velocidad. Mientras los elementos de registro procesan la imagen.

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/5117f504-24c0-4341-bacb-acf2e8bdb769" />
</p>

   - Interligne Transfert: Parecido al anterior, pero en vez de utilizar la mitad de abajo se intercalan columnas de elementos completos y elementos de registros. El sensor obtiene la información y se lo pasa al registro de su derecha. 

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/0821e98d-63ce-4600-abba-7d380f07ae2d" />
</p>

##### 1.2.14.3.2. CMOS (Complementary Metal Oxide Semiconductor)
- Funcionamiento: Utilizando la tecnología CMOS (fotodiodos), detecta la luz. Se pueden integrar ciertas funciones en el propio chip del
sensor (control de luminosidad, contraste, conversor analógico digital).

<p align="center">
  <img height="250" alt="image" src="https://github.com/user-attachments/assets/8110a0cc-2cac-4f42-ae22-1f1f96a7be88" />
</p>

- Errores (Rolling Shutter): Muchos sensores utilizan el Global Shutter, es decir, todos los pixeles del sensor actúan a la vez. Sin embargo, las cámaras baratas hacen un barrido. 

<p align="center">
  <img height="250" alt="image" src="https://github.com/user-attachments/assets/1de1d4f5-1371-4fcb-9dcf-b70895fb3f2a" />
</p>


##### 1.2.14.3.3. Obtención del Color
- Triple Sensor: Utilizando un prisma, descomponemos la luz en los colores rojo, azul y verde y obtener la información con 3 sensores. Tienen una gran resolución y calidad cromática. Son caras.

<p align="center">
  <img height="175" alt="image" src="https://github.com/user-attachments/assets/dafc9fde-1472-41f8-a308-801426f27749" />
</p>

- Sensor con Exposición Triple: Cada sensor tiene 3 filtros que se van intercambiado secuencialmente obteniendo la intensidad lumínica del rojo, azul y el verde. El cuarzo líquido puede actuar como filtro de un color dependiendo del voltaje que se le aplique.

<p align="center">
  <img height="200" alt="image" src="https://github.com/user-attachments/assets/248b7e2c-22c7-422d-b78f-397af952af86" />
</p>

- Mosaico: Cada pixel tiene un filtro por lo que solo es sensible a un color. Los pixeles de alrededor de otro pixel tienen filtros diferentes. Para que cada pixel tenga la información del color exacto, cada pixel obtiene información tanto suya como de los de al lado.

<p align="center">
  <img height="175" alt="image" src="https://github.com/user-attachments/assets/ec52e1a7-fc3e-4f3f-8ee6-815481326c38" />
</p>

Finalmente se interpolan los píxeles no obtenidos

<p align="center">
  <img height="80" alt="image" src="https://github.com/user-attachments/assets/d810a24f-545f-487b-b393-ff34e49914d1" />
</p>
- Foveon x3: Como dependiendo de la longitud de onda cada color tiene distinta profundidad en el silicio, se pueden poner los 3 sensores en columna en un mismo píxel.

<p align="center">
  <img height="200" alt="image" src="https://github.com/user-attachments/assets/781b77a8-c026-4de8-8622-7940f26a6624" />
</p>

- Mosaico super CDD: Es igual que el método mosaico, pero en vez de utilizar sensores rectangulares se utilizan octogonales.

<p align="center">
  <img height="200" alt="image" src="https://github.com/user-attachments/assets/9324cefe-ef36-47fb-8ad2-81f9c97794a6" />
</p>

### 1.2.15. Proceso de Digitalización
#### 1.2.15.1. Muestreo
El sensor da un valor analógico dependiendo de la intensidad de luz recibida en cada momento. Se debe muestrear este valor y formar una curva de puntos en el tiempo a cada valor.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/90288804-42fd-42ae-b2c6-9441f9177811" />
</p>

#### 1.2.15.2. Cuantificación
Establece un valor discreto (entre el 0 y el 1 o entre el 0 y el 255) a cada valor muestreado (a cada punto) y crea la matriz que representa la imagen.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/7a3fcee8-0a18-4458-87ef-31c6518ac9b0" />
</p>

### 1.2.16. Sistemas
#### 1.2.16.1. Transporte
- Fire Wire – IEEE 1394: es un bus digital que puede alcanzar 800 Mbits/seg que proporciona una interface cámara ordenador flexible y de coste razonable. Puede conectar varias cámaras a una sóla placa. Varios ordenadores pueden capturar imagenes desde la misma cámara. El control de la cámara, la alimentación y las señales se transmiten a través de un mismo cable.

- GIGABIT – ETHERNET: la velocidad de transferencia de Gigabit Ethernet es de 1000 Mbits/seg. Conexión punto a punto. Permite largas longitudes de cables. Múltiple distribución de imagen. Número de dispositivos ilimitado.

- Camera Link: es un estándar de conexión entre las tarjetas de adquisición de imagenes y cámaras digitales, que permite la transferencia de datos a alta velocidad.

- USB2 – USB3 – USBC: múltiples entradas disponibles en el mismo ordenador. Velocidad de transferencia de hasta 480 Mbits/seg en USB2 (x3 en USB3).

#### 1.2.16.2. Sistemas de Visión
- Tarjetas de Adquisición de Imagenes: Conectan diversos tipos de cámaras a un ordenador.

- Sensores de Visión: Cámaras las cuales tienen un programa simple asignado el cual realiza una actividad requerida de procesamiento de imagen. Su salida, por ejemplo, puede ser la lectura de un código de barras.

- Cámaras Inteligentes: Igual que el anterior pero más potentes (memoria, procesador, mecanismos de entrada y salida…).

- Sistemas de Visión Integrados: A un controlador se le conectan varias cámaras para procesar lo elegido.

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/d2433199-8bb2-47b3-b242-60fabab5f5ec" />
</p>

# [Bibliografía](https://github.com/user-attachments/files/25093907/Tema.2.pdf)

### Profundización: diseño de la adquisición antes de procesar

En visión industrial y robótica conviene formular la adquisición como un problema de **observabilidad**: ¿qué propiedad del objeto debe producir una diferencia medible en la imagen? Si se quieren detectar arañazos en metal pulido, una iluminación difusa puede ocultarlos mientras una iluminación rasante los destaca; si se quiere medir el contorno exterior, una contraluz puede convertir un problema complejo de textura en una silueta casi binaria. El procesamiento posterior no debería compensar una configuración que hace invisible la señal relevante.

#### Óptica, enfoque y profundidad de campo

La apertura modifica la cantidad de luz y la profundidad de campo. Cerrar el diafragma aumenta el intervalo de distancias razonablemente enfocadas hasta que la difracción empieza a reducir detalle. Una calibración realizada desenfocada o con enfoque variable puede producir detecciones de esquinas menos precisas. Si la cámara incorpora autofocus y cambia durante una secuencia, el modelo intrínseco puede variar ligeramente.

#### Demosaicing y Bayer

Muchos sensores de color no miden R, G y B completos en cada fotosito: emplean un mosaico Bayer y un ISP interpola los canales faltantes. Esta interpolación puede producir artefactos en bordes finos y patrones repetidos. En cámaras que entregan RAW, la futura práctica podrá comparar un frame Bayer y su demosaicing; en cámaras de consumo, simplemente se documentará que la imagen BGR ya ha pasado por procesamiento interno.

#### Compresión y transmisión

JPEG/H.264/H.265 reducen ancho de banda a costa de introducir pérdida. Los bloques, ringing o cuantificación temporal pueden alterar features y bordes. Si se comparan algoritmos, se debe evitar que una variante reciba PNG sin pérdida y otra un stream muy comprimido. En ROS 2/Gazebo, si se usa transporte comprimido, se registrará porque forma parte del experimento aunque ROS 2 no se enseñe en esta wiki.

#### Sincronización multisentor

En estéreo, una diferencia temporal entre cámaras hace que un objeto móvil aparezca en posiciones incompatibles con la geometría epipolar ideal. En visual-inertial, timestamps erróneos producen un sesgo sistemático entre movimiento visual e IMU. Esta hoja no explica sincronización de ROS 2, pero los ejemplos marcarán si las observaciones son simultáneas, software-synchronized o simplemente aproximadas.

#### Sensibilidad espectral

Una cámara puede responder a infrarrojo cercano o usar filtros IR-cut. La iluminación que parece idéntica al ojo puede ser muy diferente para el sensor. Esto importa en sensores activos, night vision y marcadores iluminados. No se asumirá que “brillo percibido” equivale a intensidad registrada.

**Criterio de diseño:** si el algoritmo necesita muchas operaciones para recuperar contraste que podría obtenerse modificando iluminación/exposición, primero se revisará la adquisición. Esto reduce complejidad, dependencia de umbrales y tiempo de cómputo.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **adquisición, iluminación, color y digitalización**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. capturar una escena fija variando de forma controlada exposición y ganancia y registrar los valores utilizados;
2. mostrar saturación, subexposición, blur de movimiento y ruido de ganancia;
3. comparar RGB/BGR, HSV y Lab sobre la misma imagen y realizar una segmentación cromática simple sin presentarla aún como solución general;
4. simular cuantificación a distinto número de bits y submuestreo espacial para visualizar pérdida de información y aliasing;
5. comparar una secuencia global-shutter ideal con una deformación rolling-shutter simulada o, si se dispone de sensor, con datos reales.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.
- **Escenario opcional de Gazebo/ROS 2:** se podrá usar únicamente como generador/transporte de datos. La wiki explicará la percepción, no ROS 2.

**Recursos visuales que deberá generar:**
- mosaico de exposición/ganancia;
- imagen de aliasing y cuantificación;
- representación de canales RGB, HSV y Lab;
- vídeo con un objeto en movimiento para mostrar blur y/o rolling shutter.

**Criterios de validación:**
- los parámetros de captura deben quedar escritos sobre la salida para que el experimento sea reproducible;
- no ajustar automáticamente la cámara durante una comparación que pretenda estudiar exposición.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="2-geometria-camara"></a>

# 2. Formación de imagen, óptica y calibración

La cámara relaciona un punto 3D con una medida 2D. Esta relación combina una transformación rígida entre frames, una proyección perspectiva, parámetros internos del sensor y una desviación del modelo ideal causada por la óptica. Entender qué matriz pertenece a cada parte es imprescindible para calibración, PnP, estéreo, triangulación y SLAM.

La teoría general de frames, composición, inversión y matrices homogéneas se encuentra en [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n). Aquí se adopta esa notación para aplicar la geometría a visión.

### Bibliografía y enlaces de interés

- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — referencia de geometría proyectiva y multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — modelos de cámara y calibración.
- [OpenCV Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) — API oficial de `calib3d`.
- [A Flexible New Technique for Camera Calibration — Zhang](https://www.microsoft.com/en-us/research/publication/a-flexible-new-technique-for-camera-calibration/) — calibración planar.
- [Apuntes históricos: Tema 3](https://github.com/user-attachments/files/25093930/Tema.3.pdf) — geometría/calibración de la versión anterior.

<a id="2-1-formacion"></a>

## 2.1. Formación geométrica de la imagen y modelo de cámara


### 2.1.1. Cadena mundo → cámara → plano normalizado → píxel

Sea $\mathbf X_w$ un punto expresado en el frame del mundo. La transformación extrínseca produce el punto en el frame de cámara $\mathbf X_c$. El modelo pinhole proyecta dividiendo por la profundidad $Z_c$. Finalmente la matriz intrínseca $K$ transforma coordenadas normalizadas en coordenadas de píxel. En forma compacta:

```math
s\,\mathbf p = K [R\mid t] \, \mathbf X_w^h.
```

La escala homogénea $s$ no es un parámetro libre de la cámara; aparece porque el punto imagen se representa proyectivamente. La división por profundidad es la fuente de la no linealidad y de la pérdida de una dimensión.

### 2.1.2. Intrínsecos y unidades

$K$ contiene focales expresadas en píxeles, punto principal y, en el modelo general, skew. Una focal en milímetros no puede colocarse directamente en $K$ sin considerar tamaño del sensor/píxel. Si una imagen se redimensiona, recorta o cambia de binning, los intrínsecos utilizados deben adaptarse al nuevo sistema de coordenadas.

### 2.1.3. Extrínsecos y convención de pose

El par $(R,t)$ de la ecuación de proyección suele transformar **mundo a cámara**. La “pose de la cámara en el mundo” es la transformación inversa. Confundir ambas produce rotaciones aparentemente correctas con traslaciones y signos erróneos. Cada ejemplo de esta wiki deberá declarar explícitamente origen, destino y sentido de cada transformación.

### 2.1.4. Distorsión y modelos de lente

La proyección pinhole es ideal. Lentes reales presentan desviaciones que OpenCV modela con coeficientes radiales y tangenciales; cámaras gran angular/fisheye requieren modelos distintos. Distorsionar/undistorsionar modifica coordenadas sobre el plano imagen, pero no es una homografía global en general. La corrección puede implementarse con mapas precomputados cuando se procesa vídeo.

### 2.1.5. Homografías: cuándo representan una relación entre imágenes

Una homografía es una transformación proyectiva entre planos. Puede relacionar la imagen de un plano físico vista desde dos cámaras; también puede relacionar dos vistas bajo rotación pura alrededor del centro óptico. Para una escena 3D general con traslación de cámara no existe una única homografía capaz de alinear todos los puntos: aparece paralaje y se necesita geometría epipolar/profundidad.


### 2.1.11. Elementos que Intervienen en la Formación de Imagenes
#### 2.1.11.1. Componentes
- Lente: Se encarga de concentrar todos los haces de luz que proceden del mismo punto.

- Plano Sensor: Plano en el cual se proyecta la imagen para su obtención analógica o digital (CMOS o CDD).

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/57dfb80e-a95e-4e0c-9fd9-8ab2b4251232" />
</p>

#### 2.1.11.2. Funcionamiento Global
- Queremos obtener un punto del espacio para que sea procesado.

- Ese punto está iluminado con una fuente de luz.

- Todos los haces de luz de la fuente chocan con dicho punto y rebotan en todas direcciones.

- La lente intenta obtener la mayoría de esos haces (que están dispersos) y enfocarlos todos en el mismo punto del plano sensor (plano imagen). Si no estuviese la lente, llegarían a distintas partes del sensor haces pertenecientes al mismo punto. También llegarían haces de
distintos puntos (objetos) al mismo punto del sensor produciendo un desenfoque.

- Al sensor le llegan dichos haces de luz, todos con la misma información (características visuales del punto).

### 2.1.12. Modelo de Lentes
#### 2.1.12.1. Tipos
- Pinhole (Agujero de Alfiler): Entre el sensor y el objeto pones otro plano completamente opaco por el cual solo puedan entrar haces de luz por su punto central. Esto hará que al sensor solo le llegue un haz de luz por cada punto del objeto (evitando desenfoques). La distancia focal determina el tamaño de la imagen proyectada.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/e7a1cfb1-32eb-4a07-8ecc-f63c9de2ced5" />
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/5e6cfce6-df8f-419f-9b3b-7182ea047a94" />
</p>

   - Ventajas: Modelo simple que enfoca toda la escena.
   - Desventajas: Incide poca luz en el sensor y el diámetro depende de la longitud de onda de la señal.
```math
D_{min} = 2 * \sqrt{f * \lambda}
```
- Lente Delgada: El grosor de la lente es despreciable respecto a su diámetro. Todos los haces se desvían sobre el plano focal. 

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/6edb4d08-5ace-42b0-b579-30539c6fc7a7" />
</p>

#### 2.1.12.2. Características de la Lente Delgada
- Comportamiento de los Haces: Los haces que vienen de un punto e inciden perpendicularmente a la lente, pasan por el foco de la lente. Los haces que atraviesan el centro de la lente siguen su trayectoria.

- Distancia de Enfoque: Para que un objeto se encuentre enfocado, todos los haces que vengan de un mismo punto deben coincidir en el mismo punto del plano imagen. La distancia de enfoque es aquella " $S'$ " en la que todos los haces de un punto coinciden en el plano imagen. Esta distancia depende de la distancia real de la lente al objeto. En el ejemplo siguiente, " $S'$ " es la distancia de enfoque de " $d_1$ ".

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/8e9dbb34-a307-4509-8456-a533f9c514ae" />
</p>

Es muy complicado que todos los haces incidan en el mismo punto. Sin embargo, no es necesario, ya que al tener un sensor discreto (píxeles), mientras el círculo de confusión esté dentro del mismo píxel, no existirá desenfoque. Debido a esto existe la profundidad de campo.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/d8764b2f-d588-41b7-b8cf-b86bfd77361a" />
</p>

- Distancia Focal (zoom): Distancia del punto central de la lente al punto focal. Cuanto más grande sea la distancia focal, más grande se verá el objeto.

<p align="center">
  <img height="200" alt="image" src="https://github.com/user-attachments/assets/f89fa8d0-dbcf-4dc8-b867-d15e8dd736cb" />
  <img height="200" alt="image" src="https://github.com/user-attachments/assets/370a6b54-6c57-43a2-9262-fd96f4954fab" />
</p>

- Profundidad de Campo: una cámara no solo enfoca bien un plano del espacio, también suele enfocar bien cierto espacio anterior y posterior al objeto. La profundidad de campo es el área de delante y de detrás del objeto en el cual se observan las cosas enfocadas. Depende de la distancia de enfoque, la apertura de la lente y del sensor de la cámara.

- Apertura: Determina la cantidad de luz que entra en la cámara (iris). 

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/370e9d98-086c-4c53-a2f6-7939f2095758" />
</p>

Cuanto mayor sea la apertura, más luz entra (mejora la imagen), pero el círculo de confusión aumenta, purdendo producir desenfoque.

<p align="center"> 
   <img height="315" alt="image" src="https://github.com/user-attachments/assets/dd6cf915-3aa7-45e1-a603-9525f27aad3b" />
</p>

### 2.1.13. Distorsiones
#### 2.1.13.1. Explicación
Variación o alteración que sufre un objeto en el plano imagen cuando sus haces pasan por la lente (un punto de la imagen no se proyecta donde debería).

#### 2.1.13.2. Tipos
- Desplazamiento del Punto Central:

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/4f701c71-136e-4516-b4ff-7c87c869e184" />
</p>

- Distorsión Tangencial (parámetros " $q_i$ "):

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/d8f7f2d6-9e94-46d0-8aa8-1a00824e4a84" />
</p>

- Distorsión Radial (parámetros " $k_i$ "):

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/66f4f594-26d1-4a4f-b1f6-294639634dde" />
</p>

### 2.1.21. Qué significa formar una imagen

La **formación de imagenes** es el proceso mediante el cual los objetos de una escena 3D se proyectan sobre un plano 2D.

Es decir:
```math
\text{escena 3D} \longrightarrow \text{imagen 2D}
```
Un punto de la escena se puede representar como:
```math
M =
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix}
```
y su imagen como:
```math
m =
\begin{bmatrix}
x \\
y
\end{bmatrix}
```
o, si hablamos de píxeles de la imagen digital:
```math
m' =
\begin{bmatrix}
u \\
v
\end{bmatrix}
```
El proceso de formación de imagenes tiene dos grandes partes:

1. **Problema geométrico**: determinar dónde se proyecta cada punto 3D en la imagen.
2. **Problema radiométrico**: determinar qué color o intensidad tiene cada punto proyectado.

En esta página nos centramos en el **problema geométrico**.

Es decir, estudiaremos cómo se obtiene la posición de la imagen:
```math
(X,Y,Z) \longrightarrow (u,v)
```
pero no estudiaremos cómo se calcula el color del píxel.

---

<img width="563" height="331" alt="image" src="https://github.com/user-attachments/assets/069b1d1b-8ceb-44b5-abee-4d7634dada47" />

---

### 2.1.22. El proceso geométrico completo

El proceso geométrico completo que se quiere modelar puede dividirse en tres transformaciones principales:
```math
\text{mundo 3D}
\longrightarrow
\text{cámara 3D}
\longrightarrow
\text{plano sensor 2D}
\longrightarrow
\text{imagen digital 2D}
```
Es decir:
```math
M_W
\longrightarrow
M_C
\longrightarrow
m
\longrightarrow
m'
```
donde:

- $M_W$ es el punto expresado en el sistema de coordenadas del mundo.
- $M_C$ es el mismo punto expresado en el sistema de coordenadas de la cámara.
- $m$ es el punto proyectado en el plano sensor.
- $m'$ es el punto expresado en coordenadas de imagen, normalmente en píxeles.

El proceso completo se puede dividir en tres transformaciones geométricas:

1. **3D → 3D**: paso del sistema del mundo al sistema de la cámara.
2. **3D → 2D**: proyección perspectiva del punto 3D sobre el plano sensor.
3. **2D → 2D**: conversión desde coordenadas del sensor a coordenadas de la matriz imagen.

---

<img width="1235" height="419" alt="image" src="https://github.com/user-attachments/assets/205f767d-af5d-4930-856b-94f3ff71efa1" />

---

# 2.1 Transformación 3D → 3D

La primera transformación consiste en expresar un punto 3D del mundo en el sistema de coordenadas de la cámara.

Si el punto está expresado en el sistema del mundo:
```math
M_W =
\begin{bmatrix}
X_W \\
Y_W \\
Z_W
\end{bmatrix}
```
queremos obtener sus coordenadas en el sistema de la cámara:
```math
M_C =
\begin{bmatrix}
X_C \\
Y_C \\
Z_C
\end{bmatrix}
```
Esta transformación se realiza mediante una rotación y una traslación:
```math
M_C = R M_W + t
```
donde:

- $R$ es la matriz de rotación.
- $t$ es el vector de traslación.
- $M_W$ es el punto en el sistema mundo.
- $M_C$ es el punto en el sistema cámara.

Esta transformación es una [transformación euclídea o rígida](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n#61-transformaci%C3%B3n-eucl%C3%ADdea-o-r%C3%ADgida), porque conserva distancias y ángulos. Solo cambia el sistema de referencia desde el que se expresa el punto.

En visión por computador, esta transformación representa la **pose de la cámara** respecto al mundo.

---

# 2.2 Transformación 3D → 2D

Una vez que el punto está expresado en el sistema de la cámara, se proyecta sobre el plano imagen.

Esta es la parte central del **modelo pinhole**.

Si:
```math
M_C =
\begin{bmatrix}
X_C \\
Y_C \\
Z_C
\end{bmatrix}
```
entonces su proyección ideal en el plano sensor es:
```math
m =
\begin{bmatrix}
x \\
y
\end{bmatrix} =
\begin{bmatrix}
f\dfrac{X_C}{Z_C} \\
f\dfrac{Y_C}{Z_C}
\end{bmatrix}
```
donde $f$ es la distancia focal.

Esta transformación es la que introduce la perspectiva.

La división por $Z_C$ hace que los objetos más lejanos aparezcan más pequeños en la imagen.

---

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/ce0ace38-1e29-41e6-bbd0-5f60c7a23796" />
</p>

---

# 2.3 Transformación 2D → 2D

El punto $m=(x,y)$ está en el plano sensor, normalmente en unidades métricas, por ejemplo metros o milímetros.

Pero en un ordenador la imagen no se representa en metros, sino como una matriz de píxeles.

Por tanto, hay que convertir:
```math
m =
\begin{bmatrix}
x \\
y
\end{bmatrix}
```
en:
```math
m' =
\begin{bmatrix}
u \\
v
\end{bmatrix}
```
donde:

- $u$ suele representar la coordenada horizontal, es decir, la columna.
- $v$ suele representar la coordenada vertical, es decir, la fila.

Esta transformación se modela mediante una transformación 2D, normalmente afín, que incorpora:

- cambio de escala de metros a píxeles,
- desplazamiento del origen,
- posible falta de perpendicularidad exacta entre ejes,
- posición del centro principal.

---

### 2.1.23. Sistemas de referencia en la formación de imagenes

Para entender el modelo de cámara es fundamental distinguir claramente los sistemas de coordenadas.

En el proceso de formación de imagen aparecen cuatro sistemas importantes:

1. Sistema del mundo.
2. Sistema de la cámara.
3. Plano sensor.
4. Sistema imagen o matriz imagen.

---

# 3.1 Sistema del mundo

El **sistema del mundo** es un sistema de referencia externo a la cámara.

Se utiliza para describir la posición real de los objetos de la escena.

Un punto en el sistema del mundo se escribe como:
```math
M_W =
\begin{bmatrix}
X_W \\
Y_W \\
Z_W
\end{bmatrix}
```
Este sistema puede definirse de muchas maneras.

Por ejemplo:

- el origen puede estar en una esquina de una habitación,
- en el centro de un robot,
- en una marca de calibración,
- en una esquina de un patrón de ajedrez,
- en cualquier punto elegido como referencia.

El sistema del mundo no depende de la cámara. La cámara puede moverse respecto a él.

---

# 3.2 Sistema de la cámara

El **sistema de la cámara** tiene su origen en el centro óptico de la cámara, normalmente denotado como $C$.

En el modelo pinhole, $C$ es el punto por el que pasan todos los rayos de proyección.

Un punto expresado en el sistema de la cámara se escribe como:
```math
M_C =
\begin{bmatrix}
X_C \\
Y_C \\
Z_C
\end{bmatrix}
```
El eje $Z_C$ suele coincidir con el eje óptico o eje principal de la cámara.

La profundidad del punto respecto a la cámara viene dada por:
```math
Z_C
```
Esta coordenada será clave, porque en la proyección perspectiva se divide entre $Z_C$.

---

# 3.3 Plano sensor

El **plano sensor** es el plano donde se forma la imagen geométrica ideal.

En una cámara física, la luz pasa por la lente y llega al sensor.

En el modelo pinhole ideal, todos los rayos pasan por un único punto, el centro óptico $C$, y cortan el plano imagen.

Un punto del plano sensor se expresa como:
```math
m =
\begin{bmatrix}
x \\
y
\end{bmatrix}
```
Estas coordenadas suelen interpretarse en unidades físicas, por ejemplo metros.

---

# 3.4 Matriz imagen

La **matriz imagen** es la representación digital de la imagen en el ordenador.

En vez de coordenadas métricas $(x,y)$, usamos coordenadas de píxel:
```math
m' =
\begin{bmatrix}
u \\
v
\end{bmatrix}
```
donde normalmente:

- $u$ indica la columna.
- $v$ indica la fila.

Esta diferencia es importante porque en matemáticas solemos representar los ejes como $x$ horizontal e $y$ vertical hacia arriba, mientras que en imagenes digitales el eje vertical suele crecer hacia abajo.

Por eso es necesario un último paso de conversión entre el plano sensor y la matriz imagen.

---

### 2.1.24. Transformación del mundo a la cámara

# 4.1 Parámetros extrínsecos

La cámara no siempre está situada en el origen del mundo ni orientada igual que el sistema del mundo.

Por eso, antes de proyectar un punto, hay que expresarlo en coordenadas de cámara.

La transformación es:
```math
M_C = R_W^C M_W + t_W^C
```
donde:

- $M_W$ es el punto en coordenadas del mundo.
- $M_C$ es el mismo punto en coordenadas de cámara.
- $R_W^C$ es la rotación que expresa los ejes del mundo en el sistema de cámara.
- $t_W^C$ es la posición del origen del mundo expresada en el sistema de cámara.

Estos parámetros se llaman **parámetros extrínsecos**.

Se llaman así porque describen la posición y orientación de la cámara respecto al mundo, no propiedades internas de la cámara.

---

# 4.2 Interpretación de R y t

La matriz $R_W^C$ es una matriz de rotación.

Una matriz de rotación 3D tiene la forma:
```math
R =
\begin{bmatrix}
r_{11} & r_{12} & r_{13} \\
r_{21} & r_{22} & r_{23} \\
r_{31} & r_{32} & r_{33}
\end{bmatrix}
```
En el contexto de cámara, esta matriz puede interpretarse como el cambio de orientación entre el sistema mundo y el sistema cámara.

El vector de traslación:
```math
t =
\begin{bmatrix}
t_x \\
t_y \\
t_z
\end{bmatrix}
```
representa el desplazamiento entre los orígenes de ambos sistemas.

La expresión:
```math
M_C = R M_W + t
```
significa que primero se reorienta el punto mediante $R$ y después se traslada mediante $t$.

Desde el punto de vista de visión por computador, esta operación es una transformación de coordenadas: no se está moviendo físicamente el punto de la escena, sino cambiando el sistema desde el que se expresan sus coordenadas.


---

<img width="759" height="453" alt="image" src="https://github.com/user-attachments/assets/1f7420df-f3ee-4fd0-a6d8-6bb3f6bf03d4" />

---

# 4.3 Forma homogénea

Para que el sistema sea lineal, se utilizan [transformaciones homogéneas 3D](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n#56-matrices-homog%C3%A9neas-en-3d).


En coordenadas homogéneas, la transformación:
```math
M_C = R M_W + t
```
se escribe como una única multiplicación matricial:
```math
\tilde{M}_C =
D
\tilde{M}_W
```
donde:
```math
\tilde{M}_W =
\begin{bmatrix}
X_W \\
Y_W \\
Z_W \\
1
\end{bmatrix}
``````math
\tilde{M}_C =
\begin{bmatrix}
X_C \\
Y_C \\
Z_C \\
1
\end{bmatrix}
```
y:
```math
D =
\begin{bmatrix}
R & t \\
0_3^T & 1
\end{bmatrix}
```
Escrita completa:
```math
D =
\begin{bmatrix}
r_{11} & r_{12} & r_{13} & t_x \\
r_{21} & r_{22} & r_{23} & t_y \\
r_{31} & r_{32} & r_{33} & t_z \\
0 & 0 & 0 & 1
\end{bmatrix}
```
Esta matriz $D$ será uno de los bloques principales del modelo completo de cámara. Se usa para pasar de mundo a cámara antes de aplicar el modelo pinhole.

---

### 2.1.25. Modelo pinhole

# 5.1 Idea física del modelo pinhole

El modelo **pinhole** representa una cámara ideal con una abertura infinitamente pequeña.

La idea es:

> De todos los rayos de luz que salen de un punto 3D de la escena, solo uno pasa por el centro óptico y llega al plano imagen.

El punto por el que pasa ese rayo se llama:
```math
C
```
y se interpreta como el centro óptico de la cámara.

Si un punto 3D de la escena es:
```math
M =
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix}
```
entonces el rayo que va desde $M$ hasta el centro óptico $C$ corta al plano imagen en un punto:
```math
m =
\begin{bmatrix}
x \\
y
\end{bmatrix}
```
Ese punto $m$ es la proyección de $M$.

---

<img width="775" height="520" alt="image" src="https://github.com/user-attachments/assets/23a08aaf-d2bd-4923-93a0-3004f014b2ef" />

---

# 5.2 Plano imagen real y plano imagen virtual

En una cámara pinhole física, el plano sensor se encuentra detrás del centro óptico.

Esto provoca que la imagen aparezca invertida horizontal y verticalmente.

Si el punto 3D es:
```math
M =
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix}
```
su proyección en el plano físico detrás del centro óptico tendría coordenadas proporcionales a:
```math
-x
```
y:
```math
-y
```
Para simplificar el modelo matemático se suele introducir un **plano imagen virtual** delante del centro óptico.

Este plano virtual se coloca a distancia $f$ del centro óptico, en la dirección positiva del eje óptico.

La ventaja es que las coordenadas proyectadas tienen el mismo signo que las coordenadas $X$ e $Y$ del punto 3D.

Por eso se trabaja con:
```math
x = f \frac{X}{Z}
``````math
y = f \frac{Y}{Z}
```
sin arrastrar signos negativos.

---

<img width="952" height="483" alt="image" src="https://github.com/user-attachments/assets/773873e7-49fa-4a38-a3eb-c519aa341405" />

---

# 5.3 Proyección 3D → 2D

Supongamos que el punto 3D ya está expresado en el sistema de la cámara:
```math
M_C =
\begin{bmatrix}
X_C \\
Y_C \\
Z_C
\end{bmatrix}
```
Para simplificar la notación, en esta sección escribiremos:
```math
M =
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix}
```
La cámara proyecta este punto sobre el plano imagen situado a distancia $f$.

Por semejanza de triángulos:
```math
\frac{x}{f} = \frac{X}{Z}
```
por tanto:
```math
x = f\frac{X}{Z}
```
De forma análoga:
```math
\frac{y}{f} = \frac{Y}{Z}
```
por tanto:
```math
y = f\frac{Y}{Z}
```
Así, la proyección pinhole es:
```math
m =
\begin{bmatrix}
x \\
y
\end{bmatrix} =
\begin{bmatrix}
f\dfrac{X}{Z} \\
f\dfrac{Y}{Z}
\end{bmatrix}
```
Esta es una transformación:
```math
\mathbb{R}^3 \longrightarrow \mathbb{R}^2
```
---

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/ce0ace38-1e29-41e6-bbd0-5f60c7a23796" />
</p>

---

#### Ejemplo numérico

Supongamos:
```math
f = 0.003 \text{ m}
```
y:
```math
M =
\begin{bmatrix}
0.12 \\
0.24 \\
3
\end{bmatrix}
\text{ m}
```
Entonces:
```math
x = 0.003 \cdot \frac{0.12}{3}
``````math
x = 0.003 \cdot 0.04
``````math
x = 0.00012 \text{ m}
```
y:
```math
y = 0.003 \cdot \frac{0.24}{3}
``````math
y = 0.003 \cdot 0.08
``````math
y = 0.00024 \text{ m}
```
Por tanto:
```math
m =
\begin{bmatrix}
0.00012 \\
0.00024
\end{bmatrix}
\text{ m}
```
El punto aparece en el plano sensor a $0.12$ mm y $0.24$ mm del centro.

---

# 5.4 Interpretación geométrica de la profundidad

La profundidad $Z$ aparece en el denominador:
```math
x = f\frac{X}{Z}
``````math
y = f\frac{Y}{Z}
```
Esto tiene una interpretación muy importante:

- Si $Z$ aumenta, el punto está más lejos.
- Si $Z$ aumenta, las coordenadas proyectadas $x$ e $y$ disminuyen.
- Por tanto, el objeto aparece más pequeño.

Por ejemplo, si mantenemos $X$ e $Y$ constantes pero duplicamos $Z$:
```math
Z \rightarrow 2Z
```
entonces:
```math
x' = f\frac{X}{2Z} = \frac{1}{2}x
``````math
y' = f\frac{Y}{2Z} = \frac{1}{2}y
```
El punto proyectado se acerca al centro de la imagen.

Este efecto es la base de la perspectiva.

---

# 5.5 Proyección 2D → 3D: el rayo de proyección

El modelo pinhole también puede verse al revés.

Dado un punto de la imagen:
```math
m =
\begin{bmatrix}
x \\
y
\end{bmatrix}
```
no podemos recuperar un único punto 3D, porque se ha perdido la profundidad.

Lo que sí podemos recuperar es un **rayo 3D**.

El punto del plano imagen correspondiente a $m$ se puede escribir como:
```math
P =
\begin{bmatrix}
x \\
y \\
f
\end{bmatrix}
```
El rayo que pasa por el centro óptico y por ese punto es:
```math
M(k) =
k
\begin{bmatrix}
x \\
y \\
f
\end{bmatrix}
```
donde $k$ es un escalar.

Como el centro óptico está en:
```math
C =
\begin{bmatrix}
0 \\
0 \\
0
\end{bmatrix}
```
el rayo es simplemente:
```math
M(k) =
\begin{bmatrix}
k x \\
k y \\
k f
\end{bmatrix}
```
Si queremos parametrizar el rayo usando la profundidad $Z$, observamos que:
```math
Z = kf
```
por tanto:
```math
k = \frac{Z}{f}
```
Sustituyendo:
```math
M(Z) =
\begin{bmatrix}
Z\dfrac{x}{f} \\
Z\dfrac{y}{f} \\
Z
\end{bmatrix}
```
o:
```math
M(Z) =
Z
\begin{bmatrix}
x/f \\
y/f \\
1
\end{bmatrix}
```
Esto significa que todos los puntos 3D que están sobre ese rayo proyectan en el mismo punto de imagen $m$.

---

#### Ejemplo numérico

Sea:
```math
f = 3 \times 10^{-3} \text{ m}
```
y un punto del plano imagen:
```math
m =
\begin{bmatrix}
-4 \times 10^{-4} \\
-8 \times 10^{-4}
\end{bmatrix}
\text{ m}
```
El punto del plano imagen en 3D es:
```math
P =
\begin{bmatrix}
-4 \times 10^{-4} \\
-8 \times 10^{-4} \\
3 \times 10^{-3}
\end{bmatrix}
```
El rayo asociado es:
```math
M(k) =
k
\begin{bmatrix}
-4 \times 10^{-4} \\
-8 \times 10^{-4} \\
3 \times 10^{-3}
\end{bmatrix}
```
Usando $Z$ como parámetro:
```math
M(Z) =
Z
\begin{bmatrix}
\dfrac{-4 \times 10^{-4}}{3 \times 10^{-3}} \\
\dfrac{-8 \times 10^{-4}}{3 \times 10^{-3}} \\
1
\end{bmatrix}
```
Esto representa todos los puntos 3D posibles que se proyectan en ese punto de imagen.

---

<img width="1155" height="306" alt="image" src="https://github.com/user-attachments/assets/49bd0512-648a-480d-8e5d-1f2ca4d4af8b" />

<img width="694" height="361" alt="image" src="https://github.com/user-attachments/assets/d51c1652-090b-4926-b9b1-046d205b9053" />

---

# 5.6 Plano normalizado

El plano imagen normalizado es el plano que se obtiene al tomar:
```math
f = 1
```
En ese caso, la proyección se simplifica a:
```math
x_n = \frac{X}{Z}
``````math
y_n = \frac{Y}{Z}
```
El punto normalizado es:
```math
m_1 =
\begin{bmatrix}
X/Z \\
Y/Z
\end{bmatrix}
```
Después, la distancia focal escala ese punto:
```math
m =
\begin{bmatrix}
fX/Z \\
fY/Z
\end{bmatrix} =
f
\begin{bmatrix}
X/Z \\
Y/Z
\end{bmatrix}
```
Por eso el modelo pinhole se puede descomponer en dos pasos:

1. Proyección perspectiva normalizada:
```math
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix}
\longrightarrow
\begin{bmatrix}
X/Z \\
Y/Z
\end{bmatrix}
```
2. Escalado por la distancia focal:
```math
\begin{bmatrix}
X/Z \\
Y/Z
\end{bmatrix}
\longrightarrow
\begin{bmatrix}
fX/Z \\
fY/Z
\end{bmatrix}
```
Esta descomposición será útil cuando se introduzca la matriz intrínseca de la cámara.

---

# 5.7 Forma matricial homogénea del modelo pinhole

La proyección pinhole:
```math
x = f\frac{X}{Z}
``````math
y = f\frac{Y}{Z}
```
no es lineal en coordenadas cartesianas, porque aparece una división entre $Z$.

Sin embargo, usando [coordenadas homogéneas](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n#5-coordenadas-homog%C3%A9neas-y-matrices-homog%C3%A9neas), se puede escribir mediante una matriz.

Partimos del punto 3D homogéneo:
```math
\tilde{M} =
\begin{bmatrix}
X \\
Y \\
Z \\
1
\end{bmatrix}
```
y queremos obtener el punto imagen homogéneo:
```math
\tilde{m} =
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix}
```
El modelo pinhole se puede escribir como:
```math
Z
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix} =
\begin{bmatrix}
f & 0 & 0 & 0 \\
0 & f & 0 & 0 \\
0 & 0 & 1 & 0
\end{bmatrix}
\begin{bmatrix}
X \\
Y \\
Z \\
1
\end{bmatrix}
```
La matriz:
```math
\begin{bmatrix}
f & 0 & 0 & 0 \\
0 & f & 0 & 0 \\
0 & 0 & 1 & 0
\end{bmatrix}
```
es una matriz de proyección $3 \times 4$.

Si multiplicamos:
```math
\begin{bmatrix}
fX \\
fY \\
Z
\end{bmatrix}
```
y recordamos que en homogéneas hay que dividir entre la última coordenada, obtenemos:
```math
x = \frac{fX}{Z}
``````math
y = \frac{fY}{Z}
```
Por tanto:
```math
\tilde{m}
\sim
\begin{bmatrix}
f & 0 & 0 & 0 \\
0 & f & 0 & 0 \\
0 & 0 & 1 & 0
\end{bmatrix}
\tilde{M}
```
---

<img width="1090" height="657" alt="image" src="https://github.com/user-attachments/assets/715f5828-d50d-4ae5-961d-8eda6459fd37" />

---

### 2.1.26. Homografía 2D en visión por computador

Aquí se estudia la [homografía](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n#64-homograf%C3%ADa) en visión por computador.

Una homografía 2D es una transformación proyectiva entre planos:
```math
\tilde{x}' \sim H \tilde{x}
```
donde:
```math
H \in \mathbb{R}^{3 \times 3}
```
En visión por computador, una homografía aparece cuando existe una relación proyectiva entre dos imagenes, o entre un plano del mundo y una imagen.

---

# 6.1 Homografía como transformación entre planos

Una homografía transforma puntos de un plano en puntos de otro plano.

En coordenadas homogéneas:
```math
\lambda
\begin{bmatrix}
x' \\
y' \\
1
\end{bmatrix} =
H
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix}
```
La matriz $H$ está definida salvo escala.

Es decir:
```math
H
```
y:
```math
\alpha H
```
representan la misma transformación proyectiva si:
```math
\alpha \neq 0
```
En visión por computador, esto es útil porque una imagen es un plano, y muchas superficies del mundo también pueden aproximarse como planos.

Por ejemplo:

- una pared,
- una hoja de papel,
- una pizarra,
- una carretera plana,
- el suelo,
- una pista deportiva,
- un tablero de calibración.

Si todos los puntos observados pertenecen a un mismo plano, la relación entre ese plano y su imagen se puede describir mediante una homografía.

---

<img width="692" height="585" alt="image" src="https://github.com/user-attachments/assets/b24bead3-5875-404f-ba32-db967fe45290" />

---

# 6.2 Cuándo aparece una homografía entre imagenes

Aparece una homografía entre imagenes en varios casos importantes:

1. Cámara fija con diferentes planos imagen.
2. Cámara rotando observando una escena no plana.
3. Cámara moviéndose observando un plano.
4. Cámara moviéndose observando una escena no plana, donde no existe una única homografía global, pero sí pueden existir homografías locales por cada plano de la escena.

---

<img width="1153" height="532" alt="image" src="https://github.com/user-attachments/assets/a0ffe260-94ab-4fe2-97f9-b377a66aa3ce" />

---

# 6.3 Cámara fija y cambio de plano imagen

Si la cámara no cambia su centro óptico, pero cambia el plano imagen, la relación entre las imagenes puede modelarse como una homografía.

Un ejemplo sencillo es el **zoom**.

Si una imagen se escala uniformemente, se puede escribir:
```math
H =
\begin{bmatrix}
s & 0 & 0 \\
0 & s & 0 \\
0 & 0 & 1
\end{bmatrix}
```
donde $s$ es el factor de zoom.

Aplicando:
```math
\tilde{x}' = H\tilde{x}
```
obtenemos:
```math
x' = sx
``````math
y' = sy
```
Esto es una homografía muy simple.

Aunque aquí no hay una deformación proyectiva compleja, sigue siendo un caso particular de homografía.

---

# 6.4 Cámara rotando sobre su centro óptico

Otro caso importante ocurre cuando la cámara rota, pero su centro óptico permanece fijo.

Esto sucede, por ejemplo, al hacer una panorámica girando la cámara desde un mismo punto.

En este caso, aunque la escena no sea plana, los rayos de proyección siguen pasando por el mismo centro óptico.

La cámara cambia su orientación, por lo que los rayos cortan el nuevo plano imagen en posiciones distintas, pero la relación entre las dos imagenes puede describirse mediante una homografía.

Este es el principio usado en muchas aplicaciones de **image stitching** o creación de panoramas.

La condición importante es:

> La cámara puede rotar, pero el centro óptico no debe trasladarse de forma significativa.

Si la cámara se traslada mucho y la escena no es plana, una única homografía ya no describe correctamente la relación entre las imagenes.

---

<img width="1202" height="425" alt="image" src="https://github.com/user-attachments/assets/68418677-213f-439c-9071-2deb0aab9dc1" />

---

# 6.5 Cámara moviéndose observando un plano

Si la cámara se mueve, pero todos los puntos observados pertenecen a un mismo plano de la escena, entonces también existe una homografía entre las imagenes.

Supongamos un plano 3D de la escena.

La primera cámara observa el plano y define una homografía:
```math
x_1 = H_1 x
```
La segunda cámara observa el mismo plano y define:
```math
x_2 = H_2 x
```
donde:

- $x$ es un punto del plano de la escena.
- $x_1$ es su imagen en la primera cámara.
- $x_2$ es su imagen en la segunda cámara.

Si queremos relacionar directamente $x_1$ con $x_2$, despejamos:
```math
x = H_1^{-1}x_1
```
y sustituimos:
```math
x_2 = H_2 H_1^{-1} x_1
```
Por tanto, la homografía entre la imagen 1 y la imagen 2 es:
```math
H_{12} = H_2 H_1^{-1}
```
y:
```math
x_2 = H_{12}x_1
```
Este resultado es muy importante en visión por computador.

Permite relacionar dos imagenes distintas de un mismo plano aunque la cámara se haya movido.

---

<img width="822" height="575" alt="image" src="https://github.com/user-attachments/assets/d597a0c7-b321-4045-81a5-da14f170069a" />

---

# 6.6 Escenas no planas

Si la cámara se mueve y la escena no es plana, en general no existe una única homografía que relacione todos los puntos de una imagen con todos los puntos de la otra.

Esto se debe a que los puntos tienen diferentes profundidades.

Una homografía puede explicar correctamente la transformación de puntos que pertenecen a un mismo plano, pero no de toda una escena 3D arbitraria.

En una escena no plana puede haber varias homografías, una por cada plano dominante.

Por ejemplo:

- una pared puede tener una homografía,
- el suelo otra,
- una mesa otra,
- una pizarra otra.

Por tanto, para escenas no planas con cámara en movimiento:
```math
\text{una única homografía global no suele ser suficiente}
```
pero:
```math
\text{pueden existir homografías locales por planos}
```
---

<img width="430" height="461" alt="image" src="https://github.com/user-attachments/assets/0d779b32-a6e5-4a8a-ac06-90ed58629932" />

---

# 6.7 Estimación de una homografía: DLT

En la práctica, muchas veces no conocemos la matriz $H$ y queremos estimarla a partir de correspondencias entre puntos.

Supongamos que tenemos pares de puntos correspondientes:
```math
x_i \leftrightarrow x'_i
```
donde:
```math
x_i =
\begin{bmatrix}
x_i \\
y_i \\
1
\end{bmatrix}
```
y:
```math
x'_i =
\begin{bmatrix}
x'_i \\
y'_i \\
1
\end{bmatrix}
```
La homografía cumple:
```math
\lambda_i x'_i = Hx_i
```
Como $H$ tiene 8 grados de libertad, hacen falta al menos 4 correspondencias de puntos.

Cada correspondencia aporta dos ecuaciones independientes.

Por tanto:
```math
4 \text{ puntos} \times 2 \text{ ecuaciones por punto} = 8 \text{ ecuaciones}
```
Esto permite resolver los 8 grados de libertad de la homografía.

---

#### Sistema homogéneo

El método DLT, **Direct Linear Transformation**, plantea un sistema de la forma:
```math
Ah = 0
```
donde:

- $A$ es una matriz construida a partir de las correspondencias.
- $h$ es un vector que contiene los 9 elementos de $H$ apilados.
- La solución se busca salvo escala.

El vector:
```math
h =
\begin{bmatrix}
h_{00} \\
h_{01} \\
h_{02} \\
h_{10} \\
h_{11} \\
h_{12} \\
h_{20} \\
h_{21} \\
h_{22}
\end{bmatrix}
```
representa la matriz:
```math
H =
\begin{bmatrix}
h_{00} & h_{01} & h_{02} \\
h_{10} & h_{11} & h_{12} \\
h_{20} & h_{21} & h_{22}
\end{bmatrix}
```
Como $H$ está definida salvo escala, no interesa la solución trivial:
```math
h = 0
```
Por eso se impone una restricción, por ejemplo:
```math
\|h\| = 1
```
Entonces se resuelve:
```math
\arg\min_h \|Ah\|^2
```
sujeto a:
```math
\|h\| = 1
```
La solución se obtiene como el vector singular asociado al menor valor singular de $A$.

En la práctica, se usa SVD:
```math
A = U\Sigma V^T
```
y la solución $h$ es la última columna de $V$.

---

#### Casos según el número de puntos

Si hay menos de 4 correspondencias independientes:
```math
n < 4
```
el sistema no está suficientemente restringido y existen infinitas soluciones.

Si hay exactamente 4 correspondencias independientes:
```math
n = 4
```
se puede obtener una solución exacta en ausencia de ruido.

Si hay más de 4 correspondencias:
```math
n > 4
```
normalmente no existe una solución exacta debido al ruido de las medidas, y se busca la solución de mínimos cuadrados.

Usar más puntos suele mejorar la robustez.

---

# 6.8 Homografía de rectas

Una homografía no solo transforma puntos.

También transforma rectas.

Si los puntos se transforman como:
```math
x' = Hx
```
entonces las rectas se transforman como:
```math
l' = H^{-T}l
```
Esta expresión aparece porque una recta se define por la condición:
```math
l^T x = 0
```
Si:
```math
x' = Hx
```
entonces:
```math
x = H^{-1}x'
```
Sustituyendo en la ecuación de la recta:
```math
l^T H^{-1}x' = 0
```
Esto puede escribirse como:
```math
(H^{-T}l)^T x' = 0
```
Por tanto:
```math
l' = H^{-T}l
```
Esta propiedad es útil en rectificación de imagenes y análisis geométrico.

---

#### Ejemplo conceptual

Supongamos que rectificamos una imagen de una superficie plana, como una pista, una pizarra o una carretera.

En la imagen rectificada definimos una recta vertical sencilla:
```math
l' =
\begin{bmatrix}
1 \\
0 \\
-136
\end{bmatrix}
```
Eso representa una recta del tipo:
```math
x' - 136 = 0
```
Si queremos saber qué recta corresponde en la imagen original, usamos:
```math
l = H^T l'
```
o, según la dirección concreta de transformación usada, la relación inversa correspondiente.

La idea importante es que las rectas también se transforman mediante matrices relacionadas con $H$.

---

<img width="1043" height="617" alt="image" src="https://github.com/user-attachments/assets/9c27b13e-8b34-4ce3-bd78-6677a596de35" />

<img width="1261" height="705" alt="image" src="https://github.com/user-attachments/assets/f055754a-3882-41fe-b244-9e2ce2ab9de8" />

---

# 6.9 Puntos en el infinito en homografías

En coordenadas homogéneas, un punto con última coordenada cero representa un [punto en el infinito](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n#54-qu%C3%A9-significa-que-la-%C3%BAltima-coordenada-sea-0).

Por ejemplo:
```math
\begin{bmatrix}
a \\
b \\
0
\end{bmatrix}
```
no representa un punto finito del plano, sino una dirección.

En visión por computador, los puntos en el infinito están relacionados con los puntos de fuga.

Por ejemplo, las vías de un tren son paralelas en el mundo real, pero en la imagen parecen converger en un punto.

Ese punto de convergencia es la imagen de una dirección en el infinito.

---

#### Interpretación con una homografía

Una homografía puede transformar puntos finitos en puntos en el infinito, o puntos en el infinito en puntos finitos.

Esto explica muchos efectos de perspectiva.

Por ejemplo, en una imagen de unas vías de tren:

- las rectas paralelas del mundo real se cortan visualmente en un punto de fuga,
- ese punto de fuga representa una dirección,
- en coordenadas homogéneas puede interpretarse como la imagen de un punto en el infinito.

En una transformación proyectiva, el paralelismo no se conserva necesariamente.

Por eso una homografía puede convertir un rectángulo en un trapecio, o un trapecio en un rectángulo.

---

<img width="331" height="257" alt="image" src="https://github.com/user-attachments/assets/9f289931-f3cf-4649-8cee-ca9123138fb3" />

<img width="470" height="268" alt="image" src="https://github.com/user-attachments/assets/9fa87686-7d3b-47aa-badb-db4d3f41189d" />

<img width="638" height="97" alt="image" src="https://github.com/user-attachments/assets/2af02bfb-336b-470d-9a79-1b952376dedd" />

<img width="331" height="92" alt="image" src="https://github.com/user-attachments/assets/dae38096-684a-4001-bbab-7634ec391094" />


---

### 2.1.27. Del plano sensor a la matriz imagen

# 7.1 Por qué hace falta esta transformación

El modelo pinhole proyecta un punto 3D sobre el plano sensor:
```math
M_C
\longrightarrow
m =
\begin{bmatrix}
x \\
y
\end{bmatrix}
```
Pero estas coordenadas $(x,y)$ están en el plano sensor y se interpretan en unidades métricas.

Por ejemplo:
```math
x = 0.00012 \text{ m}
``````math
y = 0.00024 \text{ m}
```
Sin embargo, una imagen digital no se almacena en metros.

Se almacena como una matriz de píxeles.

Por tanto necesitamos transformar:
```math
\begin{bmatrix}
x \\
y
\end{bmatrix}
\longrightarrow
\begin{bmatrix}
u \\
v
\end{bmatrix}
```
donde $(u,v)$ son coordenadas en píxeles.

---

# 7.2 Coordenadas métricas y coordenadas en píxeles

El punto en el sensor:
```math
m =
\begin{bmatrix}
x \\
y
\end{bmatrix}
```
se mide en metros.

El punto en la imagen digital:
```math
m' =
\begin{bmatrix}
u \\
v
\end{bmatrix}
```
se mide en píxeles.

La conversión entre ambos sistemas depende de:

- el tamaño físico de los píxeles,
- la posición del centro principal,
- la orientación de los ejes de la imagen,
- la posible falta de perpendicularidad entre los ejes.

En el caso más habitual, se considera que los ejes de la matriz imagen son casi perpendiculares.

Entonces el modelo se simplifica bastante.

---

# 7.3 Matriz de conversión sensor-imagen

La transformación del plano sensor a la matriz imagen puede escribirse en homogéneas como:
```math
\tilde{m}' = K_s \tilde{m}
```
donde:
```math
\tilde{m} =
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix}
```
y:
```math
\tilde{m}' =
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix}
```
La matriz general es:
```math
K_s =
\begin{bmatrix}
k_x & s & u_0 \\
0 & k_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
Entonces:
```math
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix} =
\begin{bmatrix}
k_x & s & u_0 \\
0 & k_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix}
```
Al multiplicar:
```math
u = k_x x + s y + u_0
``````math
v = k_y y + v_0
```
Si el skew se considera despreciable:
```math
s \approx 0
```
entonces:
```math
K_s \approx
\begin{bmatrix}
k_x & 0 & u_0 \\
0 & k_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
y:
```math
u = k_x x + u_0
``````math
v = k_y y + v_0
```
---

# 7.4 Centro principal

El punto:
```math
(u_0,v_0)
```
es el **centro principal** de la imagen.

Representa la posición en píxeles donde el eje óptico corta el plano imagen.

Idealmente, podría coincidir con el centro de la imagen.

Pero en cámaras reales no siempre coincide exactamente.

Por eso se incluye como parámetro de la cámara.

La conversión:
```math
u = k_x x + u_0
``````math
v = k_y y + v_0
```
muestra que aunque el punto proyectado tenga coordenadas sensor:
```math
x=0,\quad y=0
```
su coordenada de píxel será:
```math
u = u_0
``````math
v = v_0
```
Es decir, el origen del plano sensor no tiene por qué coincidir con la esquina superior izquierda de la imagen.

---

# 7.5 Skew

El parámetro $s$ representa la posible falta de perpendicularidad entre los ejes del sensor.

La forma general es:
```math
K_s =
\begin{bmatrix}
k_x & s & u_0 \\
0 & k_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
Si los ejes son perfectamente perpendiculares:
```math
s = 0
```
En cámaras modernas, normalmente:
```math
s \approx 0
```
Por eso muchas veces se utiliza:
```math
K_s =
\begin{bmatrix}
k_x & 0 & u_0 \\
0 & k_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
---

# 7.6 Distancia focal en píxeles

En el modelo pinhole, la distancia focal $f$ aparece en unidades métricas.

Por ejemplo:
```math
f = 0.003 \text{ m}
```
Pero al pasar a píxeles aparece combinada con los factores de conversión $k_x$ y $k_y$.

Definimos:
```math
s_x = f k_x
``````math
s_y = f k_y
```
Estos valores representan la distancia focal medida en píxeles.

Por eso, en visión por computador, la matriz intrínseca suele escribirse como:
```math
K =
\begin{bmatrix}
s_x & s & u_0 \\
0 & s_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
o, si $s=0$:
```math
K =
\begin{bmatrix}
s_x & 0 & u_0 \\
0 & s_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
donde:

- $s_x$ es la distancia focal en píxeles en el eje horizontal.
- $s_y$ es la distancia focal en píxeles en el eje vertical.
- $(u_0,v_0)$ es el centro principal.
- $s$ es el skew.

---

<img width="1234" height="292" alt="image" src="https://github.com/user-attachments/assets/6fc2dc9b-379b-4212-8de5-664588ba6a54" />

<img width="1184" height="602" alt="image" src="https://github.com/user-attachments/assets/aa8fc334-4c5a-4be4-9766-e2aeb15b3bb0" />

---

### 2.1.28. Modelo completo de cámara

# 8.1 Por qué el modelo pinhole aislado no basta

El modelo pinhole básico describe la proyección:
```math
M_C
\longrightarrow
m
```
es decir, desde coordenadas de cámara al plano sensor.

Pero en la práctica tenemos dos problemas:

1. El punto 3D suele estar expresado en el sistema del mundo, no en el sistema de la cámara.
2. El punto observado en la imagen está en píxeles, no en coordenadas métricas del sensor.

Por tanto, el modelo pinhole aislado no basta.

Necesitamos añadir:

1. Una transformación 3D → 3D del mundo a la cámara.
2. Una transformación 2D → 2D del plano sensor a la matriz imagen.

El modelo completo queda:
```math
M_W
\longrightarrow
M_C
\longrightarrow
m
\longrightarrow
m'
```
---

<img width="1058" height="458" alt="image" src="https://github.com/user-attachments/assets/ba8eaf53-5223-43fd-b661-eed814921b8c" />

---

# 8.2 Parámetros extrínsecos

Los parámetros extrínsecos son:
```math
R
```
y:
```math
t
```
Describen cómo pasar del sistema mundo al sistema cámara:
```math
M_C = R M_W + t
```
En homogéneas:
```math
\tilde{M}_C =
\begin{bmatrix}
R & t \\
0_3^T & 1
\end{bmatrix}
\tilde{M}_W
```
La matriz:
```math
D =
\begin{bmatrix}
R & t \\
0_3^T & 1
\end{bmatrix}
```
representa la pose de la cámara respecto al mundo.

---

# 8.3 Parámetros intrínsecos

Los parámetros intrínsecos describen cómo la cámara transforma puntos del plano sensor en coordenadas de imagen.

La matriz intrínseca es:
```math
K =
\begin{bmatrix}
s_x & s & u_0 \\
0 & s_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
En el caso más habitual:
```math
s = 0
```
y queda:
```math
K =
\begin{bmatrix}
s_x & 0 & u_0 \\
0 & s_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
Los parámetros intrínsecos son:

- $s_x$: distancia focal en píxeles en dirección horizontal.
- $s_y$: distancia focal en píxeles en dirección vertical.
- $u_0$: coordenada horizontal del centro principal.
- $v_0$: coordenada vertical del centro principal.
- $s$: skew entre ejes.

---

# 8.4 Matriz de proyección de la cámara

El modelo completo combina:

1. Transformación mundo-cámara.
2. Proyección pinhole.
3. Conversión a píxeles.

En forma compacta:
```math
\lambda \tilde{m}' = K [R|t] \tilde{M}_W
```
donde:
```math
\tilde{m}' =
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix}
```
y:
```math
\tilde{M}_W =
\begin{bmatrix}
X_W \\
Y_W \\
Z_W \\
1
\end{bmatrix}
```
La matriz:
```math
P = K[R|t]
```
se llama matriz de proyección de la cámara.

Tiene tamaño:
```math
3 \times 4
```
Por tanto:
```math
\lambda
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix} =
P
\begin{bmatrix}
X_W \\
Y_W \\
Z_W \\
1
\end{bmatrix}
```
Escrita completa:
```math
\lambda
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix} =
\begin{bmatrix}
p_{11} & p_{12} & p_{13} & p_{14} \\
p_{21} & p_{22} & p_{23} & p_{24} \\
p_{31} & p_{32} & p_{33} & p_{34}
\end{bmatrix}
\begin{bmatrix}
X_W \\
Y_W \\
Z_W \\
1
\end{bmatrix}
```
Esta es una de las ecuaciones más importantes de la geometría de cámaras.

---

<img width="1111" height="552" alt="image" src="https://github.com/user-attachments/assets/73b35a24-f4c5-4e07-a53f-e7be8eff6088" />

<img width="1210" height="424" alt="image" src="https://github.com/user-attachments/assets/87d67a32-c6c7-4d22-b18f-2db019f2ec69" />

---

# 8.5 Ecuaciones no lineales resultantes

Aunque el modelo se escriba de forma matricial homogénea, al volver a coordenadas cartesianas aparecen divisiones.

De la ecuación:
```math
\lambda
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix} =
P
\begin{bmatrix}
X_W \\
Y_W \\
Z_W \\
1
\end{bmatrix}
```
obtenemos:
```math
\lambda u =
p_{11}X_W + p_{12}Y_W + p_{13}Z_W + p_{14}
``````math
\lambda v =
p_{21}X_W + p_{22}Y_W + p_{23}Z_W + p_{24}
``````math
\lambda =
p_{31}X_W + p_{32}Y_W + p_{33}Z_W + p_{34}
```
Dividiendo:
```math
u =
\frac{
p_{11}X_W + p_{12}Y_W + p_{13}Z_W + p_{14}
}{
p_{31}X_W + p_{32}Y_W + p_{33}Z_W + p_{34}
}
``````math
v =
\frac{
p_{21}X_W + p_{22}Y_W + p_{23}Z_W + p_{24}
}{
p_{31}X_W + p_{32}Y_W + p_{33}Z_W + p_{34}
}
```
Estas ecuaciones son no lineales en coordenadas cartesianas debido a la división por la tercera coordenada homogénea.

Este es exactamente el comportamiento proyectivo de una cámara.

---

# 8.6 Grados de libertad

La matriz de proyección:
```math
P \in \mathbb{R}^{3 \times 4}
```
tiene 12 elementos.

Pero como trabaja en coordenadas homogéneas, está definida salvo escala.

Por tanto, tiene:
```math
12 - 1 = 11
```
grados de libertad.

Esto significa que:
```math
P
```
y:
```math
\alpha P
```
representan la misma cámara proyectiva si:
```math
\alpha \neq 0
```
La matriz $P$ puede entenderse como el modelo proyectivo completo de una cámara ideal sin distorsión.

---

### 2.1.29. Distorsión radial

El modelo pinhole ideal supone que los rayos se proyectan perfectamente según el modelo perspectiva.

Pero las cámaras reales tienen lentes, y las lentes introducen distorsión.

Una de las distorsiones más importantes es la **distorsión radial**.

La distorsión radial desplaza los puntos de la imagen según su distancia al centro.

Si:
```math
r^2 = x^2 + y^2
```
un modelo sencillo de distorsión radial es:
```math
x_d =
(1 + k_1r^2 + k_2r^4)x
``````math
y_d =
(1 + k_1r^2 + k_2r^4)y
```
donde:

- $(x,y)$ son las coordenadas sin distorsión.
- $(x_d,y_d)$ son las coordenadas distorsionadas.
- $k_1$ y $k_2$ son coeficientes de distorsión radial.
- $r$ es la distancia al centro de la imagen.

Esta transformación no es una homografía.

En el esquema final del temario se remarca que la distorsión de lente es la única transformación del modelo completo que no se representa como una homografía o matriz proyectiva simple.

---

<img width="1249" height="564" alt="image" src="https://github.com/user-attachments/assets/d59e9407-6dd2-43b7-b2b8-eb7c05eb6b67" />

---

### Profundización: geometría proyectiva que conviene visualizar

El modelo de cámara se entiende mejor pensando en **rayos**. Un píxel $p=(u,v)$, una vez corregida la distorsión y normalizado con $K^{-1}$, define una dirección en el frame de cámara. Sin profundidad, todos los puntos situados sobre ese rayo son compatibles con la observación. Esta interpretación conecta directamente monocularidad, PnP, epipolaridad y triangulación.

#### Puntos y rectas en coordenadas homogéneas

Las coordenadas homogéneas no son una forma de “añadir un 1” por conveniencia: permiten representar transformaciones proyectivas de forma lineal y puntos en el infinito. Una dirección paralela en el mundo puede proyectarse hacia un punto de fuga; conjuntos de rectas paralelas generan geometría útil para calibración y comprensión de perspectiva. La teoría completa se referencia a Métodos Matemáticos, pero en visión debe recordarse que la escala homogénea no cambia el punto proyectivo.

#### Plano normalizado

Antes de aplicar $K$, las coordenadas $(x=X/Z,y=Y/Z)$ viven en el plano normalizado. Trabajar allí elimina las unidades de píxel y permite formular la matriz esencial. `undistortPoints` puede devolver coordenadas normalizadas si no se proporciona una nueva matriz de proyección. Confundir estas coordenadas con píxeles es un error frecuente porque ambas son pares de números.

#### Homografía inducida por un plano

Si los puntos 3D pertenecen a un mismo plano, la transformación entre imágenes queda descrita por una homografía. La homografía depende del movimiento de cámara y del plano observado. Un objeto que sobresale del plano introduce paralaje: después de hacer `warpPerspective`, el plano puede alinearse mientras el objeto queda duplicado/desplazado. Este fallo será un recurso visual deliberado en la segunda pasada.

#### Normalización para estimación numérica

En DLT de homografías/matrices proyectivas, trasladar y escalar los puntos para que tengan magnitudes comparables mejora el condicionamiento. La idea de Hartley de normalización de coordenadas es importante: un algoritmo algebraicamente correcto puede ser numéricamente pobre cuando trabaja con píxeles de miles de unidades y coordenadas mezcladas. Las futuras implementaciones didácticas mostrarán el efecto sobre el número de condición/error.

#### Degeneraciones

No toda colección de correspondencias determina un modelo estable. Puntos casi colineales perjudican una homografía; poca diversidad de poses perjudica calibración; poco paralaje perjudica triangulación. “Tener el número mínimo de puntos” es una condición de conteo, no de buen condicionamiento geométrico.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **modelo de cámara, proyección y homografías**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. crear un conjunto sintético de puntos 3D y proyectarlo con una cámara virtual con intrínsecos configurables;
2. separar visualmente la transformación mundo→cámara de la proyección cámara→imagen;
3. mostrar cómo cambian las proyecciones al modificar focal, punto principal y pose;
4. añadir distorsión radial/tangencial y comparar coordenadas ideales, distorsionadas y corregidas;
5. estimar una homografía de un plano, visualizar correspondencias y demostrar su fallo sobre puntos que no pertenecen a ese plano.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- diagrama 3D de cámara, plano imagen y rayos;
- rejilla antes/después de distorsión;
- comparación de homografía correcta sobre un plano frente a error por paralaje;
- vídeo variando focal/pose con trayectoria de puntos proyectados.

**Criterios de validación:**
- todas las transformaciones deben etiquetar frame origen y destino;
- mostrar error numérico de reproyección y no limitarse a una visualización cualitativa.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="2-2-calibracion"></a>

## 2.2. Calibración monocular, distorsión y validación


Calibrar no significa “encontrar una matriz que haga que una imagen se vea recta”. Significa estimar los parámetros de un modelo de cámara a partir de observaciones y evaluar si ese modelo explica los datos con una precisión adecuada al uso. La calidad depende tanto del algoritmo como del diseño de las capturas.

### 2.2.1. Observabilidad y diseño del conjunto de calibración

Un tablero siempre frontal y centrado ofrece poca diversidad geométrica. Es preferible cubrir el campo de visión, variar inclinaciones y distancias, mantener buena nitidez y evitar capturas casi duplicadas. Las esquinas próximas a los bordes son especialmente informativas para distorsión. Más imágenes no compensan automáticamente un conjunto mal condicionado.

### 2.2.2. Error de reproyección

Para cada observación se proyecta el punto 3D usando los parámetros estimados y se compara con el punto detectado. El error de reproyección permite medir consistencia del modelo con los datos, pero un RMS bajo no garantiza que la calibración generalice: conviene analizar error por imagen, error espacial y estabilidad entre subconjuntos.

### 2.2.3. DLT, Zhang y refinamiento no lineal

DLT proporciona una solución lineal útil para estimar una matriz proyectiva bajo determinadas condiciones. El método de Zhang explota varias vistas de un patrón planar para obtener una inicialización de intrínsecos/extrínsecos y después refina parámetros mediante optimización no lineal incluyendo distorsión. En la práctica, OpenCV encapsula el proceso, pero conocer sus supuestos ayuda a diagnosticar degeneraciones.

### 2.2.4. Corrección y mapas de remapeo

Una vez calibrada la cámara, `undistort` o `initUndistortRectifyMap`+`remap` pueden producir imágenes corregidas. La segunda opción es habitual en vídeo porque el mapa geométrico se precalcula. La corrección puede recortar el campo visible o introducir regiones sin información; el parámetro de nueva matriz de cámara permite negociar entre conservar FOV y eliminar píxeles inválidos.


### 2.2.11. Introducción

En la página de [Formación de Imagenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion) se estudia cómo una cámara transforma un punto tridimensional del mundo en una posición bidimensional de la imagen.

De forma resumida, el modelo geométrico completo puede escribirse como:
```math
\lambda \tilde{m}' = K [R|t] \tilde{M}_W
```
donde:

- $\tilde{M}_W$ es un punto 3D del mundo en coordenadas homogéneas.
- $\tilde{m}'$ es el punto proyectado en la imagen, expresado en píxeles y coordenadas homogéneas.
- $R$ y $t$ son los **parámetros extrínsecos**.
- $K$ es la **matriz de parámetros intrínsecos**.
- $\lambda$ es un factor de escala homogéneo.

Esta ecuación ya se explica en la sección [8.4 Matriz de proyección de la cámara](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion).

La **calibración de la cámara** aparece como el problema inverso: si conocemos puntos 3D del mundo y somos capaces de detectar sus proyecciones en la imagen, queremos estimar los parámetros de la cámara que explican esa proyección.

Es decir, en formación de imagenes se parte de:
```math
K, R, t, M_W
\quad \longrightarrow \quad
m'
```
mientras que en calibración se plantea el problema:
```math
M_W, m'
\quad \longrightarrow \quad
K, R, t
```
y, además, en cámaras reales también se estiman los parámetros de distorsión de la lente:
```math
k_1, k_2
```
Por tanto, la calibración de cámara es el proceso mediante el cual se calculan los parámetros que intervienen en el modelo de cámara:
```math
K, R, t, k_1, k_2
```
En muchos textos este proceso también se conoce como **camera resectioning**, porque consiste en recuperar la cámara a partir de correspondencias entre puntos 3D y sus proyecciones 2D.

---

### 2.2.12. Qué significa calibrar una cámara

Calibrar una cámara significa encontrar los parámetros que permiten relacionar correctamente el mundo 3D con la imagen 2D capturada por la cámara.

En el modelo ideal sin distorsión, el proceso completo es:
```math
M_W \longrightarrow M_C \longrightarrow m \longrightarrow m'
```
donde:

- $M_W$ es el punto expresado en el sistema del mundo.
- $M_C$ es el mismo punto expresado en el sistema de la cámara.
- $m$ es el punto proyectado sobre el plano sensor.
- $m'$ es el punto final en coordenadas de imagen, normalmente píxeles.

Este proceso coincide con el descrito en [2. El proceso geométrico completo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion).

La calibración intenta estimar los parámetros de cada una de esas transformaciones.

---

#### 2.2.12.1. Parámetros extrínsecos

Los parámetros extrínsecos describen la posición y orientación de la cámara respecto al sistema de coordenadas del mundo.

Están formados por:
```math
R
```
y:
```math
t
```
donde:

- $R$ es una matriz de rotación $3 \times 3$.
- $t$ es un vector de traslación $3 \times 1$.

Permiten transformar un punto desde coordenadas del mundo a coordenadas de cámara:
```math
M_C = R M_W + t
```
En coordenadas homogéneas:
```math
\tilde{M}_C =
\begin{bmatrix}
R & t \\
0_3^T & 1
\end{bmatrix}
\tilde{M}_W
```
La matriz:
```math
D =
\begin{bmatrix}
R & t \\
0_3^T & 1
\end{bmatrix}
```
representa la transformación rígida entre el sistema del mundo y el sistema de la cámara.

Estos parámetros dependen de la posición de la cámara. Si la cámara se mueve, cambian $R$ y $t$.

Por eso, cuando se habla de calibrar una cámara de forma práctica, normalmente se está más interesado en encontrar los parámetros que son propios de la cámara, es decir, los intrínsecos y la distorsión. Sin embargo, durante el proceso de calibración también se calculan los extrínsecos de cada imagen usada.

---

#### 2.2.12.2. Parámetros intrínsecos

Los parámetros intrínsecos describen las propiedades internas de la cámara y la conversión entre coordenadas del plano sensor y coordenadas de imagen.

La matriz intrínseca suele escribirse como:
```math
K =
\begin{bmatrix}
s_x & 0 & u_0 \\
0 & s_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
donde:

- $s_x$ es la distancia focal expresada en píxeles en el eje horizontal.
- $s_y$ es la distancia focal expresada en píxeles en el eje vertical.
- $(u_0, v_0)$ son las coordenadas del punto principal en la imagen.
- El término de skew se suele considerar cero en el modelo simplificado.

En otros textos se puede ver una notación similar:
```math
K =
\begin{bmatrix}
f_x & \gamma & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}
```
donde:

- $f_x$ y $f_y$ equivalen a las focales en píxeles.
- $(c_x,c_y)$ equivalen al punto principal.
- $\gamma$ representa el skew o falta de perpendicularidad entre los ejes de la imagen.

Nosotros utilizaremos la notación:
```math
K =
\begin{bmatrix}
s_x & 0 & u_0 \\
0 & s_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
asumiendo skew nulo.

---

#### 2.2.12.3. Matriz de proyección

El modelo completo sin distorsión se puede escribir como:
```math
\lambda \tilde{m}' = K [R|t] \tilde{M}_W
```
Si definimos:
```math
P = K [R|t]
```
entonces:
```math
\lambda \tilde{m}' = P \tilde{M}_W
```
La matriz $P$ se llama **matriz de proyección de la cámara**.

Tiene tamaño:
```math
3 \times 4
```
y transforma puntos 3D homogéneos del mundo en puntos 2D homogéneos de la imagen.

Este modelo coincide con el que ya se explica en la sección [8. Modelo completo de cámara](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion).

---

<img width="1248" height="567" alt="image" src="https://github.com/user-attachments/assets/54ab5116-1c12-4796-9d1f-f41b64731d0f" />

---

### 2.2.13. Distorsión de lente

El modelo pinhole ideal supone que los rayos se proyectan perfectamente según la geometría perspectiva. Sin embargo, una cámara real tiene lentes, y las lentes deforman la imagen.

Por eso, además de estimar $K$, $R$ y $t$, en calibración real también se estiman parámetros de distorsión.

Nos centraremos especialmente en la **distorsión radial**, que es una de las más importantes en visión por computador.

---

#### 2.2.13.1. Por qué aparece la distorsión

Toda óptica introduce cierto grado de distorsión. La distorsión suele ser más visible cuando:

- la distancia focal es pequeña,
- el campo de visión es grande,
- se usan lentes gran angular,
- los puntos están lejos del centro de la imagen.

Cuanto más abierto es el campo de visión, más se separa el comportamiento real de la lente del modelo pinhole ideal.

---

#### 2.2.13.2. Distorsión radial

La distorsión radial desplaza los puntos de la imagen según su distancia al centro.

Si un punto ideal del plano sensor es:
```math
(x,y)
```
y su distancia radial al centro es:
```math
r = \sqrt{x^2 + y^2}
```
entonces el modelo de distorsión radial utilizado es:
```math
x_d = (1 + k_1 r^2 + k_2 r^4)x
``````math
y_d = (1 + k_1 r^2 + k_2 r^4)y
```
donde:

- $(x,y)$ son las coordenadas ideales sin distorsión.
- $(x_d,y_d)$ son las coordenadas distorsionadas.
- $k_1$ y $k_2$ son los coeficientes de distorsión radial.
- $r$ mide la distancia del punto al centro de la imagen.

Esta misma idea se introduce en la sección [9. Distorsión radial](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion).

La distorsión radial se puede interpretar como un desplazamiento en la dirección radial:
```math
\delta_r = k_1r^2 + k_2r^4
```
de forma que:
```math
x_d = x + x\delta_r
``````math
y_d = y + y\delta_r
```
Es decir, el punto se desplaza en la dirección del vector $(x,y)$.

---

#### 2.2.13.3. Distorsión en coordenadas de píxel

En la imagen digital no observamos directamente $(x,y)$, sino coordenadas de píxel.

Si el punto ideal en píxeles es:
```math
(u,v)
```
y el punto distorsionado observado es:
```math
(u_d,v_d)
```
entonces se expresa la distorsión radial en píxeles como:
```math
u_d = u + (u-u_0)\delta_r
``````math
v_d = v + (v-v_0)\delta_r
```
con:
```math
\delta_r = k_1r^2 + k_2r^4
```
Aquí:

- $(u_0,v_0)$ es el punto principal.
- $(u,v)$ es el píxel ideal sin distorsión.
- $(u_d,v_d)$ es el píxel realmente observado.
- $\delta_r$ controla cuánto se desplaza el punto.

Esta formulación es importante porque, en la práctica, lo único que observamos en una imagen real son los píxeles distorsionados $(u_d,v_d)$.

---

<img width="360" height="623" alt="image" src="https://github.com/user-attachments/assets/f7d789bc-af33-4a74-9703-7e6b69b48ad9" />

---

#### 2.2.13.4. Distorsión de barril y de cojín

El signo de $k_1$ determina el tipo principal de distorsión.

##### Distorsión de barril

Si:
```math
k_1 < 0
```
aparece distorsión de barril.

En este caso, las líneas que no pasan por el centro tienden a curvarse hacia fuera.

Visualmente parece que la imagen se hincha desde el centro, como un barril.

##### Distorsión de cojín

Si:
```math
k_1 > 0
```
aparece distorsión de cojín.

En este caso, las líneas se curvan hacia dentro.

Visualmente parece que la imagen se comprime hacia el centro.

---

<img width="469" height="223" alt="image" src="https://github.com/user-attachments/assets/e5346803-11e9-4447-b238-0b3e8161926b" />

---

#### 2.2.13.5. La distorsión no es una homografía

Una idea clave es que casi todas las transformaciones del modelo de cámara pueden expresarse mediante matrices homogéneas o transformaciones proyectivas, excepto la distorsión de lente.

La cadena ideal:
```math
M_W \longrightarrow M_C \longrightarrow m \longrightarrow m'
```
puede describirse mediante transformaciones lineales en coordenadas homogéneas más una proyección perspectiva.

Sin embargo, la distorsión radial introduce términos como:
```math
r^2 = x^2 + y^2
```
y:
```math
r^4 = (x^2+y^2)^2
```
Por tanto, la transformación:
```math
(x,y) \longrightarrow (x_d,y_d)
```
no es lineal ni proyectiva.

Por eso se dice que la distorsión radial **no es una homografía**.

Esta idea conecta directamente con la explicación de homografías en [6. Homografía 2D en visión por computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion).

---

### 2.2.14. Cámara calibrada y cámara no calibrada

Hay que distinguir entre cámara calibrada y cámara no calibrada.

---

#### 2.2.14.1. Cámara calibrada

Una cámara está calibrada si se conoce su matriz intrínseca $K$.

Si conocemos $K$, podemos pasar de píxeles a coordenadas normalizadas del sensor:
```math
\tilde{m} = K^{-1}\tilde{m}'
```
Esto es muy importante porque permite trabajar con puntos expresados en el sistema geométrico de la cámara, eliminando el efecto de la conversión a píxeles.

En una cámara calibrada, un punto de imagen define un rayo 3D que sale del centro óptico de la cámara.

Si el punto normalizado es:
```math
m =
\begin{bmatrix}
x \\
y
\end{bmatrix}
```
entonces el punto 3D correspondiente está sobre la recta:
```math
M =
Z
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix}
```
donde $Z$ es la profundidad desconocida.

Es decir, un píxel no determina un punto 3D único, sino un rayo de posibles puntos 3D.

Esto conecta con la sección [5.5 Proyección 2D → 3D: el rayo de proyección](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion).

---

#### 2.2.14.2. Cámara no calibrada

Si $K$ no se conoce, entonces no podemos convertir directamente píxeles en coordenadas normalizadas del sensor.

En ese caso, todavía podemos relacionar puntos 3D y puntos 2D mediante la matriz de proyección completa:
```math
\lambda \tilde{m}' = P \tilde{M}
```
pero no podemos separar fácilmente qué parte de esa transformación se debe a la geometría externa de la cámara y qué parte se debe a sus propiedades internas.

Por eso la calibración es tan importante: permite separar el modelo en componentes interpretables:
```math
P = K[R|t]
```
---

### 2.2.15. Procedimiento general de calibración

El procedimiento general de calibración se basa en obtener correspondencias entre puntos 3D conocidos y sus proyecciones 2D en la imagen.

Es decir, se necesitan pares:
```math
(M_i, m_i')
```
donde:

- $M_i$ es un punto 3D conocido.
- $m_i'$ es su proyección observada en la imagen.

El objetivo es encontrar los parámetros del modelo de cámara que mejor explican esas correspondencias.

---

<img width="1268" height="367" alt="image" src="https://github.com/user-attachments/assets/b31e297e-43db-4e31-8168-7f991c19f155" />

---

#### 2.2.15.1. Paso 1: proporcionar puntos 3D conocidos

Primero se necesita un conjunto de puntos 3D conocidos:
```math
\{M_i\}
```
En la práctica se suele usar un patrón de calibración, por ejemplo:

- un tablero de ajedrez,
- un patrón de círculos,
- una plantilla plana,
- un patrón 3D rígido.

El caso más habitual es un tablero de ajedrez porque sus esquinas son fáciles de detectar y sus coordenadas son conocidas si sabemos el tamaño real de cada cuadrado.

Por ejemplo, si el tablero es plano y cada cuadrado tiene lado $s$, podemos definir sus puntos como:
```math
M_{ij} =
\begin{bmatrix}
is \\
js \\
0
\end{bmatrix}
```
Es decir, todos los puntos están sobre el plano:
```math
Z = 0
```
En métodos generales como DLT 3D, los puntos no deben estar todos en un único plano. Sin embargo, el método de Zhang está diseñado precisamente para trabajar con patrones planos observados desde varias posiciones.

---

<img width="422" height="339" alt="image" src="https://github.com/user-attachments/assets/603e633d-b949-40a3-a1ad-8595c5404a6f" />

<img width="636" height="240" alt="image" src="https://github.com/user-attachments/assets/130f7a09-5270-4d1e-a165-e6c5b1a293b3" />

---

#### 2.2.15.2. Paso 2: detectar las proyecciones en la imagen

Después se capturan imagenes del patrón y se detectan sus puntos característicos.

En el caso de un tablero de ajedrez, se detectan las esquinas internas de los cuadrados.

Para cada punto 3D conocido:
```math
M_i
```
se obtiene su proyección en la imagen:
```math
m_i' =
\begin{bmatrix}
u_i \\
v_i
\end{bmatrix}
```
Así se construye una lista de correspondencias:
```math
(M_i, m_i')
```
En calibración es importante que los puntos detectados:

- sean precisos,
- cubran toda la imagen,
- aparezcan cerca del centro y también cerca de los bordes,
- se observen con distintas orientaciones del patrón.

La distribución uniforme de los puntos sobre la imagen es especialmente importante para estimar bien la distorsión de lente.

Si todos los puntos aparecen cerca del centro, la calibración no observará suficientemente el efecto de la distorsión radial, que suele ser más visible en los bordes.

---

<img width="362" height="384" alt="image" src="https://github.com/user-attachments/assets/0befb038-2df5-4d3c-b25b-38690bdd97c3" />

---

#### 2.2.15.3. Paso 3: aplicar el modelo de cámara

Una vez obtenidas las correspondencias, se aplica el modelo de cámara:
```math
\lambda \tilde{m}_i' = P \tilde{M}_i
```
con:
```math
P = KP_0D
```
donde:
```math
P_0 =
\begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0
\end{bmatrix} =
[I|0]
```
y:
```math
D =
\begin{bmatrix}
R & t \\
0_3^T & 1
\end{bmatrix}
```
Como:
```math
P_0D = [R|t]
```
entonces:
```math
P = K[R|t]
```
Por tanto, la notación:
```math
P = KP_0D
```
es equivalente a la notación usada en la página de formación de imagenes:
```math
P = K[R|t]
```
---

#### 2.2.15.4. Paso 4: aplicar el modelo de distorsión

El modelo anterior supone una cámara ideal sin distorsión.

En una cámara real, el punto proyectado ideal $(u,v)$ no coincide exactamente con el punto observado $(u_d,v_d)$.

Por eso se añade el modelo de distorsión radial:
```math
u_d = u + (u-u_0)\delta_r
``````math
v_d = v + (v-v_0)\delta_r
```
con:
```math
\delta_r = k_1r^2 + k_2r^4
```
El proceso de calibración debe encontrar los parámetros:
```math
K, R, t, k_1, k_2
```
que mejor expliquen la diferencia entre las proyecciones esperadas y las observadas.

---

### 2.2.16. Error de reproyección

El criterio fundamental para evaluar una calibración es el **error de reproyección**.

Supongamos que tenemos un punto 3D real:
```math
M_i
```
y que en la imagen hemos detectado su píxel real:
```math
m_i'
```
Si usamos los parámetros estimados de la cámara, podemos proyectar $M_i$ y obtener una predicción:
```math
\hat{m}_i'
```
El error de reproyección mide la distancia entre el punto observado y el punto predicho:
```math
e_i = \|m_i' - \hat{m}_i'\|
```
El error cuadrático total para una imagen es:
```math
E = \sum_i \|m_i' - \hat{m}_i'\|^2
```
Si hay varias imagenes del patrón, se suma sobre todas las imagenes y todos los puntos:
```math
E =
\sum_j
\sum_i
\|m_{ij}' - \hat{m}_{ij}'\|^2
```
donde:

- $i$ recorre los puntos del patrón.
- $j$ recorre las imagenes.
- $m_{ij}'$ es el punto observado.
- $\hat{m}_{ij}'$ es el punto proyectado por el modelo estimado.

La calibración busca minimizar este error:
```math
\arg \min_{K,R_j,t_j,k_1,k_2}
\sum_j
\sum_i
\|m_{ij}' - \hat{m}_{ij}'\|^2
```
Este ajuste final suele ser no lineal, porque la proyección perspectiva incluye divisiones por profundidad y la distorsión radial incluye términos cuadráticos y cuárticos.

La relación con las ecuaciones no lineales de la formación de imagenes se puede ver en [8.5 Ecuaciones no lineales resultantes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion).

---

### 2.2.17. Método DLT para calibración

DLT significa **Direct Linear Transformation**.

Es un método lineal que permite estimar directamente la matriz de proyección:
```math
P
```
a partir de correspondencias entre puntos 3D y puntos 2D.

El método DLT se usa para calcular:
```math
P
```
asumiendo que la distorsión de lente es despreciable.

Después, a partir de $P$, se recuperan:
```math
K, R, t
```
---

#### 2.2.17.1. Modelo usado por DLT

DLT parte de la ecuación:
```math
\lambda \tilde{m}' = P\tilde{M}_W
```
donde:
```math
\tilde{m}' =
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix}
```
y:
```math
\tilde{M}_W =
\begin{bmatrix}
X_W \\
Y_W \\
Z_W \\
1
\end{bmatrix}
```
La matriz $P$ es:
```math
P =
\begin{bmatrix}
p_{11} & p_{12} & p_{13} & p_{14} \\
p_{21} & p_{22} & p_{23} & p_{24} \\
p_{31} & p_{32} & p_{33} & p_{34}
\end{bmatrix}
```
Entonces:
```math
\lambda
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix} =
\begin{bmatrix}
p_{11} & p_{12} & p_{13} & p_{14} \\
p_{21} & p_{22} & p_{23} & p_{24} \\
p_{31} & p_{32} & p_{33} & p_{34}
\end{bmatrix}
\begin{bmatrix}
X_W \\
Y_W \\
Z_W \\
1
\end{bmatrix}
```
Equivale a:
```math
\lambda u =
p_{11}X_W + p_{12}Y_W + p_{13}Z_W + p_{14}
``````math
\lambda v =
p_{21}X_W + p_{22}Y_W + p_{23}Z_W + p_{24}
``````math
\lambda =
p_{31}X_W + p_{32}Y_W + p_{33}Z_W + p_{34}
```
Al dividir por la tercera ecuación aparecen las ecuaciones cartesianas:
```math
u =
\frac{
p_{11}X_W + p_{12}Y_W + p_{13}Z_W + p_{14}
}{
p_{31}X_W + p_{32}Y_W + p_{33}Z_W + p_{34}
}
``````math
v =
\frac{
p_{21}X_W + p_{22}Y_W + p_{23}Z_W + p_{24}
}{
p_{31}X_W + p_{32}Y_W + p_{33}Z_W + p_{34}
}
```
Aunque estas ecuaciones son no lineales en coordenadas cartesianas, DLT evita trabajar directamente con las divisiones usando coordenadas homogéneas y reordenando los términos.

---

#### 2.2.17.2. Ecuaciones lineales del DLT

Para cada correspondencia:
```math
M_i \leftrightarrow m_i'
```
tenemos:
```math
u_i =
\frac{p_1^T \tilde{M}_i}{p_3^T \tilde{M}_i}
``````math
v_i =
\frac{p_2^T \tilde{M}_i}{p_3^T \tilde{M}_i}
```
donde:
```math
p_1^T
```
es la primera fila de $P$,
```math
p_2^T
```
es la segunda fila de $P$,

y:
```math
p_3^T
```
es la tercera fila de $P$.

Reordenando:
```math
p_1^T\tilde{M}_i - u_i p_3^T\tilde{M}_i = 0
``````math
p_2^T\tilde{M}_i - v_i p_3^T\tilde{M}_i = 0
```
Cada punto genera dos ecuaciones lineales sobre los elementos de $P$.

Como $P$ tiene 12 elementos pero está definida salvo escala, tiene 11 grados de libertad.

Por tanto, se necesitan al menos 6 puntos 3D-2D para estimar $P$:
```math
6 \text{ puntos} \times 2 \text{ ecuaciones por punto} = 12 \text{ ecuaciones}
```
En la práctica se usan más de 6 puntos y se resuelve un sistema sobredeterminado.

---

#### 2.2.17.3. Sistema homogéneo

El DLT construye un sistema lineal de la forma:
```math
Ap = 0
```
donde:

- $A$ contiene las ecuaciones generadas por las correspondencias.
- $p$ es el vector con los 12 elementos de $P$.

Como la solución trivial $p=0$ no sirve, se impone una restricción de escala, normalmente resolviendo mediante SVD.

La solución se toma como el vector singular asociado al menor valor singular de $A$.

---

#### 2.2.17.4. Descomposición de P en K, R y t

Una vez estimada la matriz $P$, el siguiente paso es descomponerla en los parámetros de cámara.

Sabemos que:
```math
P = K[R|t]
```
Se escribe esta descomposición como:
```math
P = [KR \quad Kt]
```
Si definimos:
```math
B = KR
```
y:
```math
b = Kt
```
entonces:
```math
P = [B \quad b]
```
La parte izquierda de $P$ es una matriz $3 \times 3$:
```math
B = KR
```
y la cuarta columna es:
```math
b = Kt
```
El objetivo es recuperar $K$, $R$ y $t$ a partir de $B$ y $b$.

---

#### 2.2.17.5. Factorización de B

A partir de:
```math
B = KR
```
se tiene:
```math
B^{-1} = (KR)^{-1}
```
Por propiedades de la inversa:
```math
B^{-1} = R^{-1}K^{-1}
```
Como $R$ es una matriz de rotación:
```math
R^{-1} = R^T
```
Dependiendo de la convención usada, se puede realizar una factorización tipo RQ, QR o QU para separar una matriz triangular superior y una matriz ortogonal.

Se propone hacer una factorización QU de:
```math
B^{-1}
```
de manera que:
```math
B^{-1} = QU
```
donde:

- $Q$ es una matriz ortogonal, asociada a la rotación.
- $U$ es triangular superior, asociada a $K^{-1}$.

Como la inversa de una matriz triangular superior también es triangular superior, a partir de $U$ se puede recuperar $K$.

Una vez obtenido $K^{-1}$, la traslación se obtiene de:
```math
b = Kt
```
multiplicando por $K^{-1}$:
```math
t = K^{-1}b
```
---

#### 2.2.17.6. Ambigüedad de signo

La factorización no es completamente única.

Pueden aparecer distintas combinaciones de signos que producen la misma matriz $P$.

Para resolver esta ambigüedad, se fuerza a que los elementos diagonales de la matriz triangular asociada a $K^{-1}$ sean positivos.

Esto tiene sentido porque los parámetros focales de la cámara deben ser positivos:
```math
s_x > 0
``````math
s_y > 0
```
---

#### 2.2.17.7. Limitaciones del método DLT

El método DLT es útil porque:

- es lineal,
- es sencillo,
- estima directamente la matriz $P$,
- puede servir como inicialización para métodos más complejos.

Sin embargo, tiene limitaciones importantes.

##### No modela distorsión de lente

DLT asume que la distorsión es despreciable.

Por tanto, si la cámara tiene una distorsión radial significativa, la matriz $P$ estimada no explicará bien las observaciones.

##### Requiere puntos 3D no degenerados

Para la calibración 3D general, los puntos usados no deben estar todos en un único plano.

Si todos los puntos son coplanares, la estimación de una matriz de cámara 3D general se vuelve degenerada.

##### Sensibilidad al ruido

Como método lineal, DLT puede ser sensible al ruido en las correspondencias.

Por eso es habitual normalizar los puntos antes de resolver el sistema y después refinar la solución minimizando el error de reproyección.

##### No impone perfectamente las restricciones de cámara

Una matriz $P$ estimada linealmente puede no descomponerse en una rotación perfectamente ortogonal y una matriz intrínseca físicamente válida.

Por eso, después de una solución lineal, suele hacerse una optimización no lineal.

---

### 2.2.18. Método de Zhang

El método de Zhang es uno de los métodos más usados en calibración práctica de cámaras.

Su principal ventaja es que no necesita un objeto 3D complejo. Basta con usar un patrón plano, normalmente un tablero de ajedrez, observado desde varias orientaciones.

Esto lo hace muy práctico:

- se puede imprimir un patrón,
- se fija sobre una superficie rígida plana,
- se toman varias imagenes desde distintas poses,
- se detectan las esquinas del patrón,
- se estima la cámara.

---

#### 2.2.18.1. Idea principal del método

El método de Zhang se basa en que, si todos los puntos del patrón están sobre un plano, existe una homografía entre el plano del patrón y su imagen.

Si el patrón está en el plano:
```math
Z = 0
```
entonces un punto del patrón puede escribirse como:
```math
\tilde{M} =
\begin{bmatrix}
X \\
Y \\
1
\end{bmatrix}
```
La proyección de ese punto en la imagen se puede escribir como:
```math
\lambda \tilde{m}' =
K
\begin{bmatrix}
r_1 & r_2 & t
\end{bmatrix}
\begin{bmatrix}
X \\
Y \\
1
\end{bmatrix}
```
donde:

- $r_1$ es la primera columna de $R$.
- $r_2$ es la segunda columna de $R$.
- $t$ es la traslación.

La matriz:
```math
H = K
\begin{bmatrix}
r_1 & r_2 & t
\end{bmatrix}
```
es una homografía entre el plano del patrón y la imagen.

Por tanto:
```math
\lambda \tilde{m}' = H \tilde{M}
```
Esta es la conexión fundamental entre calibración y homografías.

La idea se relaciona con la sección [6.1 Homografía como transformación entre planos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion).

---

#### 2.2.18.2. Por qué se necesitan varias imagenes

Una única imagen de un patrón plano proporciona una homografía.

Pero una sola homografía no contiene suficiente información para estimar de forma robusta todos los parámetros intrínsecos.

Por eso el método de Zhang utiliza varias imagenes del mismo patrón plano, cada una tomada desde una orientación distinta.

Cada imagen genera una homografía diferente:
```math
H_1, H_2, \dots, H_N
```
Todas esas homografías comparten la misma matriz intrínseca $K$, porque la cámara es la misma.

Lo que cambia de una imagen a otra son los parámetros extrínsecos:
```math
R_j, t_j
```
Por tanto, el método usa varias homografías para recuperar una única matriz $K$ común y una pose distinta para cada imagen.

---

### 2.2.19. Procedimiento del método de Zhang

Se divide el método de Zhang en tres grandes pasos.

---

#### 2.2.19.1. Adquisición de datos

Primero se prepara el patrón de calibración.

El procedimiento típico es:

1. Imprimir una plantilla de calibración, normalmente un tablero de ajedrez.
2. Fijarla sobre una superficie plana y rígida.
3. Tomar varias imagenes del patrón desde distintas posiciones y orientaciones.
4. Detectar automáticamente las esquinas del tablero en cada imagen.
5. Asociar cada esquina detectada con su coordenada conocida en el patrón.

Es importante que las imagenes tengan variedad de poses.

No basta con mover el tablero paralelamente al plano de la imagen. Conviene inclinarlo, rotarlo y colocarlo en distintas zonas de la imagen para capturar mejor la geometría y la distorsión.

---

#### 2.2.19.2. Paso 1: solución cerrada para K, R y t

El primer paso del método de Zhang es obtener una solución inicial en forma cerrada.

Este paso ignora inicialmente la distorsión radial.

Para cada imagen del patrón:

1. Se estima la homografía $H_i$ entre el plano del patrón y la imagen.
2. Se usan todas las homografías para estimar la matriz intrínseca $K$.
3. Se calcula $R_i$ y $t_i$ para cada imagen.

Es una solución cerrada para los parámetros lineales:
```math
K, [R,t]
```
Si hay $N$ imagenes, el número de incógnitas de este paso es:
```math
4 + 6N
```
donde:

- 4 corresponden a los parámetros intrínsecos del modelo simplificado:
```math
s_x, s_y, u_0, v_0
```
- $6N$ corresponden a los parámetros extrínsecos de cada imagen:
```math
R_j, t_j
```
Cada pose tiene 6 grados de libertad: 3 de rotación y 3 de traslación.

---

#### 2.2.19.3. Restricciones geométricas usadas por Zhang

La homografía de cada vista puede escribirse como:
```math
H =
\begin{bmatrix}
h_1 & h_2 & h_3
\end{bmatrix} =
K
\begin{bmatrix}
r_1 & r_2 & t
\end{bmatrix}
```
Por tanto:
```math
h_1 = \lambda K r_1
``````math
h_2 = \lambda K r_2
``````math
h_3 = \lambda K t
```
De aquí:
```math
r_1 = \lambda K^{-1}h_1
``````math
r_2 = \lambda K^{-1}h_2
``````math
t = \lambda K^{-1}h_3
```
La clave es que $r_1$ y $r_2$ son columnas de una matriz de rotación.

Por tanto, deben cumplir:
```math
r_1^T r_2 = 0
```
y:
```math
r_1^T r_1 = r_2^T r_2
```
Es decir:

- $r_1$ y $r_2$ son ortogonales.
- $r_1$ y $r_2$ tienen la misma norma.

Estas restricciones permiten construir ecuaciones sobre $K$ a partir de cada homografía.

En la formulación clásica se define:
```math
B = K^{-T}K^{-1}
```
y se resuelve un sistema lineal para obtener los elementos de $B$.

Después, a partir de $B$, se recupera $K$.

---

#### 2.2.19.4. Cálculo de R y t a partir de H

Una vez estimada $K$, se pueden recuperar los parámetros extrínsecos de cada imagen.

Dada una homografía:
```math
H =
\begin{bmatrix}
h_1 & h_2 & h_3
\end{bmatrix}
```
se calcula un factor de escala:
```math
\lambda = \frac{1}{\|K^{-1}h_1\|}
```
Entonces:
```math
r_1 = \lambda K^{-1}h_1
``````math
r_2 = \lambda K^{-1}h_2
``````math
r_3 = r_1 \times r_2
``````math
t = \lambda K^{-1}h_3
```
Con esto se obtiene una estimación inicial de la pose del patrón respecto a la cámara para esa imagen.

Sin embargo, esta estimación no es perfecta.

---

#### 2.2.19.5. Por qué la solución cerrada no es exacta

Hay dos razones por las que la solución inicial de Zhang no es precisa.

##### La matriz R puede no ser perfectamente ortogonal

Aunque teóricamente $R$ debe ser una matriz de rotación, los datos reales tienen ruido.

Por tanto, la matriz calculada puede no cumplir exactamente:
```math
R^TR = I
```
ni:
```math
\det(R)=1
```
##### Los puntos observados están distorsionados

El método inicial usa homografías, pero una homografía solo modela transformaciones proyectivas entre planos.

Si los puntos de imagen están afectados por distorsión radial, entonces no existe una homografía exacta entre el patrón plano ideal y los puntos observados.

Por eso la solución cerrada solo se usa como inicialización.

Después se estima la distorsión y se refinan todos los parámetros.

---

### 2.2.20. Estimación de la distorsión en Zhang

El segundo paso del método de Zhang consiste en estimar los coeficientes de distorsión radial:
```math
k_1, k_2
```
A partir de la solución inicial de $K$, $R$ y $t$, podemos proyectar los puntos del patrón sin distorsión y obtener sus posiciones ideales:
```math
(u,v)
```
También conocemos los puntos realmente observados en la imagen:
```math
(u_d,v_d)
```
La diferencia entre ambos se explica mediante el modelo radial:
```math
u_d = u + (u-u_0)(k_1r^2 + k_2r^4)
``````math
v_d = v + (v-v_0)(k_1r^2 + k_2r^4)
```
Restando:
```math
u_d - u = (u-u_0)(k_1r^2 + k_2r^4)
``````math
v_d - v = (v-v_0)(k_1r^2 + k_2r^4)
```
Esto se puede escribir en forma matricial:
```math
\begin{bmatrix}
u_d-u \\
v_d-v
\end{bmatrix} =
\begin{bmatrix}
(u-u_0)r^2 & (u-u_0)r^4 \\
(v-v_0)r^2 & (v-v_0)r^4
\end{bmatrix}
\begin{bmatrix}
k_1 \\
k_2
\end{bmatrix}
```
Para todos los puntos y todas las imagenes se construye un sistema lineal:
```math
d = Dk
```
donde:
```math
k =
\begin{bmatrix}
k_1 \\
k_2
\end{bmatrix}
```
La solución de mínimos cuadrados es:
```math
k = (D^TD)^{-1}D^Td
```
Esta estimación proporciona una primera aproximación a la distorsión radial.

---

### 2.2.21. Refinamiento no lineal

El tercer paso del método de Zhang consiste en refinar todos los parámetros resolviendo un problema de optimización no lineal.

La solución inicial viene de:

1. La estimación cerrada de $K$, $R$ y $t$.
2. La estimación lineal de $k_1$ y $k_2$.

A partir de esa inicialización se minimiza el error de reproyección:
```math
\arg \min_{K,R_j,t_j,k_1,k_2}
\sum_j
\sum_i
\|m_{ij}' - \hat{m}_{ij}'(M_{ij},K,R_j,t_j,k_1,k_2)\|^2
```
donde:

- $m_{ij}'$ es el punto observado en la imagen.
- $\hat{m}_{ij}'$ es el punto proyectado por el modelo estimado.
- $j$ recorre las imagenes.
- $i$ recorre los puntos del patrón.

Este refinamiento ajusta simultáneamente:

- la matriz intrínseca $K$,
- los extrínsecos de cada imagen $R_j,t_j$,
- los coeficientes de distorsión $k_1,k_2$.

El objetivo es que los puntos proyectados por el modelo queden lo más cerca posible de los puntos detectados en las imagenes.

---

<img width="382" height="296" alt="image" src="https://github.com/user-attachments/assets/d29c8010-91fe-43bb-b7bc-839d2662640f" />

---

### 2.2.22. Número mínimo de imagenes en Zhang

Se analizan cuántas imagenes del patrón son necesarias.

Supongamos que tenemos:

- $N$ imagenes,
- $M$ esquinas detectadas por imagen.

Entonces tenemos:
```math
NM
```
puntos observados.

Como cada punto proporciona dos coordenadas de imagen, hay:
```math
2NM
```
ecuaciones.

Las incógnitas son:
```math
4 + 6N
```
donde:

- 4 son los parámetros intrínsecos:
```math
s_x, s_y, u_0, v_0
```
- $6N$ son los parámetros extrínsecos de las $N$ imagenes.

Para que el sistema tenga suficientes restricciones:
```math
2NM \geq 4 + 6N
```
Reordenando:
```math
2NM - 6N \geq 4
``````math
2N(M-3) \geq 4
``````math
N(M-3) \geq 2
```
Por tanto:
```math
N \geq \frac{2}{M-3}
```
con:
```math
M > 3
```
El mínimo teórico es:
```math
N = 2
```
imagenes con:
```math
M = 4
```
puntos cada una.

Sin embargo, en la práctica se usan muchas más imagenes y muchos más puntos para obtener una calibración robusta.

Existe un caso particular:
```math
N = 1, \quad M = 6
```
Pero una sola imagen de un patrón plano no es una solución válida para calibración completa, porque todos los puntos son coplanares y no aportan suficiente información tridimensional.

---

### 2.2.23. Comparación entre DLT y Zhang

| Aspecto | DLT | Zhang |
|---|---|---|
| Tipo de datos | Puntos 3D-2D | Puntos de un patrón plano en varias imagenes |
| Patrón necesario | Idealmente 3D, no coplanar | Plano, por ejemplo tablero de ajedrez |
| Distorsión | No se considera inicialmente | Se estima explícitamente |
| Modelo principal | Matriz de proyección $P$ | Homografías entre plano e imagen |
| Solución inicial | Lineal | Cerrada usando homografías |
| Refinamiento | Recomendable | Parte esencial del método |
| Uso práctico | Calibración simple o inicialización | Calibración real de cámaras |
| Limitación principal | Mala precisión si hay distorsión | Necesita varias imagenes bien distribuidas |

---

### 2.2.24. Interpretación conceptual

La calibración puede entenderse como una forma de responder a las siguientes preguntas.

---

#### 2.2.24.1. Cómo es la cámara por dentro

Esto lo describe la matriz intrínseca:
```math
K =
\begin{bmatrix}
s_x & 0 & u_0 \\
0 & s_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
```
Aquí se codifica:

- la distancia focal en píxeles,
- el centro principal,
- la conversión del plano sensor a la matriz imagen.

---

#### 2.2.24.2. Dónde estaba la cámara en cada imagen

Esto lo describen los parámetros extrínsecos:
```math
R_j, t_j
```
Cada imagen del patrón tiene su propia pose.

Por eso, en calibración con varias imagenes, hay una única matriz $K$, pero varios pares $(R_j,t_j)$.

---

#### 2.2.24.3. Cómo de deformada está la imagen

Esto lo describen los parámetros de distorsión:
```math
k_1, k_2
```
Estos parámetros indican cómo se alejan los píxeles observados de la proyección ideal del modelo pinhole.

---

#### 2.2.24.4. Qué tan buena es la calibración

Esto se evalúa con el error de reproyección:
```math
\sum_j \sum_i
\|m_{ij}' - \hat{m}_{ij}'\|^2
```
Una buena calibración debe producir un error de reproyección pequeño y una distribución de errores razonablemente uniforme en toda la imagen.

---

### 2.2.25. Relación con la formación de imagenes

La página de formación de imagenes construye el modelo directo:
```math
M_W \longrightarrow m'
```
La calibración estudia cómo obtener los parámetros de ese modelo a partir de observaciones.

La relación entre ambos temas puede resumirse así:

| Formación de imagenes | Calibración de cámara |
|---|---|
| Parte de $K,R,t$ conocidos | Intenta estimar $K,R,t$ |
| Proyecta puntos 3D a píxeles | Usa puntos 3D y píxeles para recuperar la cámara |
| Modelo directo | Problema inverso |
| Explica cómo se genera la imagen | Explica cómo se encuentra el modelo de la cámara |
| Puede incluir distorsión | Estima los parámetros de distorsión |

En formación de imagenes se escribe:
```math
\lambda \tilde{m}' = K[R|t]\tilde{M}_W
```
En calibración se busca resolver:
```math
\{(M_i,m_i')\}
\quad \longrightarrow \quad
K,R,t,k_1,k_2
```
---

### 2.2.26. Resumen final

La calibración de cámara permite obtener los parámetros necesarios para usar una cámara en tareas de visión 3D.

El modelo ideal de cámara se basa en:
```math
\lambda \tilde{m}' = K[R|t]\tilde{M}_W
```
donde:

- $K$ contiene los parámetros intrínsecos.
- $R,t$ contienen los parámetros extrínsecos.
- $P = K[R|t]$ es la matriz de proyección.

En una cámara real también hay que considerar la distorsión radial:
```math
x_d = (1+k_1r^2+k_2r^4)x
``````math
y_d = (1+k_1r^2+k_2r^4)y
```
o, en píxeles:
```math
u_d = u + (u-u_0)\delta_r
``````math
v_d = v + (v-v_0)\delta_r
```
con:
```math
\delta_r = k_1r^2+k_2r^4
```
El procedimiento general de calibración consiste en:

1. Obtener puntos 3D conocidos del patrón.
2. Detectar sus proyecciones 2D en la imagen.
3. Estimar los parámetros del modelo de cámara.
4. Estimar la distorsión.
5. Refinar todos los parámetros minimizando el error de reproyección.

El método **DLT** estima directamente la matriz de proyección $P$ mediante un sistema lineal, pero no modela la distorsión de lente y necesita puntos 3D no degenerados.

El método **Zhang** utiliza varias imagenes de un patrón plano, estima homografías entre el patrón y cada imagen, obtiene una solución inicial para $K,R,t$, estima la distorsión radial y finalmente refina todos los parámetros mediante optimización no lineal.

Por eso, en la práctica, Zhang es uno de los métodos más utilizados para calibrar cámaras reales.

### Profundización: cómo decidir si una calibración es útil

Una calibración debe evaluarse para el **rango de uso** del sistema. Si el robot empleará toda la imagen, las capturas deben cubrir bordes y esquinas; si solo se usa una ROI central, puede ser razonable optimizar para esa región. Si la cámara cambia foco/zoom/resolución, se debe cuestionar si los intrínsecos anteriores siguen siendo válidos.

#### Error por punto e imagen

El RMS que devuelve una rutina agrega errores. Conviene conservar residuos $(u_{obs}-u_{proj},v_{obs}-v_{proj})$ y visualizarlos como vectores sobre el sensor. Un patrón de residuos radial puede indicar un modelo de distorsión insuficiente; residuos grandes en una única captura pueden indicar detección incorrecta o movimiento durante la exposición.

#### Complejidad del modelo de distorsión

Añadir más coeficientes puede reducir el error de entrenamiento y empeorar extrapolación. OpenCV permite modelos radial/tangencial extendidos, racionales, thin-prism y fisheye. Se escogerá el modelo más sencillo que describa adecuadamente la óptica y se validará en datos no utilizados o mediante estabilidad entre subconjuntos.

#### Incertidumbre y escala física

El tamaño de cuadrado del patrón fija la escala de las traslaciones estimadas. Si se introduce 0.025 m cuando el patrón real es 25 mm, ambos representan lo mismo; si se introduce “25” sin declarar unidad, las traslaciones saldrán en milímetros. La focal de $K$ seguirá en píxeles. Cada ejemplo indicará unidades explícitamente.

#### Calibración estéreo

Para dos cámaras primero se necesitan intrínsecos fiables; después se estima la transformación rígida entre ellas usando observaciones simultáneas del patrón. `stereoCalibrate` puede mantener intrínsecos fijos o refinarlos. La baseline obtenida debe ser coherente con la distancia física entre centros ópticos. `stereoRectify` construye transformaciones de rectificación y una matriz $Q$ para reproyección de disparidad.

#### Calibración y temperatura/mecánica

En un sistema real, vibración, desmontaje de la cámara, cambios de zoom/foco o temperatura pueden alterar parámetros. No se asumirá que un YAML de calibración es eterno: un pipeline mantenible incluye una comprobación sencilla de reproyección/rectificación para detectar descalibración.

| Síntoma | Posible causa | Comprobación |
|---|---|---|
| líneas curvadas tras `undistort` | modelo/coeficientes insuficientes o mal ordenados | rejilla y residuos espaciales |
| buen RMS pero mala rectificación estéreo | extrínsecos/sincronización pobres | epipolaridad sobre pares no usados |
| pose PnP inestable en bordes | distorsión incorrecta | error local de reproyección |
| parámetros cambian mucho al quitar 2 imágenes | conjunto mal condicionado | bootstrap/subconjuntos |


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **calibración monocular completa**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. detectar automáticamente un patrón de calibración en un conjunto de imágenes y descartar detecciones fallidas de forma explícita;
2. construir las correspondencias objeto–imagen con unidades físicas documentadas;
3. calibrar, guardar K/distorsión y calcular error de reproyección por captura;
4. visualizar qué zonas de la imagen han sido cubiertas por el patrón y detectar conjuntos pobres;
5. generar mapas de undistortion y comparar imagen original/corregida;
6. repetir la calibración con subconjuntos para observar estabilidad de focal y centro principal.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- mapa de cobertura de esquinas;
- gráfica de error por imagen;
- rejilla original frente a corregida;
- tabla de parámetros y variación entre ejecuciones.

**Criterios de validación:**
- no validar solo con el RMS global;
- usar dimensiones reales del patrón de forma consistente;
- guardar resolución de calibración junto a K.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="2-3-pnp"></a>

## 2.3. Estimación de pose con PnP y relación entre frames


El problema Perspective-n-Point (PnP) estima la pose de una cámara —o, según la convención, la pose de un objeto— a partir de correspondencias entre puntos 3D conocidos y sus observaciones 2D. Es una pieza central en marcadores, calibración hand-eye, realidad aumentada, relocalización y frontends de SLAM.

### 2.3.1. Qué devuelve `solvePnP`

OpenCV devuelve habitualmente un vector de Rodrigues `rvec` y una traslación `tvec` que llevan puntos del sistema del objeto al sistema de la cámara. Para obtener la pose de la cámara respecto al objeto hay que invertir la transformación. `Rodrigues` convierte entre vector eje-ángulo y matriz de rotación.

### 2.3.2. Métodos y geometría de los puntos

Existen variantes iterativas, EPnP, P3P/AP3P e IPPE, entre otras. La elección depende del número de puntos, si son planares, la presencia de una buena inicialización y el régimen de ruido. Para datos con outliers, `solvePnPRansac` separa estimación geométrica de selección robusta de correspondencias.

### 2.3.3. Validación de una pose

Una pose no se valida porque `solvePnP` devuelva `true`. Debe comprobarse reproyección, número/distribución de inliers, que los puntos queden delante de la cámara cuando corresponda y coherencia temporal si se procesa vídeo. Una geometría casi degenerada puede producir soluciones sensibles al ruido.

### 2.3.4. Marcadores y tableros como caso de uso

ArUco/ChArUco ofrecen correspondencias 2D–3D fáciles de detectar y resultan útiles para demostrar PnP, pero la teoría no depende del marcador. La futura práctica deberá separar detección del patrón, estimación de pose y representación de ejes para que no se confundan responsabilidades.


### Profundización: ambigüedades y estabilidad en PnP

PnP parece sencillo porque parte de puntos 3D conocidos, pero su estabilidad depende de la geometría. Un conjunto de puntos muy concentrado en una zona de la imagen proporciona menos palanca que puntos distribuidos. Los puntos coplanares requieren métodos adaptados y pueden presentar soluciones ambiguas en ciertas configuraciones; IPPE está diseñado específicamente para casos planares.

#### Rotación con Rodrigues

`rvec` no contiene Euler XYZ. Es una representación eje–ángulo compacta: su dirección es el eje y su norma el ángulo en radianes. Convertir directamente sus tres componentes en roll/pitch/yaw es incorrecto. Para visualizar/encadenar transformaciones se convertirá primero a matriz $R$ (o a la representación estándar elegida en Métodos Matemáticos).

#### Cámara respecto a objeto

Si $X_c=R X_o+t$, entonces el origen del objeto expresado en cámara es $t$, pero el centro de cámara expresado en objeto es $C_o=-R^Tt$. Esta identidad será utilizada de forma explícita en la práctica porque explica muchos “signos misteriosos” al dibujar trayectorias.

#### RANSAC y refinamiento

`solvePnPRansac` identifica una hipótesis consistente con un subconjunto. Después puede refinarse usando solo inliers (`solvePnPRefineLM`/VVS según versión y caso). Debe guardarse la máscara de inliers; de otro modo se pierde información esencial para diagnosticar si la pose se sostiene en toda la imagen o en tres puntos casuales.

#### Pose temporal

En vídeo, cada frame puede estimarse independientemente, pero la trayectoria resultante puede tener jitter. Filtrar la pose sin entender la incertidumbre puede añadir retraso o esconder outliers. En esta wiki PnP se mantendrá como problema geométrico por frame; la estimación temporal consistente pertenece a odometría/SLAM.

**Prueba mínima de sanidad:** proyectar con la pose estimada puntos 3D que no se usaron en el ajuste. Si la pose es correcta, sus proyecciones deben ser coherentes. Esta prueba detecta convenciones mal invertidas incluso cuando el patrón usado para estimar se ve razonable.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **estimación de pose PnP**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. definir un objeto 3D con puntos conocidos y proyectarlo primero en un escenario sintético con pose conocida;
2. recuperar la pose con varias variantes de PnP y comparar error de rotación/traslación;
3. inyectar ruido y outliers para estudiar la diferencia entre solvePnP y solvePnPRansac;
4. repetir el experimento con un patrón ArUco/ChArUco o tablero real;
5. representar ejes solo después de verificar el sentido de la transformación.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- imagen con puntos observados y reproyectados;
- curva de error frente a ruido/outliers;
- vídeo de seguimiento de pose de un patrón.

**Criterios de validación:**
- declarar siempre si T transforma objeto→cámara o cámara→objeto;
- calcular métricas numéricas además de dibujar ejes.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="3-procesamiento"></a>

# 3. Herramientas matemáticas y procesamiento digital

Procesar una imagen significa transformar sus muestras para destacar información, reducir perturbaciones o construir nuevas representaciones. El objetivo no es obtener una imagen “más bonita”, sino una señal más adecuada al problema posterior. Un suavizado que mejora visualmente una fotografía puede destruir las esquinas necesarias para odometría; un realce local puede amplificar ruido; una interpolación equivocada puede corromper una máscara de etiquetas.

### Bibliografía y enlaces de interés

- [OpenCV Image Processing](https://docs.opencv.org/4.x/d7/da8/tutorial_table_of_content_imgproc.html) — documentación oficial de `imgproc`.
- [Digital Image Processing — Gonzalez & Woods](https://www.pearson.com/en-us/subject-catalog/p/digital-image-processing/P200000003224) — filtros, Fourier, restauración, segmentación y morfología.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — filtrado y features con perspectiva de visión.
- [Apuntes históricos: Tema 4](https://github.com/user-attachments/files/25094119/Tema.4.pdf) — herramientas matemáticas de la wiki anterior.
- [Apuntes históricos: Tema 5](https://github.com/user-attachments/files/25095445/Tema.5.pdf) — procesamiento de imágenes.

<a id="3-1-herramientas"></a>

## 3.1. Relaciones de píxeles, histogramas, LUT, convolución, correlación y Fourier


### 3.1.1. Vecindad y conectividad

Muchas operaciones locales dependen de una definición de vecindad. En una rejilla 2D, conectividad 4 considera vecinos horizontales/verticales; conectividad 8 añade diagonales. La elección afecta componentes conectadas, contornos, morfología y topología.

### 3.1.2. Histograma y distribución de intensidades

El histograma resume cuántos píxeles ocupan cada rango de intensidad, pero descarta su posición. Dos imágenes con geometrías completamente distintas pueden compartir histograma. Para color puede calcularse por canal o multidimensional; antes de comparar histogramas se debe decidir espacio de color, normalización y métrica.

### 3.1.3. LUT como transformación puntual

Una Look-Up Table implementa una función discreta que transforma cada valor sin consultar vecinos. Es útil para gamma aproximada, pseudocolor o transformaciones precomputadas y puede ser más eficiente que evaluar una función costosa por píxel.

### 3.1.4. Correlación, convolución y borde de imagen

Un kernel combina una vecindad con pesos. Convolución y correlación difieren en la inversión del kernel; para kernels simétricos el resultado coincide. En derivadas, la convención importa. Cerca del borde faltan muestras, por lo que OpenCV debe extrapolar (`reflect`, `replicate`, constante...) o reducir dominio. Esta política forma parte del algoritmo.

### 3.1.5. NCC y comparación local

La correlación cruzada normalizada compara ventanas compensando parcialmente cambios lineales de intensidad. Aparece en template matching y en correspondencias estéreo clásicas. Sigue siendo sensible a oclusiones, deformaciones, cambios de punto de vista y regiones sin textura.

### 3.1.6. Dominio frecuencial

La transformada de Fourier expresa una señal como combinación de frecuencias espaciales. Permite interpretar suavizado como atenuación de altas frecuencias y ciertos patrones/ruidos periódicos como energía localizada. La DFT discreta presupone periodicidad en los límites; padding y ventana pueden ser necesarios para evitar artefactos de interpretación.


### 3.1.11. Relaciones entre Píxeles
#### 3.1.11.1. Explicación
Queremos obtener un objeto entero. Para ello miremos el valor de grises de un pixel y obtendremos tanto ese pixel como los pixeles del alrededor que tengan un valor de gris parecido. Esto solo es para explicar como se llaman dichas relaciones. En un futuro se utilizarán.

#### 3.1.11.2. Tipos
- Vecindad: Un pixel es vecino de otro si se encuentra al lado de la siguiente forma:
   - 4-Vecinos

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/75a81a57-39ee-4564-849e-447a994656e8" />
</p>

   - 8-Vecinos

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/033289b2-67c6-4966-932e-19472bb7b6fb" />
</p>

- Distancia
   - Euclídea (Norma " $L_2$ ").

<p align="center">
  <img width="139" height="142" alt="image" src="https://github.com/user-attachments/assets/e204dd17-7d97-4e5c-92ea-72efafb03819" />
  <img width="631" height="55" alt="image" src="https://github.com/user-attachments/assets/a736118b-09f8-44f2-b4e6-e2c6d7b2eb28" />
</p>

   - Manhattan (Normal " $L_1$ ").

<p align="center">
   <img width="139" height="142" alt="image" src="https://github.com/user-attachments/assets/5cd2064b-47b8-4fc8-81ec-68424b65d363" />
   <img width="548" height="54" alt="image" src="https://github.com/user-attachments/assets/96d2fb18-3115-4272-b5ce-4e016380f8d7" />
</p>

   - Distancia 8 (Normal " $L_{\infty}$ ")

<p align="center">
   <img width="139" height="142" alt="image" src="https://github.com/user-attachments/assets/f669a028-01f1-49d2-bd17-af07ddb73246" />
   <img width="570" height="54" alt="image" src="https://github.com/user-attachments/assets/bb75fe3b-c452-46c3-b7a1-174a39a38611" />
</p>


- Conectividad: A parte de ser vecinos, dos pixeles están conectados si tienen un valor de gris parecido. Los pixeles en azul son aquellos que tienen un valor de gris parecido.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/a38926e8-6b7b-4e8c-affd-ce850cfb4293" />
</p>

- Distancia: La distancia de un pixel y otro depende de si son 4-vecinos u 8-vecinos.

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/dddf547e-8d1b-4651-a09f-310483d575a6" />
</p>

### 3.1.12. Histogramas
#### 3.1.12.1. Explicación

Se obtienen todos los valores de gris de la imagen y se ponen en una gráfica. En el eje " $x$ " se encuentra el nivel de gris y en el eje " $y$ " se encuentra el número de pixeles que tienen dicho nivel de gris. Normalmente normalizamos el histograma dividiéndolo entre el número total de píxeles (formando una función de densidad de probabilidad).

#### 3.1.12.2. Ejemplos

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/87de2c20-593a-48f8-9069-0c0878b35785" />
</p>

### 3.1.13. Tablas de Consulta (LUTs)
#### 3.1.13.1. Explicación
Una "LUT" es una función. A cada pixel (dependiendo de su nivel de gris) se le asigna una transformación dándole otro nivel de gris.

#### 3.1.13.2. Ejemplos

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/94fd790e-6a59-4f76-b894-5075fa1f5765" />
</p>

### 3.1.14. Convolución
#### 3.1.14.1. Explicación
En procesamiento de imagenes, se hace la convolución entre la imagen y una máscara (matriz de un tamaño menor a la imagen y con valores arbitrarios). Sobre cada píxel se pondrá el centro de la máscara. Finalmente, tanto el valor de ese píxel como el de los alrededores, se multiplicará por el valor correspondido por la máscara y se sumarán formando el nuevo pixel. La convolución es un operador matemático que transforma dos funciones f y g en una tercera función que en cierto sentido representa la magnitud en la que se superponen f y una versión trasladada e invertida de g.

#### 3.1.14.2. Ejemplos
- Imagen más Borrosa (media).

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/e9f88a32-8400-4c32-aab3-85c0fc3d616d" />
</p>

- Cambios Bruscos de un Pixel a otro en el eje " $y$ ".

<p align="center">
   <img height="174" alt="image" src="https://github.com/user-attachments/assets/7bec929e-7c24-4178-b028-fbdbe64f4c70" />
</p>

### 3.1.15. Correlación Cruzada Normalizada
#### 3.1.15.1. Explicación
Buscamos la similitud entre 2 imagenes (un patrón/ventana y una imagen completa). Para ello se podría restar el patrón (ventana) sobre ventanas de la imagen global y ver cual es la que más se acerca a 0. Sin embargo, esto es invariante al brillo y al contraste.

Debido a esto, se utilizará la correlación cruzada: Deslizas el patrón sobre la imagen y calculas el producto escalar de los elementos de ambas ventanas (se ponen las filas de cada ventana seguidas formando un vector). Si el producto escalar es alto, las ventanas son similares. Para ello se utilizará la convolución. 

La correlación cruzada tampoco es invariante ni al brillo ni al contraste. Por ello se podrá en cada imagen el brillo medio a 0 (media 0) y la varianza a 1 (normalizar contraste). 

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/c6e966b5-13da-44f1-9274-11bf59f9f6b8" />
</p>

Se utilizará el producto escalar obteniendo el coseno del ángulo entre ambos vectores. Debido a eso, los valores dados estarán entre -1 y 1 (para evitar respuestas elevadas). 

NCC no es invariante ni a escala ni a rotación.

#### 3.1.15.2. Proceso
La máscara utilizada será la imagen que queremos encontrar. Se irá colocando dicha máscara sobre todos los pixeles de la imagen completa. Al aplicar convolución, cuando todos los pixeles de la máscara sean iguales a todos los pixeles de la imagen completa donde se sitúa la máscara, a ese pixel se le dará un valor de 1 (significando que son iguales).

#### 3.1.15.3. Ejemplos
Buscamos la segunda imagen en la primera imagen:

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/a1974fb5-b5b8-4479-981e-7177e8de7973" />
</p>

### 3.1.16. Transformada de Fourier
#### 3.1.16.1. Explicación
Pasamos del dominio temporal/espacial al dominio frecuencial. Tendremos en un principio una onda formada por otras ondas con distintas amplitudes y frecuencias. Con la transformada de Fourier obtendremos las amplitudes, las frecuencias y los desfases de dichas ondas.

#### 3.1.16.2. Propiedades
- Separabilidad: Para el cálculo de la transformada 2D, se puede realizar la transformada en uno de los ejes y después en otro.

- Translación:

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/fbbae6c2-97a5-4dc3-907f-c07744fa6288" />
</p>

- Periodicidad y Simetría: Siendo " $𝑀$ " y " $𝑁$ " el número de valores de ambos ejes.

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/70f95b2a-fe32-4e66-8eda-9c272220655e" />
</p>

- Rotación: Una rotación en la transformada es también producida en la imagen normal.

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/c83dd8a0-aa00-4475-9be2-ce36c73efb3e" />
</p>

- Linealidad:

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/41c66bbe-ff2d-400c-a191-c0387adf67d9" />
</p>

- Convolución:

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/65263b4e-0eee-4895-9fb1-687d8525703c" />
</p>

- Laplaciano: Se emplea para delimitar los bordes de una imagen.

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/5dd5de26-15b3-49b0-8ff4-7dc6ee0ed9a0" />
</p>

#### 3.1.16.3. Transformada de Fourier Rápida
Sabiendo que:

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/c9692fae-fdf5-469d-b059-52cd24cb406d" />
</p>


# [Bibliografía](https://github.com/user-attachments/files/25094119/Tema.4.pdf)

### Profundización: propiedades de filtros y transformadas

#### Linealidad, invariancia y separabilidad

Un filtro lineal espacial responde a superposición; si además es shift-invariant puede expresarse como convolución con una respuesta impulsional. Un Gaussian 2D separable puede aplicarse como dos convoluciones 1D, reduciendo coste. Sobel también se descompone en suavizado y derivada separables. Entender esto permite razonar sobre rendimiento sin tratar cada función como una caja negra.

#### Frecuencia y escala

Un borde ideal contiene muchas frecuencias; suavizar reduce componentes altas y hace más estable una derivada, pero desplaza/ensancha estructuras. La elección de sigma en Gaussian define una escala física en píxeles. En una pirámide, se combinan filtrado y submuestreo para evitar aliasing.

#### Template matching y métricas

OpenCV ofrece variantes SQDIFF, CCORR y CCOEFF, normalizadas o no. La interpretación del “mejor” valor cambia: en SQDIFF se busca mínimo, en correlación máximo. Normalizar reduce dependencia de energía/contraste pero no introduce invariancia a escala, rotación o perspectiva. Una demo correcta debe incluir un contraejemplo donde template matching falle.

#### Fourier: magnitud y fase

La magnitud indica cuánto contribuye cada frecuencia; la fase contiene gran parte de la información de localización/estructura. Mostrar solo magnitud logarítmica es útil para visualizar, pero no debe inducir a pensar que la fase es secundaria. Intercambiar magnitud/fase entre imágenes es un experimento pedagógico que evidencia esta diferencia.

#### Padding y convolución circular

Multiplicar espectros implementa convolución circular a menos que se aplique padding suficiente. Para reproducir una convolución lineal con DFT se extiende el dominio. Esta distinción será explícita si se implementa filtrado frecuencial; de lo contrario aparecen artefactos en bordes difíciles de explicar.

#### Precisión y saturación

Operaciones sobre `uint8` pueden saturar en 0/255. Sumar, restar o derivar directamente sin convertir puede ocultar valores negativos y overflow. OpenCV usa saturate cast en numerosas operaciones, mientras NumPy puede tener otras reglas según dtype. Los futuros ejemplos convertirán a float/signed antes del cálculo cuando la física lo requiera y solo volverán a `uint8` para representación.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **histogramas, LUT, convolución, NCC y Fourier**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. calcular histogramas de gris y color con varias normalizaciones y explicar qué información espacial se pierde;
2. aplicar una LUT construida explícitamente y comparar coste frente a una operación píxel a píxel;
3. implementar una correlación/convolución pequeña de forma didáctica y contrastarla con filter2D;
4. visualizar el efecto de diferentes políticas de borde;
5. calcular DFT de imágenes sintéticas con patrones conocidos y filtrar bandas/frecuencias de forma controlada;
6. usar NCC/template matching sobre un caso fácil y otro que falle por escala/rotación/oclusión.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- histogramas normalizados;
- respuesta de varios kernels;
- espectro de Fourier centrado;
- comparación espacial/frecuencial;
- mapa de respuesta de NCC.

**Criterios de validación:**
- distinguir convolución de correlación en la explicación;
- no interpretar un pico de correlación como prueba semántica de identidad.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="3-2-procesamiento"></a>

## 3.2. Ruido, suavizado, realce, gradientes, bordes y transformaciones


### 3.2.1. El modelo de ruido decide el filtro

El ruido gaussiano aditivo, el impulsivo sal-y-pimienta, el shot noise dependiente de señal y perturbaciones estructuradas no responden igual al mismo filtro. La mediana es especialmente útil frente a impulsos; Gaussian blur es un modelo lineal apropiado cuando interesa atenuar altas frecuencias; bilateral/non-local approaches intentan preservar bordes, con mayor coste y supuestos diferentes.

### 3.2.2. Escala de observación

El tamaño de kernel y sigma determinan la escala espacial sobre la que se promedia. Un kernel demasiado grande elimina pequeñas estructuras. Por ello el preprocesamiento debe elegirse en función del tamaño de objetos/features y de la resolución de entrada, no como una lista fija de llamadas.

### 3.2.3. Gradiente y segunda derivada

Sobel/Scharr aproximan derivadas de primer orden. La magnitud $\sqrt{I_x^2+I_y^2}$ mide cambio local y `atan2(I_y,I_x)` da orientación. Laplacian responde a la suma de segundas derivadas y es aún más sensible al ruido. Conviene calcular derivadas en tipos con signo (`CV_32F`/`CV_64F`) y normalizar solo para visualizar.

### 3.2.4. Canny no es un simple umbral

Canny encadena suavizado, gradiente, supresión de no máximos y seguimiento por histéresis con dos umbrales. El resultado pretende bordes finos y conectados. Los umbrales dependen de escala/intensidad; si la iluminación cambia mucho puede ser preferible normalizar o diseñar un criterio adaptativo.

### 3.2.5. Transformaciones geométricas e interpolación

`resize`, `warpAffine`, `warpPerspective` y `remap` separan dos problemas: **dónde** cae una coordenada y **cómo** reconstruir un valor entre muestras. Para imágenes continuas se usan interpolaciones lineal/cúbica/área según el caso; para máscaras de clase debe emplearse vecino más cercano para no inventar etiquetas intermedias.


### 3.2.11. Ruidos en la Imagen
#### 3.2.11.1. Objetivo
Mejorar la imagen inicial para evitar problemas y mejorar a la hora de procesarla. Se puede realizar tanto en espacial como en el dominio frecuencial.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/e275fc00-5fee-43b2-914f-092283455cf9" />
</p>

#### 3.2.11.2. Fuentes de Ruido
- Adquisición: Depende de la calidad y temperatura alcanzada por el CCD empleado.

- Transmisión: Interferencias durante la transmisión.

- Ambiental: Partículas en el entorno.

#### 3.2.11.3. Tipos de Ruido
- Ruido Blanco (espectro de Fourier uniforme).
   - Gaussiano.
   - Gamma.
   - Exponencial.
   - Uniforme.
   - Impulso ("Salt and Pepper").

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/a0335c68-eb97-4793-9719-b64e43dad355" />
</p>

- Ruido Periódico Espacial

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/26fa15f8-7463-4813-bb72-f94d0c22bc27" />
</p>

### 3.2.12. Suavizado de Imagenes
#### 3.2.12.1. Dominio Espacial
##### 3.2.12.1.1. Filtros de Media
- Aritmética: Se realiza una convolución con una máscara en la que todas sus celdas sean iguales y su suma sea igual a 1.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/f77da63e-ab62-401e-8a8a-e49ca4028bbc" />
</p>

- Aritmética Modificada: Se aplica solo en ciertos píxeles que cumplan una condición.

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/ee6d6e93-d98d-437f-be5c-6b8755a8dde8" />
</p>

##### 3.2.12.1.2. Filtrado Gaussiano
La máscara empleada no tiene todas sus celdas iguales, sino que le da más valor a las céntricas como si de una campana de gauss se tratase. El tamaño depende de "\sigma"

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/a6151b99-2f64-4889-b6bb-b0a8080eac00" />
</p>

La gaussiana en 2 dimensiones es separable. Esto es útil para reducir el costo.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/16831d3c-bb07-4f3e-9244-33b133375cd8" />
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/b235079d-2ad7-41d3-b607-4e1364a8f911" />
</p>

##### 3.2.12.1.3. Filtros Estadísticos
- Mediana: Colocas tanto un pixel como los de su alrededor de menor a mayor. De esa lista, eliges la del centro.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/01f03a50-9b56-463d-b8b3-ab3e1b3a8e7f" />
</p>

##### 3.2.12.1.4. Filtros Adaptables

Dependiendo del entorno de vecindad de un píxel se le aplicará un filtro u otro.

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/6fc2f0af-1c11-47e6-bb91-da289aaa434e" />
</p>

- $f(x,y)$ : el valor de gris de un píxel situado en $(x, y)$ .
- $\sigma_\eta^2$ : varianza del ruido en la imagen.
- $\sigma_L^2$ : varianza de los pixeles en un entorno de vecindad de $(x, y)$ .
- $m_L$ : media de los pixeles en el entorno de vecindad.
   - Para evitar valores negativos, si $\sigma_\eta^2 > \sigma_L^2 \rightarrow \sigma_\eta^2 = \sigma_L^2 \rightarrow f(x,y) = m_L$ .

##### 3.2.12.1.5. Promediado de Imagenes
Se obtienen "N" imagenes de la misma forma. Cada una de estas imagenes tendrá un ruido diferente, pero mantendrán la esencia de la foto. Al hacer una media entre todas las fotos obtendremos esa esencia sin errores.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/ec509919-0e45-46ed-ae88-aba866208f7f" />
</p>

#### 3.2.12.2. Dominio Frecuencial
Pasaremos nuestra imagen al dominio frecuencial, le aplicaremos un filtro (normalmente tendremos que centrar la imagen) y devolveremos la imagen al dominio espacial.

<p align="center">
   <img height="325" alt="image" src="https://github.com/user-attachments/assets/da080cb5-7c1f-4000-a669-296de07a769e" />
</p>

##### 3.2.12.2.1. Filtros Paso Bajo
- Ideal

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/bf6e1303-f12d-48f1-839e-3e06d909ce3d" />
</p>

- Butterworth

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/39e57a6d-e6cf-4242-b874-877b056813a9" />
</p>

##### 3.2.12.2.2. Filtros Rechazo Banda
- Ideal

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/cb81763b-5915-4488-80bc-19999967cdcd" />
</p>

- Butterworth

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/07ab3241-76c6-4d9d-95ba-25299a55e579" />
</p>

##### 3.2.12.2.3. Otros Filtros
Se pueden aplicar filtros no centrados en la imagen:

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/3886a2eb-094b-419d-b1c6-a90e196d2e0f" />
</p>

### 3.2.13. Realce de Imagenes
#### 3.2.13.1. Explicación
Aumenta el contraste redistribuyendo los niveles de grises de una imagen.
#### 3.2.13.2. Transformaciones Básicas
Aplicar LUTs.

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/7c1bd3a9-18d1-4d39-9b5f-4f9d07b1f42b" />
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/9c5e326f-c583-4d46-9968-d0c276a428d6" />
</p>


#### 3.2.13.3. Igualación de Histograma
Igualación de Histograma: Se intenta aprovechar todo el rango de niveles de grises. Si un histograma está muy centrado a la izquierda (imagen muy oscura) o a la derecha (imagen muy clara) se intentan repartir por todo el rango de grises.

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/07c20340-267d-4a81-812b-524a9c92b43b" />
</p>

Crearemos una LUT explicita para la imagen que queremos realizar. Esta LUT se realizará de la siguiente forma:
- Normalizar el histograma: Dividir el histograma entre su número de elementos con el fin de tener una función de densidad (la suma de todos los elementos nuevos es igual a 1).

- Suma acumulada de todos los elementos del histograma normalizado: Esto realizará una LUT que vaya de "0" a "1", que no sea multievaluada y que sea monótona creciente.

- Multiplicar la LUT por 255.

#### 3.2.13.4. Especificación de Histograma
Queremos que una imagen tenga un histograma específico. 

- Utilizaremos otra imagen la cual tenga el histograma que nosotros queremos.

- Mediante el método de igualación de histograma crearemos dos imagenes igualadas (la de la imagen con el histograma requerido y la de nuestra imagen).

- Utilizaremos la inversa de la LUT que hemos aplicado a la imagen con el histograma requerido. Esta se aplicará sobre la imagen igualada proveniente de nuestra imagen inicial.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/3886a2eb-094b-419d-b1c6-a90e196d2e0f" />
</p>

#### 3.2.13.5. Realce Local
Aplicamos lo anterior pero solo a una zona de la imagen
- Si hay mucho contraste me quedo con la media y si hay poco contraste le doy más contraste.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/2c9f721d-4979-4794-a6eb-c629d7983b2c" />
</p>

- Aumento de nitidez: Tengo una imagen, la suavizo, la resto por la imagen original, entonces, le sumo a la imagen original la resta.

#### 3.2.13.6. Dominio Frecuencial
Los contornos y cambios abruptos se asocian con las altas frecuencias. Si queremos realzar los contornos de una imagen podremos utilizar filtros paso alto.

### 3.2.14. Detección de Discontinuidades
#### 3.2.14.1. Explicación
Las discontinuidades son representadas por pixeles en los que alrededor suyo existe una variación brusca en los niveles de grises. Las discontinuidades no son perfectas (escalón), sino que se realizan de forma gradual. Para realizar una buena detección de la discontinuidad deberemos eliminar el ruido en un principio.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/2862c188-4d58-4e1d-baf3-daa388ee2ba7" />
</p>

En la detección de discontinuidades hay 3 problemas típicos: Errores en la detección (falsos positivos y falsos negativos), errores en la localizacion y múltiples respuestas para un mismo borde.

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/3c92ac94-ebe4-4e75-b149-7f5bca1b36e6" />
</p>

#### 3.2.14.2. Derivada
Proporciona información de la velocidad de variación de los niveles de grises. El ruido afecta demasiado. Al tratarse de imagenes, todas las derivadas son discretas y se aproximan por diferencias.

- Primera Derivada: Es "0" en las regiones con intensidad constante y tiene un valor constante en la transición de intensidad. (La discontinuidad es el máximo).

- Segunda Derivada: Es "0" en todos los puntos menos al comienzo y al final de una transición. (La discontinuidad es un paso por cero de un máximo a un mínimo relativo y viceversa)

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/0d240f75-818a-4f19-9714-e5f97b9e6ea7" />
</p>

#### 3.2.14.3. Gradiente
Vector formado por las derivadas parciales. Su dirección apunta a la máxima variación de los niveles de grises (perpendicular a la dirección de la discontinuidad). Son interesantes el módulo y la dirección del vector gradiente.

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/58aeb25e-3833-4f34-8d70-e339594baf92" />
</p>

Procedimiento: Tenemos una imagen normal y aplicando la máscara gradiente obtenemos la imagen gradiente. Vemos que valores superan un umbral, los volvemos a "1" y todos los demás los volvemos a "0" obteniendo una imagen binaria ("1" representa discontinuidad y "0" no). Finalmente adelgazamos los píxeles haciendo que nuestra discontinuidad sea del tamaño de 1 píxel.

<p align="center">
   <img height="325" alt="image" src="https://github.com/user-attachments/assets/7758f3da-9747-4e99-9edf-2b8968821834" />
</p>

Tipos de Máscara Gradiente: Relación inmunidad ante el ruido, coste computacional y precisión de la localización. Cuanto mayor es el tamaño menor es la inmunidad ante el ruido y la precisión, pero mayor es el coste. Por otro lado, por convolución podremos obtener una máscara que suavice y a la vez detecte discontinuidades.

- Diferencia: Poco coste computacional pero sensible al ruido.

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/b9d38a8c-f339-4ae6-b30c-74d00d4b0e9c" />
</p>

- Operador de PreWitt: Mayor coste computacional pero más inmune al ruido.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/38a007d5-378b-4e5e-a501-c57670f29f68" />
</p>

- Operador de Sobel

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/4b17c02f-d556-475b-afe4-affcbc25ff23" />
</p>

- Operador de Frei-Chen

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/5da56f52-2131-4e89-9281-42125395147e" />
</p>

- Suavizar y encontrar Discontinuidades: Existen 2, con media y con gausiana (DroG). DroG (Diferencia de Gauusianas) es separable

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/91b5d66b-bd9e-4dd3-ae0a-ee01c75986af" />
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/94e838e0-4aad-44fc-b71d-c278b7ad4bfb" />
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/9d1fd656-2942-4b3f-87e8-760d28b44a03" />
</p>

Adelgazamiento: Me sitúo en un píxel y miro la dirección del vector gradiente en ese punto. Si el módulo de su vector gradiente es menor que alguno de sus dos vecinos en la dirección del gradiente, lo ponemos a "0". Solo detecta un píxel por borde (no hay problema de múltiple respuesta)

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/7139977e-9203-4a7e-a617-0cdb41875851" />
</p>

#### 3.2.14.4. Laplaciana
Prácticamente igual que lo anterior, pero utilizando la segunda derivada en vez de la primera. No es un vector así que no obtendremos información acerca de la dirección del contorno. Extremadamente sensible al ruido. Al ser la segunda derivada, se necesita un algoritmo que detecte los pasos por 0.

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/5e5c4d8f-8aea-4ad1-b457-242ad8c48796" />
</p>

Tipos de Máscara:
- 4 vecinos

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/252ec46b-a14f-4464-9add-f603113b754d" />
</p>

- 8 Vecinos

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/7d6ada0d-ba72-4113-8e0e-920d686647ae" /></p>
</p>

Como es muy sensible al ruido, se suavizaa y se encuentran discontinuidades mediante el laplaciano de la gaussiana (LoG):

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/0b3e0998-6ce7-4409-8d58-70fecfd32390" />
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/857c2349-9d65-491f-aff7-adfbf2426c39" />
</p>

LoG no es separable y es costoso computacionalmente. Debido a eso existe una aproximación restando 2 gaussianas (DoG). El ratio $\sigma_1 / \sigma_2 = 1.6$ es la mejor aproximación del LoG.

<p align="center">
   <img width="328" height="256" alt="image" src="https://github.com/user-attachments/assets/8bac5495-42fc-4585-b556-60ec9d5d4d19" />
</p>

Dominio Frecuencial:

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/62d7bdff-9df2-4d13-b0bb-1a919651eb8c" />
</p>


#### 3.2.14.5. Algoritmo de Canny
El algoritmo completo sigue estos 3 pasos:

- Cálculo del gradiente (intensidad y dirección): Se calcula el gradiente usando DroG (suavizando y derivando). 
- Supresión de no-máximos: Se adelgaza utilizando la dirección del gradiente (como se ha explicado anteriormente).
- Umbralización con histéresis: Se utiliza histéresis ya que queremos los puntos cuyo gradiente sea máximo pero prevenir la desconexión del contorno. Los bordes que superan el umbral fuerte, se mantienen. Los bordes que están entre ambos umbrales pero están conectados a píxeles fuertes, se mantienen. Los píxeles que están entre los dos umbrales pero no se conectan a píxeles fuertes, se eliminan. Los píxeles menores al umbral menor, se eliminan.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/b5378117-f031-4963-8889-063953138641" />
</p>


# [Bibliografía](https://github.com/user-attachments/files/25095445/Tema.5.pdf)

### Profundización: seleccionar preprocesamiento en función de la tarea

Un pipeline no debería aplicar automáticamente `GaussianBlur → Canny → morphology` porque esa secuencia aparezca en tutoriales. Cada operación introduce un modelo implícito.

**Suavizado.** Gaussian supone que conviene promediar linealmente vecinos ponderados por distancia. Median supone que el valor central estadístico del vecindario es robusto frente a impulsos. Bilateral añade una ponderación fotométrica para no mezclar tanto a través de discontinuidades. Si el objetivo final son esquinas subpíxel, un blur excesivo reduce precisión; si el objetivo es una máscara de color ruidosa, puede ser útil trabajar sobre canales concretos antes de umbralizar.

**CLAHE.** La ecualización adaptativa limitada puede recuperar contraste local en zonas oscuras, pero también cambia la relación fotométrica entre frames. Para matching de descriptores puede ayudar en algunas escenas; para métodos directos que asumen constancia de brillo puede perjudicar. La wiki separará “mejorar visualmente” de “mejorar la medida”.

**Canny y escala.** Un borde de un píxel de ruido puede generar gran gradiente. El suavizado previo define qué escalas sobreviven. La histéresis conecta respuestas débiles a bordes fuertes y por eso dos umbrales no tienen el mismo papel. En el futuro ejemplo se mostrarán las cuatro etapas y no solo la salida final.

**Transformaciones y máscaras.** Cuando una imagen RGB se rota con interpolación bilineal, crear intensidades intermedias tiene sentido. Si se rota una máscara cuyas etiquetas son 0,1,2, una interpolación bilineal puede crear 0.3,1.6..., que no son clases. Para datos discretos se usa nearest. Para mapas de profundidad, interpolar a través de discontinuidades también puede fabricar superficies inexistentes; debe elegirse una política específica.

**Orden de operaciones.** Resize antes de blur no equivale a blur antes de resize; umbralizar antes de corregir iluminación no equivale al orden contrario; una morfología antes de medir área cambia el área. La segunda pasada incluirá comparaciones de orden para hacer visibles estas dependencias.

| Objetivo | Riesgo principal | Decisión que se documentará |
|---|---|---|
| reducir ruido impulsivo | borrar bordes con media | mediana y tamaño de kernel |
| obtener gradientes | amplificar ruido | sigma/tipo de derivada |
| segmentar color | iluminación variable | espacio de color/normalización |
| reducir resolución | aliasing | prefiltrado e `INTER_AREA` |
| transformar etiquetas | inventar clases | `INTER_NEAREST` |


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **ruido, filtrado, realce, bordes y transformaciones**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. partir de una misma imagen limpia y generar ruido gaussiano, impulsivo y dependiente de señal con semilla reproducible;
2. comparar media, Gaussian, mediana y bilateral variando parámetros en unidades explícitas;
3. calcular Sobel/Scharr/Laplacian conservando signo y mostrar magnitud/orientación del gradiente;
4. descomponer Canny en etapas y comparar con la llamada integrada;
5. mostrar ecualización global, CLAHE y sus riesgos sobre ruido;
6. aplicar resize/affine/perspective con varias interpolaciones y demostrar por qué una máscara de etiquetas requiere nearest-neighbor.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- tabla visual ruido→filtro;
- mapas de gradiente X/Y, magnitud y orientación;
- etapas de Canny;
- histogramas antes/después de realce;
- comparación de interpolaciones en imagen y máscara.

**Criterios de validación:**
- calcular una métrica cuantitativa cuando exista imagen de referencia (PSNR/SSIM solo como apoyo, no como verdad perceptual);
- conservar tipos de dato adecuados durante derivadas.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="4-segmentacion-representacion"></a>

# 4. Segmentación, regiones, representación y morfología

Segmentar significa asignar píxeles a regiones coherentes según un criterio. El criterio puede apoyarse en intensidad, color, frontera, textura, conectividad o modelos más complejos. Una máscara no es todavía una descripción del objeto: después pueden extraerse componentes, contornos, momentos, esqueletos y otras características.

### Bibliografía y enlaces de interés

- [OpenCV Miscellaneous Image Transformations](https://docs.opencv.org/4.x/d7/d1b/group__imgproc__misc.html) — umbralización y operaciones relacionadas.
- [OpenCV Structural Analysis and Shape Descriptors](https://docs.opencv.org/4.x/d3/dc0/group__imgproc__shape.html) — contornos, momentos, componentes y forma.
- [Digital Image Processing — Gonzalez & Woods](https://www.pearson.com/en-us/subject-catalog/p/digital-image-processing/P200000003224) — segmentación, representación y morfología.
- [Apuntes históricos: Tema 6](https://github.com/user-attachments/files/25095730/Tema.6.pdf) — segmentación.
- [Apuntes históricos: Tema 7](https://github.com/user-attachments/files/25096269/Tema.7.pdf) — representación y descripción.

<a id="4-1-segmentacion"></a>

## 4.1. Segmentación por frontera, umbral y regiones


### 4.1.1. Umbral global, Otsu y adaptación local

Un umbral global funciona cuando clases relevantes quedan separadas de forma razonable en la distribución de intensidad. Otsu selecciona un umbral que maximiza separación interclase bajo un modelo implícito de histograma; no resuelve por sí mismo sombras, gradientes de iluminación ni fondos multimodales. El umbral adaptativo calcula decisiones locales y puede manejar iluminación no uniforme, pero introduce una nueva escala: el tamaño de vecindario.

### 4.1.2. Fronteras y Hough

Un mapa de bordes detecta discontinuidades, no objetos. La transformada de Hough acumula evidencia de primitivas paramétricas como líneas/círculos; su robustez depende de la calidad del borde y de la discretización del espacio de parámetros.

### 4.1.3. Regiones y conectividad

Crecimiento de regiones, split-and-merge, k-means sobre características o superpíxeles explotan homogeneidad espacial/feature. La conectividad 4/8 cambia la topología de componentes. En una tubería real conviene separar segmentación (criterio de pertenencia) de etiquetado de componentes (organización de la máscara resultante).

### 4.1.4. Watershed y marcadores

Watershed interpreta un relieve y expande cuencas desde mínimos/marcadores. Es útil para separar objetos en contacto cuando existen seeds fiables, pero sobresegmenta si se aplica directamente a una señal ruidosa. Una práctica didáctica debe mostrar la versión sin marcadores y la guiada para entender la diferencia.


### 4.1.11. Segmentación
#### 4.1.11.1. Explicación

Proceso el cual divide una imagen en regiones cuyos píxeles poseen atributos similares. Nos encontramos ya en el nivel medio del procesamiento de imagenes.

<p align="center">
   <img height="325" alt="image" src="https://github.com/user-attachments/assets/8d66eea6-d538-4b0a-8d90-a7250149156a" />
</p>

### 4.1.12. Técnicas de Segmentación
#### 4.1.12.1. Basadas en Frontera
##### 4.1.12.1.1. Seguimiento de Contornos
Seleccionamos un punto arbitrario de la frontera.

Incorporamos pixeles a los puntos anteriores: El siguiente píxel tiene que cumplir 3 condiciones de similitud con el píxel anterior.7

- Conectividad: nivel de gris similar (que la resta sea menor a un umbral).

- Vector gradiente: magnitud y dirección similar (que la resta sea menor a un umbral).

Veremos si a 45º, 90º y 135º respecto a la dirección del vector gradiente, el píxel cumple las condiciones de similitud.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/761e3bb1-3834-4386-bf5d-3ddd1ace5167" />
</p>

Selección del siguiente punto: Entre los candidatos anteriores se selecciona aquél con el gradiente máximo. Si no hay candidatos, se salta a un píxel más alejado. Finalmente volveremos al paso anterior para obtener el
siguiente píxel.

Si se vuelve al punto inicial o si no se consiguen incorporar nuevos píxeles, se termina el proceso.

##### 4.1.12.1.2. Transformada de Hough
Útil para obtener rectas y círculos de la imagen.

- Rectas: Sabemos que la ecuación de la recta es la siguiente:
```math
y = a * x + b
```
Queremos saber cuales son los valores de "a" y "b" de nuestra recta teniendo varios píxeles. Para ello pasaremos cada píxel al espacio de Hough:
```math
b = -a *x + y
```
Esto hace que cada píxel (x, y) sea una recta en el espacio de Hough. Si varios pixeles pertenecen a la misma recta, las rectas equivalentes en el espacio de Hough cortarán en un punto (a, b).

Lo único malo de esta técnica es que las rectas perpendiculares hacen que "a" tienda a infinito. Por eso se utilizan coordenadas polares.
```math
\rho = x * cos(\theta) + y * sin(\theta).
```
Ahora, cada punto será representado por una sinusoide en el espacio de Hough. Si varias sinusoides cortan en un mismo punto pertenecen a la misma recta.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/387af1b6-ed50-4aec-9e0d-cfcc5697db6b" />
</p>

- Círculos: Sabemos que la ecuación de un círculo es el siguiente:
```math
r^2 = (x-a)^2 + (y-b)^2
```
Sabiendo el radio de nuestra circunferencia, cada píxel representa un círculo en el espacio de Hough. Todos los círculos que son representados por píxeles pertenecientes a un mismo círculo cortarán en el mismo punto en el espacio de Hough.

- Generalizada: Necesitaremos un prototipo el cual queremos encontrar dentro de una imagen. Crearemos una tabla de parámetros que nos ayude a buscar nuestro prototipo en la imagen. 

Esta tabla representa la dirección del contorno del prototipo con la distancia desde ese punto de contorno al centroide y el ángulo que hace la tangente del contorno con la recta del punto al centroide. 

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/86dd598d-2427-49a4-95a7-3d6e10f42846" />
</p>

Sabiendo las discontinuidades de nuestra imagen iremos aplicando la tabla a cada píxel y calculando donde estarían los centroides. Si todos los posibles centroides coinciden en el mismo punto, ese contorno es igual al prototipo.


#### 4.1.12.2. Mediante Umbralización
Conseguir uno o varios umbrales (niveles de grises) que nos permitan clasificar los píxeles en regiones.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/1d469086-e2a6-47a2-b7bc-cf78c11f8d95" />
</p>

##### 4.1.12.2.1. Global Básica
Estimamos un umbral, aplicamos la LUT y calculamos la media de los niveles de grises. Esta será el nuevo umbral. Será un proceso iterativo.

##### 4.1.12.2.2. Global Óptima (OTSU)
Utilizaremos el histograma como dos funciones de densidad de probabilidad y asumiremos que estas son gaussianas. Determino un umbral arbitrariamente y calculo la desviación típica y la media de ambas gaussianas Intento maximizar lo siguiente.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/7820b8ae-b01b-4ebc-af7b-5ba2acfb4179" />
</p>

##### 4.1.12.2.3. Adaptativa Básica
Divido la imagen en subimagenes y les aplico a cada una el método de umbralización global básico.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/0b03465d-44e1-4061-a188-348defa34a99" />
</p>

##### 4.1.12.2.4. Adaptativa Estadística
Calcula el umbral de un entorno de vecindad mediante la media, la mediana o la media gaussiana. El entorno de vecindad depende del tamaño de la imagen: $2*\frac{tamaño}{16} + 1$ . Se emplea un factor de sensibilidad entre “0” y “1” para determinar cuándo un píxel se debe asignar al fondo o al objeto.

##### 4.1.12.2.5. Basada en Frontera
Se utilizará tanto el gradiente como la laplaciana. Delimitaremos cuando empieza y cuando acaba un objeto observando sus bordes. Desde que se encuentra el primer borde hasta que se encuentra el final, será el objeto.

Para que se considere primer borde, el valor absoluto del gradiente deberá ser mayor que un umbral y la laplaciana pasar de negativo a positivo o viceversa.

Para que se considere último borde, el valor absoluto del gradiente deberá ser mayor que un umbral y la laplaciana cambiará de signos de forma contraria a como lo hizo en el primer borde. 

<p align="center">
   <img height="325" alt="image" src="https://github.com/user-attachments/assets/f594a0d5-9fb8-4fde-b496-9413df1cd72c" />
</p>

##### 4.1.12.2.6. Conexión de Regiones
En un principio tendremos una imagen binarizada (el fondo será "0" y los objetos serán "1"). Se irán mirando los píxeles de arriba debajo de izquierda a derecha. De cada píxel "p" se mirará su vecino superior "a" y el de la izquierda "z". 

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/6a9a5613-0f3a-40f5-9a48-5fea50967e32" />
</p>

- Si "a" y "z" son "0", entonces, se le asigna una etiqueta nueva a "p"

- Si "a" o "z" es "1", entonces, se le asigna su etiqueta a "p"

- Si "a" y "z" son "1" y ambos tienen la misma etiqueta, entonces, se le asigna su etiqueta a "p"

- Si "a" y "z" son "1", pero no tienen la misma etiqueta, entonces, se le asigna a "p" una de las etiquetas y se igualan las etiquetas de "z" y "a".

#### 4.1.12.3. Basadas en Regiones
##### 4.1.12.3.1. Crecimiento de Regiones
Se elige una semilla en la imagen y si sus vecinos cumplen unas propiedades de similitud (nivel de gris parecido), se agrupan.

##### 4.1.12.3.2. División y Fusión de Regiones
Dividimos la imagen en cuatro cuadrantes si hay algún píxel de esa región que no sea muy parecido al resto (que no cumpla una inecuación estadística). Si uniendo dos regiones cercanas, estas cumplen la inecuación, se fusionarán.

Volveremos al primer paso hasta que no sea posible ni fusionar ni dividir. La inecuación estadística puede ser: $\abs{z_j - \mu_j} \le 2 * \sigma_i$ siendo " $z_j$ " el nivel de gris del píxel "j", " $\mu_i$ " la media de la región y " $\sigma_i$ " la desviación típica de la región.

##### 4.1.12.3.3. Algoritmo de las K-Medias
- Se especifica el valor inicial del vector de medias "m", llamados semillas (por defecto al azar) (estas semillas son niveles de grises para imagenes sin color).

- Cada píxel se agrupa al conjunto con el valor más cercano.

- Se detiene si no se ha cambiado ninguna asignación con respecto a la iteración previa.

- Se actualizan las semillas a un nuevo nivel de gris.

##### 4.1.12.3.4. Agrupación en SuperPíxeles

Los píxeles son tan pequeños que no tienen tanto significado a nivel de observación. Si los agrupamos en superpíxeles disminuiremos el coste computacional.

Se eligen "N" superpíxeles y se divide la imagen en "N" cuadrados de tamaños iguales $(S \times S)$ . Los centros de cada cuadrado serán los
centros de los superpíxeles. A cada píxel de la imagen se calculará su distancia (tanto de color como espacial) a cada uno de los centros de los superpíxeles).

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/930ef7e2-d4ed-49d6-8f72-d217e5c31605" />
</p>

"m" es un parámetro de compactación. Cada píxel se unirá con el superpixel cuya distancia al centro sea menor. Finalmente se recalculan los nuevos centros de los superpíxeles, se le da un color medio y se realiza un proceso iterativo con los nuevos centros. Cuando el color no varía mucho, se termina el proceso iterativo.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/b7008599-70a0-4830-bfc3-55ee2b63def1" />
</p>

#### 4.1.12.4. Regiones de Interés
En vez de procesar toda la imagen podremos procesar solo una región. Pueden tener cualquier forma (línea, círculo, rectángulo…)

- ROI absoluta: Misma posición y orientación dentro de la imagen. Es útil cuando los objetos a procesar no cambian su posición de forma significativa.

- ROI relativa: La posición se define respecto a un sistema de referencia variable (un píxel de la imagen).

# [Bibliografía](https://github.com/user-attachments/files/25095730/Tema.6.pdf)

### Profundización: cómo evaluar una segmentación clásica

Una segmentación visualmente convincente puede fallar sistemáticamente en pequeñas regiones importantes. Cuando exista ground truth, se utilizarán métricas de intersección/unión (IoU), precision/recall por clase o error de frontera. Para objetos pequeños, una métrica global dominada por el fondo puede ser engañosa.

#### Umbral y distribución

Antes de mover un slider de threshold conviene mirar histograma y muestras por región. Si las distribuciones de fondo/objeto se solapan fuertemente, ningún umbral escalar resolverá el problema. Puede ser necesario cambiar iluminación, espacio de color, incorporar textura o usar un modelo distinto.

#### Otsu y supuestos

Otsu es especialmente interpretable cuando el histograma puede aproximarse con dos grupos. En una escena multimodal, el umbral óptimo según varianza interclase puede separar clases que no corresponden al objeto de interés. La práctica incluirá un caso donde Otsu funciona y otro donde su objetivo estadístico no coincide con el semántico.

#### Contornos y jerarquía

`findContours` puede devolver jerarquía padre/hijo. Un anillo tiene un contorno exterior y un hueco interior; ignorar jerarquía puede alterar área/topología. Los modos `RETR_EXTERNAL`, `RETR_LIST`, `RETR_CCOMP` y `RETR_TREE` responden a necesidades diferentes. La representación elegida debe corresponder a si los huecos forman parte de la descripción.

#### Hough y parametrización

En líneas, la forma normal $\rho=x\cos\theta+y\sin\theta$ evita pendiente infinita. La resolución de $\rho$/$\theta$ fija precisión y coste del acumulador. En Hough probabilístico aparecen longitud mínima y gap máximo; esos parámetros deben relacionarse con la escala del objeto, no copiarse de un ejemplo.

#### Segmentación temporal

En vídeo, una máscara puede parpadear incluso con escena casi constante. Antes de aplicar filtros temporales se investigará si la variación procede de autoexposición, ruido, compresión o umbral demasiado sensible. La coherencia temporal es un criterio distinto de la calidad por frame.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **segmentación clásica**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. construir una escena con iluminación uniforme y otra con gradiente/sombras;
2. comparar umbral manual, Otsu y umbral adaptativo sin cambiar el resto de la tubería;
3. etiquetar componentes con conectividad 4 y 8 y mostrar cuándo cambia el resultado;
4. extraer bordes y detectar líneas/círculos con Hough justificando resolución del acumulador;
5. demostrar crecimiento de regiones/watershed con marcadores y un caso de sobresegmentación;
6. incluir un ejemplo en HSV o Lab para mostrar que elegir representación puede simplificar la segmentación.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.
- **Escenario opcional de Gazebo/ROS 2:** se podrá usar únicamente como generador/transporte de datos. La wiki explicará la percepción, no ROS 2.

**Recursos visuales que deberá generar:**
- máscaras comparables sobre la misma escena;
- imagen coloreada por componente;
- acumulador o visualización de Hough;
- resultado de watershed con fronteras y marcadores.

**Criterios de validación:**
- separar parámetros de adquisición de parámetros de segmentación;
- usar ground truth simple o métricas de región cuando el ejemplo lo permita.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="4-2-representacion"></a>

## 4.2. Representación, descriptores de forma, textura y morfología


### 4.2.1. Contorno frente a región

Una región puede describirse por su frontera o por todos sus píxeles. Perímetro, área, convexidad, bounding boxes, ejes principales y momentos responden a propiedades distintas. Elegir un descriptor debe seguir a la pregunta: orientación, compacidad, invariancia, textura o topología.

### 4.2.2. Momentos e invariancia

Los momentos geométricos resumen distribución espacial; el centroide se obtiene de momentos de primer orden y combinaciones normalizadas pueden reducir dependencia de escala/traslación. Los momentos de Hu construyen invariantes teóricos frente a rotación/escala/traslación, pero son sensibles a ruido de contorno y discretización.

### 4.2.3. Morfología como álgebra de conjuntos

Erosión y dilatación dependen de un elemento estructurante. Opening y closing combinan ambas y permiten eliminar estructuras pequeñas o cerrar huecos a una escala definida por el kernel. El resultado no debe interpretarse solo como “limpieza”: modifica la geometría que luego se mide.

### 4.2.4. Esqueleto y topología

El esqueleto busca una representación medial más compacta que preserve estructura. Adelgazamiento y poda deben tratarse con cuidado porque pequeñas irregularidades generan ramas espurias. La conectividad y el algoritmo de thinning determinan qué propiedades topológicas se conservan.

### 4.2.5. Textura

Una textura puede describirse mediante estadísticas de intensidad, relaciones espaciales (por ejemplo matrices de coocurrencia) o contenido frecuencial. La escala importa: un patrón que parece textura a una resolución puede convertirse en objetos individuales a otra.


### 4.2.11. Descriptores
#### 4.2.11.1. Explicación

Tras segmentar el objeto, queremos saber qué tipo de objeto es, (una “A”, una “B”, una cometa, un coche, el cielo…). Cada objeto tiene unas características propias llamadas descriptores, estos se guardarán en una tabla. Una vez segmentado el objeto deberemos calcular sus descriptores y compararlos con los de la tabla para saber qué tipo de objeto es.

<p align="center">
   <img height="325" alt="image" src="https://github.com/user-attachments/assets/db5306f0-a5ed-42f0-9620-809d3b5a8131" />
</p>

Estos descriptores deben ser invariantes al tamaño, orientación y posición.

### 4.2.12. Esquemas de Representación
#### 4.2.12.1. Código Cadena
Empezando en un punto de la frontera del objeto, empezamos a escribir números dependiendo de donde esté el siguiente píxel de la frontera.

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/2b3fb718-de6a-4165-9426-843f8b4ce3fe" />
</p>

Como el contorno puede ser muy variable y muy grande, se realiza un muestreo del mismo.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/bddada5a-030b-400a-a90c-98af2a74142d" />
</p>

Como el código depende de cuál es el primer punto elegido del contorno, este código irá girando hasta elegir el código de menor módulo

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/7d6dd805-b0b0-40a1-9813-121e1ec4983e" />
</p>

Como el código depende de la orientación del objeto, cada número del código serán el número de pasos en sentido antihorario de ese número al siguiente.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/22b5f5ed-2d82-4c56-ac17-691e1239dd46" />
</p>

#### 4.2.12.2. Aproximación Poligonal
##### 4.2.12.2.1. Perímetro Mínimo
Los posibles descriptores pueden ser el número de segmentos, el cociente entre el segmento mayor y el menor...

Se obtienen todos los puntos equina del objeto. Los puntos dependerán del tamaño de la rejilla utilizada. Los convexos pertenecen a la frontera del objeto y los cóncavos están fuera. Se realizarán los siguientes pasos.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/df5eb118-808e-4581-9a9a-5fc23d1d2634" />
</p>

##### 4.2.12.2.2. Fusión de Puntos
Coges 3 puntos, creas una recta aproximada por mínimos cuadrados. Si el error desde cada punto a la recta es menor a un umbral, se añade otro punto y se realiza lo mismo. En el momento en el que el error de algún punto supere el umbral, se coge ese punto y se empieza otra vez a realizar otra línea recta con los 2 puntos siguientes. 

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/8f4c729a-ab41-4a94-af18-3710daf0aaef" />
</p>

##### 4.2.12.2.3. División de Segmentos

De una frontera se obtienen 2 puntos, el más alejado del centroide y el más alejado de ese primer punto. Tanto por arriba como por abajo se mide la distancia de los píxeles de la frontera a la recta. Si el máximo de esas distancias supera un umbral, se considerará un punto del polígono. Así se hará hasta que ninguna de las distancias medidas respecto a las rectas del polígono supere el umbral.

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/c4bd1342-f8f7-4063-be3f-848137d7ad3c" />
</p>

##### 4.2.12.2.4. División y Fusión
Se aproxima el contorno mediante el método de división de segmentos y reajusta esos segmentos mediante la fusión de los puntos que dieron origen en el proceso de división.

#### 4.2.12.3. Signatura
Desde el centroide de la figura calculamos la distancia al punto más alejado. Iremos avanzando punto a punto e iremos calculando las distancias al centroide dependiendo del ángulo que formen desde la distancia inicial. La función se dividirá entre el valor máximo (con el fin de que sea independiente del tamaño).

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/19567464-1c70-440d-b3cc-33a879466906" />
</p>

Problema: Si la figura tiene muchas concavidades la función puede estar multivaluada. Por ello utilizaremos el cerco convexo.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/c6ef9681-2fd3-45a8-97ce-569a18a75dfa" />
</p>

#### 4.2.12.4. Esqueleto de una Región
##### 4.2.12.4.1. MAT (Medial Axis Transformation)
A todos los pixeles que forman la figura se le calcula la distancia mínima a cada píxel de la frontera. Si un píxel tiene la misma distancia a 2 píxeles diferentes de la frontera y esta es la distancia mínima, el píxel pertenece al esqueleto de la región.

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/769ba80d-2d18-45b7-b5fc-d7947116f419" />
</p>

##### 4.2.12.4.2. Algoritmo de Zhan y Suen
Utilizando una imagen binarizada, a cada píxel de la región se realizan 2 test sobre cada píxel que se encuentre a "1".

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/0de1d335-7ed3-44f3-8777-4d9914f408f7" />
</p>

Los tests son los siguientes:
- N(pi): Numero de pixeles con valor "1" en los 8 vecinos
- S(pi): Yendo en orden, numero de transiciones 0, entonces, 1.

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/12423bdf-793f-414b-98b0-93d0a9cce812" />
</p>

### 4.2.13. Descriptores de Frontera
#### 4.2.13.1. Simples
- Perímetro: utilizando el código cadena, se puede aproximar el perímetro. Si utilizamos 8 vecinos en el código cadena, los diagonales cuentan $\sqrt{2}$ .

- Diámetro: La distancia máxima de entre dos puntos del contorno. Para ello hay que calcular la distancia de cada pixel con todos los demás.

- Excentricidad: El eje menor es aquel perpendicular al mayor. El cociente entre el menor y el mayor es la excentricidad.

#### 4.2.13.2. Número de Contorno
Es exactamente igual que el código cadena explicado anteriormente. Para saber como de grande será la rejilla a utilizar (para utilizar más o menos dígitos en el código cadena) se utilizará aquella rejilla que haga que la excentricidad de la nueva figura sea aproximada a la de la figura original. El orden de la rejilla se calcula multiplicando por dos la suma de filas y columnas de la rejilla

<p align="center">
   <img height="425" alt="image" src="https://github.com/user-attachments/assets/7a792f0d-9076-43d8-bafd-b3b1f1c60331" />
</p>

#### 4.2.13.3. Descriptores de Fourier
Cada punto del contorno se puede considerar como un numero imaginario.

<p align="center">
   <img height="425" alt="image" src="https://github.com/user-attachments/assets/9262b23a-5b80-46cc-b1fb-93bad4725f75" />
</p>

El valor de "N/P" que haga que la figura se asemeje bastante a la original será el descriptor.

Teniendo la distancia de todos los puntos respecto al centroide del objeto, calculamos la media y hacemos un círculo cuyo radio sea esa distancia. Todo lo que salga de ese círculo y entre es debido a las altas frecuencias. Viendo la transformada de Fourier se pueden ver. Un descriptor pueden ser los módulos de los "n" primeros armónicos de la señal.

#### 4.2.13.4. Momentos Estadísticos
Utilizando la signatura, dividimos cada distancia entre la suma de todas las distancias para hacer una función de densidad de probabilidad. Hacemos que la signatura, en vez de depender del ángulo, dependa del número de píxel (i = 0, 1, 2, … , k). Si " $v_i$ " es la distancia del
píxel "i" del contorno, los descriptores que se pueden obtener son los momentos " $\mu_n$ "

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/df7484f0-e92e-40ad-896c-54cf6253702c" />
</p>

### 4.2.14. Descriptores de Región
#### 4.2.14.1. Simples

- Área: Número de píxeles de la región.

- Compactación: $\frac{perímetro^2}{Área}$

- Estadísticos Básicos: Nivel de gris medio, mediana, máximo y mínimo, número de píxeles por encima y por debajo de la media...

#### 4.2.14.2. Momentos Estadísticos
Seguir los siguientes pasos:

<p align="center">
   <img height="450" alt="image" src="https://github.com/user-attachments/assets/a4146339-0987-4dce-acff-bbe7fbc086e8" />
</p>

#### 4.2.14.3. Descriptores Topológicos
Son todas las propiedades que no se ven afectadas por deformaciones de la región. Por ejemplo, el número de Euler, siendo este la resta entre el número de regiones conectadas menos el número de huecos.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/2b7b5d3d-bc5f-451d-9ac7-df671c3fb481" />
</p>

#### 4.2.14.4. Transformada de Hotelling

- Tenemos todos los puntos de la región.

<p align="center">
   <img height="30" alt="image" src="https://github.com/user-attachments/assets/6a9cfb83-de74-4f6e-b4d3-c26074e2540b" />
</p>

- Calculamos la media y se la restamos a cada punto.

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/bb4c2cc4-2d45-4f9a-a695-70b29d769b73" />
</p>

- Creamos la matriz de covarianza.

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/dd5dadd1-b2e8-4303-a5e1-1cf9561158e0" />
</p>

- Calculamos los autovalores y autovectores de dicha matriz de covarianza.

<p align="center">
   <img height="30" alt="image" src="https://github.com/user-attachments/assets/efa4735f-b785-477c-b24a-f14a852b6894" />
</p>

- La excentricidad del objeto (cociente entre autovalores) puede ser un descriptor.

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/581f8398-2ee4-4408-a0ee-a4f40ab0ea61" />
</p>

- Podremos girar el objeto para ponerlo paralelo a los ejes.

<p align="center">
   <img height="130" alt="image" src="https://github.com/user-attachments/assets/97854694-8087-40be-8f27-5c7a015cec19" />
</p>

#### 4.2.14.5. Textura
##### 4.2.14.5.1. Histograma
Siendo " $z_i$ " el valor de gris del punto $(x_i, y_i)$ , "m" la media de gris de la región y " $p(z_i)$ " el valor de la función de densidad de probabilidad hecha con el histograma:

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/cc6a6cdf-32d6-42c1-96d1-2756ab220446" />
</p>

##### 4.2.14.5.2. Posición
Se crea una matriz en la cual cada elemento " $a_{ij}$ " indica cuantos pixeles con valor de gris "i" tienen en su posición abajoderecha un píxel con valor de gris "j".

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/755aa527-a5c9-4ccb-9ad5-ca63ae5eec43" />
</p>

Con los elementos de esta matriz calcularemos la probabilidad de que un píxel de nivel de gris "i" tenga abajo-derecha un píxel de valor de gris "j".

<p align="center">
   <img height="85" alt="image" src="https://github.com/user-attachments/assets/5d7e2d04-6be8-460c-ad5f-59d465f26497" />
</p>

Con esto se pueden calcular todos los descriptores siguientes:

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/b8d727de-a61a-478b-98d6-4710c8c033f1" />
</p>

##### 4.2.14.5.3. Espectral
El espectro se puede expresar en polares por lo que:

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/4ba530e9-aa0a-4282-b4a5-164ee6032460" />
</p>

Esta función bidimensional se divide entre 2 funciones unidimensionales.

Estas funciones son módulo → ángulo y módulo → radio.

<p align="center">
   <img height="450" alt="image" src="https://github.com/user-attachments/assets/03d58df8-0ef5-465c-aaa4-480065f43dcb" />
</p>

### 4.2.15. Opeadores Morfológicos
#### 4.2.15.1. Explicación
Teniendo una imagen binarizada (en los ejemplos se verá en negro la figura) le aplicaremos una “máscara” la cual hará cosas diferentes dependiendo del método. La máscara tendrá la forma que quiera y estará compuesta por unos (negro en los ejemplos) y ceros (blancos en los
ejemplos). En los recuadros azules:

- $B_x^1 \in X$ : Si los pixeles a "1" en la máscara coinciden con los pixeles a "1" en la imagen. En erosión y en dilatación debería poner esto en vez de " $B_x$ ".

- $B_x^2 \in X^C$ : Si los pixeles a "0" en la máscara coinciden con los pixeles a "0" en la imagen.

#### 4.2.15.2. Hit or Miss
Una de las celdas de la máscara será la principal. Esta celda se pondrá sobre cada píxel de la imagen. Si todos los bits de la máscara coinciden con todos los bits de la imagen sobre los que están colocados, la celda donde se encuentra la celda principal de la máscara se marcará.

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/2bdbaceb-f4a0-4ec0-bd77-2912bcdeb3e3" />
</p>

#### 4.2.15.3. Erosión
Si en la máscara hay un bloque blanco, da igual que bloque haya en la imagen, pero si hay un bloque negro, tiene que haber un bloque negro
(tienen que coincidir todas las celdas a "1" de la máscara y de la imagen). Si cumple eso, se marcará esa celda en la nueva imagen. En la imagen derecha, han hecho algo raro con los colores (el objeto inicial y la máscara tiene en blanco los bits a 1, pero la solución tiene en negro los bits a 1).

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/bfa3ce80-4b73-4f1d-bb6d-00466a8f0a53" />
</p>

#### 4.2.15.4. Dilatación
Si al menos una celda a “1” de la máscara coincide con una celda a "1" de la imagen, se pone ese bit a "1".

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/c0be7004-d2bf-4435-949f-d3450b84b7b1" />
</p>

#### 4.2.15.5. Apertura y Cierre
La apertura es una dilatación después de una erosión y el cierre lo contrario.

<p align="center">
   <img height="475" alt="image" src="https://github.com/user-attachments/assets/a7310fa9-405d-430f-846b-d3bd7563a78f" />
</p>

### 4.2.16. Algoritmos Morfológicos
#### 4.2.16.1. Esqueleto
Se le harán "n" erosiones a la figura inicial. " $n_{máx}$ " es aquella la cual hace desaparecer la figura. A la erosión se le hace una apertura. Se resta la erosión sin apertura y la erosión con apertura. Finalmente se suma todo lo que ha quedado desde el primer "n" hasta " $n_{máx}$ ". 

Siempre se utilizará la misma máscara. 

<p align="center">
   <img height="60" alt="image" src="https://github.com/user-attachments/assets/485c2bb3-3f7c-4f6a-b30c-3b6415332b4d" />
</p>

<p align="center">
   <img height="85" alt="image" src="https://github.com/user-attachments/assets/fc1a0942-afe0-4c56-bdce-751e6e7d8185" />
</p>

Utilizando el esqueleto se pueden hacer " $n_{máx}$ " dilataciones para obtener la figura inicial.

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/1d67d462-a45f-4897-a268-fdf41626187a" />
</p>

#### 4.2.16.2. Adelgazamiento
Se utilizarán 8 máscaras y utilizando el operador "Hit or Miss", cuando alguna de las máscaras coincida completamente con la imagen, esa celda se convertirá en "0".

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/065d97b4-2f61-4cf4-b166-c59bc4566876" />
</p>

#### 4.2.16.3. Puntos Finales

A cada celda a "1" de la figura se le hace un "hit or miss" con 8 máscaras. Con que solo una de ellas acierte (solo será en caso de que sea un extremo), se mantendrá.

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/206f160e-0619-4c8e-964a-166b50ed188f" />
</p>

#### 4.2.16.4. Poda
- Creamos " $X_1$ " haciendo 3 adelgazamientos de "X" pero con las máscaras " $E^n$ ".

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/f0056bd4-1b99-4332-95c8-08bfb7baf4fe" />
</p>

- Obtenemos los puntos finales:

<p align="center">
   <img height="60" alt="image" src="https://github.com/user-attachments/assets/4ccb16af-6df7-45c2-b99c-9fd9229f7339" />
</p>

- Creamos " $X_3$ " haciendo tres dilataciones de los puntos finales con una matriz 3x3 de unos y haciendo la intersección de lo que nos ha dado con la figura inicial.

<p align="center">
   <img height="40" alt="image" src="https://github.com/user-attachments/assets/05b06155-f1b7-4ec7-8f45-2a15a0be4789" />
</p>

- Finalmente unimos " $X_3$ " y " $X_1$ "

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/9015c413-8d16-48fa-b6bd-48c24c6a1d8d" />
</p>

#### 4.2.16.5. Cerco Convexo

Haciendo operaciones “hit or miss” con las máscaras siguientes y añadiendo lo obtenido a la figura inicial. Esta operación se repetirá con una máscara hasta que la figura no varíe más. En ese momento se pasará a la siguiente máscara.

<p align="center">
   <img height="500" alt="image" src="https://github.com/user-attachments/assets/1ddc1baa-f7fc-4236-ba9f-ae9fc7702b80" />
</p>

Para mejorar el resultado se limita el crecimiento a las coordenadas máximas y mínimas de la figura inicial.

# [Bibliografía](https://github.com/user-attachments/files/25096269/Tema.7.pdf)

### Profundización: de una máscara a una descripción geométrica

#### Contorno, polígono y pérdida controlada

`approxPolyDP` simplifica un contorno con una tolerancia geométrica. Reducir puntos facilita interpretación/cómputo, pero puede borrar esquinas pequeñas. La tolerancia suele expresarse como fracción del perímetro para hacerla parcialmente escalable. La práctica medirá error de aproximación y número de vértices.

#### Convex hull y defectos de convexidad

El convex hull es la envolvente convexa mínima que contiene la región. La diferencia entre contorno y hull revela concavidades; los convexity defects pueden localizar entrantes. Esto es útil para describir formas pero muy sensible a ruido de contorno si no se ha definido una escala de simplificación.

#### PCA / Hotelling

La transformada de Hotelling/PCA aplicada a coordenadas de una región obtiene ejes principales a partir de covarianza. El primer autovector indica la dirección de mayor dispersión. En formas casi circulares los autovalores son parecidos y la orientación deja de ser estable: no tiene sentido reportar un ángulo preciso cuando la geometría no lo determina.

#### Descriptores de Fourier

Parametrizar un contorno como señal compleja y transformar sus coeficientes permite una descripción multiescala. Los coeficientes de baja frecuencia capturan forma global; truncar altas frecuencias suaviza detalle. Para lograr invariancia se normalizan traslación, escala y fase/rotación según la convención.

#### Topología

Número de componentes y huecos puede resumirse mediante característica de Euler. Operaciones morfológicas pueden cambiarla. En tareas donde los agujeros tienen significado (engranajes, letras, piezas), “limpiar” la máscara cerrando huecos puede destruir información semántica.

#### Textura frente a forma

Una región con la misma silueta puede diferenciarse por textura. Estadísticos simples (media/varianza), coocurrencia, LBP o energía espectral describen aspectos distintos. La hoja de OpenCV se limita a visión clásica; si la clasificación requiere aprendizaje complejo, se conectará con Reconocimiento de Patrones/IA en vez de convertir esta sección en una wiki de ML.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **representación, descriptores y morfología**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. partir de máscaras sintéticas con formas conocidas y calcular área, perímetro, centroide, orientación, convex hull y bounding boxes;
2. comparar cadena de contorno, aproximación poligonal y momentos ante traslación/rotación/escala;
3. aplicar erosión, dilatación, opening, closing, hit-or-miss y gradiente morfológico con kernels de varias formas;
4. generar un esqueleto/thinning y estudiar ramas espurias ante ruido;
5. comparar descriptores simples de textura en regiones con patrones diferentes.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- formas originales y contornos aproximados;
- tabla de descriptores/invariancia;
- secuencia visual de operaciones morfológicas;
- esqueleto con endpoints/branch points marcados.
- mapa o gráfico de descriptor de textura.

**Criterios de validación:**
- medir la forma antes y después de morfología para hacer visible que el preprocesado altera la geometría;
- usar la misma convención de conectividad en todo el experimento.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="5-caracteristicas"></a>

# 5. Características locales, descriptores, matching y seguimiento

Las características locales convierten una imagen densa en un conjunto de observaciones distinguibles. Un **detector** elige posiciones/escala; un **descriptor** resume su vecindario; un **matcher** propone correspondencias. Algunos algoritmos integran detector y descriptor, pero conviene mantener los papeles separados conceptualmente.

En robótica, una buena feature no solo debe ser “visible”: debe repetirse bajo cambios moderados de punto de vista, escala, iluminación y blur, permitir una descripción discriminativa y ser suficientemente barata para el presupuesto temporal.

### Bibliografía y enlaces de interés

- [OpenCV Feature Detection and Description](https://docs.opencv.org/4.x/db/d27/tutorial_py_table_of_contents_feature2d.html) — tutoriales oficiales.
- [Distinctive Image Features from Scale-Invariant Keypoints — Lowe](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf) — SIFT.
- [ORB: an efficient alternative to SIFT or SURF](https://ieeexplore.ieee.org/document/6126544) — ORB.
- [Good Features to Track — Shi & Tomasi](https://www.ri.cmu.edu/pub_files/pub3/shi_jianbo_1994_1/shi_jianbo_1994_1.pdf) — selección de esquinas para seguimiento.
- [Apuntes históricos de la hoja de Keypoints](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#5-1-caracteristicas) — el material histórico se integra directamente a continuación.

<a id="5-1-caracteristicas"></a>

## 5.1. Harris, KLT, SIFT, SURF, FAST, BRIEF, ORB y emparejamiento


### 5.1.1. Esquinas y matriz de segundo momento

Harris estudia cómo cambia una ventana al desplazarla. La matriz de segundo momento acumula productos de gradientes; sus autovalores distinguen región plana, borde y esquina. Shi–Tomasi utiliza directamente el menor autovalor como puntuación, criterio especialmente relacionado con seguimiento KLT.

### 5.1.2. Escala y orientación

Una feature útil puede aparecer con tamaño diferente al acercarse la cámara. SIFT construye un espacio de escala y localiza extremos de Difference of Gaussians; asigna orientación y construye un descriptor basado en histogramas de gradiente. SURF persigue ideas similares con aproximaciones más rápidas.

### 5.1.3. Features binarias

FAST detecta esquinas mediante un test sobre el círculo de Bresenham; BRIEF compara intensidades en pares de posiciones para producir bits. ORB combina FAST en una pirámide, orientación y una variante orientada de BRIEF, produciendo descriptores binarios comparados mediante distancia de Hamming.

### 5.1.4. Qué significa “mejor” detector

No existe un ranking universal. SIFT suele ser más robusto/discriminativo pero más costoso que ORB; FAST es detector, no descriptor; BRIEF no detecta puntos; SURF puede no estar disponible en una instalación estándar. La evaluación debe considerar repetibilidad, número/distribución de puntos, precisión geométrica, velocidad y comportamiento en el escenario objetivo.


### 5.1.11. Introducción
Los keypoints son puntos clave de la imagen (esquinas, blobs...). No solo es necesario saber donde estan (Detección) si no también describirlos (cómo es su entorno) para poder relacionarlos. Estas descripciones deberían ser invariantes.

<p align="center">
   <img height="125" alt="image" src="https://github.com/user-attachments/assets/5184d707-6eba-4c6c-beb4-637ddf9e7e26" />
</p>

En las predicciones, como cualquier predicción, tiene su matriz de confusión, es decir, existen falsos positivos (puntos detectados como keypoints que no son keypoints) y falsos negativos (puntos keypoints no detectados).

Los descriptores debern ser invariantes a la iluminación (brillo y contraste) y al punto de vista (escala, rotación, distorsión...). También deben ser eficientes.

### 5.1.12. Detector de Harris

El detector de harris es un detector de keypoints (aunque no los describe). Es simple, eficiente y robusto al ruido. Aunque es invariante a la rotación y al brillo, no lo es en cuanto a la escala.

Harris utiliza ventana "W" para saber si es una región plana (zona uniforme, al desplazar la ventana a penas cambia la intensidad), un borde (al desplazarla sobre un eje, cambia mucho la intensidad pero en el otro eje no), o una esquina (hay cambio fuerte en ambas direcciones).

<p align="center">
  <img height="250" alt="image" src="https://github.com/user-attachments/assets/e8d6fdde-6548-4b78-abb7-5089ffc588df" />
</p>

Este "error" entre al desplazar la ventana $(\Delta x, \Delta y)$ se obtiene:

<p align="center">
   <img width="782" height="177" alt="image" src="https://github.com/user-attachments/assets/a801076f-074a-417e-b9e9-83b1d93b8a56" />
</p>

Esta ecuación se puede aproximar por taylor quedando lo siguiente:

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/b94b801d-4431-450e-850e-6dd077f619fe" />
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/282d6e9e-982c-4b35-adb6-2f6a14a48f18" />
</p>

Observando la matriz "M" se puede ver si la superficie es plana, si es un borde o si es una esquina:

<p align="center">
   <img height="125" alt="image" src="https://github.com/user-attachments/assets/b861426b-da60-48f9-bbbd-2d6ea70aae6c" />
   <img height="125" alt="image" src="https://github.com/user-attachments/assets/2368f8ac-7c54-400c-b063-036ff6bb085b" />
</p>

Para facilitarlo, se puede diagonalizar "M" obteniendo:

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/f4ee7732-98a3-467f-b884-79ca464dfd04" />
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/b080b4de-8ed7-440c-84f9-1a16ecf26ecf" />
</p>

Para programarlo, es mejor utilizar una variable que 2, debido a eso:

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/83cf3335-1ea0-4c1f-ac7c-a7241fa71708" />
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/c32af12b-2213-4632-b867-86c86d9456db" />
</p>

Algebraicamente el determinante y la traza de "D" son iguales que el determinante y al traza de "M". Debido a eso:

<p align="center">
   <img height="80" alt="image" src="https://github.com/user-attachments/assets/8163112b-d344-4753-9b3a-97b0dd31db8a" />
</p>

Finalmente se realiza la supresión de "No Máximos".

Harris no tiene descriptores, debido a eso se utiliza mucho la correlación cruzada con una ventana alrededor de cada keypoint.

### 5.1.13. Operador KLT

Está diseñado para encontrar puntos que luego puendan seguirse en una imagen a la siguiente. En un video, entre 2 fotogramas cercanos, los puntos se mueven poco. 

Es parecido a Harris ya que los keypoints usados son aquellos que presentan una variación fuerte de intensidad en dos direcciones.

KLT en vez de usar la función "R", usa diréctamente los autovalores de "M" y acepta un punto si $min(\lambda_1,\lambda_2) > threshold$. Esto obliga a que las dos direcciones sean "buenas".

Usar los autovalores, en vez de usar la aproximación "R", da un mejor comportamiento bajo deformación afín.

### 5.1.14. SIFT
#### 5.1.14.1. Introducción
El algoritmo SIFT (Scale-Invariant Feature Transform) es un algoritmo de detección y descripción de características locales en imagenes.

Detecta puntos clave (keypoints) en una imagen y los describe de manera que sean invariantes a escala, rotación, cambios de iluminación y perspectiva. SIFT detecta blobs (estructuras) en múltiples escalas, no solo esquinas.

SIFT detecta puntos y los describe.

#### 5.1.14.2. Funcionamiento
1. Crea múltiples versiones suavizadas de la imagen usando filtros Gaussianos. Cada imagen tiene una $\sigma$ mayor.
```math
L(x,y,\sigma) = G(x,y,\sigma) *  I(x,y)
```
- $\sigma$: controla la escala.
- $G$: es el kernel gaussiano.
- $I$: es la imagen.

2. Cada 8 imagenes filtradas se reduce la resolución de la imagen y se vuelve a repetir formando una pirámida de escalas en la que cada octava tiene la misma resolución (mismo número de píxeles). La última imagen de una octava y la primera de la siguiente son la misma imagen pero cambiando solamente su resolución.

<p align="center">
   <img height="375" alt="image" src="https://github.com/user-attachments/assets/ef9309e9-1cfd-4ae9-b2a2-51636b6c7d9c" />
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/f2d0347e-7a9d-4f5e-a471-6e452eec17c2" />
</p>

3. Para encontrar los blobs, en vez de usar el Laplaciano (costoso), SIFT utiliza la aproximación DoG permitiendo detectar extremos (máximos y mínimos locales).
```math
DoG = L(x,y,\sigma_1) - L(x,y,\sigma_2)
```
<p align="center">
   <img height="375" alt="image" src="https://github.com/user-attachments/assets/86f0630d-667d-4815-8df9-626902444f47" />
</p>

Cada pixel se compara con 8 vecinos de la misma escala (misma imagen), 9 vecinos de la escala superior ($\sigma$ mayor) y 9 vecinos de la escala inferior ($\sigma$ menor). Total 26 vecinos. Si es extremo, es candidato a keypoint

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/36d8dbd0-f7dc-493e-87cf-a51e0813d6a1" />
</p>

3. Eliminación de puntos inestables como puntos de bajo contraste y puntos en bordes (utilizando la matriz Hessiana) mejorando la estabilidad y la robusted. Los bordes, al tener solo información en una dirección, son inestables para matching.

4. Asignar la orientación de un entorno. Para ello se emplea el gradiente local (en un entorno) obteniendo bordes, esquinas, texturas, patrones... Se crea un histograma en intervalos de 10º y en cada intervalo (bin) se suma el valor de la magnitud del gradiente (es decir, si un borde está a 15º y la magnitud del gradiente en ese pixel es de 2, se suma 2 al intervalo 10º-20º). Respecto al bin con mayor valor es el que se rota el sistema de referencia local y se calculan los descriptores relativos a dicha orientación.

5. Se toma una región alrededor del keypoint (normalmente de 16 x 16) y se divide en 4 x 4 celdas. En cada subregión se calcula un histograma de 8 orientaciones (4 x 4 x 8 = 128 dimesiones).

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/ed4994ac-43eb-4544-9809-1fa243430e3e" />
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/55981302-bef5-4fc0-ba8f-8c710c51999b" />
</p>

6. Finalmente el descriptor se normaliza para dar invarianza a la iluminación.

### 5.1.15. SURF
#### 5.1.15.1. Introducción
El algoritmo SURF (Speed-Up Robust Features) es un algoritmo de detección y descripción de características locales en imagenes.

El objetivo es lograr una alternativa más rápida que SIFT manteniendo robustez a escala y rotación.

#### 5.1.15.2. Funcionamiento
1. En lugar de unsar DoG, se usa la matriz Hessiana
```math
H =
\begin{bmatrix}
L_{xx} & L_{xy} \\
L_{xy} & L_{yy}
\end{bmatrix}
```
- $L_{xx}$ es la segunda derivada respecto a "X".
- $L_{yy}$ es la segunda derivada respecto a "Y".
- $L_{xy}$ es la derivada mixta (primero sobre uno y luego sobre otro).

El determinante del Hesiano tiene valores muy grandes cuando hay estructuras de esquina o de blob. Es muy estable matemáticamente.
```math
det(H) = L_{xx}*L_{yy} - L_{xy}^2
```
2. Como las derivadas de una Gaussiana son muy costosas, se utilizan cajas:

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/dad17718-9268-43ac-9e12-a8bfcd572e9e" />
</p>

3. Se calcula una imagen integral de la imagen actual. Para ello el valor de cada pixel será la suma de todos los pixeles de encima y de la izquerda.
```math
\begin{bmatrix}
1 & 2 & 3 & 4 \\
5 & 6 & 7 & 8 \\
9 & 10 & 11 & 12 \\
13 & 14 & 15 & 16 \\
\end{bmatrix}
``````math
\begin{bmatrix}
1 & 3 & 6 & 10 \\
6 & 14 & 24 & 36 \\
15 & 33 & 54 & 78 \\
28 & 60 & 96 & 136 \\
\end{bmatrix}
```
Esto es útil porque para saber cuanto es la suma de los pixeles de una region cuadrada cualquiera (de la imagen original), solo tienes que realizar el siguiente cálculo de la imagen integral.
```math
S_{region} = BD - AD - BI + AI
```
Esta ecuación solo se sigue si una esquina no es el (0,0). En ese caso $S_{region} = BD$
 
Por ejemplo: $1 + 2 + 3 + 5 + 6 + 7 = 24$

Por ejemplo: $6 + 7 + 10 + 11 = 54 - 6 - 15 + 1 = 34$

4. Las cajas multiplican una región por un número, por lo que se suma la región con el método de la imagen integral y se multiplica por el número dado por la caja con el fin de crear el hessiano y obtener su determinante.

5. En SIFT se reduce la imagen (pirámide Gaussiana) mientras que en SURF se mantiene la imagen original y se aumenta el tamaño del filtro (más eficiente).

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/7d23d2fb-ef9f-47de-b89c-a61a525d4236" />
</p>

6. Para conseguir la invarianza en cuanto a rotación, se calcula el "gradiente" de intensidad de dicho pixel utilizando "wavelet Harr" (diferencia entre dos regiones rectangulares).

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/04a06768-e424-4870-a6f8-5dd536e60b13" />
</p>

Esto da varios vectores "gradiente". Se elegirá la dirección dominante realizando "bins" de 60º y utilizando el módulo de dichos vectores.

7. Para obtener los descriptores se toma una región alrededor del keypoint. Se divide dicha región en 4x4 subregiones y en cada subregión se calculan los sumatorios de $d_x, d_y, |d_x|, |d_y|$. Esto da un vector de (4 x 4 x 4 = 64).

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/23042d58-26c2-4f74-b626-9ce3169fe60f" />
</p>

### 5.1.16. FAST Corner
#### 5.1.16.1. Introducción
El algoritmo FAST (Features from Accelerated Segment Test) es un algoritmo de detección de esquinas extremadamente rápido.

Es muy útil para tiempo real debido a su bajo coste computacional, su velocidad y a la posibilidad de ejecutarlo en un hardware limitado.

#### 5.1.16.2. Funcionamiento
1. Se consideran 16 pixeles alrededor de un pixel formando un círculo de radio 3.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/497e07f2-f525-43fd-9518-ac92627a1f44" />
</p>

2. Se declara un umbral.

3. Si un número "N" de píxeles conscutivos son más "brillantes" que el pixel del centro más el umbral ( $I(p) + t$ ) se considera esquina (también si son menos "brillantes" que el píxel del centro menos el umbral).

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/443bb467-8c1b-4dc2-bc10-92cddb9e3b29" />
</p>

### 5.1.17. BRIEF
#### 5.1.17.1. Introducción
El algoritmo BRIEF (Binary Robust Independent Elementary Features) es un descriptor binario el cual se crea extremadamente rápido. Es muy útil para matching.

En SURF y SIFT los descriptores son muy grandes y están hechos de flotantes. Esto es costoso, por lo que BRIEF utiliza comparaciones binarias en lugar de valores continuos.

#### 5.1.17.2. Funcionamiento
1. Selecciona una ventana alrededor del keypoint (por ejemplo de 31 x 31).

2. Si $p_i$ es el pixel "i", se hacen parejas de pixeles por toda la región. Por ejemplo: $p_1$ con $p_2$, $p_4$ con $p_5$...

3. Se compara la intensidad de cada pareja. Si $I(p_1) > I(p_2)$, entonces obtenemos un 1. En caso contrario un 0.

4. Haciendo "N" comparaciones tenemos un vector de "N" bits con el cual se puede hacer un buen matching utilizando la "Distancia Hamming".

### 5.1.18. ORB
#### 5.1.18.1. Introducción
El algoritmo ORB (Oriented FAST and Rotated BRIEF) es un algoritmo de detección y descripción de características locales en imagenes.

Combina la velocidad de FAST y BRIEF, dando invariancia de rotación a BRIEF. Da una buena aproximación a incariancia a escala y devuelve un descriptor binario eficiente.

#### 5.1.18.2. Funcionamiento
1. Utiliza FAST para detectar esquinas. Como FAST no es invariante a escala ni orientación, ORB añade mejoras.

2. ORB construye una pirámide de imagenes (va reduciendo la imagen en cada nivel). Esto lo vuelve invariante a escala.

<p align="center">
   <img width="320" height="320" alt="image" src="https://github.com/user-attachments/assets/fc2f8af3-5911-41ec-874c-5a6664bf42a6" />
</p>

3. Utiliza momentos para la orientación.

<p align="center">
   <img width="287" height="100" alt="image" src="https://github.com/user-attachments/assets/8b8870b2-5c61-47f9-9603-e65a29bcb46b" />
   <img width="287" height="100" alt="image" src="https://github.com/user-attachments/assets/90687c09-ecd8-40dd-8c63-63dfa60efbaa" />
   <img width="284" height="50" alt="image" src="https://github.com/user-attachments/assets/04932fc5-db73-494f-afec-b6bbebe2ebed" />
</p>

4. BRIEF no es invariante a la rotación, por lo que lo rota según la orientación obtenida anteriomente.

5. Cada keypoint en ORB tiene los siguientes datos: posición, escala (nivel de la pirámide), orientación, y descriptor binario de 256 bits (normalmente).

### 5.1.19. Emparejamiento
#### 5.1.19.1. Fuerza Bruta
1. Obtiene descriptores y keypoints utilizando algún método (ORB o SIFT)

2. BFMatcher (Brute Force) compara cada descriptor de una imagen con todos los descriptores de la otra imagen.

3. Los descriptores cuya distancia sea menor, serán los matches

4. Finalmente se ordenan los matches por menor distancia. Estos matches tienen los índices de los descriptores de cada imagen (que también corresponden con los índices de los keypoints de cada imagen).

#### 5.1.19.2. Fuerza Bruta KNN
Es igual al anterior pero en vez de que cada match sea entre 2 descirptores cuyas distancias sean mínimas, cada descriptor tiene 2 matches (los 2 cuyas distancias sean menores). De ambos se comprueba si su distancia es muy diferente. En el caso de que la distancia entre el más cercano y el segundo sean parecidas, ese no será un buen match.

#### 5.1.19.3. FLANN
En vez de comparar todo con todo, FLANN hace una búsqueda aproximada de vecinos (ANN: Approximate Nearest Neighbors). Es más rápido.

#### 5.1.19.4. Homografía
A parte de existir un parecido el cuanto a descriptores, los keypoints deberán estar situados geometricamente de forma parecida en ambas imagenes (ya que si en la imagen se repiten patrones en varios sitios, los descriptores pueden ser iguales). Estos keypoints deberán seguir una homografía.

RANSAC (Random Sample Consensus) hace lo siguiente:
1. Elige aleatoriamente 4 matches (mínimo necesario para homografía).
2. Calcula una homografía provisional.
3. Proyecta todos los puntos usando esa H.
4. Mide error de reproyección.
5. Cuenta cuántos puntos cumplen error < threshold.
6. Repite muchas veces.
7. Se queda con la H que tenga más inliers (matches que cumplen la homografía).

### 5.1.20. AKAZE/BRISK y alternativas modernas dentro de OpenCV

Además del material histórico, OpenCV ofrece AKAZE y BRISK. AKAZE detecta/desarrolla features en un espacio de escala no lineal; BRISK usa un patrón de muestreo binario con detección multiescala. No es necesario memorizar todos los nombres: lo importante es identificar si el descriptor es binario o vector real, qué invariancias pretende y qué métrica de matching corresponde.


### Profundización: construir features que funcionen en una secuencia real

#### Distribución espacial

Obtener 2000 puntos concentrados en una textura de una esquina de la imagen puede ser peor para geometría que 500 distribuidos. ORB-SLAM utiliza estrategias de distribución para evitar concentración. En los ejemplos se visualizará un grid/quadtree conceptual y se medirá cobertura por celdas además del número total de keypoints.

#### Repetibilidad y precisión

Un detector puede repetir una feature en dos vistas pero localizarla con error de varios píxeles; esto degrada triangulación. Otro puede detectar menos puntos pero con mejor localización. La evaluación incluirá distancia a posiciones esperadas bajo una transformación conocida.

#### SIFT y normalización del descriptor

SIFT acumula orientaciones de gradiente en celdas y normaliza el vector para reducir sensibilidad a contraste. Clipping/renormalización limita dominancia de gradientes fuertes. Su invariancia a escala/rotación es aproximada, no mágica: grandes cambios de perspectiva, blur u oclusión siguen alterando el descriptor.

#### ORB y pirámides

ORB detecta FAST en niveles de pirámide, asigna orientación mediante momentos de intensidad y aplica un BRIEF rotado/seleccionado. El parámetro `scaleFactor` controla separación entre niveles; `nlevels` el rango de escala; `edgeThreshold` evita describir puntos demasiado cerca del borde. Ajustar estos parámetros cambia no solo cantidad de puntos, sino qué escalas de escena son observables.

#### Distancia del descriptor

Para SIFT, L2 compara vectores reales; para ORB/BRIEF, Hamming cuenta bits distintos. Usar la métrica equivocada no es un pequeño ajuste: cambia el significado de proximidad. En ORB con `WTA_K>2` puede corresponder `NORM_HAMMING2`.

#### Patentes/compatibilidad histórica

SURF pertenece a `xfeatures2d`/opencv_contrib y su disponibilidad ha variado por aspectos históricos/licencia/patentes. La wiki lo explica por valor conceptual, pero no será dependencia obligatoria de los programas oficiales. SIFT está disponible en OpenCV moderno estándar.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **detectores y descriptores locales**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. cargar un par de imágenes de la misma escena con transformaciones controladas de rotación, escala, iluminación y perspectiva;
2. ejecutar Harris/Shi-Tomasi, FAST, SIFT, ORB y al menos una alternativa AKAZE/BRISK sobre entradas idénticas;
3. mostrar posición, escala y orientación cuando el algoritmo las defina;
4. medir número de keypoints, tiempo de extracción y repetibilidad aproximada bajo una homografía conocida;
5. separar explícitamente detector, descriptor y métrica de distancia;
6. demostrar que Hamming corresponde a descriptores binarios y L2 a descriptores como SIFT.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- mosaico de keypoints de cada método;
- gráfico de tiempos/número de puntos;
- visualización de orientación/escala;
- tabla de comportamiento ante rotación/escala/iluminación.

**Criterios de validación:**
- usar parámetros documentados y misma resolución para una comparación justa;
- no confundir más keypoints con mejores correspondencias.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="5-2-matching"></a>

## 5.2. Matching robusto, homografías, RANSAC y flujo óptico


### 5.2.1. Matching bruto no implica correspondencia geométrica

Un matcher encuentra descriptores próximos según una métrica. Una pareja con distancia pequeña puede seguir siendo incorrecta por patrones repetidos, simetrías u oclusiones. Cross-check obliga consistencia bidireccional; kNN + ratio test compara el mejor candidato con el segundo y rechaza matches ambiguos. Ninguna de estas reglas usa todavía geometría de cámara.

### 5.2.2. RANSAC como estimación robusta

RANSAC alterna muestreo mínimo, estimación de modelo y clasificación de inliers según un umbral. Si la probabilidad de inlier es $w$ y el modelo necesita $s$ muestras, el número de iteraciones requerido para una confianza $p$ crece aproximadamente como

```math
N = \frac{\log(1-p)}{\log(1-w^s)}.
```

El umbral debe expresarse en una magnitud relacionada con el error del modelo; un umbral enorme convierte outliers en inliers y uno demasiado pequeño rechaza medidas correctas.

### 5.2.3. Homografía frente a matriz fundamental

Una homografía es apropiada para escena planar/rotación pura. Para una escena general observada desde centros distintos, la matriz fundamental modela la restricción epipolar. Elegir una homografía solo porque `findHomography` devuelve un resultado puede ocultar paralaje y producir alineamientos localmente incorrectos.

### 5.2.4. Flujo óptico

El flujo óptico estima movimiento aparente entre frames. Lucas–Kanade linealiza la constancia de brillo en un vecindario; necesita textura suficiente y desplazamientos pequeños, por lo que las pirámides permiten manejar movimientos mayores. Forward–backward checking ayuda a detectar tracks inconsistentes. El flujo no es directamente velocidad 3D: mezcla movimiento de cámara, escena y profundidad.


### Profundización: separar similitud de descriptor y consistencia geométrica

Un buen sistema de matching suele encadenar varios filtros con razones diferentes:

1. **distancia de descriptor:** apariencia local parecida;
2. **ratio test/cross-check:** reduce ambigüedad entre candidatos;
3. **modelo geométrico robusto:** exige que muchas parejas compartan una misma transformación;
4. **validaciones específicas:** cheirality, reproyección, dirección temporal, distribución espacial.

Cada etapa debe conservar estadísticas; si el sistema termina con 20 inliers, es importante saber si partió de 30 matches excelentes o de 5000 matches ruidosos.

#### FLANN y búsqueda aproximada

FLANN acelera búsqueda en grandes conjuntos mediante índices aproximados. Para descriptores reales suele utilizar estructuras tipo KD-tree; para binarios se requieren configuraciones compatibles (LSH). Convertir ORB a float únicamente para usar un matcher pensado para SIFT cambia el espacio métrico y no es una solución correcta por defecto.

#### RANSAC, MAGSAC/USAC y variantes

OpenCV moderno incluye opciones robustas adicionales dentro de USAC en varias funciones. La teoría base seguirá siendo RANSAC porque permite entender muestreo/inliers; en la segunda pasada se podrá comparar con variantes modernas sin ocultar qué criterio optimizan.

#### Homografía simétrica

Para stitching/planos se puede medir error de transferencia en ambas direcciones. Una homografía degenerada puede mandar puntos cerca del infinito. Además de contar inliers se comprobará condición, área del polígono proyectado y si el warp es físicamente plausible.

#### Flujo óptico y aperture problem

En un borde recto solo se observa bien la componente perpendicular al borde; el movimiento a lo largo del borde queda ambiguo. Las esquinas proporcionan gradientes en direcciones múltiples y por ello son “good features to track”. La matriz de segundo momento conecta matemáticamente Harris/Shi–Tomasi con el condicionamiento de Lucas–Kanade.

#### Tracks como entidad

Para vídeo no basta con parejas frame a frame: conviene asignar ID a cada track, edad, error y estado. Esta estructura será útil después en odometría/SLAM, pero el ejemplo de OpenCV se limitará a seguimiento y calidad de medida.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **matching robusto y seguimiento temporal**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. extraer features de dos vistas y comparar brute force, cross-check y kNN+ratio test;
2. estimar homografía con y sin RANSAC y colorear inliers/outliers;
3. usar una escena no planar para demostrar el fallo de una única homografía;
4. estimar matriz fundamental en el mismo par y visualizar líneas epipolares;
5. seguir puntos Shi-Tomasi con Lucas–Kanade piramidal en vídeo;
6. aplicar comprobación forward–backward y eliminar tracks incoherentes.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- matches crudos frente a filtrados;
- inliers/outliers de RANSAC;
- warp por homografía sobre plano y error fuera del plano;
- vídeo con tracks y duración de cada trayectoria.

**Criterios de validación:**
- reportar número de matches antes/después de filtros y error del modelo;
- no usar el mismo umbral RANSAC sin considerar resolución/ruido.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="6-multivista"></a>

# 6. Geometría multivista, estéreo y reconstrucción 3D

La geometría multivista introduce la relación entre dos o más cámaras. Una correspondencia entre píxeles no determina profundidad si no se conocen las cámaras; una cámara calibrada permite pasar de píxel a rayo, y dos rayos con suficiente paralaje permiten triangular un punto. En la práctica, el problema difícil suele ser encontrar correspondencias correctas y cuantificar la incertidumbre.

### Bibliografía y enlaces de interés

- [Multiple View Geometry — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — referencia principal de F, E, triangulación y reconstrucción.
- [OpenCV `calib3d`](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) — geometría epipolar, pose, rectificación y triangulación.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — estéreo y reconstrucción.
- [Middlebury Stereo](https://vision.middlebury.edu/stereo/) — benchmark/datasets clásicos para disparidad.

<a id="6-1-epipolar"></a>

## 6.1. Geometría epipolar, matrices esencial y fundamental


### 6.1.1. Del punto al plano epipolar

Un punto 3D, los dos centros ópticos y sus proyecciones definen un plano epipolar. La correspondencia de un punto de la primera imagen debe encontrarse sobre una línea epipolar de la segunda. Esta restricción reduce una búsqueda 2D a una búsqueda 1D idealmente.

### 6.1.2. Matriz esencial

Con coordenadas normalizadas de cámaras calibradas, la restricción se escribe $\mathbf x_2^T E \mathbf x_1=0$. Para movimiento relativo $R,t$, $E=[t]_\times R$ y tiene rango 2 con dos valores singulares iguales idealmente. Descomponer E produce varias hipótesis de pose; la condición de cheirality selecciona aquella que deja puntos delante de ambas cámaras.

### 6.1.3. Matriz fundamental

En coordenadas de píxel, $\mathbf p_2^T F \mathbf p_1=0$. Si se conocen intrínsecos, $E=K_2^T F K_1$. F incorpora la calibración proyectiva de ambas cámaras y también tiene rango 2. Los epipolos son nullspaces de F/F^T.

### 6.1.4. Error epipolar y distancia de Sampson

La expresión algebraica $p_2^T F p_1$ no está medida en píxeles. Para RANSAC y evaluación se prefieren distancias geométricas aproximadas como Sampson o distancia punto–línea. Esto importa al escoger umbrales coherentes con la resolución y el ruido del detector.


### 6.1.11. Planteamiento general de la reconstrucción 3D

La formación de imagenes estudia cómo un punto tridimensional de la escena acaba proyectándose sobre un píxel de la imagen. En el modelo de cámara pinhole, ese proceso se expresa de forma compacta como:
```math
\lambda \tilde{m}' = K[R|t]\tilde{M}
```
donde $\tilde{M}$ es un punto 3D en coordenadas homogéneas, $\tilde{m}'$ es su proyección en píxeles, $K$ contiene los parámetros intrínsecos de la cámara y $[R|t]$ describe la pose de la cámara respecto al sistema del mundo.

Este modelo se explicó en la página de [Formación de Imagenes y Modelo de Cámara](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion). En particular, conviene tener presentes las secciones sobre la [matriz de proyección de la cámara](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion), las [ecuaciones no lineales resultantes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion) y la interpretación inversa de la proyección como un [rayo 3D asociado a un punto 2D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion).

La reconstrucción 3D desde varias vistas estudia el problema inverso:
```math
\text{varias imagenes 2D} \longrightarrow \text{estructura 3D de la escena}
```
La idea fundamental es que una sola imagen no permite recuperar directamente la profundidad de un punto, porque un mismo píxel corresponde a infinitos puntos 3D situados sobre el mismo rayo de proyección. Sin embargo, si observamos el mismo punto físico desde dos o más cámaras, podemos intersectar los rayos de visión y recuperar su posición 3D.

Para reconstruir una escena no es estrictamente necesario tener dos cámaras físicas. Lo importante es tener dos o más vistas distintas de la escena.

Hay tres configuraciones habituales:

1. **Sistema estéreo**  
   Se utilizan dos cámaras al mismo tiempo. Normalmente se conocen sus parámetros intrínsecos y la pose relativa entre ellas. Es el caso más clásico de reconstrucción 3D por estéreo.

2. **Structure from Motion, SfM**  
   Se tienen imagenes tomadas desde posiciones diferentes, normalmente desconocidas y no necesariamente ordenadas. El objetivo es estimar simultáneamente la estructura 3D de la escena y la pose relativa de las cámaras. Suele resolverse mediante optimización global, por ejemplo con *Bundle Adjustment*.

3. **MonoVisual SLAM**  
   Es parecido a SfM, pero las imagenes llegan secuencialmente, normalmente desde una única cámara en movimiento. La reconstrucción y la localización se hacen en tiempo real. Las vistas suelen tener pequeña separación temporal y, por tanto, pequeña baseline.

En todos los casos, aparecen dos problemas principales:

1. **Correspondencia o emparejamiento de puntos**  
   Dado un punto, píxel, segmento o región en una imagen, hay que encontrar qué punto de otra imagen corresponde al mismo punto físico de la escena.

2. **Triangulación geométrica**  
   Una vez conocidas las correspondencias y las poses de las cámaras, se calcula la posición 3D del punto observado.

La correspondencia y la triangulación están profundamente relacionadas. Si la correspondencia es incorrecta, la triangulación genera un punto 3D que realmente no existe en la escena.

---

<img width="662" height="245" alt="image" src="https://github.com/user-attachments/assets/e9a5a9c8-9e16-4567-be96-959eef7aaed0" />

---

### 6.1.12. Triangulación en configuración estéreo ideal

La configuración estéreo más sencilla es la configuración ideal o rectificada. En ella se asume que:

- Las dos cámaras son idénticas:
```math
K_l = K_r
```
- Los ejes ópticos son paralelos.
- Las cámaras están separadas horizontalmente una distancia $b$, llamada **baseline**.
- La cámara derecha está desplazada respecto a la izquierda a lo largo del eje $X$.
- Las proyecciones de un mismo punto aparecen en la misma fila de ambas imagenes:
```math
y_l = y_r
```
Esta última propiedad es muy importante, porque reduce la búsqueda de correspondencias de un problema 2D a un problema 1D: para buscar el punto correspondiente en la imagen derecha, no hace falta explorar toda la imagen, sino únicamente la misma fila.

---

<img width="849" height="521" alt="image" src="https://github.com/user-attachments/assets/355fea41-0d90-4e29-9c52-d1193d7a5a31" />

---

#### 6.1.12.1. Relación entre los sistemas de referencia de las cámaras

Sea $X_l$ un punto 3D expresado en el sistema de coordenadas de la cámara izquierda:
```math
X_l =
\begin{bmatrix}
X_l \\
Y_l \\
Z_l
\end{bmatrix}
```
y sea $X_r$ el mismo punto expresado en el sistema de la cámara derecha:
```math
X_r =
\begin{bmatrix}
X_r \\
Y_r \\
Z_r
\end{bmatrix}
```
En general, la relación entre ambos sistemas se escribe como:
```math
X_r = R_l^r X_l + t_l^r
```
donde:

- $R_l^r$ es la rotación que expresa la orientación de la cámara izquierda respecto a la derecha.
- $t_l^r$ es la traslación de la cámara izquierda expresada en el sistema de la derecha.

En la configuración ideal:
```math
R_l^r = I
```
y:
```math
t_l^r =
\begin{bmatrix}
-b \\
0 \\
0
\end{bmatrix}
```
Por tanto:
```math
X_r =
\begin{bmatrix}
X_l - b \\
Y_l \\
Z_l
\end{bmatrix}
```
Es decir:
```math
X_r = X_l - b
``````math
Y_r = Y_l
``````math
Z_r = Z_l
```
Como ambas cámaras tienen ejes paralelos y la misma orientación, la profundidad del punto respecto a ambas cámaras es la misma:
```math
Z_l = Z_r = Z
```
#### 6.1.12.2. Proyección en ambas cámaras

Trabajando con coordenadas métricas en el plano sensor, es decir, con una cámara calibrada, la proyección pinhole de un punto en la cámara izquierda es:
```math
x_l = f\frac{X_l}{Z}
``````math
y_l = f\frac{Y_l}{Z}
```
En la cámara derecha:
```math
x_r = f\frac{X_r}{Z}
```
Como:
```math
X_r = X_l - b
```
entonces:
```math
x_r = f\frac{X_l - b}{Z}
```
La diferencia horizontal entre las dos proyecciones se llama **disparidad**:
```math
d = x_l - x_r
```
Sustituyendo:
```math
d = f\frac{X_l}{Z} - f\frac{X_l - b}{Z}
``````math
d = f\frac{b}{Z}
```
Por tanto, la profundidad se obtiene como:
```math
Z = \frac{bf}{d}
```
Esta es una de las ecuaciones fundamentales de la visión estéreo.

#### 6.1.12.3. Interpretación de la disparidad

La disparidad mide cuánto se desplaza horizontalmente la proyección de un punto entre la imagen izquierda y la derecha.

La relación:
```math
Z = \frac{bf}{d}
```
indica que:

- Si $d$ es grande, el punto está cerca.
- Si $d$ es pequeña, el punto está lejos.
- Si $d = 0$, el punto estaría en el infinito.
- La profundidad depende directamente de la baseline $b$ y de la distancia focal $f$.
- La profundidad depende inversamente de la disparidad.

Por tanto, los objetos cercanos producen mayor diferencia entre las dos imagenes, mientras que los objetos lejanos apenas cambian de posición.

---

<img width="1216" height="536" alt="image" src="https://github.com/user-attachments/assets/3da020e8-42c7-4f46-8ca0-a0d7b2d88e09" />

---

#### 6.1.12.4. Reconstrucción completa del punto 3D

No solo se puede recuperar la profundidad $Z$, sino también las coordenadas completas del punto 3D respecto a la cámara izquierda.

A partir de la proyección pinhole:
```math
x_l = f\frac{X_l}{Z}
```
se obtiene:
```math
X_l = \frac{Z}{f}x_l
```
y como:
```math
Z = \frac{bf}{d}
```
entonces:
```math
X_l = \frac{b}{d}x_l
```
De forma análoga:
```math
Y_l = \frac{b}{d}y_l
```
y:
```math
Z_l = \frac{bf}{d}
```
Por tanto, el punto 3D reconstruido en el sistema de la cámara izquierda es:
```math
X_l =
\begin{bmatrix}
\dfrac{b}{d}x_l \\
\dfrac{b}{d}y_l \\
\dfrac{bf}{d}
\end{bmatrix}
```
o de forma compacta:
```math
X_l = \frac{b}{d}
\begin{bmatrix}
x_l \\
y_l \\
f
\end{bmatrix}
```
Esta expresión muestra una idea muy importante: reconstruir un punto 3D consiste en tomar el rayo definido por el píxel observado y encontrar el valor de escala correcto usando la disparidad.

---

### 6.1.13. Disparidad en píxeles y relación con la matriz intrínseca

Hasta ahora se ha supuesto que las coordenadas de imagen están expresadas en unidades métricas sobre el sensor. Sin embargo, en una imagen digital se trabaja con píxeles.

La relación entre coordenadas métricas del sensor $(x,y)$ y coordenadas de píxel $(u,v)$ puede escribirse como:
```math
u = k_x x + u_0
``````math
v = k_y y + v_0
```
donde:

- $k_x$ y $k_y$ son factores de escala de metros a píxeles.
- $(u_0,v_0)$ es el centro principal.
- En el caso más habitual se considera skew nulo.

Esto está directamente relacionado con la matriz intrínseca explicada en la sección de [parámetros intrínsecos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-formacion).

Si las dos cámaras tienen el mismo centro principal y el mismo factor de escala horizontal, la disparidad en unidades métricas se relaciona con la disparidad en píxeles mediante:
```math
d = x_l - x_r = \frac{1}{k_x}(u_l - u_r)
```
Definiendo la disparidad en píxeles como:
```math
d_i = u_l - u_r
```
se tiene:
```math
d = \frac{d_i}{k_x}
```
Por tanto:
```math
Z = \frac{bf}{d}
= \frac{bf}{d_i/k_x}
= \frac{b(k_x f)}{d_i}
```
Como $k_x f$ es la distancia focal expresada en píxeles, se suele escribir:
```math
Z = \frac{b f_x}{d_i}
```
donde $f_x$ es la focal en píxeles.

Esta forma es la más habitual en implementaciones de visión por computador:
```math
\boxed{Z = \frac{b f_x}{d}}
```
donde ahora $d$ suele entenderse como disparidad en píxeles.

---

### 6.1.14. Precisión de la triangulación

La ecuación:
```math
Z = \frac{bf}{d}
```
permite analizar cómo afecta un error en la disparidad al error en profundidad.

Derivando respecto a $d$:
```math
\frac{\Delta Z}{\Delta d} =
-\frac{bf}{d^2}
```
Como:
```math
d = \frac{bf}{Z}
```
también se puede escribir:
```math
\Delta Z \approx -\frac{Z^2}{bf}\Delta d
```
Esta expresión tiene una consecuencia muy importante:
```math
|\Delta Z| \propto Z^2
```
Es decir, para un mismo error de disparidad, el error en profundidad crece cuadráticamente con la distancia.

Por eso la reconstrucción estéreo es mucho más precisa en objetos cercanos que en objetos lejanos.

Por ejemplo, si se tiene:
```math
\Delta d = 10^{-4} \text{ m}
``````math
f = 5 \text{ mm}
``````math
b = 0.1 \text{ m}
```
entonces:
```math
\frac{1}{fb} = 2 \cdot 10^3
```
Para un punto a:
```math
Z = 1 \text{ m}
```
el error aproximado sería:
```math
\Delta Z = 2 \cdot 10^3 \cdot 10^{-4} = 0.2 \text{ m}
```
pero para:
```math
Z = 10 \text{ m}
```
el error pasa a:
```math
\Delta Z = 2 \cdot 10^3 \cdot 10^{-4} \cdot 10^2 = 20 \text{ m}
```
Esto muestra que la visión estéreo pierde precisión rápidamente con la distancia.

<a id="41-efecto-baseline"></a>
##### 6.1.14.1. Efecto de la baseline

Una forma de mejorar la precisión es aumentar la baseline $b$.

Como:
```math
\Delta Z \approx -\frac{Z^2}{bf}\Delta d
```
si $b$ aumenta, el error en profundidad disminuye.

Sin embargo, aumentar la baseline también tiene un coste:

- Las dos imagenes se parecen menos.
- Hay menos solapamiento entre los campos de visión.
- Aparecen más oclusiones.
- Es más difícil encontrar correspondencias fiables.

Por tanto, existe un compromiso:

- **Baseline pequeña**: correspondencias más fáciles, pero poca precisión en profundidad.
- **Baseline grande**: mayor precisión geométrica, pero correspondencias más difíciles.

---

<img width="590" height="319" alt="image" src="https://github.com/user-attachments/assets/22ea8ccd-f875-4103-8685-4384a7115571" />

---

### 6.1.15. Triangulación en configuración general

En una configuración real, las cámaras no tienen por qué ser idénticas ni estar perfectamente alineadas. En ese caso, no se puede usar directamente la fórmula simple:
```math
Z = \frac{bf}{d}
```
Hay que trabajar con las matrices de proyección de cada cámara.

Tomando como sistema de referencia el de la cámara izquierda, se puede escribir:
```math
\lambda_l \tilde{x}'_l = P_l \tilde{X}_l
``````math
\lambda_r \tilde{x}'_r = P_r \tilde{X}_l
```
donde:
```math
P_l = K_l[I|0]
```
y:
```math
P_r = K_r[R_l^r|t_l^r]
```
Aquí:

- $\tilde{x}'_l$ y $\tilde{x}'_r$ son los puntos observados en píxeles.
- $\tilde{X}_l$ es el punto 3D en coordenadas homogéneas.
- $\lambda_l$ y $\lambda_r$ son factores de escala.
- $P_l$ y $P_r$ son las matrices de proyección de las cámaras.

El problema es que las ecuaciones tienen factores de escala desconocidos. Para eliminarlos se usa el producto vectorial:
```math
\tilde{x}' \times P\tilde{X} = 0
```
Cada observación proporciona dos ecuaciones linealmente independientes. Con dos cámaras se obtienen cuatro ecuaciones para estimar el punto 3D.

En el caso ideal, los dos rayos de visión se cortan exactamente en un punto. Pero en la práctica hay ruido:

- error en la detección de puntos,
- error de calibración,
- error en la pose relativa,
- distorsión no corregida,
- correspondencias imperfectas.

Por eso los rayos no suelen intersectar exactamente. En ese caso, se busca el punto 3D que mejor satisface las ecuaciones, normalmente mediante mínimos cuadrados.

Una forma habitual de formular el refinamiento es minimizar el error de reproyección:
```math
\min_X
\sum_i
\left\|
x_i - \pi(P_i X)
\right\|^2
```
donde $\pi(\cdot)$ representa la división homogénea para pasar de coordenadas proyectivas a coordenadas de imagen.

---

### 6.1.16. Rectificación estéreo

Cuando las cámaras no están alineadas, las correspondencias no aparecen necesariamente en la misma fila. La búsqueda de correspondencias sería más costosa porque habría que buscar sobre líneas inclinadas o incluso con distintas orientaciones.

Para simplificar el problema se utiliza la **rectificación estéreo**.

La rectificación transforma ambas imagenes mediante homografías 2D para proyectarlas sobre un plano virtual común. El objetivo es conseguir que las líneas epipolares sean:

- horizontales,
- paralelas,
- y estén a la misma altura en ambas imagenes.

Después de rectificar, el punto correspondiente de un píxel de la imagen izquierda debe buscarse en la misma fila de la imagen derecha.

La rectificación no cambia los centros ópticos de las cámaras. Lo que cambia es la forma en que se reexpresan las imagenes sobre planos virtuales.

---

<img width="670" height="381" alt="image" src="https://github.com/user-attachments/assets/82e9f2f6-7891-4f1c-970b-18536ca364e3" />

---

### 6.1.17. El problema de las correspondencias

La triangulación solo funciona si sabemos qué puntos de ambas imagenes corresponden al mismo punto físico de la escena.

Este problema se conoce como **problema de correspondencia** o **data association problem**.

Dado un punto en la imagen izquierda, queremos encontrar su correspondencia en la imagen derecha:
```math
x_l \longleftrightarrow x_r
```
Si la correspondencia es correcta, los dos rayos de visión corresponden al mismo punto 3D. Si la correspondencia es incorrecta, la triangulación produce un punto 3D inventado.

Se puede intentar emparejar distintos tipos de entidades:

- píxeles,
- keypoints,
- bordes,
- segmentos,
- regiones,
- patches de imagen.

En visión estéreo densa, normalmente se intenta estimar una disparidad para muchos píxeles. En reconstrucción dispersa, se suelen emparejar puntos característicos, como esquinas o keypoints.

El emparejamiento requiere algún descriptor o medida de similitud. Una medida clásica es la correlación cruzada normalizada, conocida como **NCC**.

Sin embargo, seleccionar la correspondencia correcta no es trivial. Incluso si buscamos solo sobre una línea epipolar, pueden aparecer varios candidatos con valores de similitud altos.

---

<img width="1263" height="443" alt="image" src="https://github.com/user-attachments/assets/acab146e-5c55-4940-a025-679bea884524" />

---

### 6.1.18. Restricciones para resolver correspondencias

Para que el emparejamiento sea robusto, no basta con comparar apariencia local. También hay que usar restricciones geométricas y restricciones propias del entorno.

Las restricciones más importantes son:

1. Restricción epipolar.
2. Rango mínimo y máximo de disparidad.
3. Continuidad de superficies.
4. Unicidad.
5. Ordenación.

---

#### 6.1.18.1. Restricción epipolar

La restricción epipolar dice que, dado un punto en una imagen, su correspondencia en la otra imagen no puede estar en cualquier lugar, sino que debe estar sobre una línea concreta: la **línea epipolar**.

Es decir, para un punto $x_l$ en la imagen izquierda, su correspondencia $x_r$ en la imagen derecha debe cumplir:
```math
x_r \in l_r
```
donde $l_r$ es la línea epipolar correspondiente a $x_l$.

Esto reduce enormemente la búsqueda:
```math
\text{búsqueda 2D en toda la imagen}
\quad \longrightarrow \quad
\text{búsqueda 1D sobre una línea}
```
En imagenes rectificadas, esa línea es una fila horizontal.

---

<img width="1096" height="303" alt="image" src="https://github.com/user-attachments/assets/ef125277-85a4-4149-ad0c-7c7627007356" />

---

#### 6.1.18.2. Restricción de disparidad mínima y máxima

En un sistema estéreo, la disparidad esperada no es arbitraria. Depende de:

- la baseline $b$,
- la focal $f$,
- la resolución de la cámara,
- la distancia mínima y máxima de la escena observada.

Como:
```math
d = \frac{bf}{Z}
```
si conocemos un rango aproximado de profundidades:
```math
Z_{min} \leq Z \leq Z_{max}
```
podemos obtener un rango de disparidades:
```math
d_{min} = \frac{bf}{Z_{max}}
``````math
d_{max} = \frac{bf}{Z_{min}}
```
Esto permite limitar la búsqueda. Por ejemplo, si sabemos que la escena está dentro de una habitación y que ningún punto está más lejos de cierto valor, no tiene sentido buscar disparidades menores que un determinado umbral.

#### 6.1.18.3. Continuidad de superficies

La mayoría de superficies reales son continuas. Eso significa que puntos vecinos de la imagen suelen tener profundidades parecidas.

Como la profundidad y la disparidad están relacionadas por:
```math
Z = \frac{bf}{d}
```
también se espera que píxeles vecinos tengan disparidades parecidas.

Esta restricción solo falla en bordes de oclusión o en discontinuidades reales de profundidad, por ejemplo en el borde entre un objeto cercano y el fondo.

La continuidad puede aplicarse a lo largo de filas y también de columnas. Cuando se aplica a estructuras de la imagen, suele hablarse de **continuidad figural**.

---

<img width="978" height="323" alt="image" src="https://github.com/user-attachments/assets/274964cb-1e72-4ceb-b1bc-09787c487e5f" />

---

#### 6.1.18.4. Unicidad

La restricción de unicidad dice que un punto de una imagen debería corresponder, como máximo, a un punto de la otra imagen.

En otras palabras, un píxel no debería emparejarse simultáneamente con varios píxeles distintos de la otra imagen.

Esto se basa en la idea de que un píxel observa un único punto visible de la escena.

La restricción puede fallar o volverse ambigua en casos como:

- oclusiones,
- superficies transparentes,
- reflejos,
- zonas repetitivas,
- regiones sin textura.

Pero como regla general es una restricción muy útil para descartar emparejamientos incompatibles.

---

#### 6.1.18.5. Ordenación

La restricción de ordenación dice que los puntos situados a lo largo de líneas epipolares conjugadas tienden a conservar el mismo orden.

Si en la imagen izquierda tenemos puntos:
```math
1,2,3,4
```
sus correspondencias en la imagen derecha suelen aparecer en el mismo orden:
```math
1',2',3',4'
```
Esta propiedad ayuda a evitar emparejamientos cruzados.

Sin embargo, no siempre se cumple. Puede fallar en escenas con:

- oclusiones fuertes,
- objetos delgados,
- estructuras repetidas,
- geometrías complejas,
- cambios bruscos de profundidad.

Aun así, es una restricción muy útil en algoritmos globales de correspondencia.

---

<img width="368" height="185" alt="image" src="https://github.com/user-attachments/assets/122be492-0c6a-4ae3-90f7-64716983d394" />

---

### 6.1.19. Geometría epipolar

La geometría epipolar describe las restricciones geométricas que existen entre dos vistas de una escena. Depende únicamente de la pose relativa entre las cámaras y de sus parámetros internos.

Los elementos principales son:

- centros ópticos,
- plano epipolar,
- líneas epipolares,
- epipolos,
- matriz esencial,
- matriz fundamental.

#### 6.1.19.1. Plano epipolar

Sean:

- $C_l$: centro óptico de la cámara izquierda,
- $C_r$: centro óptico de la cámara derecha,
- $X$: punto 3D de la escena.

Los tres puntos $C_l$, $C_r$ y $X$ definen un plano. Ese plano se llama **plano epipolar**.

El plano epipolar corta cada plano imagen en una recta:

- en la imagen izquierda produce una línea epipolar,
- en la imagen derecha produce la línea epipolar conjugada.

Por tanto, cada punto 3D define un plano epipolar y un par de líneas epipolares.

---

<img width="884" height="260" alt="image" src="https://github.com/user-attachments/assets/c5de3efb-67f3-4981-94ad-b52a0533b8c8" />

---

#### 6.1.19.2. Interpretación geométrica de la línea epipolar

Supongamos que observamos un punto $x_l$ en la imagen izquierda.

Ese punto define un rayo 3D que sale del centro óptico $C_l$ y pasa por $x_l$. Como se explicó en la interpretación inversa del modelo pinhole, un punto 2D no determina un único punto 3D, sino una recta de posibles puntos en el espacio.

Todos los puntos 3D posibles sobre ese rayo, al proyectarse en la cámara derecha, caen sobre una misma línea: la línea epipolar derecha.

Por eso, si $x_r$ es la correspondencia correcta de $x_l$, necesariamente debe estar sobre esa línea.


#### 6.1.19.3. Epipolos

El **epipolo** de una imagen es la proyección del centro óptico de la otra cámara sobre esa imagen.

- El epipolo izquierdo es la proyección de $C_r$ sobre la imagen izquierda.
- El epipolo derecho es la proyección de $C_l$ sobre la imagen derecha.

Una propiedad fundamental es que todas las líneas epipolares de una imagen se cortan en su epipolo.

Esto ocurre porque todos los planos epipolares comparten la recta que une los dos centros ópticos:
```math
C_l C_r
```
Al proyectar esa recta sobre una imagen se obtiene el epipolo.

Conocer la posición del epipolo aporta información sobre la pose relativa de las cámaras.

---

<img width="529" height="231" alt="image" src="https://github.com/user-attachments/assets/37e216dc-350e-457e-a429-5b6041f3066e" />

---

#### 6.1.19.4. Epipolos en el infinito

En algunas configuraciones, el epipolo puede estar en el infinito.

Esto ocurre cuando el plano imagen es paralelo a la línea que une los centros ópticos.

En el caso estéreo ideal, los dos planos imagen son paralelos entre sí y también paralelos a la baseline. Como consecuencia:

- los epipolos están en el infinito,
- las líneas epipolares son paralelas,
- y, si además están a la misma altura, se obtiene la configuración rectificada.

Esta es la razón geométrica por la que, en estéreo rectificado, las correspondencias se buscan en la misma fila.

---

<img width="529" height="231" alt="image" src="https://github.com/user-attachments/assets/d3a40503-8e73-4476-8d1a-ca9f5a2ee075" />

---

### 6.1.20. Matriz esencial

La matriz esencial describe la restricción epipolar cuando las cámaras están calibradas, es decir, cuando se conocen sus matrices intrínsecas.

En este caso trabajamos con coordenadas normalizadas o coordenadas métricas del sensor, no directamente con píxeles.

Sea la relación entre un punto expresado en la cámara derecha y en la cámara izquierda:
```math
X_l = R X_r + t
```
donde:

- $R$ es la rotación relativa,
- $t$ es la traslación relativa,
- todo está expresado en el sistema de referencia de la cámara izquierda.

Los vectores:
```math
X_l
``````math
t
``````math
RX_r
```
son coplanares, porque pertenecen al mismo plano epipolar.

Tres vectores coplanares tienen producto mixto nulo:
```math
X_l^T \left(t \times RX_r\right) = 0
```
El producto vectorial puede escribirse como multiplicación por una matriz antisimétrica:
```math
[t]_\times =
\begin{bmatrix}
0 & -t_z & t_y \\
t_z & 0 & -t_x \\
-t_y & t_x & 0
\end{bmatrix}
```
Entonces:
```math
t \times RX_r = [t]_\times RX_r
```
y la restricción queda:
```math
X_l^T [t]_\times R X_r = 0
```
Como los puntos 3D están sobre los rayos definidos por sus coordenadas de imagen:
```math
X_l = \lambda_l \tilde{x}_l
``````math
X_r = \lambda_r \tilde{x}_r
```
se obtiene:
```math
\tilde{x}_l^T [t]_\times R \tilde{x}_r = 0
```
Definiendo:
```math
E = [t]_\times R
```
tenemos la restricción epipolar calibrada:
```math
\boxed{\tilde{x}_l^T E \tilde{x}_r = 0}
```
La matriz $E$ se llama **matriz esencial**.

---

#### 6.1.20.1. Propiedades de la matriz esencial

La matriz esencial:
```math
E = [t]_\times R
```
contiene la geometría relativa entre dos cámaras calibradas.

Sus propiedades principales son:

- Tiene tamaño $3 \times 3$.
- Tiene rango 2.
- Depende de la rotación relativa $R$.
- Depende de la dirección de la traslación $t$.
- Está definida salvo escala.
- Solo puede usarse directamente con coordenadas calibradas.

Que esté definida salvo escala significa que:
```math
E
```
y:
```math
\alpha E
```
representan la misma restricción epipolar para cualquier $\alpha \neq 0$.

Esto implica que, con dos vistas calibradas, se puede recuperar la rotación relativa y la dirección de la traslación, pero no la escala absoluta de la traslación salvo que se conozca alguna distancia real, como la baseline de un sistema estéreo.

---

### 6.1.21. Matriz fundamental

Cuando las cámaras no están calibradas, o cuando se trabaja directamente con coordenadas de píxel, se utiliza la **matriz fundamental**.

Las coordenadas calibradas y las coordenadas de píxel están relacionadas por la matriz intrínseca:
```math
\tilde{x}' = K\tilde{x}
```
por tanto:
```math
\tilde{x} = K^{-1}\tilde{x}'
```
Partiendo de la restricción con la matriz esencial:
```math
\tilde{x}_l^T E \tilde{x}_r = 0
```
y sustituyendo:
```math
\tilde{x}_l = K_l^{-1}\tilde{x}'_l
``````math
\tilde{x}_r = K_r^{-1}\tilde{x}'_r
```
se obtiene:
```math
\tilde{x}'_l{}^T K_l^{-T} E K_r^{-1}\tilde{x}'_r = 0
```
Definiendo:
```math
F = K_l^{-T} E K_r^{-1}
```
tenemos:
```math
\boxed{\tilde{x}'_l{}^T F \tilde{x}'_r = 0}
```
La matriz $F$ se llama **matriz fundamental**.

Si ambas cámaras tienen la misma matriz intrínseca $K$, entonces:
```math
F = K^{-T} E K^{-1}
```
---

#### 6.1.21.1. Interpretación de la matriz fundamental

La matriz fundamental relaciona puntos y líneas entre dos imagenes.

Con la convención:
```math
\tilde{x}'_l{}^T F \tilde{x}'_r = 0
```
se puede interpretar así:

- Dado un punto en la imagen derecha, su línea epipolar en la imagen izquierda es:
```math
l_l = F\tilde{x}'_r
```
- Dado un punto en la imagen izquierda, su línea epipolar en la imagen derecha es:
```math
l_r = F^T\tilde{x}'_l
```
La ecuación:
```math
\tilde{x}'_l{}^T F \tilde{x}'_r = 0
```
significa que el punto de una imagen debe estar sobre la línea epipolar inducida por el punto de la otra imagen.

---

#### 6.1.21.2. Propiedades de la matriz fundamental

La matriz fundamental tiene estas propiedades:

- Es una matriz $3 \times 3$.
- Tiene rango 2.
- Es singular:
```math
\det(F) = 0
```
- Está definida salvo escala.
- Tiene 7 grados de libertad.
- Puede estimarse a partir de correspondencias entre puntos.
- No requiere conocer explícitamente la matriz intrínseca $K$.

Una forma clásica de estimarla es el algoritmo de los ocho puntos, porque cada correspondencia proporciona una ecuación lineal de la forma:
```math
\tilde{x}'_l{}^T F \tilde{x}'_r = 0
```
Con al menos ocho correspondencias se puede estimar $F$, aunque en la práctica se usan muchas más y se combina con RANSAC para eliminar correspondencias erróneas.

---

#### 6.1.21.3. Epipolos y matriz fundamental

Los epipolos también se obtienen a partir de la matriz fundamental.

Si $e_r$ es el epipolo derecho, entonces:
```math
F e_r = 0
```
Si $e_l$ es el epipolo izquierdo, entonces:
```math
F^T e_l = 0
```
Esto significa que los epipolos están en los espacios nulos de $F$ y $F^T$.

---

#### 6.1.21.4. Matriz fundamental en la configuración ideal

En la configuración estéreo ideal:

- las cámaras tienen ejes paralelos,
- la traslación es horizontal,
- los epipolos están en el infinito,
- las líneas epipolares son horizontales.

En ese caso, la línea epipolar de un punto tiene ecuación:
```math
y = y_r
```
Es decir, la correspondencia debe estar en la misma fila.

Esto conecta directamente la geometría epipolar con la idea práctica de la disparidad:
```math
d = x_l - x_r
```
En estéreo rectificado, la matriz fundamental codifica precisamente que el emparejamiento se reduce a buscar desplazamientos horizontales.

---

### 6.1.22. Reconstrucción desde dos vistas

La reconstrucción desde dos vistas combina todos los conceptos anteriores.

Un flujo típico es:

1. Obtener dos imagenes de la escena.
2. Detectar puntos o regiones relevantes.
3. Buscar correspondencias entre ambas imagenes.
4. Estimar la geometría epipolar mediante $F$ o $E$.
5. Filtrar correspondencias erróneas.
6. Recuperar la pose relativa entre cámaras si se trabaja con $E$.
7. Triangular los puntos.
8. Filtrar puntos con profundidad inválida o error de reproyección alto.
9. Refinar la reconstrucción mediante optimización.

Si las cámaras están calibradas, se suele trabajar con la matriz esencial:
```math
E = [t]_\times R
```
A partir de $E$ se puede recuperar:

- la rotación relativa $R$,
- la dirección de la traslación $t$.

Como aparecen varias soluciones posibles al descomponer $E$, se selecciona la solución físicamente válida usando la condición de **profundidad positiva**: los puntos triangulados deben quedar delante de ambas cámaras.

Si las cámaras no están calibradas, se trabaja con la matriz fundamental $F$, que permite imponer la restricción epipolar y buscar correspondencias, aunque no proporciona directamente una reconstrucción métrica sin información adicional.

---

### 6.1.23. Correlación cruzada normalizada, NCC

En estéreo denso se busca una correspondencia para muchos píxeles. Una técnica clásica consiste en comparar ventanas de imagen mediante **Normalized Cross Correlation**, NCC.

La idea es tomar una ventana alrededor de un píxel en la imagen izquierda y compararla con ventanas candidatas en la imagen derecha, desplazadas según distintos valores de disparidad.

Para un píxel:
```math
(u_0,v_0)
```
y una disparidad $d$, se compara la ventana de la imagen izquierda centrada en:
```math
(u_0,v_0)
```
con la ventana de la imagen derecha centrada en:
```math
(u_0 - d, v_0)
```
en el caso rectificado.

NCC normaliza la comparación para que sea menos sensible a cambios de brillo y contraste.

La idea puede verse de forma vectorial:

1. Una ventana de imagen se convierte en un vector.
2. Se resta la media para eliminar diferencias de brillo.
3. Se divide por la norma o desviación típica para normalizar el contraste.
4. Se calcula el producto escalar entre vectores normalizados.

Así, NCC mide el coseno del ángulo entre dos vectores de apariencia. Si el valor es alto, las ventanas son parecidas.

---

<img width="686" height="307" alt="image" src="https://github.com/user-attachments/assets/f8250bca-aeb9-4572-92cb-3483cbf4d6cb" />

---

#### 6.1.23.1. Ventanas de correlación y disparidad

En imagenes rectificadas, para cada valor de disparidad se desplaza una ventana a lo largo de la misma fila.

Si la ventana tiene tamaño:
```math
(2N+1) \times (2N+1)
```
se compara un bloque local de la imagen izquierda con un bloque local de la imagen derecha.

El valor de disparidad que maximiza la similitud se toma como candidato:
```math
d^* = \arg\max_d NCC(d)
```
Después, la profundidad se calcula como:
```math
Z = \frac{bf}{d^*}
```
o, en píxeles:
```math
Z = \frac{bf_x}{d^*}
```
---

#### 6.1.23.2. Efecto del tamaño de ventana

El tamaño de la ventana afecta mucho a la calidad de la reconstrucción.

Una **ventana pequeña**:

- conserva más detalle,
- permite mapas de profundidad más finos,
- respeta mejor discontinuidades,
- pero es más sensible al ruido.

Una **ventana grande**:

- es menos ruidosa,
- produce medidas de similitud más estables,
- pero suaviza la reconstrucción,
- falla cerca de discontinuidades de profundidad,
- puede mezclar píxeles que pertenecen a objetos con disparidades distintas.

Para que una ventana produzca una buena correspondencia, todos o casi todos sus píxeles deberían tener la misma disparidad. Si la ventana cruza el borde de un objeto, contiene píxeles a diferentes profundidades y la correlación deja de representar bien una única correspondencia.

---

<img width="291" height="305" alt="image" src="https://github.com/user-attachments/assets/e587dae8-cc55-4545-b85f-2d915a2514ed" />

<img width="291" height="305" alt="image" src="https://github.com/user-attachments/assets/8ad94b82-0ad4-4ddf-831d-fd78b314f861" />

---

#### 6.1.23.3. Limitaciones de la correlación

La correlación local tiene varias limitaciones.

##### Cambios de punto de vista

Un mismo punto 3D puede verse con distinta apariencia desde dos cámaras. La textura puede deformarse por perspectiva y la iluminación puede cambiar.

En ese caso, dos ventanas correspondientes pueden no parecerse lo suficiente.

##### Superficies sin textura

Si una región tiene intensidad casi constante, muchos desplazamientos producen valores de correlación parecidos. No hay información visual suficiente para decidir la correspondencia.

###### Patrones repetidos

En regiones repetitivas, varios candidatos pueden parecer igualmente buenos.

##### Oclusiones

Un punto visible en una imagen puede no ser visible en la otra. En ese caso, no existe correspondencia válida.

##### Ambigüedades geométricas

Puede haber situaciones donde dos puntos 3D diferentes producen patches muy parecidos o incluso idénticos. Por ejemplo, una superficie cilíndrica puede generar apariencias locales ambiguas.

Por todo esto, la correlación local no suele ser suficiente por sí sola.

---

### 6.1.24. Enfoque global para correspondencias

Una mejora consiste en resolver el problema de correspondencias de forma global, teniendo en cuenta muchas correspondencias al mismo tiempo.

La idea es:

1. Construir un grafo con posibles emparejamientos.
2. Asociar un coste a cada nodo según la similitud local, por ejemplo usando NCC.
3. Asociar costes a los arcos según si se cumplen o no las restricciones geométricas.
4. Buscar el camino de coste mínimo.

En este enfoque, un nodo representa una posible correspondencia entre un punto de la imagen izquierda y un punto de la imagen derecha.

El coste del nodo puede ser menor cuanto mayor sea la similitud entre patches.

Los costes de los arcos penalizan violaciones de restricciones como:

- ordenación,
- unicidad,
- continuidad,
- completitud,
- continuidad figural.

Por ejemplo:

- La restricción de ordenación favorece caminos que avanzan de forma coherente.
- La unicidad evita que un punto se empareje con varios puntos.
- La completitud favorece visitar más correspondencias válidas.
- La continuidad figural favorece soluciones parecidas en líneas epipolares vecinas.

El camino óptimo puede calcularse con algoritmos como Dijkstra o programación dinámica, dependiendo de la formulación.

---

<img width="492" height="464" alt="image" src="https://github.com/user-attachments/assets/72fcdbbe-8c28-4654-af9d-5b939fe3bde7" />

---

### 6.1.25. Reconstrucción en zonas sin textura

Las zonas sin textura son especialmente difíciles para estéreo pasivo. Si una pared blanca aparece igual en muchas posiciones, no hay una señal visual clara para decidir qué píxel corresponde a cuál.

Una solución es introducir información adicional en la escena. Por ejemplo, se puede proyectar un patrón de luz o textura artificial sobre el objeto.

Esta idea se usa en técnicas de reconstrucción 3D más invasivas, como sistemas de luz estructurada empleados en digitalización 3D o CAD.

La diferencia principal es:

- En estéreo pasivo, solo se observan imagenes de la escena.
- En métodos activos, el sistema modifica la iluminación o proyecta patrones para facilitar la correspondencia.

Esto permite reconstruir superficies con poca textura natural, aunque requiere controlar el entorno o añadir hardware adicional.

---

<img width="577" height="562" alt="image" src="https://github.com/user-attachments/assets/5e1d5f12-550a-4f92-bf97-4c2781438bc5" />

---

### 6.1.26. Resumen final

La reconstrucción 3D desde múltiples vistas se basa en combinar varias proyecciones 2D de una misma escena.

El modelo de formación de imagenes describe el proceso directo:
```math
X \longrightarrow x
```
La reconstrucción intenta resolver el proceso inverso:
```math
x_l, x_r \longrightarrow X
```
Con una sola imagen, un píxel define un rayo 3D, pero no un punto único. Con dos vistas, la intersección de rayos permite estimar profundidad.

En la configuración estéreo ideal, la profundidad se calcula mediante:
```math
Z = \frac{bf}{d}
```
donde:

- $b$ es la baseline,
- $f$ es la distancia focal,
- $d$ es la disparidad.

La precisión de la profundidad depende fuertemente de la distancia:
```math
\Delta Z \approx -\frac{Z^2}{bf}\Delta d
```
Por tanto, los errores crecen cuadráticamente con la profundidad.

Cuando las cámaras no están alineadas, se trabaja con matrices de proyección:
```math
\lambda_l \tilde{x}'_l = P_l \tilde{X}
``````math
\lambda_r \tilde{x}'_r = P_r \tilde{X}
```
y la triangulación se resuelve eliminando las escalas mediante productos vectoriales o minimizando el error de reproyección.

La geometría epipolar reduce el problema de correspondencia. Dado un punto en una imagen, su correspondencia debe estar sobre una línea epipolar en la otra imagen.

Si las cámaras están calibradas, la restricción epipolar se expresa con la matriz esencial:
```math
\tilde{x}_l^T E \tilde{x}_r = 0
```
con:
```math
E = [t]_\times R
```
Si se trabaja en píxeles o con cámaras no calibradas, se usa la matriz fundamental:
```math
\tilde{x}'_l{}^T F \tilde{x}'_r = 0
```
con:
```math
F = K_l^{-T} E K_r^{-1}
```
Finalmente, para obtener una reconstrucción densa, se estiman correspondencias para muchos píxeles, normalmente mediante técnicas de correlación, optimización global o métodos más modernos de estéreo. Las restricciones de disparidad, continuidad, unicidad, ordenación y geometría epipolar son esenciales para evitar correspondencias erróneas y obtener una reconstrucción 3D coherente.

### Profundización: estimación de F y E a partir de datos ruidosos

#### Algoritmo de ocho puntos normalizado

El algoritmo lineal de ocho puntos construye un sistema homogéneo a partir de correspondencias. La normalización de Hartley (centrar y escalar cada conjunto) mejora enormemente el condicionamiento; después se impone rango 2 anulando el menor valor singular y se desnormaliza. OpenCV puede hacer esta estimación internamente, pero una implementación didáctica corta ayuda a entender por qué F tiene nueve entradas pero solo siete grados de libertad efectivos.

#### Cinco puntos para E

La matriz esencial tiene restricciones adicionales y puede estimarse con cinco correspondencias en métodos mínimos. `findEssentialMat` combina un solver mínimo con estimación robusta. El resultado solo define la traslación hasta escala en un sistema monocular de dos vistas.

#### Recuperación de pose

Descomponer E produce dos posibles rotaciones y dos signos de traslación. Se triangulan puntos y se elige la combinación con mayor número de puntos delante de ambas cámaras. `recoverPose` encapsula este test de cheirality. La escala de $t$ queda indeterminada: el vector suele normalizarse.

#### Epipolos y movimiento

Cuando el epipolo cae dentro de la imagen, las líneas epipolares convergen en él y la búsqueda de correspondencia tiene geometría radial. En traslación paralela al plano imagen, el epipolo puede ir al infinito y las líneas se vuelven casi paralelas. La visualización de estos casos es útil para conectar álgebra con movimiento físico.

#### Error y umbral

El umbral de RANSAC en `findFundamentalMat`/`findEssentialMat` depende de si los datos están en píxeles o normalizados y de la versión/función utilizada. La práctica documentará exactamente el dominio de las coordenadas para no copiar un “1.0” sin unidades.

#### Degeneración planar

Si casi todos los puntos pertenecen a un plano, una homografía puede explicar los datos y la estimación de movimiento epipolar puede ser degenerada/ambigua. Comparar puntuación de H y F ayuda a detectar el régimen, idea relevante en inicialización de SLAM.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **geometría epipolar y pose relativa**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. detectar y describir features en dos vistas no planares y formar correspondencias iniciales;
2. estimar F con un método robusto y dibujar líneas epipolares para inliers seleccionados;
3. usar K para estimar E, recuperar R/t y verificar la condición de cheirality;
4. comparar error algebraico, distancia punto–línea y aproximación de Sampson;
5. incluir un caso planar o de poco paralaje para visualizar una degeneración.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- matches e inliers;
- líneas epipolares en ambas imágenes;
- histograma de error epipolar;
- visualización 3D de la pose relativa hasta escala.

**Criterios de validación:**
- documentar si las coordenadas usadas por cada función están en píxeles o normalizadas;
- no interpretar la norma de la traslación monocular como metros.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="6-2-estereo"></a>

## 6.2. Rectificación, correspondencias, disparidad y profundidad


En un par estéreo calibrado, la rectificación transforma las imágenes para que líneas epipolares correspondientes queden horizontales. Entonces una correspondencia ideal comparte coordenada vertical y la disparidad se reduce a una diferencia horizontal $d=u_L-u_R$. En una geometría rectificada ideal, la profundidad cumple aproximadamente $Z=fB/d$, donde $B$ es la baseline y $f$ la focal en píxeles.

### 6.2.1. Block Matching y Semi-Global Matching

StereoBM busca disparidad mediante costes locales en ventanas; StereoSGBM aproxima una optimización global agregando costes a lo largo de múltiples direcciones con penalizaciones por cambios de disparidad. Ambos requieren parametrización dependiente de textura, rango de disparidad y resolución.

### 6.2.2. Oclusiones, left-right consistency y speckle

Un punto visible en una cámara puede estar oculto en la otra. Comparar mapas izquierda→derecha y derecha→izquierda permite detectar inconsistencias. Regiones pequeñas aisladas de disparidad pueden filtrarse como speckles, pero un filtrado agresivo puede borrar objetos reales pequeños.

### 6.2.3. Subpíxel e incertidumbre

La disparidad puede estimarse con resolución subpíxel. Como $Z=fB/d$, el error de profundidad crece aproximadamente con $Z^2$ para un error de disparidad fijo: estéreo es muy preciso cerca y pierde precisión rápidamente a larga distancia. Aumentar baseline mejora triangulación, pero reduce solapamiento y puede complicar matching/oclusiones.


### Profundización: de disparidad a una medida 3D fiable

#### Convención y escala de `StereoSGBM`

Algunas salidas de disparidad de OpenCV usan punto fijo escalado (tradicionalmente un factor 16). Antes de aplicar $Z=fB/d$ o `reprojectImageTo3D` se debe consultar tipo/escala de la función concreta. Visualizar una disparidad normalizada 0–255 y luego usar esa imagen como medida es un error frecuente.

#### Matriz Q

`stereoRectify` puede proporcionar $Q$ para convertir $(u,v,d,1)$ en coordenadas homogéneas 3D del frame rectificado. $Q$ incorpora focal, centros principales y baseline según la convención. La práctica comparará `Q` con la fórmula $fB/d$ en el caso ideal y verificará el signo/unidad de Z.

#### Zonas sin textura

Si una pared tiene intensidad casi constante, muchas disparidades producen costes similares. Aumentar `blockSize` agrega evidencia pero mezcla superficies a través de bordes. SGBM añade regularización de suavidad, pero no puede inventar detalle geométrico donde no hay señal; el mapa resultante debe incluir confianza/validez.

#### Repeticiones

Rejas, ventanas o patrones periódicos producen mínimos de coste repetidos. Restricciones de rango, orden y consistencia reducen ambigüedad. En un robot, conocimiento aproximado de la profundidad esperada puede limitar `minDisparity/numDisparities` y mejorar robustez/tiempo.

#### Profundidad y precisión

Derivando $Z=fB/d$, una pequeña incertidumbre $\sigma_d$ produce aproximadamente

```math
\sigma_Z \approx \frac{Z^2}{fB}\,\sigma_d.
```

Esta relación explica por qué duplicar baseline mejora sensibilidad a distancia, pero también aumenta oclusiones y reduce zona común. La selección de baseline es una decisión de diseño del sensor, no un parámetro de software.

#### Rectificación como test de calibración

Después de rectificar, puntos correspondientes deberían tener $v$ similar. Dibujar líneas horizontales sobre ambas imágenes es una prueba visual rápida; medir $|v_L-v_R|$ sobre matches ofrece una métrica cuantitativa. Un error sistemático vertical indica que ajustar SGBM no resolverá la causa.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **estéreo calibrado y mapas de disparidad**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. calibrar o cargar un par estéreo con intrínsecos/extrínsecos conocidos;
2. rectificar y dibujar líneas horizontales para validar la rectificación;
3. calcular disparidad con StereoBM y StereoSGBM sobre las mismas imágenes;
4. exponer numDisparities, blockSize y penalizaciones relevantes y mostrar su efecto;
5. aplicar comprobación left-right y visualizar píxeles inválidos/oclusiones;
6. convertir disparidad en profundidad con unidades conocidas y comparar con distancias de referencia.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.
- **Escenario opcional de Gazebo/ROS 2:** se podrá usar únicamente como generador/transporte de datos. La wiki explicará la percepción, no ROS 2.

**Recursos visuales que deberá generar:**
- par original y rectificado;
- mapa de disparidad sin colorear y visualización colorizada separada;
- máscara de consistencia/oclusiones;
- mapa de profundidad en unidades físicas;
- gráfica error de profundidad vs distancia.

**Criterios de validación:**
- no convertir la visualización normalizada de disparidad en profundidad;
- conservar escala/unidades de baseline y focal;
- marcar valores inválidos antes de estadísticas.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="6-3-triangulacion"></a>

## 6.3. Triangulación y reconstrucción desde varias vistas


### 6.3.1. Triangulación como intersección aproximada de rayos

Con ruido, dos rayos estimados raramente se cortan exactamente. Los métodos lineales como DLT buscan una solución algebraica inicial; métodos óptimos minimizan error geométrico/reproyección. `triangulatePoints` devuelve coordenadas homogéneas que deben deshomogeneizarse y validarse.

### 6.3.2. Cheirality y paralaje

Un punto reconstruido debe quedar delante de las cámaras que lo observan. Además, poco ángulo entre rayos produce profundidad mal condicionada. El número de matches/inliers no sustituye una medida de paralaje: una secuencia casi de rotación pura puede tener excelentes correspondencias y casi ninguna información de profundidad.

### 6.3.3. De dos vistas a Structure from Motion

Una reconstrucción incremental alterna asociación, estimación de pose, triangulación y refinamiento. Con más vistas aparecen bundle adjustment y gestión de tracks. Esta hoja se detiene en la base geométrica; los conceptos de estimación de movimiento/mapa se desarrollan en [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM), mientras [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D) se ocupa de procesar nubes y superficies una vez obtenida la geometría.

### 6.3.4. Reconstrucción densa frente a dispersa

Features producen puntos 3D dispersos; estéreo denso produce profundidad para gran parte de la imagen cuando hay textura. Ninguna salida es automáticamente una “malla 3D”: integrar nubes, estimar normales, fusionar vistas y reconstruir superficies son problemas posteriores.


### Profundización: calidad geométrica de una triangulación

#### Punto medio frente a minimización de reproyección

En 3D se podría buscar el punto de mínima distancia entre rayos; en imagen se puede buscar el punto que minimiza error de reproyección. No son exactamente el mismo criterio bajo ruido. DLT es una inicialización eficiente; bundle adjustment refina poses/puntos minimizando una función de reproyección global.

#### Ángulo de triangulación

El ángulo entre rayos ofrece una medida intuitiva de condicionamiento. Con ángulo diminuto, pequeños errores angulares producen grandes cambios en profundidad. Los puntos con poco paralaje pueden conservarse como observaciones 2D sin triangulación inmediata en sistemas SLAM, esperando movimiento adicional.

#### Cheirality y profundidad positiva

Después de deshomogeneizar un punto debe comprobarse que su profundidad sea positiva en las cámaras relevantes. Puntos “detrás” pueden surgir de una hipótesis de pose incorrecta, outliers o ruido severo. Filtrarlos sin revisar la causa puede ocultar que se ha elegido mal la descomposición de E.

#### Reproyección en todas las vistas

En multi-view, un punto 3D debería reproyectarse coherentemente en todas las observaciones asociadas. El error máximo o robusto por track es más informativo que evaluar solo el par con el que se trianguló. Esto prepara conceptualmente bundle adjustment.

#### Escala monocular

Con dos vistas monoculares sin referencia métrica, la traslación y reconstrucción tienen escala arbitraria. Estéreo con baseline conocida, RGB-D, IMU u objetos de tamaño conocido pueden fijarla. La práctica de dos vistas no presentará coordenadas arbitrarias como metros.

#### Exportación a Open3D

Una nube dispersa debe acompañarse de frame, unidades, color y máscara de validez. Open3D puede visualizar/filtrar/registrar puntos, pero no puede corregir una escala o frame desconocido. La interfaz entre wikis se documentará con un pequeño formato/README para cada dataset generado.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **triangulación y reconstrucción de dos vistas**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. crear una escena sintética con cámaras y puntos 3D conocidos para tener ground truth;
2. proyectar puntos, añadir ruido controlado y triangular con matrices de proyección conocidas;
3. medir error 3D y error de reproyección al variar baseline, distancia y ruido de píxel;
4. estimar pose relativa a partir de correspondencias en imágenes reales y aplicar cheirality;
5. reconstruir una nube dispersa y exportarla con información de color para la futura hoja Open3D;
6. comparar un caso con buen paralaje y otro casi de rotación pura.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- escena 3D con cámaras/rayos/puntos;
- gráfica de error frente a baseline y distancia;
- nube dispersa coloreada;
- visualización de puntos reproyectados e inliers.

**Criterios de validación:**
- rechazar puntos con profundidad no válida/cheirality incorrecta;
- reportar paralaje y error de reproyección, no solo cantidad de puntos.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="7-ingenieria"></a>

# 7. Diseño de una tubería de percepción reproducible

La teoría anterior se vuelve útil cuando un experimento permite distinguir fallos de adquisición, representación, correspondencia y geometría. Una demo que “funciona una vez” no basta para robótica: conviene registrar configuración, datos, versiones y métricas.

### Bibliografía y enlaces de interés

- [OpenCV documentation](https://docs.opencv.org/4.x/) — contratos y parámetros de cada API.
- [OpenCV samples](https://github.com/opencv/opencv/tree/4.x/samples) — ejemplos oficiales que pueden servir de contraste, no de sustituto de nuestros ejemplos didácticos.
- [EuRoC MAV Dataset](https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets) — secuencias visual-inerciales para etapas posteriores.
- [TUM RGB-D](https://cvg.cit.tum.de/data/datasets/rgbd-dataset) — RGB-D y trayectorias.

<a id="7-1-validacion"></a>

## 7.1. Validación, rendimiento, datasets y depuración

### 7.1.1. Separar entrada, algoritmo y visualización

Los programas de la segunda pasada deberán separar lectura/captura, procesamiento y renderizado. Así la misma función puede probarse sobre una imagen, un vídeo, un dataset o un sensor de Gazebo sin reescribir la lógica. También permite ejecutar tests sin abrir ventanas.

### 7.1.2. Configuración reproducible

Umbrales, tamaños de kernel, escalas y calibraciones no deben quedar escondidos como “números mágicos”. Cada ejemplo debería poder imprimir/guardar su configuración y, cuando sea útil, aceptar un YAML/JSON. En Python y C++ los nombres de parámetros deben mantenerse equivalentes.

### 7.1.3. Métricas antes que screenshots

Una imagen de salida ayuda a entender; una métrica permite comparar. Según el tema se medirán error de reproyección, número de inliers, precisión/recall de máscara, error de disparidad/profundidad, tiempo por frame o repetibilidad de features. No todas las métricas son apropiadas para todos los apartados.

### 7.1.4. Rendimiento

Medir tiempo requiere excluir, cuando proceda, lectura de disco y `imshow`. También debe distinguirse tiempo promedio de percentiles/peores casos si se pretende tiempo real. Optimizar sin medir suele desplazar el cuello de botella en vez de resolverlo.

### 7.1.5. Datasets grandes fuera del repositorio

EuRoC, TUM RGB-D, KITTI u otros conjuntos no se almacenarán completos en Git. El repositorio contendrá scripts/instrucciones de descarga y, cuando la licencia lo permita, pequeños assets necesarios para pruebas. Esto mantiene el historial manejable y hace explícito de dónde sale cada dato.


### Profundización: criterios comunes para todos los futuros ejemplos

Para que la segunda pasada sea realmente educativa, cada ejemplo tendrá dos capas: **núcleo mínimo** (la llamada/algoritmo que se estudia) y **envoltura experimental** (carga, configuración, métricas, visualización). La envoltura no debe ocultar el núcleo.

#### Paridad Python/C++

“Equivalente” no significa traducción carácter por carácter. Ambos programas deben usar las mismas entradas, parámetros y producir métricas comparables. Python puede apoyarse en NumPy para análisis; C++ puede usar `cv::Mat`, STL y Eigen cuando corresponda. Si una diferencia de API es relevante se explicará, enlazando a las wikis de Programación para conceptos generales.

#### Determinismo

RANSAC, generación de ruido o muestreos pueden ser aleatorios. Cuando OpenCV permita fijar RNG/semilla se hará para generar resultados de documentación. Si paralelismo/backend produce variación, se registrará. La reproducibilidad no exige que todo sea bit-a-bit idéntico, pero sí que las diferencias estén entendidas.

#### Separación de unidades

Píxeles, metros, milímetros, radianes, segundos y valores normalizados se anotarán en nombres/tablas. Una matriz 4×4 por sí sola no revela si la traslación está en metros ni qué frames relaciona. Los outputs 3D tendrán metadata mínima.

#### Manejo de errores

Los ejemplos comprobarán entradas vacías, detecciones insuficientes, matrices con dimensión incorrecta y fallos de estimación. Una demo docente no debería continuar silenciosamente con `None`/`Mat::empty()` y producir una figura absurda.

#### Assets y generación automática

Las imágenes definitivas de la wiki se guardarán en `OpenCV/assets/<apartado>/`. Siempre que sea razonable se generarán desde `utils`/el propio ejemplo con nombres estables. Los vídeos incluirán una miniatura o GIF solo si aportan información temporal imposible de mostrar bien con dos capturas.

#### Baselines

Cada algoritmo se comparará contra un baseline simple: sin filtrado, umbral fijo, matching sin RANSAC, etc. Esto hace visible qué resuelve la técnica. Mostrar solo el resultado “bonito” no permite aprender por qué funciona.

#### Rendimiento honesto

Se reportará hardware, resolución, número de elementos y si la medición incluye transferencia/captura. Una cifra de FPS sin contexto no será una conclusión. Para tiempo real importan además latencia y variabilidad, no solo promedio.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **plantilla común de experimentos OpenCV**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. crear una pequeña infraestructura común para resolver rutas de assets, cargar configuración y crear carpetas de resultados;
2. medir tiempo de las etapas sin incluir visualización salvo que se solicite;
3. guardar imágenes/resultados con nombres deterministas y un fichero de parámetros;
4. permitir modo interactivo para aprender y modo batch para reproducir resultados;
5. mantener Python/C++ con entradas, parámetros y resultados comparables.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.

**Recursos visuales que deberá generar:**
- fichero de parámetros junto a cada ejecución;
- resumen de métricas en CSV/JSON;
- imágenes finales usadas por la wiki.

**Criterios de validación:**
- la utilidad común no debe ocultar la llamada principal de OpenCV que el apartado pretende enseñar;
- cada demo debe poder ejecutarse sin depender de ROS 2 salvo ejemplos marcados explícitamente.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

<a id="7-2-integracion"></a>

## 7.2. Plan de ejemplos integradores y conexión con Open3D/SLAM

### 7.2.1. Cámara simulada en Gazebo

Se preparará un mundo sencillo con geometría conocida, texturas y una cámara RGB; opcionalmente estéreo/RGB-D. Gazebo y ROS 2 se utilizarán para generar/transmitir datos, pero la explicación comenzará en la señal que recibe el algoritmo. Este escenario permitirá repetir movimientos y comparar configuraciones con ground truth.

### 7.2.2. Pipeline 2D clásico

Un ejemplo integrará adquisición → color/filtrado → segmentación → morfología → componentes/descriptores. La finalidad no será construir un detector universal, sino mostrar cómo una decisión de adquisición cambia todas las etapas posteriores.

### 7.2.3. Pipeline geométrico

Otro ejemplo integrará calibración → features → matching → RANSAC → geometría epipolar → triangulación. La salida será una nube dispersa con métricas de reproyección/paralaje, preparada para abrirse y procesarse en Open3D.

### 7.2.4. Puente a SLAM y ORB-SLAM3

OpenCV explica aquí los bloques perceptivos: ORB, matching, PnP, geometría epipolar y triangulación. La arquitectura que mantiene pose/mapa a lo largo del tiempo se explica en [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM). La implementación concreta de tracking, Local Mapping, loop closing, Atlas y visual-inertial se estudia en [ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3), evitando repetir teoría.


### Profundización: arquitectura de los proyectos integradores

Los ejemplos integradores no sustituirán a los ejercicios pequeños. Su objetivo será demostrar cómo los errores se propagan entre módulos.

**Proyecto 2D:** una cámara observa piezas/objetos con iluminación controlada. Se registran BGR y parámetros de exposición. Se convierte a un espacio adecuado, se filtra solo si el modelo de ruido lo justifica, se segmenta, se aplica morfología con escala documentada y se calculan forma/orientación. El resultado incluye métricas y una visualización superpuesta. Después se cambia iluminación/exposición para observar qué parte del pipeline deja de ser estable.

**Proyecto de features:** una cámara/móvil recorre una escena texturada. Se detectan features, se describen, se forman matches y RANSAC estima un modelo. Se comparan escenas planas/no planas. En vídeo se mantienen tracks y se observan fallos por motion blur, repetición y falta de textura.

**Proyecto estéreo:** dos cámaras simuladas en Gazebo o un dataset calibrado entregan pares sincronizados. Se rectifica, calcula disparidad, valida consistencia y transforma a nube. Se conoce ground truth de algunos planos/distancias para obtener error. Open3D se usará después para visualizar/filtrar la nube, pero aquí el objetivo será cómo se obtiene la geometría a partir de imágenes.

**Proyecto puente a SLAM:** no se implementará un SLAM dentro de OpenCV. Se generará una secuencia de observaciones (keypoints, matches, poses relativas/PnP, puntos triangulados) para identificar qué información recibe un frontend. La hoja SLAM explicará gestión temporal, mapa, optimización y loop closure; ORB-SLAM3 mostrará la arquitectura real.

Todos los proyectos tendrán modo con datos guardados para que puedan ejecutarse sin Gazebo/ROS 2. Así la infraestructura robótica aporta un ejemplo realista pero no se convierte en una dependencia pedagógica de OpenCV.


### Implementación práctica prevista para la segunda pasada

Este apartado quedará acompañado por una implementación didáctica completa de **proyecto integrador de percepción visual**. En esta primera pasada no se desarrolla todavía el programa: se deja especificado su objetivo para que la implementación futura nazca de la teoría y no al revés.

**El programa deberá:**
1. definir dos escenarios: uno 2D/segmentación y otro geométrico/multivista;
2. usar datos reales y, cuando aporte valor, datos repetibles de Gazebo;
3. hacer que cada etapa pueda activarse/desactivarse para observar dependencia entre bloques;
4. guardar ground truth disponible y métricas por etapa;
5. exportar los productos intermedios que servirán de entrada a Open3D o SLAM.

**Implementaciones previstas:**

- **Python + OpenCV:** misma experiencia conceptual que la versión C++, con una interfaz sencilla para estudiar parámetros.
- **C++17 + OpenCV:** equivalente funcional, construido con CMake y sin ocultar las estructuras relevantes del algoritmo.
- **Escenario opcional de Gazebo/ROS 2:** se podrá usar únicamente como generador/transporte de datos. La wiki explicará la percepción, no ROS 2.

**Recursos visuales que deberá generar:**
- vídeo final de cada pipeline;
- diagrama de etapas con tiempos/errores;
- nube dispersa y trayectoria/poses cuando proceda;
- carpeta de resultados regenerable desde un único comando.

**Criterios de validación:**
- no explicar ROS 2/Gazebo como materia en esta wiki;
- mantener los ejemplos lo bastante modulares para sustituir la fuente simulada por una cámara real.

> Cuando se realice la segunda pasada se sustituirá esta especificación por fragmentos cortos de Python/C++, explicación de las llamadas a la API, enlaces a los programas completos y los resultados generados.

---

## ✅ Estado de esta primera pasada

Esta hoja deja terminada la **estructura teórica** y recupera el material útil de la wiki anterior, incluidas sus imágenes históricas. La segunda pasada deberá convertir cada bloque `Implementación práctica prevista` en programas reales Python/C++, resultados reproducibles e imágenes/vídeos comentados.

Los programas antiguos del repositorio permanecen como **legacy** y no se consideran la implementación oficial de esta hoja.

### Siguientes lecturas

- [Open3D →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D) — nubes de puntos, registro y reconstrucción geométrica.
- [SLAM →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM) — estimación conjunta de trayectoria y mapa.
- [ORB-SLAM3 →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3) — implementación C++ concreta y arquitectura interna.
- [Reconocimiento de Patrones →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones) — hoja independiente pendiente de migración futura a IA.

[⬆️ Volver al índice](#indice)
