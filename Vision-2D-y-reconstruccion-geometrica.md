# 📷 Visión 2D y reconstrucción geométrica

> De píxeles a geometría 3D: representación de imágenes, procesamiento clásico con OpenCV, características, correspondencias y estéreo.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Inicial → intermedio/avanzado |
| Requisitos | Python y C++ básicos; vectores, matrices y geometría elemental; [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) y [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) |
| Resultado | Segmentar imágenes, calibrar cámaras, verificar correspondencias y estimar profundidad estéreo |
| Herramienta | OpenCV; los códigos completos se desarrollarán tras aceptar esta versión |

## 🧭 Antes de leer

Una imagen es una matriz de muestras, no una copia directa de la escena. La cámara transforma puntos tridimensionales en píxeles; los algoritmos de visión procesan esos píxeles para formular hipótesis sobre regiones, puntos o profundidad. Esta hoja mantiene separados esos niveles: **dato de imagen**, **modelo geométrico**, **salida algorítmica** y **estimación física**.

Para procesar las nubes que produce el estéreo, continúa con [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D). La detección semántica aprendida se trata en [Detección visual con YOLO](Deteccion-visual-con-YOLO); la estimación de movimiento entre cuadros, en [SLAM visual con ORB-SLAM3](SLAM-visual-con-ORB-SLAM3).

## 📑 Índice maestro

