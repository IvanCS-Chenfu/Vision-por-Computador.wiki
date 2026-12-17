# 🎞️ Visión 2D — Movimiento y estéreo

⬅️ [Geometría y características](Vision-2D-geometria-y-caracteristicas) · ➡️ [Trabajo Final](Vision-2D-trabajo-final)

Esta hoja trata dos relaciones temporales o geométricas entre imágenes: desplazamiento aparente entre cuadros y correspondencia estéreo entre cámaras. El movimiento de píxeles no identifica por sí solo qué objeto se movió, y la disparidad no se convierte en profundidad métrica sin geometría calibrada.

## 📑 Índice de esta hoja

- [7. Movimiento en secuencias 2D](#7-movimiento-en-secuencias-2d)

  - [7.1. Campo de movimiento y flujo óptico](#71-campo-de-movimiento-y-flujo-optico)

  - [7.2. Flujo óptico disperso y Lucas–Kanade](#72-flujo-optico-disperso-y-lucas-kanade)

  - [7.3. Flujo óptico denso](#73-flujo-optico-denso)

- [8. Geometría multivista, estéreo y profundidad](#8-geometria-multivista-estereo-y-profundidad)

  - [8.1. Geometría epipolar](#81-geometria-epipolar)

  - [8.2. Calibración estéreo y rectificación](#82-calibracion-estereo-y-rectificacion)

  - [8.3. Correspondencia estéreo y mapas de disparidad](#83-correspondencia-estereo-y-mapas-de-disparidad)

  - [8.4. Triangulación, profundidad e incertidumbre](#84-triangulacion-profundidad-e-incertidumbre)

<a id="7-movimiento-en-secuencias-2d"></a>
## 7. Movimiento en secuencias 2D

El flujo óptico estima un campo de desplazamiento aparente a partir de cambios de intensidad entre cuadros. Su interpretación física requiere hipótesis sobre iluminación, textura y movimiento.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["7.1 Campo y supuestos"] --> B["7.2 Lucas–Kanade disperso"]
    A --> C["7.3 Flujo denso"]
    click A "#71-campo-de-movimiento-y-flujo-optico" "Definición"
    click B "#72-flujo-optico-disperso-y-lucas-kanade" "Disperso"
    click C "#73-flujo-optico-denso" "Denso"
```

### 📚 Fuentes del apartado

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Optical Flow](https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html) | Lucas–Kanade disperso y Farnebäck denso. |
| [Lucas and Kanade (1981)](https://ijcai.org/proceedings/1981/127) | Registro iterativo de imágenes y estimación local. |

<a id="71-campo-de-movimiento-y-flujo-optico"></a>
### 7.1. Campo de movimiento y flujo óptico

El objetivo de este subapartado es interpretar qué representa un vector de movimiento en la imagen y reconocer cuándo los píxeles no permiten determinarlo de forma única. Dada una secuencia, el **flujo óptico** describe el desplazamiento aparente de los patrones de intensidad entre cuadros. En cambio, el **campo de movimiento** es la velocidad 2D que resulta de proyectar en la imagen el movimiento real de los puntos 3D visibles. Pueden coincidir, pero el flujo se infiere de la apariencia y puede diferir si cambia la iluminación, aparece una sombra, hay reflejos o falla el seguimiento.

Para un punto de imagen `(x, y)`, escribimos su desplazamiento entre dos cuadros como `(Δx, Δy)` píxeles. Si el intervalo temporal es `Δt`, la velocidad de imagen es `(u, v) = (Δx/Δt, Δy/Δt)` píxeles por segundo. Sin el intervalo temporal conocido, solo debemos hablar de desplazamiento entre cuadros. El vector es bidimensional y está en coordenadas de imagen; no es por sí mismo una velocidad en metros por segundo.

#### Constancia de brillo y restricción local

Una hipótesis habitual es que un punto visible conserva aproximadamente su intensidad mientras se mueve. Para una intensidad `I(x, y, t)`, se expresa como:

```text
I(x, y, t) ≈ I(x + u·Δt, y + v·Δt, t + Δt)
```

Si el movimiento y el cambio entre cuadros son pequeños, una expansión de primer orden da la **restricción de flujo**:

```text
Ix·u + Iy·v + It = 0
```

`Ix` e `Iy` son gradientes espaciales de intensidad y `It` su variación temporal. Es una ecuación para dos incógnitas (`u`, `v`): un píxel aislado no basta para resolver el vector completo. Lucas–Kanade añade la hipótesis de que los píxeles cercanos comparten un movimiento parecido; otros métodos incorporan suavidad u otras restricciones. Esas hipótesis ayudan a completar la información, pero no convierten una zona sin señal u ocluida en una observación fiable.

#### Ambigüedades y fallos de apariencia

![Casos sintéticos de traslación, expansión, oclusión, falta de textura, apertura y variación de iluminación](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/17_flujo_optico/1_Escenarios_Flujo_Optico.png)

![Pareja de cuadros sintéticos de entrada con una traslación horizontal conocida de 12 píxeles](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/17_flujo_optico/1_pareja_traslacion.png)

La figura sintetiza seis situaciones. La expansión produce vectores distintos según la posición; conocerlos no indica por sí solo la profundidad ni la velocidad 3D. Si un objeto se mueve sobre un fondo fijo, el campo contiene movimientos distintos por región; una oclusión crea píxeles sin pareja visible. En una superficie uniforme los gradientes son casi nulos y la imagen no restringe el movimiento. El desenfoque y los cambios grandes entre cuadros también debilitan la aproximación local.

En el **problema de apertura**, una ventana pequeña sobre un borde recto revela el movimiento perpendicular al borde, pero no el componente paralelo: ese desplazamiento cambia poco o nada el patrón local observado. Una esquina o más contexto puede aportar gradientes en otra dirección. La tabla del [ejercicio reproducible 7.1](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/17_flujo_optico) recoge la interpretación de cada caso; los valores cualitativos no son medidas de un estimador.

La constancia de brillo falla cuando cambia la exposición o la iluminación, aunque la escena esté quieta. Por ello, un cambio de intensidad no debe confundirse automáticamente con movimiento. Además, el flujo no asigna identidad ni significado a los píxeles: separar cámara y objeto, mantener tracks semánticos o estimar movimiento 3D requiere contexto, geometría y métodos adicionales.

#### 🧪 Ejemplo integrado

Los programas generan patrones sintéticos con traslación conocida y los contrastan con expansión, objeto móvil, borde, zona uniforme y cambio de brillo. El ejercicio permite clasificar qué componente está respaldada por la imagen y qué casos quedan ambiguos, sin ejecutar un estimador de flujo. La implementación está disponible en [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/17_flujo_optico/python/1_campo_movimiento_flujo.py), [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/17_flujo_optico/cpp) y [README del ejercicio](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/17_flujo_optico/README_7_1.md).

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar «velocidad» a cualquier vector entre cuadros | El desplazamiento está en píxeles por pareja; divide por `Δt` para obtener píxeles por segundo y usa geometría/profundidad para unidades métricas. |
| Confundir flujo óptico con campo de movimiento real | El primero describe apariencia; el segundo, proyección del movimiento 3D. Cambios fotométricos pueden separarlos. |
| Asignar confianza alta a una pared uniforme u oclusión | La primera carece de gradientes y la segunda de correspondencia visible; marca incertidumbre o descarta esa región. |
| Esperar dos componentes a partir de un borde aislado | El borde restringe principalmente la componente normal; hace falta otra orientación o más contexto para completar la solución. |
| Tratar un cambio de brillo como prueba de movimiento | Comprueba exposición, iluminación, sombras y reflejos antes de atribuirlo a desplazamiento. |

#### 💡 Resumen

El flujo óptico es movimiento aparente en coordenadas de imagen. La constancia de brillo y la linealización local permiten formular una restricción, pero un solo gradiente no determina dos componentes. Textura, visibilidad, iluminación, intervalo temporal y geometría condicionan lo que puede concluirse.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Detectores de puntos clave](Vision-2D-geometria-y-caracteristicas#61-detectores-de-esquinas-y-puntos-clave) | Las esquinas aportan gradientes en varias direcciones y son puntos útiles para el flujo disperso. |
| [Flujo disperso y Lucas–Kanade](#72-flujo-optico-disperso-y-lucas-kanade) | Introduce una solución local para seguir puntos y trata la condición de apertura con una ventana. |
| [Flujo óptico denso](#73-flujo-optico-denso) | Extiende la estimación a una rejilla por píxel y mantiene limitaciones en regiones ambiguas. |
| [Separar ego-motion y movimiento](Scene-understanding-4-camara-movil-escena-dinamica#4-1-separar-ego-motion-y-movimiento-de-objetos) | Usa geometría y pistas semánticas para explicar el flujo. |
| [Geometría epipolar](#81-geometria-epipolar) | Añade restricciones geométricas entre vistas de cámaras diferentes. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [MIT Vision Book — Optical Flow](https://visionbook.mit.edu/optical_flow.html) | Diferencia entre flujo observado y movimiento proyectado, constancia de brillo y restricción diferencial. |
| [Stanford CS231A — Optical Flow (PDF)](https://web.stanford.edu/class/cs231a/course_notes/09-optical-flow.pdf) | Definición del campo de movimiento y derivación de la restricción bajo la hipótesis local. |
| [Horn y Schunck (1981), “Determining optical flow”](https://www.sciencedirect.com/science/article/pii/0004370281900242) | Ambigüedad de la restricción local y necesidad de restricciones adicionales para estimar el campo. |

<a id="72-flujo-optico-disperso-y-lucas-kanade"></a>
### 7.2. Flujo óptico disperso y Lucas–Kanade

Lucas–Kanade estima desplazamiento para puntos seleccionados suponiendo movimiento similar en una ventana pequeña. El ajuste por mínimos cuadrados usa los gradientes locales; pirámides permiten tratar desplazamientos mayores al resolver primero escalas reducidas. Shi–Tomasi o Harris pueden seleccionar puntos con estructura apropiada.

La función de OpenCV devuelve puntos, estado y a veces error asociado. El estado no es una identidad persistente: los puntos pueden perderse y no deben reciclarse como si fueran tracks semánticos largos sin gestión adicional.

**Resumen.** El método es disperso, eficiente y local; su salida debe filtrarse ante oclusión, cambios grandes y regiones mal condicionadas.

#### 🧪 Ejemplo integrado

```python
p1, estado, error = cv2.calcOpticalFlowPyrLK(anterior, siguiente, p0, None)
```

Se conservan los puntos cuyo estado indica seguimiento válido y se evalúan sus desplazamientos; no basta con dibujar todos los puntos devueltos.

> **Código/vídeo — TODO:** seguir esquinas en un clip con movimiento suave, rápido y oclusión; mostrar estado y pérdida de puntos.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Reutilizar puntos perdidos | Filtrar por estado/residuo y volver a detectar cuando convenga. |
| Usar ventana pequeña para gran desplazamiento | Ajustar pirámide y comprobar que la apariencia sigue siendo comparable. |
| Llamar identidad estable al punto | Distinguir seguimiento local de identificación entre oclusiones o sesiones. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Detectores de puntos clave](Vision-2D-geometria-y-caracteristicas#61-detectores-de-esquinas-y-puntos-clave) | Aporta puntos iniciales con textura en varias direcciones. |
| [Identidad temporal en Scene understanding](Scene-understanding-2-camara-fija-escena-dinamica#2-2-identidad-y-estado-a-traves-del-video) | Gestiona tracks de objetos a nivel semántico. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Lucas–Kanade Optical Flow](https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html) | `calcOpticalFlowPyrLK`, selección de puntos y pirámide. |
| [Lucas and Kanade (1981)](https://ijcai.org/proceedings/1981/127) | Método de alineamiento local. |

<a id="73-flujo-optico-denso"></a>
### 7.3. Flujo óptico denso

Un método denso asigna vector a cada píxel, aunque algunos sean poco fiables. Farnebäck aproxima vecindarios mediante polinomios y estima desplazamiento entre cuadros; sus parámetros determinan escala, ventana y suavizado. Visualizar dirección como tono y magnitud como intensidad ayuda a inspeccionar, pero una visualización coloreada no es una medida física directa.

El campo denso permite examinar movimiento extendido, pero cuesta más y puede propagar estimaciones erróneas en zonas homogéneas, ocluidas o con cambio de brillo. Validación temporal y confianza son necesarias para usarlo en una aplicación.

**Resumen.** Flujo denso amplía cobertura, no certeza: cada vector sigue sujeto a apariencia y geometría.

#### 🧪 Ejemplo integrado

En un clip de cámara fija se puede visualizar el flujo de un objeto que cruza el fondo. Si la cámara se mueve, el campo incluye además el movimiento aparente del entorno.

> **Código/figura — TODO:** calcular flujo Farnebäck y visualizar dirección/magnitud sobre un clip; marcar baja confianza en paredes lisas y oclusiones.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Interpretar todo vector como fiable | Marcar o descartar zonas ambiguas y ocluidas. |
| Comparar magnitudes sin controlar intervalo entre cuadros | Registrar FPS/tiempo real entre cuadros. |
| Usar color HSV de visualización como unidad | Convertir magnitudes a píxeles/cuadro o escala métrica calibrada. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Flujo disperso](#72-flujo-optico-disperso-y-lucas-kanade) | Contrasta cobertura completa y puntos seleccionados. |
| [Fondo, movimiento y semántica](Scene-understanding-2-camara-fija-escena-dinamica#2-1-fondo-movimiento-y-semantica) | Combina movimiento con modelo de fondo y detecciones. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Dense Optical Flow](https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html) | Método Farnebäck y visualización del campo denso. |
| [Farnebäck, Two-Frame Motion Estimation Based on Polynomial Expansion](https://doi.org/10.1007/3-540-45103-X_50) | Formulación del método de flujo denso. |

<a id="8-geometria-multivista-estereo-y-profundidad"></a>
## 8. Geometría multivista, estéreo y profundidad

Dos vistas permiten triangulación si existe calibración y correspondencia. El pipeline separa restricción epipolar, rectificación, disparidad y evaluación de profundidad.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["8.1 Geometría epipolar"] --> B["8.2 Calibración y rectificación"]
    B --> C["8.3 Correspondencia y disparidad"]
    C --> D["8.4 Triangulación y error"]
    click A "#81-geometria-epipolar" "Epipolar"
    click B "#82-calibracion-estereo-y-rectificacion" "Rectificación"
    click C "#83-correspondencia-estereo-y-mapas-de-disparidad" "Disparidad"
    click D "#84-triangulacion-profundidad-e-incertidumbre" "Profundidad"
```

### 📚 Fuentes del apartado

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Camera calibration and 3D reconstruction](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Calibración estéreo, rectificación, disparidad y reproyección a 3D. |
| [OpenCV — calib3d tutorial index](https://docs.opencv.org/4.x/d9/db7/tutorial_py_table_of_contents_calib3d.html) | Recorrido de tutoriales de calibración y reconstrucción. |

<a id="81-geometria-epipolar"></a>
### 8.1. Geometría epipolar

El centro de cada cámara y un punto 3D definen un plano epipolar; su intersección con el plano de imagen forma una línea epipolar. Por ello, un punto en una imagen restringe su pareja a una línea en la otra, bajo el modelo de cámara y correspondencia.

La matriz fundamental relaciona coordenadas de píxel sin requerir intrínsecos conocidos; la matriz esencial expresa la relación en coordenadas normalizadas para cámaras calibradas. Son modelos distintos y sus estimaciones pueden degenerar con escenas planas, movimiento pequeño o correspondencias mal distribuidas.

**Resumen.** Geometría epipolar reduce búsqueda y permite comprobar consistencia; no resuelve la correspondencia por sí sola.

#### 🧪 Ejemplo integrado

Tras emparejar puntos, se estima una matriz fundamental robusta y se dibuja la línea correspondiente en la otra vista. Una línea que queda lejos del punto emparejado revela error o modelo inadecuado.

> **Código/figura — TODO:** estimar F en pares calibrados/no calibrados y visualizar líneas/residuales; mostrar un caso degenerado.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Intercambiar puntos entre imágenes al estimar F | Mantener orden consistente y validar líneas epipolares. |
| Mezclar F y E | Documentar coordenadas píxel o normalizadas y matriz usada. |
| Creer que toda coincidencia sobre la línea es verdadera | Usar apariencia, unicidad y consistencia adicional. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [RANSAC y homografía](Vision-2D-geometria-y-caracteristicas#64-ransac-y-homografia-entre-imagenes) | Comparte correspondencias y verificación robusta con otro modelo. |
| [Calibración estéreo](#82-calibracion-estereo-y-rectificacion) | Convierte restricciones en una disposición de imágenes rectificadas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — calib3d](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Matrices esencial/fundamental y funciones de estimación. |
| [Hartley and Zisserman, Multiple View Geometry](https://www.robots.ox.ac.uk/~vgg/hzbook/) | Tratamiento geométrico de cámaras y vistas múltiples. |

<a id="82-calibracion-estereo-y-rectificacion"></a>
### 8.2. Calibración estéreo y rectificación

La calibración estéreo combina intrínsecos de cada cámara con la transformación rígida entre sus marcos. La baseline es la separación geométrica entre centros ópticos. Si las cámaras capturan en momentos distintos una escena dinámica, sus imágenes no representan el mismo estado y las correspondencias se deterioran.

La rectificación transforma imágenes para alinear epipolares, idealmente en filas comunes. Tras rectificar, la búsqueda estéreo se reduce a una dimensión horizontal. Se valida con puntos/líneas epipolares y se revisa el recorte, la resolución y la cámara de proyección nueva.

**Resumen.** La rectificación facilita la búsqueda solo si calibración, correspondencia temporal y geometría se sostienen.

#### 🧪 Ejemplo integrado

Un tablero observado por ambas cámaras en varias posiciones permite estimar su relación. Tras rectificar, las esquinas de una misma fila deben quedar aproximadamente alineadas; residuales verticales grandes señalan problemas.

> **Código/figura — TODO:** calibrar y rectificar un par con datos identificados; mostrar líneas horizontales, ROI válida y error vertical residual.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar parámetros de cámaras con zoom/foco cambiados | Mantener configuración fija o recalibrar. |
| Ignorar sincronización | Registrar captura y comprobar escena dinámica. |
| Asumir rectificación correcta por aspecto visual | Medir residuales epipolares y revisar puntos en todo el campo. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración monocular](Vision-2D-geometria-y-caracteristicas#53-calibracion-y-correccion-de-distorsion) | Aporta intrínsecos y distorsión para cada cámara. |
| [Disparidad](#83-correspondencia-estereo-y-mapas-de-disparidad) | Requiere imágenes rectificadas para búsqueda horizontal simplificada. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — Stereo calibration and rectification](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | `stereoCalibrate`, `stereoRectify` y mapas de rectificación. |
| [Zhang (2000)](https://doi.org/10.1109/34.888718) | Calibración de cada cámara mediante patrón plano. |

<a id="83-correspondencia-estereo-y-mapas-de-disparidad"></a>
### 8.3. Correspondencia estéreo y mapas de disparidad

La disparidad es el desplazamiento horizontal entre proyecciones correspondientes en imágenes rectificadas. Métodos locales comparan ventanas; block matching y SGBM son opciones clásicas de OpenCV con costes y parámetros distintos. Correlación normalizada es una medida local posible, sensible a ventana y apariencia.

La búsqueda falla en superficies sin textura, patrones repetidos, oclusiones, reflejos y bordes; los filtros de unicidad y consistencia ayudan, pero marcan regiones inválidas o pueden descartar datos buenos. El mapa debe conservar escala y convención de disparidad de la API. SGBM puede devolver enteros escalados, por lo que la conversión a unidades de píxel se verifica según el formato usado.

**Resumen.** Disparidad es correspondencia convertida a desplazamiento; los valores inválidos deben identificarse antes de calcular 3D.

#### 🧪 Ejemplo integrado

Al aumentar tamaño de ventana, se suavizan errores aislados, pero se mezclan superficies en bordes. Un objeto fino puede desaparecer en disparidad aunque sea visible en ambas imágenes.

> **Código/figura — TODO:** comparar BM y SGBM sobre el mismo par, indicar unidades/valores inválidos y mostrar límites en oclusiones y baja textura.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Interpretar todo valor de disparidad como válido | Aplicar máscara de validez y rango de búsqueda. |
| Usar parámetros sin considerar baseline/profundidad esperada | Definir rango de disparidad según escena y calibración. |
| Olvidar escala fija del resultado entero | Revisar documentación del algoritmo y normalizar antes de reproyectar. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Rectificación](#82-calibracion-estereo-y-rectificacion) | Coloca correspondencias en filas compatibles. |
| [Triangulación](#84-triangulacion-profundidad-e-incertidumbre) | Convierte disparidad válida en profundidad 3D. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — StereoSGBM](https://docs.opencv.org/4.x/d2/d85/classcv_1_1StereoSGBM.html) | Parámetros y escala de salida del algoritmo SGBM. |
| [OpenCV — calib3d](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | `StereoBM`, `StereoSGBM` y reproyección de disparidad. |

<a id="84-triangulacion-profundidad-e-incertidumbre"></a>
### 8.4. Triangulación, profundidad e incertidumbre

Con cámaras rectificadas, una relación ideal de estéreo aproxima profundidad como (Z=fB/d): focal (f) y baseline (B) deben estar en unidades consistentes, y (d) es disparidad corregida. La fórmula evidencia que pequeños errores de disparidad tienen mayor efecto cuando (d) es pequeño, es decir, para puntos lejanos. En geometría general, la triangulación usa proyecciones y correspondencias en varios marcos.

La reproyección de disparidad con la matriz (Q) de rectificación produce coordenadas 3D. Se valida mediante reproyección a imágenes, unidades, límites de profundidad y una referencia si existe. Oclusiones, calibración, baseline y correspondencias aportan incertidumbre. Una nube estéreo inicial suele ser dispersa o contener huecos; el procesamiento de nube queda en Open3D.

**Resumen.** La profundidad depende de disparidad y calibración; reportar máscara de validez, marco, unidad y error importa tanto como producir una nube.

#### 🧪 Ejemplo integrado

Si dos puntos tienen errores de disparidad similares, el más lejano tendrá mayor error relativo de profundidad. Una prueba con medidas conocidas permite cuantificar si la precisión sirve para la tarea.

> **Gráfica/código — TODO:** propagar un error de disparidad a profundidad y reproyectar un mapa con puntos inválidos excluidos; mostrará incertidumbre creciente con distancia.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Mezclar milímetros y metros en baseline/focal | Declarar unidades y comprobar unidad final. |
| Usar disparidad cero como profundidad válida | Marcarla como inválida antes de dividir/reproyectar. |
| Presentar nube como medición sin error | Validar escala, reproyección y referencia; informar límites. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D) | Continúa limpieza, filtrado y representación de la nube. |
| [Geometría 3D en Scene understanding](Scene-understanding-1-imagen-aislada#1-2-geometria-de-una-observacion) | Usa profundidad y marco de cámara para localizar objetos observados. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV — `reprojectImageTo3D`](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Conversión de disparidad en coordenadas 3D mediante (Q). |
| [OpenCV — calib3d](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Triangulación y operaciones estéreo. |

---

## 🧭 Navegación

- ⬅️ [Geometría y características](Vision-2D-geometria-y-caracteristicas)
- ➡️ [Trabajo Final](Vision-2D-trabajo-final)
- 🏠 [Inicio del tema](Vision-2D-y-reconstruccion-geometrica)
