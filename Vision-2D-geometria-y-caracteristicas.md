# 📐 Visión 2D — Geometría y características

⬅️ [Procesamiento y segmentación](Vision-2D-procesamiento-y-segmentacion) · ➡️ [Movimiento y estéreo](Vision-2D-movimiento-y-estereo)

Esta hoja conecta coordenadas de píxel con modelos de cámara y enseña a relacionar imágenes mediante puntos locales. La estimación geométrica depende de calibración, correspondencias y adecuación del modelo a la escena.

## 📑 Índice de esta hoja

- [5. Geometría de cámara y transformaciones](#5-geometria-de-camara-y-transformaciones)

  - [5.1. Coordenadas y transformaciones de imagen](#51-coordenadas-y-transformaciones-de-imagen)

  - [5.2. Formación de imagen y modelo de cámara](#52-formacion-de-imagen-y-modelo-de-camara)

  - [5.3. Calibración y corrección de distorsión](#53-calibracion-y-correccion-de-distorsion)

  - [5.4. Pose desde correspondencias 2D–3D](#54-pose-desde-correspondencias-2d3d)

- [6. Características locales y correspondencias](#6-caracteristicas-locales-y-correspondencias)

  - [6.1. Detectores de esquinas y puntos clave](#61-detectores-de-esquinas-y-puntos-clave)

  - [6.2. Descriptores locales](#62-descriptores-locales)

  - [6.3. Matching y criterios de correspondencia](#63-matching-y-criterios-de-correspondencia)

  - [6.4. RANSAC y homografía entre imágenes](#64-ransac-y-homografia-entre-imagenes)

<a id="5-geometria-de-camara-y-transformaciones"></a>
## 5. Geometría de cámara y transformaciones

Una matriz de imagen usa coordenadas discretas; la geometría expresa relaciones entre planos, cámaras y mundo. Mantener marcos y unidades explícitos evita errores difíciles de detectar.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["5.1 Coordenadas y transformaciones"] --> B["5.2 Modelo de cámara"]
    B --> C["5.3 Calibración"]
    C --> D["5.4 Pose 2D–3D"]
    click A "#51-coordenadas-y-transformaciones-de-imagen" "Coordenadas"
    click B "#52-formacion-de-imagen-y-modelo-de-camara" "Proyección"
    click C "#53-calibracion-y-correccion-de-distorsion" "Calibración"
    click D "#54-pose-desde-correspondencias-2d3d" "Pose"
```

### 📚 Fuentes del apartado

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Camera calibration and 3D reconstruction](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Modelos, calibración, pose, geometría multivista y reconstrucción. |
| [Zhang, A Flexible New Technique for Camera Calibration](https://doi.org/10.1109/34.888718) | Calibración a partir de un patrón plano visto desde distintas poses. |

<a id="51-coordenadas-y-transformaciones-de-imagen"></a>
### 5.1. Coordenadas y transformaciones de imagen

Una transformación geométrica define cómo se corresponden puntos entre dos sistemas de coordenadas. En imágenes, normalmente se escribe un punto como `(x, y)`, con el origen en la esquina superior izquierda, `x` hacia la derecha y `y` hacia abajo. En una matriz NumPy/OpenCV, sin embargo, el acceso es `imagen[y, x]`: primero fila, luego columna. Mantener explícita esta diferencia evita intercambiar ejes.

Usaremos vectores columna homogéneos `p = [x, y, 1]ᵀ`. Una transformación afín tiene una matriz 2×3 (o su versión homogénea 3×3 con última fila `[0, 0, 1]`); conserva rectas y paralelismo, aunque puede cambiar longitudes y ángulos. Tres pares de puntos no colineales determinan una afín. Una homografía usa una matriz 3×3 y, tras multiplicar, divide por la tercera coordenada: `(x', y') = (u/w, v/w)`. Cuatro pares de puntos en posición general determinan una homografía. Esta conserva rectas, pero no necesariamente paralelismo.

El orden de composición importa. Si primero se aplica `H` y luego `T`, el punto columna transformado es `p' = T H p`; la matriz de la derecha actúa primero. Después de recortar una imagen desde `(x₀, y₀)`, sus puntos pasan a `(x−x₀, y−y₀)`. Al escalar por `s`, las coordenadas también se multiplican por `s` (la convención de centros de píxel puede añadir un desplazamiento de medio píxel en ciertos remuestreos). Por ello, un punto detectado en una imagen transformada no puede interpretarse directamente en el marco original sin aplicar la transformación inversa adecuada.

Una homografía describe la relación proyectiva entre dos vistas de un mismo plano, o el efecto de una rotación pura de cámara sobre direcciones de visión. No corrige una escena 3D general cuando hay traslación y paralaje; para eso se necesita un modelo geométrico adicional.

Transformar puntos y transformar una imagen son operaciones relacionadas, pero distintas. Los puntos se mapean directamente hacia delante. Para rellenar la rejilla de salida sin dejar huecos, las funciones de warping suelen recorrer cada píxel destino, proyectarlo hacia la imagen de origen y muestrear allí. Si la coordenada cae entre píxeles, se interpola. Vecino cercano conserva valores existentes y puede producir escalones; bilineal combina los cuatro vecinos más próximos y suaviza bordes. La elección depende del uso: etiquetas discretas suelen requerir vecino cercano, mientras que intensidades continuas admiten métodos interpolados.

**Resumen.** Una matriz define el cambio de marco y su composición; el remuestreo define cómo se calculan los píxeles de salida. Hay que registrar el marco, el orden, la escala y la interpolación.

#### 🧪 Ejemplo integrado

El ejemplo ejecutable transforma una cuadrícula y seis puntos marcados: estima una afín desde tres correspondencias y una homografía desde cuatro esquinas, y luego actualiza los puntos tras recortar y escalar. La segunda figura compara el remuestreo por vecino cercano y bilineal en una región ampliada.

![Cuadrícula, transformaciones afín y proyectiva, recorte, escala y composición de matrices](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/09_transformaciones_geometricas/1_Transformaciones_Coordenadas.png)

![Comparación visual entre interpolación por vecino cercano y bilineal](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/09_transformaciones_geometricas/1_Interpolacion_Y_Remuestreo.png)

Implementaciones: [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/python/1_transformaciones_coordenadas.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/cpp/1_transformaciones_coordenadas.cpp). El [CSV de seis puntos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/09_transformaciones_geometricas/1_mapeo_coordenadas.csv) registra el paso por cada marco y el error de composición.

Desde la raíz del repositorio, Python genera las dos figuras y el CSV; C++17 genera el CSV:

```bash
python3 OpenCV/09_transformaciones_geometricas/python/1_transformaciones_coordenadas.py
cmake -S OpenCV/09_transformaciones_geometricas/cpp -B /tmp/cv-5-1
cmake --build /tmp/cv-5-1 --target transformaciones_coordenadas
/tmp/cv-5-1/transformaciones_coordenadas
```

En esta escena sintética, ambas implementaciones producen las mismas 6 filas y 11 columnas del CSV. La diferencia máxima entre columnas numéricas es `0`; la composición matricial directa coincide con la aplicación por etapas con error máximo de `1,3×10⁻¹³ px` antes del redondeo del CSV. Estos valores comprueban consistencia interna, no precisión de una cámara real.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Intercambiar `(x,y)` con `[fila,columna]` | Nombrar `x=columna` e `y=fila`; indexar matrices como `imagen[y,x]`. |
| Componer transformaciones en orden incorrecto o invertir el mapeo | Especificar vectores columna/fila y origen/destino; verificar un punto conocido y distinguir el mapeo de puntos del remapeo para muestrear píxeles. |
| Usar homografía para escena con paralaje | Comprobar planaridad o rotación alrededor del centro óptico. |
| Ignorar interpolación en warping | Revisar bordes y valores sintetizados entre píxeles. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [RANSAC y homografía](#64-ransac-y-homografia-entre-imagenes) | Estima una transformación proyectiva desde correspondencias. |
| [Rectificación estéreo](Vision-2D-movimiento-y-estereo#82-calibracion-estereo-y-rectificacion) | Transforma ambas imágenes para alinear líneas epipolares. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Geometric Transformations](https://docs.opencv.org/4.13.0/da/d6e/tutorial_py_geometric_transformations.html) | Reescalado, rotación, afinidad y perspectiva. |
| [OpenCV 4.13 — `imgproc` transforms](https://docs.opencv.org/4.13.0/da/d54/group__imgproc__transform.html) | APIs de warping, remapeo inverso e interpolación. |

<a id="52-formacion-de-imagen-y-modelo-de-camara"></a>
### 5.2. Formación de imagen y modelo de cámara

Una cámara forma una imagen al recoger luz de la escena a través de su óptica y medirla en un sensor. Para razonar sobre la geometría se suele comenzar con el modelo **pinhole**: toda la luz se representa como si pasara por un centro de proyección. Es una aproximación geométrica útil; una lente real añade enfoque, desenfoque y distorsión.

En la convención usada por OpenCV, el marco de cámara tiene `+X` hacia la derecha, `+Y` hacia abajo y `+Z` hacia delante. Un punto del mundo `P_w` se expresa en coordenadas de cámara como

$$P_c = R P_w + t,$$

donde `R` y `t` son los parámetros **extrínsecos** mundo→cámara. No describen propiedades internas de la lente. La posición del centro de cámara expresada en el mundo es `C_w = −Rᵀt`, si `R` es una rotación ortonormal.

#### Proyección perspectiva e intrínsecos

Para un punto `P_c=(X_c,Y_c,Z_c)` situado delante de la cámara (`Z_c>0`), la proyección ideal primero divide por la profundidad:

$$x_n = X_c/Z_c, \qquad y_n = Y_c/Z_c.$$

Las coordenadas normalizadas se convierten en píxeles mediante la matriz **intrínseca** `K`:

$$\begin{bmatrix}u\\v\\1\end{bmatrix} \sim
K\begin{bmatrix}x_n\\y_n\\1\end{bmatrix}, \qquad
K=\begin{bmatrix}f_x&0&c_x\\0&f_y&c_y\\0&0&1\end{bmatrix}.$$

Así, `u=f_x x_n+c_x` y `v=f_y y_n+c_y`. `f_x` y `f_y` se expresan en **píxeles**; la focal física de una lente suele expresarse en milímetros. El punto principal `(c_x,c_y)` suele estar cerca del centro de la imagen, pero no se debe asumir que coincide exactamente. La matriz mostrada omite el sesgo entre ejes, que en muchas cámaras convencionales se modela como cero.

El plano imagen virtual se dibuja delante del centro óptico para evitar la inversión de la imagen en el esquema geométrico. El sensor físico está detrás de la lente y recibe la imagen formada por ella; las convenciones algebraicas son equivalentes si se mantienen los signos de forma coherente.

#### Óptica real: distorsión y profundidad de campo

La proyección pinhole describe la geometría ideal. Una lente puede desplazar los puntos respecto a esa proyección, sobre todo lejos del centro; los modelos radial y tangencial aproximan esos desplazamientos. Sus parámetros y la corrección se estudian en [5.3 Calibración y corrección de distorsión](#53-calibracion-y-correccion-de-distorsion). Si se retroproyecta un píxel distorsionado, primero hay que deshacer el modelo de distorsión.

La **profundidad de campo** describe el intervalo que se percibe suficientemente enfocado para una apertura, enfoque y criterio de nitidez determinados. El desenfoque puede dar pistas visuales de profundidad, pero no convierte por sí solo un píxel en una distancia métrica conocida. No debe confundirse con `Z_c`, que es una coordenada geométrica del modelo.

#### Retroproyección: un píxel determina un rayo

Si se conoce `K` y se ignora o corrige la distorsión, un píxel define una dirección en el marco de cámara:

$$d_c = K^{-1}\begin{bmatrix}u\\v\\1\end{bmatrix}, \qquad
P_c(\lambda)=\lambda d_c, \quad \lambda>0.$$

El parámetro `λ` representa la profundidad sobre ese rayo. Por eso una imagen monocular aislada no determina en general la profundidad métrica de cada píxel: puntos distintos sobre el mismo rayo producen la misma posición ideal en la imagen. Conocimiento de tamaño, varias vistas, sensores de profundidad o priors aprendidos pueden añadir información, pero cada uno incorpora supuestos o datos adicionales.

**Resumen.** Los extrínsecos llevan un punto del mundo al marco de cámara; los intrínsecos lo llevan de coordenadas normalizadas a píxeles. La proyección pierde una dimensión y la retroproyección recupera un rayo, no una distancia única.

#### 🧪 Ejemplo integrado

El ejemplo usa `f_x=700 px`, `f_y=720 px`, punto principal `(320,240) px`, una rotación de 15° alrededor de Y y traslación `t=(0.1, −0.05, 0.2) m`. El punto del mundo `P_w=(0.5, 0.5, 4) m` pasa a `P_c=(1.61824, 0.45, 3.93429) m` y se proyecta aproximadamente en `(607.92, 322.35) px`. Otro punto, construido al doble de profundidad sobre ese mismo rayo, llega al mismo píxel ideal.

![Diagrama del cambio mundo→cámara→píxel y del rayo de retroproyección](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/09_transformaciones_geometricas/2_Proyeccion_Camara.svg)

![Dos puntos a distinta profundidad que se proyectan al mismo píxel](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/09_transformaciones_geometricas/2_Ambiguedad_Profundidad.png)

Los programas comparan la fórmula pinhole con `projectPoints` de OpenCV, sin añadir distorsión. Python genera las figuras y ambos programas escriben el [CSV de coordenadas y errores](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/09_transformaciones_geometricas/2_proyeccion_puntos.csv):

```bash
python3 OpenCV/09_transformaciones_geometricas/python/2_modelo_camara.py
cmake -S OpenCV/09_transformaciones_geometricas/cpp -B /tmp/cv-5-2
cmake --build /tmp/cv-5-2 --target modelo_camara
/tmp/cv-5-2/modelo_camara
```

Implementaciones: [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/python/2_modelo_camara.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/cpp/2_modelo_camara.cpp). La tabla resume el resultado:

| Punto | Profundidad `Z_c` | Píxel ideal `(u,v)` |
|---|---:|---:|
| `P` | `3.93429 m` | `(607.92140, 322.35277)` |
| segundo punto del mismo rayo | `7.86859 m` | `(607.92140, 322.35277)` |

La diferencia máxima entre el cálculo manual y OpenCV es menor que `1,2×10⁻¹³ px`; entre las dos proyecciones también es menor que ese valor. Las ejecuciones Python/C++ coinciden con diferencia numérica menor que `1,2×10⁻¹³`. Es una comprobación del modelo sintético, no una medición de cámara real.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar `t` como posición de la cámara en el mundo | OpenCV aplica mundo→cámara; para recuperar el centro en el mundo se calcula `−Rᵀt`. |
| Confundir focal en milímetros con `f_x,f_y` en píxeles | Verificar las unidades; usar intrínsecos estimados para la resolución y configuración de captura. |
| Proyectar un punto con `Z_c≤0` como si fuera visible | Comprobar que está delante del plano de cámara antes de interpretar el píxel. |
| Tratar el punto principal como centro exacto o ignorar distorsión | Usar parámetros calibrados y corregir distorsión cuando el modelo la incluya. |
| Inferir distancia métrica de un píxel monocular | Interpretar el píxel como un rayo; hace falta una restricción o información adicional para hallar profundidad. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.1 Coordenadas y transformaciones](#51-coordenadas-y-transformaciones-de-imagen) | Aporta composición e interpretación de cambios de marco 2D. |
| [5.3 Calibración y corrección de distorsión](#53-calibracion-y-correccion-de-distorsion) | Estima intrínsecos y distorsión a partir de observaciones. |
| [Triangulación estéreo](Vision-2D-movimiento-y-estereo#84-triangulacion-profundidad-e-incertidumbre) | Combina observaciones/rayos de cámaras distintas para restringir la profundidad. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.13.0/d9/d0c/group__calib3d.html) | Modelo pinhole, convención mundo→cámara, matriz intrínseca y proyección perspectiva. |
| [OpenCV 4.13 — Perspective-n-Point](https://docs.opencv.org/4.13.0/d5/d1f/calib3d_solvePnP.html) | Convención del marco de cámara (`+X` derecha, `+Y` abajo, `+Z` delante) y uso de intrínsecos/distorsión con las funciones de proyección. |
| [Szeliski — Computer Vision: Algorithms and Applications, 2.ª ed.](https://szeliski.org/Book/) | Contexto de formación de imagen y geometría de cámara en visión por computador. |

<a id="53-calibracion-y-correccion-de-distorsion"></a>
### 5.3. Calibración y corrección de distorsión

La calibración monocular estima los parámetros que relacionan puntos del espacio con píxeles. Se observan puntos de un patrón cuya geometría se conoce, se detectan sus posiciones en varias imágenes y se ajustan conjuntamente los parámetros de cámara y la pose del patrón en cada vista. Para un tablero plano, el método de Zhang obtiene restricciones a partir de distintas orientaciones del plano y después refina los parámetros minimizando el error de reproyección.

En el modelo pinhole, los parámetros intrínsecos se agrupan en la matriz `K` (distancias focales en píxeles y punto principal). La lente añade distorsión, que OpenCV expresa mediante coeficientes radiales y tangenciales, normalmente `k₁, k₂, p₁, p₂, k₃`. Para un punto del tablero `Xᵢ`, una vista `j` predice el píxel

`xᵢⱼ = π(K, D, Rⱼ, tⱼ, Xᵢ)`,

donde `D` representa la distorsión y `Rⱼ, tⱼ` la pose de esa vista. La optimización busca reducir la suma de distancias entre las esquinas observadas `xᵢⱼ` y las proyectadas `x̂ᵢⱼ`. El resultado incluye `K`, `D` y una pose por imagen de calibración; no incluye la escala métrica del tablero si esa escala no se proporciona.

#### Preparar y ajustar la calibración

1. Define el patrón por **esquinas interiores** y especifica su geometría. Un patrón de 10×7 cuadrados, por ejemplo, tiene 9×6 esquinas interiores.
2. Detecta las esquinas en varias imágenes y refínalas a subpíxel cuando la resolución y el contraste lo permitan.
3. Usa vistas que varíen posición, inclinación y tamaño aparente. Procura observar distintas zonas del sensor, incluidas las periferias; repetir casi la misma vista aporta poca información nueva.
4. Ajusta el modelo con `calibrateCamera` y conserva la resolución, el patrón, el tamaño de cuadrado, los parámetros y el conjunto de imágenes junto al resultado.
5. Examina residuos por vista y por zona. Reserva imágenes para evaluación independiente si se quiere valorar el ajuste fuera de las vistas usadas para estimar `K` y `D`.

El RMS de reproyección resume el tamaño de los residuos, pero no revela por sí solo si están agrupados en una zona, si hay una pose con detecciones malas o si el patrón de distorsión está mal modelado. Tampoco es una medida de exactitud física: depende de la precisión de las esquinas, del patrón, del modelo y de la cobertura de las capturas.

#### Vistas reservadas y corrección de lente

Para valorar imágenes que no participaron en el ajuste global, se mantienen fijos `K` y `D` y se estima la pose del patrón de cada imagen reservada. Se comparan entonces sus esquinas detectadas con las reproyectadas. Es una evaluación independiente de los parámetros intrínsecos y de distorsión, aunque la pose de cada vista reservada sí se estima a partir de sus propias observaciones; no equivale a conocer una pose verdadera externa.

La corrección de distorsión remuestrea la imagen para que sus puntos se ajusten al modelo corregido. En OpenCV se puede obtener una nueva matriz de cámara y una región válida con `getOptimalNewCameraMatrix`, y aplicar el remapeo con `undistort` o mapas precalculados. El parámetro `alpha` controla el compromiso entre conservar píxeles de entrada y evitar bordes vacíos. Cambiar resolución, recortar, hacer zoom o enfocar puede invalidar o exigir adaptar los parámetros; documenta el modo de captura junto a la calibración.

**Resumen.** Una calibración útil requiere patrón conocido, esquinas fiables y vistas variadas. Evalúa residuos espaciales y vistas reservadas, guarda el contexto de captura y revisa el recorte producido por la corrección.

#### 🧪 Ejemplo integrado

El ejemplo usa las imágenes de tablero `left01`–`left09` del conjunto de datos oficial de OpenCV para ajustar el modelo y reserva `left11`–`left14` para evaluación. Cada tablero tiene 9×6 esquinas interiores. Como el conjunto no especifica la longitud física de los cuadrados, se usa una unidad por cuadrado: se pueden estimar los intrínsecos y la distorsión, pero las traslaciones quedan en unidades del tablero, no en milímetros.

![Imagen de tablero usada como entrada para la calibración](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/09_transformaciones_geometricas/3_left14.jpg)

El método exige detección completa y detiene la ejecución si falta una imagen, cambia la resolución o no se detecta el tablero. Python genera cobertura de esquinas, RMS por vista, residuos agrupados en una cuadrícula 3×3 y la comparación antes/después de corregir una vista reservada. La pose de esa vista se estima con `solvePnP` manteniendo fijos los intrínsecos y la distorsión aprendidos en las nueve vistas de calibración.

![Cobertura de esquinas en el sensor y RMS de reproyección por vista](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/09_transformaciones_geometricas/3_Cobertura_Y_Residuales.png)

![La misma vista reservada antes y después de corregir la distorsión](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/09_transformaciones_geometricas/3_Correccion_Distorsion.png)

![Comparación entre capturas con cobertura útil y capturas casi redundantes](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/09_transformaciones_geometricas/3_Cobertura_De_Capturas.svg)

Con OpenCV Python 4.14 y C++ 4.6, el RMS de calibración es aproximadamente `0,4527 px`; el RMS ponderado por esquinas en las cuatro vistas reservadas es aproximadamente `0,2959 px`. El resultado sirve para examinar el procedimiento y sus residuos sobre estas imágenes; no certifica una cámara concreta ni demuestra exactitud física. Las 13 imágenes proceden de [`opencv/opencv/samples/data`](https://github.com/opencv/opencv/tree/4.x/samples/data), distribuido bajo [Apache-2.0](https://github.com/opencv/opencv/blob/4.x/LICENSE).

Implementaciones: [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/python/3_calibracion_camara.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/cpp/3_calibracion_camara.cpp). Ambos guardan la matriz `K`, los coeficientes y metadatos en [YAML](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/09_transformaciones_geometricas/3_calibracion.yaml), además de [residuos por esquina](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/09_transformaciones_geometricas/3_residuos_esquinas.csv), [resumen por vista](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/09_transformaciones_geometricas/3_residuos_por_vista.csv) y [resumen por zona](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/09_transformaciones_geometricas/3_residuos_por_zona.csv).

Desde la raíz del repositorio, Python genera las figuras y los archivos de resultados. C++17 calcula los parámetros y los CSV/YAML:

```bash
python3 OpenCV/09_transformaciones_geometricas/python/3_calibracion_camara.py
cmake --build build/09_transformaciones_geometricas --target calibracion_camara
./build/09_transformaciones_geometricas/calibracion_camara
```

El [README del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/README_5_3.md) detalla las salidas y las limitaciones. El diagrama de cobertura es una guía conceptual: no representa una trayectoria obligatoria ni un umbral de calidad universal.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Calibrar una vez y reutilizar tras cambiar resolución/zoom | Recalibrar o transformar parámetros según el modo de cámara. |
| Usar pocas poses similares | Capturar posiciones/ángulos que cubran campo y orientaciones relevantes. |
| Tratar RMS global como garantía | Inspeccionar residuales, cobertura y evaluación independiente. |
| Introducir el número de cuadrados como si fueran esquinas interiores | Configurar el patrón con el número de esquinas detectables por lado. |
| Mezclar resoluciones, recortes o modos de cámara en una calibración | Mantener el modo consistente y registrar dimensiones y procesamiento aplicado. |
| Interpretar una pose estimada en vistas reservadas como una referencia conocida | Aclarar que `solvePnP` usa los puntos detectados de esa misma vista para estimar su pose. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración estéreo](Vision-2D-movimiento-y-estereo#82-calibracion-estereo-y-rectificacion) | Estima además la transformación entre dos cámaras. |
| [ORB-SLAM3 — calibración/configuración](SLAM-visual-con-ORB-SLAM3#3-1-calibracion-configuracion-y-datos) | Reutiliza parámetros en una configuración de SLAM. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Camera Calibration](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html) | Procedimiento de calibración y corrección de distorsión. |
| [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | `calibrateCamera`, `solvePnP`, `projectPoints`, matriz de cámara y corrección. |
| [Zhang (2000)](https://doi.org/10.1109/34.888718) | Patrón plano, múltiples poses y refinamiento de parámetros. |

<a id="54-pose-desde-correspondencias-2d3d"></a>
### 5.4. Pose desde correspondencias 2D–3D

El problema *Perspective-n-Point* (PnP) estima la pose de un objeto respecto a una cámara a partir de correspondencias entre puntos 3D del objeto y sus posiciones 2D en la imagen. Se necesitan los puntos en un marco 3D definido, sus píxeles observados y los intrínsecos de cámara; también se pasan los coeficientes de distorsión si las observaciones siguen distorsionadas. La calibración de [5.3](#53-calibracion-y-correccion-de-distorsion) proporciona `K` y `D`.

La pose devuelta por `solvePnP` transforma coordenadas del objeto al marco de cámara:

`X_c = R X_o + t`,

donde `R` es la rotación y `t` la traslación. OpenCV suele representar `R` mediante un vector de Rodrigues; al invertir esta transformación se obtiene la pose de la cámara expresada en el marco del objeto. Hay que declarar el marco y el sentido antes de interpretar signos o comparar poses. La función ajusta la transformación para que la proyección de los puntos 3D se acerque a las observaciones 2D. [La documentación de OpenCV detalla las entradas, métodos PnP y refinamiento](https://docs.opencv.org/4.13.0/d5/d1f/calib3d_solvePnP.html).

Con más correspondencias que las mínimas requeridas por el método, el sistema queda sobredeterminado y se busca una solución que explique el conjunto. Una distribución geométrica pobre, medidas ruidosas o una calibración inadecuada pueden volver la pose imprecisa o ambigua. Las correspondencias falsas pueden arrastrar una solución ordinaria; `solvePnPRansac` propone y evalúa hipótesis con subconjuntos para identificar inliers, y después se puede refinar la pose usando esos inliers. El umbral de reproyección y los demás parámetros deben corresponder al ruido y a la escala de píxel del problema; no existe un único ajuste válido para todos los datos.

RANSAC no descubre si el marco 3D, la calibración o el modelo de cámara son correctos, ni convierte puntos erróneos en evidencia válida: intenta separar asociaciones compatibles de las incompatibles bajo un umbral. La pose de una vista respecto a un marco conocido tampoco es una trayectoria. La odometría estima movimiento entre vistas y lo acumula; SLAM estima poses junto con una representación del entorno y puede reutilizar observaciones anteriores.

**Resumen.** PnP estima la transformación objeto→cámara con correspondencias 3D–2D y calibración. Comprueba la pose con reproyección, declara sus marcos y unidades, y usa un método robusto si puede haber asociaciones falsas. Una pose aislada no es una trayectoria ni un mapa.

#### 🧪 Ejemplo integrado

El ejemplo crea una nube de 60 puntos 3D distribuidos en tres caras de un bloque, la proyecta con `K` y `D` guardados en el subapartado 5.3 y conoce la pose que generó la imagen. Añade ruido gaussiano de `0,45 px` y sustituye 12 de 60 píxeles por valores atípicos. Compara `solvePnP` sobre todos los pares con `solvePnPRansac` y un refinamiento sobre sus inliers. Como es una escena sintética, se puede comparar la rotación y traslación estimadas con la pose verdadera; las coordenadas del objeto usan unidades arbitrarias.

![Correspondencias sintéticas, ejes proyectados y comparación de PnP ordinario con PnP-RANSAC](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/09_transformaciones_geometricas/4_Pose_PnP_Resultados.png)

![Diferencia entre pose de una vista, odometría y SLAM](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/09_transformaciones_geometricas/4_Pose_Odometria_SLAM.svg)

En Python 3.12 con OpenCV 4.14, PnP ordinario obtuvo alrededor de `117,42°` de error de orientación y `3,89` unidades de error de traslación. PnP-RANSAC identificó 48 inliers y, tras refinarlos, quedó en torno a `0,22°` y `0,0048` unidades. El RMSE en las correspondencias correctas conocidas bajó de `113,59 px` a `0,597 px`. Son resultados de la escena y semilla de Python; C++ usa una secuencia determinista diferente, por lo que las cifras no se comparan punto por punto. La figura reporta las métricas generadas por Python.

Implementaciones: [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/python/4_pose_pnp.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/cpp/4_pose_pnp.cpp). Los [CSV de métricas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/09_transformaciones_geometricas/4_metricas_pose.csv), [poses](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/09_transformaciones_geometricas/4_pose_estimada.csv) y [correspondencias/reproyecciones](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/09_transformaciones_geometricas/4_correspondencias_y_reproyeccion.csv) permiten examinar los valores punto por punto.

Desde la raíz del repositorio:

```bash
python3 OpenCV/09_transformaciones_geometricas/python/4_pose_pnp.py
cmake --build build/09_transformaciones_geometricas --target pose_pnp
./build/09_transformaciones_geometricas/pose_pnp
```

El [README del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/09_transformaciones_geometricas/README_5_4.md) describe la escena, los parámetros de RANSAC y las salidas.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| No indicar marco y sentido de la pose | Escribir explícitamente transformación de objeto a cámara o inversa. |
| Usar intrínsecos de otra resolución | Vincular calibración con modo y escala de imagen. |
| Llamar trayectoria a una pose aislada | Explicar qué marco la referencia y qué tiempo abarca. |
| Usar PnP sin calibración adecuada | Comprobar que `K`, distorsión y resolución corresponden a las observaciones. |
| Confiar en un ajuste con asociaciones falsas | Revisar inliers y residuos; ajustar umbral a la escala y al ruido de píxel. |
| Confundir el marco de objeto con el de cámara | Anotar qué transformación se estima antes de invertirla o interpretar `t`. |
| Presentar una prueba sintética como una medición real | Separar los datos simulados y la comparación con la pose generadora de una evaluación física. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Matching de características](#63-matching-y-criterios-de-correspondencia) | Produce correspondencias que pueden usarse en geometría conocida. |
| [ORB-SLAM3](SLAM-visual-con-ORB-SLAM3) | Añade asociación temporal, mapa y trayectoria. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Perspective-n-Point pose computation](https://docs.opencv.org/4.13.0/d5/d1f/calib3d_solvePnP.html) | Entradas 3D/2D, sentido de la transformación, métodos PnP, RANSAC y refinamiento. |

<a id="6-caracteristicas-locales-y-correspondencias"></a>
## 6. Características locales y correspondencias

Las características buscan ubicaciones repetibles y una representación que permita compararlas. Detectar puntos y describirlos son tareas diferentes.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["6.1 Detectores"] --> B["6.2 Descriptores"]
    B --> C["6.3 Matching"]
    C --> D["6.4 RANSAC y homografía"]
    click A "#61-detectores-de-esquinas-y-puntos-clave" "Detectores"
    click B "#62-descriptores-locales" "Descriptores"
    click C "#63-matching-y-criterios-de-correspondencia" "Matching"
    click D "#64-ransac-y-homografia-entre-imagenes" "Verificación"
```

### 📚 Fuentes del apartado

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Features2D](https://docs.opencv.org/4.x/d5/d51/group__features2d__main.html) | Interfaces de detección, descripción y comparación de características. |
| [OpenCV — Feature Matching with FLANN](https://docs.opencv.org/4.x/d5/d6f/tutorial_feature_flann_matcher.html) | Matching y distancias compatibles con tipos de descriptor. |
| [Rublee et al., ORB](https://doi.org/10.1109/ICCV.2011.6126544) | Detector/descriptores ORB y motivación de eficiencia. |

<a id="61-detectores-de-esquinas-y-puntos-clave"></a>
### 6.1. Detectores de esquinas y puntos clave

Un detector busca posiciones de imagen cuya apariencia local permita volver a localizarlas. Una región plana cambia poco al desplazar una ventana; sobre un borde el cambio es fuerte en una dirección y débil en la otra; alrededor de una esquina cambia en varias direcciones. Esta diferencia se formaliza con el **tensor de estructura** (o matriz de segundo momento):

`E(u,v) ≈ [u v] M [u v]ᵀ`,

`M = Σ w(x,y) [[Iₓ², IₓIᵧ], [IₓIᵧ, Iᵧ²]]`.

Los autovalores `λ₁, λ₂` describen la variación local: ambos pequeños sugieren una zona plana; uno grande y otro pequeño, un borde; ambos grandes, una esquina. La forma alargada de la respuesta en el espacio de autovalores también explica por qué la localización sobre un borde es ambigua en la dirección tangencial.

#### Harris, Shi–Tomasi y FAST

**Harris** combina determinante y traza del tensor en una puntuación:

`R = det(M) − k · trace(M)²`.

Un valor positivo alto favorece regiones con variación en dos direcciones. `k` y el umbral relativo modifican qué respuestas sobreviven; la respuesta se calcula en cada posición y suele requerir supresión de máximos para no devolver muchos píxeles de la misma esquina.

**Shi–Tomasi** usa `min(λ₁, λ₂)` como puntuación: una respuesta alta requiere variación suficiente en ambos ejes. En OpenCV, `goodFeaturesToTrack` selecciona candidatos según la fracción de calidad respecto a la mejor respuesta y la distancia mínima entre esquinas, con un máximo opcional de puntos. El parámetro `qualityLevel` no tiene la misma escala que el umbral de Harris.

**FAST** compara intensidades en un círculo de 16 posiciones alrededor de un píxel candidato. En la variante 9/16, busca una secuencia contigua de posiciones suficientemente más claras o más oscuras que el centro. El umbral controla esa diferencia y la supresión de no máximos reduce candidatos vecinos. FAST no calcula el mismo mapa denso de respuesta que Harris ni crea un descriptor; el criterio y los parámetros son distintos. [La documentación de OpenCV describe los tres métodos y sus interfaces](https://docs.opencv.org/4.13.0/d5/d51/group__features2d__main.html).

Una localización puede representarse como *keypoint* y acompañarse de puntuación y otros metadatos; la escala y orientación dependen del detector o del sistema que construye el keypoint. Detectar puntos no produce por sí solo el descriptor que permite compararlos ni una correspondencia entre imágenes; esos pasos se tratan en [6.2](#62-descriptores-locales) y [6.3](#63-matching-y-criterios-de-correspondencia). Para seguimiento local, esquinas con estructura en dos direcciones tienden a estar mejor condicionadas que puntos sobre un borde recto.

La respuesta depende de escala, desenfoque, textura, ruido y parámetros. Supresión de no máximos, distancia mínima, límite de puntos y selección por celdas también afectan al conjunto final. Por eso se evalúan la distribución y la estabilidad bajo cambios, no solo cuántos puntos devuelve una ejecución.

**Resumen.** Harris puntúa con determinante/traza; Shi–Tomasi exige dos autovalores grandes; FAST aplica un test de intensidades sobre un círculo. Sus umbrales no son directamente comparables y ninguno garantiza por sí solo que un punto sea único o repetible en otra imagen.

#### 🧪 Ejemplo integrado

El ejemplo genera una entrada reproducible con seis regiones: una plana, un borde recto, una esquina, un tablero, el tablero desenfocado y una zona ruidosa. La máscara excluye rótulos y separadores gráficos. Se comparan mapas de respuesta Harris y Shi–Tomasi con sus localizaciones; FAST muestra puntos sobre la escena porque su test no produce el mismo mapa denso.

![Imagen sintética usada para comparar los detectores en seis regiones controladas](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/13_esquinas/1_Escena_Controlada.png)

![Mapas de respuesta Harris y Shi–Tomasi, junto a las localizaciones Harris, Shi–Tomasi y FAST](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/13_esquinas/1_Respuestas_Y_Localizaciones.png)

![Cantidad de puntos y cobertura espacial al variar umbral o calidad](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/13_esquinas/1_Parametros_Cantidad_Cobertura.png)

![Interpretación de autovalores del tensor de estructura en regiones planas, bordes y esquinas](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/13_esquinas/1_Tensor_Estructura_Autovalores.svg)

![Esquema de las 16 posiciones y el arco contiguo del test FAST 9/16](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/13_esquinas/1_FAST_16_Circulo.svg)

Con Python 3.12 y OpenCV 4.14, la configuración ilustrada usa `qualityLevel=0,01` para Shi–Tomasi y umbral FAST `10`; Harris usa nivel relativo `0,01`. En esta escena Harris seleccionó 301 puntos, Shi–Tomasi 480 y FAST 4 277. De estos últimos, 4 081 cayeron en la región de ruido. Esto ejemplifica que los puntos detectados dependen de la señal y del criterio: no establece un ranking de calidad. C++17 con OpenCV 4.6 también ejecuta el análisis; las implementaciones usan generadores aleatorios distintos y sus conteos no son idénticos.

Implementaciones: [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/13_esquinas/python/1_detectores_puntos.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/13_esquinas/cpp/1_detectores_puntos.cpp). El [CSV de parámetros y cobertura](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/13_esquinas/1_metricas_detectores.csv) guarda recuentos en seis regiones y celdas 4×4.

Desde la raíz del repositorio:

```bash
python3 OpenCV/13_esquinas/python/1_detectores_puntos.py
cmake -S OpenCV/13_esquinas/cpp -B build/13_esquinas
cmake --build build/13_esquinas
./build/13_esquinas/opencv_13_esquinas
```

El [README del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/13_esquinas/README_6_1.md) documenta cada salida y los parámetros. No se prevé vídeo: las figuras y el CSV muestran las diferencias relevantes sin añadir una secuencia temporal.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que cada keypoint es único | Medir repetibilidad y ambigüedad en otra vista. |
| Maximizar cantidad de puntos sin distribución | Revisar cobertura espacial y parches repetidos. |
| Confundir esquina con descriptor | Separar localización, orientación y representación. |
| Comparar directamente umbrales de detectores distintos | Interpretar cada parámetro según su definición y comparar resultados bajo una prueba común. |
| Tratar ruido o textura repetida como evidencia geométrica útil | Inspeccionar qué regiones originan los puntos y validar su repetibilidad en otras vistas. |
| Suponer que FAST genera una respuesta Harris o min-eigenvalores | Distinguir su test de intensidad por círculo de los mapas densos de respuesta. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Flujo Lucas–Kanade](Vision-2D-movimiento-y-estereo#72-flujo-optico-disperso-y-lucas-kanade) | Sigue puntos locales entre cuadros. |
| [Tracking ORB-SLAM3](SLAM-visual-con-ORB-SLAM3#2-1-tracking-y-caracteristicas-orb) | Usa características ORB dentro de un sistema temporal. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Harris corner detector](https://docs.opencv.org/4.13.0/dc/d0d/tutorial_py_features_harris.html) | Tensor local, autovalores y función de respuesta `cornerHarris`. |
| [OpenCV 4.13 — Shi–Tomasi](https://docs.opencv.org/4.13.0/d8/dd8/tutorial_good_features_to_track.html) | `goodFeaturesToTrack`, `qualityLevel`, distancia mínima y máximo de esquinas. |
| [OpenCV 4.13 — FAST](https://docs.opencv.org/4.13.0/df/d0c/tutorial_py_fast.html) | Círculo de intensidades, umbral, vecindario y supresión de no máximos. |
| [OpenCV 4.13 — Feature Detection and Description](https://docs.opencv.org/4.13.0/d5/d51/group__features2d__main.html) | Interfaz de detectores de características y distinción frente a descripción. |

<a id="62-descriptores-locales"></a>
### 6.2. Descriptores locales

Un **keypoint** indica dónde se detectó una estructura y puede llevar posición, escala, orientación y respuesta. Un **descriptor** codifica intensidades o gradientes alrededor de esa posición en un vector que luego se puede comparar. Detector y descriptor son funciones conceptualmente distintas, aunque una clase como SIFT u ORB pueda ofrecer ambas.

La invariancia es aproximada y depende de que la escala y orientación del keypoint se estimen de forma útil. El descriptor no corrige por sí solo oclusiones, perspectiva intensa, cambios de iluminación arbitrarios ni errores de localización. El tipo y la longitud de su representación también determinan qué distancia tiene sentido usar.

#### Familias clásicas

| Familia | Representación | Salida y distancia habitual | Cambios y límites relevantes |
|---|---|---|---|
| SIFT | Histogramas locales de orientación del gradiente en una región alineada con el keypoint. | Por defecto, 128 valores `float32`; distancia L2. | El espacio de escalas y la orientación asignada ayudan ante cambios de escala/rotación moderados; aumenta memoria y coste frente a un descriptor binario. |
| SURF | Resúmenes de respuestas de gradiente tipo Haar alrededor del keypoint. | 64 valores por defecto o 128 en modo extendido; normalmente L2. | Diseñado para tolerar escala y rotación moderadas. En OpenCV 4.13 está en `xfeatures2d/nonfree` y requiere compilar con `OPENCV_ENABLE_NONFREE=ON`; el ejemplo no depende de esta opción. |
| BRIEF | Comparaciones binarias de intensidad entre pares de posiciones del parche. | Cadena binaria de 32 bytes por defecto (OpenCV permite 16, 32 o 64 bytes); distancia Hamming. | Compacto y directo; BRIEF básico no estima orientación ni escala, por lo que su respuesta depende del marco y tamaño del keypoint que reciba. |
| ORB | FAST para localizar puntos, orientación por centroide de intensidad y patrón BRIEF rotado en una pirámide. | 32 bytes (256 bits) por defecto con `WTA_K=2`; Hamming. Para `WTA_K=3` o `4`, OpenCV requiere Hamming2. | Eficiente y compacto, con tratamiento aproximado de orientación y escala; no es invariante a toda perspectiva ni a cambios fuertes de apariencia. |

La tabla describe configuraciones habituales, no contratos universales de calidad. La longitud, tipo y distancia pueden variar con parámetros o implementación. En OpenCV, SIFT está en el módulo principal `features2d`; SURF sigue en el módulo opcional `xfeatures2d/nonfree`. Aunque el texto histórico de algunas páginas de API conserva avisos de patentes, OpenCV anunció el traslado de SIFT al módulo principal tras expirar su patente en 2020. La disponibilidad de SURF aquí se describe como una condición de compilación del proyecto, no como una conclusión legal.

**Resumen.** SIFT resume gradientes en valores flotantes; BRIEF y ORB codifican pruebas binarias. Detector, orientación/escala del keypoint, descriptor y métrica forman una combinación, y sus distancias no deben compararse sin atender a sus unidades.

#### 🧪 Ejemplo integrado

El ejemplo usa seis posiciones conocidas en una escena sintética de patrones distintos. A cada posición se le calcula SIFT y ORB en la imagen original y en versiones rotada 30°, escalada 1,25×, con brillo/contraste modificados y desenfoque gaussiano `σ=1,4`. Las correspondencias y los keypoints se propagan con la transformación conocida; así se mide el cambio del descriptor suponiendo correcta la localización, sin introducir aún un algoritmo de matching.

![Imagen sintética utilizada como entrada: seis patrones locales con textura distinta](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/14_sift/2_Escena_Descriptores.png)

![Seis keypoints conocidos y el tamaño y orientación usados para describir cada región](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/14_sift/2_Keypoints_Y_Regiones.png)

![Mediana y rango de distancia descriptor a descriptor para las transformaciones controladas](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/14_sift/2_Distancia_Bajo_Transformaciones.png)

![Esquema de la región del keypoint y de las representaciones locales SIFT y BRIEF/ORB](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/14_sift/2_Keypoint_Region_Descriptor.svg)

Con Python 3.12 y OpenCV 4.14, las medianas de distancia para los seis puntos fueron, en el orden de las transformaciones anteriores: SIFT `0`, `12,5`, `21,3`, `2,1` y `43,3` unidades L2; ORB `0`, `16`, `45`, `0` y `11` bits Hamming. Cada familia usa su propia escala: estas cifras no permiten declarar que una sea globalmente más robusta. Solo describen estos patrones, keypoints y transformaciones. C++17 con OpenCV 4.6 produce tendencias semejantes, con valores algo distintos.

Implementaciones: [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/14_sift/python/2_descriptores_locales.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/14_sift/cpp/2_descriptores_locales.cpp). El [CSV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/assets/14_sift/2_metricas_descriptores.csv) guarda tipo/dimensión y estadísticas por condición; el [README del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/14_sift/README_6_2.md) explica su ejecución y los límites.

Desde la raíz del repositorio, con un entorno Python que tenga los bindings de OpenCV 4.x:

```bash
python3 OpenCV/14_sift/python/2_descriptores_locales.py
cmake -S OpenCV/14_sift/cpp -B build/14_sift
cmake --build build/14_sift
./build/14_sift/opencv_14_sift /tmp/cv-6-2-cpp
```

El ejemplo no incluye matching; la comparación de vecinos y los filtros se desarrollan en [6.3](#63-matching-y-criterios-de-correspondencia).

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Emparejar descriptor binario con distancia L2 sin justificación | Usar Hamming para binarios y la métrica adecuada al tipo. |
| Comparar SIFT/SURF/ORB sin datos controlados | Fijar imágenes, versión, parámetros y criterio de calidad. |
| Llamar invariante a cualquier descriptor | Precisar transformación, detector, escala/orientación y rango probado. |
| Interpretar distancias entre SIFT y ORB como la misma magnitud | Comparar dentro de cada representación: L2 y Hamming tienen unidades diferentes. |
| Presuponer disponibilidad de SURF | Verificar el módulo y las opciones de compilación de la versión elegida. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Detectores de esquinas y puntos clave](#61-detectores-de-esquinas-y-puntos-clave) | Proporcionan localizaciones a las que se asocia el descriptor. |
| [Matching](#63-matching-y-criterios-de-correspondencia) | Usa distancia de descriptor para proponer parejas. |
| [ORB-SLAM3](SLAM-visual-con-ORB-SLAM3) | Reutiliza ORB para tracking y mapa. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Lowe (2004), SIFT](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf) | Espacio de escalas, orientación y descriptor de histogramas de gradiente. |
| [OpenCV 4.13 — SIFT](https://docs.opencv.org/4.13.0/d7/d60/classcv_1_1SIFT.html) | API actual y descriptor SIFT en `features2d`. |
| [OpenCV 4.13 — ORB](https://docs.opencv.org/4.13.0/db/d95/classcv_1_1ORB.html) | Detector/descriptor, parámetros, dimensión y norma predeterminada. |
| [Rublee et al. (2011), ORB](https://doi.org/10.1109/ICCV.2011.6126544) | Orientación FAST, BRIEF rotado y objetivos de ORB. |
| [Calonder et al. (2012), BRIEF](https://doi.org/10.1109/TPAMI.2011.222) | Tests de diferencias de intensidad y descriptor binario. |
| [OpenCV 4.13 — BRIEF](https://docs.opencv.org/4.13.0/d1/d93/classcv_1_1xfeatures2d_1_1BriefDescriptorExtractor.html) | Longitudes admitidas del descriptor BRIEF y opción de orientar el patrón. |
| [OpenCV 4.13 — SURF](https://docs.opencv.org/4.13.0/d5/df7/classcv_1_1xfeatures2d_1_1SURF.html) | Parámetros de SURF, descriptor extendido y módulo `xfeatures2d`. |
| [OpenCV 4.4 changelog](https://github.com/opencv/opencv/wiki/ChangeLog/1fbc4414210217372cfd0d7ecdfd2ae5dafcc626) | Traslado de SIFT al repositorio principal tras expirar su patente. |

<a id="63-matching-y-criterios-de-correspondencia"></a>
### 6.3. Matching y criterios de correspondencia

Un *matcher* compara los descriptores calculados en dos imágenes y propone parejas. La distancia mide diferencia dentro de la representación elegida; no es una probabilidad de que la pareja sea correcta. El matching produce **candidatos**, que después se pueden evaluar por ambigüedad y consistencia con la escena.

#### Distancia y búsqueda

La métrica debe corresponder al descriptor. SIFT produce vectores de valores reales y normalmente se compara con distancia euclídea **L2**. ORB con `WTA_K=2` produce cadenas binarias y se compara con **Hamming**, que cuenta bits distintos. ORB con `WTA_K=3` o `4` requiere `NORM_HAMMING2`. Comparar descriptores con una norma incompatible cambia el significado de las distancias.

**Brute force (BF)** calcula las distancias entre cada descriptor de consulta y los del otro conjunto, y ordena los candidatos. Es una opción sencilla y exacta para conjuntos modestos. **FLANN** usa estructuras de búsqueda aproximada: el índice KD-tree se emplea habitualmente con descriptores de punto flotante; para binarios se configura una búsqueda LSH. FLANN puede reducir tiempo en conjuntos grandes a cambio de no garantizar el vecino exacto y de requerir parámetros apropiados. Para una pareja de imágenes pequeña, BF suele ser más simple; no hay una aceleración universal.

#### KNN y ratio test

Con `knnMatch(..., k=2)`, cada descriptor de la primera imagen recibe sus dos vecinos más cercanos en la segunda, con distancias `d₁ ≤ d₂`. El **ratio test** acepta la pareja más cercana cuando `d₁/d₂ < τ`. La idea es pedir que el primer candidato destaque frente al segundo; si ambos son parecidos, la asociación local es ambigua. El umbral `τ` depende del descriptor, la escena y el objetivo: no es una probabilidad ni existe un valor óptimo para todo problema. En el ejemplo se fija `τ=0.75` para poder comparar filtros bajo una configuración concreta.

#### Cross-check

Con *cross-check*, una pareja `(Aᵢ,Bⱼ)` se conserva cuando `Bⱼ` es el vecino más cercano de `Aᵢ` y, al buscar en sentido inverso, `Aᵢ` también es el vecino más cercano de `Bⱼ`. Esto impone mutualidad uno a uno y suele eliminar asociaciones, pero no comprueba por sí mismo la geometría. Es un criterio alternativo al ratio test; no hay que interpretarlo como una segunda etapa equivalente ni asumir que los dos filtros retendrán las mismas parejas.

| Criterio | Qué comprueba | Coste/limitación principal |
|---|---|---|
| Vecino más cercano | Menor distancia para cada descriptor de consulta. | Puede asociar varios descriptores de consulta al mismo destino y conserva candidatos ambiguos. |
| KNN + ratio | Compara el mejor candidato con el segundo (`d₁/d₂ < τ`). | Depende de `τ`; puede rechazar puntos repetidos o conservar falsos. |
| Cross-check | Mejor candidato mutuo en ambas direcciones. | Es más restrictivo y puede reducir cobertura; no detecta toda correspondencia falsa. |
| FLANN | Busca vecinos de forma aproximada. | Requiere elegir/configurar índice; el resultado puede no coincidir con BF exacto. |

#### Repeticiones, oclusiones y plantillas

Ventanas repetidas, texturas periódicas y objetos parecidos pueden tener descriptores casi iguales. Una oclusión hace que algunos puntos no tengan pareja visible; desenfoque, iluminación y punto de vista también afectan las distancias. Por tanto, más matches no implica más información fiable. Conviene mirar tanto cuántos candidatos sobreviven como su distribución y, después, comprobar si son coherentes con un modelo geométrico. Esa estimación se estudia en [6.4 RANSAC y homografía](#64-ransac-y-homografia-entre-imagenes), sin duplicarla aquí.

La **correlación de plantillas** es una alternativa cuando se busca una ventana de píxeles conocida en otra imagen. `matchTemplate` desliza una plantilla de tamaño fijo y produce un mapa de puntuación; por ejemplo, `TM_CCOEFF_NORMED` normaliza la correlación. No crea descriptores locales ni resuelve cambios generales de escala o rotación, así que resulta útil para patrones visuales controlados y poco flexible ante cambios geométricos.

**Resumen.** La distancia propone vecinos; ratio y cross-check reducen ambigüedad con reglas distintas. FLANN aproxima búsquedas grandes. Ningún filtro convierte automáticamente un candidato en verdad: las parejas que se usarán para estimar geometría se validan en 6.4.

#### 🧪 Ejemplo integrado

La pareja sintética combina ventanas repetidas, una señal asimétrica, rotación, escala, cambio de brillo/contraste y una oclusión. Se comparan SIFT/L2 y ORB/Hamming con BF: vecino más cercano, KNN/ratio y cross-check. En las figuras, verde significa que el par queda a menos de 6 px de la transformación afín que se usó para generar la segunda imagen; rojo significa que no cumple ese criterio de evaluación. **La transformación solo etiqueta los resultados: el código no estima una homografía, no ejecuta RANSAC y no filtra por geometría.** La imagen de correlación muestra además el efecto de buscar una plantilla fija antes y después de transformar la escena.

![Pareja sintética de entrada con motivos repetidos, región distintiva y cambios controlados](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/16_matching_homografia/3_Imagenes_Entrada.png)

![Ratio test y cross-check como criterios distintos de ambigüedad](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/16_matching_homografia/3_Ratio_Y_CrossCheck.svg)

![Matches SIFT antes y después de los filtros](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/16_matching_homografia/3_Matches_SIFT.png)

![Matches ORB antes y después de los filtros](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/16_matching_homografia/3_Matches_ORB.png)

![Correlación de plantilla en la imagen original y tras giro, escala y cambio de iluminación](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/16_matching_homografia/3_Correlacion_Plantilla.png)

En la ejecución Python/OpenCV 4.14.0, el ratio test retuvo `228/711` matches SIFT, de los que `114` quedaron a menos de 6 px de la transformación conocida; para ORB retuvo `272/1212`, con `177` compatibles. Cross-check retuvo `154` matches SIFT (`109` compatibles) y `350` ORB (`211` compatibles). Estos números describen únicamente la escena sintética, sus parámetros y esta versión de OpenCV. El ratio elegido es un valor demostrativo, no universal. Para la plantilla, la correlación máxima pasó de `1.000` en la imagen original a `0.441` en la transformada; la búsqueda fija no compensó el giro y la escala. El error mostrado tras la transformación compara centros: como la plantilla conserva su forma y tamaño originales, no es una comparación exacta de contornos.

Los programas Python y C++17 y el CSV se encuentran en [recursos del 6.3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/16_matching_homografia). Para ejecutar desde la raíz del repositorio:

```bash
OpenCV/.venv/bin/python OpenCV/16_matching_homografia/python/main.py
cmake -S OpenCV/16_matching_homografia/cpp -B /tmp/cv-6-3
cmake --build /tmp/cv-6-3 --target opencv_16_matching_homografia
/tmp/cv-6-3/opencv_16_matching_homografia /tmp/cv-6-3-cpp
```

Python genera las figuras y C++17 las dos imágenes de entrada y métricas equivalentes. Ambos aceptan una ruta de salida; se indica una carpeta temporal para que un CSV no sobrescriba el del otro programa. El [README del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/16_matching_homografia/README.md) detalla parámetros, archivos y límites. No se estiman correspondencias geométricas en este subapartado.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar L2 con ORB binario o Hamming con SIFT | Elegir norma según tipo de descriptor; para ORB con `WTA_K=3/4`, revisar `NORM_HAMMING2`. |
| Dar por correcta toda pareja más cercana | Tratarla como candidata; valorar ambigüedad, falsos matches y coherencia geométrica posterior. |
| Interpretar `d₁/d₂` como probabilidad o usar `τ` universal | Es una regla heurística; justificar y validar el umbral en el problema concreto. |
| Considerar ratio y cross-check como sinónimos | El primero compara primer y segundo vecino; el segundo impone mutualidad. Comparar su efecto por separado. |
| Aplicar FLANN sin atender a la representación | Elegir índice compatible (KD-tree para valores reales, LSH para binarios) y comprobar calidad/tiempo frente a BF. |
| Esperar que una plantilla tolere giro y escala | Usar matching local u otro método adecuado si el patrón cambia geométricamente. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.2 Descriptores locales](#62-descriptores-locales) | Define las representaciones que se comparan y sus distancias. |
| [RANSAC y homografía](#64-ransac-y-homografia-entre-imagenes) | Evalúa consistencia geométrica de candidatos. |
| [Geometría epipolar](Vision-2D-movimiento-y-estereo#81-geometria-epipolar) | Impone otra restricción para pares de vistas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — `BFMatcher`](https://docs.opencv.org/4.13.0/d3/da1/classcv_1_1BFMatcher.html) | Normas de distancia, búsqueda brute force y mutual nearest neighbor con cross-check. |
| [OpenCV 4.13 — `DescriptorMatcher`](https://docs.opencv.org/4.13.0/db/d39/classcv_1_1DescriptorMatcher.html) | Búsqueda de uno o varios vecinos y API de matching. |
| [OpenCV 4.13 — FLANN matcher](https://docs.opencv.org/4.13.0/d5/d6f/tutorial_feature_flann_matcher.html) | Ratio test y búsqueda aproximada para descriptores reales/binarios. |
| [Lowe (2004), Distinctive Image Features from Scale-Invariant Keypoints](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf) | Motivación del criterio de razón entre las dos distancias más cercanas de SIFT. |
| [OpenCV 4.x — Template Matching](https://docs.opencv.org/4.x/de/da9/tutorial_template_matching.html) | Deslizamiento de plantilla y métodos de puntuación disponibles. |

<a id="64-ransac-y-homografia-entre-imagenes"></a>
### 6.4. RANSAC y homografía entre imágenes

En [6.3](#63-matching-y-criterios-de-correspondencia), los descriptores producen correspondencias candidatas. Aunque el ratio test reduzca asociaciones ambiguas, todavía pueden quedar puntos que no siguen la misma geometría. Este subapartado estima una homografía con consenso robusto y estudia qué significa que una pareja sea *inlier* respecto a ese modelo.

#### La homografía como modelo

Una homografía es una matriz `H` de `3×3`, definida hasta un factor de escala, que transforma coordenadas entre dos planos proyectivos. Con vectores homogéneos, `p' ~ H p`; se divide por la tercera componente para recuperar píxeles. La estimación mínima requiere cuatro pares de puntos en posición general (no colineales). Si se usan más parejas, una estimación ordinaria de mínimos cuadrados puede quedar sesgada por correspondencias incorrectas.

El modelo es adecuado para puntos de una misma superficie plana observada desde dos posiciones. También existe una homografía entre imágenes para una rotación pura de cámara, sin traslación. En una escena 3D con traslación, los objetos a distintas profundidades sufren paralajes distintos: una única `H` puede alinear el plano dominante, pero dejar residuo en otros planos. Por eso RANSAC no puede convertir un modelo inadecuado en uno correcto.

#### Consenso RANSAC y umbral

RANSAC repite estos pasos hasta su límite de iteraciones o confianza:

1. Selecciona una muestra mínima de correspondencias no degeneradas.
2. Estima una homografía provisional.
3. Proyecta los puntos y mide su error de transferencia en píxeles.
4. Considera *inlier* una pareja cuyo error no supera el umbral; el resto es *outlier* para esa hipótesis.
5. Conserva el consenso más fuerte y reestima el modelo con sus inliers.

OpenCV expone este flujo con `findHomography`; la salida incluye la matriz y una máscara que marca las correspondencias aceptadas por el método robusto. En Python, la llamada esencial es:

```python
H, mascara = cv2.findHomography(puntos_A, puntos_B, cv2.RANSAC, 4.0)
```

El programa del ejemplo fija además `maxIters=5000` y `confidence=0.999`. El umbral es una distancia en píxeles: si es demasiado pequeño puede excluir puntos válidos por ruido; si es grande puede admitir asociaciones incorrectas. Debe ajustarse a la resolución y precisión de los puntos, no copiarse como una constante universal. El ejemplo usa `4 px` como valor de trabajo y compara también `2 px` y `8 px`.

La máscara es evidencia de compatibilidad con el modelo y el umbral elegidos, no una etiqueta de verdad. Una correspondencia puede ser correcta para un objeto cercano y aun así quedar fuera del consenso que representa el fondo. También hay que inspeccionar la extensión espacial: un grupo numeroso concentrado en una región pequeña puede determinar mal el comportamiento de la homografía fuera de esa región.

**Resumen.** RANSAC reduce la influencia de matches incompatibles con un modelo. La homografía describe una relación planar (o rotación pura), y un inlier significa “compatible con esta `H` y este umbral”, no “verdadero en toda la escena”.

#### 🧪 Ejemplo integrado

El ejemplo compara dos pares sintéticos. En el primero, toda la textura pertenece a un plano y la imagen B se obtiene con una transformación proyectiva conocida. En el segundo, un fondo y una tarjeta cercana se transforman con homografías distintas para representar paralaje y oclusión. Se detectan y describen puntos SIFT y ORB, se proponen candidatos con el mismo KNN/ratio del 6.3 y se estima `H` con RANSAC. La transformación generadora etiqueta, por separado, si cada match concuerda con su plano real; así se pueden reconocer matches válidos del primer plano que RANSAC rechaza al ajustar el fondo.

![Parejas de entrada para el caso planar y el caso con paralaje](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/16_matching_homografia/4_Parejas_Entrada.png)

![Flujo de muestreo, estimación, residuos y consenso de RANSAC](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/16_matching_homografia/4_Flujo_RANSAC.svg)

![Matches SIFT antes de RANSAC y clasificados como inliers/outliers para cada escena](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/16_matching_homografia/4_Matches_RANSAC_SIFT.png)

![Matches ORB antes de RANSAC y clasificados como inliers/outliers para cada escena](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/16_matching_homografia/4_Matches_RANSAC_ORB.png)

![Alineamiento de las imágenes con la homografía estimada: el plano se registra y el objeto cercano deja residuo por paralaje](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/16_matching_homografia/4_Rectificacion_Planar_Y_Paralaje.png)

Con Python 3.12 y OpenCV 4.14, ratio produjo `649` candidatos SIFT y `415` ORB en el par plano; con `4 px`, RANSAC conservó `467` y `185`, respectivamente. En el par con paralaje, produjo `649` candidatos SIFT y `539` ORB; el modelo global conservó `436` y `234`. La evaluación sintética identifica `464` matches correctos para SIFT y `317` para ORB; RANSAC rechazó `29` y `83` de esos matches porque no siguen la homografía dominante del fondo. Son medidas de estas imágenes y parámetros, no resultados esperables para cualquier escena.

Al pasar de `2 px` a `8 px`, aumentó el número de inliers en todos los casos; en el caso con paralaje también descendió la precisión sintética de los inliers. Por eso el código registra umbral, cobertura en una rejilla, fracción de área convexa y residuos, además del conteo. Las versiones Python/OpenCV 4.14 y C++/OpenCV 4.6 producen conteos cercanos, con pequeñas diferencias por versión y detección; no se presentan como igualdad exacta.

Los programas Python y C++17 y el CSV se encuentran en [recursos del 6.4](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/16_matching_homografia). Para ejecutar desde la raíz del repositorio:

```bash
OpenCV/.venv/bin/python OpenCV/16_matching_homografia/python/4_ransac_homografia.py
cmake -S OpenCV/16_matching_homografia/cpp -B /tmp/cv-6-4
cmake --build /tmp/cv-6-4 --target opencv_16_ransac_homografia
/tmp/cv-6-4/opencv_16_ransac_homografia /tmp/cv-6-4-cpp
```

Python genera las figuras y C++17 las entradas y métricas. Se usa una salida temporal para que el CSV de C++ no sobrescriba el producido por Python. El [README del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/16_matching_homografia/README.md) enumera archivos y parámetros.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Interpretar todo inlier como correspondencia verdadera | Revisar el error, la distribución y la geometría; la máscara solo expresa compatibilidad con la hipótesis. |
| Interpretar todo outlier como match falso | Comprobar si el punto está en otro plano o profundidad; una pareja válida puede no seguir la homografía dominante. |
| Aumentar el umbral para conseguir más inliers | Comparar falsos aceptados y válidos rechazados, y justificarlo con la precisión/resolución del problema. |
| Confiar en un gran consenso concentrado en una esquina | Medir cobertura espacial y revisar qué zonas quedan fuera del soporte de los puntos. |
| Aplicar una homografía a una escena 3D con paralaje | Ajustar el modelo a la geometría (p. ej., homografías por plano) o usar geometría epipolar para vistas generales. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Transformaciones y homografía](#51-coordenadas-y-transformaciones-de-imagen) | Explica el modelo que se estima. |
| [6.3 Matching y criterios de correspondencia](#63-matching-y-criterios-de-correspondencia) | Proporciona los pares de puntos candidatos que RANSAC evalúa. |
| [Geometría epipolar](Vision-2D-movimiento-y-estereo#81-geometria-epipolar) | Modelo apropiado para correspondencias en vistas generales de una escena 3D. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Features2D + Homography](https://docs.opencv.org/4.13.0/d7/dff/tutorial_feature_homography.html) | Flujo de matches, estimación con `findHomography`, máscara robusta y transformación de puntos. |
| [OpenCV 4.x — `findHomography`](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Error de reproyección, umbral en píxeles, máscara de inliers y parámetros de iteraciones/confianza. |
| [Hartley y Zisserman — Multiple View Geometry in Computer Vision](https://www.robots.ox.ac.uk/~vgg/hzbook/) | Geometría proyectiva, homografías inducidas por planos y relación con geometría multivista. |

---

## 🧭 Navegación

- ⬅️ [Procesamiento y segmentación](Vision-2D-procesamiento-y-segmentacion)
- ➡️ [Movimiento y estéreo](Vision-2D-movimiento-y-estereo)
- 🏠 [Inicio del tema](Vision-2D-y-reconstruccion-geometrica)
