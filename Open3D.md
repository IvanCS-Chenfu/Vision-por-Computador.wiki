<a id="inicio-open3d"></a>

# Open3D

> Procesamiento geométrico 3D con Open3D: nubes de puntos, registro, reconstrucción e integración RGB-D.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | Open3D |
| Nivel | Básico → Avanzado |
| Entorno | Ubuntu 24.04 LTS |
| C++ | C++17 + CMake |
| Lenguajes | Python y C++ |
| Aplicaciones | Percepción, reconstrucción, navegación, localización y robótica |

## 🧭 Antes de leer esta hoja

- [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV) para adquisición, calibración, estéreo y profundidad.
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) como referencia matemática canónica.

---

<a id="indice"></a>

## 📑 Índice general

- [1. Fundamentos de percepción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#1-fundamentos)
- [1.1. Nubes de puntos y atributos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#1-1-nubes)
- [1.2. Lectura y visualización](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#1-2-io)
- [2. RGB-D, profundidad y frames](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#2-rgbd)
- [2.1. RGB-D → nube](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#2-1-rgbd-nube)
- [2.2. Transformaciones 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#2-2-transformaciones)
- [3. Geometría local y limpieza](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(2)#3-geometria-local)
- [3.1. KD-tree y vecindarios](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(2)#3-1-kdtree)
- [3.2. Normales](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(2)#3-2-normales)
- [3.3. Submuestreo y outliers](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(2)#3-3-filtrado)
- [3.4. FPFH](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(2)#3-4-fpfh)
- [4. Registro de nubes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(3)#4-registro)
- [4.1. Registro global](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(3)#4-1-global)
- [4.2. ICP](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(3)#4-2-icp)
- [4.3. Colored ICP](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(3)#4-3-color)
- [5. Registro multiway y pose graph](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(3)#5-multiway)
- [6. Reconstrucción de superficies](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(4)#6-superficies)
- [6.1. Alpha/BPA/Poisson](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(4)#6-1-metodos)
- [7. Integración volumétrica y robótica](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(4)#7-volumetrica)
- [7.1. TSDF](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(4)#7-1-tsdf)
- [7.2. Mallas y ray casting](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(4)#7-2-mallas)
- [7.3. Sensor simulado Gazebo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(4)#7-3-gazebo)

---

## 🧠 Mapa general de la hoja

```mermaid
flowchart LR
A[RGB / Depth / PLY] --> B[PointCloud]
B --> C[Filtrado + normales]
C --> D[FPFH / correspondencias]
D --> E[Registro global]
E --> F[ICP]
F --> G[Pose graph]
G --> H[TSDF / Mesh]
click A "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#6-2-estereo"
click G "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM"
```

<a id="1-fundamentos"></a>

# 1. Fundamentos de percepción 3D

Open3D organiza geometría 3D en nubes de puntos, mallas, imágenes RGB-D, estructuras espaciales y módulos de registro. Una nube es un conjunto no estructurado de posiciones $\mathbf p_i\in\mathbb R^3$ al que pueden asociarse color, normal u otros atributos. A diferencia de una imagen, dos puntos consecutivos en memoria no tienen por qué ser vecinos geométricos.
### Bibliografía y enlaces de interés

- [Open3D documentation](https://www.open3d.org/docs/release/) — Documentación oficial.
- [Open3D paper](https://arxiv.org/abs/1801.09847) — Diseño y objetivos de la biblioteca.
- [Open3D GitHub](https://github.com/isl-org/Open3D) — Código fuente y ejemplos oficiales.

<a id="1-1-nubes"></a>

## 1.1. Nubes de puntos y atributos

La densidad y distribución de puntos dependen del sensor y de la proyección. Un depth camera genera muestreo organizado por píxel, pero al convertirse a `PointCloud` normalmente se trabaja como geometría 3D no estructurada. Unidades coherentes son esenciales: muchos datasets usan metros, mientras algunas imágenes de profundidad almacenan milímetros como enteros.

Los atributos deben transformarse correctamente: posiciones usan transformación rígida completa; normales solo la parte rotacional (y normalización). El color no cambia al mover el frame.

### Implementación mínima con la API

Python:

```python
pc=o3d.geometry.PointCloud(o3d.utility.Vector3dVector(points))
```

C++:

```cpp
auto pc=std::make_shared<open3d::geometry::PointCloud>();
pc->points_.push_back(Eigen::Vector3d(x,y,z));
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/01_fundamentos)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/01_fundamentos/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/01_fundamentos/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/01_fundamentos/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="1-2-io"></a>

## 1.2. Lectura y visualización

PLY, PCD, OBJ/STL y formatos similares tienen capacidades distintas. Antes de procesar hay que comprobar si el archivo contiene color, normales y qué unidad utiliza. La visualización es una herramienta de diagnóstico, no una métrica: dos nubes pueden parecer alineadas desde una cámara y tener error significativo en profundidad.

Para pruebas automatizadas conviene guardar transformaciones, fitness, RMSE y conteos de inliers junto con las capturas.

<a id="2-rgbd"></a>

# 2. RGB-D, profundidad y frames

Una imagen de profundidad asigna una distancia a cada píxel válido. Para reconstruir coordenadas 3D se necesitan intrínsecos; para fusionar frames se necesita además la pose de cada cámara. La proyección y calibración se desarrollan en [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-formacion-geometrica); la composición de frames en [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n).

### Bibliografía y enlaces de interés

- [Open3D RGBD](https://www.open3d.org/docs/release/tutorial/geometry/rgbd_image.html) — Creación y uso de RGBDImage.
- [TUM RGB-D](https://cvg.cit.tum.de/data/datasets/rgbd-dataset) — Dataset para RGB-D y SLAM.

<a id="2-1-rgbd-nube"></a>

## 2.1. De RGB-D a nube de puntos

Para un píxel $(u,v)$ con profundidad $Z$, el pinhole produce $X=(u-c_x)Z/f_x$ e $Y=(v-c_y)Z/f_y$. `create_from_rgbd_image` aplica esta relación, el factor de escala de profundidad y un truncado máximo. Un `depth_scale` incorrecto genera una nube geométricamente similar pero con escala falsa.

El color debe estar sincronizado y registrado respecto a depth. En sensores donde RGB y depth proceden de cámaras físicas distintas, la alineación exige extrínsecos adicionales.

### Implementación mínima con la API

Python:

```python
rgbd=o3d.geometry.RGBDImage.create_from_color_and_depth(color,depth,depth_scale=1000.0)
```

C++:

```cpp
auto rgbd=open3d::geometry::RGBDImage::CreateFromColorAndDepth(color,depth,1000.0,4.0,false);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/02_rgbd)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/02_rgbd/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/02_rgbd/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/02_rgbd/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="2-2-transformaciones"></a>

## 2.2. Transformaciones y sistemas de referencia

Una nube capturada en el frame de la cámara debe transformarse a un frame común antes de fusionarse. `PointCloud.transform(T)` aplica una matriz homogénea. La semántica de $T$ —origen y destino— debe anotarse explícitamente; Open3D no puede inferirla.

La teoría de $SE(3)$, composición e inversión no se duplica: consulta [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n). Aquí importa verificar la convención de pose de cada dataset o algoritmo antes de aplicar la matriz.

### Implementación mínima con la API

Python:

```python
pc.transform(T)
```

C++:

```cpp
pc->Transform(T);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/03_transformaciones)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/03_transformaciones/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/03_transformaciones/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/03_transformaciones/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.


### Organización de datos y unidades

Antes de llamar a un algoritmo 3D, registrar en un pequeño bloque de metadatos:

| Campo | Ejemplo |
|---|---|
| frame | `camera_depth_optical` |
| unidad | m |
| timestamp | 168... s |
| intrínsecos | `fx, fy, cx, cy` |
| profundidad inválida | 0 / NaN según origen |
| rango útil | 0.3–5 m |
| color | RGB normalizado o uint8 |

La mayoría de fallos “misteriosos” de escala proceden de mezclar mm/m o de una matriz de pose interpretada al revés.

### De píxel a rayo

Para un modelo pinhole sin distorsión, el rayo normalizado asociado a un píxel es

```math
\mathbf r = K^{-1}\begin{bmatrix}u\\v\\1\end{bmatrix}.
```

Si la profundidad representa coordenada $Z$ en cámara, se escala el rayo según la convención correspondiente. Algunos sensores/API pueden representar distancia euclídea sobre el rayo; comprobar la definición antes de convertir.

### Frames al integrar nubes

Si $T_{wc}$ transforma puntos de cámara a mundo:

```math
\mathbf p_w=T_{wc}\mathbf p_c.
```

Si el dataset entrega $T_{cw}$, debe invertirse. La hoja de Matrices de Transformación es la referencia para esta operación; Open3D solo aplica la matriz que recibe.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Open3D-(2) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(2))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(2))

---

[⬆️ Volver al índice de esta página](#indice)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)
