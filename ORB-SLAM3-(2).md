<a id="inicio-orb-slam3-2"></a>

# ORB-SLAM3 (2)

> Continuación de la hoja **ORB-SLAM3**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)
- [🏠 Primera página de ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)

## ➡️ Página siguiente

- [Ir a ORB-SLAM3-(3)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(3))

---

<a id="indice-2"></a>

## 📑 Índice de esta página

- [4. Frontend](#4-frontend)
- [4.1. ORBextractor](#4-1-orbextractor)
- [4.2. Frame](#4-2-frame)
- [5. Tracking](#5-tracking)
- [6. LocalMapping](#6-localmapping)

---

<a id="4-frontend"></a>

# 4. Frontend ORB y construcción de Frame

La base perceptiva se apoya en ORB, ya explicado en [OpenCV → ORB](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4)#5-4-orb). ORB-SLAM3 implementa extracción y distribución adaptadas a su pipeline; no basta con sustituirlas por `cv::ORB` sin estudiar efectos sobre vocabulario, asociaciones y mapa.

### Bibliografía y enlaces de interés

- [ORB paper](https://ieeexplore.ieee.org/document/6126544) — Fundamento del detector/descriptor.
- [ORBextractor source](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/ORBextractor.cc) — Implementación usada por ORB-SLAM3.

<a id="4-1-orbextractor"></a>

## 4.1. ORBextractor: pirámide y distribución

`ORBextractor` construye pirámides, detecta FAST y distribuye keypoints espacialmente. La distribución evita concentrar todos los puntos en una región rica en textura, lo que perjudicaría estimación de movimiento. Los parámetros `nFeatures`, `scaleFactor`, `nLevels`, `iniThFAST` y `minThFAST` controlan cantidad, escalas y adaptación.

La implementación merece leerse junto con [ORBextractor.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/ORBextractor.h) y [ORBextractor.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/ORBextractor.cc).

### Implementación didáctica en C++

```cpp
auto orb = cv::ORB::create(2000);
orb->detectAndCompute(image, cv::noArray(), keypoints, descriptors);
```

El ejemplo aislado usa OpenCV para visualizar el concepto; la wiki distingue explícitamente esta demostración de la implementación real `ORBextractor`.

### Código, imagen y vídeo

- [Directorio del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/ORB-SLAM3/examples/01_frontend_orb)

ORB-SLAM3 se estudia en C++ y el código de terceros **no se copia** dentro de este repositorio. Cuando se comenta una clase real se enlaza al repositorio oficial fijado en la revisión `4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4`.

<a id="4-2-frame"></a>

## 4.2. Frame: calibración, features y asociaciones

Al construir un `Frame`, el sistema reúne imagen, ORB, intrínsecos/modelo de cámara, timestamp y, según modalidad, profundidad o IMU. Se calculan estructuras auxiliares para búsqueda espacial de features y se mantienen asociaciones a MapPoints.

Para stereo/RGB-D aparecen valores de profundidad y coordenadas derechas; para fisheye hay una representación de cámaras distinta. Leer constructores por modalidad ayuda a ver qué campos son realmente comunes.

<a id="5-tracking"></a>

# 5. Tracking e inicialización

Tracking implementa una máquina de estados: sin imágenes, no inicializado, tracking correcto, recientemente perdido, perdido, etc. Según el estado intenta inicializar, seguir con modelo de movimiento, seguir respecto a frame de referencia, relocalizar y decidir inserción de keyframe.

La teoría de pose, PnP, motion-only optimization y relocalización se consulta en [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3)#6-2-relocalizacion); aquí interesa **cuándo** ORB-SLAM3 elige cada estrategia.

En monocular la inicialización estima geometría de dos vistas y triangula; stereo/RGB-D pueden generar estructura con profundidad directa. Los modos inertiales añaden fases de inicialización IMU.
### Bibliografía y enlaces de interés

- [Tracking source](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Tracking.cc) — Máquina de estados y pipeline principal.
- [Initializer source](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Initializer.cc) — Inicialización monocular.

<a id="6-localmapping"></a>

# 6. LocalMapping

LocalMapping procesa nuevos keyframes, crea MapPoints por triangulación, elimina puntos/keyframes débiles y ejecuta Local Bundle Adjustment. La teoría de BA está en [SLAM → Bundle Adjustment](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2)#4-1-ba); aquí se estudian vecindarios de covisibilidad, condiciones de creación y criterios de culling.

El equilibrio es importante: demasiados keyframes elevan coste; culling agresivo reduce redundancia útil. `LocalMapping.cc` muestra cómo ORB-SLAM3 mantiene un mapa local compacto mientras Tracking continúa.

- [LocalMapping.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/LocalMapping.cc)
- [KeyFrame.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/KeyFrame.cc)
- [MapPoint.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/MapPoint.cc)


### Secuencia conceptual de `Tracking::Track`

Sin depender de números de línea concretos, la lectura debe identificar estas fases:

```text
nuevo Frame
  ↓
¿mapa inicializado?
  ├─ no → inicialización según sensor
  └─ sí
      ↓
  predicción/modelo de movimiento o referencia
      ↓
  optimización de pose + rechazo de outliers
      ↓
  tracking del mapa local
      ↓
  actualizar estado
      ↓
  ¿nuevo KeyFrame?
```

La rama exacta depende del estado (`OK`, `RECENTLY_LOST`, etc.), del modo de sensor y de si existe información inercial utilizable.

### Mapa local

Para refinar pose, Tracking selecciona keyframes relacionados y MapPoints visibles. Proyecta landmarks en el frame, busca features compatibles y ejecuta optimización de pose. Esto es distinto a comparar solo frame actual con frame previo: explota estructura persistente.

### Culling de MapPoints

LocalMapping elimina puntos con pocas observaciones, baja tasa de found/visible o comportamiento incompatible con su edad. Un landmark que nació de una triangulación geométricamente posible puede resultar inestable al observarse más veces; el culling evita que contamine BA.

### Culling de KeyFrames

Un keyframe redundante puede retirarse si la mayoría de sus puntos se observan suficientemente en otros keyframes a escalas adecuadas. Así el mapa conserva información sin crecer linealmente con el tiempo.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [ORB-SLAM3-(3) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(3))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(3))

---

[⬆️ Volver al índice de esta página](#indice-2)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)
