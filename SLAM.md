<a id="inicio-slam"></a>

# SLAM

> Fundamentos generales de SLAM, diseñados para migrarse en el futuro al repositorio de Robótica.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | SLAM |
| Nivel | Básico → Avanzado |
| Entorno | Ubuntu 24.04 LTS |
| C++ | C++17 + CMake |
| Lenguajes | Conceptual / ejemplos auxiliares |
| Aplicaciones | Percepción, reconstrucción, navegación, localización y robótica |

## 🧭 Antes de leer esta hoja

- [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV) y [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D) para el frontend perceptivo.
- [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) para estructuras de grafo y [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) para poses.

---

<a id="indice"></a>

## 📑 Índice general

- [1. Qué problema resuelve SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#1-problema)
- [1.1. Estado, medidas y mapa](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#1-1-estado)
- [1.2. Incertidumbre, gauge y observabilidad](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#1-2-observabilidad)
- [2. Sensores y modalidades](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#2-sensores)
- [3. Frontend y odometría](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#3-frontend)
- [4. Backend y optimización](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2)#4-backend)
- [4.1. Bundle Adjustment](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2)#4-1-ba)
- [4.2. Pose graph y factor graph](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2)#4-2-grafos)
- [4.3. Robustez frente a outliers](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2)#4-3-robustez)
- [5. Place recognition y loop closure](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2)#5-loop)
- [6. Mapas, keyframes y relocalización](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3)#6-mapas)
- [6.1. Keyframes y landmarks](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3)#6-1-keyframes)
- [6.2. Relocalización y recuperación](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3)#6-2-relocalizacion)
- [7. Visual SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3)#7-visual)
- [8. Visual-Inertial SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3)#8-vio)
- [9. Inicialización, escala y degeneraciones](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(4)#9-inicializacion)
- [10. Evaluación y datasets](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(4)#10-evaluacion)
- [11. Fallos, diseño y migración futura](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(4)#11-fallos)

---

## 🧠 Mapa general de la hoja

```mermaid
flowchart LR
A[Sensores] --> B[Frontend]
B --> C[Tracking / Odometry]
C --> D[Backend]
D --> E[Mapa]
E --> B
B --> F[Place recognition]
F --> G[Loop closure]
G --> D
D --> H[ORB-SLAM3]
click H "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3"
```

<a id="1-problema"></a>

# 1. Qué problema resuelve SLAM

SLAM (Simultaneous Localization and Mapping) estima simultáneamente el estado del sensor/robot y una representación del entorno a partir de medidas parciales y ruidosas. La dificultad central es circular: para construir un mapa hay que saber desde dónde se observa, y para localizarse hace falta relacionar observaciones con el mapa.

> ⚠️ **Migración futura:** esta hoja lógica está diseñada para trasladarse al repositorio de Robótica. ORB-SLAM3 solo la referencia, de forma que en la migración bastará actualizar enlaces y no reescribir su documentación.

SLAM no es un único algoritmo. Es una familia de formulaciones y arquitecturas que combinan modelos de medida, asociación de datos, estimación y optimización.
### Bibliografía y enlaces de interés

- [Durrant-Whyte & Bailey — SLAM Part I](https://ieeexplore.ieee.org/document/1638022) — Fundamentos probabilísticos.
- [SLAM Part II](https://ieeexplore.ieee.org/document/1678144) — Avances y cuestiones computacionales.
- [Cadena et al. 2016](https://arxiv.org/abs/1606.05830) — Survey moderno: robustez, percepción y retos.
- [Grisetti et al. Graph-based SLAM](https://www2.informatik.uni-freiburg.de/~stachnis/pdf/grisetti10titsmag.pdf) — Tutorial de SLAM basado en grafos.

<a id="1-1-estado"></a>

## 1.1. Estado, medidas y mapa

El estado puede contener pose, velocidad, biases IMU y otras variables. El mapa puede ser landmarks 3D, keyframes, occupancy, surfels, malla o una combinación. Las medidas pueden ser píxeles, profundidad, aceleraciones, velocidades angulares o restricciones de loop.

Una formulación batch busca el estado $\mathbf X$ que maximiza la probabilidad posterior o, bajo hipótesis gaussianas, minimiza una suma de errores ponderados:

```math
\mathbf X^*=\arg\min_{\mathbf X}\sum_i \|\mathbf r_i(\mathbf X)\|^2_{\mathbf \Omega_i}.
```

Cada residual expresa la diferencia entre una medida y lo que el modelo predice para el estado actual.

<a id="1-2-observabilidad"></a>

## 1.2. Incertidumbre, gauge y observabilidad

No todas las variables son observables de forma absoluta. En SLAM visual monocular, la escala global no está determinada por imágenes solas; además, el sistema puede fijar arbitrariamente un frame global (gauge freedom). La optimización necesita eliminar estas libertades, por ejemplo fijando una pose de referencia.

Observabilidad también depende del movimiento: rotación pura, baja textura, aceleración insuficiente o geometrías degeneradas pueden impedir estimar algunas variables. “El optimizador converge” no significa que el problema estuviera bien condicionado.

<a id="2-sensores"></a>

# 2. Sensores y modalidades

Las modalidades más comunes son monocular, estéreo, RGB-D, LiDAR y visual-inercial. Monocular es barato y general pero carece de escala métrica inmediata. Estéreo/RGB-D aportan profundidad local; IMU aporta dinámica a alta frecuencia y ayuda durante movimientos rápidos, pero introduce biases y exige calibración temporal/espacial.

La fusión no consiste en concatenar medidas: cada sensor necesita modelo, incertidumbre, sincronización y extrínsecos.

<a id="3-frontend"></a>

# 3. Frontend: percepción, asociación y odometría

El frontend convierte datos crudos en restricciones útiles: features, tracks, correspondencias, medidas geométricas o scans registrados. En visual SLAM se apoya en [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4)#5-caracteristicas); para nubes, en [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(3)#4-registro).

Una cadena feature-based típica es: extraer → asociar con frame/mapa → filtrar outliers geométricamente → estimar pose → decidir keyframe → crear/actualizar landmarks. El frontend debe ser rápido y robusto; el backend puede corregir parte de la deriva, pero no puede recuperar información que nunca se observó.

### Errores comunes

- Confundir odometría con SLAM: odometría estima movimiento local y deriva sin límite.
- Aceptar matches por distancia de descriptor sin verificación geométrica.
- Integrar poses sin mantener convención de frames.
- No separar timestamps de orden de llegada.


### Filtrado frente a smoothing

Una formulación de filtrado estima el estado actual condicionado a medidas hasta ahora, $p(x_t\mid z_{1:t})$. Un smoother conserva estados pasados y optimiza una ventana o toda la trayectoria. Los sistemas modernos basados en keyframes suelen parecerse más a smoothing/optimización que a un EKF clásico, aunque ambos pertenecen a la teoría de estimación.

### Factorización probabilística

Bajo independencia condicional, el posterior puede factorizarse en factores de medidas. Tomando logaritmo negativo y suponiendo ruido gaussiano aparecen términos de mínimos cuadrados. Esta conexión explica por qué “factor graph” es a la vez una representación probabilística y una estructura computacional.

### Asociación de datos

El error más peligroso de SLAM no suele ser un residual ligeramente ruidoso, sino asociar una observación con la entidad equivocada. La asociación puede apoyarse en:

- descriptor/apariencia;
- proximidad proyectada;
- geometría epipolar/PnP;
- covisibilidad;
- predicción de movimiento;
- consistencia temporal.

La robustez surge de combinar señales, no de confiar en una sola distancia.

### Observabilidad monocular

Si todas las posiciones y landmarks se escalan por un mismo factor, las proyecciones monoculares permanecen iguales. Por eso la escala global es gauge. Stereo, RGB-D, IMU bajo excitación adecuada u otra referencia métrica rompen esa ambigüedad.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [SLAM-(2) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2))

---

[⬆️ Volver al índice de esta página](#indice)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)
