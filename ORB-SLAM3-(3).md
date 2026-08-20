<a id="inicio-orb-slam3-3"></a>

# ORB-SLAM3 (3)

> Continuación de la hoja **ORB-SLAM3**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a ORB-SLAM3-(2)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(2))
- [🏠 Primera página de ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)

## ➡️ Página siguiente

- [Ir a ORB-SLAM3-(4)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(4))

---

<a id="indice-3"></a>

## 📑 Índice de esta página

- [7. Optimizer](#7-optimizer)
- [8. BoW](#8-bow-loop)
- [9. LoopClosing](#9-loopclosing)

---

<a id="7-optimizer"></a>

# 7. Optimizer y Bundle Adjustment

`Optimizer` reúne problemas de optimización: pose-only, local/global BA, essential graph y variantes inertiales. ORB-SLAM3 incluye una versión modificada de g2o. La teoría numérica se referencia en [SLAM → Backend](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2)#4-backend); esta sección mapea residuales y variables a funciones concretas.

Al leer una optimización conviene identificar: vértices, aristas, información, robust kernel, criterio de outlier y qué variables quedan fijas. Después seguir cómo la solución vuelve a escribirse en Frames/KeyFrames/MapPoints.

### Bibliografía y enlaces de interés

- [Optimizer.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Optimizer.cc) — Implementación central de optimización.
- [g2o](https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/Thirdparty/g2o) — Versión incluida/modificada.

<a id="8-bow-loop"></a>

# 8. DBoW2, place recognition y candidatos

ORB-SLAM3 transforma descriptores ORB en una representación Bag of Words mediante un vocabulario precalculado. Esto permite recuperar keyframes visualmente similares de forma rápida. La teoría de BoW y loop closure está en [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2)#5-loop).

`KeyFrameDatabase` indexa keyframes por palabras; los candidatos se filtran utilizando puntuaciones y estructura de covisibilidad antes de verificación geométrica. El vocabulario `ORBvoc.txt` es grande y forma parte de la distribución oficial; no se copia a este repositorio.

### Implementación didáctica en C++

```cpp
std::cout << "Usar DBoW2 incluido en ORB-SLAM3 oficial" << std::endl;
```

El ejemplo no duplica la biblioteca; se compilará contra `third_party/ORB_SLAM3/Thirdparty/DBoW2` cuando se prepare la práctica completa.

### Código, imagen y vídeo

- [Directorio del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/ORB-SLAM3/examples/04_bow_y_place_recognition)

ORB-SLAM3 se estudia en C++ y el código de terceros **no se copia** dentro de este repositorio. Cuando se comenta una clase real se enlaza al repositorio oficial fijado en la revisión `4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4`.

<a id="9-loopclosing"></a>

# 9. LoopClosing, Sim(3), merge y corrección

`LoopClosing` gestiona detección y validación de loops y, en ORB-SLAM3, también merge entre mapas. En monocular pueden aparecer transformaciones Sim(3) para corregir escala; en configuraciones métricas se imponen restricciones correspondientes.

Después de aceptar un loop se corrigen keyframes/landmarks, se actualizan conexiones y se ejecuta optimización del grafo; en determinadas situaciones se lanza Global Bundle Adjustment. Los detalles matemáticos de pose graph se consultan en [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2)#4-2-grafos).

- [LoopClosing.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/LoopClosing.cc)
- [Sim3Solver.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Sim3Solver.cc)
- [KeyFrameDatabase.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/KeyFrameDatabase.cc)


### Optimización: motion-only, local y global

- **Motion-only:** optimiza pose del frame actual manteniendo mapa fijo; debe ser rápido.
- **Local BA:** optimiza keyframes/puntos de una vecindad y fija keyframes externos que conectan el problema.
- **Global BA:** considera una parte mucho mayor/todo el mapa y es más costoso.
- **Essential graph / pose graph:** corrige estructura a nivel de keyframes tras loop/merge sin mantener todas las observaciones en el problema.

Leer `Optimizer.cc` buscando estos cuatro patrones ayuda a no mezclar objetivos.

### DBoW2 en ORB-SLAM3

El vocabulario se construyó offline y define una jerarquía de palabras binarias. En ejecución, un conjunto de descriptores ORB se transforma en `BowVector` y `FeatureVector`. El primero sirve para scoring; el segundo conserva agrupación útil para acelerar matching restringido por nodos del vocabulario.

### Loop: estimación antes de corrección

Un candidato de base de datos no modifica mapa. Primero debe existir correspondencia geométrica suficiente y una transformación coherente. Solo entonces se fusionan duplicados, actualizan conexiones y ejecutan optimizaciones. Esta separación de **detección** y **acción** es una propiedad de seguridad algorítmica importante.

### Sim(3)

En monocular, la deriva de escala hace útil una transformación de similitud con rotación, traslación y escala. En configuraciones donde escala es observable, la lógica puede restringirse. La teoría matemática de Sim(3) debe mantenerse en el repositorio matemático cuando se amplíe; aquí se explica su papel dentro del loop/merge.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [ORB-SLAM3-(4) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(4))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(4))

---

[⬆️ Volver al índice de esta página](#indice-3)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)
