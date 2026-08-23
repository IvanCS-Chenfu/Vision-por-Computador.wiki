# 📷 Visión por Computador

> Base de conocimiento sobre formación de imágenes, procesamiento, geometría de cámara, reconstrucción 3D y SLAM, conectada con el código del repositorio y con el resto del ecosistema de robótica.

Esta portada conserva la organización temática de las hojas que ya existían y añade la navegación necesaria para recorrerlas de forma progresiva. Las explicaciones detalladas permanecen dentro de cada hoja.

> **TODO:** añadir aquí una imagen, GIF o miniatura real del Proyecto Final cuando exista una ejecución estable.

---

<a id="areas"></a>

## 🧭 Áreas principales

### 🧱 Fundamentos y formación de imagen

Desde la adquisición física hasta el modelo de cámara, la calibración y las herramientas matemáticas utilizadas directamente en visión.

### 🖼️ Procesamiento y características

Filtrado, segmentación, representación, descriptores y puntos de interés para convertir píxeles en información geométrica o semántica útil.

### 🌐 Geometría 3D

Reconstrucción desde varias vistas y tratamiento de nubes de puntos, RGB-D, registro y superficies con Open3D.

### 🗺️ SLAM

Localización y mapeado general, junto con el estudio de ORB-SLAM3 como implementación concreta.

```mermaid
flowchart LR
    V["Visión por Computador"] --> I["Imagen y cámara"]
    I --> P["Procesamiento y features"]
    P --> R["Reconstrucción 3D"]
    R --> O["Open3D"]
    R --> S["SLAM"]
    S --> ORB["ORB-SLAM3"]
    O --> PF["Proyecto Final"]
    ORB --> PF
    click I "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador" "Comenzar por la introducción"
    click P "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes" "Abrir Procesamiento de Imágenes"
    click R "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconstrucción-3D" "Abrir Reconstrucción 3D"
    click O "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D" "Abrir Open3D"
    click S "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM" "Abrir SLAM"
    click ORB "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3" "Abrir ORB-SLAM3"
    click PF "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final" "Abrir Proyecto Final"
```

---

<a id="explorar"></a>

## 📚 Explorar la wiki

### 🧱 Fundamentos y formación de imagen

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Introducción a la Visión por Computador | Base de la disciplina y etapas de un sistema de visión | Básico | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador) |
| Adquisición de Imágenes | Iluminación, color, sensores, cámaras y digitalización | Básico | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Adquisición-de-Imágenes) |
| Formación de Imágenes | Modelo geométrico completo de la cámara | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes) |
| Geometría para la Formación de Imágenes | Lentes, transformaciones y puente histórico hacia calibración | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Geometría-para-la-Formación-de-Imágenes) |
| Calibración de la Cámara | Intrínsecos, extrínsecos, distorsión, DLT y Zhang | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara) |
| Herramientas Matemáticas | Convolución, correlación, histogramas y Fourier aplicados | Básico | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas) |

### 🖼️ Procesamiento, segmentación y características

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Procesamiento de Imágenes | Ruido, filtrado, realce, gradientes y Canny | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes) |
| Segmentación de Imágenes | Fronteras, umbralización, regiones y Hough | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Segmentación-de-Imágenes) |
| Representación y Descripción | Descriptores, morfología, textura y representación de regiones | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Representación-y-Descripción) |
| Detección de Keypoints | Harris, KLT, SIFT, SURF, FAST, BRIEF, ORB y matching | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Detección-de-Keypoints) |
| Comandos y referencia rápida | Consulta rápida de API y ejemplos históricos | Básico | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos) |

### 🌐 Geometría 3D y reconstrucción

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Reconstrucción 3D | Triangulación, estéreo, epipolaridad y correspondencias | Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconstrucción-3D) |
| Open3D | Nubes, RGB-D, registro, pose graphs, TSDF y superficies | Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D) |

### 🗺️ Localización y mapeado

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| SLAM | Teoría general de frontend, backend, loops, mapas y evaluación | Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM) |
| ORB-SLAM3 | Arquitectura e implementación del sistema ORB-SLAM3 | Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3) |

### 🛠️ Entorno, proyecto y material en migración

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Instalación | Entorno reproducible para Python, C++, OpenCV y Open3D | Básico | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación) |
| Proyecto Final | Pipeline integrador de percepción y reconstrucción 3D | Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final) |
| Reconocimiento de Patrones | Material histórico preservado para futura migración a IA | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones) |

---

<a id="mapa"></a>

## 🧠 Mapa de la wiki

