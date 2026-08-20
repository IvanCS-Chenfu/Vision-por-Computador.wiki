<a id="inicio-opencv-5"></a>

# OpenCV (5)

> Continuación de la hoja **OpenCV**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a OpenCV-(4)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4))
- [🏠 Primera página de OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)

---

<a id="indice-5"></a>

## 📑 Índice de esta página

- [6. Geometría multivista](#6-multivista)
- [6.1. Epipolar](#6-1-epipolar)
- [6.2. Estéreo](#6-2-estereo)
- [6.3. Triangulación](#6-3-triangulacion)
- [6.4. Puente a SLAM](#6-4-vo)
- [7. Ingeniería](#7-ingenieria)

---

<a id="6-multivista"></a>

# 6. Geometría multivista y reconstrucción

Cuando una misma escena se observa desde varias poses, las correspondencias contienen información sobre movimiento y estructura. La geometría multivista permite descartar asociaciones imposibles, estimar movimiento relativo y reconstruir profundidad. Es el puente natural entre OpenCV, Open3D y SLAM.
### Bibliografía y enlaces de interés

- [Multiple View Geometry](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia fundamental para F, E, triangulación y reconstrucción.
- [OpenCV epipolar geometry](https://docs.opencv.org/4.x/da/de9/tutorial_py_epipolar_geometry.html) — Ejemplo oficial de matriz fundamental.
- [OpenCV stereo](https://docs.opencv.org/4.x/dd/d53/tutorial_py_depthmap.html) — Disparidad y profundidad estéreo.

<a id="6-1-epipolar"></a>

## 6.1. Geometría epipolar: F y E

Para dos vistas, el punto de una imagen restringe su correspondencia a una línea epipolar en la otra. En píxeles, la matriz fundamental cumple

```math
\mathbf x_2^T\mathbf F\mathbf x_1=0.
```

Si las cámaras están calibradas, coordenadas normalizadas se relacionan mediante la matriz esencial $E=[t]_{\times}R$. `findFundamentalMat` y `findEssentialMat` suelen combinar estimación con RANSAC. El error algebraico de la ecuación no tiene interpretación geométrica directa; para validar correspondencias se prefieren distancias epipolares apropiadas.

La escala de la traslación recuperada desde E es indeterminada en monocular: dos vistas calibradas proporcionan dirección de traslación, no escala métrica absoluta.

### Implementación mínima con la API

Python:

```python
F,mask=cv2.findFundamentalMat(p1,p2,cv2.FM_RANSAC,1.0,0.999)
```

C++:

```cpp
cv::Mat F=cv::findFundamentalMat(p1,p2,cv::FM_RANSAC,1.0,0.999,mask);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/18_geometria_epipolar)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/18_geometria_epipolar/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/18_geometria_epipolar/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/18_geometria_epipolar/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="6-2-estereo"></a>

## 6.2. Estéreo, rectificación y disparidad

En un par estéreo calibrado se rectifican imágenes para que puntos correspondientes aparezcan aproximadamente en la misma fila. La búsqueda 2D se reduce a una búsqueda 1D y la disparidad $d=u_L-u_R$ se relaciona con la profundidad ideal mediante $Z=fB/d$.

StereoBM es simple y rápido; StereoSGBM agrega un coste semiglobal más robusto. `numDisparities` debe ser múltiplo de 16; `blockSize`, regularización, uniqueness y filtros de speckles condicionan zonas sin textura, discontinuidades y oclusiones. Las disparidades inválidas no deben convertirse a profundidad como si fueran medidas.

### Implementación mínima con la API

Python:

```python
disp=stereo.compute(left,right).astype(np.float32)/16.0
```

C++:

```cpp
stereo->compute(left,right,disp16);
disp16.convertTo(disp,CV_32F,1.0/16.0);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/19_estereo)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/19_estereo/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="6-3-triangulacion"></a>

## 6.3. Profundidad y triangulación

Triangular busca el punto 3D que explica dos o más observaciones. En presencia de ruido los rayos no se cortan exactamente; métodos lineales generan una inicialización y después puede refinarse minimizando error de reproyección. `triangulatePoints` devuelve coordenadas homogéneas que deben normalizarse.

Una triangulación geométricamente válida exige profundidad positiva en las cámaras (cheirality), paralaje suficiente y error de reproyección bajo. Puntos casi en el infinito o cámaras con baseline muy pequeño producen profundidad extremadamente incierta.

### Implementación mínima con la API

Python:

```python
Xh=cv2.triangulatePoints(P1,P2,x1,x2)
X=(Xh[:3]/Xh[3]).T
```

C++:

```cpp
cv::triangulatePoints(P1,P2,x1,x2,Xh);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/20_triangulacion)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/20_triangulacion/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/20_triangulacion/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/20_triangulacion/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="6-4-vo"></a>

## 6.4. Puente a odometría visual y SLAM

Una odometría visual mínima encadena: detectar/seguir features → asociar → verificar geometría → estimar movimiento → integrar poses. Esto acumula deriva porque cada paso utiliza información local. SLAM añade mapa, optimización global, relocalización y cierres de bucle.

Esta página **no vuelve a explicar SLAM**. Continúa en la hoja independiente [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM), diseñada para poder migrarse en el futuro al repositorio de Robótica sin modificar ORB-SLAM3.

### Implementación mínima con la API

Python:

```python
print("features -> asociaciones -> pose -> integración")
```

C++:

```cpp
std::cout << "features -> asociaciones -> pose -> integración\n";
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/21_puente_odometria_visual)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/21_puente_odometria_visual/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/21_puente_odometria_visual/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/21_puente_odometria_visual/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="7-ingenieria"></a>

# 7. Ingeniería de una tubería de percepción

Un sistema reproducible separa **datos**, **configuración**, **algoritmo**, **evaluación** y **visualización**. Las imágenes de la wiki deben poder regenerarse a partir de ejemplos versionados; los datasets grandes se descargan por script y no se almacenan en Git.

### Checklist práctica

- Definir formato y unidades de entrada.
- Registrar intrínsecos y timestamps cuando afectan al resultado.
- Evitar parámetros mágicos sin explicar su escala.
- Guardar métricas además de una captura visual.
- Mantener versión Python y C++ conceptualmente equivalentes en OpenCV.
- Para datos 3D continuar en [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D).
- Para localización/mapa continuar en [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM).

### Conexiones

```mermaid
flowchart LR
A[OpenCV] --> B[Open3D]
A --> C[SLAM]
C --> D[ORB-SLAM3]
```


### Relación entre matriz fundamental y esencial

Con cámaras calibradas, si $x_1,x_2$ son píxeles y $\hat x_i=K_i^{-1}x_i$ coordenadas normalizadas:

```math
\hat x_2^T E\hat x_1=0,
\qquad
F=K_2^{-T}EK_1^{-1}.
```

La esencial tiene una estructura algebraica restringida asociada a una rotación y una dirección de traslación. Descomponer $E$ produce varias soluciones candidatas; la condición de cheirality selecciona la que sitúa puntos delante de ambas cámaras.

### Error epipolar y Sampson

La cantidad $x_2^TFx_1$ es algebraica y depende de escala de $F$. Para estimación robusta se utilizan aproximaciones geométricas como Sampson, que normalizan por gradientes de la restricción. Esto explica por qué comparar directamente valores algebraicos entre calibraciones distintas es poco informativo.

### Incertidumbre de profundidad estéreo

Con $Z=fB/d$, una pequeña incertidumbre de disparidad $\sigma_d$ se propaga aproximadamente como

```math
\sigma_Z \approx \left|\frac{\partial Z}{\partial d}\right|\sigma_d
=\frac{fB}{d^2}\sigma_d.
```

La incertidumbre crece cuadráticamente al disminuir disparidad: los objetos lejanos tienen profundidad mucho menos precisa. Un mapa de profundidad debe acompañarse de máscara de validez y, cuando sea posible, confianza.

### Triangulación y paralaje

La triangulación mejora cuando los rayos forman un ángulo apreciable. Un punto observado con casi la misma dirección en ambas cámaras tiene alta incertidumbre longitudinal. En Structure from Motion y SLAM se retrasan o descartan triangulaciones con poco paralaje.

### De reconstrucción dispersa a Open3D

OpenCV produce poses, profundidades o puntos triangulados; Open3D toma geometría 3D y permite filtrarla, registrarla e integrarla. No existe una frontera rígida, pero esta separación mantiene cada hoja centrada:

```text
OpenCV: imagen → correspondencias → geometría / depth
Open3D: puntos/depth + poses → registro → fusión → superficie
SLAM: observaciones → poses + mapa consistente en el tiempo
```

---

## ⬅️ Volver a las páginas anteriores

- [🏠 Volver a OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)

[⬆️ Volver al índice de esta página](#indice-5)
