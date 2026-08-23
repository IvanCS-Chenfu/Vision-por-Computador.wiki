<a id="inicio"></a>

# Open3D

> Desarrolla percepción geométrica 3D con nubes de puntos, RGB-D, transformaciones, normales, registro, pose graphs, superficies, TSDF y pipelines robóticos, conectando cada concepto con el código del repositorio.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | Open3D |
| Nivel | Intermedio → Avanzado |
| Requisitos | Reconstrucción 3D y matrices de transformación |
| Herramientas | Open3D · Python · C++17 |
| Repositorio práctico | [Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) |
| Aplicaciones | Percepción, procesamiento visual, geometría y robótica según el contenido de la hoja |

---

## 🧭 Antes de leer esta página

Para aprovechar la hoja conviene tener presentes los conceptos relacionados que ya están desarrollados en el ecosistema. La teoría transversal se enlaza en lugar de duplicarse.

- [Reconstrucción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-reconstruccion)
- [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — cuando aparezcan cambios de sistema de referencia, poses u homografías.

---

<a id="indice"></a>

## 📑 Índice

- [1. Fundamentos de percepción 3D y representación geométrica](#1-fundamentos-de-percepcion-3d-y-representacion-geometrica)
  - [1.1. Qué representa una nube de puntos](#1-1-que-representa-una-nube-de-puntos)
  - [1.2. Datos, atributos y modelos de Open3D](#1-2-datos-atributos-y-modelos-de-open3d)
  - [1.3. Unidades, escala, precisión y calidad de la medida](#1-3-unidades-escala-precision-y-calidad-de-la-medida)
  - [1.4. Entrada, salida y visualización como diagnóstico](#1-4-entrada-salida-y-visualizacion-como-diagnostico)
  - [1.5. De la medida discreta a la geometría](#1-5-de-la-medida-discreta-a-la-geometria)
- [2. Adquisición 3D: profundidad, RGB-D y LiDAR](#2-adquisicion-3d-profundidad-rgb-d-y-lidar)
  - [2.1. Qué significa una imagen de profundidad](#2-1-que-significa-una-imagen-de-profundidad)
  - [2.2. De RGB-D a nube de puntos](#2-2-de-rgb-d-a-nube-de-puntos)
  - [2.3. Sincronización, registro RGB-depth y datos inválidos](#2-3-sincronizacion-registro-rgb-depth-y-datos-invalidos)
  - [2.4. Frames, extrínsecos y transformación a un sistema común](#2-4-frames-extrinsecos-y-transformacion-a-un-sistema-comun)
  - [2.5. Nubes procedentes de LiDAR](#2-5-nubes-procedentes-de-lidar)
  - [2.6. Sensores simulados y adquisición reproducible](#2-6-sensores-simulados-y-adquisicion-reproducible)
- [3. Estructuras espaciales y geometría local](#3-estructuras-espaciales-y-geometria-local)
  - [3.1. Vecindarios, KD-tree, voxel grid y octree](#3-1-vecindarios-kd-tree-voxel-grid-y-octree)
  - [3.2. Estimación y orientación de normales](#3-2-estimacion-y-orientacion-de-normales)
  - [3.3. Covarianza local, curvatura y saliencia geométrica](#3-3-covarianza-local-curvatura-y-saliencia-geometrica)
  - [3.4. Distancias, cajas envolventes y convex hull](#3-4-distancias-cajas-envolventes-y-convex-hull)
  - [3.5. Visibilidad y hidden point removal](#3-5-visibilidad-y-hidden-point-removal)
- [4. Limpieza, submuestreo y segmentación geométrica](#4-limpieza-submuestreo-y-segmentacion-geometrica)
  - [4.1. Submuestreo y elección de la escala de trabajo](#4-1-submuestreo-y-eleccion-de-la-escala-de-trabajo)
  - [4.2. Eliminación estadística y radial de outliers](#4-2-eliminacion-estadistica-y-radial-de-outliers)
  - [4.3. Segmentación de planos con RANSAC](#4-3-segmentacion-de-planos-con-ransac)
  - [4.4. Parches planares y clustering DBSCAN](#4-4-parches-planares-y-clustering-dbscan)
  - [4.5. ROI, selección y organización de una nube](#4-5-roi-seleccion-y-organizacion-de-una-nube)
  - [4.6. Diseño de un preprocesado 3D](#4-6-diseno-de-un-preprocesado-3d)
- [5. Keypoints y descriptores geométricos 3D](#5-keypoints-y-descriptores-geometricos-3d)
  - [5.1. Puntos de interés 3D e ISS](#5-1-puntos-de-interes-3d-e-iss)
  - [5.2. PFH y FPFH](#5-2-pfh-y-fpfh)
  - [5.3. Correspondencias en espacio de descriptor](#5-3-correspondencias-en-espacio-de-descriptor)
  - [5.4. Consistencia geométrica y rechazo de asociaciones falsas](#5-4-consistencia-geometrica-y-rechazo-de-asociaciones-falsas)
  - [5.5. Degeneraciones, simetrías y elección de escala](#5-5-degeneraciones-simetrias-y-eleccion-de-escala)
- [6. Registro par a par de nubes de puntos](#6-registro-par-a-par-de-nubes-de-puntos)
  - [6.1. Formulación, observabilidad y función de coste](#6-1-formulacion-observabilidad-y-funcion-de-coste)
  - [6.2. Registro global con FPFH, RANSAC y FGR](#6-2-registro-global-con-fpfh-ransac-y-fgr)
  - [6.3. ICP point-to-point](#6-3-icp-point-to-point)
  - [6.4. Point-to-plane, Generalized ICP y Colored ICP](#6-4-point-to-plane-generalized-icp-y-colored-icp)
  - [6.5. ICP multiescala, kernels robustos y convergencia](#6-5-icp-multiescala-kernels-robustos-y-convergencia)
  - [6.6. Fitness, RMSE e información: cómo evaluar un registro](#6-6-fitness-rmse-e-informacion-como-evaluar-un-registro)
- [7. Registro multiway y optimización de pose graphs](#7-registro-multiway-y-optimizacion-de-pose-graphs)
  - [7.1. Por qué acumular transformaciones produce drift](#7-1-por-que-acumular-transformaciones-produce-drift)
  - [7.2. Nodos, aristas y restricciones de un pose graph](#7-2-nodos-aristas-y-restricciones-de-un-pose-graph)
  - [7.3. Aristas de odometría y cierres no fiables](#7-3-aristas-de-odometria-y-cierres-no-fiables)
  - [7.4. Optimización global y matrices de información](#7-4-optimizacion-global-y-matrices-de-informacion)
  - [7.5. Relación con SLAM](#7-5-relacion-con-slam)
- [8. Reconstrucción de superficies y tratamiento de mallas](#8-reconstruccion-de-superficies-y-tratamiento-de-mallas)
  - [8.1. De muestras discretas a una superficie](#8-1-de-muestras-discretas-a-una-superficie)
  - [8.2. Alpha Shapes, Ball Pivoting y Poisson](#8-2-alpha-shapes-ball-pivoting-y-poisson)
  - [8.3. Topología, normales y orientación de la malla](#8-3-topologia-normales-y-orientacion-de-la-malla)
  - [8.4. Limpieza, suavizado y simplificación](#8-4-limpieza-suavizado-y-simplificacion)
  - [8.5. Muestreo de puntos desde una malla](#8-5-muestreo-de-puntos-desde-una-malla)
  - [8.6. Selección del método de reconstrucción](#8-6-seleccion-del-metodo-de-reconstruccion)
- [9. Integración volumétrica y reconstrucción densa](#9-integracion-volumetrica-y-reconstruccion-densa)
  - [9.1. Occupancy, SDF y TSDF](#9-1-occupancy-sdf-y-tsdf)
  - [9.2. Integración TSDF de secuencias RGB-D](#9-2-integracion-tsdf-de-secuencias-rgb-d)
  - [9.3. Error de pose y consistencia volumétrica](#9-3-error-de-pose-y-consistencia-volumetrica)
  - [9.4. VoxelBlockGrid, Tensor API y reconstrucción escalable](#9-4-voxelblockgrid-tensor-api-y-reconstruccion-escalable)
  - [9.5. Extracción de nube y malla](#9-5-extraccion-de-nube-y-malla)
  - [9.6. Fallos típicos de una reconstrucción densa](#9-6-fallos-tipicos-de-una-reconstruccion-densa)
- [10. Ray casting, consultas de distancia y representaciones volumétricas](#10-ray-casting-consultas-de-distancia-y-representaciones-volumetricas)
  - [10.1. RaycastingScene y geometría de rayos](#10-1-raycastingscene-y-geometria-de-rayos)
  - [10.2. Distancia, signed distance y puntos más cercanos](#10-2-distancia-signed-distance-y-puntos-mas-cercanos)
  - [10.3. Profundidad sintética y validación geométrica](#10-3-profundidad-sintetica-y-validacion-geometrica)
  - [10.4. Voxel grids y octrees](#10-4-voxel-grids-y-octrees)
  - [10.5. Aplicaciones en percepción y simulación](#10-5-aplicaciones-en-percepcion-y-simulacion)
- [11. Pipelines de percepción 3D para robótica](#11-pipelines-de-percepcion-3d-para-robotica)
  - [11.1. Pipeline RGB-D](#11-1-pipeline-rgb-d)
  - [11.2. Pipeline LiDAR](#11-2-pipeline-lidar)
  - [11.3. Ejemplo con Gazebo y transporte ROS 2](#11-3-ejemplo-con-gazebo-y-transporte-ros-2)
  - [11.4. Datasets, métricas y reproducibilidad](#11-4-datasets-metricas-y-reproducibilidad)
  - [11.5. Conexión con OpenCV, SLAM y ORB-SLAM3](#11-5-conexion-con-opencv-slam-y-orb-slam3)
- [12. Rendimiento, Tensor API y diseño de software 3D](#12-rendimiento-tensor-api-y-diseno-de-software-3d)
  - [12.1. Legacy Geometry frente a Tensor Geometry](#12-1-legacy-geometry-frente-a-tensor-geometry)
  - [12.2. Device, dtype, CPU y aceleración](#12-2-device-dtype-cpu-y-aceleracion)
  - [12.3. Atributos personalizados y conversiones](#12-3-atributos-personalizados-y-conversiones)
  - [12.4. Medición de rendimiento y uso de memoria](#12-4-medicion-de-rendimiento-y-uso-de-memoria)
  - [12.5. Criterios para una implementación mantenible](#12-5-criterios-para-una-implementacion-mantenible)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    ROOT["Open3D"]
    ROOT --> S1["1. Fundamentos de percepción 3D y representación geom…"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#1-fundamentos-de-percepcion-3d-y-representacion-geometrica" "Ir a 1. Fundamentos de percepción 3D y rep…"
    ROOT --> S2["2. Adquisición 3D: profundidad, RGB-D y LiDAR"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#2-adquisicion-3d-profundidad-rgb-d-y-lidar" "Ir a 2. Adquisición 3D: profundidad, RGB-D…"
    ROOT --> S3["3. Estructuras espaciales y geometría local"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#3-estructuras-espaciales-y-geometria-local" "Ir a 3. Estructuras espaciales y geometría…"
    ROOT --> S4["4. Limpieza, submuestreo y segmentación geométrica"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#4-limpieza-submuestreo-y-segmentacion-geometrica" "Ir a 4. Limpieza, submuestreo y segmentaci…"
    ROOT --> S5["5. Keypoints y descriptores geométricos 3D"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#5-keypoints-y-descriptores-geometricos-3d" "Ir a 5. Keypoints y descriptores geométric…"
    ROOT --> S6["6. Registro par a par de nubes de puntos"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#6-registro-par-a-par-de-nubes-de-puntos" "Ir a 6. Registro par a par de nubes de pun…"
    ROOT --> S7["7. Registro multiway y optimización de pose graphs"]
    click S7 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#7-registro-multiway-y-optimizacion-de-pose-graphs" "Ir a 7. Registro multiway y optimización d…"
    ROOT --> S8["8. Reconstrucción de superficies y tratamiento de mal…"]
    click S8 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#8-reconstruccion-de-superficies-y-tratamiento-de-mallas" "Ir a 8. Reconstrucción de superficies y tr…"
    ROOT --> S9["9. Integración volumétrica y reconstrucción densa"]
    click S9 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#9-integracion-volumetrica-y-reconstruccion-densa" "Ir a 9. Integración volumétrica y reconstr…"
    ROOT --> S10["10. Ray casting, consultas de distancia y representac…"]
    click S10 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#10-ray-casting-consultas-de-distancia-y-representaciones-volumetricas" "Ir a 10. Ray casting, consultas de distanc…"
    ROOT --> S11["11. Pipelines de percepción 3D para robótica"]
    click S11 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#11-pipelines-de-percepcion-3d-para-robotica" "Ir a 11. Pipelines de percepción 3D para r…"
    ROOT --> S12["12. Rendimiento, Tensor API y diseño de software 3D"]
    click S12 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#12-rendimiento-tensor-api-y-diseno-de-software-3d" "Ir a 12. Rendimiento, Tensor API y diseño…"
```

---
<a id="1-fundamentos-de-percepcion-3d-y-representacion-geometrica"></a>

# 1. Fundamentos de percepción 3D y representación geométrica

## 📚 Bibliografía y enlaces de interés
- [Open3D 0.19 Documentation](https://www.open3d.org/docs/release/) — referencia principal de la API y de los tutoriales geométricos.
- [Zhou, Park & Koltun — *Open3D: A Modern Library for 3D Data Processing*](https://arxiv.org/abs/1801.09847) — artículo de diseño de la biblioteca.
- [Rusu — *Semantic 3D Object Maps for Everyday Manipulation in Human Living Environments*](https://www2.informatik.uni-freiburg.de/~rusu/publications/RusuPhDThesis.pdf) — referencia extensa para procesamiento de nubes y features 3D.
- [PCL documentation](https://pointclouds.org/documentation/) — referencia complementaria útil para contrastar conceptos clásicos de point clouds.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Fundamentos de percepción 3D y representación geom…"]
    A --> S1["1.1. Qué representa una nube de puntos"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#1-1-que-representa-una-nube-de-puntos" "Ir a 1.1. Qué representa una nube de puntos"
    A --> S2["1.2. Datos, atributos y modelos de Open3D"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#1-2-datos-atributos-y-modelos-de-open3d" "Ir a 1.2. Datos, atributos y modelos de Op…"
    A --> S3["1.3. Unidades, escala, precisión y calidad de la medi…"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#1-3-unidades-escala-precision-y-calidad-de-la-medida" "Ir a 1.3. Unidades, escala, precisión y ca…"
    A --> S4["1.4. Entrada, salida y visualización como diagnóstico"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#1-4-entrada-salida-y-visualizacion-como-diagnostico" "Ir a 1.4. Entrada, salida y visualización…"
    A --> S5["1.5. De la medida discreta a la geometría"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#1-5-de-la-medida-discreta-a-la-geometria" "Ir a 1.5. De la medida discreta a la geome…"
```


Una imagen conserva una estructura de rejilla: el píxel \((u,v)\) tiene vecinos definidos por su posición en la matriz. Una nube de puntos, en cambio, suele representarse como un conjunto de muestras \(\{\mathbf p_i\}\) en \(\mathbb R^3\) sin conectividad explícita. Dos elementos consecutivos del vector pueden estar alejados en el espacio y dos puntos geométricamente próximos pueden ocupar posiciones arbitrarias en memoria. Esta diferencia obliga a construir vecindarios y estructuras espaciales antes de aplicar muchas operaciones que en imagen parecen inmediatas.

El carácter discreto de la nube también cambia la forma de interpretar una superficie. Una pared no aparece como un plano continuo, sino como miles de muestras ruidosas con densidad variable, huecos y posibles outliers. Cualquier estimación de normal, curvatura, correspondencia o superficie depende de **qué escala local** se utilice para interpretar esas muestras.


<a id="1-1-que-representa-una-nube-de-puntos"></a>

## 1.1. Qué representa una nube de puntos

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.1. Qué representa una nube de puntos"]
    A --> I1["1.1.1. Posición no equivale a superficie"]
    A --> I2["1.1.2. Atributos asociados"]
    A --> I3["1.1.3. Nube organizada y no organizada"]
    A --> I4["1.1.4. Densidad y muestreo"]
    A --> I5["Implementación práctica prevista — inspección de una…"]
```


### 1.1.1. Posición no equivale a superficie

Una nube básica contiene posiciones:

```math
\mathcal P=\{\mathbf p_i\}_{i=1}^{N},\qquad
\mathbf p_i=
\begin{bmatrix}
x_i & y_i & z_i
\end{bmatrix}^{T}.
```

Estas coordenadas solo tienen significado si se conoce:

- el **frame** en el que están expresadas;
- la **unidad** de longitud;
- el instante de adquisición cuando la escena o el sensor se mueven;
- la procedencia del punto y el modelo de ruido;
- qué valores se han considerado inválidos o descartados.

Una nube sin estos metadatos puede visualizarse y parecer razonable, pero no es suficiente para una pipeline reproducible.

### 1.1.2. Atributos asociados

A cada punto pueden asociarse propiedades adicionales:

- color RGB;
- normal;
- intensidad o reflectividad;
- timestamp;
- etiqueta de segmentación;
- confianza;
- ring o canal de LiDAR;
- identificador de frame;
- descriptor local.

Open3D clásico expone de forma directa posiciones, colores y normales en `geometry.PointCloud`. La Tensor API permite organizar atributos adicionales de forma más flexible. La presencia de un atributo no garantiza que sea coherente: una normal calculada antes de deformar o filtrar una nube puede quedar desactualizada.

### 1.1.3. Nube organizada y no organizada

Una profundidad obtenida de una cámara tiene inicialmente una correspondencia con la rejilla de píxeles. Si se conserva esa relación, puede hablarse de una estructura organizada: cada muestra 3D procede de un píxel conocido. Al convertirla a una lista convencional de puntos se pierde normalmente esa topología explícita.

La organización es útil para:

- proyectar de nuevo al plano imagen;
- asociar color y profundidad;
- explotar vecindarios de imagen;
- mantener una máscara de validez por píxel.

La representación no organizada es más general y es natural para combinar observaciones de sensores, registrar nubes o procesar LiDAR.

### 1.1.4. Densidad y muestreo

La densidad no suele ser uniforme. En una cámara de profundidad, la separación física entre rayos aumenta con la distancia. En un LiDAR rotatorio, la densidad depende de la resolución angular y del movimiento. En una reconstrucción multivista puede haber regiones observadas desde muchos puntos de vista y otras con muy pocas muestras.

Por eso expresiones como “radio de 5 cm” y “30 vecinos” no son equivalentes. El primero impone una escala física; el segundo impone una cantidad de muestras cuyo tamaño físico puede cambiar.

### Implementación práctica prevista — inspección de una nube y sus metadatos

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. cargar varias nubes de formatos diferentes y mostrar número de puntos, límites espaciales, atributos disponibles y memoria aproximada
2. detectar automáticamente si existen colores y normales, y advertir cuando sus tamaños no coincidan con el número de puntos
3. permitir seleccionar la unidad declarada y convertir de milímetros a metros de forma explícita
4. calcular densidad aproximada mediante distancias a vecinos y comparar regiones cercanas y lejanas al sensor
5. guardar un pequeño informe JSON o YAML con los metadatos utilizados por el resto de la pipeline

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/01_fundamentos_datos/`

**Recursos visuales que deberá generar:**

- captura de una nube coloreada con ejes de coordenadas
- histograma de distancia al vecino más próximo
- tabla de atributos, límites y escala
- comparación visual antes y después de una conversión de unidades controlada

**Criterios de validación:**

- las conversiones de unidad deben ser reversibles dentro de tolerancia numérica
- ningún atributo puede cambiar de longitud sin una operación explícita

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Una nube básica contiene posiciones: Estas coordenadas solo tienen significado si se conoce: Una nube sin estos metadatos puede visualizarse y parecer razonable, pero no es suficiente para una pipeline reproducible.

### ➡️ Siguiente lectura recomendada

Continúa con [1.2. Datos, atributos y modelos de Open3D](#1-2-datos-atributos-y-modelos-de-open3d).

<a id="1-2-datos-atributos-y-modelos-de-open3d"></a>

## 1.2. Datos, atributos y modelos de Open3D

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.2. Datos, atributos y modelos de Open3D"]
    A --> I1["1.2.1. API geométrica clásica"]
    A --> I2["1.2.2. Tensor API"]
    A --> I3["1.2.3. Nube, malla, voxel y volumen"]
    A --> I4["1.2.4. Copias, referencias y mutabilidad"]
```


### 1.2.1. API geométrica clásica

La API histórica de Open3D utiliza objetos como:

- `geometry.PointCloud`;
- `geometry.TriangleMesh`;
- `geometry.LineSet`;
- `geometry.VoxelGrid`;
- `geometry.Octree`;
- `geometry.RGBDImage`.

Es una interfaz muy cómoda para aprendizaje, visualización y gran parte de los algoritmos geométricos. Internamente utiliza estructuras basadas en Eigen y contenedores específicos de Open3D. Para una primera implementación de un algoritmo suele ser la opción más legible.

### 1.2.2. Tensor API

La familia `open3d.t.geometry` representa datos mediante `open3d.core.Tensor`. Esta arquitectura hace explícitos:

- `dtype`;
- dispositivo (`CPU:0`, GPU cuando la compilación lo permite);
- atributos asociados a puntos o vértices;
- operaciones orientadas a pipelines de mayor escala.

No hay que mezclar ambas APIs sin entender las conversiones. Un mismo concepto puede tener funciones con nombres, argumentos o capacidades distintas en legacy y tensor. La wiki utilizará una de ellas de forma consciente en cada ejemplo y lo indicará claramente.

### 1.2.3. Nube, malla, voxel y volumen

Cada representación responde a una pregunta distinta:

| Representación | Describe principalmente | Ventaja | Limitación |
|---|---|---|---|
| Point cloud | muestras de superficie | directa, flexible | sin conectividad |
| Triangle mesh | superficie conectada | render, normales, topología | exige reconstrucción |
| Voxel grid | ocupación discretizada | vecindad volumétrica simple | memoria/resolución |
| Octree | subdivisión adaptativa | multirresolución | estructura más compleja |
| TSDF | superficie implícita en volumen | integración robusta de depth | depende de pose y voxelización |

Un error frecuente es elegir la representación por comodidad de API. El criterio correcto es qué información necesita la tarea.

### 1.2.4. Copias, referencias y mutabilidad

En Python conviene distinguir entre:

- modificar un objeto in-place;
- crear una nube nueva;
- convertir a NumPy y operar sobre una vista o copia;
- transformar una nube solo para visualizarla.

En C++ la propiedad y duración de los objetos importa todavía más. Estos detalles pertenecen al lenguaje y se explicarán en la wiki de Programación; aquí se documentará únicamente qué objeto geométrico representa cada estado de la pipeline.


### 📝 Mini resumen

- La API histórica de Open3D utiliza objetos como: Es una interfaz muy cómoda para aprendizaje, visualización y gran parte de los algoritmos geométricos.

### ➡️ Siguiente lectura recomendada

Continúa con [1.3. Unidades, escala, precisión y calidad de la medida](#1-3-unidades-escala-precision-y-calidad-de-la-medida).

<a id="1-3-unidades-escala-precision-y-calidad-de-la-medida"></a>

## 1.3. Unidades, escala, precisión y calidad de la medida

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.3. Unidades, escala, precisión y calidad de la medi…"]
    A --> I1["1.3.1. La escala es parte del dato"]
    A --> I2["1.3.2. Precisión numérica frente a precisión física"]
    A --> I3["1.3.3. Rango dinámico de profundidad"]
    A --> I4["1.3.4. Condicionamiento geométrico"]
```


### 1.3.1. La escala es parte del dato

Open3D no impone una unidad. Si una nube está en milímetros, `voxel_size=0.02` significa 0.02 milímetros, no 2 centímetros. El algoritmo no puede saber que el usuario esperaba metros.

Por eso cada dataset del repositorio deberá incluir explícitamente:

```text
unidad: m
frame: camera_depth
convención de ejes: ...
origen: ...
rango útil: ...
```

Cuando una nube se obtiene desde depth, la escala de profundidad debe tratarse antes de cualquier registro.

### 1.3.2. Precisión numérica frente a precisión física

Usar `float64` no convierte una medida ruidosa en una medida precisa. Hay que separar:

- **resolución numérica:** precisión del tipo de dato;
- **resolución del sensor:** incremento mínimo observable;
- **exactitud:** proximidad a la geometría real;
- **repetibilidad:** dispersión al repetir la medida;
- **sesgo:** error sistemático;
- **outliers:** medidas incompatibles con el modelo nominal.

La optimización puede reducir ruido aleatorio, pero un sesgo de calibración o una extrínseca incorrecta puede desplazar sistemáticamente todo el mapa.

### 1.3.3. Rango dinámico de profundidad

En cámaras RGB-D la incertidumbre suele crecer con la distancia. En estéreo pasivo, la profundidad depende inversamente de la disparidad y el error puede crecer rápidamente para objetos lejanos. En sensores ToF o structured light aparecen otras fuentes de sesgo: multipath, superficies oscuras, incidencia oblicua o interferencias.

Por tanto, el preprocesado debe poder utilizar un rango útil:

```math
z_{\min}\le z \le z_{\max}
```

y registrar cuántas muestras se descartan.

### 1.3.4. Condicionamiento geométrico

Una nube puede tener muchos puntos y aun así aportar poca información para una transformación. Una pared perfectamente plana restringe bien el movimiento normal al plano, pero ofrece información limitada para determinados movimientos tangenciales o rotaciones según la configuración. La geometría, no solo el número de puntos, determina la observabilidad.


### 📝 Mini resumen

- Open3D no impone una unidad.

### ➡️ Siguiente lectura recomendada

Continúa con [1.4. Entrada, salida y visualización como diagnóstico](#1-4-entrada-salida-y-visualizacion-como-diagnostico).

<a id="1-4-entrada-salida-y-visualizacion-como-diagnostico"></a>

## 1.4. Entrada, salida y visualización como diagnóstico

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.4. Entrada, salida y visualización como diagnóstico"]
    A --> I1["1.4.1. Formatos"]
    A --> I2["1.4.2. Visualizar no valida"]
    A --> I3["1.4.3. Reproducibilidad de la cámara de visualización"]
    A --> I4["Implementación práctica prevista — I/O y visualizador…"]
```


### 1.4.1. Formatos

Los formatos más frecuentes no son intercambiables sin pérdida:

- PLY puede almacenar geometría y atributos;
- PCD es habitual en ecosistemas de point clouds;
- OBJ almacena principalmente mallas y material asociado;
- STL representa triángulos, normalmente sin color;
- glTF/GLB está orientado a escenas y render;
- imágenes de profundidad conservan la rejilla del sensor y requieren intrínsecos para convertirse en 3D.

Antes de convertir debe comprobarse qué metadatos desaparecerán.

### 1.4.2. Visualizar no valida

Una superposición puede parecer correcta desde una cámara concreta mientras mantiene varios centímetros de error en profundidad. La visualización debe acompañarse de métricas.

Un diagnóstico útil muestra:

- ejes del frame;
- source y target con colores diferentes;
- correspondencias o residuos;
- límites y escala;
- histogramas de distancias;
- parámetros utilizados.

### 1.4.3. Reproducibilidad de la cámara de visualización

Cuando una imagen de la wiki pretenda comparar dos algoritmos, la cámara virtual debe ser la misma. Cambiar el punto de vista puede exagerar o esconder errores. En la segunda fase los scripts de resultados guardarán parámetros de cámara cuando la API lo permita.

### Implementación práctica prevista — I/O y visualizador de diagnóstico

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. leer PLY/PCD y una malla de ejemplo, inspeccionar atributos y detectar campos ausentes
2. visualizar ejes de coordenadas y una bounding box para hacer visible la escala
3. guardar y volver a cargar los datos comprobando qué atributos se conservan
4. permitir fijar una vista de cámara reproducible para comparaciones
5. exportar un informe de conteo de puntos, normales, colores y límites antes y después de cada conversión

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/02_io_visualizacion/`

**Recursos visuales que deberá generar:**

- comparación de formatos
- captura con frame y bounding box
- tabla de atributos conservados/perdidos

**Criterios de validación:**

- la recarga debe conservar posición dentro de la tolerancia del formato
- la captura comparativa debe utilizar el mismo punto de vista

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Los formatos más frecuentes no son intercambiables sin pérdida: Antes de convertir debe comprobarse qué metadatos desaparecerán.

### ➡️ Siguiente lectura recomendada

Continúa con [1.5. De la medida discreta a la geometría](#1-5-de-la-medida-discreta-a-la-geometria).

<a id="1-5-de-la-medida-discreta-a-la-geometria"></a>

## 1.5. De la medida discreta a la geometría

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.5. De la medida discreta a la geometría"]
    A --> I1["1.5.1. Una superficie es una hipótesis local"]
    A --> I2["1.5.2. Escala de análisis"]
    A --> I3["1.5.3. Pipeline geométrica como secuencia de hipótesis"]
```


### 1.5.1. Una superficie es una hipótesis local

Cuando se estima una normal o una curvatura se está suponiendo que un conjunto de muestras proviene de una superficie local suficientemente regular. Esa hipótesis deja de ser válida en:

- bordes;
- esquinas;
- objetos muy finos;
- regiones con oclusiones;
- mezcla de dos superficies dentro del mismo vecindario.

Por eso los vecindarios deben entenderse como parte del modelo, no como un parámetro secundario.

### 1.5.2. Escala de análisis

Una misma nube puede contener estructura a varias escalas. Un radio pequeño detecta detalle y ruido; un radio grande describe la forma global pero mezcla estructuras cercanas.

Este principio reaparecerá en:

- normales;
- FPFH;
- voxelización;
- ICP multiescala;
- reconstrucción Poisson;
- clustering.

### 1.5.3. Pipeline geométrica como secuencia de hipótesis

Una pipeline típica puede expresarse así:

```text
medida
→ validar unidad/frame
→ descartar valores físicamente inválidos
→ definir escala de trabajo
→ construir vecindarios
→ estimar atributos geométricos
→ buscar correspondencias o segmentar
→ optimizar
→ validar el resultado
```

Cambiar el orden puede modificar el significado del dato. Por ejemplo, estimar normales antes de un filtrado agresivo y reutilizarlas después puede ser inconsistente.

---


### 📝 Mini resumen

- Cuando se estima una normal o una curvatura se está suponiendo que un conjunto de muestras proviene de una superficie local suficientemente regular.


## 📝 Mini resumen del apartado 1

- **1.1. Qué representa una nube de puntos**
- **1.2. Datos, atributos y modelos de Open3D**
- **1.3. Unidades, escala, precisión y calidad de la medida**
- **1.4. Entrada, salida y visualización como diagnóstico**
- **1.5. De la medida discreta a la geometría**

<a id="2-adquisicion-3d-profundidad-rgb-d-y-lidar"></a>

# 2. Adquisición 3D: profundidad, RGB-D y LiDAR

## 📚 Bibliografía y enlaces de interés
- [Open3D — RGB-D images](https://www.open3d.org/docs/release/tutorial/geometry/rgbd_image.html) — creación y tratamiento de RGBDImage.
- [Open3D — Point Cloud](https://www.open3d.org/docs/release/tutorial/geometry/pointcloud.html) — operaciones fundamentales sobre nubes.
- [TUM RGB-D Dataset](https://cvg.cit.tum.de/data/datasets/rgbd-dataset) — secuencias RGB-D con trayectorias de referencia.
- [Intel RealSense documentation](https://dev.intelrealsense.com/docs) — ejemplo de sensor RGB-D real.
- [KITTI Vision Benchmark](https://www.cvlibs.net/datasets/kitti/) — referencia para cámaras y LiDAR en conducción.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. Adquisición 3D: profundidad, RGB-D y LiDAR"]
    A --> S1["2.1. Qué significa una imagen de profundidad"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#2-1-que-significa-una-imagen-de-profundidad" "Ir a 2.1. Qué significa una imagen de prof…"
    A --> S2["2.2. De RGB-D a nube de puntos"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#2-2-de-rgb-d-a-nube-de-puntos" "Ir a 2.2. De RGB-D a nube de puntos"
    A --> S3["2.3. Sincronización, registro RGB-depth y datos invál…"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#2-3-sincronizacion-registro-rgb-depth-y-datos-invalidos" "Ir a 2.3. Sincronización, registro RGB-dep…"
    A --> S4["2.4. Frames, extrínsecos y transformación a un sistem…"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#2-4-frames-extrinsecos-y-transformacion-a-un-sistema-comun" "Ir a 2.4. Frames, extrínsecos y transforma…"
    A --> S5["2.5. Nubes procedentes de LiDAR"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#2-5-nubes-procedentes-de-lidar" "Ir a 2.5. Nubes procedentes de LiDAR"
    A --> S6["2.6. Sensores simulados y adquisición reproducible"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#2-6-sensores-simulados-y-adquisicion-reproducible" "Ir a 2.6. Sensores simulados y adquisición…"
```


Open3D suele recibir datos ya capturados, pero interpretar correctamente esos datos exige entender cómo se generaron. Una “profundidad” puede representar distancia axial \(Z\), rango a lo largo del rayo, disparidad convertida a profundidad o una medida de ToF. El nombre del fichero no es suficiente: debe conocerse el modelo.

La teoría completa de calibración y formación de imagen se desarrolla en [[OpenCV]]. Aquí se utiliza para reconstruir puntos 3D y para mantener coherencia entre frames.


<a id="2-1-que-significa-una-imagen-de-profundidad"></a>

## 2.1. Qué significa una imagen de profundidad

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.1. Qué significa una imagen de profundidad"]
    A --> I1["2.1.1. Profundidad axial"]
    A --> I2["2.1.2. Range a lo largo del rayo"]
    A --> I3["2.1.3. Escala y codificación"]
    A --> I4["2.1.4. Píxeles inválidos"]
    A --> I5["Implementación práctica prevista — comparación entre…"]
```


### 2.1.1. Profundidad axial

En el modelo pinhole, una reconstrucción habitual utiliza \(Z\) como coordenada a lo largo del eje óptico. Con intrínsecos \((f_x,f_y,c_x,c_y)\):

```math
X=\frac{(u-c_x)Z}{f_x},\qquad
Y=\frac{(v-c_y)Z}{f_y},\qquad
Z=Z.
```

Esta ecuación no debe aplicarse a una medida de “range” sin comprobar cómo define el fabricante la profundidad.

### 2.1.2. Range a lo largo del rayo

Si la medida es la distancia euclídea \(r\) desde el centro de cámara, primero se obtiene la dirección normalizada del rayo. Si:

```math
\mathbf d=
\frac{
[(u-c_x)/f_x,\,(v-c_y)/f_y,\,1]^T
}{
\left\|[(u-c_x)/f_x,\,(v-c_y)/f_y,\,1]^T\right\|
},
```

entonces:

```math
\mathbf p=r\mathbf d.
```

Confundir ambos modelos de profundidad produce errores que crecen hacia los bordes de la imagen.

### 2.1.3. Escala y codificación

Muchas cámaras almacenan profundidad como entero de 16 bits. El valor `1000` puede significar 1000 mm, o puede necesitar un factor de escala específico del sensor. Open3D utiliza parámetros de `depth_scale` y `depth_trunc`; deben documentarse junto con el dataset.

### 2.1.4. Píxeles inválidos

Los valores cero, NaN o valores fuera de rango no deben convertirse en puntos 3D normales. Su tratamiento afecta a:

- huecos;
- normales;
- densidad;
- registro;
- integración TSDF.

La máscara de validez debe conservarse al menos mientras sea útil para diagnosticar la adquisición.

### Implementación práctica prevista — comparación entre profundidad axial y range

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. crear una escena sintética simple con un plano y varios puntos a diferentes ángulos respecto al eje óptico
2. generar una imagen con profundidad axial y otra con rango euclídeo
3. reconstruir ambas con la fórmula correcta y después provocar deliberadamente la confusión entre modelos
4. medir el error 3D en función de la distancia al centro de imagen
5. guardar intrínsecos, unidad y definición de profundidad junto a cada resultado

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/03_modelo_profundidad/`

**Recursos visuales que deberá generar:**

- nubes correctas superpuestas con ground truth
- mapa de error cuando se usa el modelo equivocado
- gráfica error radial vs distancia al centro

**Criterios de validación:**

- la reconstrucción correcta debe coincidir con el modelo sintético dentro de error numérico
- el caso incorrecto debe mostrar el crecimiento angular del error

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- En el modelo pinhole, una reconstrucción habitual utiliza \(Z\) como coordenada a lo largo del eje óptico.

### ➡️ Siguiente lectura recomendada

Continúa con [2.2. De RGB-D a nube de puntos](#2-2-de-rgb-d-a-nube-de-puntos).

<a id="2-2-de-rgb-d-a-nube-de-puntos"></a>

## 2.2. De RGB-D a nube de puntos

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.2. De RGB-D a nube de puntos"]
    A --> I1["2.2.1. Intrínsecos"]
    A --> I2["2.2.2. Asociación de color"]
    A --> I3["2.2.3. Creación de RGBDImage"]
    A --> I4["2.2.4. Doble representación"]
    A --> I5["Implementación práctica prevista — RGB-D → PointCloud…"]
```


### 2.2.1. Intrínsecos

Para convertir depth a 3D se necesita la matriz intrínseca. La derivación completa se encuentra en [OpenCV — Formación geométrica de la imagen](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-formacion-geometrica).

La información mínima es:

```math
K=
\begin{bmatrix}
f_x & 0 & c_x\\
0 & f_y & c_y\\
0 & 0 & 1
\end{bmatrix}.
```

Si la imagen ha sido redimensionada o recortada, los intrínsecos deben actualizarse. Reutilizar \(K\) de otra resolución deforma la nube.

### 2.2.2. Asociación de color

Para colorear el punto procedente del píxel \((u,v)\), la imagen RGB debe estar geométricamente registrada con la profundidad. Si ambos canales provienen de sensores físicos diferentes, existe una extrínseca entre ellos. Muchos dispositivos entregan depth “aligned to color”, pero esa operación ya contiene una reproyección y sus propias oclusiones.

### 2.2.3. Creación de RGBDImage

Open3D proporciona una abstracción `RGBDImage` para combinar color y profundidad. Lo importante pedagógicamente no será memorizar la llamada, sino comprobar:

- tipo de dato;
- factor de escala;
- profundidad máxima;
- conversión de intensidad;
- correspondencia geométrica entre ambos canales.

### 2.2.4. Doble representación

Conviene conservar, al menos durante depuración:

1. la imagen depth original;
2. su máscara válida;
3. la nube generada.

Si un defecto aparece en 3D, esta triple representación permite decidir si el problema estaba ya en la medida 2D o fue introducido al proyectar.

### Implementación práctica prevista — RGB-D → PointCloud con diagnóstico completo

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. cargar un par RGB/depth real y los intrínsecos asociados
2. visualizar profundidad en unidades físicas y su máscara de validez
3. crear una nube coloreada sin perder la relación con los píxeles válidos
4. proyectar una selección de puntos de vuelta a la imagen para verificar consistencia
5. repetir el experimento con un depth_scale erróneo y mostrar cómo cambia la escala sin cambiar la apariencia cualitativa de la forma

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/04_rgbd_pointcloud/`

**Recursos visuales que deberá generar:**

- RGB y depth
- máscara válida
- nube coloreada
- reproyección de puntos
- comparación de escala correcta/incorrecta

**Vídeo previsto:**

Un vídeo corto recorrerá la nube y mostrará de forma sincronizada el píxel seleccionado y su punto 3D.

**Criterios de validación:**

- error de reproyección pequeño en píxeles válidos
- distancias físicas de objetos conocidas dentro de la tolerancia del sensor

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Para convertir depth a 3D se necesita la matriz intrínseca.

### ➡️ Siguiente lectura recomendada

Continúa con [2.3. Sincronización, registro RGB-depth y datos inválidos](#2-3-sincronizacion-registro-rgb-depth-y-datos-invalidos).

<a id="2-3-sincronizacion-registro-rgb-depth-y-datos-invalidos"></a>

## 2.3. Sincronización, registro RGB-depth y datos inválidos

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.3. Sincronización, registro RGB-depth y datos invál…"]
    A --> I1["2.3.1. Sincronización temporal"]
    A --> I2["2.3.2. Registro geométrico entre sensores"]
    A --> I3["2.3.3. Oclusiones"]
    A --> I4["2.3.4. Hole filling y filtros"]
```


### 2.3.1. Sincronización temporal

En una escena dinámica, asociar color de \(t_1\) con profundidad de \(t_2\) puede crear “fantasmas” aunque cada sensor esté perfectamente calibrado. La diferencia temporal debe tratarse como parte del error de medida.

En sensores con IMU o múltiples cámaras, los timestamps deben expresarse en una base temporal conocida. Open3D no corrige automáticamente desincronizaciones entre fuentes arbitrarias.

### 2.3.2. Registro geométrico entre sensores

Si color y depth tienen cámaras distintas:

```math
\mathbf p_c = T_{c\leftarrow d}\mathbf p_d.
```

Después se proyecta \(\mathbf p_c\) con la cámara de color. La semántica exacta de \(T\) se documentará usando la convención de [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n).

### 2.3.3. Oclusiones

Un punto visible desde la cámara de profundidad puede estar oculto para la cámara RGB. Por ello el registro no es simplemente un cambio de coordenadas: también existe una cuestión de visibilidad.

### 2.3.4. Hole filling y filtros

Rellenar huecos puede mejorar una visualización, pero también inventa geometría. En una pipeline de medida se distinguirá entre:

- datos observados;
- datos interpolados;
- datos descartados.


### 📝 Mini resumen

- En una escena dinámica, asociar color de \(t1\) con profundidad de \(t2\) puede crear “fantasmas” aunque cada sensor esté perfectamente calibrado.

### ➡️ Siguiente lectura recomendada

Continúa con [2.4. Frames, extrínsecos y transformación a un sistema común](#2-4-frames-extrinsecos-y-transformacion-a-un-sistema-comun).

<a id="2-4-frames-extrinsecos-y-transformacion-a-un-sistema-comun"></a>

## 2.4. Frames, extrínsecos y transformación a un sistema común

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.4. Frames, extrínsecos y transformación a un sistem…"]
    A --> I1["2.4.1. Frame del sensor y frame global"]
    A --> I2["2.4.2. Transformar normales"]
    A --> I3["2.4.3. Composición"]
    A --> I4["2.4.4. Convenciones de ejes"]
    A --> I5["Implementación práctica prevista — frames y composici…"]
```


### 2.4.1. Frame del sensor y frame global

Cada captura nace en un frame local. Para fusionar nubes:

```math
\mathbf p_w = T_{w\leftarrow c_k}\mathbf p_{c_k}.
```

La transformación puede proceder de:

- odometría;
- SLAM;
- cinemática de robot;
- ground truth;
- registro geométrico.

Open3D aplica matrices; no conoce su semántica. Por eso las variables del código futuro evitarán nombres ambiguos como `T` y utilizarán convenciones del tipo `T_world_camera`.

### 2.4.2. Transformar normales

Una transformación rígida cambia una normal mediante la rotación:

```math
\mathbf n_w=R_{w\leftarrow c}\mathbf n_c.
```

La traslación no se aplica a vectores de dirección. Para transformaciones generales no rígidas habría que usar la matriz normal apropiada, pero la mayor parte de esta wiki se centra en geometría rígida.

### 2.4.3. Composición

Para una cámara montada en un robot:

```math
T_{w\leftarrow c}
=
T_{w\leftarrow b}
T_{b\leftarrow c}.
```

La teoría de composición no se repite aquí; el interés está en verificar que la extrínseca sensor-cuerpo sea correcta y estable.

### 2.4.4. Convenciones de ejes

Cámaras, ROS, OpenGL, datasets y fabricantes pueden usar ejes diferentes. Antes de diagnosticar una nube “girada” hay que comprobar:

- mano derecha/izquierda;
- eje óptico;
- dirección vertical;
- pose camera-to-world frente a world-to-camera.

### Implementación práctica prevista — frames y composición de transformaciones

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. crear tres frames visibles: mundo, cuerpo del robot y sensor
2. aplicar una extrínseca fija sensor-cuerpo y una secuencia de poses cuerpo-mundo
3. mostrar cómo una misma nube local se integra correctamente en mundo
4. introducir de forma controlada una inversión de matriz y un intercambio de ejes para visualizar síntomas típicos
5. verificar la composición transformando puntos de prueba conocidos

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/05_frames_transformaciones/`

**Recursos visuales que deberá generar:**

- diagrama 3D de los tres frames
- nube correctamente integrada
- casos de error por convención
- tabla de matrices y significado

**Criterios de validación:**

- componer e invertir transformaciones debe recuperar puntos originales dentro de tolerancia
- las matrices rígidas deberán satisfacer ortogonalidad de R

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Cada captura nace en un frame local.

### ➡️ Siguiente lectura recomendada

Continúa con [2.5. Nubes procedentes de LiDAR](#2-5-nubes-procedentes-de-lidar).

<a id="2-5-nubes-procedentes-de-lidar"></a>

## 2.5. Nubes procedentes de LiDAR

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.5. Nubes procedentes de LiDAR"]
    A --> I1["2.5.1. Medida angular"]
    A --> I2["2.5.2. Motion distortion"]
    A --> I3["2.5.3. Intensidad"]
    A --> I4["2.5.4. Ground removal y geometría urbana"]
```


### 2.5.1. Medida angular

Un LiDAR 3D mide distancias en direcciones discretas. La nube suele presentar patrones de anillos o líneas de exploración. Su densidad disminuye con distancia y depende de la resolución angular.

Esto la diferencia de una nube RGB-D:

- puede cubrir 360°;
- suele tener mayor rango;
- no aporta color de forma nativa;
- la densidad vertical puede ser mucho menor;
- puede incluir intensidad/reflectividad;
- una revolución completa necesita tiempo.

### 2.5.2. Motion distortion

Si el sensor o la escena se mueven durante el scan, todos los puntos no corresponden a la misma pose. Para un robot rápido, tratar el scan como instantáneo produce deformación.

Corregirla requiere timestamps por punto o bloque y una estimación de movimiento. Ese problema conecta con odometría y SLAM, pero aquí basta entender que una nube puede no representar un único instante.

### 2.5.3. Intensidad

La intensidad no equivale directamente a color ni a una propiedad material pura. Depende de sensor, distancia, ángulo y superficie. Puede ayudar en asociación, pero debe calibrarse o normalizarse si se pretende comparar entre condiciones.

### 2.5.4. Ground removal y geometría urbana

En robótica móvil, segmentar el suelo cambia drásticamente la distribución de la nube. Un único plano RANSAC puede funcionar en superficies aproximadamente planas, pero fallar en rampas, bordillos o terrenos irregulares.


### 📝 Mini resumen

- Un LiDAR 3D mide distancias en direcciones discretas.

### ➡️ Siguiente lectura recomendada

Continúa con [2.6. Sensores simulados y adquisición reproducible](#2-6-sensores-simulados-y-adquisicion-reproducible).

<a id="2-6-sensores-simulados-y-adquisicion-reproducible"></a>

## 2.6. Sensores simulados y adquisición reproducible

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.6. Sensores simulados y adquisición reproducible"]
    A --> I1["Implementación práctica prevista — sensor RGB-D/LiDAR…"]
```


Gazebo puede proporcionar cámaras RGB, depth y sensores LiDAR en un mundo controlado. En los ejemplos futuros se permitirá utilizar ROS 2 como transporte de datos, pero **esta wiki no explicará ROS 2**: la explicación comenzará cuando los datos de percepción ya estén disponibles.

La simulación tiene varias ventajas didácticas:

- ground truth de pose;
- geometría conocida;
- parámetros controlados;
- capacidad para repetir exactamente la trayectoria;
- comparación entre sensor ideal y ruido añadido.

También tiene una limitación: un simulador no reproduce automáticamente todos los artefactos de un sensor real. Por tanto, servirá para validar geometría y algoritmos, no para afirmar que un método será robusto en el mundo real.

### Implementación práctica prevista — sensor RGB-D/LiDAR simulado en Gazebo

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. crear un mundo simple con planos, cajas, cilindros y objetos con profundidad conocida
2. capturar depth o LiDAR mediante Gazebo y utilizar ROS 2 únicamente como mecanismo de transporte
3. convertir los datos recibidos a una representación compatible con Open3D
4. comparar distancias y planos estimados contra la geometría conocida del mundo
5. añadir posteriormente ruido controlado para estudiar sensibilidad sin modificar la geometría ground truth

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/06_gazebo_sensores/`

**Recursos visuales que deberá generar:**

- captura del mundo
- nube 3D
- planos u objetos segmentados
- mapa de error respecto al ground truth

**Vídeo previsto:**

Se grabará un recorrido del sensor en el mundo y una visualización simultánea de la nube acumulada.

**Criterios de validación:**

- el error geométrico del caso ideal debe ser coherente con la discretización configurada
- la repetición de la misma trayectoria deberá generar resultados comparables

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.

---


### 📝 Mini resumen

- Gazebo puede proporcionar cámaras RGB, depth y sensores LiDAR en un mundo controlado.


## 📝 Mini resumen del apartado 2

- **2.1. Qué significa una imagen de profundidad**
- **2.2. De RGB-D a nube de puntos**
- **2.3. Sincronización, registro RGB-depth y datos inválidos**
- **2.4. Frames, extrínsecos y transformación a un sistema común**
- **2.5. Nubes procedentes de LiDAR**
- **2.6. Sensores simulados y adquisición reproducible**

<a id="3-estructuras-espaciales-y-geometria-local"></a>

# 3. Estructuras espaciales y geometría local

## 📚 Bibliografía y enlaces de interés
- [Open3D documentation](https://www.open3d.org/docs/latest/) — Documentación oficial de geometría, pipelines y API.
- [Open3D pipelines](https://www.open3d.org/docs/latest/tutorial/pipelines/index.html) — Tutoriales oficiales de registro, odometría, pose graphs e integración RGB-D.
- [Repositorio Vision-por-Computador — Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D) — Implementaciones Python/C++ asociadas a la hoja.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Estructuras espaciales y geometría local"]
    A --> S1["3.1. Vecindarios, KD-tree, voxel grid y octree"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#3-1-vecindarios-kd-tree-voxel-grid-y-octree" "Ir a 3.1. Vecindarios, KD-tree, voxel grid…"
    A --> S2["3.2. Estimación y orientación de normales"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#3-2-estimacion-y-orientacion-de-normales" "Ir a 3.2. Estimación y orientación de norm…"
    A --> S3["3.3. Covarianza local, curvatura y saliencia geométri…"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#3-3-covarianza-local-curvatura-y-saliencia-geometrica" "Ir a 3.3. Covarianza local, curvatura y sa…"
    A --> S4["3.4. Distancias, cajas envolventes y convex hull"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#3-4-distancias-cajas-envolventes-y-convex-hull" "Ir a 3.4. Distancias, cajas envolventes y…"
    A --> S5["3.5. Visibilidad y hidden point removal"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#3-5-visibilidad-y-hidden-point-removal" "Ir a 3.5. Visibilidad y hidden point remov…"
```


La mayor parte de la geometría 3D se construye a partir de relaciones locales: vecinos cercanos, planos tangentes, normales, densidad y distancias. Una búsqueda exhaustiva entre \(N\) puntos puede ser demasiado costosa, por lo que se utilizan estructuras espaciales y discretizaciones.

La pregunta fundamental es siempre doble:

1. ¿cómo busco vecinos de forma eficiente?
2. ¿qué escala física debe tener ese vecindario?


<a id="3-1-vecindarios-kd-tree-voxel-grid-y-octree"></a>

## 3.1. Vecindarios, KD-tree, voxel grid y octree

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.1. Vecindarios, KD-tree, voxel grid y octree"]
    A --> I1["3.1.1. k-nearest neighbors"]
    A --> I2["3.1.2. Radius search"]
    A --> I3["3.1.3. Búsqueda híbrida"]
    A --> I4["3.1.4. KD-tree"]
    A --> I5["3.1.5. Voxel grid"]
    A --> I6["3.1.6. Octree"]
    A --> I7["Implementación práctica prevista — comparación de est…"]
```


### 3.1.1. k-nearest neighbors

Para un punto \(\mathbf p\), k-NN devuelve los \(k\) puntos más próximos. La cantidad de información es constante, pero el radio físico se adapta a la densidad.

Es útil cuando:

- la densidad es relativamente uniforme;
- se desea un número mínimo de muestras;
- el tamaño físico del vecindario no es crítico.

Puede ser problemático si una zona poco densa hace que el vecindario atraviese grandes distancias.

### 3.1.2. Radius search

Busca todos los puntos dentro de:

```math
\|\mathbf p_i-\mathbf p\|\le r.
```

Mantiene una escala física, pero el número de vecinos cambia. Es natural cuando \(r\) representa una propiedad geométrica: grosor, tamaño de detalle o resolución.

### 3.1.3. Búsqueda híbrida

Combina radio máximo con número máximo de vecinos. Open3D la utiliza habitualmente para normales y features porque evita vecindarios ilimitados en zonas muy densas.

### 3.1.4. KD-tree

Un KD-tree divide recursivamente el espacio y acelera consultas en dimensiones bajas. No cambia el problema geométrico; cambia el coste de encontrar candidatos.

No hay que asumir que construir el árbol siempre compensa. Para nubes minúsculas o una sola consulta, el overhead puede dominar. En una pipeline con miles de consultas, resulta esencial.

### 3.1.5. Voxel grid

Un voxel grid discretiza el espacio en celdas cúbicas. Puede emplearse para:

- submuestreo;
- ocupación;
- definición de escala;
- fusión;
- hashing espacial.

El `voxel_size` se convierte en uno de los parámetros más importantes de una pipeline.

### 3.1.6. Octree

Un octree subdivide recursivamente cada celda en ocho hijos. Permite resolución adaptativa y consultas jerárquicas. Es útil para representar grandes espacios donde no todas las regiones necesitan el mismo detalle.

### Implementación práctica prevista — comparación de estrategias de vecindario

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. seleccionar puntos en regiones de diferente densidad de una misma nube
2. comparar k-NN, radius e híbrido mostrando el vecindario físico resultante
3. medir tiempo de búsqueda con y sin estructura espacial para distintos tamaños de nube
4. mostrar cómo cambia el vecindario al variar voxel_size o radio
5. utilizar unidades físicas explícitas en todos los parámetros

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/07_vecindarios/`

**Recursos visuales que deberá generar:**

- capturas de vecindarios en zonas densas y dispersas
- gráfica radio efectivo de k-NN
- tabla de tiempos

**Criterios de validación:**

- ninguna comparación de tiempo mezclará construcción del índice con consulta sin indicarlo
- las mismas consultas deberán repetirse para comparar métodos

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Para un punto \(\mathbf p\), k-NN devuelve los \(k\) puntos más próximos.

### ➡️ Siguiente lectura recomendada

Continúa con [3.2. Estimación y orientación de normales](#3-2-estimacion-y-orientacion-de-normales).

<a id="3-2-estimacion-y-orientacion-de-normales"></a>

## 3.2. Estimación y orientación de normales

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.2. Estimación y orientación de normales"]
    A --> I1["3.2.1. Plano tangente mediante PCA"]
    A --> I2["3.2.2. Interpretación de autovalores"]
    A --> I3["3.2.3. Ambigüedad de signo"]
    A --> I4["3.2.4. Radio pequeño y grande"]
    A --> I5["Implementación práctica prevista — normales, orientac…"]
```


### 3.2.1. Plano tangente mediante PCA

Dado un vecindario \(\{\mathbf p_i\}\), se calcula el centroide:

```math
\bar{\mathbf p}
=
\frac{1}{N}\sum_i \mathbf p_i
```

y la matriz de covarianza:

```math
C=
\frac{1}{N}\sum_i
(\mathbf p_i-\bar{\mathbf p})
(\mathbf p_i-\bar{\mathbf p})^T.
```

Si los puntos proceden de una superficie aproximadamente plana, el autovector asociado al menor autovalor indica la dirección de menor dispersión y aproxima la normal.

### 3.2.2. Interpretación de autovalores

Ordenando:

```math
\lambda_0\le \lambda_1\le \lambda_2,
```

pueden interpretarse patrones:

- \(\lambda_0\ll\lambda_1,\lambda_2\): superficie local aproximadamente plana;
- dos autovalores pequeños y uno grande: estructura lineal;
- autovalores parecidos: vecindario volumétrico o ruido fuerte.

Estas relaciones se utilizan en descriptores y estimadores de saliencia.

### 3.2.3. Ambigüedad de signo

PCA determina un eje, no un sentido. \(\mathbf n\) y \(-\mathbf n\) describen el mismo plano.

La orientación puede imponerse:

- hacia una cámara conocida;
- respecto a una dirección;
- propagando consistencia por vecindad.

Poisson, shading y varios algoritmos requieren orientación consistente.

### 3.2.4. Radio pequeño y grande

Un radio pequeño:

- sigue detalle;
- es sensible a ruido;
- puede carecer de puntos.

Un radio grande:

- suaviza;
- estabiliza;
- mezcla superficies cerca de aristas.

No existe un radio universal. Debe relacionarse con resolución y geometría.

### Implementación práctica prevista — normales, orientación y sensibilidad a escala

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. estimar normales para varios radios sobre una nube con planos, curvas y bordes
2. visualizar normales y medir estabilidad angular entre escalas
3. mostrar la ambigüedad de signo y comparar varias estrategias de orientación
4. calcular autovalores locales en puntos seleccionados y relacionarlos con planitud/linealidad
5. demostrar cómo una mala normal afecta posteriormente a point-to-plane ICP

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/08_normales_geometria_local/`

**Recursos visuales que deberá generar:**

- normales para tres escalas
- mapa de planitud
- comparación de orientación
- resultado ICP con normales buenas y malas

**Criterios de validación:**

- normales en un plano sintético deberán coincidir con su normal ground truth salvo signo
- el error angular se reportará por percentiles

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Dado un vecindario \(\{\mathbf pi\}\), se calcula el centroide: y la matriz de covarianza: Si los puntos proceden de una superficie aproximadamente plana, el autovector asociado al menor autovalor indica la dirección…

### ➡️ Siguiente lectura recomendada

Continúa con [3.3. Covarianza local, curvatura y saliencia geométrica](#3-3-covarianza-local-curvatura-y-saliencia-geometrica).

<a id="3-3-covarianza-local-curvatura-y-saliencia-geometrica"></a>

## 3.3. Covarianza local, curvatura y saliencia geométrica

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.3. Covarianza local, curvatura y saliencia geométri…"]
    A --> I1["3.3.1. Medidas derivadas de autovalores"]
    A --> I2["3.3.2. Bordes y esquinas 3D"]
    A --> I3["3.3.3. Saliencia"]
    A --> I4["3.3.4. Multiescala"]
```


### 3.3.1. Medidas derivadas de autovalores

Una estimación sencilla de cambio de superficie puede construirse como:

```math
\sigma=
\frac{\lambda_0}
{\lambda_0+\lambda_1+\lambda_2}.
```

No es una “curvatura exacta” de la superficie continua, pero sirve como indicador local dependiente de escala.

Otras combinaciones permiten estimar linealidad, planitud o anisotropía. El significado siempre depende del vecindario.

### 3.3.2. Bordes y esquinas 3D

En una arista, un vecindario puede contener dos planos. La PCA intenta resumir ambos con una sola covarianza y la normal deja de representar una superficie tangente única. Esa inestabilidad puede usarse como señal de interés, pero también degrada ICP.

### 3.3.3. Saliencia

Un keypoint 3D busca regiones distinguibles bajo cambio de pose y ruido. La saliencia geométrica no garantiza capacidad de matching: una estructura puede ser localmente singular pero repetirse muchas veces en la escena.

### 3.3.4. Multiescala

Calcular medidas en varios radios permite distinguir:

- ruido de alta frecuencia;
- detalle local estable;
- estructura global.

Esta idea reaparece en ISS y en pipelines coarse-to-fine.


### 📝 Mini resumen

- Una estimación sencilla de cambio de superficie puede construirse como: No es una “curvatura exacta” de la superficie continua, pero sirve como indicador local dependiente de escala.

### ➡️ Siguiente lectura recomendada

Continúa con [3.4. Distancias, cajas envolventes y convex hull](#3-4-distancias-cajas-envolventes-y-convex-hull).

<a id="3-4-distancias-cajas-envolventes-y-convex-hull"></a>

## 3.4. Distancias, cajas envolventes y convex hull

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.4. Distancias, cajas envolventes y convex hull"]
    A --> I1["3.4.1. Distancia nube-nube"]
    A --> I2["3.4.2. Axis-Aligned Bounding Box"]
    A --> I3["3.4.3. Oriented Bounding Box"]
    A --> I4["3.4.4. Convex hull"]
```


### 3.4.1. Distancia nube-nube

La distancia de cada punto de una nube a su vecino más cercano en otra es útil como diagnóstico, pero no es simétrica salvo que se calcule en ambos sentidos.

Una versión simétrica puede inspirar medidas tipo Chamfer:

```math
d(\mathcal P,\mathcal Q)
=
\frac{1}{|\mathcal P|}\sum_{\mathbf p\in\mathcal P}\min_{\mathbf q\in\mathcal Q}\|\mathbf p-\mathbf q\|
+
\frac{1}{|\mathcal Q|}\sum_{\mathbf q\in\mathcal Q}\min_{\mathbf p\in\mathcal P}\|\mathbf q-\mathbf p\|.
```

No debe confundirse con una garantía de correspondencia correcta.

### 3.4.2. Axis-Aligned Bounding Box

Una AABB se alinea con los ejes del frame. Es barata y útil para recortar, pero cambia drásticamente al rotar el objeto.

### 3.4.3. Oriented Bounding Box

Una OBB intenta orientar la caja según la distribución geométrica. Resulta más informativa para objetos rotados, aunque puede ser inestable en geometrías simétricas.

### 3.4.4. Convex hull

El convex hull es el menor conjunto convexo que contiene los puntos. Resume envolvente, no concavidades. Puede usarse para:

- volumen aproximado;
- visualización;
- preprocesado;
- análisis de visibilidad.


### 📝 Mini resumen

- La distancia de cada punto de una nube a su vecino más cercano en otra es útil como diagnóstico, pero no es simétrica salvo que se calcule en ambos sentidos.

### ➡️ Siguiente lectura recomendada

Continúa con [3.5. Visibilidad y hidden point removal](#3-5-visibilidad-y-hidden-point-removal).

<a id="3-5-visibilidad-y-hidden-point-removal"></a>

## 3.5. Visibilidad y hidden point removal




Una nube no contiene automáticamente información de oclusión. Al visualizar todos los puntos desde un punto de vista, las muestras traseras pueden verse “a través” de huecos.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.5. Visibilidad y hidden point removal"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

Hidden Point Removal aproxima qué puntos son visibles desde una cámara sin reconstruir una superficie completa. Es útil para:

- simular una observación parcial;
- comparar una nube global con una vista;
- eliminar puntos traseros antes de ciertas asociaciones.

La visibilidad real en un sensor también depende de resolución, superficie y discretización. HPR es una herramienta geométrica, no un modelo físico completo del sensor.

---


### 📝 Mini resumen

- Una nube no contiene automáticamente información de oclusión.


## 📝 Mini resumen del apartado 3

- **3.1. Vecindarios, KD-tree, voxel grid y octree**
- **3.2. Estimación y orientación de normales**
- **3.3. Covarianza local, curvatura y saliencia geométrica**
- **3.4. Distancias, cajas envolventes y convex hull**
- **3.5. Visibilidad y hidden point removal**

<a id="4-limpieza-submuestreo-y-segmentacion-geometrica"></a>

# 4. Limpieza, submuestreo y segmentación geométrica

## 📚 Bibliografía y enlaces de interés
- [Open3D — Point cloud outlier removal](https://www.open3d.org/docs/release/tutorial/geometry/pointcloud_outlier_removal.html).
- [Open3D — Point cloud operations](https://www.open3d.org/docs/release/tutorial/geometry/pointcloud.html) — voxel downsampling, DBSCAN, planos y planar patches.
- [Fischler & Bolles — RANSAC](https://dl.acm.org/doi/10.1145/358669.358692) — formulación original del estimador robusto.
- [Ester et al. — DBSCAN](https://www.aaai.org/Papers/KDD/1996/KDD96-037.pdf) — clustering basado en densidad.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Limpieza, submuestreo y segmentación geométrica"]
    A --> S1["4.1. Submuestreo y elección de la escala de trabajo"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#4-1-submuestreo-y-eleccion-de-la-escala-de-trabajo" "Ir a 4.1. Submuestreo y elección de la esc…"
    A --> S2["4.2. Eliminación estadística y radial de outliers"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#4-2-eliminacion-estadistica-y-radial-de-outliers" "Ir a 4.2. Eliminación estadística y radial…"
    A --> S3["4.3. Segmentación de planos con RANSAC"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#4-3-segmentacion-de-planos-con-ransac" "Ir a 4.3. Segmentación de planos con RANSAC"
    A --> S4["4.4. Parches planares y clustering DBSCAN"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#4-4-parches-planares-y-clustering-dbscan" "Ir a 4.4. Parches planares y clustering DB…"
    A --> S5["4.5. ROI, selección y organización de una nube"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#4-5-roi-seleccion-y-organizacion-de-una-nube" "Ir a 4.5. ROI, selección y organización de…"
    A --> S6["4.6. Diseño de un preprocesado 3D"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#4-6-diseno-de-un-preprocesado-3d" "Ir a 4.6. Diseño de un preprocesado 3D"
```


Preprocesar una nube no consiste en “limpiarla hasta que se vea bien”. Cada operación elimina o agrupa medidas y por tanto cambia la geometría disponible. El objetivo es aumentar la relación entre información útil y coste sin ocultar errores del sensor.


<a id="4-1-submuestreo-y-eleccion-de-la-escala-de-trabajo"></a>

## 4.1. Submuestreo y elección de la escala de trabajo

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.1. Submuestreo y elección de la escala de trabajo"]
    A --> I1["4.1.1. Voxel downsampling"]
    A --> I2["4.1.2. Uniform downsampling"]
    A --> I3["4.1.3. Random sampling"]
    A --> I4["4.1.4. Voxel size como parámetro maestro"]
    A --> I5["Implementación práctica prevista — comparación de sub…"]
```


### 4.1.1. Voxel downsampling

El espacio se divide en vóxeles de lado \(v\). Los puntos de cada celda se representan mediante una muestra, habitualmente relacionada con su centroide.

Consecuencias:

- reduce \(N\);
- homogeneiza densidad;
- elimina detalle menor que \(v\);
- define una escala natural para parámetros posteriores.

### 4.1.2. Uniform downsampling

Seleccionar cada \(k\)-ésimo punto depende del orden de almacenamiento, no de la geometría. Puede ser útil para un archivo ordenado de forma conocida, pero no garantiza densidad espacial uniforme.

### 4.1.3. Random sampling

Es estadísticamente sencillo, pero puede dejar huecos y no asegura cobertura homogénea.

### 4.1.4. Voxel size como parámetro maestro

En pipelines de registro es habitual expresar otros parámetros respecto al voxel:

```text
normal_radius ~ a · voxel_size
feature_radius ~ b · voxel_size
global_threshold ~ c · voxel_size
ICP_threshold ~ d · voxel_size
```

Los coeficientes dependen del dataset; la ventaja es que la relación de escalas queda explícita.

### Implementación práctica prevista — comparación de submuestreo

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. aplicar voxel, uniform y random sampling sobre la misma nube con la misma cantidad aproximada de puntos
2. comparar distribución espacial, pérdida de detalle y tiempo de cálculo
3. medir distancias a vecino antes y después
4. repetir con al menos tres tamaños de voxel
5. propagar el voxel_size a radios de normales y registro para mostrar una pipeline coherente

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/09_submuestreo/`

**Recursos visuales que deberá generar:**

- comparaciones de densidad
- detalle fino preservado/perdido
- gráficas de vecinos y tiempos

**Criterios de validación:**

- la comparación deberá normalizar número de puntos cuando sea posible
- los resultados aleatorios usarán semilla documentada

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- El espacio se divide en vóxeles de lado \(v\).

### ➡️ Siguiente lectura recomendada

Continúa con [4.2. Eliminación estadística y radial de outliers](#4-2-eliminacion-estadistica-y-radial-de-outliers).

<a id="4-2-eliminacion-estadistica-y-radial-de-outliers"></a>

## 4.2. Eliminación estadística y radial de outliers

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.2. Eliminación estadística y radial de outliers"]
    A --> I1["4.2.1. Statistical Outlier Removal"]
    A --> I2["4.2.2. Radius Outlier Removal"]
    A --> I3["4.2.3. No borrar antes de diagnosticar"]
    A --> I4["4.2.4. Filtros encadenados"]
    A --> I5["Implementación práctica prevista — outliers con ruido…"]
```


### 4.2.1. Statistical Outlier Removal

Para cada punto se estima una distancia media a vecinos. Después se compara con la distribución global. Los puntos cuya distancia es anormalmente grande se eliminan.

Ventajas:

- sencillo;
- útil para puntos aislados;
- pocos parámetros.

Limitaciones:

- supone cierta comparabilidad global de densidad;
- puede penalizar regiones legítimamente dispersas;
- depende de `nb_neighbors`.

### 4.2.2. Radius Outlier Removal

Exige al menos un número de vecinos dentro de un radio.

Es más interpretable físicamente:

```text
"conservar puntos con al menos N observaciones dentro de r metros"
```

pero requiere densidad relativamente predecible.

### 4.2.3. No borrar antes de diagnosticar

Los ejemplos mostrarán siempre inliers y outliers en colores diferentes antes de descartarlos. Si una pared lejana desaparece, el parámetro puede estar filtrando una consecuencia normal de la geometría del sensor.

### 4.2.4. Filtros encadenados

Aplicar voxel → SOR → radius no es automáticamente mejor. Cada etapa cambia densidad y por tanto los parámetros de la siguiente. El pipeline debe justificarse.

### Implementación práctica prevista — outliers con ruido controlado y datos reales

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. crear una nube sintética con ruido gaussiano, puntos aislados y una región de menor densidad
2. comparar Statistical y Radius Outlier Removal
3. mostrar inliers/outliers antes de borrarlos
4. medir precisión y recall respecto a la etiqueta ground truth sintética
5. repetir sobre una nube real sin ground truth y analizar cualitativamente las regiones eliminadas

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/10_outliers/`

**Recursos visuales que deberá generar:**

- nube con etiquetas de outlier
- curvas de parámetros vs puntos eliminados
- comparación real/sintética

**Criterios de validación:**

- el caso sintético deberá reportar falsos positivos y falsos negativos
- no se elegirá parámetro únicamente por apariencia visual

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Para cada punto se estima una distancia media a vecinos.

### ➡️ Siguiente lectura recomendada

Continúa con [4.3. Segmentación de planos con RANSAC](#4-3-segmentacion-de-planos-con-ransac).

<a id="4-3-segmentacion-de-planos-con-ransac"></a>

## 4.3. Segmentación de planos con RANSAC

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.3. Segmentación de planos con RANSAC"]
    A --> I1["4.3.1. Modelo"]
    A --> I2["4.3.2. Umbral de distancia"]
    A --> I3["4.3.3. Iteraciones y probabilidad"]
    A --> I4["4.3.4. Segmentación iterativa"]
```


### 4.3.1. Modelo

Un plano se expresa como:

```math
ax+by+cz+d=0,
```

con normal:

```math
\mathbf n=[a,b,c]^T.
```

RANSAC selecciona subconjuntos mínimos, estima un modelo y cuenta inliers según un umbral de distancia.

### 4.3.2. Umbral de distancia

El umbral debe relacionarse con:

- ruido del sensor;
- escala;
- curvatura tolerada;
- precisión requerida.

Demasiado pequeño fragmenta el plano. Demasiado grande absorbe objetos cercanos.

### 4.3.3. Iteraciones y probabilidad

Si la fracción de inliers es \(w\), el tamaño de muestra mínima es \(s\) y se desea probabilidad \(p\) de obtener al menos una muestra sin outliers, una estimación clásica del número de iteraciones es:

```math
N
=
\frac{\log(1-p)}
{\log(1-w^s)}.
```

En la práctica \(w\) no se conoce exactamente y la implementación puede incluir criterios adicionales.

### 4.3.4. Segmentación iterativa

Para extraer varios planos puede repetirse:

```text
encontrar plano dominante
→ extraer inliers
→ retirar esos puntos
→ repetir
```

El orden importa: superficies grandes tienden a aparecer primero.


### 📝 Mini resumen

- Un plano se expresa como: con normal: RANSAC selecciona subconjuntos mínimos, estima un modelo y cuenta inliers según un umbral de distancia.

### ➡️ Siguiente lectura recomendada

Continúa con [4.4. Parches planares y clustering DBSCAN](#4-4-parches-planares-y-clustering-dbscan).

<a id="4-4-parches-planares-y-clustering-dbscan"></a>

## 4.4. Parches planares y clustering DBSCAN

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.4. Parches planares y clustering DBSCAN"]
    A --> I1["4.4.1. Planar patches"]
    A --> I2["4.4.2. DBSCAN"]
    A --> I3["4.4.3. Segmentación no es reconocimiento"]
    A --> I4["Implementación práctica prevista — planos, objetos y…"]
```


### 4.4.1. Planar patches

Detectar múltiples parches localmente planos permite describir paredes, mesas o fachadas sin depender solo del plano global dominante. La consistencia de normales y dispersión local resulta relevante.

### 4.4.2. DBSCAN

DBSCAN agrupa puntos por densidad usando dos ideas:

- radio \(\varepsilon\);
- mínimo de puntos para formar una región densa.

Ventajas:

- no exige número de clusters;
- identifica ruido;
- admite formas no convexas.

Limitaciones:

- un único \(\varepsilon\) funciona mal con densidades muy variables;
- el coste depende de búsquedas de vecinos;
- no entiende semántica.

### 4.4.3. Segmentación no es reconocimiento

Separar cinco clusters no significa saber qué objetos son. Esta wiki mantiene la frontera entre geometría y reconocimiento; la clasificación semántica se tratará en el futuro repositorio de IA.

### Implementación práctica prevista — planos, objetos y DBSCAN

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. usar una escena de sobremesa con plano principal y varios objetos
2. estimar el plano con RANSAC y comparar su normal con una referencia
3. eliminar el plano y agrupar el resto con DBSCAN
4. calcular una bounding box para cada cluster
5. repetir con cambios de densidad para mostrar la sensibilidad de eps y min_points

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/11_segmentacion_geometrica/`

**Recursos visuales que deberá generar:**

- plano coloreado
- clusters con identificadores
- bounding boxes
- gráfica de número de clusters vs eps

**Vídeo previsto:**

Un vídeo permitirá variar el umbral RANSAC y `eps` para observar fusiones y fragmentaciones.

**Criterios de validación:**

- la normal del plano se comparará angularmente con ground truth cuando exista
- los parámetros DBSCAN se expresarán en unidades físicas

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Detectar múltiples parches localmente planos permite describir paredes, mesas o fachadas sin depender solo del plano global dominante.

### ➡️ Siguiente lectura recomendada

Continúa con [4.5. ROI, selección y organización de una nube](#4-5-roi-seleccion-y-organizacion-de-una-nube).

<a id="4-5-roi-seleccion-y-organizacion-de-una-nube"></a>

## 4.5. ROI, selección y organización de una nube

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.5. ROI, selección y organización de una nube"]
    A --> I1["4.5.1. Índices frente a copias"]
    A --> I2["4.5.2. Crop en frame correcto"]
```


Antes de un algoritmo costoso conviene limitar el espacio de interés. Una ROI 3D puede definirse mediante:

- AABB;
- OBB;
- frustum de cámara;
- distancia al sensor;
- altura respecto a suelo;
- máscara procedente de imagen.

La selección debe registrarse porque cambia las métricas posteriores. Un ICP con gran fitness después de recortar solo la zona de solape no es comparable con uno evaluado sobre toda la nube.

### 4.5.1. Índices frente a copias

Muchas funciones devuelven índices de inliers. Conservarlos permite relacionar el resultado con la nube original y evita perder trazabilidad.

### 4.5.2. Crop en frame correcto

Una caja definida en mundo y una nube en sensor no pueden compararse directamente. Deben expresarse en el mismo frame.


### 📝 Mini resumen

- Antes de un algoritmo costoso conviene limitar el espacio de interés.

### ➡️ Siguiente lectura recomendada

Continúa con [4.6. Diseño de un preprocesado 3D](#4-6-diseno-de-un-preprocesado-3d).

<a id="4-6-diseno-de-un-preprocesado-3d"></a>

## 4.6. Diseño de un preprocesado 3D




Un pipeline razonable no empieza eligiendo filtros, sino respondiendo:


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.6. Diseño de un preprocesado 3D"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

1. ¿qué geometría quiero conservar?
2. ¿qué escala mínima es relevante?
3. ¿qué ruido tiene el sensor?
4. ¿qué operaciones posteriores dependen de densidad o normales?
5. ¿cómo voy a validar que el preprocesado no destruye información?

Una secuencia habitual para registro puede ser:

```text
validar unidad/frame
→ crop de rango útil
→ voxel downsampling
→ outlier removal si es necesario
→ normales
→ features
```

pero no es una receta universal. Para reconstrucción fina quizá se conserve una copia a resolución completa y se utilice la nube reducida solo para estimar la transformación.

---


### 📝 Mini resumen

- Un pipeline razonable no empieza eligiendo filtros, sino respondiendo: 1.


## 📝 Mini resumen del apartado 4

- **4.1. Submuestreo y elección de la escala de trabajo**
- **4.2. Eliminación estadística y radial de outliers**
- **4.3. Segmentación de planos con RANSAC**
- **4.4. Parches planares y clustering DBSCAN**
- **4.5. ROI, selección y organización de una nube**
- **4.6. Diseño de un preprocesado 3D**

<a id="5-keypoints-y-descriptores-geometricos-3d"></a>

# 5. Keypoints y descriptores geométricos 3D

## 📚 Bibliografía y enlaces de interés
- [Open3D — Global registration](https://www.open3d.org/docs/release/tutorial/pipelines/global_registration.html) — pipeline FPFH + RANSAC/FGR.
- [Rusu, Blodow & Beetz — Fast Point Feature Histograms](https://www.researchgate.net/publication/224347624_Fast_Point_Feature_Histograms_FPFH_for_3D_registration) — FPFH.
- [Zhong — Intrinsic Shape Signatures](https://ieeexplore.ieee.org/document/5457637) — ISS keypoints.
- [PCL Feature overview](https://pointclouds.org/documentation/tutorials/how_features_work.html) — intuición geométrica complementaria.


## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    A["5. Keypoints y descriptores geométricos 3D"]
    A --> S1["5.1. Puntos de interés 3D e ISS"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#5-1-puntos-de-interes-3d-e-iss" "Ir a 5.1. Puntos de interés 3D e ISS"
    A --> S2["5.2. PFH y FPFH"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#5-2-pfh-y-fpfh" "Ir a 5.2. PFH y FPFH"
    A --> S3["5.3. Correspondencias en espacio de descriptor"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#5-3-correspondencias-en-espacio-de-descriptor" "Ir a 5.3. Correspondencias en espacio de d…"
    A --> S4["5.4. Consistencia geométrica y rechazo de asociacione…"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#5-4-consistencia-geometrica-y-rechazo-de-asociaciones-falsas" "Ir a 5.4. Consistencia geométrica y rechaz…"
    A --> S5["5.5. Degeneraciones, simetrías y elección de escala"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#5-5-degeneraciones-simetrias-y-eleccion-de-escala" "Ir a 5.5. Degeneraciones, simetrías y elec…"
```


En registro global no se conoce todavía la transformación. Se necesitan elementos locales que puedan compararse entre source y target pese al cambio de pose. Los descriptores 3D intentan resumir geometría local de forma suficientemente distintiva.


<a id="5-1-puntos-de-interes-3d-e-iss"></a>

## 5.1. Puntos de interés 3D e ISS

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.1. Puntos de interés 3D e ISS"]
    A --> I1["5.1.1. Repetibilidad"]
    A --> I2["5.1.2. Keypoint y descriptor son problemas distintos"]
```


Un keypoint reduce el conjunto de posiciones en las que se calculan descriptores y busca regiones repetibles. En 3D la “esquina” depende de distribución espacial y escala.

ISS utiliza relaciones de autovalores de la dispersión local para detectar puntos donde la geometría cambia de forma significativa, junto con supresión no máxima.

### 5.1.1. Repetibilidad

Un buen detector debe seleccionar posiciones similares cuando:

- cambia la pose;
- cambia moderadamente la densidad;
- hay ruido;
- se observa la superficie parcialmente.

### 5.1.2. Keypoint y descriptor son problemas distintos

El detector decide **dónde** describir. El descriptor decide **cómo** representar ese entorno. FPFH puede calcularse densamente o sobre puntos seleccionados según la pipeline.


### 📝 Mini resumen

- Un keypoint reduce el conjunto de posiciones en las que se calculan descriptores y busca regiones repetibles.

### ➡️ Siguiente lectura recomendada

Continúa con [5.2. PFH y FPFH](#5-2-pfh-y-fpfh).

<a id="5-2-pfh-y-fpfh"></a>

## 5.2. PFH y FPFH

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.2. PFH y FPFH"]
    A --> I1["5.2.1. Geometría de pares"]
    A --> I2["5.2.2. Coste de PFH"]
    A --> I3["5.2.3. Dependencia de normales"]
    A --> I4["5.2.4. Dimensión y distancia"]
    A --> I5["Implementación práctica prevista — ISS + FPFH y visua…"]
```


### 5.2.1. Geometría de pares

PFH describe relaciones angulares entre normales de pares de puntos de un vecindario. Se construye un frame local y se resumen ángulos mediante histogramas.

La idea es capturar forma local de manera relativamente invariante a transformación rígida.

### 5.2.2. Coste de PFH

Considerar todas las parejas de un vecindario puede resultar costoso. FPFH aproxima la información utilizando primero relaciones punto-vecino y después agregando histogramas de vecinos.

### 5.2.3. Dependencia de normales

Si las normales son inestables, el descriptor también. Por eso la secuencia habitual es:

```text
voxel
→ normals
→ FPFH
```

con radio de feature mayor que el de normales.

### 5.2.4. Dimensión y distancia

La implementación habitual de FPFH produce un vector de histograma. Comparar dos vectores con distancia pequeña sugiere similitud local, pero no demuestra que los puntos correspondan al mismo lugar físico.

### Implementación práctica prevista — ISS + FPFH y visualización del espacio de descriptor

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. detectar keypoints ISS en dos nubes de la misma escena con poses distintas
2. estimar normales y FPFH usando radios relacionados con voxel_size
3. mostrar keypoints repetidos después de aplicar ground truth
4. buscar vecinos en espacio FPFH y visualizar matches correctos e incorrectos
5. estudiar cómo cambian repetibilidad y ambigüedad con la escala

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/12_features_3d/`

**Recursos visuales que deberá generar:**

- keypoints en ambas nubes
- líneas de correspondencia
- histogramas FPFH seleccionados
- curva repetibilidad vs escala

**Criterios de validación:**

- si existe ground truth, clasificar correspondencias por error geométrico
- reportar tanto recall como fracción de matches falsos

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- PFH describe relaciones angulares entre normales de pares de puntos de un vecindario.

### ➡️ Siguiente lectura recomendada

Continúa con [5.3. Correspondencias en espacio de descriptor](#5-3-correspondencias-en-espacio-de-descriptor).

<a id="5-3-correspondencias-en-espacio-de-descriptor"></a>

## 5.3. Correspondencias en espacio de descriptor

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.3. Correspondencias en espacio de descriptor"]
    A --> I1["5.3.1. Nearest neighbor y mutual check"]
    A --> I2["5.3.2. Ratio y ambigüedad"]
    A --> I3["5.3.3. Correspondencias sparse y dense"]
```


Para cada descriptor source puede buscarse el vecino más próximo en target. Una correspondencia candidata es:

```math
(\mathbf p_i,\mathbf q_j).
```

Pero la distancia de descriptor vive en un espacio distinto a la distancia geométrica 3D.

### 5.3.1. Nearest neighbor y mutual check

Un mutual check exige que \(j\) sea el mejor match de \(i\) y que \(i\) sea el mejor de \(j\). Reduce asociaciones asimétricas, aunque no resuelve estructuras repetidas.

### 5.3.2. Ratio y ambigüedad

La idea del ratio test puede trasladarse conceptualmente: si el mejor y el segundo mejor descriptor son casi iguales, la asociación es poco distintiva.

### 5.3.3. Correspondencias sparse y dense

El registro global puede trabajar con puntos reducidos y features. El refinamiento local después utiliza correspondencias geométricas densas. Separar ambas etapas reduce coste.


### 📝 Mini resumen

- Para cada descriptor source puede buscarse el vecino más próximo en target.

### ➡️ Siguiente lectura recomendada

Continúa con [5.4. Consistencia geométrica y rechazo de asociaciones falsas](#5-4-consistencia-geometrica-y-rechazo-de-asociaciones-falsas).

<a id="5-4-consistencia-geometrica-y-rechazo-de-asociaciones-falsas"></a>

## 5.4. Consistencia geométrica y rechazo de asociaciones falsas




Una transformación rígida preserva distancias:


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.4. Consistencia geométrica y rechazo de asociaciones…"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

```math
\|\mathbf p_i-\mathbf p_k\|
\approx
\|\mathbf q_j-\mathbf q_l\|.
```

Este hecho permite descartar grupos de correspondencias incompatibles antes de optimizar.

Los `CorrespondenceChecker` de Open3D aplican restricciones de:

- distancia;
- longitud de aristas;
- normales.

RANSAC combina estas comprobaciones con hipótesis aleatorias de transformación.


### 📝 Mini resumen

- Una transformación rígida preserva distancias: Este hecho permite descartar grupos de correspondencias incompatibles antes de optimizar.

### ➡️ Siguiente lectura recomendada

Continúa con [5.5. Degeneraciones, simetrías y elección de escala](#5-5-degeneraciones-simetrias-y-eleccion-de-escala).

<a id="5-5-degeneraciones-simetrias-y-eleccion-de-escala"></a>

## 5.5. Degeneraciones, simetrías y elección de escala




Una habitación con paredes lisas y objetos repetidos puede producir descriptores poco distintivos. Un cilindro o esfera posee simetrías que hacen ambiguas ciertas rotaciones.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.5. Degeneraciones, simetrías y elección de escala"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

Las features no crean información inexistente. Si la geometría no distingue dos poses, el registro debe incorporar:

- otra modalidad sensorial;
- una mejor inicialización;
- contexto más amplio;
- color;
- temporalidad;
- restricciones de movimiento.

Esta idea es fundamental para entender por qué el registro global no puede garantizar una solución correcta en cualquier escena.

---


### 📝 Mini resumen

- Una habitación con paredes lisas y objetos repetidos puede producir descriptores poco distintivos.


## 📝 Mini resumen del apartado 5

- **5.1. Puntos de interés 3D e ISS**
- **5.2. PFH y FPFH**
- **5.3. Correspondencias en espacio de descriptor**
- **5.4. Consistencia geométrica y rechazo de asociaciones falsas**
- **5.5. Degeneraciones, simetrías y elección de escala**

<a id="6-registro-par-a-par-de-nubes-de-puntos"></a>

# 6. Registro par a par de nubes de puntos

## 📚 Bibliografía y enlaces de interés
- [Open3D documentation](https://www.open3d.org/docs/latest/) — Documentación oficial de geometría, pipelines y API.
- [Open3D pipelines](https://www.open3d.org/docs/latest/tutorial/pipelines/index.html) — Tutoriales oficiales de registro, odometría, pose graphs e integración RGB-D.
- [Repositorio Vision-por-Computador — Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D) — Implementaciones Python/C++ asociadas a la hoja.


## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    A["6. Registro par a par de nubes de puntos"]
    A --> S1["6.1. Formulación, observabilidad y función de coste"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#6-1-formulacion-observabilidad-y-funcion-de-coste" "Ir a 6.1. Formulación, observabilidad y fu…"
    A --> S2["6.2. Registro global con FPFH, RANSAC y FGR"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#6-2-registro-global-con-fpfh-ransac-y-fgr" "Ir a 6.2. Registro global con FPFH, RANSAC…"
    A --> S3["6.3. ICP point-to-point"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#6-3-icp-point-to-point" "Ir a 6.3. ICP point-to-point"
    A --> S4["6.4. Point-to-plane, Generalized ICP y Colored ICP"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#6-4-point-to-plane-generalized-icp-y-colored-icp" "Ir a 6.4. Point-to-plane, Generalized ICP…"
    A --> S5["6.5. ICP multiescala, kernels robustos y convergencia"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#6-5-icp-multiescala-kernels-robustos-y-convergencia" "Ir a 6.5. ICP multiescala, kernels robusto…"
    A --> S6["6.6. Fitness, RMSE e información: cómo evaluar un reg…"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#6-6-fitness-rmse-e-informacion-como-evaluar-un-registro" "Ir a 6.6. Fitness, RMSE e información: cóm…"
```


Registrar una nube source \(\mathcal S\) con una target \(\mathcal T\) consiste en estimar una transformación que las exprese en el mismo frame. En el caso rígido:

```math
\mathbf q \approx R\mathbf p+\mathbf t.
```

La teoría de \(SE(3)\) se encuentra en Matrices de Transformación. Aquí se estudian correspondencias, funciones de coste, inicialización y validación.


<a id="6-1-formulacion-observabilidad-y-funcion-de-coste"></a>

## 6.1. Formulación, observabilidad y función de coste

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.1. Formulación, observabilidad y función de coste"]
    A --> I1["6.1.1. Source-to-target"]
    A --> I2["6.1.2. Solape"]
    A --> I3["6.1.3. Observabilidad"]
    A --> I4["6.1.4. Inicialización global y refinamiento local"]
```


### 6.1.1. Source-to-target

La dirección debe documentarse:

```math
T_{t\leftarrow s}.
```

Aplicar la inversa puede producir una nube “movida” que todavía parece plausible. En los ejemplos futuros el nombre de la variable incluirá origen y destino.

### 6.1.2. Solape

ICP asume que existe suficiente región común. Si la mayoría de source no aparece en target, los vecinos más cercanos pueden ser geométricamente incorrectos.

### 6.1.3. Observabilidad

Dos nubes de un plano infinito no restringen todos los grados de libertad con igual fuerza. Una geometría rica en tres dimensiones ofrece mejor condicionamiento.

### 6.1.4. Inicialización global y refinamiento local

Separar:

```text
estimación gruesa
→ transformación dentro de la cuenca correcta
→ refinamiento local
```

es una idea más robusta que esperar que ICP resuelva una rotación arbitraria desde identidad.


### 📝 Mini resumen

- La dirección debe documentarse: Aplicar la inversa puede producir una nube “movida” que todavía parece plausible.

### ➡️ Siguiente lectura recomendada

Continúa con [6.2. Registro global con FPFH, RANSAC y FGR](#6-2-registro-global-con-fpfh-ransac-y-fgr).

<a id="6-2-registro-global-con-fpfh-ransac-y-fgr"></a>

## 6.2. Registro global con FPFH, RANSAC y FGR

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.2. Registro global con FPFH, RANSAC y FGR"]
    A --> I1["6.2.1. Pipeline clásica"]
    A --> I2["6.2.2. RANSAC"]
    A --> I3["6.2.3. Checkers"]
    A --> I4["6.2.4. Fast Global Registration"]
    A --> I5["Implementación práctica prevista — registro global re…"]
```


### 6.2.1. Pipeline clásica

Open3D documenta una secuencia:

1. voxelizar;
2. estimar normales;
3. calcular FPFH;
4. generar correspondencias;
5. aplicar RANSAC con checkers geométricos;
6. refinar con ICP.

El resultado global no tiene que ser milimétrico; debe situar la solución en la cuenca correcta.

### 6.2.2. RANSAC

Cada hipótesis usa un conjunto mínimo de correspondencias para estimar \(T\). Se evalúa cuántos datos son compatibles con ella.

Cuanto mayor sea la tasa de outliers, más hipótesis pueden ser necesarias.

### 6.2.3. Checkers

Comprobar longitudes de arista antes de evaluar todo el modelo ahorra hipótesis absurdas. La consistencia de normales puede aportar otra restricción.

### 6.2.4. Fast Global Registration

FGR formula una optimización robusta que evita la generación exhaustiva de modelos de RANSAC y puede ser considerablemente más rápida. La velocidad no elimina la necesidad de features informativas.

### Implementación práctica prevista — registro global reproducible

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. tomar dos vistas del Stanford Bunny o una escena equivalente con ground truth conocido
2. voxelizar y calcular normales/FPFH con parámetros derivados del voxel
3. comparar RANSAC y Fast Global Registration
4. medir error de rotación y traslación respecto al ground truth además de fitness/RMSE
5. refinar ambas inicializaciones con el mismo ICP para separar calidad global de calidad local

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/13_registro_global/`

**Recursos visuales que deberá generar:**

- source/target inicial
- matches FPFH
- resultado RANSAC
- resultado FGR
- resultado ICP final
- tabla de tiempos y errores

**Criterios de validación:**

- usar exactamente la misma nube reducida para ambos global methods
- reportar fallo cuando el resultado cae en una simetría incorrecta en vez de ocultarlo

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Open3D documenta una secuencia: 1.

### ➡️ Siguiente lectura recomendada

Continúa con [6.3. ICP point-to-point](#6-3-icp-point-to-point).

<a id="6-3-icp-point-to-point"></a>

## 6.3. ICP point-to-point

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.3. ICP point-to-point"]
    A --> I1["6.3.1. Correspondencias dependen de la pose"]
    A --> I2["6.3.2. Umbral máximo de correspondencia"]
    A --> I3["6.3.3. Criterio de parada"]
    A --> I4["Implementación práctica prevista — ICP point-to-point…"]
```


ICP alterna:

1. asociación por proximidad;
2. estimación de transformación.

Para correspondencias \(\mathcal K\), point-to-point minimiza:

```math
E(R,\mathbf t)
=
\sum_{(i,j)\in\mathcal K}
\left\|
\mathbf q_j-(R\mathbf p_i+\mathbf t)
\right\|^2.
```

### 6.3.1. Correspondencias dependen de la pose

Este detalle hace el problema no lineal en conjunto. Si la pose inicial es mala, los vecinos más cercanos pueden corresponder a superficies incorrectas y el algoritmo converge a un mínimo local.

### 6.3.2. Umbral máximo de correspondencia

Excluir pares más lejanos que \(d_{\max}\):

- reduce asociaciones absurdas;
- cambia el conjunto de inliers;
- afecta fitness.

Por eso comparar fitness entre ejecuciones con umbrales diferentes puede ser engañoso.

### 6.3.3. Criterio de parada

Se puede parar por:

- máximo de iteraciones;
- cambio pequeño de fitness;
- cambio pequeño de RMSE;
- incremento de transformación insignificante.

Una convergencia numérica no demuestra que la pose sea correcta.

### Implementación práctica prevista — ICP point-to-point desde distintas inicializaciones

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. crear varias perturbaciones conocidas de una nube target
2. ejecutar ICP desde errores de rotación/traslación crecientes
3. guardar la trayectoria de la transformación por iteración cuando la API lo permita
4. construir un mapa empírico de cuenca de convergencia
5. comparar resultado contra ground truth y no solo contra RMSE

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/14_icp_point_to_point/`

**Recursos visuales que deberá generar:**

- animación de convergencia
- gráfica error inicial vs error final
- fitness/RMSE por iteración

**Vídeo previsto:**

Animación source→target mostrando la transformación acumulada y correspondencias aceptadas.

**Criterios de validación:**

- distinguir convergencia correcta de mínimo local
- fijar semilla y perturbaciones para poder repetir el ensayo

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- ICP alterna: 1.

### ➡️ Siguiente lectura recomendada

Continúa con [6.4. Point-to-plane, Generalized ICP y Colored ICP](#6-4-point-to-plane-generalized-icp-y-colored-icp).

<a id="6-4-point-to-plane-generalized-icp-y-colored-icp"></a>

## 6.4. Point-to-plane, Generalized ICP y Colored ICP

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.4. Point-to-plane, Generalized ICP y Colored ICP"]
    A --> I1["6.4.1. Point-to-plane"]
    A --> I2["6.4.2. Interpretación geométrica"]
    A --> I3["6.4.3. Generalized ICP"]
    A --> I4["6.4.4. Colored ICP"]
    A --> I5["Implementación práctica prevista — comparación point-…"]
```


### 6.4.1. Point-to-plane

Con normal target \(\mathbf n_j\), el residuo:

```math
r_{ij}
=
\mathbf n_j^T
\left(
R\mathbf p_i+\mathbf t-\mathbf q_j
\right)
```

mide separación en dirección normal.

La función de coste:

```math
E=
\sum r_{ij}^2
```

suele converger más rápido en superficies suaves, pero depende de normales fiables.

### 6.4.2. Interpretación geométrica

Desplazarse tangencialmente sobre un plano produce poco residuo point-to-plane. Si toda la escena es un único plano, ciertos movimientos quedan mal condicionados.

### 6.4.3. Generalized ICP

GICP incorpora estructura local/covarianzas y puede verse como una generalización probabilística de variantes clásicas. Resulta útil en nubes con geometría local anisotrópica.

### 6.4.4. Colored ICP

Colored ICP combina término geométrico y fotométrico. El color ayuda a restringir deslizamiento tangencial sobre superficies geométricamente planas si existe textura coherente.

No funciona bien cuando:

- cambia iluminación;
- color y depth están mal registrados;
- hay autoexposición;
- la superficie carece de textura.

### Implementación práctica prevista — comparación point-to-point, point-to-plane, GICP y Colored ICP

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. usar al menos una escena geométricamente rica y otra dominada por un plano texturizado
2. ejecutar las variantes desde la misma inicialización
3. medir error de pose, fitness, RMSE e iteraciones
4. corromper normales para mostrar dependencia de point-to-plane
5. alterar color o iluminación sintéticamente para mostrar las limitaciones de Colored ICP

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/15_icp_variantes/`

**Recursos visuales que deberá generar:**

- tabla comparativa
- residuos geométricos
- efecto de normales incorrectas
- efecto de color alterado

**Criterios de validación:**

- todas las variantes usarán el mismo ground truth
- los parámetros particulares de cada método se documentarán por separado

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Con normal target \(\mathbf nj\), el residuo: mide separación en dirección normal.

### ➡️ Siguiente lectura recomendada

Continúa con [6.5. ICP multiescala, kernels robustos y convergencia](#6-5-icp-multiescala-kernels-robustos-y-convergencia).

<a id="6-5-icp-multiescala-kernels-robustos-y-convergencia"></a>

## 6.5. ICP multiescala, kernels robustos y convergencia

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.5. ICP multiescala, kernels robustos y convergencia"]
    A --> I1["6.5.1. Coarse-to-fine"]
    A --> I2["6.5.2. Kernels robustos"]
    A --> I3["6.5.3. Robustez no sustituye correspondencias correct…"]
    A --> I4["6.5.4. Callback y diagnóstico"]
```


### 6.5.1. Coarse-to-fine

En escala gruesa:

- menos puntos;
- correspondencia más tolerante;
- mayor cuenca de convergencia.

En escala fina:

- más detalle;
- umbral menor;
- precisión final mayor.

Una estrategia:

```text
voxel grande → ICP
↓
transformación
↓
voxel medio → ICP
↓
transformación
↓
resolución fina → ICP
```

### 6.5.2. Kernels robustos

Outliers residuales pueden limitarse con pérdidas robustas. En lugar de penalizar cuadráticamente cualquier residuo, la influencia de valores grandes se satura o reduce.

### 6.5.3. Robustez no sustituye correspondencias correctas

Un kernel robusto ayuda frente a una fracción de asociaciones malas. No puede recuperar una pose arbitraria si casi todas las correspondencias están equivocadas.

### 6.5.4. Callback y diagnóstico

La Tensor API permite observar métricas por iteración en ICP. Registrar esta evolución ayuda a distinguir:

- convergencia estable;
- estancamiento;
- salto de correspondencias;
- ausencia de solape.


### 📝 Mini resumen

- En escala gruesa: En escala fina: Una estrategia: Outliers residuales pueden limitarse con pérdidas robustas.

### ➡️ Siguiente lectura recomendada

Continúa con [6.6. Fitness, RMSE e información: cómo evaluar un registro](#6-6-fitness-rmse-e-informacion-como-evaluar-un-registro).

<a id="6-6-fitness-rmse-e-informacion-como-evaluar-un-registro"></a>

## 6.6. Fitness, RMSE e información: cómo evaluar un registro

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.6. Fitness, RMSE e información: cómo evaluar un reg…"]
    A --> I1["6.6.1. Fitness"]
    A --> I2["6.6.2. Inlier RMSE"]
    A --> I3["6.6.3. Error de pose"]
    A --> I4["6.6.4. Matriz de información"]
    A --> I5["6.6.5. Evaluación multidimensional"]
```


### 6.6.1. Fitness

Fitness suele expresar fracción de puntos/correspondencias aceptadas bajo un umbral. Depende del umbral y del solape.

### 6.6.2. Inlier RMSE

Mide error dentro del conjunto aceptado. Un RMSE pequeño con muy pocos inliers puede ser engañoso.

### 6.6.3. Error de pose

Si existe ground truth:

```math
\Delta T
=
T_{\text{gt}}^{-1}T_{\text{est}}.
```

A partir de \(\Delta T\) se reportan:

- error traslacional;
- error angular.

### 6.6.4. Matriz de información

La información aproximada de una restricción permite ponderarla después en un pose graph. Una restricción bien condicionada debe influir más que una asociación débil.

### 6.6.5. Evaluación multidimensional

Un resultado de registro debería acompañarse de:

| Métrica | Responde a |
|---|---|
| tiempo | ¿cuánto cuesta? |
| fitness | ¿cuánto solape compatible? |
| inlier RMSE | ¿qué residuo tienen los inliers? |
| error de pose | ¿qué tan correcta es la transformación? |
| número de puntos | ¿con qué resolución se obtuvo? |
| condición geométrica | ¿qué grados de libertad están bien observados? |

---


### 📝 Mini resumen

- Fitness suele expresar fracción de puntos/correspondencias aceptadas bajo un umbral.


## 📝 Mini resumen del apartado 6

- **6.1. Formulación, observabilidad y función de coste**
- **6.2. Registro global con FPFH, RANSAC y FGR**
- **6.3. ICP point-to-point**
- **6.4. Point-to-plane, Generalized ICP y Colored ICP**
- **6.5. ICP multiescala, kernels robustos y convergencia**
- **6.6. Fitness, RMSE e información: cómo evaluar un registro**

<a id="7-registro-multiway-y-optimizacion-de-pose-graphs"></a>

# 7. Registro multiway y optimización de pose graphs

## 📚 Bibliografía y enlaces de interés
- [Open3D — Multiway registration](https://www.open3d.org/docs/release/tutorial/pipelines/multiway_registration.html).
- [Choi, Zhou & Koltun — *Robust Reconstruction of Indoor Scenes*](https://vladlen.info/publications/robust-reconstruction-of-indoor-scenes/) — optimización y reconstrucción multi-view.
- [Open3D global optimization API](https://www.open3d.org/docs/release/python_api/open3d.pipelines.registration.global_optimization.html).
- [Grafos — Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos).


## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    A["7. Registro multiway y optimización de pose graphs"]
    A --> S1["7.1. Por qué acumular transformaciones produce drift"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#7-1-por-que-acumular-transformaciones-produce-drift" "Ir a 7.1. Por qué acumular transformacione…"
    A --> S2["7.2. Nodos, aristas y restricciones de un pose graph"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#7-2-nodos-aristas-y-restricciones-de-un-pose-graph" "Ir a 7.2. Nodos, aristas y restricciones d…"
    A --> S3["7.3. Aristas de odometría y cierres no fiables"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#7-3-aristas-de-odometria-y-cierres-no-fiables" "Ir a 7.3. Aristas de odometría y cierres n…"
    A --> S4["7.4. Optimización global y matrices de información"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#7-4-optimizacion-global-y-matrices-de-informacion" "Ir a 7.4. Optimización global y matrices d…"
    A --> S5["7.5. Relación con SLAM"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#7-5-relacion-con-slam" "Ir a 7.5. Relación con SLAM"
```


Alinear una secuencia de nubes solo con transformaciones consecutivas acumula error. El registro multiway representa las poses como variables conectadas por restricciones y optimiza el conjunto.

Este apartado utiliza un **pose graph geométrico**. La teoría general de grafos está en [Grafos — Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos), y la formulación de SLAM se desarrolla en [[SLAM]].


<a id="7-1-por-que-acumular-transformaciones-produce-drift"></a>

## 7.1. Por qué acumular transformaciones produce drift




Si:


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.1. Por qué acumular transformaciones produce drift"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

```math
T_{0\leftarrow k}
=
T_{0\leftarrow 1}
T_{1\leftarrow 2}
\cdots
T_{k-1\leftarrow k},
```

cada error relativo se propaga. Incluso pequeños sesgos producen drift creciente.

Si la secuencia vuelve al inicio, la pose acumulada puede no cerrar el ciclo. Ese desacuerdo aporta una restricción global útil.


### 📝 Mini resumen

- Si: cada error relativo se propaga.

### ➡️ Siguiente lectura recomendada

Continúa con [7.2. Nodos, aristas y restricciones de un pose graph](#7-2-nodos-aristas-y-restricciones-de-un-pose-graph).

<a id="7-2-nodos-aristas-y-restricciones-de-un-pose-graph"></a>

## 7.2. Nodos, aristas y restricciones de un pose graph

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.2. Nodos, aristas y restricciones de un pose graph"]
    A --> I1["7.2.1. Gauge freedom"]
```


Cada nodo representa una pose \(T_i\). Cada arista contiene una medida relativa \(Z_{ij}\) entre dos nodos.

Conceptualmente se minimiza un error:

```math
e_{ij}
=
\operatorname{Log}
\left(
Z_{ij}^{-1}
T_i^{-1}T_j
\right).
```

La teoría de Lie y parametrización puede consultarse en Matrices de Transformación; aquí interesa entender que todas las restricciones deben ser mutuamente consistentes.

### 7.2.1. Gauge freedom

Si solo importan transformaciones relativas, mover todo el mapa rígidamente no cambia los errores. Se fija un nodo de referencia para eliminar esa libertad.


### 📝 Mini resumen

- Cada nodo representa una pose \(Ti\).

### ➡️ Siguiente lectura recomendada

Continúa con [7.3. Aristas de odometría y cierres no fiables](#7-3-aristas-de-odometria-y-cierres-no-fiables).

<a id="7-3-aristas-de-odometria-y-cierres-no-fiables"></a>

## 7.3. Aristas de odometría y cierres no fiables

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.3. Aristas de odometría y cierres no fiables"]
    A --> I1["7.3.1. Loop geométrico frente a loop de SLAM"]
```


Open3D diferencia conceptualmente:

- aristas confiables entre nubes vecinas;
- aristas `uncertain` para asociaciones no secuenciales.

Una falsa loop edge puede deformar todo el mapa. Por eso las restricciones no secuenciales necesitan verificación geométrica más estricta.

### 7.3.1. Loop geométrico frente a loop de SLAM

En una colección de scans sin semántica temporal, un “loop” es simplemente una restricción entre dos geometrías alejadas en la secuencia. En SLAM existe además detección de lugar, estado del robot y mapas activos.


### 📝 Mini resumen

- Open3D diferencia conceptualmente: Una falsa loop edge puede deformar todo el mapa.

### ➡️ Siguiente lectura recomendada

Continúa con [7.4. Optimización global y matrices de información](#7-4-optimizacion-global-y-matrices-de-informacion).

<a id="7-4-optimizacion-global-y-matrices-de-informacion"></a>

## 7.4. Optimización global y matrices de información

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.4. Optimización global y matrices de información"]
    A --> I1["7.4.1. Información de una arista"]
    A --> I2["7.4.2. Optimizar no corrige un loop falso arbitrario"]
    A --> I3["Implementación práctica prevista — registro multiway…"]
```


Open3D permite Gauss-Newton y Levenberg-Marquardt. La optimización utiliza:

- poses iniciales;
- transformaciones relativas;
- matrices de información;
- criterios de convergencia;
- umbral de poda de aristas.

Levenberg-Marquardt suele ofrecer mejor comportamiento de convergencia en el tutorial oficial.

### 7.4.1. Información de una arista

Una restricción obtenida de mucho solape y buena geometría debe tener más peso. La matriz de información aproxima esa confianza.

### 7.4.2. Optimizar no corrige un loop falso arbitrario

La robustez global ayuda, pero una asociación muy errónea puede llevar el problema a una solución incorrecta. La validación de edges sigue siendo esencial.

### Implementación práctica prevista — registro multiway de una secuencia

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. usar varias vistas del Bunny o una secuencia RGB-D con poses ground truth
2. crear primero una solución por acumulación de registros consecutivos y medir drift
3. añadir restricciones no consecutivas verificadas geométricamente
4. construir el pose graph con información y flag uncertain apropiados
5. optimizar y comparar trayectorias/nubes antes y después

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/16_multiway_pose_graph/`

**Recursos visuales que deberá generar:**

- nube acumulada con drift
- pose graph antes/después
- mapa optimizado
- gráfica de error de pose por frame

**Vídeo previsto:**

Animación del pose graph deformándose desde la inicialización acumulada hasta la solución global.

**Criterios de validación:**

- reportar qué aristas son secuenciales y cuáles loops
- el ground truth se utilizará solo para evaluar, no para optimizar el caso principal

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Open3D permite Gauss-Newton y Levenberg-Marquardt.

### ➡️ Siguiente lectura recomendada

Continúa con [7.5. Relación con SLAM](#7-5-relacion-con-slam).

<a id="7-5-relacion-con-slam"></a>

## 7.5. Relación con SLAM




El pose graph de Open3D permite entender de forma aislada una idea central de SLAM: combinar restricciones locales y globales para reducir drift.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.5. Relación con SLAM"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

Sin embargo, un sistema SLAM completo añade:

- estimación online;
- selección de keyframes;
- landmarks;
- data association temporal;
- relocalización;
- loop detection;
- gestión de incertidumbre;
- posible fusión de IMU.

Por eso esta hoja no sustituye [[SLAM]]. Open3D se utilizará como laboratorio geométrico y herramienta de procesamiento del mapa.

---


### 📝 Mini resumen

- El pose graph de Open3D permite entender de forma aislada una idea central de SLAM: combinar restricciones locales y globales para reducir drift.


## 📝 Mini resumen del apartado 7

- **7.1. Por qué acumular transformaciones produce drift**
- **7.2. Nodos, aristas y restricciones de un pose graph**
- **7.3. Aristas de odometría y cierres no fiables**
- **7.4. Optimización global y matrices de información**
- **7.5. Relación con SLAM**

<a id="8-reconstruccion-de-superficies-y-tratamiento-de-mallas"></a>

# 8. Reconstrucción de superficies y tratamiento de mallas

## 📚 Bibliografía y enlaces de interés
- [Open3D — Surface reconstruction](https://www.open3d.org/docs/release/tutorial/geometry/surface_reconstruction.html).
- [Edelsbrunner & Mücke — Alpha Shapes](https://dl.acm.org/doi/10.1145/174462.156635).
- [Bernardini et al. — Ball-Pivoting Algorithm](https://ieeexplore.ieee.org/document/817351).
- [Kazhdan, Bolitho & Hoppe — Poisson Surface Reconstruction](https://hhoppe.com/poissonrecon.pdf).
- [Open3D — Mesh](https://www.open3d.org/docs/release/tutorial/geometry/mesh.html).


## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    A["8. Reconstrucción de superficies y tratamiento de mal…"]
    A --> S1["8.1. De muestras discretas a una superficie"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#8-1-de-muestras-discretas-a-una-superficie" "Ir a 8.1. De muestras discretas a una supe…"
    A --> S2["8.2. Alpha Shapes, Ball Pivoting y Poisson"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#8-2-alpha-shapes-ball-pivoting-y-poisson" "Ir a 8.2. Alpha Shapes, Ball Pivoting y Po…"
    A --> S3["8.3. Topología, normales y orientación de la malla"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#8-3-topologia-normales-y-orientacion-de-la-malla" "Ir a 8.3. Topología, normales y orientació…"
    A --> S4["8.4. Limpieza, suavizado y simplificación"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#8-4-limpieza-suavizado-y-simplificacion" "Ir a 8.4. Limpieza, suavizado y simplifica…"
    A --> S5["8.5. Muestreo de puntos desde una malla"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#8-5-muestreo-de-puntos-desde-una-malla" "Ir a 8.5. Muestreo de puntos desde una mal…"
    A --> S6["8.6. Selección del método de reconstrucción"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#8-6-seleccion-del-metodo-de-reconstruccion" "Ir a 8.6. Selección del método de reconstr…"
```


Una nube muestrea una superficie, pero no especifica qué puntos están conectados. Para render, simulación, cálculo de área, ray casting o fabricación, suele necesitarse una malla.

La reconstrucción de superficie es un problema inverso: existen muchas superficies compatibles con el mismo conjunto de muestras. Los métodos se distinguen por las hipótesis que imponen.


<a id="8-1-de-muestras-discretas-a-una-superficie"></a>

## 8.1. De muestras discretas a una superficie

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.1. De muestras discretas a una superficie"]
    A --> I1["8.1.1. Información que falta"]
    A --> I2["8.1.2. Muestreo y ruido"]
    A --> I3["8.1.3. Normales"]
```


### 8.1.1. Información que falta

Los puntos no indican explícitamente:

- conectividad;
- interior/exterior;
- agujeros reales frente a falta de medida;
- continuidad entre regiones;
- topología.

Un método de reconstrucción debe inferir parte de esa estructura.

### 8.1.2. Muestreo y ruido

Si la separación entre puntos es mayor que el detalle a reconstruir, el detalle se ha perdido. Ningún algoritmo puede recuperarlo geométricamente sin introducir un prior.

### 8.1.3. Normales

BPA y especialmente Poisson se benefician o dependen de normales consistentes. La orientación incorrecta puede invertir regiones o degradar la superficie.


### 📝 Mini resumen

- Los puntos no indican explícitamente: Un método de reconstrucción debe inferir parte de esa estructura.

### ➡️ Siguiente lectura recomendada

Continúa con [8.2. Alpha Shapes, Ball Pivoting y Poisson](#8-2-alpha-shapes-ball-pivoting-y-poisson).

<a id="8-2-alpha-shapes-ball-pivoting-y-poisson"></a>

## 8.2. Alpha Shapes, Ball Pivoting y Poisson

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.2. Alpha Shapes, Ball Pivoting y Poisson"]
    A --> I1["8.2.1. Alpha Shapes"]
    A --> I2["8.2.2. Ball Pivoting"]
    A --> I3["8.2.3. Poisson"]
    A --> I4["Implementación práctica prevista — Alpha Shapes vs BP…"]
```


### 8.2.1. Alpha Shapes

Alpha Shapes puede entenderse como una generalización del convex hull controlada por \(\alpha\). Valores grandes tienden hacia una envolvente convexa; valores menores permiten concavidades pero pueden fragmentar la geometría.

Es sensible a:

- escala;
- densidad;
- elección de \(\alpha\).

### 8.2.2. Ball Pivoting

Se imagina una esfera de radio \(r\) que pivota sobre puntos vecinos y forma triángulos cuando toca tres muestras.

Funciona bien cuando:

- la superficie está suficientemente muestreada;
- existe un radio comparable a la separación entre muestras.

Puede utilizar varios radios para adaptarse a densidad.

### 8.2.3. Poisson

Poisson trata las normales orientadas como muestras de un campo vectorial y reconstruye una función implícita cuya superficie de nivel aproxima el objeto.

Ventajas:

- produce superficies suaves;
- maneja ruido razonablemente;
- tiende a cerrar la superficie.

Limitaciones:

- puede “inventar” cierre en zonas no observadas;
- exige normales orientadas;
- resolución y profundidad del octree afectan coste/detalle.

### Implementación práctica prevista — Alpha Shapes vs BPA vs Poisson

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. partir de la misma nube muestreada desde una malla ground truth
2. reconstruir con Alpha Shapes, BPA y Poisson usando varios parámetros
3. comparar número de triángulos, regiones desconectadas y error respecto a ground truth
4. repetir con ruido y huecos de observación
5. visualizar qué superficies son interpoladas o cerradas por cada método

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/17_reconstruccion_superficies/`

**Recursos visuales que deberá generar:**

- mallas de los tres métodos
- mapa de distancia a ground truth
- efecto de parámetros
- secciones mostrando huecos

**Criterios de validación:**

- las comparaciones usarán el mismo conjunto de puntos
- la evaluación distinguirá distancia geométrica de calidad topológica

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Alpha Shapes puede entenderse como una generalización del convex hull controlada por \(\alpha\).

### ➡️ Siguiente lectura recomendada

Continúa con [8.3. Topología, normales y orientación de la malla](#8-3-topologia-normales-y-orientacion-de-la-malla).

<a id="8-3-topologia-normales-y-orientacion-de-la-malla"></a>

## 8.3. Topología, normales y orientación de la malla

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.3. Topología, normales y orientación de la malla"]
    A --> I1["8.3.1. Vértices, aristas y triángulos"]
    A --> I2["8.3.2. Normales de cara y vértice"]
    A --> I3["8.3.3. Manifold"]
```


### 8.3.1. Vértices, aristas y triángulos

Una malla triangular:

```math
\mathcal M=(V,F)
```

contiene vértices \(V\) y caras \(F\) que referencian índices de vértice. La conectividad permite definir vecindarios de superficie que no existen en una point cloud.

### 8.3.2. Normales de cara y vértice

Una normal de cara proviene del producto vectorial de dos aristas. La normal de vértice suele agregarse a partir de caras vecinas para shading suave.

La orientación del orden de vértices determina el sentido de la normal.

### 8.3.3. Manifold

Una malla manifold 2D tiene una estructura local semejante a un disco —salvo bordes—. Reconstrucciones reales pueden contener:

- aristas non-manifold;
- vértices duplicados;
- triángulos degenerados;
- componentes desconectadas;
- self-intersections.

Estas propiedades importan para simulación o fabricación aunque la malla “se vea bien”.


### 📝 Mini resumen

- Una malla triangular: contiene vértices \(V\) y caras \(F\) que referencian índices de vértice.

### ➡️ Siguiente lectura recomendada

Continúa con [8.4. Limpieza, suavizado y simplificación](#8-4-limpieza-suavizado-y-simplificacion).

<a id="8-4-limpieza-suavizado-y-simplificacion"></a>

## 8.4. Limpieza, suavizado y simplificación

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.4. Limpieza, suavizado y simplificación"]
    A --> I1["8.4.1. Limpieza"]
    A --> I2["8.4.2. Suavizado"]
    A --> I3["8.4.3. Simplificación"]
```


### 8.4.1. Limpieza

Operaciones típicas:

- eliminar vértices duplicados;
- eliminar triángulos duplicados;
- eliminar triángulos degenerados;
- eliminar componentes pequeñas;
- eliminar vértices no referenciados.

### 8.4.2. Suavizado

Un filtro Laplaciano mueve vértices respecto a vecinos y puede reducir ruido, pero también contraer la superficie. Métodos como Taubin intentan reducir ese shrinkage.

### 8.4.3. Simplificación

Reducir triángulos es útil para render y cálculo. Quadric error metrics intenta conservar geometría importante al colapsar aristas.

La simplificación debe evaluarse por error geométrico, no solo por porcentaje de triángulos eliminados.


### 📝 Mini resumen

- Operaciones típicas: Un filtro Laplaciano mueve vértices respecto a vecinos y puede reducir ruido, pero también contraer la superficie.

### ➡️ Siguiente lectura recomendada

Continúa con [8.5. Muestreo de puntos desde una malla](#8-5-muestreo-de-puntos-desde-una-malla).

<a id="8-5-muestreo-de-puntos-desde-una-malla"></a>

## 8.5. Muestreo de puntos desde una malla




Una malla puede convertirse de nuevo a point cloud mediante:


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.5. Muestreo de puntos desde una malla"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

- muestreo uniforme sobre área;
- Poisson disk sampling.

Poisson disk busca distribución más regular y evita acumulaciones aleatorias. Es útil para construir datasets sintéticos de registro donde se conoce la geometría original.


### 📝 Mini resumen

- Una malla puede convertirse de nuevo a point cloud mediante: Poisson disk busca distribución más regular y evita acumulaciones aleatorias.

### ➡️ Siguiente lectura recomendada

Continúa con [8.6. Selección del método de reconstrucción](#8-6-seleccion-del-metodo-de-reconstruccion).

<a id="8-6-seleccion-del-metodo-de-reconstruccion"></a>

## 8.6. Selección del método de reconstrucción




| Situación | Método candidato | Motivo |
|---|---|---|
| nube densa y normales buenas | Poisson | suavidad y superficie implícita |
| muestreo aproximadamente uniforme | BPA | construcción local intuitiva |
| necesidad de controlar concavidad | Alpha Shapes | parámetro geométrico explícito |
| reconstrucción RGB-D secuencial | TSDF | integra observaciones y ruido |

No es una tabla de reglas absolutas. La densidad, topología esperada y aplicación final deben decidir.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.6. Selección del método de reconstrucción"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

---


### 📝 Mini resumen

- No es una tabla de reglas absolutas.


## 📝 Mini resumen del apartado 8

- **8.1. De muestras discretas a una superficie**
- **8.2. Alpha Shapes, Ball Pivoting y Poisson**
- **8.3. Topología, normales y orientación de la malla**
- **8.4. Limpieza, suavizado y simplificación**
- **8.5. Muestreo de puntos desde una malla**
- **8.6. Selección del método de reconstrucción**

<a id="9-integracion-volumetrica-y-reconstruccion-densa"></a>

# 9. Integración volumétrica y reconstrucción densa

## 📚 Bibliografía y enlaces de interés
- [Curless & Levoy — *A Volumetric Method for Building Complex Models from Range Images*](https://graphics.stanford.edu/papers/volrange/).
- [Open3D — RGB-D integration / reconstruction system](https://www.open3d.org/docs/release/tutorial/reconstruction_system/index.html).
- [Open3D — VoxelBlockGrid integration](https://www.open3d.org/docs/release/tutorial/t_reconstruction_system/integration.html).
- [Newcombe et al. — KinectFusion](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ismar2011.pdf) — referencia histórica de fusión TSDF en tiempo real.


## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    A["9. Integración volumétrica y reconstrucción densa"]
    A --> S1["9.1. Occupancy, SDF y TSDF"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#9-1-occupancy-sdf-y-tsdf" "Ir a 9.1. Occupancy, SDF y TSDF"
    A --> S2["9.2. Integración TSDF de secuencias RGB-D"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#9-2-integracion-tsdf-de-secuencias-rgb-d" "Ir a 9.2. Integración TSDF de secuencias R…"
    A --> S3["9.3. Error de pose y consistencia volumétrica"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#9-3-error-de-pose-y-consistencia-volumetrica" "Ir a 9.3. Error de pose y consistencia vol…"
    A --> S4["9.4. VoxelBlockGrid, Tensor API y reconstrucción esca…"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#9-4-voxelblockgrid-tensor-api-y-reconstruccion-escalable" "Ir a 9.4. VoxelBlockGrid, Tensor API y rec…"
    A --> S5["9.5. Extracción de nube y malla"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#9-5-extraccion-de-nube-y-malla" "Ir a 9.5. Extracción de nube y malla"
    A --> S6["9.6. Fallos típicos de una reconstrucción densa"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#9-6-fallos-tipicos-de-una-reconstruccion-densa" "Ir a 9.6. Fallos típicos de una reconstruc…"
```


Registrar nubes y concatenarlas conserva todas las muestras y puede producir superficies gruesas o duplicadas por ruido. Una representación volumétrica integra observaciones dentro de una rejilla y estima una superficie implícita.


<a id="9-1-occupancy-sdf-y-tsdf"></a>

## 9.1. Occupancy, SDF y TSDF

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.1. Occupancy, SDF y TSDF"]
    A --> I1["9.1.1. Occupancy"]
    A --> I2["9.1.2. Signed Distance Function"]
    A --> I3["9.1.3. Truncated SDF"]
```


### 9.1.1. Occupancy

Una rejilla de ocupación representa si una celda se considera libre, ocupada o desconocida. No codifica necesariamente distancia precisa a superficie.

### 9.1.2. Signed Distance Function

Una SDF ideal asigna a cada posición la distancia a la superficie con signo:

```math
\phi(\mathbf x)
=
\pm d(\mathbf x,\mathcal S).
```

El signo separa interior y exterior según la convención.

### 9.1.3. Truncated SDF

TSDF limita el valor de distancia a una banda alrededor de la superficie:

```math
\phi_T
=
\operatorname{clip}
\left(
\frac{\phi}{\mu},
-1,
1
\right),
```

donde \(\mu\) es la distancia de truncado.

Integrar varias observaciones promedia ruido cerca de la superficie.


### 📝 Mini resumen

- Una rejilla de ocupación representa si una celda se considera libre, ocupada o desconocida.

### ➡️ Siguiente lectura recomendada

Continúa con [9.2. Integración TSDF de secuencias RGB-D](#9-2-integracion-tsdf-de-secuencias-rgb-d).

<a id="9-2-integracion-tsdf-de-secuencias-rgb-d"></a>

## 9.2. Integración TSDF de secuencias RGB-D

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.2. Integración TSDF de secuencias RGB-D"]
    A --> I1["9.2.1. Peso"]
    A --> I2["9.2.2. Color"]
    A --> I3["Implementación práctica prevista — integración TSDF c…"]
```


Para cada frame se necesitan:

- depth;
- intrínsecos;
- pose;
- parámetros del volumen.

La pose transforma la observación al volumen global. Una estimación incorrecta no se arregla con averaging: introduce superficies duplicadas o borrosas.

### 9.2.1. Peso

Cada medida puede actualizar TSDF y un peso acumulado. La idea básica:

```math
D_{\text{new}}
=
\frac{
w_{\text{old}}D_{\text{old}}
+
w_{\text{obs}}D_{\text{obs}}
}{
w_{\text{old}}+w_{\text{obs}}
}.
```

Implementaciones reales incluyen truncado y criterios de validez.

### 9.2.2. Color

Puede integrarse color junto con geometría, asumiendo registro correcto entre RGB y depth.

### Implementación práctica prevista — integración TSDF con poses ground truth y poses perturbadas

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. integrar una secuencia RGB-D utilizando primero poses ground truth
2. extraer point cloud y mesh del volumen
3. repetir con ruido creciente en poses para mostrar el efecto de error de trayectoria
4. comparar varios voxel_size y truncation distance
5. medir coste, memoria y distancia de la superficie reconstruida a una referencia cuando exista

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/18_integracion_tsdf/`

**Recursos visuales que deberá generar:**

- mesh ground truth pose
- mesh con drift
- cortes del TSDF
- gráficas de error vs voxel/pose

**Vídeo previsto:**

Reconstrucción incremental mostrando cómo el volumen incorpora cada frame.

**Criterios de validación:**

- los experimentos usarán las mismas imágenes
- se separará explícitamente error de depth de error de pose

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Para cada frame se necesitan: La pose transforma la observación al volumen global.

### ➡️ Siguiente lectura recomendada

Continúa con [9.3. Error de pose y consistencia volumétrica](#9-3-error-de-pose-y-consistencia-volumetrica).

<a id="9-3-error-de-pose-y-consistencia-volumetrica"></a>

## 9.3. Error de pose y consistencia volumétrica

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.3. Error de pose y consistencia volumétrica"]
    A --> I1["9.3.1. Traslación"]
    A --> I2["9.3.2. Rotación"]
    A --> I3["9.3.3. Drift"]
    A --> I4["9.3.4. Loop closure y reintegración"]
```


### 9.3.1. Traslación

Un error de centímetros desplaza la superficie observada. Si el voxel es de milímetros, el desplazamiento abarca muchos voxels.

### 9.3.2. Rotación

Un pequeño error angular produce un desplazamiento que crece con distancia al centro de cámara:

```math
\Delta x \approx r\,\Delta\theta
```

para ángulos pequeños.

### 9.3.3. Drift

En una secuencia larga, integrar directamente una trayectoria con drift produce inconsistencias globales. Una optimización posterior de poses no siempre puede “desintegrar” fácilmente un volumen ya fusionado. Por eso muchas pipelines reconstruyen de nuevo después de optimizar.

### 9.3.4. Loop closure y reintegración

Cuando SLAM corrige la trayectoria, la reconstrucción densa puede necesitar actualizarse. Esta interfaz entre pose estimation y mapping denso es una decisión de arquitectura importante.


### 📝 Mini resumen

- Un error de centímetros desplaza la superficie observada.

### ➡️ Siguiente lectura recomendada

Continúa con [9.4. VoxelBlockGrid, Tensor API y reconstrucción escalable](#9-4-voxelblockgrid-tensor-api-y-reconstruccion-escalable).

<a id="9-4-voxelblockgrid-tensor-api-y-reconstruccion-escalable"></a>

## 9.4. VoxelBlockGrid, Tensor API y reconstrucción escalable

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.4. VoxelBlockGrid, Tensor API y reconstrucción esca…"]
    A --> I1["9.4.1. Hashing espacial"]
    A --> I2["9.4.2. Resolución frente a memoria"]
```


Una rejilla densa reserva memoria incluso en espacio vacío. VoxelBlockGrid utiliza bloques activos para trabajar de forma más escalable.

La Tensor API facilita:

- ejecución sobre dispositivos;
- atributos volumétricos;
- integración y extracción;
- grandes escenas.

### 9.4.1. Hashing espacial

Una estructura hash permite localizar bloques por coordenadas discretas sin reservar un volumen completo. El coste depende de cuántos bloques se activan alrededor de superficies observadas.

### 9.4.2. Resolución frente a memoria

Reducir voxel size por 2 en cada eje puede aumentar el número potencial de celdas volumétricas aproximadamente por 8. La resolución debe responder a una necesidad física.


### 📝 Mini resumen

- Una rejilla densa reserva memoria incluso en espacio vacío.

### ➡️ Siguiente lectura recomendada

Continúa con [9.5. Extracción de nube y malla](#9-5-extraccion-de-nube-y-malla).

<a id="9-5-extraccion-de-nube-y-malla"></a>

## 9.5. Extracción de nube y malla




Del volumen se puede extraer:


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.5. Extracción de nube y malla"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

- superficie como point cloud;
- malla mediante isosuperficie;
- atributos de color.

El resultado debe distinguirse del conjunto de puntos originales: representa una **estimación integrada**.


### 📝 Mini resumen

- Del volumen se puede extraer: El resultado debe distinguirse del conjunto de puntos originales: representa una estimación integrada.

### ➡️ Siguiente lectura recomendada

Continúa con [9.6. Fallos típicos de una reconstrucción densa](#9-6-fallos-tipicos-de-una-reconstruccion-densa).

<a id="9-6-fallos-tipicos-de-una-reconstruccion-densa"></a>

## 9.6. Fallos típicos de una reconstrucción densa




| Síntoma | Causa posible |
|---|---|
| paredes dobles | error de pose o sincronización |
| escala incorrecta | depth_scale o trayectoria con escala errónea |
| superficie muy suave | voxel grande / truncado grande |
| huecos | falta de observaciones o rango inválido |
| “cierre” artificial | prior del método / visibilidad insuficiente |
| colores desplazados | RGB-depth mal registrado |
| consumo de memoria excesivo | resolución volumétrica no justificada |

La visualización final no basta. Debe conservarse la trazabilidad hacia poses y frames.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["9.6. Fallos típicos de una reconstrucción densa"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

---


### 📝 Mini resumen

- La visualización final no basta.


## 📝 Mini resumen del apartado 9

- **9.1. Occupancy, SDF y TSDF**
- **9.2. Integración TSDF de secuencias RGB-D**
- **9.3. Error de pose y consistencia volumétrica**
- **9.4. VoxelBlockGrid, Tensor API y reconstrucción escalable**
- **9.5. Extracción de nube y malla**
- **9.6. Fallos típicos de una reconstrucción densa**

<a id="10-ray-casting-consultas-de-distancia-y-representaciones-volumetricas"></a>

# 10. Ray casting, consultas de distancia y representaciones volumétricas

## 📚 Bibliografía y enlaces de interés
- [Open3D — Ray Casting](https://www.open3d.org/docs/release/tutorial/geometry/ray_casting.html).
- [Open3D — Distance queries](https://www.open3d.org/docs/release/tutorial/geometry/distance_queries.html).
- [Open3D — Voxelization](https://www.open3d.org/docs/release/tutorial/geometry/voxelization.html).
- [Open3D — Octree](https://www.open3d.org/docs/release/tutorial/geometry/octree.html).


## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    A["10. Ray casting, consultas de distancia y representac…"]
    A --> S1["10.1. RaycastingScene y geometría de rayos"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#10-1-raycastingscene-y-geometria-de-rayos" "Ir a 10.1. RaycastingScene y geometría de…"
    A --> S2["10.2. Distancia, signed distance y puntos más cercanos"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#10-2-distancia-signed-distance-y-puntos-mas-cercanos" "Ir a 10.2. Distancia, signed distance y pu…"
    A --> S3["10.3. Profundidad sintética y validación geométrica"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#10-3-profundidad-sintetica-y-validacion-geometrica" "Ir a 10.3. Profundidad sintética y validac…"
    A --> S4["10.4. Voxel grids y octrees"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#10-4-voxel-grids-y-octrees" "Ir a 10.4. Voxel grids y octrees"
    A --> S5["10.5. Aplicaciones en percepción y simulación"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#10-5-aplicaciones-en-percepcion-y-simulacion" "Ir a 10.5. Aplicaciones en percepción y si…"
```


Una vez existe una malla o geometría implícita, pueden formularse consultas: ¿dónde intersecta un rayo?, ¿qué distancia hay a la superficie?, ¿un punto está dentro?, ¿cuál es el punto más cercano?

Estas operaciones convierten una reconstrucción en una estructura útil para percepción, simulación y validación.


<a id="10-1-raycastingscene-y-geometria-de-rayos"></a>

## 10.1. RaycastingScene y geometría de rayos




Un rayo:


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.1. RaycastingScene y geometría de rayos"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

```math
\mathbf r(t)
=
\mathbf o+t\mathbf d,
\qquad t\ge0.
```

Ray casting busca la primera intersección con una superficie.

Aplicaciones:

- generar depth sintético;
- simular visibilidad;
- seleccionar geometría;
- medir distancias a lo largo de un sensor ideal.

Open3D `t.geometry.RaycastingScene` trabaja con geometría tensor y puede responder muchas consultas en lote.


### 📝 Mini resumen

- Un rayo: Ray casting busca la primera intersección con una superficie.

### ➡️ Siguiente lectura recomendada

Continúa con [10.2. Distancia, signed distance y puntos más cercanos](#10-2-distancia-signed-distance-y-puntos-mas-cercanos).

<a id="10-2-distancia-signed-distance-y-puntos-mas-cercanos"></a>

## 10.2. Distancia, signed distance y puntos más cercanos

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.2. Distancia, signed distance y puntos más cercanos"]
    A --> I1["10.2.1. Closest point"]
    A --> I2["10.2.2. Signed distance"]
    A --> I3["10.2.3. Occupancy"]
```


### 10.2.1. Closest point

Para query \(\mathbf x\):

```math
\mathbf y^*
=
\arg\min_{\mathbf y\in\mathcal S}
\|\mathbf x-\mathbf y\|.
```

Puede utilizarse para:

- medir error de reconstrucción;
- aproximar colisión;
- proyectar muestras sobre superficie.

### 10.2.2. Signed distance

Si la malla es cerrada y orientada, el signo permite distinguir interior/exterior. En una malla abierta o inconsistente el signo puede carecer de significado estable.

### 10.2.3. Occupancy

Una consulta binaria interior/exterior simplifica ciertos problemas, pero pierde distancia.


### 📝 Mini resumen

- Para query \(\mathbf x\): Puede utilizarse para: Si la malla es cerrada y orientada, el signo permite distinguir interior/exterior.

### ➡️ Siguiente lectura recomendada

Continúa con [10.3. Profundidad sintética y validación geométrica](#10-3-profundidad-sintetica-y-validacion-geometrica).

<a id="10-3-profundidad-sintetica-y-validacion-geometrica"></a>

## 10.3. Profundidad sintética y validación geométrica

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.3. Profundidad sintética y validación geométrica"]
    A --> I1["Implementación práctica prevista — ray casting y dept…"]
```


Dado un modelo 3D y una cámara virtual, el ray casting puede generar una imagen de profundidad ground truth. Esto es extremadamente útil para:

- validar `depth → point cloud`;
- comparar un sensor simulado;
- medir error de pose mediante rendering;
- crear datasets sintéticos.

La cámara virtual debe utilizar los mismos intrínsecos y convención de ejes que la pipeline.

### Implementación práctica prevista — ray casting y depth sintético

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. cargar una malla conocida en RaycastingScene
2. generar rayos correspondientes a una cámara pinhole
3. producir una imagen de profundidad sintética
4. reconstruirla de nuevo como point cloud y comparar con la superficie original
5. consultar distancia y punto más cercano para una rejilla de posiciones de prueba

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/19_raycasting_distancias/`

**Recursos visuales que deberá generar:**

- depth sintético
- nube reconstruida
- mapa de distancia a malla
- visualización de rayos seleccionados

**Criterios de validación:**

- la profundidad de primitivas simples se comprobará analíticamente
- el error de round-trip mesh→depth→cloud se reportará

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Dado un modelo 3D y una cámara virtual, el ray casting puede generar una imagen de profundidad ground truth.

### ➡️ Siguiente lectura recomendada

Continúa con [10.4. Voxel grids y octrees](#10-4-voxel-grids-y-octrees).

<a id="10-4-voxel-grids-y-octrees"></a>

## 10.4. Voxel grids y octrees

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.4. Voxel grids y octrees"]
    A --> I1["10.4.1. Ocupación discreta"]
    A --> I2["10.4.2. Octree multiresolución"]
    A --> I3["10.4.3. Cuantización"]
```


### 10.4.1. Ocupación discreta

Un voxel grid puede construirse desde point cloud o mesh. El tamaño de voxel define la resolución espacial.

### 10.4.2. Octree multiresolución

Un octree permite explorar distintas profundidades. Regiones vacías no necesitan subdividirse igual que regiones ocupadas.

### 10.4.3. Cuantización

La discretización introduce un error de posición del orden del voxel. Reducirlo aumenta coste. Para planificación o colisión debe elegirse una resolución coherente con tamaño del robot y margen de seguridad, aunque la planificación propiamente dicha se trate en Robótica.


### 📝 Mini resumen

- Un voxel grid puede construirse desde point cloud o mesh.

### ➡️ Siguiente lectura recomendada

Continúa con [10.5. Aplicaciones en percepción y simulación](#10-5-aplicaciones-en-percepcion-y-simulacion).

<a id="10-5-aplicaciones-en-percepcion-y-simulacion"></a>

## 10.5. Aplicaciones en percepción y simulación




Estas consultas permiten construir pruebas de consistencia:


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["10.5. Aplicaciones en percepción y simulación"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

- verificar si un punto estimado cae cerca de una malla conocida;
- generar vistas sintéticas;
- comprobar oclusiones;
- evaluar reconstrucciones;
- transformar una geometría continua en una representación voxel.

No deben confundirse con motores físicos completos. Open3D aporta geometría y consultas; la dinámica y simulación completa pertenecen a herramientas como Gazebo.

---


### 📝 Mini resumen

- Estas consultas permiten construir pruebas de consistencia: No deben confundirse con motores físicos completos.


## 📝 Mini resumen del apartado 10

- **10.1. RaycastingScene y geometría de rayos**
- **10.2. Distancia, signed distance y puntos más cercanos**
- **10.3. Profundidad sintética y validación geométrica**
- **10.4. Voxel grids y octrees**
- **10.5. Aplicaciones en percepción y simulación**

<a id="11-pipelines-de-percepcion-3d-para-robotica"></a>

# 11. Pipelines de percepción 3D para robótica

## 📚 Bibliografía y enlaces de interés
- [Open3D reconstruction system](https://www.open3d.org/docs/release/tutorial/reconstruction_system/index.html).
- [TUM RGB-D Dataset](https://cvg.cit.tum.de/data/datasets/rgbd-dataset).
- [KITTI](https://www.cvlibs.net/datasets/kitti/).
- [OpenCV — reconstrucción y profundidad](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-reconstruccion).
- [[SLAM]] — estimación de pose y mapas.


## 🧠 Mapa del apartado 11

```mermaid
flowchart LR
    A["11. Pipelines de percepción 3D para robótica"]
    A --> S1["11.1. Pipeline RGB-D"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#11-1-pipeline-rgb-d" "Ir a 11.1. Pipeline RGB-D"
    A --> S2["11.2. Pipeline LiDAR"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#11-2-pipeline-lidar" "Ir a 11.2. Pipeline LiDAR"
    A --> S3["11.3. Ejemplo con Gazebo y transporte ROS 2"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#11-3-ejemplo-con-gazebo-y-transporte-ros-2" "Ir a 11.3. Ejemplo con Gazebo y transporte…"
    A --> S4["11.4. Datasets, métricas y reproducibilidad"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#11-4-datasets-metricas-y-reproducibilidad" "Ir a 11.4. Datasets, métricas y reproducib…"
    A --> S5["11.5. Conexión con OpenCV, SLAM y ORB-SLAM3"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#11-5-conexion-con-opencv-slam-y-orb-slam3" "Ir a 11.5. Conexión con OpenCV, SLAM y ORB…"
```


Hasta aquí se han estudiado operaciones por separado. En un sistema real, el reto es mantener coherencia de unidades, frames, timestamps y parámetros durante toda la cadena.


<a id="11-1-pipeline-rgb-d"></a>

## 11.1. Pipeline RGB-D

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["11.1. Pipeline RGB-D"]
    A --> I1["11.1.1. Dos resoluciones"]
    A --> I2["11.1.2. Diagnóstico"]
    A --> I3["Implementación práctica prevista — pipeline RGB-D end…"]
```


Una cadena didáctica completa:

```text
RGB + depth
→ timestamps
→ intrínsecos y depth_scale
→ máscara válida
→ nube local
→ crop/rango
→ voxel
→ normales
→ estimación de pose / registro
→ pose graph
→ poses optimizadas
→ reintegración TSDF
→ malla
→ evaluación
```

### 11.1.1. Dos resoluciones

Es habitual utilizar:

- nube reducida para registro;
- datos originales para integración final.

Así se separan coste de estimación y calidad del mapa.

### 11.1.2. Diagnóstico

Cada etapa debe poder exportar:

- parámetros;
- conteos;
- transformaciones;
- métricas;
- visualización.

### Implementación práctica prevista — pipeline RGB-D end-to-end

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. procesar una secuencia corta con intrínsecos y poses de referencia
2. construir nubes locales y una versión voxelizada para registro
3. estimar restricciones pairwise y pose graph
4. reintegrar las imágenes con poses optimizadas en TSDF
5. extraer la malla y generar un informe de métricas por etapa

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/20_pipeline_rgbd/`

**Recursos visuales que deberá generar:**

- secuencia de nubes locales
- pose graph
- mapa antes/después de optimización
- malla final
- informe reproducible

**Vídeo previsto:**

Vídeo en tres paneles: frame RGB-D, nube local y mapa global en crecimiento.

**Criterios de validación:**

- cada transformación guardada deberá indicar origen/destino
- la reconstrucción final se comparará con ground truth o consistencia interna

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- Una cadena didáctica completa: Es habitual utilizar: Así se separan coste de estimación y calidad del mapa.

### ➡️ Siguiente lectura recomendada

Continúa con [11.2. Pipeline LiDAR](#11-2-pipeline-lidar).

<a id="11-2-pipeline-lidar"></a>

## 11.2. Pipeline LiDAR

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["11.2. Pipeline LiDAR"]
    A --> I1["11.2.1. Scan-to-scan"]
    A --> I2["11.2.2. Scan-to-map"]
    A --> I3["11.2.3. SLAM LiDAR"]
```


Una cadena LiDAR puede ser:

```text
scan
→ validar timestamps/rings
→ crop rango y FOV
→ compensar movimiento si existe información
→ voxel
→ normales/features
→ registro scan-to-scan o scan-to-map
→ pose graph
→ mapa
```

La densidad anisotrópica y el motion distortion cambian la elección de parámetros respecto a RGB-D.

### 11.2.1. Scan-to-scan

Registra cada scan contra el anterior. Es sencillo pero acumula drift.

### 11.2.2. Scan-to-map

Registra contra una representación local del mapa y puede usar más geometría, pero exige mantener esa representación de forma eficiente.

### 11.2.3. SLAM LiDAR

La implementación completa de un SLAM LiDAR está fuera del alcance de Open3D; aquí la librería se usa para estudiar los bloques geométricos.


### 📝 Mini resumen

- Una cadena LiDAR puede ser: La densidad anisotrópica y el motion distortion cambian la elección de parámetros respecto a RGB-D.

### ➡️ Siguiente lectura recomendada

Continúa con [11.3. Ejemplo con Gazebo y transporte ROS 2](#11-3-ejemplo-con-gazebo-y-transporte-ros-2).

<a id="11-3-ejemplo-con-gazebo-y-transporte-ros-2"></a>

## 11.3. Ejemplo con Gazebo y transporte ROS 2

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["11.3. Ejemplo con Gazebo y transporte ROS 2"]
    A --> I1["Implementación práctica prevista — pipeline robótica…"]
```


La segunda pasada incluirá un ejemplo de mundo Gazebo con:

- RGB-D o depth;
- LiDAR;
- geometría ground truth.

ROS 2 podrá transportar mensajes, pero no se explicarán publishers, subscribers, QoS ni launch files. El apartado comenzará con una interfaz que entrega:

```text
timestamp
frame_id
sensor model
depth / point cloud
pose ground truth (solo evaluación)
```

La explicación se centrará en percepción.

### Implementación práctica prevista — pipeline robótica reproducible en Gazebo

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. recorrer una trayectoria fija por un mundo con geometría conocida
2. capturar una secuencia RGB-D y/o LiDAR
3. construir un mapa mediante registro/pose graph sin utilizar ground truth como estimación
4. usar ground truth solo para evaluar la trayectoria y el mapa
5. comparar el resultado ideal con un caso con ruido, pérdida de frames o error de extrínseca

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/21_gazebo_pipeline/`

**Recursos visuales que deberá generar:**

- mundo y trayectoria
- mapa 3D
- error de pose
- error de superficie
- comparación ideal/degradada

**Vídeo previsto:**

Recorrido de Gazebo sincronizado con mapa Open3D y curva de error.

**Criterios de validación:**

- separar claramente datos utilizados por el algoritmo de ground truth
- guardar configuración completa del sensor simulado

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- La segunda pasada incluirá un ejemplo de mundo Gazebo con: ROS 2 podrá transportar mensajes, pero no se explicarán publishers, subscribers, QoS ni launch files.

### ➡️ Siguiente lectura recomendada

Continúa con [11.4. Datasets, métricas y reproducibilidad](#11-4-datasets-metricas-y-reproducibilidad).

<a id="11-4-datasets-metricas-y-reproducibilidad"></a>

## 11.4. Datasets, métricas y reproducibilidad

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["11.4. Datasets, métricas y reproducibilidad"]
    A --> I1["11.4.1. Datos recomendados"]
    A --> I2["11.4.2. Métricas"]
```


Los datasets grandes no se subirán al repositorio. Se utilizarán scripts de descarga y una estructura local ignorada por Git.

Cada experimento deberá identificar:

```text
dataset
secuencia
versión
unidad
frames utilizados
preprocesado
semilla
parámetros
hardware
tiempo
commit del código
```

### 11.4.1. Datos recomendados

- Stanford Bunny: registro y reconstrucción geométrica;
- TUM RGB-D: RGB-D y trayectoria;
- Redwood/Open3D demos: registro y reconstrucción;
- KITTI u otros: LiDAR y secuencias de mayor escala;
- escenas sintéticas propias: ground truth exacto.

### 11.4.2. Métricas

Según tarea:

- distancia point-to-surface;
- Chamfer aproximada;
- error de pose;
- fitness/RMSE;
- completitud;
- número de triángulos;
- tiempo;
- memoria.

No se mezclará una métrica de registro con una de reconstrucción sin explicar qué mide.


### 📝 Mini resumen

- Los datasets grandes no se subirán al repositorio.

### ➡️ Siguiente lectura recomendada

Continúa con [11.5. Conexión con OpenCV, SLAM y ORB-SLAM3](#11-5-conexion-con-opencv-slam-y-orb-slam3).

<a id="11-5-conexion-con-opencv-slam-y-orb-slam3"></a>

## 11.5. Conexión con OpenCV, SLAM y ORB-SLAM3

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["11.5. Conexión con OpenCV, SLAM y ORB-SLAM3"]
    A --> I1["OpenCV"]
    A --> I2["SLAM"]
    A --> I3["ORB-SLAM3"]
```


### OpenCV

Proporciona:

- calibración;
- depth estéreo;
- geometría multivista;
- features 2D.

Open3D toma el relevo cuando la representación principal ya es 3D.

### SLAM

SLAM estima trayectoria y mapa online. Open3D puede:

- visualizar el mapa;
- registrar scans;
- optimizar pose graphs simples;
- reconstruir densamente después.

La teoría general está en [[SLAM]].

### ORB-SLAM3

ORB-SLAM3 produce poses y mapa sparse de MapPoints. Open3D puede utilizar trayectorias y datos RGB-D para generar una reconstrucción densa externa, pero **no forma parte del núcleo de ORB-SLAM3**.

---


### 📝 Mini resumen

- Proporciona: Open3D toma el relevo cuando la representación principal ya es 3D.


## 📝 Mini resumen del apartado 11

- **11.1. Pipeline RGB-D**
- **11.2. Pipeline LiDAR**
- **11.3. Ejemplo con Gazebo y transporte ROS 2**
- **11.4. Datasets, métricas y reproducibilidad**
- **11.5. Conexión con OpenCV, SLAM y ORB-SLAM3**

<a id="12-rendimiento-tensor-api-y-diseno-de-software-3d"></a>

# 12. Rendimiento, Tensor API y diseño de software 3D

## 📚 Bibliografía y enlaces de interés
- [Open3D — Tensor](https://www.open3d.org/docs/release/tutorial/core/tensor.html).
- [Open3D — Tensor geometry](https://www.open3d.org/docs/release/tutorial/t_geometry/index.html).
- [Open3D — Tensor pipelines](https://www.open3d.org/docs/release/tutorial/t_pipelines/index.html).
- [Open3D — C++ project integration](https://www.open3d.org/docs/release/cpp_project.html).


## 🧠 Mapa del apartado 12

```mermaid
flowchart LR
    A["12. Rendimiento, Tensor API y diseño de software 3D"]
    A --> S1["12.1. Legacy Geometry frente a Tensor Geometry"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#12-1-legacy-geometry-frente-a-tensor-geometry" "Ir a 12.1. Legacy Geometry frente a Tensor…"
    A --> S2["12.2. Device, dtype, CPU y aceleración"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#12-2-device-dtype-cpu-y-aceleracion" "Ir a 12.2. Device, dtype, CPU y aceleración"
    A --> S3["12.3. Atributos personalizados y conversiones"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#12-3-atributos-personalizados-y-conversiones" "Ir a 12.3. Atributos personalizados y conv…"
    A --> S4["12.4. Medición de rendimiento y uso de memoria"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#12-4-medicion-de-rendimiento-y-uso-de-memoria" "Ir a 12.4. Medición de rendimiento y uso d…"
    A --> S5["12.5. Criterios para una implementación mantenible"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#12-5-criterios-para-una-implementacion-mantenible" "Ir a 12.5. Criterios para una implementaci…"
```


Una pipeline puede ser geométricamente correcta y aun así ser inutilizable por memoria, latencia o transferencias CPU/GPU. La última parte de la hoja introduce criterios para que los futuros ejemplos Python/C++ sean comparables y mantenibles.


<a id="12-1-legacy-geometry-frente-a-tensor-geometry"></a>

## 12.1. Legacy Geometry frente a Tensor Geometry




La wiki no presentará una API como “la buena” y otra como “la mala”.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["12.1. Legacy Geometry frente a Tensor Geometry"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

**Legacy Geometry** es muy adecuada para:

- claridad;
- algoritmos clásicos;
- ejemplos pequeños/medios;
- aprendizaje.

**Tensor Geometry** es interesante para:

- control de dispositivo;
- datos con atributos;
- pipelines modernas;
- operaciones aceleradas disponibles.

Cada futuro ejemplo indicará cuál usa y por qué.


### 📝 Mini resumen

- La wiki no presentará una API como “la buena” y otra como “la mala”.

### ➡️ Siguiente lectura recomendada

Continúa con [12.2. Device, dtype, CPU y aceleración](#12-2-device-dtype-cpu-y-aceleracion).

<a id="12-2-device-dtype-cpu-y-aceleracion"></a>

## 12.2. Device, dtype, CPU y aceleración

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["12.2. Device, dtype, CPU y aceleración"]
    A --> I1["12.2.1. dtype"]
    A --> I2["12.2.2. Device"]
    A --> I3["12.2.3. Benchmark correcto"]
```


### 12.2.1. dtype

Un tensor puede usar float32 o float64. Cambiar dtype afecta:

- memoria;
- throughput;
- precisión numérica;
- compatibilidad con determinadas operaciones.

### 12.2.2. Device

Mover datos CPU↔GPU tiene coste. Acelerar una sola operación y copiar millones de puntos en cada iteración puede ser peor que mantener todo en CPU.

### 12.2.3. Benchmark correcto

El timing debe especificar si incluye:

- carga de disco;
- conversión;
- transferencia de dispositivo;
- construcción de índices;
- primera ejecución/warm-up;
- visualización.


### 📝 Mini resumen

- Un tensor puede usar float32 o float64.

### ➡️ Siguiente lectura recomendada

Continúa con [12.3. Atributos personalizados y conversiones](#12-3-atributos-personalizados-y-conversiones).

<a id="12-3-atributos-personalizados-y-conversiones"></a>

## 12.3. Atributos personalizados y conversiones




La Tensor API permite asociar atributos a puntos. Esto facilita conservar:


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["12.3. Atributos personalizados y conversiones"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

- intensidad;
- label;
- timestamp;
- confidence.

Pero toda operación que submuestrea o selecciona puntos debe propagar atributos coherentemente.

Una conversión legacy↔tensor puede perder atributos que no tengan correspondencia. Los ejemplos comprobarán explícitamente esa pérdida.


### 📝 Mini resumen

- La Tensor API permite asociar atributos a puntos.

### ➡️ Siguiente lectura recomendada

Continúa con [12.4. Medición de rendimiento y uso de memoria](#12-4-medicion-de-rendimiento-y-uso-de-memoria).

<a id="12-4-medicion-de-rendimiento-y-uso-de-memoria"></a>

## 12.4. Medición de rendimiento y uso de memoria

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["12.4. Medición de rendimiento y uso de memoria"]
    A --> I1["12.4.1. Medir por escala de problema"]
    A --> I2["12.4.2. Separar etapas"]
    A --> I3["12.4.3. Python frente a C++"]
    A --> I4["Implementación práctica prevista — benchmark Python/C…"]
```


### 12.4.1. Medir por escala de problema

No basta con “tardó 20 ms”. Debe indicarse:

- número de puntos;
- número de correspondencias;
- voxel;
- iteraciones;
- hardware;
- threads;
- device.

### 12.4.2. Separar etapas

Un profiler lógico separará:

```text
load
preprocess
features
global registration
ICP
optimization
integration
visualization
```

Así se detecta el verdadero cuello de botella.

### 12.4.3. Python frente a C++

El objetivo de tener ambos lenguajes no será demostrar que uno “siempre es más rápido”. Muchas operaciones pesadas ejecutan código C++ interno también desde Python. La comparación debe distinguir overhead de binding y trabajo nativo.

### Implementación práctica prevista — benchmark Python/C++ y legacy/tensor

> Esta implementación se realizará en la **segunda pasada**. En esta fase se fija la finalidad didáctica, los datos de entrada, los resultados esperados y los criterios de validación; todavía no se desarrolla el programa definitivo.

El ejemplo deberá:
1. definir varios tamaños de nube y una pipeline idéntica de voxel, normales y registro
2. implementar el experimento en Python y C++ usando parámetros idénticos
3. comparar legacy y tensor donde exista equivalencia funcional
4. medir por separado I/O, preprocesado, cálculo y transferencias de dispositivo
5. registrar hardware, versión de Open3D, número de puntos y memoria

**Implementaciones previstas:**

- Python 3 + Open3D.
- C++17 + Open3D, con CMake.

**Ruta propuesta para la segunda pasada:**

- `Open3D/22_benchmark/`

**Recursos visuales que deberá generar:**

- tabla de tiempos
- gráfica escala del problema vs tiempo
- memoria aproximada
- comparación de resultados geométricos

**Criterios de validación:**

- los resultados geométricos deberán ser equivalentes antes de comparar rendimiento
- no incluir visualización en el tiempo de algoritmo

El ejemplo deberá guardar los parámetros utilizados junto a los resultados. La sintaxis propia de Python o C++ se explicará solo cuando sea imprescindible y se enlazará a la wiki de Programación para los detalles del lenguaje.


### 📝 Mini resumen

- No basta con “tardó 20 ms”.

### ➡️ Siguiente lectura recomendada

Continúa con [12.5. Criterios para una implementación mantenible](#12-5-criterios-para-una-implementacion-mantenible).

<a id="12-5-criterios-para-una-implementacion-mantenible"></a>

## 12.5. Criterios para una implementación mantenible

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["12.5. Criterios para una implementación mantenible"]
    A --> I1["12.5.1. Configuración externa"]
    A --> I2["12.5.2. Determinismo"]
    A --> I3["12.5.3. Validación antes de visualización"]
    A --> I4["12.5.4. Material legacy"]
```


Los programas de la segunda fase seguirán una estructura común:

```text
apartado/
├── python/
├── cpp/
├── config/
└── README.md

Open3D/assets/
└── apartado/

Open3D/utils/
```

Los ejemplos grandes podrán dividirse cuando sea más didáctico. La prioridad será que cada programa responda a una pregunta concreta.

### 12.5.1. Configuración externa

Parámetros geométricos importantes —voxel, radios, thresholds— no deberían quedar escondidos en decenas de literales. Los ejemplos grandes utilizarán configuración o argumentos.

### 12.5.2. Determinismo

Cuando haya aleatoriedad:

- se fijará semilla;
- se registrará;
- se repetirá varias veces si la métrica lo requiere.

### 12.5.3. Validación antes de visualización

Cada programa tendrá al menos una comprobación numérica. La imagen o vídeo explicará el resultado, pero no será la única evidencia de corrección.

### 12.5.4. Material legacy

Los scripts antiguos conservados en `legacy/` no se utilizarán como implementación oficial. Pueden servir para comparar ideas históricas, pero la segunda fase generará programas nuevos y coherentes con este temario.

---

## 🧾 Resumen de la hoja

Open3D permite estudiar una cadena completa de percepción 3D:

```text
medida 3D
→ representación y escala
→ vecindarios
→ normales y features
→ limpieza / segmentación
→ registro global
→ ICP
→ pose graph
→ reconstrucción
→ TSDF
→ malla
→ consultas geométricas
```

La idea más importante no es una función concreta de la librería. Es mantener **coherencia geométrica** durante toda la pipeline: unidad, frame, timestamp, resolución, modelo de ruido y transformación deben estar documentados.

> **Siguiente lectura recomendada:** para entender cómo las poses que alimentan estas reconstrucciones pueden estimarse online y corregirse globalmente, continúa con [[SLAM]]. Para estudiar una implementación concreta de visual/visual-inertial SLAM, consulta [[ORB-SLAM3]].

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)

### 📝 Mini resumen

- Los programas de la segunda fase seguirán una estructura común: Los ejemplos grandes podrán dividirse cuando sea más didáctico.


## 📝 Mini resumen del apartado 12

- **12.1. Legacy Geometry frente a Tensor Geometry**
- **12.2. Device, dtype, CPU y aceleración**
- **12.3. Atributos personalizados y conversiones**
- **12.4. Medición de rendimiento y uso de memoria**
- **12.5. Criterios para una implementación mantenible**

---

## 🔗 Conexiones de la hoja

| Destino | Relación |
|---|---|
| [Reconstrucción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-reconstruccion) | Continuación o concepto directamente relacionado con esta hoja. |
| [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM) | Continuación o concepto directamente relacionado con esta hoja. |
| [Proyecto Final](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final) | Continuación o concepto directamente relacionado con esta hoja. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Fuente canónica para álgebra, transformaciones y herramientas matemáticas generales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fuente canónica para detalles generales de Python, C++ y organización de código. |

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)  
[🌐 Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
