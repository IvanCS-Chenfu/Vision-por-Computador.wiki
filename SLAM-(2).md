<a id="inicio-slam-2"></a>

# SLAM (2)

> Continuación de la hoja **SLAM**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)
- [🏠 Primera página de SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)

## ➡️ Página siguiente

- [Ir a SLAM-(3)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3))

---

<a id="indice-2"></a>

## 📑 Índice de esta página

- [4. Backend](#4-backend)
- [4.1. BA](#4-1-ba)
- [4.2. Grafos](#4-2-grafos)
- [4.3. Robustez](#4-3-robustez)
- [5. Loop closure](#5-loop)

---

<a id="4-backend"></a>

# 4. Backend: optimización y consistencia global

El backend estima variables a partir de restricciones acumuladas. Los problemas son no lineales porque proyección y rotación lo son, por lo que se linealizan alrededor de una estimación y se resuelven iterativamente (Gauss–Newton, Levenberg–Marquardt u otras variantes).
### Bibliografía y enlaces de interés

- [Triggs et al. Bundle Adjustment](https://hal.inria.fr/inria-00548290/document) — Survey clásico de BA.
- [g2o](https://github.com/RainerKuemmerle/g2o) — Framework de optimización de grafos usado/modificado por ORB-SLAM.
- [Ceres Solver](http://ceres-solver.org/) — Referencia práctica de least squares no lineal.

<a id="4-1-ba"></a>

## 4.1. Bundle Adjustment

Bundle Adjustment optimiza simultáneamente poses de cámara y puntos 3D minimizando error de reproyección. Su estructura es dispersa: cada observación conecta una cámara y un landmark. El Schur complement permite eliminar eficientemente variables de puntos antes de resolver poses.

Se distingue BA global, local y motion-only. Un sistema en tiempo real usa ventanas/local BA con frecuencia y reserva optimizaciones más costosas para momentos concretos. Funciones robustas reducen la influencia de observaciones incorrectas, pero no sustituyen una buena asociación.

<a id="4-2-grafos"></a>

## 4.2. Pose graph y factor graph

En un pose graph los nodos son poses y las aristas restricciones relativas. Un factor graph generaliza la idea conectando variables con factores de medida. La estructura conceptual de grafos se desarrolla en [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos); aquí interesa cómo codifica dependencias de estimación.

Pose graph es especialmente útil para distribuir correcciones de loop closure a gran escala. BA conserva landmarks y reproyecciones, por lo que contiene más información pero es más costoso.

<a id="4-3-robustez"></a>

## 4.3. Robustez frente a outliers

Un residual grande puede proceder de ruido legítimo o de una correspondencia falsa. Las funciones robustas (Huber, Cauchy...) reducen peso de errores grandes; gating por chi-cuadrado o reproyección permite marcar observaciones. Muchos sistemas alternan optimización y eliminación/reclasificación de outliers.

El umbral debe corresponder a la incertidumbre del sensor. Un número arbitrario en píxeles puede funcionar en una resolución y fallar en otra.

<a id="5-loop"></a>

# 5. Place recognition y loop closure

Un loop closure detecta que una zona actual ya fue visitada y añade una restricción de largo alcance capaz de corregir deriva acumulada. El proceso tiene al menos dos etapas: **reconocimiento de lugar** (candidato) y **verificación geométrica** (consistencia).

Bag of Words cuantiza descriptores visuales en palabras y representa imágenes/keyframes mediante histogramas o estructuras de vocabulario. Los lugares perceptualmente parecidos causan aliasing; por eso una coincidencia BoW no debe cerrar el mapa sin estimar una transformación geométrica y comprobar inliers.

Los loops pueden introducir correcciones grandes, por lo que la arquitectura debe mantener coherentes mapa, keyframes, landmarks y tracking concurrente.
### Bibliografía y enlaces de interés

- [DBoW2](https://github.com/dorian3d/DBoW2) — Implementación de Bag of Binary Words.
- [Gálvez-López & Tardós 2012](https://ieeexplore.ieee.org/document/6202705) — Bag of Binary Words para place recognition.


### Residual de reproyección en Bundle Adjustment

Para landmark $X_j$ observado por cámara $i$:

```math
r_{ij}=u_{ij}-\pi(T_{cw,i}X_j).
```

La matriz jacobiana tiene bloques no nulos solo para la cámara y punto implicados, generando un sistema disperso. El Schur complement explota esta estructura para eliminar landmarks y resolver primero sobre variables de cámara.

### Residual de pose graph

Una forma habitual de residual para una medida relativa $Z_{ij}$ es

```math
r_{ij}=\mathrm{Log}\left(Z_{ij}^{-1}T_i^{-1}T_j\right),
```

expresado en el espacio tangente de $SE(3)$ o $Sim(3)$. La teoría de grupos se mantiene en la wiki matemática; aquí interesa que el residual compare una transformación predicha por dos nodos con la medida de la arista.

### Robust loss

En vez de minimizar directamente $s=\|r\|^2$, se minimiza $\rho(s)$. Huber es cuadrática cerca de cero y aproximadamente lineal para errores grandes. Esto limita la influencia de outliers, pero si la mayoría de asociaciones son falsas la solución seguirá siendo incorrecta.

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

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [SLAM-(3) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3))

---

[⬆️ Volver al índice de esta página](#indice-2)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)
