<a id="inicio"></a>

# SLAM

> Explica los fundamentos generales de localización y mapeado simultáneos: estado, sensores, frontend, backend, loop closure, mapas, visual SLAM, visual-inercial, inicialización, evaluación y fallos. Se mantiene genérica para facilitar su futura migración a Robótica.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | SLAM |
| Nivel | Avanzado |
| Requisitos | Geometría multivista, probabilidad y optimización |
| Herramientas | Teoría de estimación · ejemplos auxiliares |
| Repositorio práctico | [Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) |
| Aplicaciones | Percepción, procesamiento visual, geometría y robótica según el contenido de la hoja |

---

## 🧭 Antes de leer esta página

Para aprovechar la hoja conviene tener presentes los conceptos relacionados que ya están desarrollados en el ecosistema. La teoría transversal se enlaza en lugar de duplicarse.

- [Reconstrucción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-reconstruccion)
- [ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — cuando aparezcan cambios de sistema de referencia, poses u homografías.

---

<a id="indice"></a>

## 📑 Índice

- [1. Qué problema resuelve SLAM](#1-que-problema-resuelve-slam)
  - [1.1. Estado, medidas y mapa](#1-1-estado-medidas-y-mapa)
  - [1.2. Incertidumbre, gauge y observabilidad](#1-2-incertidumbre-gauge-y-observabilidad)
- [2. Sensores y modalidades](#2-sensores-y-modalidades)
- [3. Frontend: percepción, asociación y odometría](#3-frontend-percepcion-asociacion-y-odometria)
- [4. Backend: optimización y consistencia global](#4-backend-optimizacion-y-consistencia-global)
  - [4.1. Bundle Adjustment](#4-1-bundle-adjustment)
  - [4.2. Pose graph y factor graph](#4-2-pose-graph-y-factor-graph)
  - [4.3. Robustez frente a outliers](#4-3-robustez-frente-a-outliers)
- [5. Place recognition y loop closure](#5-place-recognition-y-loop-closure)
- [6. Mapas, keyframes y relocalización](#6-mapas-keyframes-y-relocalizacion)
  - [6.1. Keyframes y landmarks](#6-1-keyframes-y-landmarks)
  - [6.2. Relocalización y recuperación](#6-2-relocalizacion-y-recuperacion)
- [7. Visual SLAM](#7-visual-slam)
- [8. Visual-Inertial SLAM](#8-visual-inertial-slam)
- [9. Inicialización, escala y degeneraciones](#9-inicializacion-escala-y-degeneraciones)
- [10. Evaluación y datasets](#10-evaluacion-y-datasets)
- [11. Fallos, diseño y migración futura](#11-fallos-diseno-y-migracion-futura)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    ROOT["SLAM"]
    ROOT --> S1["1. Qué problema resuelve SLAM"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#1-que-problema-resuelve-slam" "Ir a 1. Qué problema resuelve SLAM"
    ROOT --> S2["2. Sensores y modalidades"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#2-sensores-y-modalidades" "Ir a 2. Sensores y modalidades"
    ROOT --> S3["3. Frontend: percepción, asociación y odometría"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#3-frontend-percepcion-asociacion-y-odometria" "Ir a 3. Frontend: percepción, asociación y…"
    ROOT --> S4["4. Backend: optimización y consistencia global"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#4-backend-optimizacion-y-consistencia-global" "Ir a 4. Backend: optimización y consistenc…"
    ROOT --> S5["5. Place recognition y loop closure"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#5-place-recognition-y-loop-closure" "Ir a 5. Place recognition y loop closure"
    ROOT --> S6["6. Mapas, keyframes y relocalización"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#6-mapas-keyframes-y-relocalizacion" "Ir a 6. Mapas, keyframes y relocalización"
    ROOT --> S7["7. Visual SLAM"]
    click S7 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#7-visual-slam" "Ir a 7. Visual SLAM"
    ROOT --> S8["8. Visual-Inertial SLAM"]
    click S8 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#8-visual-inertial-slam" "Ir a 8. Visual-Inertial SLAM"
    ROOT --> S9["9. Inicialización, escala y degeneraciones"]
    click S9 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#9-inicializacion-escala-y-degeneraciones" "Ir a 9. Inicialización, escala y degenerac…"
    ROOT --> S10["10. Evaluación y datasets"]
    click S10 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#10-evaluacion-y-datasets" "Ir a 10. Evaluación y datasets"
    ROOT --> S11["11. Fallos, diseño y migración futura"]
    click S11 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#11-fallos-diseno-y-migracion-futura" "Ir a 11. Fallos, diseño y migración futura"
```

---
<a id="1-que-problema-resuelve-slam"></a>

# 1. Qué problema resuelve SLAM

## 📚 Bibliografía y enlaces de interés
- [Durrant-Whyte & Bailey — SLAM Part I](https://ieeexplore.ieee.org/document/1638022) — Fundamentos probabilísticos.
- [SLAM Part II](https://ieeexplore.ieee.org/document/1678144) — Avances y cuestiones computacionales.
- [Cadena et al. 2016](https://arxiv.org/abs/1606.05830) — Survey moderno: robustez, percepción y retos.
- [Grisetti et al. Graph-based SLAM](https://www2.informatik.uni-freiburg.de/~stachnis/pdf/grisetti10titsmag.pdf) — Tutorial de SLAM basado en grafos.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Qué problema resuelve SLAM"]
    A --> S1["1.1. Estado, medidas y mapa"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#1-1-estado-medidas-y-mapa" "Ir a 1.1. Estado, medidas y mapa"
    A --> S2["1.2. Incertidumbre, gauge y observabilidad"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#1-2-incertidumbre-gauge-y-observabilidad" "Ir a 1.2. Incertidumbre, gauge y observabi…"
```


SLAM (Simultaneous Localization and Mapping) estima simultáneamente el estado del sensor/robot y una representación del entorno a partir de medidas parciales y ruidosas. La dificultad central es circular: para construir un mapa hay que saber desde dónde se observa, y para localizarse hace falta relacionar observaciones con el mapa.

> ⚠️ **Migración futura:** esta hoja lógica está diseñada para trasladarse al repositorio de Robótica. ORB-SLAM3 solo la referencia, de forma que en la migración bastará actualizar enlaces y no reescribir su documentación.

SLAM no es un único algoritmo. Es una familia de formulaciones y arquitecturas que combinan modelos de medida, asociación de datos, estimación y optimización.

<a id="1-1-estado-medidas-y-mapa"></a>

## 1.1. Estado, medidas y mapa




El estado puede contener pose, velocidad, biases IMU y otras variables. El mapa puede ser landmarks 3D, keyframes, occupancy, surfels, malla o una combinación. Las medidas pueden ser píxeles, profundidad, aceleraciones, velocidades angulares o restricciones de loop.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.1. Estado, medidas y mapa"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

Una formulación batch busca el estado $`\mathbf X`$ que maximiza la probabilidad posterior o, bajo hipótesis gaussianas, minimiza una suma de errores ponderados:

```math
\mathbf X^*=\arg\min_{\mathbf X}\sum_i \|\mathbf r_i(\mathbf X)\|^2_{\mathbf \Omega_i}.
```

Cada residual expresa la diferencia entre una medida y lo que el modelo predice para el estado actual.


### 📝 Mini resumen

- El estado puede contener pose, velocidad, biases IMU y otras variables.

### ➡️ Siguiente lectura recomendada

Continúa con [1.2. Incertidumbre, gauge y observabilidad](#1-2-incertidumbre-gauge-y-observabilidad).

<a id="1-2-incertidumbre-gauge-y-observabilidad"></a>

## 1.2. Incertidumbre, gauge y observabilidad




No todas las variables son observables de forma absoluta. En SLAM visual monocular, la escala global no está determinada por imágenes solas; además, el sistema puede fijar arbitrariamente un frame global (gauge freedom). La optimización necesita eliminar estas libertades, por ejemplo fijando una pose de referencia.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.2. Incertidumbre, gauge y observabilidad"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

Observabilidad también depende del movimiento: rotación pura, baja textura, aceleración insuficiente o geometrías degeneradas pueden impedir estimar algunas variables. “El optimizador converge” no significa que el problema estuviera bien condicionado.


### 📝 Mini resumen

- No todas las variables son observables de forma absoluta.


## 📝 Mini resumen del apartado 1

- **1.1. Estado, medidas y mapa**
- **1.2. Incertidumbre, gauge y observabilidad**

<a id="2-sensores-y-modalidades"></a>

# 2. Sensores y modalidades

## 📚 Bibliografía y enlaces de interés
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema real utilizado como ejemplo de arquitectura visual y visual-inercial.
- [Multiple View Geometry — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Base geométrica para cámaras, correspondencias y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia para odometría visual, reconstrucción y estimación geométrica.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. Sensores y modalidades"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


Las modalidades más comunes son monocular, estéreo, RGB-D, LiDAR y visual-inercial. Monocular es barato y general pero carece de escala métrica inmediata. Estéreo/RGB-D aportan profundidad local; IMU aporta dinámica a alta frecuencia y ayuda durante movimientos rápidos, pero introduce biases y exige calibración temporal/espacial.

La fusión no consiste en concatenar medidas: cada sensor necesita modelo, incertidumbre, sincronización y extrínsecos.



## 📝 Mini resumen del apartado 2

- El apartado desarrolla **2. Sensores y modalidades** como bloque conceptual completo dentro de esta hoja.

<a id="3-frontend-percepcion-asociacion-y-odometria"></a>

# 3. Frontend: percepción, asociación y odometría

## 📚 Bibliografía y enlaces de interés
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema real utilizado como ejemplo de arquitectura visual y visual-inercial.
- [Multiple View Geometry — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Base geométrica para cámaras, correspondencias y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia para odometría visual, reconstrucción y estimación geométrica.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Frontend: percepción, asociación y odometría"]
    A --> I1["Errores comunes"]
    A --> I2["Filtrado frente a smoothing"]
    A --> I3["Factorización probabilística"]
    A --> I4["Asociación de datos"]
    A --> I5["Observabilidad monocular"]
```


El frontend convierte datos crudos en restricciones útiles: features, tracks, correspondencias, medidas geométricas o scans registrados. En visual SLAM se apoya en [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#8-features); para nubes, en [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D#6-registro-par-a-par-de-nubes-de-puntos).

Una cadena feature-based típica es: extraer → asociar con frame/mapa → filtrar outliers geométricamente → estimar pose → decidir keyframe → crear/actualizar landmarks. El frontend debe ser rápido y robusto; el backend puede corregir parte de la deriva, pero no puede recuperar información que nunca se observó.

### Errores comunes

- Confundir odometría con SLAM: odometría estima movimiento local y deriva sin límite.
- Aceptar matches por distancia de descriptor sin verificación geométrica.
- Integrar poses sin mantener convención de frames.
- No separar timestamps de orden de llegada.


### Filtrado frente a smoothing

Una formulación de filtrado estima el estado actual condicionado a medidas hasta ahora, $`p(x_t\mid z_{1:t})`$. Un smoother conserva estados pasados y optimiza una ventana o toda la trayectoria. Los sistemas modernos basados en keyframes suelen parecerse más a smoothing/optimización que a un EKF clásico, aunque ambos pertenecen a la teoría de estimación.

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



## 📝 Mini resumen del apartado 3

- El apartado desarrolla **3. Frontend: percepción, asociación y odometría** como bloque conceptual completo dentro de esta hoja.

<a id="4-backend-optimizacion-y-consistencia-global"></a>

# 4. Backend: optimización y consistencia global

## 📚 Bibliografía y enlaces de interés
- [Triggs et al. Bundle Adjustment](https://hal.inria.fr/inria-00548290/document) — Survey clásico de BA.
- [g2o](https://github.com/RainerKuemmerle/g2o) — Framework de optimización de grafos usado/modificado por ORB-SLAM.
- [Ceres Solver](http://ceres-solver.org/) — Referencia práctica de least squares no lineal.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Backend: optimización y consistencia global"]
    A --> S1["4.1. Bundle Adjustment"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#4-1-bundle-adjustment" "Ir a 4.1. Bundle Adjustment"
    A --> S2["4.2. Pose graph y factor graph"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#4-2-pose-graph-y-factor-graph" "Ir a 4.2. Pose graph y factor graph"
    A --> S3["4.3. Robustez frente a outliers"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#4-3-robustez-frente-a-outliers" "Ir a 4.3. Robustez frente a outliers"
```


El backend estima variables a partir de restricciones acumuladas. Los problemas son no lineales porque proyección y rotación lo son, por lo que se linealizan alrededor de una estimación y se resuelven iterativamente (Gauss–Newton, Levenberg–Marquardt u otras variantes).

<a id="4-1-bundle-adjustment"></a>

## 4.1. Bundle Adjustment




Bundle Adjustment optimiza simultáneamente poses de cámara y puntos 3D minimizando error de reproyección. Su estructura es dispersa: cada observación conecta una cámara y un landmark. El Schur complement permite eliminar eficientemente variables de puntos antes de resolver poses.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.1. Bundle Adjustment"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

Se distingue BA global, local y motion-only. Un sistema en tiempo real usa ventanas/local BA con frecuencia y reserva optimizaciones más costosas para momentos concretos. Funciones robustas reducen la influencia de observaciones incorrectas, pero no sustituyen una buena asociación.


### 📝 Mini resumen

- Bundle Adjustment optimiza simultáneamente poses de cámara y puntos 3D minimizando error de reproyección.

### ➡️ Siguiente lectura recomendada

Continúa con [4.2. Pose graph y factor graph](#4-2-pose-graph-y-factor-graph).

<a id="4-2-pose-graph-y-factor-graph"></a>

## 4.2. Pose graph y factor graph




En un pose graph los nodos son poses y las aristas restricciones relativas. Un factor graph generaliza la idea conectando variables con factores de medida. La estructura conceptual de grafos se desarrolla en [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos); aquí interesa cómo codifica dependencias de estimación.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.2. Pose graph y factor graph"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

Pose graph es especialmente útil para distribuir correcciones de loop closure a gran escala. BA conserva landmarks y reproyecciones, por lo que contiene más información pero es más costoso.


### 📝 Mini resumen

- En un pose graph los nodos son poses y las aristas restricciones relativas.

### ➡️ Siguiente lectura recomendada

Continúa con [4.3. Robustez frente a outliers](#4-3-robustez-frente-a-outliers).

<a id="4-3-robustez-frente-a-outliers"></a>

## 4.3. Robustez frente a outliers




Un residual grande puede proceder de ruido legítimo o de una correspondencia falsa. Las funciones robustas (Huber, Cauchy...) reducen peso de errores grandes; gating por chi-cuadrado o reproyección permite marcar observaciones. Muchos sistemas alternan optimización y eliminación/reclasificación de outliers.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.3. Robustez frente a outliers"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

El umbral debe corresponder a la incertidumbre del sensor. Un número arbitrario en píxeles puede funcionar en una resolución y fallar en otra.


### 📝 Mini resumen

- Un residual grande puede proceder de ruido legítimo o de una correspondencia falsa.


## 📝 Mini resumen del apartado 4

- **4.1. Bundle Adjustment**
- **4.2. Pose graph y factor graph**
- **4.3. Robustez frente a outliers**

<a id="5-place-recognition-y-loop-closure"></a>

# 5. Place recognition y loop closure

## 📚 Bibliografía y enlaces de interés
- [DBoW2](https://github.com/dorian3d/DBoW2) — Implementación de Bag of Binary Words.
- [Gálvez-López & Tardós 2012](https://ieeexplore.ieee.org/document/6202705) — Bag of Binary Words para place recognition.


### Residual de reproyección en Bundle Adjustment

Para landmark $`X_j`$` observado por cámara `$`i`$:

```math
r_{ij}=u_{ij}-\pi(T_{cw,i}X_j).
```

La matriz jacobiana tiene bloques no nulos solo para la cámara y punto implicados, generando un sistema disperso. El Schur complement explota esta estructura para eliminar landmarks y resolver primero sobre variables de cámara.

### Residual de pose graph

Una forma habitual de residual para una medida relativa $`Z_{ij}`$ es

```math
r_{ij}=\mathrm{Log}\left(Z_{ij}^{-1}T_i^{-1}T_j\right),
```

expresado en el espacio tangente de $`SE(3)`$` o `$`Sim(3)`$. La teoría de grupos se mantiene en la wiki matemática; aquí interesa que el residual compare una transformación predicha por dos nodos con la medida de la arista.

### Robust loss

En vez de minimizar directamente $`s=\|r\|^2`$`, se minimiza `$`\rho(s)`$. Huber es cuadrática cerca de cero y aproximadamente lineal para errores grandes. Esto limita la influencia de outliers, pero si la mayoría de asociaciones son falsas la solución seguirá siendo incorrecta.

### Loop closure como cadena de verificación

```text
consulta BoW
  ↓
candidatos consistentes
  ↓
matches descriptor
  ↓
estimación geométrica RANSAC
  ↓
confirmación temporal / covisibilidad
  ↓
añadir restricción
  ↓
optimización global
```

Cada etapa reduce falsos positivos. Un loop falso es mucho más dañino que omitir un loop verdadero.

---



- [Past, Present, and Future of Simultaneous Localization and Mapping](https://arxiv.org/abs/1606.05830) — Revisión de referencia sobre formulación, frontend, backend y retos de SLAM.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    A["5. Place recognition y loop closure"]
    A --> I1["Residual de reproyección en Bundle Adjustment"]
    A --> I2["Residual de pose graph"]
    A --> I3["Robust loss"]
    A --> I4["Loop closure como cadena de verificación"]
```


Un loop closure detecta que una zona actual ya fue visitada y añade una restricción de largo alcance capaz de corregir deriva acumulada. El proceso tiene al menos dos etapas: **reconocimiento de lugar** (candidato) y **verificación geométrica** (consistencia).

Bag of Words cuantiza descriptores visuales en palabras y representa imágenes/keyframes mediante histogramas o estructuras de vocabulario. Los lugares perceptualmente parecidos causan aliasing; por eso una coincidencia BoW no debe cerrar el mapa sin estimar una transformación geométrica y comprobar inliers.

Los loops pueden introducir correcciones grandes, por lo que la arquitectura debe mantener coherentes mapa, keyframes, landmarks y tracking concurrente.

## 📝 Mini resumen del apartado 5

- El apartado desarrolla **5. Place recognition y loop closure** como bloque conceptual completo dentro de esta hoja.

<a id="6-mapas-keyframes-y-relocalizacion"></a>

# 6. Mapas, keyframes y relocalización

## 📚 Bibliografía y enlaces de interés
- [ORB-SLAM 2015](https://arxiv.org/abs/1502.00956) — Keyframes, covisibility, relocalización y loop closure.
- [ORB-SLAM2](https://arxiv.org/abs/1610.06475) — Extensión a stereo y RGB-D.


- [Past, Present, and Future of Simultaneous Localization and Mapping](https://arxiv.org/abs/1606.05830) — Revisión de referencia sobre formulación, frontend, backend y retos de SLAM.

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    A["6. Mapas, keyframes y relocalización"]
    A --> S1["6.1. Keyframes y landmarks"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#6-1-keyframes-y-landmarks" "Ir a 6.1. Keyframes y landmarks"
    A --> S2["6.2. Relocalización y recuperación"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#6-2-relocalizacion-y-recuperacion" "Ir a 6.2. Relocalización y recuperación"
```


Un mapa SLAM no tiene por qué ser una reconstrucción densa. En sistemas feature-based suele contener keyframes, landmarks, observaciones y relaciones de covisibilidad. La representación se diseña para localización y optimización; una nube densa puede generarse después a partir de poses.

<a id="6-1-keyframes-y-landmarks"></a>

## 6.1. Keyframes y landmarks




Guardar todos los frames hace crecer cómputo y redundancia. Un keyframe conserva una observación representativa cuando aporta baseline, nuevos puntos o cobertura. Los landmarks guardan posición y observaciones asociadas; su calidad depende de paralaje, número de vistas y reproyección.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.1. Keyframes y landmarks"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

La covisibility entre keyframes puede definirse por landmarks compartidos. Esta estructura guía selección de vecinos para tracking y local BA.


### 📝 Mini resumen

- Guardar todos los frames hace crecer cómputo y redundancia.

### ➡️ Siguiente lectura recomendada

Continúa con [6.2. Relocalización y recuperación](#6-2-relocalizacion-y-recuperacion).

<a id="6-2-relocalizacion-y-recuperacion"></a>

## 6.2. Relocalización y recuperación




Cuando tracking se pierde, el sistema intenta reconocer un keyframe candidato y recuperar pose mediante correspondencias 2D–3D y PnP/RANSAC. Relocalización no es lo mismo que loop closure: ambas usan reconocimiento de lugar, pero una recupera tracking y otra introduce una restricción global entre regiones ya mapeadas.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.2. Relocalización y recuperación"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Cuando tracking se pierde, el sistema intenta reconocer un keyframe candidato y recuperar pose mediante correspondencias 2D–3D y PnP/RANSAC.


## 📝 Mini resumen del apartado 6

- **6.1. Keyframes y landmarks**
- **6.2. Relocalización y recuperación**

<a id="7-visual-slam"></a>

# 7. Visual SLAM

## 📚 Bibliografía y enlaces de interés
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema real utilizado como ejemplo de arquitectura visual y visual-inercial.
- [Multiple View Geometry — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Base geométrica para cámaras, correspondencias y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia para odometría visual, reconstrucción y estimación geométrica.


## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    A["7. Visual SLAM"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


Visual SLAM puede ser feature-based, directo o híbrido. Feature-based minimiza errores sobre puntos/lineas; métodos directos usan intensidades fotométricas. Monocular necesita inicializar estructura y escala arbitraria; estéreo/RGB-D obtienen profundidad inicial de forma directa.

Las decisiones de frontend (features, exposición, rolling shutter) afectan al backend. Una escena sin textura es problemática para features; una variación fotométrica fuerte lo es para métodos directos.



## 📝 Mini resumen del apartado 7

- El apartado desarrolla **7. Visual SLAM** como bloque conceptual completo dentro de esta hoja.

<a id="8-visual-inertial-slam"></a>

# 8. Visual-Inertial SLAM

## 📚 Bibliografía y enlaces de interés
- [Forster et al. IMU Preintegration](https://arxiv.org/abs/1512.02363) — Preintegración on-manifold.
- [Campos et al. 2020](https://arxiv.org/abs/2003.05766) — Inicialización inercial usada por ORB-SLAM3.


### Política de keyframes

Insertar un keyframe es una decisión de información y recursos. Señales típicas:

- han pasado suficientes frames/tiempo;
- tracking sigue siendo válido;
- disminuye número de puntos seguidos;
- aparece suficiente baseline respecto a keyframes existentes;

Una política demasiado frecuente aumenta mapa y BA; demasiado escasa reduce triangulación y cobertura.

### Estado visual-inercial típico

Un estado de keyframe puede incluir

```math
x_i=\{R_i,p_i,v_i,b_i^g,b_i^a\},
```

más landmarks y calibraciones según el sistema. La IMU conecta estados consecutivos mediante factores preintegrados que dependen de biases. La gravedad introduce una dirección física observable bajo movimiento suficiente.

### Preintegración conceptual

En vez de reintegrar cientos de muestras IMU cada vez que cambia la estimación de pose, se preintegran incrementos relativos entre dos instantes y se mantienen jacobianos respecto a bias para corregirlos eficientemente durante optimización.

### Relocalización vs loop vs merge

| Evento | Estado previo | Resultado |
|---|---|---|
| relocalización | tracking perdido | recuperar pose en un mapa existente |
| loop closure | tracking activo | restricción entre zona actual y pasada del mismo mapa |
| map merge | existen mapas separados | estimar relación y fusionar estructuras |

ORB-SLAM3 implementa los tres conceptos y por eso su Atlas merece un bloque propio.

---



## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    A["8. Visual-Inertial SLAM"]
    A --> I1["Política de keyframes"]
    A --> I2["Estado visual-inercial típico"]
    A --> I3["Preintegración conceptual"]
    A --> I4["Relocalización vs loop vs merge"]
```


VIO/VI-SLAM añade IMU: acelerómetros miden fuerza específica y giróscopos velocidad angular. El estado suele incluir pose, velocidad y biases. Como IMU funciona a alta frecuencia, integrar cada muestra como factor independiente sería caro; la **preintegración** resume las medidas entre keyframes manteniendo dependencia con biases.

Calibración cámara–IMU y sincronización temporal son críticas. La inicialización debe estimar escala, gravedad, velocidades y biases de forma consistente. Excitación insuficiente del movimiento produce baja observabilidad.

## 📝 Mini resumen del apartado 8

- El apartado desarrolla **8. Visual-Inertial SLAM** como bloque conceptual completo dentro de esta hoja.

<a id="9-inicializacion-escala-y-degeneraciones"></a>

# 9. Inicialización, escala y degeneraciones

## 📚 Bibliografía y enlaces de interés
- [ORB-SLAM initialization](https://arxiv.org/abs/1502.00956) — Inicialización automática monocular.
- [Observability-aware VINS](https://arxiv.org/abs/1711.02508) — Contexto sobre observabilidad visual-inercial.



- [Past, Present, and Future of Simultaneous Localization and Mapping](https://arxiv.org/abs/1606.05830) — Revisión de referencia sobre formulación, frontend, backend y retos de SLAM.

## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    A["9. Inicialización, escala y degeneraciones"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


Un estimador no lineal necesita una estimación inicial suficientemente cercana. En monocular, iniciar mapa exige paralaje y decidir entre modelos como homografía o fundamental según geometría/movimiento. En estéreo/RGB-D la profundidad simplifica arranque. En visual-inercial hay que estimar además gravedad, escala y biases.

Degeneraciones típicas: rotación pura monocular, escena casi plana para ciertos modelos, poca excitación IMU, movimientos repetitivos, blur y sincronización incorrecta. Detectarlas es preferible a “forzar” una solución numérica.

## 📝 Mini resumen del apartado 9

- El apartado desarrolla **9. Inicialización, escala y degeneraciones** como bloque conceptual completo dentro de esta hoja.

<a id="10-evaluacion-y-datasets"></a>

# 10. Evaluación y datasets

## 📚 Bibliografía y enlaces de interés
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema real utilizado como ejemplo de arquitectura visual y visual-inercial.
- [Multiple View Geometry — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Base geométrica para cámaras, correspondencias y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia para odometría visual, reconstrucción y estimación geométrica.


## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    A["10. Evaluación y datasets"]
    A --> I1["Protocolo mínimo"]
```


Una trayectoria debe evaluarse con ground truth cuando exista. **ATE** mide error absoluto de trayectoria tras el alineamiento apropiado; **RPE** evalúa movimiento relativo y deriva local. En monocular puede requerirse alineamiento Sim(3) por escala; en sistemas métricos, SE(3) según protocolo.

Datasets recomendados: EuRoC MAV, TUM RGB-D, TUM-VI y KITTI. El repositorio contiene scripts de descarga o instrucciones, pero no versiona datasets grandes.

### Protocolo mínimo

1. fijar secuencia y configuración;
2. guardar commit del código;
3. ejecutar varias veces si hay no determinismo;
4. conservar trayectoria estimada;
5. aplicar el mismo alineamiento/métrica a todas las variantes;
6. acompañar una captura con ATE/RPE y tasa de tracking.

## 📝 Mini resumen del apartado 10

- El apartado desarrolla **10. Evaluación y datasets** como bloque conceptual completo dentro de esta hoja.

<a id="11-fallos-diseno-y-migracion-futura"></a>

# 11. Fallos, diseño y migración futura

## 📚 Bibliografía y enlaces de interés
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema real utilizado como ejemplo de arquitectura visual y visual-inercial.
- [Multiple View Geometry — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Base geométrica para cámaras, correspondencias y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia para odometría visual, reconstrucción y estimación geométrica.


## 🧠 Mapa del apartado 11

```mermaid
flowchart LR
    A["11. Fallos, diseño y migración futura"]
    A --> I1["Fallos habituales"]
    A --> I2["Frontera de esta hoja"]
    A --> I3["Migración futura a Robótica"]
    A --> I4["Métricas de trayectoria"]
    A --> I5["Evaluar más que ATE"]
    A --> I6["Diseño para la migración"]
```


### Fallos habituales

| Síntoma | Posibles causas |
|---|---|
| pérdida frecuente de tracking | blur, poca textura, exposición, pocos inliers, mala calibración |
| escala incorrecta | monocular sin referencia métrica, inicialización VI defectuosa |
| mapa doble tras loop | falso positivo, mala verificación geométrica, optimización inconsistente |
| deriva rápida | asociaciones pobres, baseline insuficiente, mala incertidumbre |
| VIO inestable | timestamps, extrínsecos cámara–IMU, biases, poca excitación |

### Frontera de esta hoja

La teoría general termina aquí. La implementación concreta continúa en [ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3). ORB-SLAM3 no repite BA, pose graph, relocalización ni preintegración: enlaza a estos apartados y explica **cómo los implementa**.

### Migración futura a Robótica

Cuando exista la wiki de Robótica:

1. copiar la hoja lógica `SLAM` sin reescribir;
2. conservar anclas;
3. actualizar las URLs de ORB-SLAM3 para apuntar al nuevo repositorio;
4. retirar las entradas SLAM del sidebar de Visión por Computador.

Este diseño evita modificar el contenido de ORB-SLAM3 al migrar.


### Métricas de trayectoria

Si $`T_i^{gt}`$` es ground truth y `$`T_i^{est}`$ estimación alineada, un error absoluto puede definirse mediante

```math
E_i=(T_i^{gt})^{-1}ST_i^{est},
```

con $`S`$` la alineación permitida por el protocolo. ATE suele resumir las traslaciones de `$`E_i`$` con RMSE. Para RPE se comparan movimientos relativos separados por un intervalo `$`\Delta`$.

El protocolo debe indicar si la alineación es $`SE(3)`$` o `$`Sim(3)`$; permitir escala en un método métrico puede ocultar un error real.

### Evaluar más que ATE

- porcentaje de frames con tracking;
- tiempo hasta inicialización;
- número de pérdidas y relocalizaciones;
- tamaño de mapa;
- coste por thread;
- error tras loops;
- consumo de memoria;
- sensibilidad a seed/orden cuando exista no determinismo.

### Diseño para la migración

Las páginas SLAM contienen teoría general y no dependen de rutas internas del repositorio OpenCV salvo enlaces de contexto. Esto permite copiar los cuatro `.md` a Robótica, actualizar el prefijo de URL y conservar anclas. ORB-SLAM3 apunta a anclas semánticas (`4-1-ba`, `5-loop`, `8-vio`...), por lo que no requiere reescritura.

---


## 📝 Mini resumen del apartado 11

- El apartado desarrolla **11. Fallos, diseño y migración futura** como bloque conceptual completo dentro de esta hoja.

---

## 🔗 Conexiones de la hoja

| Destino | Relación |
|---|---|
| [Reconstrucción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-reconstruccion) | Continuación o concepto directamente relacionado con esta hoja. |
| [ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3) | Continuación o concepto directamente relacionado con esta hoja. |
| [Proyecto Final](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final) | Continuación o concepto directamente relacionado con esta hoja. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Fuente canónica para álgebra, transformaciones y herramientas matemáticas generales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fuente canónica para detalles generales de Python, C++ y organización de código. |

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)  
[🌐 Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
