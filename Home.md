# 🌍 Visión por Computador

> Aprende a adquirir y analizar imágenes, recuperar geometría 3D, detectar objetos y combinar percepción espacial.

Esta wiki conecta cinco temas de visión clásica, percepción 3D, detección aprendida y SLAM visual. Está dirigida a personas con programación básica en Python/C++ y fundamentos de vectores, matrices y geometría. Visión 2D y Nubes de puntos con Open3D ya tienen su primera versión aceptada y están en fase de recursos prácticos; YOLO, SLAM visual y Scene understanding siguen en revisión de su primera versión teórica.

## 🎯 Qué encontrarás

- **Visión 2D y reconstrucción geométrica:** adquisición, procesamiento clásico, segmentación, características, movimiento, calibración y estéreo.
- **Nubes de puntos con Open3D:** representación, filtros, voxelización, normales, RANSAC, registro e integración.
- **Detección visual con YOLO:** tarea, funcionamiento, inferencia Python/C++ y evaluación de modelos existentes.
- **SLAM visual con ORB-SLAM3:** fundamentos, arquitectura, integración con ROS 2 y Gazebo Harmonic, modalidades de sensor y evaluación.
- **Scene understanding:** imagen aislada, cámara fija con cambios, cámara móvil estática y cámara móvil dinámica.

> [!IMPORTANT]
> Los recursos se incorporan subapartado a subapartado después de aceptar el texto. Cada tema indica qué recursos están disponibles y cuáles siguen pendientes; los vídeos se preparan solo si aportan valor y el usuario realiza las grabaciones. Los protocolos de cámara y las funciones de OpenCV se contrastan con sus especificaciones y documentación correspondientes.

## 🧭 Explorar la wiki

### 📷 Visión 2D y geometría

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| Visión 2D y reconstrucción geométrica | Portal, prerrequisitos, mapa global e índice completo | Inicial → avanzado | [Abrir](Vision-2D-y-reconstruccion-geometrica) |
| Adquisición y fundamentos | Captura, representación digital, color, píxeles y operaciones básicas | Inicial | [Abrir](Vision-2D-adquisicion-y-fundamentos) |
| Procesamiento y segmentación | Filtros, realce, bordes, máscaras, morfología y descriptores | Inicial → intermedio | [Abrir](Vision-2D-procesamiento-y-segmentacion) |
| Geometría y características | Cámara, calibración, pose, puntos clave, matching y homografía | Intermedio | [Abrir](Vision-2D-geometria-y-caracteristicas) |
| Movimiento y estéreo | Flujo óptico, epipolar, disparidad y profundidad | Intermedio → avanzado | [Abrir](Vision-2D-movimiento-y-estereo) |
| Trabajo Final | Integración reproducible de captura, estéreo y evaluación | Avanzado | [Abrir](Vision-2D-trabajo-final) |

### ☁️ Percepción geométrica 3D

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| Nubes de puntos con Open3D | Limpiar, reducir, segmentar, registrar y evaluar nubes | Intermedio | [Abrir](Nubes-de-puntos-con-Open3D) |

### 🧠 Percepción semántica e integración

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| Detección visual con YOLO | Inferir y evaluar detecciones con modelos existentes | Intermedio | [Abrir](Deteccion-visual-con-YOLO) |
| Scene understanding | Describir imágenes y ampliar la representación a escenas temporales y móviles | Avanzado | [Abrir](Scene-understanding) |

### 🧭 Localización y mapeado

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| Fundamentos y arquitectura de ORB-SLAM3 | Pose, deriva, tracking, mapas, wrapper y visualización | Intermedio | [Abrir](SLAM-visual-con-ORB-SLAM3) |
| ROS 2, Gazebo Harmonic y pruebas por modalidad | Preparar el laboratorio y estudiar entradas monocular, estéreo, RGB-D y visual-inercial | Intermedio → avanzado | [Abrir](ORB-SLAM3-ROS2-Gazebo-Harmonic) |
| Diagnóstico, evaluación y Trabajo Final | Calibración, fallos, trayectorias, métricas y práctica integradora | Avanzado | [Abrir](ORB-SLAM3-evaluacion-y-trabajo-final) |

## 🧠 Mapa global de conocimiento

```mermaid
flowchart LR
    A["Visión 2D"] --> B["Nubes 3D · Open3D"]
    A --> C["Detección · YOLO"]
    A --> D["SLAM visual · ORB-SLAM3"]
    B --> E["Scene understanding"]
    C --> E
    D --> E
    click A "Vision-2D-y-reconstruccion-geometrica" "Visión 2D"
    click B "Nubes-de-puntos-con-Open3D" "Open3D"
    click C "Deteccion-visual-con-YOLO" "YOLO"
    click D "SLAM-visual-con-ORB-SLAM3" "ORB-SLAM3"
    click E "Scene-understanding" "Scene understanding"
```

## 📚 Ruta de lectura

1. [Visión 2D](Vision-2D-y-reconstruccion-geometrica) — adquiere bases de captura, procesamiento y geometría.
2. [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D) — continúa el tratamiento de la geometría 3D.
3. [Detección visual con YOLO](Deteccion-visual-con-YOLO) — añade detección de clases con modelos existentes.
4. [SLAM visual con ORB-SLAM3](SLAM-visual-con-ORB-SLAM3) — estudia movimiento, mapa y trayectoria.
5. [Scene understanding](Scene-understanding) — integra semántica, profundidad y relaciones espaciales.

## 🧪 Prácticas y Trabajos Finales

Cada tema termina con un Trabajo Final propio: reconstrucción estéreo, registro de capturas, evaluación/despliegue de detector, análisis de una secuencia SLAM y descripción de una escena. Las hojas explican esos trabajos; sus materiales prácticos se desarrollan dentro de la fase de recursos de cada tema.

## 🛠️ Recursos pendientes

| Tema | Estado de los recursos | Siguiente paso |
|---|---|---|
| [Visión 2D y reconstrucción geométrica](Vision-2D-y-reconstruccion-geometrica) | Los subapartados 1–8 tienen recursos publicados. | Revisar el cierre integrado del tema y desarrollar los recursos del Trabajo Final. |
| [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D) | Recursos publicados hasta el subapartado 5.2. | Desarrollar el Trabajo Final. |
| [Detección visual con YOLO](Deteccion-visual-con-YOLO) | La primera versión teórica está en revisión; aún no comienza la fase práctica. | Aceptar el texto antes de preparar recursos. |
| [SLAM visual con ORB-SLAM3](SLAM-visual-con-ORB-SLAM3) | La primera versión reestructurada está publicada para revisión; la fase práctica aún no comienza. | Revisar las tres hojas y acordar el inicio de recursos subapartado por subapartado. |
| [Scene understanding](Scene-understanding) | La primera versión teórica está en revisión; aún no comienza la fase práctica. | Aceptar el texto antes de preparar recursos. |

Los vídeos no se dan por pendientes en bloque: se incluyen cuando tienen un objetivo demostrativo concreto. El usuario realiza las grabaciones.

## 🔗 Conexiones con otras wikis

| Wiki | Relación |
|---|---|
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Python, C++, terminal y compilación. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Geometría, álgebra lineal y optimización. |
| [ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki) | Interfaces de mensajes e integración robótica. |

## 🌐 Accesos

- 💻 [Repositorio de código](https://github.com/IvanCS-Chenfu/Vision-por-Computador)
- 🌐 [Wiki principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
