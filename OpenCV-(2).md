<a id="inicio-opencv-2"></a>

# OpenCV (2)

> Continuación de la hoja **OpenCV**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)
- [🏠 Primera página de OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)

## ➡️ Página siguiente

- [Ir a OpenCV-(3)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(3))

---

<a id="indice-2"></a>

## 📑 Índice de esta página

- [3. Procesamiento de imagen](#3-procesamiento)
- [3.1. Color e histogramas](#3-1-color)
- [3.2. Filtrado](#3-2-filtrado)
- [3.3. Bordes](#3-3-bordes)
- [3.4. Morfología](#3-4-morfologia)
- [3.5. Transformaciones](#3-5-transformaciones)

---

<a id="3-procesamiento"></a>

# 3. Procesamiento de imagen

El procesamiento clásico modifica o deriva representaciones para aumentar señal útil, reducir ruido o extraer estructuras. No existe un filtro universalmente “mejor”: la elección depende del modelo de ruido y de qué información debe preservarse.
### Bibliografía y enlaces de interés

- [OpenCV image processing](https://docs.opencv.org/4.x/d7/da8/tutorial_table_of_content_imgproc.html) — Tutoriales oficiales del módulo imgproc.
- [Digital Image Processing](https://www.pearson.com/en-us/subject-catalog/p/digital-image-processing/P200000003224) — Gonzalez & Woods: fundamentos de procesamiento digital.
- [Szeliski](https://szeliski.org/Book/) — Capítulos de filtrado, features y modelos de imagen.

<a id="3-1-color"></a>

## 3.1. Espacios de color e histogramas

OpenCV carga imágenes de color normalmente en orden BGR. RGB/BGR son adecuados para visualización, pero HSV/HLS separan parcialmente cromaticidad e intensidad y Lab aproxima una separación perceptual. Convertir de espacio de color no crea información nueva; cambia la representación para que una decisión sea más sencilla.

Un histograma estima la distribución de intensidades. La ecualización global redistribuye niveles y puede amplificar ruido; CLAHE limita el contraste local y suele ser más controlable. Para comparar imágenes, normalizar histograma y métrica es tan importante como la función elegida.

### Implementación mínima con la API

Python:

```python
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
clahe = cv2.createCLAHE(2.0,(8,8)).apply(gray)
```

C++:

```cpp
cv::cvtColor(img, hsv, cv::COLOR_BGR2HSV);
cv::createCLAHE(2.0,{8,8})->apply(gray, clahe);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/05_color_histogramas)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/05_color_histogramas/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/05_color_histogramas/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/05_color_histogramas/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="3-2-filtrado"></a>

## 3.2. Convolución, filtrado y ruido

La convolución lineal combina un vecindario con un kernel. Un Gaussian blur atenúa altas frecuencias y ruido aproximadamente gaussiano; el filtro de mediana es no lineal y destaca frente a ruido impulsivo; el bilateral intenta suavizar sin mezclar tanto a través de bordes, a costa de más cómputo.

El tamaño del kernel define una escala. Un kernel grande puede eliminar la estructura que después necesita un detector. Los bordes de la imagen requieren una política (`reflect`, `replicate`, etc.), por lo que dos implementaciones pueden diferir aunque usen el mismo kernel.

### Implementación mínima con la API

Python:

```python
gauss = cv2.GaussianBlur(img,(7,7),1.5)
median = cv2.medianBlur(img,7)
```

C++:

```cpp
cv::GaussianBlur(img, gauss, {7,7}, 1.5);
cv::medianBlur(img, median, 7);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/06_filtrado_convolucion)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/06_filtrado_convolucion/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/06_filtrado_convolucion/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/06_filtrado_convolucion/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="3-3-bordes"></a>

## 3.3. Gradientes y detección de bordes

Sobel y Scharr aproximan derivadas espaciales. El gradiente $\nabla I=(I_x,I_y)$ proporciona magnitud y orientación; Laplacian combina segundas derivadas y responde con fuerza a cambios rápidos, pero también al ruido. Canny encadena suavizado, gradiente, supresión de no máximos e histéresis, por eso sus dos umbrales no deben interpretarse como una simple binarización.

Para conservar signo y precisión se calculan derivadas en `CV_32F`/`CV_64F` antes de normalizar para visualización. Convertir directamente una derivada negativa a `uint8` destruye información.

### Implementación mínima con la API

Python:

```python
gx = cv2.Sobel(gray, cv2.CV_32F, 1, 0)
edges = cv2.Canny(gray,80,160)
```

C++:

```cpp
cv::Sobel(gray,gx,CV_32F,1,0);
cv::Canny(gray,edges,80,160);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/07_gradientes_bordes)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/07_gradientes_bordes/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/07_gradientes_bordes/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/07_gradientes_bordes/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="3-4-morfologia"></a>

## 3.4. Morfología matemática

Erosión y dilatación operan sobre la forma respecto a un elemento estructurante. Opening elimina componentes pequeñas o puentes estrechos; closing rellena huecos y discontinuidades pequeñas. El resultado depende de geometría, tamaño y número de iteraciones del kernel, por lo que deben elegirse en unidades relacionadas con el objeto esperado.

Aplicar morfología antes de medir contornos cambia el objeto medido. Debe justificarse como parte del modelo de ruido o de la definición operacional del objeto, no como un “arreglo visual”.

### Implementación mínima con la API

Python:

```python
opening = cv2.morphologyEx(mask, cv2.MORPH_OPEN, kernel)
```

C++:

```cpp
cv::morphologyEx(mask, opening, cv::MORPH_OPEN, kernel);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/08_morfologia)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/08_morfologia/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/08_morfologia/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/08_morfologia/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="3-5-transformaciones"></a>

## 3.5. Transformaciones geométricas

`resize`, `warpAffine`, `warpPerspective` y `remap` muestrean una señal discreta en nuevas coordenadas. Deben distinguirse la transformación geométrica y la interpolación usada para reconstruir intensidades. `INTER_NEAREST` conserva etiquetas discretas; bilinear/bicúbica son más apropiadas para imágenes continuas.

Una homografía relaciona planos proyectivos y también imágenes de una misma escena bajo ciertas condiciones. Su teoría se conecta con [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n), pero aquí se utiliza para rectificación, mosaicos y alineamiento visual.

### Implementación mínima con la API

Python:

```python
H = cv2.getPerspectiveTransform(src,dst)
out = cv2.warpPerspective(img,H,(w,h))
```

C++:

```cpp
cv::Mat H=cv::getPerspectiveTransform(src,dst);
cv::warpPerspective(img,out,H,img.size());
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/09_transformaciones_geometricas)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/09_transformaciones_geometricas/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.


### Profundización matemática del filtrado

Para una imagen discreta y un kernel $K$, una correlación 2D puede escribirse como

```math
J(u,v)=\sum_{i=-a}^{a}\sum_{j=-b}^{b}K(i,j)I(u+i,v+j).
```

La convolución invierte el kernel. Para kernels simétricos como Gaussian no cambia el resultado, pero para derivadas sí importa distinguir la convención. OpenCV documenta cada operador; no conviene asumir que todos los filtros implementan exactamente la misma convención de una derivación de libro.

#### Modelos de ruido y elección del filtro

| Ruido / problema | Herramienta inicial | Riesgo |
|---|---|---|
| ruido aproximadamente gaussiano | Gaussian blur | difumina bordes y textura |
| salt-and-pepper | mediana | elimina estructuras finas si el kernel crece |
| ruido con necesidad de preservar bordes | bilateral | coste y sensibilidad a parámetros de rango/espacio |
| iluminación lenta | estimación de fondo / normalización local | puede borrar gradientes reales |
| textura de alta frecuencia | filtrado dependiente del objetivo | “ruido” y “señal” pueden compartir frecuencia |

### Canny paso a paso

1. Suavizar para reducir derivadas espurias.
2. Calcular gradiente $G_x,G_y$.
3. Obtener magnitud $G=\sqrt{G_x^2+G_y^2}$ y orientación.
4. Suprimir respuestas que no sean máximos locales en la dirección del gradiente.
5. Aplicar dos umbrales: fuertes, débiles y descartados.
6. Mantener bordes débiles conectados a fuertes mediante histéresis.

Esto explica por qué un único “threshold de Canny” no existe y por qué el prefiltrado modifica la topología del borde.

### Transformaciones: forward vs inverse mapping

Al generar una imagen destino es habitual iterar sobre cada píxel destino, transformarlo hacia coordenadas de origen y **muestrear** allí. Esto evita huecos que aparecerían al “empujar” píxeles origen. `warpAffine`, `warpPerspective` y `remap` encapsulan esta operación. Las máscaras de etiquetas deben usar interpolación nearest; las imágenes fotométricas suelen usar bilinear/bicubic según el caso.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [OpenCV-(3) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(3))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(3))

---

[⬆️ Volver al índice de esta página](#indice-2)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)
