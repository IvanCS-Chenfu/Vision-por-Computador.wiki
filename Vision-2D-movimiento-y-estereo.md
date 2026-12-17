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

El flujo disperso estima desplazamientos solo en puntos elegidos, en vez de calcular un vector para cada píxel. **Lucas–Kanade** busca el movimiento de cada punto dentro de una ventana local y supone que los píxeles de esa ventana tienen desplazamientos parecidos. La ventana reúne varias observaciones de la restricción de flujo de [7.1](#71-campo-de-movimiento-y-flujo-optico) y permite ajustar dos componentes por mínimos cuadrados.

#### Ajuste local y calidad de los puntos

Para los píxeles `q` de una ventana `Ω`, el ajuste idealiza el problema como:

```text
min(u,v) Σ(q∈Ω) [Ix(q)·u + Iy(q)·v + It(q)]²
```

La matriz normal que se resuelve contiene los gradientes espaciales:

```text
G = Σ(q∈Ω) [[Ix², Ix·Iy], [Ix·Iy, Iy²]]
```

Si ambos autovalores de `G` son grandes, la ventana tiene variación en dos direcciones y el desplazamiento puede quedar bien condicionado. Si ambos son pequeños, la región es casi uniforme; si uno domina y el otro es pequeño, se parece a un borde y conserva la ambigüedad del [problema de apertura](#71-campo-de-movimiento-y-flujo-optico). Esto conecta Lucas–Kanade con la calidad de esquinas de [Shi–Tomasi y Harris](Vision-2D-geometria-y-caracteristicas#61-detectores-de-esquinas-y-puntos-clave): las esquinas suelen aportar gradiente en dos direcciones.

La hipótesis local puede fallar si la ventana cruza un borde entre objetos con movimientos distintos, si el punto se ocluye o si la apariencia cambia. Una ventana mayor suma evidencia, pero puede mezclar movimientos; una menor respeta mejor la localidad y puede quedar mal condicionada.

#### Pirámides para desplazamientos mayores

La versión piramidal resuelve primero el seguimiento en imágenes reducidas, donde un desplazamiento grande ocupa menos píxeles, y propaga/refina el resultado hacia las escalas más finas. En OpenCV, `maxLevel` es el índice máximo de nivel permitido: `0` significa trabajar sin niveles adicionales. La pirámide amplía el rango útil, pero no recupera textura ausente ni resuelve por sí sola oclusiones o cambios de apariencia.

#### Salida y ciclo de vida de un track

`goodFeaturesToTrack` puede proponer esquinas iniciales mediante el criterio de Shi–Tomasi. `calcOpticalFlowPyrLK` devuelve las posiciones nuevas y un vector `status`: un valor distinto de cero indica que el método encontró flujo para ese punto en esa pareja de imágenes. Si `status` es cero, el valor de `err` correspondiente no está definido; cuando sí existe, su significado depende de los flags usados. Ninguno de esos datos es una probabilidad calibrada ni una identidad persistente.

Una comprobación **forward–backward** estima el punto de anterior a siguiente y luego lo vuelve a seguir hacia atrás. La distancia entre la posición original y la recuperada sirve para rechazar algunos seguimientos inconsistentes. El umbral es una decisión de la aplicación, no una garantía; puede fallar junto con el estimador.

Al pasar de cuadro a cuadro, una aplicación debe conservar las correspondencias válidas, descartar las fallidas y, si necesita más cobertura, detectar nuevos puntos. Los identificadores que aparecen en una visualización de tracks pertenecen a esa gestión local. Tras una oclusión, una esquina redetectada no recupera automáticamente la identidad anterior; enlazar objetos a través de oclusiones requiere tracking semántico u otras pistas.

#### 🧪 Ejemplo integrado

El ejercicio genera una secuencia determinista con textura, movimiento suave, desplazamiento rápido y un ocultador temporal. Selecciona esquinas, sigue cada punto entre cuadros, filtra por estado, límites de imagen y consistencia forward–backward, y redetecta puntos cuando bajan los activos. Las trayectorias coloreadas muestran una muestra de los tracks; la tabla de eventos conserva el resultado por punto y cuadro.

![Trayectorias de esquinas en movimiento suave, rápido, oclusión y recuperación](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/17_flujo_optico/2_trayectorias_lucas_kanade.png)

![Cantidad de puntos activos, nuevas detecciones y pérdidas acumuladas durante la secuencia](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/17_flujo_optico/2_estado_tracks.png)

Los datos de esta ejecución ilustran el efecto de volver a detectar puntos: con Python 3.12/OpenCV 4.14 terminaron 104 tracks activos y se registraron 124 pérdidas a lo largo de los 36 cuadros; C++17/OpenCV 4.6 terminó con 104 activos y 123 pérdidas. Los recuentos dependen del build y de la discretización, no son una medida universal de calidad. La secuencia de entrada y sus parámetros están en [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/17_flujo_optico/python/2_seguimiento_lucas_kanade.py), [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/17_flujo_optico/cpp/2_seguimiento_lucas_kanade.cpp) y el [README del ejercicio](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/17_flujo_optico/README_7_2.md).

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Conservar un punto solo porque OpenCV devuelve una coordenada | Filtra el `status`, comprueba que la posición esté dentro de la imagen y usa una validación adicional si la tarea la requiere. |
| Tratar `err` como confianza universal | Consulta los flags activos y no interpretes `err` cuando `status` indica fallo; el código usa consistencia forward–backward como diagnóstico adicional. |
| Esperar que una pirámide resuelva cualquier salto | Revisa el desplazamiento entre cuadros y la textura; los niveles finitos no recuperan correspondencias destruidas. |
| Ampliar la ventana sin considerar límites de objeto | Una ventana que cruza dos movimientos mezcla sus gradientes y puede seguir un desplazamiento que no representa ninguno de los dos. |
| Reutilizar la posición de un punto perdido como si conservara identidad | Descártala, vuelve a detectar si hace falta y trata la identidad tras oclusión como un problema separado. |

#### 💡 Resumen

Lucas–Kanade ajusta el flujo en una ventana y la pirámide ayuda con desplazamientos mayores. El estado de la API solo informa si encontró flujo según sus criterios; la aplicación debe filtrar, gestionar pérdidas y detectar nuevos puntos. Un track local no equivale a la identidad persistente de un objeto.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Campo de movimiento, constancia de brillo y apertura](#71-campo-de-movimiento-y-flujo-optico) | Proporciona la ecuación local y explica por qué un borde aislado no fija dos componentes. |
| [Detectores de puntos clave](Vision-2D-geometria-y-caracteristicas#61-detectores-de-esquinas-y-puntos-clave) | Shi–Tomasi/Harris seleccionan regiones con gradientes útiles para el ajuste local. |
| [Flujo óptico denso](#73-flujo-optico-denso) | Contrasta el seguimiento de puntos con una estimación distribuida por píxel. |
| [Identidad temporal en Scene understanding](Scene-understanding-2-camara-fija-escena-dinamica#2-2-identidad-y-estado-a-traves-del-video) | Gestiona identidad de objetos, una tarea distinta de propagar puntos locales. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Optical Flow](https://docs.opencv.org/4.13.0/d4/dee/tutorial_optical_flow.html) | Ventana local de Lucas–Kanade, uso de Shi–Tomasi y seguimiento piramidal con `calcOpticalFlowPyrLK`. |
| [OpenCV 4.13 — Motion Analysis and Object Tracking](https://docs.opencv.org/4.13.0/dc/d6b/group__video__track.html) | Parámetros de la pirámide, posición nueva, estado y significado condicional de `err`. |
| [Lucas y Kanade (1981), “An Iterative Image Registration Technique with an Application to Stereo Vision”](https://ijcai.org/proceedings/1981/127) | Ajuste local por mínimos cuadrados para registro/seguimiento entre imágenes. |

<a id="73-flujo-optico-denso"></a>
### 7.3. Flujo óptico denso

El **flujo óptico denso** estima un vector de desplazamiento para cada píxel de la primera imagen. Frente a los puntos elegidos por Lucas–Kanade en [7.2](#72-flujo-optico-disperso-y-lucas-kanade), ofrece un campo espacial completo que resulta cómodo para visualizar movimiento de regiones. «Denso» describe dónde se calcula una estimación; no significa que cada vector sea observable o correcto.

#### Farnebäck: una estimación local por pirámide

Farnebäck aproxima la intensidad en vecindarios pequeños mediante polinomios cuadráticos. Al comparar cómo cambian sus coeficientes entre dos imágenes, infiere el desplazamiento que mejor alinea la estructura local. La implementación acumula evidencia en una ventana y refina el campo en varios niveles de una pirámide. Es un método clásico y práctico para secuencias pequeñas/moderadas, no una garantía de precisión ni un modelo semántico de objetos.

En OpenCV, `calcOpticalFlowFarneback` recibe dos imágenes monocromas del mismo tamaño y devuelve un arreglo de vectores `(dx, dy)`. Las componentes representan desplazamiento en píxeles **entre esta pareja de cuadros**, con el convenio de coordenadas de imagen: `x` crece hacia la derecha y `y` hacia abajo. Los parámetros tienen efectos acoplados:

| Parámetro | Función y compromiso |
|---|---|
| `pyr_scale`, `levels` | Escala entre niveles y número máximo de niveles. Una pirámide ayuda con desplazamientos grandes; reducir mucho pierde detalle y añadir niveles no recupera una correspondencia ambigua. |
| `winsize` | Tamaño del vecindario de promedio. Ventanas mayores suavizan y toleran ruido, pero pueden mezclar movimientos distintos a ambos lados de un borde. |
| `iterations` | Refinamientos por nivel. Más iteraciones cuestan más y no garantizan una solución mejor si fallan las hipótesis de apariencia. |
| `poly_n`, `poly_sigma` | Tamaño y suavizado de la expansión polinómica local. Determinan el detalle que se conserva frente a la robustez al ruido. |
| `flags` | Activa opciones de inicialización o uso de un campo previo; debe documentarse al comparar resultados. |

No se deben ajustar todos a la vez sin un criterio. El ejemplo mantiene fija la pirámide, iteraciones y expansión polinómica, y compara `winsize` de 9, 21 y 35 píxeles; así se observa el compromiso de suavizado con una variable cada vez.

#### Visualización y escala

En una representación HSV habitual, el tono codifica la dirección y el valor la magnitud. La figura usa un máximo visual **fijo de 32 px por pareja** en las dos escenas; los vectores que superan ese límite se saturan. Mantener la misma escala hace comparables las intensidades. Una normalización independiente por imagen puede dar más contraste local, pero no permite comparar colores/intensidades entre imágenes como si compartieran escala.

![Entradas sintéticas, flujo denso, error respecto a la referencia y tracks dispersos](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/17_flujo_optico/3_Entrada_Y_Flujo_Denso.png)

La primera fila traslada una textura 8 px a la derecha y 5 px hacia abajo. La segunda combina un fondo quieto con un rectángulo que se mueve `(26, 12)` px; el marco azul marca su posición inicial y el naranja la final. En la columna HSV, la dirección se ve en el tono; la intensidad se interpreta con el máximo fijo indicado. El panel de error compara con el desplazamiento conocido y pinta en gris los píxeles excluidos por oclusión, aparición en el borde u otra falta de correspondencia válida. Las flechas azules muestrean el campo denso y las trayectorias verdes muestran puntos seguidos con Lucas–Kanade.

La estimación no distingue por sí sola movimiento de objeto y de cámara. Regiones uniformes aportan poca evidencia; bordes conservan la ambigüedad de apertura; oclusiones y desoclusiones no tienen pareja visible; cambios de exposición, iluminación y reflejos contradicen la constancia de brillo. Por ello, un flujo denso también necesita máscaras, consistencia temporal u otra señal si la aplicación requiere fiabilidad.

#### Evaluación controlada y comparación con flujo disperso

Las escenas sintéticas proporcionan el movimiento de referencia. Se calcula el **error endpoint** por píxel como la distancia euclídea entre el vector estimado y el conocido, y se resume solo sobre la máscara de píxeles con correspondencia visible en ambas imágenes. No se penaliza como «error del método» un píxel oculto que no tiene una respuesta observable. Lucas–Kanade se evalúa en las esquinas detectadas que sobreviven al estado de seguimiento, están dentro de la imagen y caen en la máscara válida.

![Error endpoint medio de Farnebäck por tamaño de ventana en las dos escenas](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/17_flujo_optico/3_Error_Por_Ventana.png)

En Python 3.12/OpenCV 4.14, la traslación uniforme dio 0,0029 px de error medio para `winsize=21` y 0,0047 px en los puntos Lucas–Kanade evaluados. En la escena por capas, Farnebäck dio 4,1672 px con ventana 21 y Lucas–Kanade 5,7333 px. El C++17 con OpenCV 4.6 obtuvo 0,0033 px y 0,0045 px en la traslación; en la escena por capas, 4,4688 px para Farnebäck y 4,2636 px para Lucas–Kanade. Los resultados pequeños de traslación corresponden a un caso sintético favorable. En la escena con borde móvil, el orden cambia según implementación/build: no hay un ganador universal. Farnebäck calcula un vector para todos los píxeles; aproximadamente el 97 % de la imagen tiene referencia válida para puntuarlo. Lucas–Kanade aporta tracks evaluables en menos del 0,1 % de los píxeles. La columna de porcentaje mide muestras evaluables sobre la imagen, no la confianza del flujo.

![Métricas por escena y método, incluidas las muestras evaluables y los percentiles](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/17_flujo_optico/3_metricas_flujo_denso.png)

La imagen del campo, las métricas y el error son complementarios: una cifra media puede ocultar errores grandes concentrados en los bordes, visibles en el percentil 90 y en el mapa espacial. Los [resultados Python](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/17_flujo_optico/3_metricas_flujo_denso.csv) y [C++17](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/17_flujo_optico/3_metricas_flujo_denso_cpp.csv) conservan el número de muestras evaluables, su porcentaje sobre la imagen, la media, la mediana y el percentil 90. En Farnebäck, las muestras son los píxeles con referencia válida; en Lucas–Kanade, los tracks evaluables. Las diferencias entre versiones se esperan porque Python y C++ usan texturas aleatorias deterministas distintas y builds de OpenCV distintos. Son demostraciones controladas, no una evaluación de datos reales.

#### 🧪 Ejemplo integrado

El ejercicio construye dos parejas reproducibles: una traslación conocida y un objeto texturizado que se desplaza sobre un fondo con una región ocluida. Ejecuta Farnebäck con tres tamaños de ventana, contrasta el campo con Lucas–Kanade disperso y calcula errores solo donde se conoce una correspondencia visible. Python genera las figuras y los CSV; C++17 calcula y guarda las mismas clases de métricas. Consulta el [README del ejemplo 7.3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/17_flujo_optico/README_7_3.md), el [código Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/17_flujo_optico/python/3_flujo_optico_denso.py) y el [código C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/17_flujo_optico/cpp/3_flujo_optico_denso.cpp).

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que denso equivale a fiable | Revisar textura, oclusión, bordes y consistencia; en las zonas sin correspondencia no existe una referencia recuperable. |
| Comparar el brillo de mapas normalizados por separado | Fijar y rotular una escala visual común, o conservar los vectores numéricos originales. |
| Interpretar el color HSV como una magnitud física | Consultar el campo `(dx,dy)` en píxeles por pareja; HSV solo codifica el vector con una escala elegida para mostrarlo. |
| Interpretar el porcentaje de muestras evaluables como confianza o porcentaje de vectores calculados | Farnebäck calcula un vector en cada píxel; el porcentaje describe qué parte de la imagen tiene referencia válida. En Lucas–Kanade describe la densidad de tracks evaluables. |
| Comparar métodos sin informar la densidad de muestras evaluadas | Reportar máscara, cantidad y porcentaje de píxeles o tracks evaluados junto a los errores bajo esa referencia. |
| Aumentar la ventana para reducir el error sin revisar bordes | Inspeccionar objetos cercanos: una ventana grande puede promediar movimientos de capas diferentes. |

**Resumen.** Farnebäck produce un vector en cada píxel, pero no confianza ni identidad de objeto. La escala de visualización debe mantenerse explícita; oclusiones deben excluirse de una evaluación con referencia. La comparación informa qué fracción de la imagen aporta muestras evaluables: píxeles con referencia válida para el campo denso y tracks válidos para Lucas–Kanade. Esa fracción no mide confianza; los errores deben leerse junto a la máscara y al mapa espacial.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Flujo disperso](#72-flujo-optico-disperso-y-lucas-kanade) | Contrasta el campo por píxel con tracks en esquinas y sus estados. |
| [Fondo, movimiento y semántica](Scene-understanding-2-camara-fija-escena-dinamica#2-1-fondo-movimiento-y-semantica) | Combina movimiento con modelo de fondo y detecciones. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Optical Flow](https://docs.opencv.org/4.13.0/d4/dee/tutorial_optical_flow.html) | Uso de Farnebäck y codificación HSV del campo de flujo. |
| [OpenCV 4.13 — Motion Analysis and Object Tracking](https://docs.opencv.org/4.13.0/dc/d6b/group__video__track.html) | Firma de `calcOpticalFlowFarneback` y significado de sus parámetros. |
| [Farnebäck, Two-Frame Motion Estimation Based on Polynomial Expansion](https://doi.org/10.1007/3-540-45103-X_50) | Aproximación por expansión polinómica para estimar movimiento entre dos cuadros. |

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
