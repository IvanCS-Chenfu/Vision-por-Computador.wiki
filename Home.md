# 📷 Visión por Computador

> Wiki de percepción para robótica que recorre la visión 2D, la geometría de cámara, la percepción 3D y SLAM, conectando teoría, implementación y evaluación reproducible.

La documentación activa se concentra deliberadamente en unas pocas **hojas lógicas**. El material histórico que ya no debe aparecer como página independiente se conserva en `legacy`, fuera de la navegación principal.

> **TODO:** añadir aquí una imagen, GIF o miniatura real del Proyecto Final cuando exista una ejecución estable.

---

## 🧭 Áreas principales

### 📷 OpenCV

Desde la adquisición y formación de imagen hasta calibración, procesamiento, features, geometría epipolar, estéreo y reconstrucción multivista.

[Explorar OpenCV →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)

### ☁️ Open3D

Nubes de puntos, RGB-D, geometría local, registro, pose graphs, superficies, TSDF y pipelines 3D.

[Explorar Open3D →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)

### 🗺️ SLAM

Teoría general de localización y mapeado, frontend/backend, cierres de bucle, observabilidad y evaluación. Se mantiene genérica para facilitar su futura migración a Robótica.

[Explorar SLAM →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)

### 🛰️ ORB-SLAM3

Arquitectura interna e implementación de ORB-SLAM3, utilizando la hoja de SLAM como fuente para la teoría general.

[Explorar ORB-SLAM3 →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)

```mermaid
flowchart LR
    V["Visión por Computador"] --> CV["OpenCV"]
    V --> O3D["Open3D"]
    CV --> SL["SLAM"]
    O3D --> SL
    SL --> ORB["ORB-SLAM3"]
    CV --> PF["Proyecto Final"]
    O3D --> PF
    SL --> PF
    ORB --> PF
    click CV "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV" "Abrir OpenCV"
    click O3D "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D" "Abrir Open3D"
    click SL "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM" "Abrir SLAM"
    click ORB "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3" "Abrir ORB-SLAM3"
    click PF "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final" "Abrir Proyecto Final"
```

---

## 📚 Explorar la wiki

### 📷 Visión 2D y geometría multivista

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| OpenCV | Imagen, cámara, calibración, procesamiento, features, estéreo y reconstrucción | Básico → Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV) |

### 🌐 Percepción 3D

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Open3D | Nubes, registro, RGB-D, TSDF, superficies y pipelines 3D | Intermedio → Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D) |

### 🗺️ Localización y mapeado

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| SLAM | Teoría general de estimación, mapas, loops y evaluación | Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM) |
| ORB-SLAM3 | Arquitectura e implementación de un sistema visual / visual-inercial | Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3) |

### 🚀 Proyecto

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Proyecto Final | Integración reproducible de visión 2D, 3D y SLAM | Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final) |

---

## 🧠 Mapa de la wiki

```mermaid
flowchart LR
    A["OpenCV · imagen y geometría"] --> B["Open3D · percepción 3D"]
    A --> C["SLAM · estimación y mapa"]
    B --> C
    C --> D["ORB-SLAM3 · implementación"]
    A --> P["Proyecto Final"]
    B --> P
    C --> P
    D --> P
    click A "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV" "Abrir OpenCV"
    click B "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D" "Abrir Open3D"
    click C "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM" "Abrir SLAM"
    click D "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3" "Abrir ORB-SLAM3"
    click P "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final" "Abrir Proyecto Final"
```

---

## 🚀 Proyecto Final

### Pipeline de percepción visual y reconstrucción 3D reproducible

El proyecto integrador combina calibración, correspondencias, geometría multivista, reconstrucción 3D, registro y evaluación, dejando preparada una extensión hacia SLAM / ORB-SLAM3.

**Conceptos integrados:**

- modelo de cámara y calibración;
- features, matching y verificación geométrica;
- triangulación / profundidad;
- nubes de puntos y registro con Open3D;
- estimación de trayectoria y evaluación;
- integración progresiva con SLAM.

> **TODO:** completar implementación, imagen y vídeo durante la fase práctica del Proyecto Final.

[📘 Ver Proyecto Final →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final)

---

## 🛣️ Cómo recorrer esta wiki

### 📷 Ruta principal

```mermaid
flowchart LR
    CV["OpenCV"] --> O3D["Open3D"] --> SL["SLAM"] --> ORB["ORB-SLAM3"] --> PF["Proyecto Final"]
    CV --> SL
    click CV "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV" "Comenzar por OpenCV"
    click O3D "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D" "Continuar con Open3D"
    click SL "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM" "Estudiar SLAM"
    click ORB "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3" "Estudiar ORB-SLAM3"
    click PF "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final" "Abrir Proyecto Final"
```

Dentro de **OpenCV** la progresión interna ya recorre fundamentos → formación de imagen → calibración → procesamiento → segmentación → features → geometría multivista → reconstrucción, por lo que no es necesario mantener esas antiguas divisiones como páginas separadas.

---

## 🌐 Conexiones con otras wikis

```mermaid
flowchart LR
    CV["Visión por Computador"] --> MM["Métodos Matemáticos"]
    CV --> ROS2["ROS2"]
    CV --> GZ["Gazebo"]
    CV --> WP["Wiki Principal"]
    click MM "https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki" "Abrir Métodos Matemáticos"
    click ROS2 "https://github.com/IvanCS-Chenfu/ROS2/wiki" "Abrir ROS2"
    click GZ "https://github.com/IvanCS-Chenfu/Gazebo/wiki" "Abrir Gazebo"
    click WP "https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki" "Abrir Wiki Principal"
```

| Wiki | Relación |
|---|---|
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Transformaciones, álgebra, optimización y herramientas matemáticas transversales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Python, C++, CMake y conceptos de software que aquí solo se contextualizan. |
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2/wiki) | Transporte e integración de datos de percepción en sistemas robóticos. |
| [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) | Generación reproducible de imágenes, profundidad, LiDAR e IMU simulados. |

---

## 🔗 Accesos rápidos

- 📷 [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)
- ☁️ [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)
- 🗺️ [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)
- 🛰️ [ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)
- 🚀 [Proyecto Final](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final)
- 💻 [Repositorio de código](https://github.com/IvanCS-Chenfu/Vision-por-Computador)
- 🏠 [Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
