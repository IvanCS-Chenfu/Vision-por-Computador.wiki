# 🌍 Visión por Computador

> Aprende a procesar imágenes, recuperar geometría 3D, detectar objetos y combinar percepción en escenas espaciales.

Esta wiki recorre cinco temas que conectan visión clásica, percepción 3D, detección aprendida y SLAM visual. Está dirigida a personas con programación básica en Python/C++ y fundamentos de vectores, matrices y geometría. La primera versión teórica está en revisión: los ejemplos prácticos completos, imágenes principales y vídeos figuran como TODO por subapartado.

## 🎯 Qué encontrarás

- **Visión 2D y reconstrucción geométrica:** imagen digital, cámara, OpenCV, segmentación, keypoints, matching, estéreo y profundidad.
- **Nubes de puntos con Open3D:** representación, filtros, voxelización, normales, RANSAC, registro e integración.
- **Detección visual con YOLO:** tarea, funcionamiento, inferencia Python/C++ y evaluación de modelos existentes.
- **SLAM visual con ORB-SLAM3:** modos de sensor, arquitectura, configuración, ejecución y evaluación.
- **Scene understanding:** cuatro casos progresivos —imagen aislada, cámara fija con cambios, cámara móvil estática y cámara móvil dinámica— que integran semántica, geometría, tracking, SLAM y scene graphs.

> [!IMPORTANT]
> Los ejemplos prácticos completos se realizarán después de aceptar estas explicaciones. Los códigos de OpenCV, Open3D y YOLO se plantean en Python y C++; para YOLO, la ruta C++ dependerá de exportación/runtime compatible.

## 🧭 Explorar la wiki

### 📷 Visión 2D y geometría

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| 📷 Visión 2D y reconstrucción geométrica | Cámara, procesamiento OpenCV, correspondencias y profundidad estéreo | Inicial → avanzado | [Abrir](Vision-2D-y-reconstruccion-geometrica) |

### ☁️ Percepción geométrica 3D

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| ☁️ Nubes de puntos con Open3D | Limpiar, reducir, segmentar, registrar y evaluar nubes | Intermedio | [Abrir](Nubes-de-puntos-con-Open3D) |

### 🧠 Percepción semántica e integración

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| 🧠 Detección visual con YOLO | Inferir y evaluar detecciones de objetos con modelos existentes | Intermedio | [Abrir](Deteccion-visual-con-YOLO) |
| 🧩 Scene understanding | Describir una imagen y ampliar la representación a vídeo fijo y escenas con cámara móvil, usando mapas, tracks y relaciones | Avanzado | [Abrir](Scene-understanding) |

### 🧭 Localización y mapeado

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| 🧭 SLAM visual con ORB-SLAM3 | Ejecutar y analizar SLAM visual, visual-inercial y mapas | Intermedio → avanzado | [Abrir](SLAM-visual-con-ORB-SLAM3) |

## 🧠 Mapa global de conocimiento

```mermaid
flowchart LR
    A["Visión 2D y geometría"] --> B["Nubes 3D con Open3D"]
    A --> C["YOLO"]
    A --> D["ORB-SLAM3"]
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

1. [Visión 2D y reconstrucción geométrica](Vision-2D-y-reconstruccion-geometrica) — adquiere bases de cámara, procesamiento y profundidad.
2. [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D) — procesa la geometría 3D obtenida.
3. [Detección visual con YOLO](Deteccion-visual-con-YOLO) — añade clases y cajas para identificar objetos.
4. [SLAM visual con ORB-SLAM3](SLAM-visual-con-ORB-SLAM3) — estudia movimiento y mapa a lo largo del tiempo.
5. [Scene understanding](Scene-understanding) — integra semántica, profundidad y relaciones espaciales.

Las hojas se pueden consultar por separado si ya se dominan sus prerrequisitos. La ruta anterior prioriza dependencias conceptuales; ORB-SLAM3 puede leerse después de los fundamentos geométricos.

## 🧪 Prácticas y Trabajos Finales

Cada tema termina con un Trabajo Final propio: reconstrucción estéreo, registro de capturas, evaluación/despliegue de detector, ejecución y análisis de una secuencia SLAM y construcción de una escena semántica/geométrica. Sus códigos principales, figuras y vídeos siguen pendientes de la revisión teórica y se trabajarán después subapartado por subapartado.

## 🛠️ Recursos pendientes

> [!NOTE]
> TODO — Códigos principales: preparar ejemplos completos en Python y C++ para OpenCV, Open3D y YOLO; permitirán ejecutar y comparar cada pipeline. La ruta C++ de YOLO empleará un modelo exportado y runtime verificado.
>
> TODO — Imágenes principales: crear figuras por subapartado para aclarar geometría de cámara, efectos de filtrado, disparidad, registro 3D, arquitectura SLAM y relaciones de escena.
>
> TODO — Vídeos: guiones para demostraciones cortas por subapartado y Trabajos Finales; mostrarán ejecución, resultados y errores observables. El usuario realiza las grabaciones.

## 🔗 Conexiones con otras wikis

| Wiki | Relación |
|---|---|
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Python, C++, terminal y compilación. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Geometría, álgebra lineal y optimización. |
| [ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki) | Interfaces de mensajes y posible integración robótica. |

## 🌐 Accesos

- 💻 [Repositorio de código](https://github.com/IvanCS-Chenfu/Vision-por-Computador)
- 🌐 [Wiki principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