```mermaid
flowchart LR
    A["Adquisición"] --> F["Formación de Imágenes"]
    F --> C["Calibración"]
    H["Herramientas Matemáticas"] --> P["Procesamiento"]
    P --> S["Segmentación"]
    S --> D["Representación y Descripción"]
    P --> K["Keypoints"]
    F --> K
    C --> R["Reconstrucción 3D"]
    K --> R
    R --> O3D["Open3D"]
    R --> SL["SLAM"]
    K --> SL
    SL --> ORB["ORB-SLAM3"]
    O3D --> PF["Proyecto Final"]
    ORB --> PF
    click A "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Adquisición-de-Imágenes" "Abrir Adquisición"
    click F "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes" "Abrir Formación"
    click C "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara" "Abrir Calibración"
    click H "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas" "Abrir Herramientas Matemáticas"
    click P "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes" "Abrir Procesamiento"
    click S "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Segmentación-de-Imágenes" "Abrir Segmentación"
    click D "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Representación-y-Descripción" "Abrir Representación"
    click K "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Detección-de-Keypoints" "Abrir Keypoints"
    click R "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconstrucción-3D" "Abrir Reconstrucción 3D"
    click O3D "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D" "Abrir Open3D"
    click SL "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM" "Abrir SLAM"
    click ORB "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3" "Abrir ORB-SLAM3"
    click PF "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final" "Abrir Proyecto Final"
```

---

<a id="proyecto-final"></a>

## 🚀 Proyecto Final

### Percepción visual y reconstrucción 3D reproducible

El Proyecto Final está diseñado como culminación de la wiki: adquisición y calibración, frontend visual, geometría multivista, representación 3D con Open3D y extensión a SLAM.

**Conceptos integrados:** formación de imágenes, calibración, keypoints y matching, triangulación/estéreo, nubes de puntos, registro y SLAM.

**Otras disciplinas relacionadas:** [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki), [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) y [ROS2](https://github.com/IvanCS-Chenfu/ROS2/wiki) cuando aporten datos, simulación o integración robótica.

> **TODO:** completar implementación, imagen y vídeo durante la fase práctica del Proyecto Final.

[📘 Ver explicación completa →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final)

---

<a id="rutas"></a>

## 🛣️ Cómo recorrer esta wiki

### 📷 Ruta de visión clásica

```mermaid
flowchart LR
    I["Introducción"] --> A["Adquisición"] --> F["Formación"] --> C["Calibración"] --> P["Procesamiento"] --> S["Segmentación"] --> K["Keypoints"] --> R["Reconstrucción 3D"]
    click I "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador" "Abrir Introducción"
    click A "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Adquisición-de-Imágenes" "Abrir Adquisición"
    click F "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes" "Abrir Formación"
    click C "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara" "Abrir Calibración"
    click P "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes" "Abrir Procesamiento"
    click S "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Segmentación-de-Imágenes" "Abrir Segmentación"
    click K "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Detección-de-Keypoints" "Abrir Keypoints"
    click R "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconstrucción-3D" "Abrir Reconstrucción 3D"
```

### 🌐 Ruta 3D y robótica

```mermaid
flowchart LR
    F["Formación"] --> C["Calibración"] --> R["Reconstrucción 3D"] --> O["Open3D"] --> PF["Proyecto Final"]
    R --> S["SLAM"] --> ORB["ORB-SLAM3"] --> PF
    click F "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes" "Abrir Formación"
    click C "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara" "Abrir Calibración"
    click R "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconstrucción-3D" "Abrir Reconstrucción 3D"
    click O "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D" "Abrir Open3D"
    click S "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM" "Abrir SLAM"
    click ORB "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3" "Abrir ORB-SLAM3"
    click PF "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final" "Abrir Proyecto Final"
```

---

<a id="conexiones"></a>

## 🌐 Conexiones con otras wikis

```mermaid
flowchart LR
    CV["Visión por Computador"] --> MM["Métodos Matemáticos"]
    CV --> ROS2["ROS2"]
    CV --> GZ["Gazebo"]
    CV --> TFG["TFG / proyectos robóticos"]
    click MM "https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki" "Abrir Métodos Matemáticos"
    click ROS2 "https://github.com/IvanCS-Chenfu/ROS2/wiki" "Abrir ROS2"
    click GZ "https://github.com/IvanCS-Chenfu/Gazebo/wiki" "Abrir Gazebo"
```

| Wiki | Relación |
|---|---|
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Transformaciones, álgebra y formulaciones matemáticas reutilizadas por cámaras, geometría y SLAM. |
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2/wiki) | Transporte e integración de imágenes, sensores y resultados de percepción en sistemas robóticos. |
| [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) | Generación reproducible de datos de cámara, profundidad, LiDAR e IMU para pruebas. |
| [Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki) | Mapa global de disciplinas y proyectos del ecosistema. |

---

<a id="accesos"></a>

## 🔗 Accesos rápidos

- 📚 [Explorar las hojas](#explorar)
- 🛣️ [Rutas de aprendizaje](#rutas)
- 🚀 [Proyecto Final](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final)
- 🛠️ [Repositorio de código](https://github.com/IvanCS-Chenfu/Vision-por-Computador)
- 🏠 [Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
