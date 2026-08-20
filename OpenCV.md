<a id="inicio-opencv"></a>

# OpenCV

> Visión 2D y geometría multivista con OpenCV, desde la representación de una imagen hasta reconstrucción y puente hacia SLAM.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | OpenCV |
| Nivel | Básico → Avanzado |
| Entorno | Ubuntu 24.04 LTS |
| C++ | C++17 + CMake |
| Lenguajes | Python y C++ |
| Aplicaciones | Percepción, reconstrucción, navegación, localización y robótica |

## 🧭 Antes de leer esta hoja

- [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) y [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp) para detalles del lenguaje.
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) para transformaciones, frames y coordenadas homogéneas.

---

<a id="indice"></a>

## 📑 Índice general

- [1. Fundamentos de visión y OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-fundamentos)
- [1.1. Imagen digital, matrices y coordenadas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-1-imagen-digital)
- [1.2. Lectura, escritura y vídeo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-2-io)
- [1.3. Adquisición y cámaras](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#1-3-adquisicion)
- [2. Formación de imagen y calibración](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-formacion)
- [2.1. Modelo pinhole y proyección](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-1-pinhole)
- [2.2. Intrínsecos, extrínsecos y distorsión](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-2-parametros)
- [2.3. Calibración de cámara](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-3-calibracion)
- [2.4. Corrección, PnP y pose](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-4-pnp)
- [3. Procesamiento de imagen](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(2)#3-procesamiento)
- [3.1. Espacios de color e histogramas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(2)#3-1-color)
- [3.2. Convolución, filtrado y ruido](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(2)#3-2-filtrado)
- [3.3. Gradientes y bordes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(2)#3-3-bordes)
- [3.4. Morfología](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(2)#3-4-morfologia)
- [3.5. Transformaciones geométricas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(2)#3-5-transformaciones)
- [4. Segmentación, regiones y formas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(3)#4-segmentacion)
- [4.1. Umbralización](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(3)#4-1-umbral)
- [4.2. Componentes, contornos y momentos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(3)#4-2-contornos)
- [4.3. Hough](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(3)#4-3-hough)
- [4.4. Qué significa describir una región](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(3)#4-4-descriptores)
- [5. Características locales y seguimiento](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4)#5-caracteristicas)
- [5.1. Harris y Shi-Tomasi](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4)#5-1-esquinas)
- [5.2. FAST](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4)#5-2-fast)
- [5.3. SIFT](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4)#5-3-sift)
- [5.4. ORB](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4)#5-4-orb)
- [5.5. Matching, RANSAC y homografía](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4)#5-5-matching)
- [5.6. Flujo óptico](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4)#5-6-flujo)
- [6. Geometría multivista y reconstrucción](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(5)#6-multivista)
- [6.1. Geometría epipolar](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(5)#6-1-epipolar)
- [6.2. Estéreo, rectificación y disparidad](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(5)#6-2-estereo)
- [6.3. Profundidad y triangulación](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(5)#6-3-triangulacion)
- [6.4. Puente a odometría visual y SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(5)#6-4-vo)
- [7. Ingeniería de una tubería de percepción](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(5)#7-ingenieria)

---

## 🧠 Mapa general de la hoja

```mermaid
flowchart LR
A[Imagen / vídeo] --> B[Calibración]
B --> C[Procesamiento]
C --> D[Segmentación]
C --> E[Features]
E --> F[Matching]
F --> G[Geometría multivista]
G --> H[Profundidad / 3D]
H --> I[Open3D]
F --> J[SLAM]
click I "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D"
click J "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM"
```

<a id="1-fundamentos"></a>

# 1. Fundamentos de visión y OpenCV

La visión por computador convierte medidas de intensidad, color y profundidad en información geométrica o semántica útil. OpenCV proporciona estructuras de datos y algoritmos, pero la API no sustituye la comprensión del modelo físico: una función puede devolver números válidos y, sin embargo, representar una pose, una distancia o una correspondencia incorrectas si las convenciones no coinciden.

Esta hoja utiliza OpenCV como herramienta de percepción. La sintaxis de Python y C++ se explica solo cuando afecta al algoritmo; para el lenguaje se debe consultar la wiki de [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) o [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp).

### Bibliografía y enlaces de interés

- [OpenCV documentation](https://docs.opencv.org/4.x/) — Referencia oficial de módulos y API.
- [Computer Vision: Algorithms and Applications](https://szeliski.org/Book/) — Texto de referencia de Richard Szeliski; fundamentos y aplicaciones.
- [Learning OpenCV](https://www.oreilly.com/library/view/learning-opencv-3/9781491937983/) — Referencia práctica para relacionar teoría y API.

<a id="1-1-imagen-digital"></a>

## 1.1. Imagen digital, matrices y coordenadas

Una imagen monocroma puede modelarse como una función discreta $I(u,v)$; una imagen de color añade una dimensión de canal. En OpenCV el origen de coordenadas de imagen está en la esquina superior izquierda, $u$ crece hacia la derecha y $v$ hacia abajo. Esta convención no debe confundirse con un frame cartesiano 3D.

En Python una imagen suele exponerse como `numpy.ndarray`; en C++ como `cv::Mat`. La profundidad (`uint8`, `float32`, etc.), el número de canales y el rango físico de los valores son parte del dato. Convertir de `uint8` a `float` no normaliza automáticamente a $[0,1]$.

Una ROI normalmente es una vista sobre la misma memoria. Esto es útil para evitar copias, pero también significa que modificar la ROI puede modificar la imagen original. En C++, la gestión de memoria de `cv::Mat` utiliza conteo de referencias; `clone()` fuerza una copia independiente.

### Implementación mínima con la API

Python:

```python
img = np.zeros((480, 640, 3), np.uint8)
roi = img[100:300, 200:400]
```

C++:

```cpp
cv::Mat img(480, 640, CV_8UC3);
cv::Mat roi = img(cv::Rect(200,100,200,200));
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/01_fundamentos)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/01_fundamentos/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/01_fundamentos/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/01_fundamentos/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="1-2-io"></a>

## 1.2. Lectura, escritura y vídeo

`imread` decodifica un archivo; `imwrite` vuelve a codificarlo. El formato de archivo y el formato de memoria son cosas distintas. JPEG es con pérdida; PNG suele ser preferible para máscaras, mapas de profundidad cuantizados o resultados que se compararán píxel a píxel. Para vídeo, `VideoCapture` abstrae cámaras, archivos y algunos backends, mientras `VideoWriter` depende de codec, contenedor, FPS y tamaño.

Una tubería robusta comprueba siempre si la lectura ha funcionado, conserva timestamps cuando importan y separa la adquisición del procesamiento. En robótica esto permite que el mismo algoritmo consuma una cámara real, un vídeo o un sensor simulado sin reescribirse.

### Implementación mínima con la API

Python:

```python
cap = cv2.VideoCapture(0)
ok, frame = cap.read()
```

C++:

```cpp
cv::VideoCapture cap(0);
cv::Mat frame; bool ok = cap.read(frame);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/02_adquisicion)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/02_adquisicion/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/02_adquisicion/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/02_adquisicion/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="1-3-adquisicion"></a>

## 1.3. Adquisición y cámaras

Una cámara no entrega “la escena”, sino una señal afectada por exposición, ganancia, balance de blancos, rolling/global shutter, óptica, resolución, ruido y sincronización. Por ello, antes de comparar algoritmos conviene fijar la configuración de captura o registrarla junto con los datos.

En ejemplos robóticos puede utilizarse Gazebo y ROS 2 únicamente como infraestructura para producir y transportar imágenes. La hoja no enseña topics, nodos ni QoS: el objeto de estudio es cómo influyen frecuencia, intrínsecos, ruido, blur o latencia en la percepción.

**Regla práctica:** si un resultado cambia al repetir el experimento, primero comprobar adquisición y sincronización antes de ajustar umbrales del algoritmo.

<a id="2-formacion"></a>

# 2. Formación de imagen y calibración

La geometría de cámara conecta un punto del mundo con sus coordenadas de imagen. Las transformaciones rígidas y coordenadas homogéneas se consideran conocimiento canónico de [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n); aquí se usan aplicadas a visión.

### Bibliografía y enlaces de interés

- [Multiple View Geometry](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Hartley & Zisserman: geometría proyectiva y multivista.
- [OpenCV camera calibration](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html) — Tutorial oficial de calibración.
- [Zhang 2000](https://www.microsoft.com/en-us/research/publication/a-flexible-new-technique-for-camera-calibration/) — Método planar usado ampliamente para calibración.

<a id="2-1-pinhole"></a>

## 2.1. Modelo pinhole y proyección

En el modelo pinhole ideal, un punto 3D expresado en el frame de cámara $\mathbf{X}_c=(X,Y,Z)^T$ se proyecta como $x=X/Z$, $y=Y/Z$. La matriz intrínseca transforma coordenadas normalizadas a píxel:

```math
s\begin{bmatrix}u\\v\\1\end{bmatrix}=
\mathbf K[\mathbf R\mid\mathbf t]\begin{bmatrix}X_w\\Y_w\\Z_w\\1\end{bmatrix},\qquad
\mathbf K=\begin{bmatrix}f_x&s&c_x\\0&f_y&c_y\\0&0&1\end{bmatrix}.
```

La división por $Z$ explica la perspectiva y también una fuente de inestabilidad: puntos muy próximos al plano $Z=0$ no tienen una proyección útil. `projectPoints` implementa esta cadena e incorpora distorsión cuando se proporcionan coeficientes.

### Implementación mínima con la API

Python:

```python
uv, _ = cv2.projectPoints(points3d, rvec, tvec, K, dist)
```

C++:

```cpp
cv::projectPoints(points3d, rvec, tvec, K, dist, uv);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/03_modelo_camara)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/03_modelo_camara/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/03_modelo_camara/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/03_modelo_camara/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="2-2-parametros"></a>

## 2.2. Intrínsecos, extrínsecos y distorsión

Los **intrínsecos** describen cómo la cámara convierte rayos en píxeles; los **extrínsecos** sitúan un frame respecto a otro. Cambiar la resolución o aplicar cropping puede cambiar $f_x,f_y,c_x,c_y$ aun usando la misma lente. Los coeficientes de distorsión modelan desviaciones del pinhole, típicamente radial y tangencial; las cámaras fisheye requieren un modelo distinto.

No se debe llamar “matriz de cámara” indistintamente a $K$, a $[R|t]$ y a $P=K[R|t]$. Nombrar el frame de origen y destino evita buena parte de los errores de visión 3D.

<a id="2-3-calibracion"></a>

## 2.3. Calibración de cámara

Calibrar significa estimar parámetros que minimizan el error de reproyección sobre observaciones conocidas. Con un patrón planar se detectan puntos 2D y se asocian a coordenadas 3D del tablero. `calibrateCamera` devuelve intrínsecos, distorsión y una pose por captura.

El RMS global no basta para validar una calibración. Conviene revisar: distribución del patrón por toda la imagen, variedad de orientaciones/distancias, error por imagen, estabilidad de los parámetros y calidad de la corrección en los bordes. Un tablero fotografiado siempre frontal y centrado produce un problema peor condicionado.

### Implementación mínima con la API

Python:

```python
rms, K, dist, rvecs, tvecs = cv2.calibrateCamera(objpoints, imgpoints, size, None, None)
```

C++:

```cpp
double rms = cv::calibrateCamera(objpoints, imgpoints, size, K, dist, rvecs, tvecs);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/04_calibracion)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/04_calibracion/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/04_calibracion/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/04_calibracion/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="2-4-pnp"></a>

## 2.4. Corrección, PnP y pose

`undistort` o los mapas producidos por `initUndistortRectifyMap` corrigen la distorsión según una calibración. `solvePnP` resuelve la pose de una cámara/objeto a partir de correspondencias 3D–2D; su resultado debe interpretarse con cuidado porque la convención de la transformación depende de qué puntos se expresaron en qué frame.

Para correspondencias con outliers se prefiere `solvePnPRansac`. Después se puede refinar y medir el error de reproyección. En robótica, PnP aparece en localización respecto a landmarks, seguimiento de objetos, fiduciales y SLAM.

> Para composición/inversión de poses consulta la hoja canónica de Matrices de Transformación; aquí no se vuelve a derivar esa teoría.


### Profundización técnica: calibración como problema de estimación

Una calibración planar puede entenderse en dos niveles. Primero se obtiene una solución algebraica a partir de homografías entre el plano del patrón y la imagen; después se refinan todos los parámetros minimizando error de reproyección no lineal. El método de Zhang aprovecha varias vistas de un plano para imponer restricciones sobre los intrínsecos sin conocer previamente la pose del tablero en cada captura.

Para cada observación $j$ de un punto $i$ se puede definir el residual

```math
\mathbf r_{ij}=\mathbf u_{ij}^{obs}-\pi(\mathbf K,\mathbf d,\mathbf T_{cw,j},\mathbf X_i),
```

donde $\pi$ incluye proyección y distorsión. La calibración refinada minimiza la suma de $\|\mathbf r_{ij}\|^2$. Esta interpretación explica por qué una detección incorrecta de esquinas contamina parámetros y por qué conviene revisar el error **por vista**, no solo un RMS global.

#### Diseño de una captura de calibración

| Decisión | Motivo |
|---|---|
| cubrir centro y esquinas del sensor | observar distorsión e intrínsecos en todo el FOV |
| variar inclinación del patrón | mejorar condicionamiento de homografías |
| variar distancia | desacoplar parámetros y observar distintas escalas |
| evitar blur | no introducir incertidumbre grande en esquinas |
| mantener patrón plano y medida conocida | preservar la geometría de referencia |
| usar muchas imágenes diversas, no muchas casi iguales | diversidad geométrica > redundancia |

#### Validación posterior

1. Proyectar de nuevo todos los puntos y dibujar vectores de error.
2. Buscar estructura espacial en los residuales: un patrón sistemático sugiere modelo de distorsión inadecuado.
3. Repetir calibración retirando una vista y comprobar estabilidad de $K$.
4. Probar `undistort` en líneas rectas cerca de bordes.
5. Si se utilizará stereo o cámara–IMU, validar también los extrínsecos; una buena calibración monocular no garantiza una buena calibración conjunta.

### Convenciones que deben aparecer en cada ejemplo 3D

- `T_ab` significa explícitamente “transforma coordenadas de `b` a `a`” o la convención elegida; no usar nombres ambiguos.
- Los píxeles se escriben `(u,v)` y los índices NumPy `[v,u]` para recordar el cambio de orden.
- La profundidad se expresa con unidad indicada (`m`, `mm`) y nunca se deduce por el tipo entero.
- `rvec/tvec` de OpenCV se convierten a una transformación homogénea solo después de confirmar qué frame describe el objeto y cuál la cámara.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [OpenCV-(2) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(2))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(2))

---

[⬆️ Volver al índice de esta página](#indice)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)