- [1. Imagen digital y modelo de cámara](#1-imagen-digital-y-modelo-de-camara)

  - [1.1. Representación de imágenes y color](#1-1-representacion-de-imagenes-y-color)

  - [1.2. Proyección y calibración de cámara](#1-2-proyeccion-y-calibracion-de-camara)

- [2. Procesamiento y segmentación clásica](#2-procesamiento-y-segmentacion-clasica)

  - [2.1. Filtrado, bordes y morfología](#2-1-filtrado-bordes-y-morfologia)

  - [2.2. Umbralización, segmentación y contornos](#2-2-umbralizacion-segmentacion-y-contornos)

- [3. Características locales y correspondencias](#3-caracteristicas-locales-y-correspondencias)

  - [3.1. Esquinas, keypoints y descriptores](#3-1-esquinas-keypoints-y-descriptores)

  - [3.2. Matching y verificación geométrica](#3-2-matching-y-verificacion-geometrica)

- [4. Geometría multivista y estéreo](#4-geometria-multivista-y-estereo)

  - [4.1. Geometría epipolar y rectificación](#4-1-geometria-epipolar-y-rectificacion)

  - [4.2. Disparidad, profundidad y nube inicial](#4-2-disparidad-profundidad-y-nube-inicial)

- [5. Trabajo Final](#5-trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["1. Imagen y cámara"] --> B["2. Procesamiento y segmentación"]
    A --> C["3. Características y correspondencias"]
    B --> C
    C --> D["4. Geometría estéreo"]
    A --> D
    D --> E["Profundidad y nube inicial"]
    E --> F["Nubes de puntos con Open3D"]
    click A "#1-imagen-digital-y-modelo-de-camara" "Imagen y cámara"
    click B "#2-procesamiento-y-segmentacion-clasica" "Procesamiento"
    click C "#3-caracteristicas-locales-y-correspondencias" "Características"
    click D "#4-geometria-multivista-y-estereo" "Estéreo"
```

<a id="1-imagen-digital-y-modelo-de-camara"></a>
## 1. Imagen digital y modelo de cámara

Una imagen codifica mediciones en una rejilla. La cámara agrega una relación geométrica entre la escena y esa rejilla.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["1.1 Representación y color"] --> B["1.2 Proyección y calibración"]
    click A "#1-1-representacion-de-imagenes-y-color" "Representación"
    click B "#1-2-proyeccion-y-calibracion-de-camara" "Calibración"
```

<a id="1-1-representacion-de-imagenes-y-color"></a>
### 1.1. Representación de imágenes y color

Una imagen discreta puede entenderse como una función $I(u,v)$ muestreada en coordenadas enteras de columna y fila. La **resolución** indica cuántas muestras hay; la **profundidad** especifica cuántos códigos representa cada canal. Con $b$ bits hay $2^b$ códigos posibles, aunque eso no significa que el sensor mida cada tono con igual precisión: intervienen ruido, exposición y conversión electrónica.

Una imagen en gris suele tener un canal de intensidad; una imagen a color almacena varios canales. En OpenCV, `imread` entrega normalmente imágenes a color en orden BGR. Confundir BGR y RGB no altera los números, pero sí la interpretación y los colores al visualizar. HSV separa matiz, saturación e intensidad de manera útil para ciertos umbrales de color; no elimina problemas de sombras, reflejos ni cambios de iluminación.

```python
imagen = cv2.imread("escena.png")
gris = cv2.cvtColor(imagen, cv2.COLOR_BGR2GRAY)
```

En un programa real se comprueba que la lectura no haya fallado antes de convertir. Reescalar una imagen también transforma sus coordenadas: las cajas, keypoints e intrínsecos asociados deben actualizarse si se requiere mantener correspondencia geométrica.

**Resumen.** Revisar dimensiones, canales, rango, tipo y convención de color evita errores que después parecen fallos del algoritmo.

> **Imagen principal — TODO:** ilustrar una imagen ampliada como matriz, sus canales BGR, gris y HSV; explicará píxel, canal y espacio de color.
>
> **Vídeo — TODO:** mostrar en Python y C++ lectura, dimensiones y conversión, incluyendo el diagnóstico de archivo no leído; enseñará a detectar problemas de entrada.
>
> **Código principal — TODO:** preparar ejemplos completos paralelos para inspección, conversión y visualización, con manejo explícito de errores.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Mostrar BGR como RGB | Convertir explícitamente a la convención esperada. |
| Creer que más resolución garantiza mejor imagen | Revisar óptica, enfoque, ruido y muestreo. |
| Reescalar y reutilizar las mismas coordenadas | Transformar puntos, cajas e intrínsecos junto con la imagen. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Proyección y calibración](#1-2-proyeccion-y-calibracion-de-camara) | Define el significado geométrico de los píxeles. |
| [Umbralización](#2-2-umbralizacion-segmentacion-y-contornos) | Usa intensidad o color para construir máscaras. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV Image Codecs](https://docs.opencv.org/4.x/d4/da8/group__imgcodecs.html) | Lectura de imágenes y funciones de codificación. |

<a id="1-2-proyeccion-y-calibracion-de-camara"></a>
### 1.2. Proyección y calibración de cámara

En el modelo pinhole, los rayos que pasan por el centro óptico se proyectan sobre un plano. Un punto en coordenadas de cámara $(X_c,Y_c,Z_c)$ se transforma aproximadamente en píxel mediante $u=f_xX_c/Z_c+c_x$ y $v=f_yY_c/Z_c+c_y$. La división por profundidad explica la perspectiva: objetos lejanos ocupan menos píxeles.

Los parámetros intrínsecos $f_x,f_y,c_x,c_y$ describen escala focal en píxeles y punto principal. La pose extrínseca $(R,t)$ transforma coordenadas entre el mundo y la cámara; hay que declarar su sentido, por ejemplo $P_c=RP_w+t$. Las lentes reales deforman la imagen; modelos radiales y tangenciales representan esa distorsión.

La calibración estima estos parámetros observando un patrón de geometría conocida en varias imágenes. Cada esquina del patrón aporta una correspondencia 3D-2D. La optimización minimiza el error de reproyección: distancia entre la esquina observada y la predicha por la cámara calibrada. Conviene variar inclinación y posición del patrón, cubrir el campo visual y usar medidas reales de sus casillas. Un error promedio bajo no garantiza buen ajuste en todas las zonas: inspecciona errores por vista y por punto.

OpenCV agrupa estas operaciones en `calib3d`; `calibrateCamera` estima parámetros monoculares y `undistort` corrige una imagen. Si se cambia enfoque, zoom o resolución, hay que comprobar si la calibración sigue siendo válida.

**Resumen.** La calibración proporciona una escala geométrica a los píxeles. Sus parámetros dependen de la cámara, la configuración óptica y la transformación de imagen aplicada.

> **Imagen principal — TODO:** dibujar centro óptico, plano de imagen, rayo, marcos mundo/cámara, intrínsecos, extrínsecos y distorsión; aclarará qué representa cada parámetro.
>
> **Vídeo — TODO:** mostrar captura de tablero desde varias poses y examinar reproyección; explicará por qué se necesitan observaciones variadas.
>
> **Código principal — TODO:** implementar calibración paralela en Python/C++ con guardado de parámetros y visualización de errores por imagen.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir transformación mundo-cámara con cámara-mundo | Anotar el sentido y comprobar con un punto conocido. |
| Medir mal el patrón | Registrar dimensiones y unidades físicas de cada casilla. |
| Juzgar calibración solo por el promedio | Inspeccionar error por imagen y distribución espacial. |
| Cambiar resolución o foco sin revisar parámetros | Recalibrar o transformar intrínsecos de forma coherente. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Geometría epipolar](#4-1-geometria-epipolar-y-rectificacion) | Necesita calibración de cámaras. |
| [Posición 3D desde una detección](Scene-understanding#2-1-de-caja-2d-a-posicion-3d) | Reutiliza intrínsecos y coordenadas de cámara. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV: Calibration and 3D Reconstruction](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Modelo de cámara, matrices intrínsecas/extrínsecas y calibración. |
| [OpenCV: Camera calibration with chessboard](https://docs.opencv.org/4.5.2/dc/d43/tutorial_camera_calibration_square_chess.html) | Patrón, detección de esquinas y error de reproyección. |

<a id="2-procesamiento-y-segmentacion-clasica"></a>
## 2. Procesamiento y segmentación clásica

El procesamiento modifica intensidades y estructura para destacar información. La segmentación asigna píxeles a regiones; por sí sola no identifica qué objeto representa cada región.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["2.1 Filtrado, bordes y morfología"] --> B["2.2 Umbralización y contornos"]
    click A "#2-1-filtrado-bordes-y-morfologia" "Filtrado"
    click B "#2-2-umbralizacion-segmentacion-y-contornos" "Segmentación"
```

<a id="2-1-filtrado-bordes-y-morfologia"></a>
### 2.1. Filtrado, bordes y morfología

Un filtro espacial calcula cada salida a partir de un vecindario. En la convolución se desplaza un kernel y se combinan los valores bajo sus pesos. El promedio reduce ruido fino, pero difumina contornos. El gaussiano pesa más el centro; el mediano sustituye el valor por la mediana y puede suprimir ruido impulsivo conservando mejor algunos bordes.

Los gradientes aproximan cambios de intensidad. Sobel estima derivadas horizontales y verticales; su magnitud resalta bordes, aunque una textura y una sombra también son cambios. Canny añade suavizado, supresión de máximos locales y doble umbral con histéresis para obtener trazos más finos y conectados.

La morfología opera habitualmente sobre máscaras binarias mediante un elemento estructurante. **Erosión** elimina píxeles del contorno blanco; **dilatación** lo expande. **Apertura** (erosión y luego dilatación) puede quitar motas pequeñas; **cierre** (dilatación y luego erosión) puede cubrir huecos estrechos. El tamaño y la forma del kernel deciden qué estructuras sobreviven; no existe un kernel universal.

```cpp
cv::morphologyEx(mask, cleaned, cv::MORPH_OPEN, kernel);
```

La línea ilustra una operación. Si el kernel es mayor que un detalle útil, ese detalle puede desaparecer.

**Resumen.** Filtrado, gradientes y morfología resuelven problemas distintos: suavizar, detectar variaciones y modificar la forma de una máscara.

> **Imagen principal — TODO:** comparar entrada, filtro, gradiente, Canny y máscara antes/después de morfología con kernel visible; mostrará efecto y pérdida de detalle.
>
> **Vídeo — TODO:** variar el kernel sobre una escena fija para mostrar cuándo desaparecen objetos pequeños o se unen regiones.
>
> **Código principal — TODO:** realizar pipeline equivalente Python/C++ con salidas intermedias y parámetros visibles.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suavizar sin medir el efecto | Comparar detalle relevante antes/después. |
| Tratar cada borde como límite de objeto | Verificar continuidad y evidencia de región. |
| Elegir kernel por prueba visual en una sola escena | Relacionar su escala con el tamaño en píxeles de los objetos. |
| Usar morfología como si asignara clases | Recordar que solo modifica la máscara existente. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Umbralización](#2-2-umbralizacion-segmentacion-y-contornos) | Produce máscaras que se pueden limpiar morfológicamente. |
| [Keypoints](#3-1-esquinas-keypoints-y-descriptores) | Usa estructura local para encontrar puntos distintivos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV: Morphological Transformations](https://docs.opencv.org/4.x/d9/d61/tutorial_py_morphological_ops.html) | Elemento estructurante y operaciones morfológicas. |
| [OpenCV: Image Filtering](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html) | Filtros de imagen. |

<a id="2-2-umbralizacion-segmentacion-y-contornos"></a>
### 2.2. Umbralización, segmentación y contornos

La umbralización compara la intensidad de cada píxel con un valor $T$. En el umbral binario, el resultado es máximo $M$ si $I(u,v)>T$ y cero en caso contrario. En OpenCV: `cv2.threshold(gris, T, M, cv2.THRESH_BINARY)`. Un umbral global conviene cuando hay contraste suficiente y luz bastante uniforme; el adaptativo calcula decisiones locales; Otsu estima un único umbral a partir del histograma y funciona mejor cuando este presenta una separación compatible con dos grupos.

El umbral no conoce el objeto. Si fondo y objeto comparten intensidad o color, la máscara será fragmentada. La segmentación por color puede usar rangos en HSV; reflejos, sombras, balance de blancos y baja saturación afectan el resultado. Después se pueden buscar componentes conexas y contornos. Área, perímetro, caja y momentos describen la máscara calculada: si la máscara está equivocada, también lo están las medidas.

Conviene inspeccionar la imagen, el histograma, la máscara y las regiones finales en ese orden. Las medidas de contorno están inicialmente en píxeles; para expresar unidades físicas se necesita una geometría de cámara y una superficie de referencia apropiadas.

**Resumen.** Segmentación clásica separa según evidencia elegida (intensidad/color/continuidad); la interpretación semántica requiere otra etapa.

> **Imagen principal — TODO:** mostrar original, histograma, umbrales global/adaptativo, máscara y contorno medido; hará visibles tanto los aciertos como los fallos.
>
> **Vídeo — TODO:** comparar luz uniforme y sombra, con cambios de umbral; demostrará dónde deja de servir el supuesto global.
>
> **Código principal — TODO:** hacer comparación Python/C++ con umbrales, componentes y medidas, validando la entrada y guardando resultados.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Fijar umbral con una sola foto | Probar variaciones de iluminación y fondo. |
| Decir que Otsu reconoce objetos | Describe una regla estadística sobre intensidades, no significado. |
| Medir un contorno de máscara rota | Revisar huecos, componentes y conectividad. |
| Llamar metros a los píxeles | Convertir mediante calibración/geometría antes de interpretar físicamente. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Filtrado y morfología](#2-1-filtrado-bordes-y-morfologia) | Puede preparar y limpiar la máscara. |
| [YOLO](Deteccion-visual-con-YOLO) | Proporciona clases y localizaciones aprendidas; no es el mismo problema que umbralizar. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV: Basic Thresholding Operations](https://docs.opencv.org/4.x/db/d8e/tutorial_threshold.html) | Tipos y funcionamiento de umbralización. |
| [OpenCV: Contour Features](https://docs.opencv.org/4.x/dd/d49/tutorial_py_contour_features.html) | Área, perímetro, cajas y momentos de contorno. |

<a id="3-caracteristicas-locales-y-correspondencias"></a>
## 3. Características locales y correspondencias

Un punto de interés identifica una posición; un descriptor representa su vecindario; un matcher busca descriptores parecidos. Las correspondencias son hipótesis hasta que la geometría las confirma.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["3.1 Detección y descripción"] --> B["3.2 Matching y verificación"]
    click A "#3-1-esquinas-keypoints-y-descriptores" "Keypoints"
    click B "#3-2-matching-y-verificacion-geometrica" "Matching"
```

<a id="3-1-esquinas-keypoints-y-descriptores"></a>
### 3.1. Esquinas, keypoints y descriptores

Una región uniforme da poca información para ubicarla; esquinas y texturas distintivas suelen producir observaciones repetibles. Los detectores asignan respuestas a posiciones y seleccionan **keypoints**. El descriptor codifica apariencia local para comparar imágenes. SIFT resume histogramas de gradientes; ORB usa detección basada en FAST y un descriptor binario orientado, compacto y comparado normalmente con distancia de Hamming.

Ningún método conserva exactamente los mismos puntos ante cualquier cambio. Escala grande, desenfoque, oclusión, cambios de iluminación y patrones repetidos dificultan la detección y la descripción. Más puntos no siempre ayudan: pueden concentrarse en una zona o proceder de textura ambigua. Conviene inspeccionar su distribución sobre toda la imagen y ajustar parámetros de número máximo y escalas.

**Resumen.** El detector responde «dónde» y el descriptor «qué aspecto comparar». La calidad se mide por repetibilidad, distintividad y cobertura en las imágenes de la tarea.

> **Imagen principal — TODO:** comparar keypoints ORB y SIFT, indicando ubicación, escala y orientación; distinguirá punto de su descriptor.
>
> **Vídeo — TODO:** observar puntos bajo rotación, cambio de escala y desenfoque, indicando qué correspondencias sobreviven.
>
> **Código principal — TODO:** implementar detección y dibujo ORB en Python/C++ con control de parámetros y visualización de cobertura.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir keypoint y descriptor | Inspeccionar ubicación y vector por separado. |
| Comparar descriptor binario con L2 | Usar Hamming para ORB/BRISK. |
| Maximizar cantidad de puntos sin mirar distribución | Revisar cobertura y ambigüedad. |
| No registrar parámetros del detector | Guardar método, escalas, umbrales y versión. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Matching](#3-2-matching-y-verificacion-geometrica) | Compara los descriptores extraídos. |
| [Tracking de ORB-SLAM3](SLAM-visual-con-ORB-SLAM3#2-1-tracking-y-caracteristicas-orb) | Integra características ORB en seguimiento temporal. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV Feature Detection](https://docs.opencv.org/4.x/d7/d66/tutorial_feature_detection.html) | Detección y visualización de puntos. |
| [OpenCV ORB API](https://docs.opencv.org/4.x/db/d95/classcv_1_1ORB.html) | Parámetros y descriptor ORB. |

<a id="3-2-matching-y-verificacion-geometrica"></a>
### 3.2. Matching y verificación geométrica

El matcher busca vecinos en el espacio de descriptores. Para descriptores reales se suele usar una distancia como L2; para binarios, Hamming cuenta bits distintos. Un vecino más cercano puede ser incorrecto si existen texturas repetidas. El ratio test compara el mejor y el segundo mejor: si ambos son parecidos, la decisión es ambigua. El cross-check exige que la mejor correspondencia sea mutua.

Una correspondencia correcta debe ser compatible con un modelo geométrico. En una superficie plana, una homografía $H$ relaciona puntos en coordenadas homogéneas, $p'≈Hp$. Para un par de vistas de una escena 3D general, la restricción epipolar $x'^T F x=0$ es más apropiada. La selección depende del movimiento y de la profundidad relativa de la escena.

RANSAC estima un modelo a partir de muestras pequeñas, cuenta observaciones compatibles (*inliers*) y vuelve a ajustar con el consenso. Es robusto a algunos falsos matches, pero su salida depende de umbral, modelo y datos; un consenso grande no prueba que el modelo represente correctamente la escena.

```python
H, inliers = cv2.findHomography(p1, p2, cv2.RANSAC, 3.0)
```

La llamada ilustra el patrón, no una rutina completa: hay que comprobar número de puntos, cantidad/distribución de inliers y validez del supuesto de planaridad.

**Resumen.** El matching propone; los tests de descriptor y la verificación geométrica filtran. Homografía y geometría epipolar responden a supuestos distintos.

> **Imagen principal — TODO:** presentar correspondencias iniciales, tras ratio test y tras RANSAC; contrastar objeto plano con escena de paralaje.
>
> **Vídeo — TODO:** mostrar falsas correspondencias en textura repetida y comprobar qué modelo ajusta cada escena.
>
> **Código principal — TODO:** crear matching y verificación robusta Python/C++ con control de casos insuficientes y visualización de inliers.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Aceptar todo vecino más cercano | Añadir ratio/cross-check y prueba geométrica. |
| Usar una distancia para todo | Respetar tipo y definición del descriptor. |
| Creer que todo inlier es verdadero | Examinar residuos y geometría de la escena. |
| Aplicar homografía con gran paralaje | Usar restricción epipolar o modelo 3D. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Geometría epipolar](#4-1-geometria-epipolar-y-rectificacion) | Verifica correspondencias entre cámaras. |
| [RANSAC en nubes 3D](Nubes-de-puntos-con-Open3D#3-2-ajuste-de-modelos-y-ransac) | Reutiliza estimación robusta en otro dominio. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV Feature Matching with FLANN](https://docs.opencv.org/4.x/d5/d6f/tutorial_feature_flann_matcher.html) | Métricas, ratio test, cross-check y prueba geométrica. |
| [OpenCV Features2D + Homography](https://docs.opencv.org/4.x/d1/de0/tutorial_py_feature_homography.html) | Estimación de homografía a partir de correspondencias. |

<a id="4-geometria-multivista-y-estereo"></a>
## 4. Geometría multivista y estéreo

Con dos cámaras separadas por una línea base, la misma escena aparece desde dos centros de proyección. La calibración y la correspondencia hacen posible inferir profundidad.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["4.1 Geometría epipolar y rectificación"] --> B["4.2 Disparidad y profundidad"]
    click A "#4-1-geometria-epipolar-y-rectificacion" "Geometría epipolar"
    click B "#4-2-disparidad-profundidad-y-nube-inicial" "Disparidad"
```

<a id="4-1-geometria-epipolar-y-rectificacion"></a>
### 4.1. Geometría epipolar y rectificación

Los dos centros de cámara y un punto de la escena forman un plano epipolar. Su intersección con cada imagen es la línea epipolar, sobre la que debe aparecer la correspondencia ideal. La matriz fundamental $F$ expresa la restricción en coordenadas de píxel; la esencial $E$ la expresa en coordenadas normalizadas y requiere intrínsecos conocidos.

La calibración estéreo estima parámetros internos y la pose relativa de las cámaras. La **rectificación** transforma las imágenes para que sus líneas epipolares queden aproximadamente horizontales y alineadas. Así la búsqueda se reduce de dos dimensiones a una fila, lo que reduce coste y ambigüedad.

La rectificación no compensa movimiento entre capturas, desincronización, calibración mala ni cambios mecánicos de la línea base. Se comprueba dibujando líneas horizontales sobre ambas imágenes y revisando que puntos correspondientes queden a altura parecida.

**Resumen.** La geometría epipolar restringe dónde buscar; la rectificación hace esa restricción práctica para calcular disparidad.

> **Imagen principal — TODO:** dibujar cámaras, línea base, punto 3D, plano epipolar y líneas de imagen antes/después de rectificar.
>
> **Vídeo — TODO:** mostrar tablero estéreo original y rectificado con líneas horizontales, para comprobar alineación.
>
> **Código principal — TODO:** calibrar y rectificar en Python/C++ con los mismos datos, incluyendo inspección visual.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar solo calibración monocular | Estimar también la pose relativa entre cámaras. |
| Buscar en toda la imagen rectificada | Limitar a la banda epipolar después de validar la rectificación. |
| Ignorar desincronización o movimiento | Capturar de forma sincronizada o excluir regiones móviles. |
| Tratar $F$ como parámetro métrico | Diferenciar restricción en píxeles de calibración física. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración](#1-2-proyeccion-y-calibracion-de-camara) | Aporta parámetros internos y pose relativa. |
| [Disparidad y profundidad](#4-2-disparidad-profundidad-y-nube-inicial) | Requiere imágenes rectificadas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV calib3d](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Calibración, geometría epipolar y rectificación. |

<a id="4-2-disparidad-profundidad-y-nube-inicial"></a>
### 4.2. Disparidad, profundidad y nube inicial

En imágenes rectificadas, una correspondencia suele conservar su fila. Si sus columnas son $x_L$ y $x_R$, la disparidad es $d=x_L-x_R$. En el modelo ideal, la profundidad axial es $Z=fB/d$, donde $f$ es focal en píxeles y $B$ la línea base en unidades físicas. Un objeto cercano produce disparidad mayor; lejos, la disparidad se acerca a cero y el mismo error en píxeles produce una incertidumbre de profundidad mayor.

StereoBM compara ventanas; StereoSGBM agrega costes para obtener superficies más coherentes, pero ambos pueden fallar en regiones lisas, oclusiones, bordes y texturas repetidas. La salida requiere una máscara de valores válidos y una inspección visual. El mapa no es una medición perfecta en cada píxel.

OpenCV puede reproyectar disparidad en 3D con una matriz $Q$. Las coordenadas pertenecen a un marco y unidades dictados por calibración y baseline. La nube resultante puede incluir puntos inválidos o espurios; [Open3D](Nubes-de-puntos-con-Open3D) cubre el filtrado posterior.

**Resumen.** La disparidad se convierte en profundidad mediante geometría calibrada; su precisión cae con distancia y depende de la calidad de correspondencia.

> **Imagen principal — TODO:** combinar par rectificado, mapa de disparidad con leyenda y nube coloreada; conectará píxeles con coordenadas 3D.
>
> **Vídeo — TODO:** recorrer zonas cercanas, lejanas y sin textura, señalando dónde invalidar la profundidad.
>
> **Código principal — TODO:** desarrollar cálculo StereoBM/SGBM y reproyección Python/C++ con unidades y valores inválidos tratados explícitamente.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Aplicar fórmula con imágenes no rectificadas | Rectificar y usar parámetros de esa rectificación. |
| Dividir por disparidad nula/negativa | Enmascarar resultados no válidos antes de reproyectar. |
| Tratar todo punto como confiable | Revisar textura, oclusiones, borde y consistencia. |
| Llamar profundidad a disparidad | Recordar que la disparidad está en píxeles y aún debe convertirse. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Rectificación estéreo](#4-1-geometria-epipolar-y-rectificacion) | Reduce búsqueda a filas. |
| [Procesamiento 3D con Open3D](Nubes-de-puntos-con-Open3D) | Recibe y limpia la nube resultante. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV: Depth Map from Stereo Images](https://docs.opencv.org/4.x/dd/d53/tutorial_py_depthmap.html) | Relación disparidad-profundidad y StereoBM. |

<a id="5-trabajo-final"></a>
## 5. Trabajo Final

### Reconstrucción estéreo de una escena pequeña

Construir un flujo que calibre un par de cámaras, lo rectifique, estime disparidad y reproyecte una nube. Comparar una región con una distancia de referencia y analizar error. Integrará [modelo de cámara](#1-2-proyeccion-y-calibracion-de-camara), [procesamiento](#2-procesamiento-y-segmentacion-clasica), [correspondencias](#3-caracteristicas-locales-y-correspondencias) y [estéreo](#4-geometria-multivista-y-estereo).

El resultado se juzgará por reproducibilidad y coherencia de unidades, no solo por apariencia. Se documentarán parámetros, zonas inválidas y limitaciones en objetos lejanos, sin textura u ocluidos.

> **Imagen principal — TODO:** preparar resultados de rectificación, disparidad y nube, con zonas descartadas; resumirá el flujo.
>
> **Vídeo — TODO:** grabar ejecución y visualización, comentando al menos un fallo observado.
>
> **Código principal — TODO:** implementar versiones Python/C++ después de aprobar los ejemplos, con datos y medida de referencia definidos.

## 📚 Fuentes del tema

| Fuente | Afirmación respaldada |
|---|---|
| [OpenCV calib3d](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Modelo de cámara, calibración y geometría multivista. |
| [OpenCV imgproc](https://docs.opencv.org/4.x/d7/dbd/group__imgproc.html) | Operaciones de procesamiento y segmentación. |
| [OpenCV Features2D](https://docs.opencv.org/4.x/d5/d51/group__features2d__main.html) | Keypoints, descriptores y matching. |
| [OpenCV Depth Map from Stereo Images](https://docs.opencv.org/4.x/dd/d53/tutorial_py_depthmap.html) | Disparidad y reconstrucción estéreo. |

---

**Siguiente tema:** [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D).
