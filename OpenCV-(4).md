<a id="inicio-opencv-4"></a>

# OpenCV (4)

> Continuación de la hoja **OpenCV**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a OpenCV-(3)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(3))
- [🏠 Primera página de OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)

## ➡️ Página siguiente

- [Ir a OpenCV-(5)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(5))

---

<a id="indice-4"></a>

## 📑 Índice de esta página

- [5. Características locales](#5-caracteristicas)
- [5.1. Esquinas](#5-1-esquinas)
- [5.2. FAST](#5-2-fast)
- [5.3. SIFT](#5-3-sift)
- [5.4. ORB](#5-4-orb)
- [5.5. Matching/RANSAC](#5-5-matching)
- [5.6. Flujo óptico](#5-6-flujo)

---

<a id="5-caracteristicas"></a>

# 5. Características locales y seguimiento

Una característica local combina un **detector** (dónde mirar) y, cuando corresponde, un **descriptor** (cómo representar el vecindario). Para asociación entre imágenes interesan repetibilidad, distintividad, invariancia y coste. ORB-SLAM3 depende fuertemente de este bloque, especialmente ORB y matching.
### Bibliografía y enlaces de interés

- [Harris & Stephens 1988](https://www.bmva-archive.org.uk/bmvc/1988/avc-88-023.pdf) — Detector de esquinas clásico.
- [SIFT — Lowe 2004](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf) — Detector/descriptor invariante a escala.
- [ORB — Rublee et al. 2011](https://ieeexplore.ieee.org/document/6126544) — FAST orientado + BRIEF rotado y selección de pares.
- [Lucas-Kanade](https://idl.uw.edu/living-papers-paper/lucas-kanade/) — Fundamentos del flujo óptico local.

<a id="5-1-esquinas"></a>

## 5.1. Harris y Shi-Tomasi

Una esquina produce cambios de intensidad en dos direcciones. Harris construye la matriz de segundo momento a partir de gradientes locales y usa una respuesta basada en sus autovalores. Shi-Tomasi selecciona directamente el menor autovalor, criterio utilizado por `goodFeaturesToTrack`.

La ventana espacial, suavizado y distancia mínima entre detecciones definen qué escala de estructura se detecta. Estos puntos son especialmente útiles para seguimiento KLT cuando no se necesita descriptor explícito.

### Implementación mínima con la API

Python:

```python
pts = cv2.goodFeaturesToTrack(gray,300,0.01,8,useHarrisDetector=True)
```

C++:

```cpp
cv::goodFeaturesToTrack(gray,pts,300,0.01,8,cv::noArray(),3,true);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/13_esquinas)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/13_esquinas/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/13_esquinas/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/13_esquinas/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="5-2-fast"></a>

## 5.2. FAST

FAST clasifica un píxel examinando un círculo de vecinos y buscando un arco contiguo claramente más claro u oscuro que el centro. Es extremadamente rápido y por ello útil en sistemas en tiempo real, pero el detector básico no proporciona orientación ni descriptor.

ORB parte de FAST, distribuye puntos por una pirámide de escala y aplica mecanismos adicionales para orientación y calidad. Por eso “usar FAST” y “usar ORB” no son equivalentes aunque compartan detector base.

<a id="5-3-sift"></a>

## 5.3. SIFT

SIFT busca extremos en espacio de escala mediante Difference of Gaussians, refina localización, asigna orientación dominante y construye un descriptor de histogramas de gradiente. Su fortaleza es la robustez ante escala y rotación; su descriptor flotante se compara típicamente con distancia L2.

El `contrastThreshold`, `edgeThreshold`, número de capas y sigma influyen en cantidad y estabilidad de puntos. Para matching se combina habitualmente con k-NN y ratio test de Lowe, seguido de verificación geométrica.

### Implementación mínima con la API

Python:

```python
sift = cv2.SIFT_create()
kp, des = sift.detectAndCompute(gray,None)
```

C++:

```cpp
auto sift=cv::SIFT::create();
sift->detectAndCompute(gray,cv::noArray(),kp,des);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/14_sift)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/14_sift/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/14_sift/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/14_sift/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="5-4-orb"></a>

## 5.4. ORB

ORB (Oriented FAST and Rotated BRIEF) busca una alternativa binaria, rápida y libre de las antiguas restricciones de SIFT/SURF. FAST detecta; una medida tipo Harris ayuda a ordenar; la pirámide aporta escala; el centroide de intensidad estima orientación; BRIEF rotado produce un descriptor binario. La distancia natural es Hamming.

En ORB-SLAM3, ORB no es un detalle intercambiable: distribución de features, pirámides, orientación, vocabulary y asociaciones están diseñadas alrededor de descriptores binarios. Por eso este apartado es un requisito directo para estudiar su frontend.

### Implementación mínima con la API

Python:

```python
orb=cv2.ORB_create(nfeatures=1000,nlevels=8)
kp,des=orb.detectAndCompute(gray,None)
```

C++:

```cpp
auto orb=cv::ORB::create(1000,1.2f,8);
orb->detectAndCompute(gray,cv::noArray(),kp,des);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/15_orb)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/15_orb/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/15_orb/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/15_orb/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="5-5-matching"></a>

## 5.5. Matching, ratio test, RANSAC y homografía

Matching produce **candidatos**, no correspondencias verdaderas. Para descriptores binarios se usa Hamming; para SIFT, L2. Cross-check exige consistencia mutua; k-NN + ratio test rechaza descriptores ambiguos. Aun así quedan outliers, por lo que la geometría debe verificarse.

RANSAC repite hipótesis sobre subconjuntos mínimos, mide consenso y devuelve un modelo robusto si la tasa de inliers es suficiente. El umbral debe estar expresado en las unidades del error (píxeles, distancia normalizada, etc.). Una homografía es adecuada para escenas planas o rotación pura, pero no debe usarse como modelo universal de dos vistas 3D.

### Implementación mínima con la API

Python:

```python
matches = bf.knnMatch(d1,d2,k=2)
H,mask=cv2.findHomography(p1,p2,cv2.RANSAC,3.0)
```

C++:

```cpp
bf.knnMatch(d1,d2,knn,2);
cv::Mat H=cv::findHomography(p1,p2,cv::RANSAC,3.0,mask);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/16_matching_homografia)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/16_matching_homografia/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/16_matching_homografia/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/16_matching_homografia/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="5-6-flujo"></a>

## 5.6. Flujo óptico

El flujo óptico estima movimiento aparente de intensidad entre frames. Lucas–Kanade asume constancia de brillo y movimiento aproximadamente constante dentro de una ventana; una pirámide permite capturar desplazamientos mayores. KLT combina buenas esquinas con Lucas–Kanade y es una base clásica de tracking.

Un track debe validarse: estado de la optimización, error, desplazamiento razonable y, cuando sea posible, comprobación forward-backward. En sistemas reales también hay que manejar puntos que salen del frame y regenerar features.

### Implementación mínima con la API

Python:

```python
next_pts,status,err=cv2.calcOpticalFlowPyrLK(prev,cur,pts,None)
```

C++:

```cpp
cv::calcOpticalFlowPyrLK(prev,cur,pts,next,status,err);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/17_flujo_optico)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/17_flujo_optico/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/17_flujo_optico/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/17_flujo_optico/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.


### Harris desde la matriz de segundo momento

Para un desplazamiento pequeño $(\Delta u,\Delta v)$, el cambio de intensidad local puede aproximarse con gradientes. La energía conduce a

```math
\mathbf M=\sum_{(u,v)\in W}w(u,v)
\begin{bmatrix}
I_x^2 & I_xI_y\\
I_xI_y & I_y^2
\end{bmatrix}.
```

- dos autovalores pequeños → región plana;
- uno grande y otro pequeño → borde;
- ambos grandes → esquina.

Harris usa $R=\det(M)-k\,\mathrm{trace}(M)^2$; Shi–Tomasi usa $\min(\lambda_1,\lambda_2)$. La intuición es más importante que memorizar la fórmula: buscamos vecindarios que no puedan desplazarse en ninguna dirección sin cambiar intensidades.

### SIFT: por qué aparece un espacio de escala

Detectar a una sola resolución hace que una estructura deje de existir al acercarnos/alejarnos. SIFT busca extremos de Difference of Gaussians entre niveles de una pirámide. Después descarta puntos de bajo contraste o con respuesta tipo borde, asigna orientación y forma un descriptor de histogramas de gradiente espacialmente agrupados.

El ratio test compara $d_1/d_2$ entre el mejor y segundo mejor vecino: un descriptor cuya mejor opción apenas mejora la segunda es ambiguo. El umbral no es una probabilidad; debe validarse con la escena y el descriptor.

### ORB: detalle del descriptor binario

BRIEF compara intensidades de pares de posiciones alrededor del keypoint. Cada comparación produce un bit. ORB orienta el patrón según el keypoint y selecciona pares con buena varianza y baja correlación, generando un descriptor compacto que se compara con Hamming (número de bits diferentes).

#### Hamming frente a L2

| Descriptor | Tipo | Distancia habitual |
|---|---|---|
| SIFT | vector flotante | L2 |
| ORB/BRIEF | bits empaquetados | Hamming |

Usar L2 sobre ORB no respeta su significado; usar Hamming sobre SIFT tampoco.

### RANSAC y número de iteraciones

Si la probabilidad de que una correspondencia sea inlier es $w$ y el modelo necesita $s$ muestras mínimas, la probabilidad de que una muestra completa sea buena es $w^s$. Para alcanzar probabilidad $p$ de haber probado al menos una muestra buena puede estimarse

```math
N=\frac{\log(1-p)}{\log(1-w^s)}.
```

Esto muestra por qué una tasa de outliers grande dispara el coste y por qué mejorar matching antes de RANSAC importa.

### Restricción de flujo óptico

Bajo constancia de brillo $I(x,y,t)=I(x+dx,y+dy,t+dt)$, linealizando:

```math
I_xu+I_yv+I_t=0.
```

Una ecuación no determina dos componentes de velocidad: Lucas–Kanade supone movimiento común en un vecindario y resuelve por mínimos cuadrados. En bordes aparece el aperture problem; las esquinas son más observables.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [OpenCV-(5) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(5))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(5))

---

[⬆️ Volver al índice de esta página](#indice-4)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)
