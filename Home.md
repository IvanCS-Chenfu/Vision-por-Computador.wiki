<a id="inicio"></a>

# Visión por Computador

Wiki de percepción para robótica organizada como un recorrido desde imagen 2D hasta mapas y SLAM.

## Rutas principales

| Hoja | Qué estudia | Lenguajes |
|---|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV) | imagen, calibración, procesamiento, features, estéreo y geometría multivista | Python + C++ |
| [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D) | nubes de puntos, registro, RGB-D, TSDF y superficies | Python + C++ |
| [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM) | teoría general de localización y mapeado; marcada para migración futura a Robótica | teoría / ejemplos auxiliares |
| [ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3) | arquitectura interna e implementación del sistema | C++ |
| [Reconocimiento de Patrones](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones) | material temporal que se migrará a IA | legacy |

```mermaid
flowchart LR
A[OpenCV] --> B[Open3D]
A --> C[SLAM]
B --> C
C --> D[ORB-SLAM3]
E[Reconocimiento de Patrones] -. futura migración .-> F[IA]
click A "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV"
click B "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D"
click C "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM"
click D "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3"
```

## Principios de esta wiki

- La teoría precede a la llamada de API.
- OpenCV y Open3D tienen ejemplos Python/C++ equivalentes conceptualmente.
- ORB-SLAM3 se estudia únicamente en C++.
- Matemáticas y programación no se duplican: se enlazan a sus wikis canónicas.
- Gazebo/ROS 2 pueden proporcionar datos de sensores, pero esta wiki no enseña ROS 2.
- Código antiguo y páginas anteriores quedan preservados como `legacy` en el repositorio.
- Las imágenes y vídeos nuevos se diseñarán para ser reproducibles a partir de código.

## Entorno de referencia

Ubuntu 24.04 LTS · C++17 · CMake · Python 3 · OpenCV 4.x · Open3D · Gazebo Harmonic cuando sea útil.
