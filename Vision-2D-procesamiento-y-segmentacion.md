# 🧪 Visión 2D — Procesamiento y segmentación

⬅️ [Adquisición y fundamentos](Vision-2D-adquisicion-y-fundamentos) · ➡️ [Geometría y características](Vision-2D-geometria-y-caracteristicas)

Esta hoja trata operaciones clásicas para reducir degradaciones, resaltar estructura y construir regiones. Una máscara o un contorno describe evidencia en la imagen: por sí solos no identifican un objeto ni garantizan que coincidan con su límite físico.

## 📑 Índice de esta hoja

- [3. Filtrado, mejora y bordes](#3-filtrado-mejora-y-bordes)

  - [3.1. Ruido y filtrado espacial](#31-ruido-y-filtrado-espacial)

  - [3.2. Filtrado en el dominio frecuencial](#32-filtrado-en-el-dominio-frecuencial)

  - [3.3. Contraste y realce de intensidad](#33-contraste-y-realce-de-intensidad)

  - [3.4. Derivadas, gradientes y detección de bordes](#34-derivadas-gradientes-y-deteccion-de-bordes)

- [4. Segmentación y descripción de regiones](#4-segmentacion-y-descripcion-de-regiones)

  - [4.1. Umbralización y segmentación por intensidad o color](#41-umbralizacion-y-segmentacion-por-intensidad-o-color)

  - [4.2. Segmentación basada en regiones](#42-segmentacion-basada-en-regiones)

  - [4.3. Componentes, contornos y transformada de Hough](#43-componentes-contornos-y-transformada-de-hough)

  - [4.4. Morfología matemática](#44-morfologia-matematica)

  - [4.5. Representación y descriptores de forma y región](#45-representacion-y-descriptores-de-forma-y-region)

<a id="3-filtrado-mejora-y-bordes"></a>
## 3. Filtrado, mejora y bordes

Los filtros combinan valores cercanos o alteran intensidades para suprimir ruido o destacar estructuras. El efecto deseado debe evaluarse junto con la información que se pierde.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["3.1 Ruido y filtro espacial"] --> B["3.2 Filtro frecuencial"]
    A --> C["3.3 Contraste y realce"]
    B --> C
    A --> D["3.4 Gradientes y bordes"]
    C --> D
    click A "#31-ruido-y-filtrado-espacial" "Filtrado espacial"
    click B "#32-filtrado-en-el-dominio-frecuencial" "Frecuencia"
    click C "#33-contraste-y-realce-de-intensidad" "Realce"
    click D "#34-derivadas-gradientes-y-deteccion-de-bordes" "Bordes"
```

### 📚 Fuentes del apartado

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Image Processing](https://docs.opencv.org/4.x/d7/da8/tutorial_table_of_content_imgproc.html) | Filtros, histogramas, transformadas, gradientes y Canny en `imgproc`. |
| [OpenCV — Image Processing tutorials](https://docs.opencv.org/4.x/d2/d96/tutorial_py_table_of_contents_imgproc.html) | Procedimientos de suavizado, histogramas y transformada de Fourier. |

<a id="31-ruido-y-filtrado-espacial"></a>
### 3.1. Ruido y filtrado espacial

El **ruido** es variación no deseada presente en una medición. Puede proceder del sensor y su temperatura, de la exposición, de la transmisión o de etapas de procesado. No hay un único modelo que describa todas esas causas; aquí se usan degradaciones sintéticas controladas para observar qué filtros responden mejor a ciertos patrones.

El ruido **gaussiano aditivo** perturba muchos píxeles con cambios pequeños de ambos signos. El **impulsivo** reemplaza algunos píxeles por valores extremos, como puntos blancos y negros. Las franjas periódicas se estudian en [frecuencia espacial y Fourier](Vision-2D-adquisicion-y-fundamentos#user-content-25-frecuencia-espacial-y-transformada-de-fourier), donde su estructura global resulta más fácil de localizar.

#### Filtros locales y compromisos

Los filtros espaciales calculan cada salida a partir de una vecindad. El tamaño de ventana determina la escala que se combina: ampliarlo puede reducir variaciones pequeñas, pero también mezcla lados opuestos de un borde y borra estructuras estrechas. La [convolución y correlación](Vision-2D-adquisicion-y-fundamentos#user-content-24-convolucion-correlacion-y-plantillas) explican los kernels lineales usados por media y gaussiano.

| Degradación o propósito | Filtro candidato | Qué puede mejorar | Qué conviene vigilar |
|---|---|---|---|
| Ruido gaussiano de alta frecuencia | Gaussiano o media | Atenúa variaciones locales repartiendo la influencia de los píxeles vecinos. | Suaviza también contornos y barras finas; la media tiende a extender la mezcla de forma uniforme. |
| Píxeles aislados muy claros u oscuros | Mediana | Reemplaza el centro por un valor robusto frente a valores extremos aislados. | Puede borrar detalles estrechos si ocupan una minoría de la ventana. |
| Ruido con bordes que se quieren conservar | Bilateral | Combina proximidad espacial con similitud de intensidad para reducir la mezcla a través de algunos bordes. | Depende de sus parámetros, cuesta más y no garantiza preservar todo borde o textura. |
| Ruido aleatorio independiente en varias tomas | Promedio de capturas alineadas | Reduce la variación aleatoria al combinar observaciones de la misma escena. | Movimiento, desalineación o cambios de iluminación producen estelas o desenfoque. |

El bilateral no es una versión “mejor” del gaussiano para cualquier imagen: favorece ciertos bordes, pero puede dejar ruido en texturas y requiere ajustar dos escalas. Del mismo modo, el filtro que minimiza el error global puede perder detalles pequeños; por eso conviene medir la imagen completa y una región importante para la tarea.

#### Comparar resultados con una referencia

El ejemplo usa una escena sintética en escala de grises con bordes y una zona de barras estrechas. A partir de ella genera ruido gaussiano e impulsivo con semilla fija. Compara los filtros de media, gaussiano, mediana y bilateral, y calcula la raíz del error cuadrático medio (RMSE) entre cada resultado y la escena limpia. Repite la medida en la región de barras finas —una región de interés (ROI)— para hacer visible el coste local de suavizar.

![Escena de referencia, modelos sintéticos de ruido y promedio de cinco capturas independientes](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/1_Modelos_De_Ruido_Y_Promediado.png)

*En esta ejecución, promediar cinco capturas independientes reduce el RMSE global de 17.99 a 8.06 niveles. El resultado depende del supuesto de que la escena no se mueve y el ruido cambia de forma independiente entre capturas.*

![Comparación de filtros sobre ruido gaussiano con RMSE global y error en la región de barras](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/1_Comparativa_Ruido_Gaussiano.png)

![Comparación de filtros sobre ruido impulsivo con RMSE global y error en la región de barras](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/1_Comparativa_Ruido_Impulsivo.png)

Los valores concretos de esta escena son:

| Modelo | Método | RMSE global | RMSE en barras finas |
|---|---|---:|---:|
| Gaussiano | Sin filtrar | 17.99 | 17.80 |
| Gaussiano | Media 5 × 5 | 18.21 | 44.05 |
| Gaussiano | Gaussiano 5 × 5 | 13.97 | 32.33 |
| Gaussiano | Mediana 5 × 5 | 9.99 | 21.77 |
| Gaussiano | Bilateral | 6.79 | 6.76 |
| Impulsivo | Sin filtrar | 25.18 | 28.87 |
| Impulsivo | Media 5 × 5 | 18.89 | 45.17 |
| Impulsivo | Gaussiano 5 × 5 | 15.15 | 34.06 |
| Impulsivo | Mediana 5 × 5 | 7.60 | 19.65 |
| Impulsivo | Bilateral | 24.16 | 25.02 |

El RMSE menor significa más parecido a la referencia conocida, no necesariamente mejor para una aplicación real. Los parámetros se fijaron para esta escena; con imágenes reales o distinta intensidad de ruido hay que volver a elegirlos. La zona de barras muestra por qué se incluye una evaluación local: la media logra un RMSE global aceptable frente a impulsos, pero su error en las líneas finas es mayor que el de entrada.

#### Promediar varias capturas

Si una escena estática se captura varias veces con ruido aleatorio independiente, el promedio reduce parte de la variación que no se repite. No elimina patrones fijos del sensor y requiere imágenes alineadas: si el objeto o la cámara se mueven, el promedio mezcla posiciones distintas. En vídeo, por tanto, el promediado temporal no debe activarse sin comprobar antes el movimiento.

#### Resumen

- Identifica el patrón de degradación antes de escoger el filtro.
- Media y gaussiano suavizan ruido local, pero pueden difuminar bordes y detalle fino.
- La mediana es un candidato útil ante impulsos aislados; el bilateral puede conservar algunos bordes, con mayor coste y sensibilidad a parámetros.
- Evalúa tanto el error global como la estructura que importa, y no confundas una imagen más lisa con una medición más exacta.
- El promedio temporal requiere escena estática, alineación y variación aleatoria entre tomas.

#### 🧪 Ejemplo integrado

El [programa Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/06_filtrado_convolucion/python/1_ruido_filtrado_espacial.py) genera las escenas, aplica las cuatro operaciones y guarda las tres figuras. Calcula RMSE global y en la ROI de barras finas. El [ejemplo C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/06_filtrado_convolucion/cpp/1_ruido_filtrado_espacial.cpp) reproduce las degradaciones, métricas y comprobaciones principales por consola.

Desde la raíz del repositorio principal:

```bash
OpenCV/.venv/bin/python OpenCV/06_filtrado_convolucion/python/1_ruido_filtrado_espacial.py --output-dir OpenCV/assets/06_filtrado_convolucion
cmake -S OpenCV/06_filtrado_convolucion/cpp -B /tmp/cv-3-1
cmake --build /tmp/cv-3-1
/tmp/cv-3-1/ruido_filtrado_espacial
```

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suavizar antes de conocer el ruido | Inspeccionar artefacto y probar el filtro con el objetivo real. |
| Aumentar el kernel suponiendo que siempre mejora | Comprobar bordes y detalle fino en una región de interés. |
| Escoger solo por el RMSE global | Comparar también la zona o característica que utilizará la tarea posterior. |
| Tratar el filtro bilateral como preservador perfecto de bordes | Inspeccionar texturas y comprobar el efecto de sus parámetros. |
| Promediar cuadros con movimiento o desalineación | Alinear las tomas o evitar el promedio temporal donde la escena cambia. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Convolución](Vision-2D-adquisicion-y-fundamentos#user-content-24-convolucion-correlacion-y-plantillas) | Explica la operación local de varios filtros. |
| [Frecuencia espacial y Fourier](Vision-2D-adquisicion-y-fundamentos#user-content-25-frecuencia-espacial-y-transformada-de-fourier) | Permite analizar ruido periódico que no se aísla bien con una vecindad local. |
| [Gradientes y bordes](#34-derivadas-gradientes-y-deteccion-de-bordes) | El suavizado influye en la detección posterior. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Smoothing Images](https://docs.opencv.org/4.x/dc/dd3/tutorial_gausian_median_blur_bilateral_filter.html) | Funcionamiento y parámetros de media, gaussiano, mediana y bilateral. |
| [OpenCV — Filter operations](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html) | APIs de filtrado y sus parámetros. |
| [EMVA 1288 — Release 4.0 General](https://www.emva.org/wp-content/uploads/EMVA1288General_4.0Release.pdf#page=6) | Caracterización de cámaras y supuesto de independencia temporal del ruido bajo el modelo estándar; el ejemplo sintético adopta explícitamente una hipótesis simplificada. |

<a id="32-filtrado-en-el-dominio-frecuencial"></a>
### 3.2. Filtrado en el dominio frecuencial

El filtrado en frecuencia transforma la imagen, multiplica sus coeficientes por una máscara de transferencia y calcula la transformada inversa. La máscara determina qué componentes se conservan; el resultado sigue siendo una imagen espacial y debe evaluarse allí.

#### Diseñar una máscara

La **frecuencia cero (DC)** está en el origen del espectro. Un paso bajo circular conserva un disco alrededor de ese origen y atenúa las frecuencias más altas; el paso alto puede construirse como su complemento. Un rechazo de banda elimina una corona de frecuencias y un filtro *notch* elimina vecindades de picos concretos. Los *notch* para ruido periódico ya se muestran en [frecuencia espacial y Fourier](Vision-2D-adquisicion-y-fundamentos#user-content-25-frecuencia-espacial-y-transformada-de-fourier).

Una máscara ideal cambia abruptamente entre conservar y eliminar. Una transición gaussiana cambia gradualmente: atenúa en vez de cortar con un borde nítido. El corte ideal tiene mayor selectividad, pero su respuesta espacial oscila y genera *ringing* alrededor de las aristas. La transición suave reduce esas oscilaciones a cambio de no aislar una banda con el mismo límite abrupto.

Para un paso bajo gaussiano, la respuesta ideal es `H(fx, fy) = exp(-2π²σ²(fx² + fy²))`, con frecuencias `fx` y `fy` en ciclos por píxel y `σ` en píxeles. Al aumentar `σ`, el filtro atenúa desde frecuencias más bajas y suaviza más; la fórmula implementada muestrea esta respuesta sobre la rejilla discreta de la DFT.

![Máscaras paso bajo ideal y gaussiana, paso alto gaussiano y rechazo de banda](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/2_Mascaras_Frecuenciales.png)

*Las máscaras se muestran centradas para que el origen sea visible. Blanco conserva la frecuencia; negro la atenúa. La corona del rechazo de banda ilustra una región eliminada, no una máscara ajustada a una interferencia concreta.*

#### Comparar el dominio frecuencial y el espacial

El teorema de convolución relaciona multiplicar por una respuesta de frecuencia con filtrar mediante su respuesta espacial. Un paso bajo gaussiano en frecuencia se aproxima a un suavizado gaussiano espacial. En la escena del ejemplo, el RMSE entre ambas salidas dentro de la región interior es `0.31` niveles; no son idénticas en toda la imagen porque difieren la discretización y el tratamiento del borde.

![Comparación de un paso bajo ideal, uno gaussiano en frecuencia y un suavizado gaussiano espacial](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/2_Comparativa_Frecuencial_Y_Espacial.png)

*El paso ideal presenta oscilaciones cerca de contornos y estructuras finas. La diferencia entre las salidas gaussianas se multiplica por ocho para hacerla visible; el error interior real se informa arriba.*

![Perfil de intensidad al cruzar una arista después de filtros paso bajo](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/2_Ringing_Y_Perfiles.png)

*La sobreoscilación del corte ideal en esta arista sintética es de unos `12.65` niveles. Las máscaras gaussianas reducen las oscilaciones, a costa de una transición más ancha.*

#### Padding y bordes

La DFT representa una matriz como un periodo que se repite. Sin preparación, los lados opuestos se tocan: un objeto junto al borde izquierdo puede afectar al derecho tras filtrar. El *padding* añade un margen antes de transformar y se recorta después; el margen debe corresponder al supuesto de borde que se quiere modelar. El padding con ceros puede ser adecuado para ciertas convoluciones lineales, mientras que la extensión reflejada del ejemplo evita prolongar un objeto con una discontinuidad artificial en el borde externo. No hay un modo de borde universal.

En la escena de prueba, sin padding el promedio de los ocho píxeles de la derecha sube de `34.00` a `41.75` por el wrap-around del objeto blanco pegado a la izquierda. Con padding reflejado, ese borde permanece en `34.00`; el RMSE interior respecto al gaussiano espacial es `0.05`.

![Efecto de filtrar mediante DFT con borde circular, con padding reflejado y con un filtro espacial reflejado](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/2_Efecto_Del_Padding.png)

#### Resumen

- La forma de la máscara determina qué frecuencias pasan; sus coordenadas no tienen significado semántico por sí mismas.
- Los cortes ideales delimitan con nitidez, pero pueden crear *ringing*; suavizar la transición reduce las oscilaciones y vuelve menos selectiva la máscara.
- El filtrado DFT supone repetición periódica. El padding y el recorte controlan el efecto de esa suposición en los bordes.
- Contrasta la salida frecuencial con una alternativa espacial y con la tarea posterior; una máscara también puede eliminar detalle útil.

#### 🧪 Ejemplo integrado

El [programa Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/06_filtrado_convolucion/python/2_filtrado_frecuencial.py) genera el diagrama de máscaras y compara filtros ideales, gaussianos y espaciales; también contrasta bordes con y sin padding. El [ejemplo C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/06_filtrado_convolucion/cpp/2_filtrado_frecuencial.cpp) ejecuta las mismas comprobaciones numéricas.

Desde la raíz del repositorio principal:

```bash
OpenCV/.venv/bin/python OpenCV/06_filtrado_convolucion/python/2_filtrado_frecuencial.py --output-dir OpenCV/assets/06_filtrado_convolucion
cmake -S OpenCV/06_filtrado_convolucion/cpp -B /tmp/cv-3-2
cmake --build /tmp/cv-3-2
/tmp/cv-3-2/filtrado_frecuencial
```

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar el paso bajo ideal sin revisar las aristas | Buscar halos/ringing y comparar con una transición suave. |
| Olvidar la repetición implícita de la DFT | Examinar bordes opuestos y probar padding acorde al borde esperado. |
| Tratar padding de velocidad como corrección de borde | Distinguir el relleno a un tamaño de DFT eficiente del margen que modela el contorno. |
| Quitar una banda sin inspeccionar lo que coincide con ella | Comparar la imagen filtrada y el detalle que comparte esas frecuencias. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Frecuencia espacial y Fourier](Vision-2D-adquisicion-y-fundamentos#user-content-25-frecuencia-espacial-y-transformada-de-fourier) | Explica cómo obtener e interpretar el espectro. |
| [Ruido y filtrado espacial](#31-ruido-y-filtrado-espacial) | Ofrece alternativas cuando el ruido es local y no periódico. |
| [Convolución, correlación y plantillas](Vision-2D-adquisicion-y-fundamentos#user-content-24-convolucion-correlacion-y-plantillas) | Fundamenta la relación entre multiplicación espectral y filtrado por convolución. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Fourier Transform](https://docs.opencv.org/4.x/de/dbc/tutorial_py_fourier_transform.html) | Transformada y demostración de filtrado de componentes frecuenciales. |
| [OpenCV — Discrete Fourier Transform](https://docs.opencv.org/4.x/d8/d01/tutorial_discrete_fourier_transform.html) | Relleno de la imagen, tamaños de DFT eficientes y manipulación del espectro. |

<a id="33-contraste-y-realce-de-intensidad"></a>
### 3.3. Contraste y realce de intensidad

El **realce** remapea intensidades para que ciertas diferencias sean más visibles. La elección depende de la tarea: expandir el rango puede revelar detalle tenue, pero también saturar extremos; una operación local puede sacar a la vez textura y ruido. Una imagen visualmente más contrastada no contiene por ello información nueva.

#### Transformaciones puntuales

Una transformación puntual calcula cada píxel de salida a partir del valor del píxel correspondiente de entrada: `I'(x,y) = T(I(x,y))`. La tabla de consulta (*lookup table*, LUT) guarda el resultado `T(i)` para cada nivel `i` y permite aplicar la misma curva de forma eficiente.

El **estiramiento lineal** asigna un intervalo de entrada `[a,b]` al rango de salida. Los valores fuera del intervalo se recortan; si `a` y `b` se toman del mínimo y máximo, unos pocos valores atípicos pueden comprimir el contraste del resto. El ejemplo usa percentiles 2 y 98 para limitar ese efecto, una decisión apropiada solo para esa demostración.

La **corrección gamma** aplica una curva no lineal, por ejemplo `I' = 255 (I/255)^γ`. Con esta convención, `γ < 1` aclara y `γ > 1` oscurece los valores intermedios. El nombre no fija por sí solo el significado físico: si se trabaja con valores codificados para visualización, la curva no equivale a operar sobre luz lineal.

![Curvas de estiramiento robusto, gamma e igualación global calculadas sobre la escena de ejemplo](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/3_Curvas_De_Transferencia.png)

*Las curvas de estiramiento y gamma dependen del valor de entrada. La igualación global usa la distribución acumulada de toda la imagen, por lo que su curva depende también de los píxeles de esa imagen.*

#### Igualación global y especificación de histograma

La **igualación global** remapea los niveles con la función de distribución acumulada (CDF) del histograma. Puede expandir distribuciones concentradas, aunque la distribución de salida no tiene por qué ser uniforme en una imagen discreta. Como la CDF se calcula con toda la imagen, una misma intensidad recibe el mismo mapeo en cualquier posición: el método no corrige por sí mismo sombras localizadas.

La **especificación** o *matching* de histograma construye un remapeo para aproximar una distribución de referencia. Se usa cuando hay una referencia concreta que se quiere imitar; igualar histogramas no garantiza igualar iluminación, contenido ni apariencia local.

![Histogramas de entrada, estiramiento, gamma, igualación global y CLAHE](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/3_Histogramas_Comparados.png)

*Cada curva está normalizada respecto a su propio máximo para comparar la forma de las distribuciones. Un histograma resume cuántos píxeles tienen cada nivel, pero pierde su posición y no muestra dónde estaban las regiones claras u oscuras.*

#### Realce local con CLAHE

La igualación adaptativa estima el remapeo en regiones pequeñas o *tiles*. **CLAHE** limita los picos del histograma local mediante un umbral de recorte y redistribuye los excesos antes de calcular la transformación. Después combina las regiones con interpolación para evitar fronteras abruptas entre ellas. El tamaño de los *tiles* determina la escala local; el límite de contraste controla cuánto se restringe la ecualización. Los parámetros no eliminan el ruido: si una zona plana contiene variaciones, el realce puede hacerlas más visibles.

#### Color, codificación y evaluación

Aplicar una curva por separado a R, G y B puede cambiar sus proporciones y, por tanto, el matiz. Transformar un canal de luminosidad —por ejemplo, `L*` en CIELAB— suele reducir ese cambio, aunque la conversión y el recorte de valores también pueden alterar el color. `L*` es una luminosidad perceptual, no una medida directa de radiancia.

Compara la imagen original y la transformada con la tarea prevista. El rango percentil, la proporción de valores saturados y la variación de un parche plano ayudan a detectar expansión, recorte o ruido amplificado. Son diagnósticos de esta imagen, no métricas universales de calidad ni evidencia de que una segmentación vaya a mejorar.

![Comparación visual de estiramiento, gamma, igualación global, CLAHE y ecualización por canales BGR](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/3_Comparativa_Realce.png)

*La escena sintética combina iluminación desigual, una zona roja, textura y un parche plano ruidoso. La última columna ecualiza B, G y R de forma independiente para hacer visible el cambio de color que puede provocar esa práctica.*

#### 🧪 Ejemplo integrado

El [programa Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/06_filtrado_convolucion/python/3_realce_intensidad.py) crea la escena reproducible, genera estas figuras y calcula rango P2–P98, desviación del parche plano, saturación y cambio medio de matiz. El [ejemplo C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/06_filtrado_convolucion/cpp/3_realce_intensidad.cpp) compara las mismas familias de operaciones e informa esas medidas; sus valores pueden diferir porque usa otro generador de ruido.

En la ejecución Python de referencia, el rango P2–P98 pasa de `115` niveles a `145` con CLAHE y `250` con el estiramiento lineal. La desviación del parche plano pasa de `4,58` a `11,23` con CLAHE, señal de que en esta escena también se hizo más visible el ruido. La ecualización BGR independiente cambia el matiz medio `42,8°` en el parche rojo, frente a `3,3°` al aplicar CLAHE sobre `L*`. Son resultados de este patrón sintético, no valores esperados para otras imágenes.

Desde la raíz del repositorio principal:

```bash
OpenCV/.venv/bin/python OpenCV/06_filtrado_convolucion/python/3_realce_intensidad.py --output-dir OpenCV/assets/06_filtrado_convolucion
cmake -S OpenCV/06_filtrado_convolucion/cpp -B /tmp/cv-3-3
cmake --build /tmp/cv-3-3
/tmp/cv-3-3/realce_intensidad
```

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Estirar el mínimo y máximo sin revisar valores extremos | Comprobar percentiles y contar cuánto se recorta en ambos extremos. |
| Ecualizar cada canal BGR/RGB por separado | Inspeccionar el matiz; probar una representación de luminosidad y validar los valores de salida. |
| Tomar más contraste por más información | Revisar saturación, ruido y detalle recuperable, además del objetivo de la tarea. |
| Tratar CLAHE como eliminación de sombras o ruido | Comparar por regiones y medir si las variaciones de zonas planas también aumentan. |
| Interpretar una curva sobre valores codificados como una operación sobre luz | Identificar la codificación y distinguir valores de visualización de magnitudes radiométricas. |

#### 💡 Resumen

- Estiramiento y gamma aplican una curva por valor; la igualación global deriva su curva del histograma completo.
- CLAHE adapta el realce a regiones y limita su contraste local, pero puede hacer visible el ruido.
- El matching de histogramas acerca distribuciones globales a una referencia; no iguala por sí solo la escena.
- Evalúa color, saturación, ruido y la tarea final: el realce redistribuye intensidades, no recupera detalle perdido.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Presentar una imagen realzada como medición original | Conservar la imagen fuente y documentar transformación/params. |
| Ecualizar cada canal RGB por separado | Revisar cambios de color; considerar luminancia si corresponde. |
| Interpretar más contraste como más información | Comprobar saturación, ruido y detalle recuperable. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Histogramas y LUT](Vision-2D-adquisicion-y-fundamentos#user-content-23-histogramas-y-tablas-de-consulta) | Fundamento para interpretar distribuciones y aplicar transformaciones por valor. |
| [Segmentación por umbral](#41-umbralizacion-y-segmentacion-por-intensidad-o-color) | El realce cambia niveles y puede cambiar qué píxeles quedan a cada lado del umbral. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Histograms: Histogram Equalization](https://docs.opencv.org/4.12.0/d5/daf/tutorial_py_histogram_equalization.html) | CDF, ecualización global y CLAHE por *tiles* con límite de contraste. |
| [OpenCV — LUT operations](https://docs.opencv.org/4.x/d2/de8/group__core__array.html) | Aplicación de tablas de consulta a matrices. |
| [scikit-image — Histogram matching](https://scikit-image.org/docs/stable/api/skimage.exposure.html#skimage.exposure.match_histograms) | Especificación de la CDF de una imagen respecto a una distribución de referencia. |
| [Szeliski — Computer Vision: Algorithms and Applications](https://szeliski.org/Book/) | Formación radiométrica, respuesta de imagen y diferencia entre luz y valores codificados. |

<a id="34-derivadas-gradientes-y-deteccion-de-bordes"></a>
### 3.4. Derivadas, gradientes y detección de bordes

Una imagen cambia de intensidad a lo largo de sus filas y columnas. Las **derivadas espaciales** hacen más visibles esos cambios; las técnicas de borde combinan su respuesta con criterios para seleccionar y adelgazar candidatos. Un borde es evidencia de una discontinuidad, no una etiqueta que diga qué objeto la produjo.

#### Derivada discreta y signo

La imagen ya está muestreada, así que las derivadas se aproximan mediante diferencias entre píxeles vecinos. Por ejemplo, una diferencia central horizontal es `I_x(x,y) ≈ [I(x+1,y)-I(x-1,y)]/2`. En una zona constante la respuesta es cercana a cero; al cruzar un cambio, la derivada toma valores positivos o negativos según la dirección del cambio.

No se debe confundir **x** con fila: x avanza por columnas y y por filas. En imágenes, el eje y suele crecer hacia abajo, lo que afecta al signo visual de `I_y`.

#### Sobel: componentes, magnitud y dirección

Sobel combina una diferencia en el eje que interesa con cierto suavizado en el eje perpendicular. Sus respuestas `G_x` y `G_y` forman el gradiente `∇I = (G_x,G_y)`. La magnitud `M = sqrt(G_x² + G_y²)` estima la fuerza del cambio y `θ = atan2(G_y,G_x)` da su dirección. El gradiente apunta aproximadamente **normal al borde** —hacia el mayor aumento—; la línea del borde va en la dirección tangente, a 90°.

Las derivadas pueden ser negativas y exceder el rango de 8 bits. El ejemplo las calcula en coma flotante. Para mostrarlas, crea una copia visual simétrica alrededor de gris neutro; tomar el valor absoluto elimina el signo y normalizar modifica la escala, por lo que esas copias no deben reutilizarse como datos originales.

#### Laplaciana

La Laplaciana suma las derivadas de segundo orden: `∇²I = I_xx + I_yy`. Es una respuesta escalar: no aporta una orientación única del borde y reacciona a cambios de curvatura de intensidad. Puede mostrar respuestas de signos opuestos a ambos lados de una transición; sus cruces por cero se usan en ciertos métodos, normalmente después de suavizar. Al derivar dos veces, el ruido puede destacar mucho, por lo que conviene comparar la respuesta antes y después de un suavizado moderado.

![Entrada limpia y ruidosa, Sobel firmado, magnitud y orientación del gradiente, Laplaciana antes y después de suavizar, y máscara de referencia](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/4_Gradientes_Y_Laplaciana.png)

*En Sobel y la Laplaciana, gris representa respuesta cero y tonos claros/oscuros indican signos opuestos. La orientación se codifica con color; la intensidad del color se modula con la magnitud.*

#### Canny como cadena de decisiones

Canny combina varias operaciones para producir líneas de borde estrechas:

1. suaviza la imagen, normalmente con un filtro gaussiano;
2. calcula gradiente, magnitud y dirección;
3. aplica **supresión de no máximos**, conservando máximos locales a través de la dirección normal al borde;
4. usa un umbral alto para aceptar respuestas fuertes y uno bajo para descartar respuestas débiles;
5. con **histéresis**, conserva respuestas intermedias solo si están conectadas a bordes fuertes.

El suavizado establece la escala: uno más intenso elimina ruido y detalle fino. Los dos umbrales cambian el equilibrio entre bordes débiles perdidos y respuestas falsas aceptadas. No hay un par universal independiente del contraste, ruido, resolución y escala de la escena. El mapa de Canny sigue siendo un mapa de píxeles de borde: no separa regiones ni identifica objetos.

![Comparación de Canny para tres niveles de suavizado y tres pares de umbrales; F1 se calcula con tolerancia de dos píxeles](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/06_filtrado_convolucion/4_Canny_Suavizado_Y_Umbrales.png)

*Cada columna cambia el par de umbrales; cada fila cambia el suavizado gaussiano. La escena incluye ruido y bordes de referencia rasterizados, por eso los valores son propios de este experimento.*

#### 🧪 Ejemplo integrado

El [programa Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/06_filtrado_convolucion/python/4_gradientes_bordes.py) genera las figuras y compara 9 combinaciones de suavizado y umbrales. El [ejemplo C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/06_filtrado_convolucion/cpp/4_gradientes_bordes.cpp) calcula los rangos firmados de las derivadas y las mismas medidas de detección; ambos usan ruido determinista, pero generadores distintos.

| Suavizado σ | Umbrales bajo/alto | F1 (tolerancia 2 px) | Píxeles de borde en parche plano |
|---:|---:|---:|---:|
| 0 | 30/90 | 0,11 | 35,56 % |
| 0 | 100/200 | 0,46 | 3,94 % |
| 0,8 | 60/180 | 0,77 | 0,00 % |
| 1,6 | 60/180 | 0,64 | 0,00 % |

F1 compara los bordes detectados con los contornos conocidos de la máscara sintética, aceptando una tolerancia espacial de dos píxeles. La última columna cuenta cuántos píxeles del parche uniforme se etiquetan como borde; sirve como indicador local de respuestas espurias. En esta escena, suavizar y elevar umbrales reduce esas respuestas, pero un suavizado mayor pierde parte del detalle. No es una clasificación universal de parámetros.

Desde la raíz del repositorio principal:

```bash
OpenCV/.venv/bin/python OpenCV/06_filtrado_convolucion/python/4_gradientes_bordes.py --output-dir OpenCV/assets/06_filtrado_convolucion
cmake -S OpenCV/06_filtrado_convolucion/cpp -B /tmp/cv-3-4
cmake --build /tmp/cv-3-4
/tmp/cv-3-4/gradientes_bordes
```

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Mostrar una derivada firmada como 8 bits sin transformación explícita | Conservar el tipo flotante y etiquetar cualquier copia normalizada como visualización. |
| Interpretar la dirección del gradiente como dirección tangente del borde | El gradiente apunta aproximadamente perpendicular; rota 90° para obtener la tangente. |
| Aumentar el suavizado hasta que desaparezca todo el ruido | Revisar también líneas finas, esquinas y bordes de bajo contraste. |
| Ajustar Canny solo para que una imagen parezca limpia | Comprobar respuestas en regiones uniformes y bordes conocidos, con escala y umbrales documentados. |
| Tratar cada borde como un objeto | Combinar bordes con regiones, conectividad y contexto antes de interpretar una escena. |

#### 💡 Resumen

- Las derivadas detectan variaciones y su signo conserva la dirección del cambio.
- Sobel entrega componentes; su magnitud mide fuerza y su ángulo apunta normal al borde.
- La Laplaciana mide cambio de segundo orden y es sensible al ruido.
- Canny adelgaza y conecta candidatos mediante supresión de no máximos e histéresis.
- Suavizado y umbrales modifican qué escala y qué contraste aparecen; bordes no equivalen a objetos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Convolución, correlación y plantillas](Vision-2D-adquisicion-y-fundamentos#user-content-24-convolucion-correlacion-y-plantillas) | Explica los kernels que aproximan derivadas y suavizados. |
| [Ruido y filtrado espacial](#31-ruido-y-filtrado-espacial) | Ayuda a razonar sobre el suavizado previo y la pérdida de detalle. |
| [Contornos y Hough](#43-componentes-contornos-y-transformada-de-hough) | Usa evidencia de borde para construir contornos y proponer primitivas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Image Gradients](https://docs.opencv.org/4.12.0/d5/d0f/tutorial_py_gradients.html) | Sobel, Scharr, Laplaciana, magnitud, signo y visualización del gradiente. |
| [OpenCV — Canny Edge Detector](https://docs.opencv.org/4.13.0/da/d5c/tutorial_canny_detector.html) | Suavizado, gradiente, supresión de no máximos, doble umbral e histéresis. |
| [Canny, A Computational Approach to Edge Detection](https://doi.org/10.1109/TPAMI.1986.4767851) | Criterios originales de detección, localización y respuesta única. |

<a id="4-segmentacion-y-descripcion-de-regiones"></a>
## 4. Segmentación y descripción de regiones

La segmentación asigna píxeles a regiones según evidencia visual y criterios elegidos. Las medidas posteriores dependen tanto del método como de la calidad de la máscara.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["4.1 Umbral y color"] --> B["4.2 Regiones"]
    A --> C["4.3 Componentes y contornos"]
    B --> C
    C --> D["4.4 Morfología"]
    D --> E["4.5 Descriptores"]
    C --> E
    click A "#41-umbralizacion-y-segmentacion-por-intensidad-o-color" "Umbralización"
    click B "#42-segmentacion-basada-en-regiones" "Regiones"
    click C "#43-componentes-contornos-y-transformada-de-hough" "Componentes"
    click D "#44-morfologia-matematica" "Morfología"
    click E "#45-representacion-y-descriptores-de-forma-y-region" "Descriptores"
```

### 📚 Fuentes del apartado

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Image Processing](https://docs.opencv.org/4.x/d7/da8/tutorial_table_of_content_imgproc.html) | Umbral, morfología, contornos, Hough, histograma y segmentación. |
| [OpenCV — `imgproc` tutorial index](https://docs.opencv.org/4.x/d2/d96/tutorial_py_table_of_contents_imgproc.html) | Algoritmos disponibles y ejemplos de operación. |

<a id="41-umbralizacion-y-segmentacion-por-intensidad-o-color"></a>
### 4.1. Umbralización y segmentación por intensidad o color

La **umbralización** convierte una regla sobre los valores de píxel en una máscara. Una máscara binaria indica qué píxeles cumplen la regla; por sí sola no determina si forman un objeto ni qué clase semántica representan. Este apartado compara intensidad y color, y muestra cómo iluminación, histograma y parámetros condicionan el resultado.

#### Umbral global y método de Otsu

Con un **umbral global** `T`, todos los píxeles se comparan con el mismo valor. En binario directo se marca el lado superior (`I > T`); al invertir la polaridad, se marca el inferior. La elección depende de si el objeto es más claro o más oscuro que el fondo. Un mismo umbral puede separar bien una zona y tragarse otra cuando cambia la iluminación.

**Otsu** busca automáticamente un umbral global que maximice la separación estadística entre dos clases del histograma, expresada como varianza entre clases. No usa la posición de los píxeles: si el fondo tiene un gradiente amplio, varias poblaciones o intensidades que se solapan con el objeto, el umbral automático también puede clasificar mal. Conviene mirar el histograma junto con la máscara; el número elegido no es una garantía de segmentación correcta.

#### Umbral adaptativo e iluminación

El umbral adaptativo calcula un umbral local para cada píxel a partir de una vecindad. OpenCV ofrece el promedio local o un promedio ponderado gaussiano; en ambos casos resta una constante `C`. `blockSize` fija el tamaño de la vecindad y debe ser impar. Una vecindad demasiado pequeña puede seguir textura y ruido; una demasiado grande puede no representar la iluminación local. El signo y magnitud de `C` también cambian el área marcada.

Esta adaptación puede compensar variaciones lentas de luz si dentro de cada vecindad se mantiene un contraste útil entre objeto y fondo. No elimina sombras con bordes complejos, texturas similares al objeto ni falta de contraste. El tamaño de ventana y `C` se deben validar en más de una región y escena.

![Entrada sintética con gradiente de iluminación, máscara de referencia, umbral global, Otsu, dos umbrales adaptativos, errores y el histograma con los umbrales globales](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/1_Umbrales_Intensidad.png)

*Verde: píxeles de referencia recuperados; rojo: píxeles de referencia perdidos; amarillo: fondo incluido como falso positivo. En esta escena Otsu escoge 122, pero el gradiente de fondo ocupa intensidades que se solapan con el objeto.*

#### Máscaras por color

También se puede umbralizar un canal o una combinación de rangos. En BGR/RGB los canales mezclan información de color y brillo; HSV permite definir intervalos de matiz, saturación y valor, y `inRange` crea una máscara para píxeles dentro de esos límites. El matiz de OpenCV tiene un rango discreto y circular: los colores rojos cercanos a sus dos extremos requieren dos intervalos y combinar sus máscaras. Con baja saturación, el matiz es inestable; la sombra puede cambiar saturación/valor aunque el material sea el mismo.

![Segmentación HSV de un disco rojo parcialmente sombreado; un rectángulo rojo distractor también satisface el intervalo y queda incluido](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/1_Umbral_Color_HSV.png)

El ejemplo incluye un distractor del mismo color para mostrar el límite semántico: una regla por color marca ambos. Una máscara puede tener falsos positivos, agujeros o fragmentos. Componentes y morfología pueden ayudar a refinarla, pero cualquier cambio también altera área, conectividad y medidas posteriores. La segmentación semántica aprendida es otra tarea: predice clases a partir de ejemplos de entrenamiento; un umbral fijo codifica una regla definida a mano.

#### 🧪 Ejemplo integrado

Los programas Python y C++17 generan dos escenas sintéticas con máscaras de referencia: una gris con gradiente de fondo y objetos oscuros, y otra con un disco rojo sombreado y un distractor rojo. Comparan umbral global fijo, Otsu, adaptativo por media y gaussiano y un rango HSV. Informan precisión, recall, F1 e IoU; el porcentaje FP es la fracción de los píxeles de fondo etiquetados como primer plano. Son medidas contra estas máscaras sintéticas, no un ajuste universal.

En la escena gris, los resultados Python son:

| Método | Umbral / parámetros | Precisión | Recall | F1 | IoU | Fondo marcado como objeto |
|---|---:|---:|---:|---:|---:|---:|
| Global binario inverso | `T = 90` | 0,328 | 1,000 | 0,494 | 0,328 | 17,11 % |
| Otsu binario inverso | `T = 122` | 0,168 | 1,000 | 0,288 | 0,168 | 41,26 % |
| Adaptativo por media | `blockSize = 61`, `C = 4` | 0,916 | 1,000 | 0,956 | 0,916 | 0,76 % |
| Adaptativo gaussiano | `blockSize = 61`, `C = 4` | 1,000 | 0,941 | 0,970 | 0,941 | 0,00 % |

El intervalo HSV del ejemplo obtiene F1 `0,802` e IoU `0,670` frente a la máscara que contiene solo el disco: el rectángulo distractor genera falsos positivos. La escena está construida para exhibir supuestos y fallos; no concluyas que el umbral adaptativo siempre supera a Otsu ni que estos parámetros sirven para otra cámara.

Desde la raíz del repositorio principal:

```bash
OpenCV/.venv/bin/python OpenCV/10_segmentacion/python/1_umbralizacion.py --output-dir OpenCV/assets/10_segmentacion
cmake -S OpenCV/10_segmentacion/cpp -B /tmp/cv-4-1
cmake --build /tmp/cv-4-1
/tmp/cv-4-1/umbralizacion
```

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Interpretar una máscara como objeto o clase reconocida | Verificar conectividad y contexto; la regla solo separa valores que cumplen el criterio. |
| Suponer que Otsu encuentra el umbral correcto en cualquier histograma | Contrastar el valor, la forma del histograma y la máscara espacial, sobre todo con fondo multimodal o gradiente. |
| Usar un umbral global bajo iluminación desigual | Inspeccionar distintas zonas o comparar una regla local; no asumir que lo adaptativo resolverá cualquier textura. |
| Elegir `blockSize` o `C` sin comprobar escalas | Revisar el tamaño de objeto, textura y variación de luz en regiones distintas. |
| Umbralizar HSV sin comprobar rango y saturación | Consultar la escala del canal de OpenCV y probar también zonas sombreadas/de baja saturación. |
| Esperar que un intervalo de color distinga dos objetos del mismo color | Añadir evidencia espacial, conectividad u otros criterios y validar la escena completa. |

#### 💡 Resumen

- El umbral crea una máscara según valores de intensidad o color; no reconoce objetos.
- Un umbral global aplica la misma regla en toda la imagen; Otsu la elige del histograma, pero tampoco usa información espacial.
- El umbral adaptativo estima decisiones locales y depende de ventana, constante, contraste y textura.
- HSV y `inRange` expresan rangos de color con facilidad, aunque sombra, saturación y distractores alteran la máscara.
- Compara con una referencia o inspección antes de usar la máscara para medir regiones.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Canales y espacios de color](Vision-2D-adquisicion-y-fundamentos#user-content-21-canales-y-espacios-de-color) | Permite elegir y comprobar el rango de cada canal antes de segmentar por color. |
| [Histograma](Vision-2D-adquisicion-y-fundamentos#user-content-23-histogramas-y-tablas-de-consulta) | Ayuda a evaluar si el histograma global sugiere clases separables. |
| [Componentes, contornos y Hough](#43-componentes-contornos-y-transformada-de-hough) | Analiza conectividad y límites de regiones obtenidas como máscaras. |
| [Morfología matemática](#44-morfologia-matematica) | Refina algunas máscaras, con posibles cambios de forma y medida. |
| [Detección, clasificación y segmentación con YOLO](Deteccion-visual-con-YOLO#1-1-deteccion-clasificacion-y-segmentacion) | Contrasta reglas de píxel hechas a mano con predicciones de clase aprendidas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Image Thresholding](https://docs.opencv.org/4.13.0/d7/d4d/tutorial_py_thresholding.html) | `threshold`, `adaptiveThreshold`, polaridad, métodos locales y Otsu. |
| [OpenCV 4.13 — Thresholding Operations using `inRange`](https://docs.opencv.org/4.13.0/da/d97/tutorial_threshold_inRange.html) | Conversión a HSV y selección de un intervalo multicanal. |
| [Otsu, A Threshold Selection Method from Gray-Level Histograms](https://doi.org/10.1109/TSMC.1979.4310076) | Criterio estadístico para elegir un umbral a partir del histograma. |

<a id="42-segmentacion-basada-en-regiones"></a>
### 4.2. Segmentación basada en regiones

Una región se forma agrupando píxeles que cumplen un criterio de similitud y/o conectividad. Los métodos regionales expresan criterios distintos: algunos parten de semillas y se expanden, otros dividen o fusionan áreas, y otros agrupan muestras por sus características. Sus etiquetas describen la partición calculada; no nombran objetos ni clases semánticas.

![Esquema de crecimiento desde una semilla, watershed con marcadores, agrupación K-means por color y superpíxeles locales](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/2_Conceptos_De_Segmentacion_Regional.png)

#### Crecimiento desde semillas y división/fusión

El **crecimiento de regiones** parte de una o varias semillas y añade vecinos que pasan una regla local: por ejemplo, que su intensidad difiera menos de una tolerancia. La conectividad (4 u 8 vecinos en una imagen 2D) importa: píxeles parecidos pero desconectados no se incorporan automáticamente a la misma región. `floodFill` es una operación práctica de relleno conectado con tolerancias; el resultado cambia con la semilla, la conectividad y la regla de similitud. Una tolerancia grande puede atravesar una frontera débil y provocar *leakage*.

En la **división/fusión**, una regla de homogeneidad guía una estrategia distinta: dividir una región si no cumple el criterio y, en una etapa posterior, fusionar regiones vecinas compatibles. La medida —rango, varianza, color o textura— determina qué significa «homogéneo». Una partición quadtree sencilla puede dejar bloques visibles; fusionar de más puede borrar límites importantes.

#### Watershed y marcadores

Watershed interpreta una imagen de relieve (por ejemplo, gradiente o distancia) como una superficie. Las etiquetas se propagan desde mínimos/semillas y las líneas donde se encuentran forman fronteras. En imágenes ruidosas aparecen muchos mínimos y la partición puede sobresegmentar; en objetos que se tocan, un umbral binario puede producir un solo componente aunque haya varios objetos.

En la variante **controlada por marcadores**, se indica qué píxeles son fondo seguro, qué zonas pertenecen a cada objeto y cuáles aún son desconocidas. La transformada de distancia permite buscar máximos interiores para proponer semillas en una máscara binaria. Los marcadores de fondo/objeto y la imagen de relieve condicionan la salida; una sola semilla puede fusionar objetos tocándose y muchas semillas pueden crear regiones de más. OpenCV representa las fronteras resultantes con la etiqueta `-1`.

![Umbral y componentes conectadas frente a watershed con dos semillas, una semilla o cuatro semillas; la referencia distingue dos objetos solapados](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/2_Watershed_Y_Semillas.png)

*En la escena sintética, el umbral produce una componente. Dos semillas separan los objetos; una los deja unidos y cuatro dividen cada uno. Los colores identifican regiones y la línea amarilla muestra la frontera de watershed.*

#### Agrupación por características y superpíxeles

**K-means** agrupa vectores de rasgos —por ejemplo, color— minimizando su distancia a centros de grupo. No impone por sí mismo conectividad espacial: píxeles lejanos con valores parecidos pueden compartir etiqueta. Añadir coordenadas `(x,y)` introduce una preferencia espacial, pero sus escalas y pesos cambian la distancia que se optimiza. La inicialización y el número `K` también influyen. Los clústeres siguen siendo grupos de datos, no clases «coche» o «pared».

Los **superpíxeles** agrupan píxeles vecinos en unidades locales compactas que suelen aproximar algunos bordes de imagen. SLIC adapta K-means para considerar color y posición, y permite controlar el tamaño/regularidad de las regiones. Reduce unidades de procesamiento y reemplaza la rejilla rígida de píxeles, pero una región puede cruzar un borde o partir un objeto; no equivale a una instancia ni a una clase. La implementación SLIC de OpenCV vive en el módulo adicional `ximgproc`; aquí se presenta conceptualmente para mantener el ejemplo ejecutable con el OpenCV base.

#### 🧪 Ejemplo integrado

El [programa Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/10_segmentacion/python/2_segmentacion_regiones.py) y su [versión C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/10_segmentacion/cpp/2_segmentacion_regiones.cpp) generan dos discos de intensidad similar que se solapan y una referencia con sus dos regiones geométricas. Comparan el umbral binario con componentes conectadas y tres configuraciones de marcadores watershed: dos semillas de objeto, una semilla y cuatro semillas. El caso de dos semillas separa el cuello débil; los otros ilustran fusión y sobresegmentación.

La tabla usa la media de IoU después de una asignación uno a uno entre regiones predichas y objetos de referencia. El número de regiones muestra directamente el caso de fusión o división:

| Método | Regiones predichas | Media IoU por objeto |
|---|---:|---:|
| Umbral + componentes | 1 | 0,251 |
| Watershed con 2 semillas | 2 | 0,970 |
| Watershed con 1 semilla | 1 | 0,248 |
| Watershed con 4 semillas | 4 | 0,536 |

Son resultados de una escena sintética diseñada para aislar el efecto de los marcadores, no una comparación general de algoritmos. La figura conceptual contrasta además conectividad en crecimiento, grupos K-means que pueden estar dispersos y superpíxeles locales.

Desde la raíz del repositorio principal:

```bash
OpenCV/.venv/bin/python OpenCV/10_segmentacion/python/2_segmentacion_regiones.py --output-dir OpenCV/assets/10_segmentacion
cmake -S OpenCV/10_segmentacion/cpp -B /tmp/cv-4-2
cmake --build /tmp/cv-4-2
/tmp/cv-4-2/segmentacion_regiones
```

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que una región crecida no puede escapar del objeto | Comprobar tolerancia, conectividad y fronteras débiles; una semilla puede filtrarse a otra zona. |
| Tratar los marcadores como detalles sin efecto en watershed | Verificar que hay una semilla por objeto que se quiere separar y suficiente información de fondo. |
| Confundir grupos K-means con regiones conectadas | Revisar conectividad: un mismo clúster de color puede aparecer en zonas separadas. |
| Llamar objeto a cada superpíxel | Tratarlo como unidad local de preprocesamiento, no como instancia semántica. |
| Interpretar una métrica sintética como rendimiento general | Variar contraste, ruido, tamaño de objeto, semilla y parámetros antes de extrapolar. |

#### 💡 Resumen

- Crecimiento, división/fusión, watershed y clustering definen regiones mediante criterios diferentes.
- Las semillas, la conectividad y la homogeneidad controlan qué píxeles se agrupan.
- En watershed, marcadores insuficientes pueden fusionar objetos; marcadores excesivos pueden sobresegmentarlos.
- K-means agrupa rasgos sin imponer conectividad; SLIC añade vecindad espacial para producir superpíxeles compactos.
- Una región calculada no identifica por sí misma un objeto o su significado.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Umbralización por intensidad o color](#41-umbralizacion-y-segmentacion-por-intensidad-o-color) | Proporciona máscaras y reglas de similitud que pueden iniciar una segmentación regional. |
| [Componentes, contornos y Hough](#43-componentes-contornos-y-transformada-de-hough) | Describe conectividad y fronteras de las regiones resultantes. |
| [Morfología matemática](#44-morfologia-matematica) | Puede preparar marcadores o refinar máscaras, con cambios de forma que deben validarse. |
| [Detección, clasificación y segmentación con YOLO](Deteccion-visual-con-YOLO#1-1-deteccion-clasificacion-y-segmentacion) | Contrasta regiones geométricas con máscaras predichas para instancias/clases. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Image Segmentation with Distance Transform and Watershed](https://docs.opencv.org/4.13.0/d2/dbd/tutorial_distance_transform.html) | Distancia a fondo, generación de semillas y ejecución marker-controlled de watershed. |
| [OpenCV — Clustering (`kmeans`)](https://docs.opencv.org/4.8.0/d5/d38/group__core__cluster.html) | Entrada de muestras, número de grupos y asignación a centros en K-means. |
| [OpenCV — Superpixels (`ximgproc`)](https://docs.opencv.org/4.10.0/df/d6c/group__ximgproc__superpixel.html) | SLIC, tamaño de región y parámetro de regularidad; API perteneciente al módulo adicional. |
| [Achanta et al., SLIC Superpixels Compared to State-of-the-Art Superpixel Methods](https://doi.org/10.1109/TPAMI.2012.120) | Formulación SLIC y evaluación de adherencia a fronteras, eficiencia y segmentación posterior. |

<a id="43-componentes-contornos-y-transformada-de-hough"></a>
### 4.3. Componentes, contornos y transformada de Hough

Una máscara segmentada es una matriz de píxeles; componentes conexas, contornos y Hough extraen de ella descripciones distintas. Las dos primeras describen regiones y sus fronteras. Hough busca primitivas geométricas que expliquen puntos de borde. Ninguna de estas salidas identifica por sí sola el objeto o su significado.

#### Componentes conexas: regiones de una máscara

`connectedComponentsWithStats` asigna una etiqueta entera a cada conjunto de píxeles de primer plano conectado. La etiqueta `0` se reserva al fondo. La conectividad de 4 considera vecinos horizontales/verticales; la de 8 añade los diagonales, por lo que dos regiones que solo se tocan en una esquina pueden ser una o dos componentes según la elección. La función también devuelve área en píxeles, caja alineada con los ejes y centroide.

Una componente es una región de la máscara, no necesariamente un objeto: el umbral puede unir dos objetos, romper uno en fragmentos o dejar ruido aislado. La conectividad, la resolución y la calidad de la segmentación condicionan el recuento y las medidas.

#### Contornos: fronteras y jerarquía

`findContours` recibe una máscara binaria en la que el primer plano es blanco y el fondo negro. Devuelve curvas ordenadas de píxeles de frontera y, según el modo de recuperación, relaciones de contorno exterior e interior. `RETR_EXTERNAL` conserva solo los exteriores; `RETR_TREE` representa la jerarquía completa de anidamiento. `CHAIN_APPROX_SIMPLE` comprime tramos rectos sin guardar cada píxel intermedio.

De un contorno pueden obtenerse área, perímetro (`arcLength`), caja (`boundingRect`) y momentos. Los momentos espaciales permiten calcular un centroide si el momento de orden cero no es nulo. Estas medidas resumen la forma en coordenadas de imagen; para expresarlas en unidades físicas hace falta calibración y una geometría de medida adecuada.

El área del contorno es el área de un polígono trazado por puntos de frontera, mientras que las estadísticas de componentes cuentan muestras de la máscara. Por rasterización y convención de frontera sus valores no tienen por qué coincidir. En regiones con huecos, también hay que considerar los contornos interiores y su jerarquía.

Para medir un objeto concreto, primero se selecciona una región de interés (ROI) y se comprueba que la máscara corresponde a ese objeto. Una caja orientada a ejes facilita recortar, pero puede incluir fondo u otros objetos. Las coordenadas y distancias siguen expresadas en píxeles hasta que se calibra una escala o el plano de medida.

![La máscara binaria se etiqueta como tres componentes bajo conectividad 8; RETR_TREE devuelve cuatro contornos porque el anillo tiene una frontera interior](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/3_Componentes_Y_Contornos.png)

*La pareja de cuadrados que se toca en diagonal forma una componente con conectividad 8. El anillo tiene un único componente de primer plano, pero dos fronteras: exterior e interior.*

#### Hough: primitivas geométricas desde bordes

Para una recta, Hough usa la forma normal `ρ = x cos θ + y sin θ`. Cada píxel de borde aporta votos a las rectas que podrían pasar por él; los máximos del acumulador son candidatos. La variante estándar (`HoughLines`) devuelve parámetros de rectas, mientras que `HoughLinesP` propone segmentos con extremos. Un detector de bordes como Canny suele preceder a la transformada.

Los parámetros fijan resolución de `ρ` y `θ`, votos mínimos, longitud mínima y separación máxima para unir fragmentos. Cambiarlos puede añadir detecciones, unir líneas distintas, dividir una misma línea o dejar falsos positivos. Una circunferencia requiere centro y radio; `HoughCircles` restringe la búsqueda a esa familia, también con parámetros de sensibilidad, separación y rango de radios. Bordes curvos, reflejos o ruido pueden generar propuestas que no corresponden a un objeto circular real.

![Canny aporta evidencia de borde; HoughLinesP propone segmentos, incluidos fragmentos espurios sobre círculos, y HoughCircles propone centro y radio](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/3_Hough_Lineas_Y_Circulos.png)

*En esta escena Hough detecta las dos circunferencias dibujadas y también algunos segmentos sobre sus arcos: la salida geométrica requiere inspección y selección de parámetros.*

#### 🧪 Ejemplo integrado

El [programa Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/10_segmentacion/python/3_componentes_contornos_hough.py) y su [versión C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/10_segmentacion/cpp/3_componentes_contornos_hough.cpp) generan dos escenas sintéticas. La primera contiene un rectángulo, un anillo con hueco y dos cuadrados que se tocan en diagonal. La segunda incluye líneas fragmentadas y dos círculos. El programa etiqueta componentes con conectividad 8, obtiene contornos con jerarquía `RETR_TREE`, calcula medidas y aplica Canny, `HoughLinesP` y `HoughCircles`.

En la escena de regiones, las estadísticas encuentran tres componentes y cuatro contornos, contando la frontera interior del anillo. En la escena geométrica, con los parámetros fijados en el código se obtienen diez segmentos y dos círculos. Algunos segmentos se superponen a arcos circulares: son una demostración de falsos positivos del detector, no de líneas físicas en la escena. El CSV guarda cajas, áreas, perímetros, centroides, relación padre-hijo y primitivas propuestas.

| Observación en la escena sintética | Resultado |
|---|---:|
| Componentes con conectividad 8 | 3 |
| Contornos recuperados con `RETR_TREE` | 4, uno interior al anillo |
| Área del anillo según `connectedComponentsWithStats` | 8 596 píxeles |
| Área poligonal de sus contornos exterior/interior | 10 392 / 2 032 píxeles² |
| Segmentos propuestos por `HoughLinesP` | 10 |
| Círculos propuestos por `HoughCircles` | 2 |

La diferencia entre las áreas del anillo muestra por qué se debe indicar qué representación se está midiendo. Los parámetros y las versiones de OpenCV afectan a las propuestas Hough.

Desde la raíz del repositorio principal:

```bash
OpenCV/.venv/bin/python OpenCV/10_segmentacion/python/3_componentes_contornos_hough.py --output-dir OpenCV/assets/10_segmentacion
cmake -S OpenCV/10_segmentacion/cpp -B /tmp/cv-4-3
cmake --build /tmp/cv-4-3 --target componentes_contornos_hough
/tmp/cv-4-3/componentes_contornos_hough OpenCV/assets/10_segmentacion
```

Los conteos y medidas corresponden a esta escena sintética y a las versiones utilizadas; no estiman exactitud en imágenes reales.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Asumir que cada componente equivale a un objeto | Revisar uniones, fragmentos, ruido y conectividad de la máscara. |
| Comparar área de contorno y área de componente como si contaran lo mismo | Indicar si se cuentan píxeles o área del polígono y revisar huecos/jerarquía. |
| Ignorar contornos interiores | Elegir un modo de recuperación adecuado y recorrer la relación padre-hijo. |
| Interpretar cada propuesta Hough como una primitiva real | Inspeccionar evidencia, duplicados, falsos positivos y sensibilidad a parámetros. |
| Medir en píxeles como si fueran unidades físicas | Calibrar la cámara y justificar el plano/escala de medida. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Bordes](#34-derivadas-gradientes-y-deteccion-de-bordes) | Canny y los gradientes aportan evidencia a Hough y a la búsqueda de fronteras. |
| [Umbralización](#41-umbralizacion-y-segmentacion-por-intensidad-o-color) y [segmentación regional](#42-segmentacion-basada-en-regiones) | Proporcionan las máscaras cuyas etiquetas y límites se analizan aquí. |
| [Morfología matemática](#44-morfologia-matematica) | Puede corregir pequeños defectos de máscara antes de medir, alterando también la forma. |
| [Descriptores de forma](#45-representacion-y-descriptores-de-forma-y-region) | Resume contornos y regiones mediante características geométricas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Structural Analysis and Shape Descriptors](https://docs.opencv.org/4.13.0/d3/dc0/group__imgproc__shape.html) | Estadísticas de componentes conectadas, cajas, conectividad y firma de las funciones de contornos. |
| [OpenCV 4.13 — Contours: Getting Started](https://docs.opencv.org/4.13.0/d4/d73/tutorial_py_contours_begin.html) | Máscara binaria, modos de recuperación, jerarquía y aproximación de contornos. |
| [OpenCV 4.13 — Contour Features](https://docs.opencv.org/4.13.0/dd/d49/tutorial_py_contour_features.html) | Área, perímetro, momentos, centroide y aproximación poligonal. |
| [OpenCV 4.13 — Hough Line Transform](https://docs.opencv.org/4.13.0/d9/db0/tutorial_hough_lines.html) | Forma normal de la recta y variantes estándar/probabilística. |
| [OpenCV 4.13 — Hough Circle Transform](https://docs.opencv.org/4.13.0/d4/d70/tutorial_hough_circle.html) | Modelo de centro/radio y parámetros de detección de círculos. |

<a id="44-morfologia-matematica"></a>
### 4.4. Morfología matemática

La **morfología matemática** describe formas mediante operaciones locales guiadas por un **elemento estructurante**: una pequeña máscara que fija qué vecindad se examina alrededor de cada píxel. Aquí se usa principalmente una máscara binaria con primer plano blanco y fondo negro. En escala de grises, las operaciones también pueden leerse como mínimos y máximos locales, pero el ejemplo integrado se centra en formas binarias.

El elemento fija una forma, tamaño, ancla y escala. Una cruz, un rectángulo y una elipse no inspeccionan la misma vecindad; un tamaño mayor afecta estructuras más anchas. El resultado también depende del borde de la imagen, de la polaridad y del número de iteraciones.

#### Erosión, dilatación, apertura y cierre

- **Erosión:** conserva un píxel blanco cuando el elemento activo cabe dentro del primer plano. Contrae regiones, puede quitar objetos finos y ampliar huecos.
- **Dilatación:** añade píxeles allí donde el elemento activo toca el primer plano. Expande regiones, puede cerrar huecos pequeños y unir objetos próximos.
- **Apertura:** erosión seguida de dilatación con el mismo elemento. Suele retirar detalles pequeños sin recuperar los que la erosión eliminó; puede borrar trazos finos.
- **Cierre:** dilatación seguida de erosión con el mismo elemento. Suele tapar huecos y conectar separaciones pequeñas; puede unir dos objetos.

La forma verbal «suele» importa: el efecto depende de la geometría concreta del objeto y del elemento, no solo de su área. La forma/escala no es una perilla neutral para limpiar ruido.

#### Gradiente morfológico

El **gradiente morfológico** es la diferencia entre dilatación y erosión. Resalta la banda de frontera asociada al elemento elegido. No es el gradiente de intensidad calculado mediante derivadas: responde a cambios de forma local y puede tener distinto grosor según el elemento estructurante.

![La máscara de entrada y las salidas de erosión, dilatación, apertura, cierre y gradiente para varios tamaños y formas de elemento estructurante](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/4_Comparativa_Morfologia.png)

*La comparación usa la misma máscara sintética. Apertura elíptica elimina trazos/puntos pequeños; cierre elíptico grande acerca dos discos hasta unirlos.*

#### Hit-or-miss, esqueleto y envolvente convexa

**Hit-or-miss** busca una configuración local exacta: el elemento especifica qué vecindario debe pertenecer al primer plano, cuál al fondo y qué posiciones no restringe. Es útil para localizar patrones concretos, como un extremo, pero es sensible a orientación, ruido y anchura del trazo; no clasifica objetos.

Un **esqueleto morfológico** reduce una región a una representación fina mediante erosiones sucesivas y la acumulación de las capas que desaparecen en cada iteración. El resultado depende del elemento y del algoritmo; no debe confundirse con un eje medial geométrico único. El adelgazamiento busca una forma fina conservando propiedades topológicas bajo reglas específicas; la poda elimina ramas pequeñas seleccionadas. El ejemplo usa un esqueleto morfológico sencillo y solo ilustra el concepto.

La **envolvente convexa** es el menor contorno convexo que contiene una forma. Simplifica la envoltura exterior, pero rellena concavidades; puede servir como descriptor geométrico y perder información importante de la forma.

![Ejemplos acotados de hit-or-miss, esqueleto morfológico y envolvente convexa que muestra la concavidad rellenada](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/4_HitMiss_Esqueleto_Envolvente.png)

*Hit-or-miss encuentra una posición que cumple el patrón; el esqueleto es una representación fina dependiente del algoritmo; la zona naranja es la concavidad que absorbe la envolvente convexa.*

#### 🧪 Ejemplo integrado

El [programa Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/10_segmentacion/python/4_morfologia_matematica.py) y su [versión C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/10_segmentacion/cpp/4_morfologia_matematica.cpp) usan una máscara sintética con un hueco, trazos finos, objetos cercanos y puntos aislados. Comparan elementos rectangulares, en cruz y elípticos de 3, 7 y 15 píxeles para erosión/dilatación, apertura y cierre; también calculan gradiente morfológico. Python genera las figuras y el CSV; C++ escribe las mismas métricas.

La animación recorre una máscara pequeña y muestra cómo se decide el valor de cada píxel de salida al desplazar un elemento 3×3. El borde de esa cuadrícula didáctica queda fuera del recorrido para aislar la decisión local; las escenas comparativas son mayores y distintas.

![Animación del barrido del elemento estructurante para erosión y dilatación](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/4_Erosion_Dilatacion_PasoAPaso.gif)

En la escena sintética, se registran estos cambios:

| Operación | Área (píxeles) | Perímetro externo (px) | Componentes 8 |
|---|---:|---:|---:|
| Entrada | 23 776 | 1 401,39 | 10 |
| Apertura, cruz 3×3 | 23 766 | 1 395,53 | 10 |
| Apertura, elipse 7×7 | 22 937 | 1 030,82 | 4 |
| Apertura, rectángulo 15×15 | 22 693 | 960,39 | 4 |
| Cierre, elipse 7×7 | 23 796 | 1 399,04 | 10 |
| Cierre, elipse 15×15 | 23 994 | 1 405,67 | 9 |

En esta máscara, la apertura elíptica reduce objetos pequeños y trazos hasta cambiar el recuento de componentes. El cierre elíptico mayor conecta las dos formas circulares próximas. Son resultados de este patrón sintético; no prescriben un kernel para datos reales.

Desde la raíz del repositorio principal:

```bash
OpenCV/.venv/bin/python OpenCV/10_segmentacion/python/4_morfologia_matematica.py --output-dir OpenCV/assets/10_segmentacion
cmake -S OpenCV/10_segmentacion/cpp -B /tmp/cv-4-4
cmake --build /tmp/cv-4-4 --target morfologia_matematica
/tmp/cv-4-4/morfologia_matematica OpenCV/assets/10_segmentacion
```

La tabla completa está en [`4_metricas_morfologia.csv`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/10_segmentacion/4_metricas_morfologia.csv). El entorno Python fija Pillow para regenerar el GIF; los ejemplos C++ no dependen de Pillow.

**Resumen.** El elemento estructurante fija la forma y escala de la operación. Erosión/dilatación producen cambios base; apertura/cierre combinan esos cambios; las operaciones avanzadas reconocen patrones o resumen forma bajo supuestos concretos. Hay que medir la máscara antes y después si luego se estiman dimensiones o topología.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Elegir un tamaño de kernel sin compararlo con la estructura observada | Relacionar tamaño/orientación del elemento con los trazos, huecos y separaciones que se quieren conservar. |
| Aplicar apertura/cierre y asumir que solo quita ruido | Revisar objetos finos, huecos, conexiones y componentes antes de medir. |
| Interpretar el gradiente morfológico como derivada de intensidad | Recordar que resulta de dilatación menos erosión y depende del elemento. |
| Aplicar hit-or-miss a una imagen gris o con polaridad invertida | Preparar una máscara binaria y definir explícitamente patrón y fondo esperado. |
| Tratar el esqueleto o la envolvente convexa como una forma equivalente | Reconocer que el esqueleto depende del algoritmo y la envolvente rellena concavidades. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Umbralización](#41-umbralizacion-y-segmentacion-por-intensidad-o-color) | Genera máscaras binarias que pueden refinarse con operaciones morfológicas. |
| [Componentes y contornos](#43-componentes-contornos-y-transformada-de-hough) | Permite cuantificar cómo cambia el área, el perímetro y la conectividad tras la operación. |
| [Descriptores de forma](#45-representacion-y-descriptores-de-forma-y-region) | Usa el esqueleto y medidas de región como representaciones y descriptores. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Eroding and Dilating](https://docs.opencv.org/4.13.0/db/df6/tutorial_erosion_dilatation.html) | Erosión, dilatación, forma/tamaño del elemento y ancla. |
| [OpenCV 4.13 — More Morphology Transformations](https://docs.opencv.org/4.13.0/d3/dbe/tutorial_opening_closing_hats.html) | Composición de apertura/cierre y gradiente morfológico. |
| [OpenCV 4.13 — Hit-or-Miss](https://docs.opencv.org/4.13.0/db/d06/tutorial_hitOrMiss.html) | Configuración binaria de primer plano/fondo para buscar un patrón. |
| [OpenCV 4.13 — Contour Features](https://docs.opencv.org/4.13.0/dd/d49/tutorial_py_contour_features.html) | API de envolvente convexa aplicada a contornos. |
| [Lam, Lee y Suen, “Thinning Methodologies: A Comprehensive Survey”](https://doi.org/10.1109/34.161346) | Familias, condiciones y límites de algoritmos de adelgazamiento. |

<a id="45-representacion-y-descriptores-de-forma-y-region"></a>
### 4.5. Representación y descriptores de forma y región

Una vez obtenida una máscara, aún hay que decidir **cómo representar la región** y **qué medir**. Una representación conserva una estructura geométrica; un descriptor la resume en un conjunto menor de valores. Ninguno de los dos, por sí solo, asigna una clase como «taza» o «persona»: esa decisión pertenece a una tarea de reconocimiento.

#### Representaciones de forma

- **Contorno:** secuencia ordenada de píxeles de la frontera. Puede guardarse como coordenadas o como **código de cadena**, que registra direcciones entre puntos vecinos. El contorno facilita medir el borde, pero depende de la segmentación y de cómo se muestrea.
- **Aproximación poligonal:** sustituye tramos del contorno por segmentos y reduce vértices. En `approxPolyDP`, la tolerancia `epsilon` controla cuánto puede separarse la aproximación del contorno; una tolerancia alta simplifica más y puede borrar detalles.
- **Firma radial:** representa la distancia entre un centro elegido y el contorno según el ángulo. Un cambio del centro altera la firma; para comparar orientaciones también se requiere fijar o normalizar el ángulo inicial.
- **Esqueleto o adelgazamiento:** reduce una región a trazos finos para exponer ramificaciones y conectividad. El adelgazamiento de Zhang–Suen es un algoritmo concreto; su resultado no es necesariamente el eje medial por distancia, y la selección de ramas pequeñas puede ser sensible a ruido.

![Una máscara y distintas representaciones: contornos, aproximación, caja y centroide, adelgazamiento Zhang-Suen y firma radial](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/5_Representaciones_Y_Descriptores.png)

*La aproximación cambia con su tolerancia; la firma radial depende del centro; el adelgazamiento resume la estructura fina y pierde el grosor original.*

#### Descriptores de región y contorno

Para una máscara binaria $I(x,y)$, los momentos espaciales se definen como $m_{pq}=\sum_{x,y} x^p y^q I(x,y)$. El momento $m_{00}$ cuenta píxeles de primer plano; el centroide es $(m_{10}/m_{00}, m_{01}/m_{00})$. Los momentos centrales trasladan el origen al centroide y los normalizados compensan escala en determinadas expresiones. Los siete invariantes de Hu combinan esos momentos para que, en el modelo continuo, la forma no dependa de traslación, rotación y escala; el séptimo cambia de signo ante reflexión. En una imagen rasterizada hay diferencias por resolución, interpolación y segmentación.

| Descriptor | Qué resume | Qué transformación o decisión le afecta |
|---|---|---|
| Área | Cantidad de píxeles de la región o área geométrica del contorno. | La escala cambia el área con el cuadrado del factor; `countNonZero` y `contourArea` usan convenciones distintas en una frontera digital. |
| Perímetro | Longitud aproximada de una frontera cerrada. | Es sensible a orientación de la rejilla, resolución, detalle y regla de extracción del contorno. |
| Centroide | Centro de masa de píxeles o polígono. | Se desplaza junto con la forma; su posición es **equivariante** a traslación, no invariante. |
| Caja y relación de aspecto | Extensión horizontal/vertical de la región y cociente ancho/alto. | La caja alineada con los ejes puede cambiar al rotar el objeto. Una caja orientada requiere otra definición. |
| Compacidad $4\pi A/P^2$ | Relación entre área y perímetro; para un círculo geométrico ideal vale 1. | Es adimensional e invariante a escala en el continuo, pero el perímetro digital, el ruido y los huecos pueden alterarla. |
| Momentos de Hu | Siete resúmenes de la distribución binaria basados en momentos centrales normalizados. | La invariancia teórica no elimina errores de rasterización; el signo del séptimo distingue reflexión. Sus valores pueden abarcar escalas numéricas muy distintas. |
| Componentes y huecos | Estructura topológica de la máscara. | Una perturbación de pocos píxeles puede crear conexiones, componentes o cavidades. Hay que declarar la conectividad usada. |

En el ejercicio, los componentes se cuentan con conectividad 8 y los huecos se obtienen de la jerarquía de contornos. Si se calcula el número de Euler como componentes menos huecos, ambas medidas deben seguir una convención de conectividad compatible.

#### Textura: intensidad y disposición espacial

El histograma cuenta niveles de intensidad, pero olvida dónde aparecen. La matriz de coocurrencia de niveles de gris (GLCM) cuenta pares de intensidades a una separación y orientación elegidas. Por ejemplo, estos dos parches tienen el mismo histograma —ocho ceros y ocho unos—, pero diferente vecindad horizontal:

```text
Franjas verticales       Franjas horizontales
0 1 0 1                  0 0 0 0
0 1 0 1                  0 0 0 0
0 1 0 1                  1 1 1 1
0 1 0 1                  1 1 1 1
```

Para desplazamiento horizontal de un píxel, sin simetrizar pares, sus conteos de coocurrencia son:

```text
Filas verticales, offset horizontal:  [[0, 8], [4, 0]]
Filas horizontales, offset horizontal: [[6, 0], [0, 6]]
```

En cada matriz, las filas indican el nivel del píxel de origen y las columnas el nivel del vecino.

La cuantificación de intensidades, la distancia, la orientación y la decisión de acumular ambos sentidos cambian la matriz y sus descriptores. Para patrones repetitivos, también se puede resumir la distribución de frecuencias espaciales; el espectro y sus límites se introducen en [Fourier](Vision-2D-adquisicion-y-fundamentos#user-content-25-frecuencia-espacial-y-transformada-de-fourier). Estas medidas caracterizan regularidades de intensidad: no constituyen una etiqueta semántica.

#### 🧪 Ejemplo integrado

Los programas [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/10_segmentacion/python/5_descriptores_forma_region.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/10_segmentacion/cpp/5_descriptores_forma_region.cpp) analizan una silueta cóncava con un hueco, un triángulo cóncavo y una elipse. Crean seis variantes por forma: original, traslación, rotación de 27°, escala ×1,35, resolución reducida a la mitad y perturbaciones de borde. Registran área, perímetro, centroide, aspecto de la caja alineada a ejes, compacidad, componentes, huecos y los siete momentos de Hu con transformación logarítmica firmada. Python genera las figuras y ambos programas escriben el CSV con 18 combinaciones.

Desde la raíz del repositorio principal:

```bash
OpenCV/.venv/bin/python OpenCV/10_segmentacion/python/5_descriptores_forma_region.py --output-dir OpenCV/assets/10_segmentacion
cmake -S OpenCV/10_segmentacion/cpp -B /tmp/cv-4-5
cmake --build /tmp/cv-4-5 --target descriptores_forma_region
/tmp/cv-4-5/descriptores_forma_region OpenCV/assets/10_segmentacion
```

En la silueta cóncava, una traslación desplaza el centroide de $(107,57;112,90)$ a $(131,57;95,90)$ y conserva área, perímetro y compacidad. En continuo, una rotación rígida conservaría esas medidas; el resultado rasterizado tiene perímetro 837,80 px frente a 778,18 px en la entrada, y cambia la relación de aspecto de la caja porque el contorno digital y la caja se vuelven a muestrear.

| Variante de la silueta cóncava | Área (px) | Perímetro (px) | Aspecto de caja | Compacidad | Componentes / huecos | Hu1 log |
|---|---:|---:|---:|---:|---:|---:|
| Original | 12 913 | 778,18 | 0,941 | 0,26796 | 1 / 1 | −0,58437 |
| Traslación (+24, −17) | 12 913 | 778,18 | 0,941 | 0,26796 | 1 / 1 | −0,58437 |
| Rotación 27° | 12 918 | 837,80 | 0,751 | 0,23127 | 1 / 1 | −0,58425 |
| Escala ×1,35 | 23 470 | 1 056,18 | 0,947 | 0,26439 | 1 / 1 | −0,58356 |
| Resolución reducida a la mitad | 13 116 | 787,21 | 0,935 | 0,26597 | 1 / 1 | −0,58840 |
| Borde perturbado | 12 918 | 801,40 | 0,943 | 0,25276 | 3 / 1 | −0,58355 |

![Variantes de una misma silueta para comparar qué medidas dependen de la transformación y de la rasterización](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/10_segmentacion/5_Transformaciones_Descriptores.png)

*La perturbación añadida crea dos componentes diminutos: el área total casi no cambia, pero la topología sí. La escala aumenta el área aproximadamente con el cuadrado del factor; los momentos de Hu son parecidos, no idénticos, debido a la rasterización.*

La tabla completa está en [`5_metricas_descriptores.csv`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/10_segmentacion/5_metricas_descriptores.csv). `Hu1 log` se calcula como $-\operatorname{sign}(Hu_1)\log_{10}(\max(|Hu_1|,10^{-30}))$ para hacer legibles valores de distinta magnitud; el CSV registra esa transformación para los siete valores de Hu. Las medidas y la perturbación describen este ejemplo determinista, no una tolerancia general para imágenes reales.

**Resumen.** La representación conserva una estructura —contorno, polígono, firma o esqueleto—; el descriptor la comprime en valores. Traslación, rotación, escala, rejilla y máscara afectan a medidas distintas. Antes de comparar regiones, hay que definir la máscara, el descriptor, la transformación relevante y sus límites. Describir una forma no equivale a reconocerla.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Afirmar invariancia sin indicar modelo y condiciones | Especificar la transformación, la definición del descriptor y que una imagen digital introduce cuantización y errores de máscara. |
| Confundir área de píxeles con área poligonal del contorno | Identificar si se cuentan píxeles (`countNonZero`) o se integra un polígono (`contourArea`); no exigir igualdad en el borde rasterizado. |
| Interpretar el centroide como descriptor invariante a traslación | Recordar que el centroide se desplaza junto a la forma; se puede centrar la representación si la comparación requiere invariancia. |
| Tratar Hu o compacidad como identificación semántica | Son resúmenes geométricos; formas distintas pueden compartir valores parecidos y una clasificación requiere otro método y validación. |
| Comparar GLCM sin indicar orientación o cuantificación | Fijar nivel de gris, distancia, orientación y simetrización antes de interpretar el descriptor. |
| Medir perímetro digital sin controlar resolución | Comparar a una escala de muestreo conocida y revisar el contorno, pues dientes de píxel y ruido alteran la longitud. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Componentes y contornos](#43-componentes-contornos-y-transformada-de-hough) | Proporciona etiquetas, límites y jerarquía para construir descriptores. |
| [Morfología matemática](#44-morfologia-matematica) | El esqueleto y las modificaciones de máscara afectan a la forma que se mide. |
| [Frecuencia espacial y transformada de Fourier](Vision-2D-adquisicion-y-fundamentos#user-content-25-frecuencia-espacial-y-transformada-de-fourier) | El espectro puede describir patrones periódicos de textura y complementa las relaciones locales de una GLCM. |
| [Detección visual con YOLO](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Deteccion-visual-con-YOLO) | Contrasta medidas manuales de regiones con predicción de clases/cajas o máscaras aprendidas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Contour Features](https://docs.opencv.org/4.13.0/dd/d49/tutorial_py_contour_features.html) | Momentos, centroide, área, perímetro, aproximación de contornos, cajas alineadas y orientación. |
| [OpenCV 4.13 — Structural Analysis and Shape Descriptors](https://docs.opencv.org/4.13.0/d3/dc0/group__imgproc__shape.html) | API de `moments`, `HuMoments`, contornos y componentes de forma. |
| [Hu, “Visual Pattern Recognition by Moment Invariants” (1962)](https://doi.org/10.1109/TIT.1962.1057692) | Fundamento de invariantes de momentos ante traslación, escala y transformaciones ortogonales. |
| [Zhang y Suen, “A Fast Parallel Algorithm for Thinning Digital Patterns” (1984)](https://doi.org/10.1145/357994.358023) | Adelgazamiento binario de dos subiteraciones usado en la figura. |
| [Haralick, Shanmugam y Dinstein, “Textural Features for Image Classification” (1973)](https://ntrs.nasa.gov/citations/19740036331) | Características de textura basadas en dependencias espaciales de tonos de gris. |

---

## 🧭 Navegación

- ⬅️ [Adquisición y fundamentos](Vision-2D-adquisicion-y-fundamentos)
- ➡️ [Geometría y características](Vision-2D-geometria-y-caracteristicas)
- 🏠 [Inicio del tema](Vision-2D-y-reconstruccion-geometrica)
