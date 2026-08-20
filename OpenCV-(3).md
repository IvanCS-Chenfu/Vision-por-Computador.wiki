<a id="inicio-opencv-3"></a>

# OpenCV (3)

> Continuación de la hoja **OpenCV**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a OpenCV-(2)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(2))
- [🏠 Primera página de OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)

## ➡️ Página siguiente

- [Ir a OpenCV-(4)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4))

---

<a id="indice-3"></a>

## 📑 Índice de esta página

- [4. Segmentación, regiones y formas](#4-segmentacion)
- [4.1. Umbralización](#4-1-umbral)
- [4.2. Contornos](#4-2-contornos)
- [4.3. Hough](#4-3-hough)
- [4.4. Descriptores de región](#4-4-descriptores)

---

<a id="4-segmentacion"></a>

# 4. Segmentación, regiones y formas

Segmentar es asignar píxeles a regiones u objetos según un criterio. En visión clásica, el criterio suele surgir de intensidad, color, conectividad, gradiente o geometría. La calidad debe evaluarse respecto al objetivo de la aplicación; una máscara visualmente limpia puede haber eliminado detalles necesarios.
### Bibliografía y enlaces de interés

- [OpenCV thresholding](https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html) — Umbralización global, adaptativa y Otsu.
- [OpenCV contours](https://docs.opencv.org/4.x/d4/d73/tutorial_py_contours_begin.html) — Contornos y jerarquías.
- [OpenCV Hough](https://docs.opencv.org/4.x/d6/d10/tutorial_py_houghlines.html) — Transformada de Hough para líneas.

<a id="4-1-umbral"></a>

## 4.1. Umbralización global, adaptativa y Otsu

Un umbral global separa clases por intensidad; funciona cuando iluminación y distribución son suficientemente homogéneas. Otsu selecciona automáticamente un umbral maximizando separación entre dos clases en el histograma, pero no convierte un problema multimodal arbitrario en uno binario. La umbralización adaptativa calcula decisiones locales y tolera mejor gradientes de iluminación, a costa de parámetros de ventana y offset.

Antes de ajustar el umbral, conviene revisar espacio de color, ruido y dinámica. A menudo segmentar el canal adecuado es más robusto que complicar la regla.

### Implementación mínima con la API

Python:

```python
_, mask = cv2.threshold(gray,0,255,cv2.THRESH_BINARY+cv2.THRESH_OTSU)
```

C++:

```cpp
cv::threshold(gray,mask,0,255,cv::THRESH_BINARY|cv::THRESH_OTSU);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/10_segmentacion)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/10_segmentacion/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/10_segmentacion/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/10_segmentacion/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="4-2-contornos"></a>

## 4.2. Componentes conectadas, contornos y momentos

Las componentes conectadas responden “qué píxeles forman la misma región”; los contornos describen su frontera. `findContours` modifica la forma de representar la frontera según el modo de recuperación y aproximación. `RETR_EXTERNAL` descarta agujeros; `RETR_TREE` conserva jerarquía.

Área, perímetro, bounding boxes, convex hull y momentos permiten construir descriptores. A partir de momentos se obtiene centroide y, con invariantes apropiados, características menos sensibles a ciertas transformaciones. Debe evitarse comparar descriptores sin normalizar escala cuando la escala cambia.

### Implementación mínima con la API

Python:

```python
contours,_ = cv2.findContours(mask,cv2.RETR_EXTERNAL,cv2.CHAIN_APPROX_SIMPLE)
```

C++:

```cpp
cv::findContours(mask,contours,cv::RETR_EXTERNAL,cv::CHAIN_APPROX_SIMPLE);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/11_contornos_componentes)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/11_contornos_componentes/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/11_contornos_componentes/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/11_contornos_componentes/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="4-3-hough"></a>

## 4.3. Transformada de Hough

Hough transforma una búsqueda geométrica en acumulación de evidencia en un espacio de parámetros. Para líneas, la forma normal $\rho=x\cos\theta+y\sin\theta$ evita la singularidad de la pendiente. Hough probabilística devuelve segmentos y suele ser más práctica.

La resolución del acumulador y los umbrales controlan precisión, duplicados y coste. Como Hough trabaja sobre evidencia de borde, cambiar Canny cambia radicalmente el resultado; ambos pasos deben evaluarse como una cadena.

### Implementación mínima con la API

Python:

```python
lines = cv2.HoughLinesP(edges,1,np.pi/180,80,minLineLength=50,maxLineGap=10)
```

C++:

```cpp
cv::HoughLinesP(edges,lines,1,CV_PI/180,80,50,10);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/12_hough)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/12_hough/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/12_hough/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/12_hough/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="4-4-descriptores"></a>

## 4.4. Qué significa representar y describir una región

Un descriptor comprime información relevante para comparar, clasificar o estimar geometría. Para regiones pueden usarse forma, color, textura o combinaciones. La elección debe responder a las invariancias necesarias: traslación, rotación, escala, iluminación, deformación.

La antigua hoja “Representación y Descripción” queda absorbida aquí para evitar una separación artificial entre segmentar y medir. Los algoritmos de características locales (SIFT, ORB...) se desarrollan en el siguiente bloque porque describen vecindarios alrededor de keypoints, no regiones segmentadas completas.

### Errores comunes

| Error | Consecuencia | Corrección |
|---|---|---|
| Medir antes de limpiar una máscara ruidosa | miles de componentes falsas | justificar filtrado/morfología antes de medir |
| Confundir contorno con región | área o jerarquía incorrectas | decidir si interesa interior, frontera o ambos |
| Ajustar umbrales a una sola imagen | fragilidad | validar con cambios de iluminación y escala |


### Segmentación más allá de un umbral

La segmentación clásica también incluye métodos que utilizan topología o modelos de apariencia. Dos herramientas útiles son:

- **Watershed:** interpreta una imagen (normalmente un gradiente) como relieve y expande marcadores. Es potente para separar objetos tocándose, pero los marcadores determinan el resultado.
- **GrabCut:** alterna modelos de color de foreground/background con optimización de corte de grafo. Es útil cuando existe una inicialización aproximada mediante rectángulo o máscara.

No se elevan a apartados principales porque la progresión central de esta hoja prioriza las técnicas que reutilizaremos directamente en percepción robótica; cuando se prepare un ejemplo específico pueden añadirse como subapartados 4.x sin cambiar la arquitectura.

### Componentes conectadas: conectividad 4 y 8

En una imagen binaria, la definición de vecino cambia la topología. Con conectividad 4 solo cuentan arriba/abajo/izquierda/derecha; con 8 también diagonales. Dos píxeles tocándose por una esquina pueden ser un objeto o dos según esta elección. Antes de medir número de objetos debe documentarse la conectividad.

### Momentos e invariancia

Los momentos geométricos discretos se definen como

```math
m_{pq}=\sum_u\sum_v u^p v^q I(u,v).
```

Para una máscara binaria, $m_{00}$ se relaciona con el área y $(m_{10}/m_{00},m_{01}/m_{00})$ con el centroide. Momentos centrales eliminan traslación; normalizaciones posteriores permiten construir invariantes como los de Hu. “Invariante” siempre significa respecto a un conjunto concreto de transformaciones y bajo hipótesis; no equivale a “descriptor perfecto”.

### Pipeline de formas reproducible

```text
imagen
  ↓
espacio de color / filtrado
  ↓
máscara
  ↓
morfología justificada
  ↓
componentes / contornos
  ↓
descriptores geométricos
  ↓
criterio de decisión + métrica
```

Cada flecha debe poder inspeccionarse visualmente para localizar dónde nace un error.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [OpenCV-(4) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4))

---

[⬆️ Volver al índice de esta página](#indice-3)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV)
