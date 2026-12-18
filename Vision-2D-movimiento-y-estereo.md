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

Cuando dos cámaras ven un mismo punto 3D, los dos centros de cámara y ese punto forman un **plano epipolar**. Cada plano de imagen corta ese plano en una **línea epipolar**. Por tanto, dado un punto de la primera imagen, su correspondencia geométrica en la segunda debe encontrarse sobre una línea, no en cualquier píxel.

![Esquema de dos centros de cámara, baseline, punto 3D, plano epipolar y líneas en ambas imágenes](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/18_geometria_epipolar/1_diagrama_geometria_epipolar.svg)

El centro de una cámara proyectado en la otra imagen es su **epípolo**: el punto por el que pasan las líneas epipolares de esa vista. La línea que corresponde a un punto no identifica por sí sola el punto correcto; reduce la búsqueda y permite medir consistencia geométrica.

#### La matriz fundamental y las líneas

Representamos puntos de imagen en coordenadas homogéneas como `x₁` y `x₂`. La matriz fundamental `F` impone la restricción

`x₂ᵀ F x₁ = 0`.

La línea inducida en la segunda imagen es `l₂ = F x₁`; en la primera, `l₁ = Fᵀ x₂`. La matriz `F` tiene rango dos y se determina solo hasta un factor de escala. Relaciona píxeles de ambas vistas y no necesita que conozcamos los intrínsecos para formular la restricción, aunque la distorsión de lente debe corregirse o modelarse para que el modelo pinhole resulte adecuado.

#### `F` y la matriz esencial `E`

La matriz esencial describe la misma geometría cuando se usan coordenadas normalizadas de cámara y se conocen los intrínsecos. Para puntos ideales en píxeles, su relación es `E = K₂ᵀ F K₁`; de manera equivalente, `x₂nᵀ E x₁n = 0`, donde `x₁n = K₁⁻¹ x₁` y `x₂n = K₂⁻¹ x₂`. `E` tiene dos valores singulares iguales y uno nulo en el modelo ideal. Con distorsión, se trabaja con puntos corregidos o se pasan los coeficientes compatibles con la función de OpenCV.

Conocer `E` puede servir para recuperar una rotación y la dirección de la traslación relativa, pero no la escala de esa traslación por sí sola. La pose estéreo, la calibración conjunta y la rectificación se desarrollan en [8.2](#82-calibracion-estereo-y-rectificacion); aquí usamos `F` y `E` para restringir y diagnosticar correspondencias.

#### Estimación robusta y diagnóstico

Las correspondencias candidatas pueden incluir puntos erróneos. `findFundamentalMat` estima `F`; con RANSAC devuelve también una máscara que separa inliers y outliers según un umbral de distancia a la línea epipolar. En OpenCV, el umbral de RANSAC para `F` se expresa en píxeles y depende de la precisión de localización, resolución y ruido. La máscara indica compatibilidad con el modelo y ese umbral, no que la correspondencia sea semánticamente verdadera. [OpenCV documenta `findFundamentalMat`, el umbral y la máscara](https://docs.opencv.org/4.13.0/d9/d0c/group__calib3d.html).

`computeCorrespondEpilines` calcula la línea correspondiente en la otra vista: con `whichImage=1` usa `l₂ = F x₁`, y con `whichImage=2` usa `l₁ = Fᵀ x₂`. El residuo de Sampson aproxima el error geométrico de primer orden; ayuda a resumir errores, pero no sustituye la inspección de la distribución espacial ni de las correspondencias. OpenCV también ofrece [estimación de `E` con una matriz de cámara y el resto de estas funciones](https://docs.opencv.org/4.13.0/d9/d0c/group__calib3d.html).

El umbral afecta el consenso: uno pequeño puede descartar correspondencias válidas con ruido; uno grande puede aceptar errores. Puntos agrupados en una zona reducen la evidencia geométrica fuera de esa región. Una escena dominada por un plano es degenerada para determinar `F` únicamente a partir de sus correspondencias: una homografía `H` del plano puede ser compatible con una familia de matrices `F = [e']×H`, al variar el epípolo candidato `e'`. Con movimiento casi nulo o rotación pura falta la traslación que aporta la restricción epipolar entre centros distintos.

#### 🧪 Ejemplo integrado

El ejercicio construye dos vistas sintéticas desde puntos 3D de varias profundidades, añade ruido y convierte el 22 % de las parejas en outliers. Estima `F` con RANSAC usando umbrales de 1, 2 y 4 px, estima `E` con los intrínsecos conocidos y dibuja líneas epipolares en los dos sentidos. Como las etiquetas se conocen, calcula precisión y recall de la máscara RANSAC además de residuos de Sampson. No repite la extracción de descriptores de [6.3](Vision-2D-geometria-y-caracteristicas#63-matching-y-criterios-de-correspondencia) ni convierte RANSAC en un tema separado.

![Dos vistas sintéticas con líneas epipolares; verde indica inliers verdaderos y rojo correspondencias falsas](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/18_geometria_epipolar/1_lineas_epipolares_ransac.png)

En Python 3.12/OpenCV 4.14, el umbral de 2 px clasificó 140 de 180 parejas como inliers; en esta escena las 140 eran correspondencias verdaderas y recuperó todas las verdaderas. Al ampliar el umbral a 4 px, el consenso no aumentó. `E`, estimada con la matriz `K` conocida, también clasificó 140 inliers verdaderos. Estos valores describen solo esta escena sintética.

| Modelo y umbral | Inliers / candidatos | Precisión / recall de inliers | Mediana / p90 de Sampson |
|---|---:|---:|---:|
| `F`, RANSAC 1 px | 131 / 180 | 100 % / 93,57 % | 0,0531 / 0,2403 px² |
| `F`, RANSAC 2 px | 140 / 180 | 100 % / 100 % | 0,0603 / 0,3496 px² |
| `F`, RANSAC 4 px | 140 / 180 | 100 % / 100 % | 0,0603 / 0,3496 px² |
| `E`, RANSAC 1,5 px y `K` conocida | 140 / 180 | 100 % / 100 % | 0,0724 / 0,4200 px² |

La segunda prueba usa puntos coplanares para entrenamiento y puntos 3D fuera del plano para validación. Construye tres matrices `F = [e']×H`: todas producen residuos pequeños sobre el plano, pero las matrices con epípolos arbitrarios aumentan el residuo en puntos fuera del plano.

| Epípolo usado para construir `F` | Mediana de Sampson en el plano | Mediana en puntos 3D reservados |
|---|---:|---:|
| Real | 0,0137 px² | 0,0214 px² |
| Centro de imagen | 0,0221 px² | 5,1909 px² |
| Borde de imagen | 0,0127 px² | 1,0696 px² |

Esto muestra la ambigüedad geométrica de los datos planares, no un fallo universal de RANSAC.

Consulta el [README del ejemplo 8.1](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/18_geometria_epipolar/README_8_1.md), el [código Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/18_geometria_epipolar/python/1_geometria_epipolar.py), el [código C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/18_geometria_epipolar/cpp/1_geometria_epipolar.cpp) y los [CSV de métricas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV/assets/18_geometria_epipolar).

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Intercambiar el orden de los puntos de las dos imágenes | Mantener `x₁` y `x₂` en el mismo orden al estimar `F`; para dibujar, elegir `whichImage` según la vista de entrada. |
| Mezclar píxeles con coordenadas normalizadas | Usar `F` con puntos de imagen o `E` con puntos normalizados y sus intrínsecos; corregir distorsión cuando corresponda. |
| Interpretar un inlier como correspondencia verdadera | Comprobar apariencia, unicidad y distribución; la máscara solo informa consistencia geométrica con el modelo y umbral. |
| Suponer que RANSAC resuelve una configuración degenerada | Revisar planaridad, movimiento relativo y dispersión espacial; validar con puntos que no se usaron al estimar. |
| Aumentar el umbral para conseguir más inliers sin medir el efecto | Comparar precisión/recall si hay referencia y residuos bajo el mismo criterio; informar el umbral en píxeles. |

**Resumen.** La geometría epipolar reduce la búsqueda a una línea y permite revisar correspondencias entre vistas. `F` opera en píxeles; `E` usa coordenadas normalizadas con calibración. RANSAC filtra incompatibilidades, pero la línea no prueba identidad y los datos planares o mal distribuidos pueden dejar indeterminada la geometría.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Matching y criterios de correspondencia](Vision-2D-geometria-y-caracteristicas#63-matching-y-criterios-de-correspondencia) | Proporciona los pares candidatos a los que se aplica la restricción geométrica. |
| [RANSAC y homografía](Vision-2D-geometria-y-caracteristicas#64-ransac-y-homografia-entre-imagenes) | Contrasta consenso para una homografía con el consenso de la matriz fundamental. |
| [Calibración estéreo y rectificación](#82-calibracion-estereo-y-rectificacion) | Usa geometría epipolar para calibrar/verificar el par y alinear sus líneas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.13.0/d9/d0c/group__calib3d.html) | API vigente de `findFundamentalMat`, RANSAC, máscara, umbral en píxeles, `findEssentialMat`, `computeCorrespondEpilines` y distancia de Sampson. |
| [OpenCV — tutorial de geometría epipolar](https://docs.opencv.org/4.x/d9/db7/tutorial_py_table_of_contents_calib3d.html) | Ubicación y propósito del tutorial de geometría epipolar dentro de calibración y reconstrucción. |
| [Hartley y Zisserman, *Multiple View Geometry in Computer Vision*, 2.ª edición](https://www.robots.ox.ac.uk/~vgg/hzbook/) | Geometría de dos vistas, matrices fundamental y esencial, planaridad y configuraciones degeneradas. |

<a id="82-calibracion-estereo-y-rectificacion"></a>
### 8.2. Calibración estéreo y rectificación

La calibración estéreo obtiene una descripción común de dos cámaras: sus parámetros intrínsecos, la distorsión modelada y la transformación rígida entre sus marcos. La rectificación reproyecta las imágenes para que las epipolares correspondientes queden en filas comunes. Con ello, el matching estéreo posterior puede concentrarse en una búsqueda horizontal; la disparidad y la profundidad se desarrollan en [8.3](#83-correspondencia-estereo-y-mapas-de-disparidad) y [8.4](#84-triangulacion-profundidad-e-incertidumbre).

#### De las cámaras individuales al par estéreo

Un tablero aporta puntos 3D cuyas posiciones se conocen y esquinas 2D detectadas en cada cámara. Su tamaño de cuadrícula fija las unidades de las coordenadas del tablero: si los cuadrados se expresan en milímetros, la traslación y la baseline resultantes también quedan en milímetros. Para cada pose se necesitan observaciones del mismo tablero en ambas imágenes, con el mismo orden de esquinas.

Primero se estiman los intrínsecos y la distorsión de cada cámara con sus observaciones. Después, `stereoCalibrate` estima la rotación y la traslación relativas; cuando las calibraciones individuales son fiables, OpenCV recomienda fijarlas (`CALIB_FIX_INTRINSIC`) durante ese ajuste. Si la transformación es `X₂ = R₂₁ X₁ + T₂₁`, la baseline es la norma `‖T₂₁‖`. El signo y la dirección de `T₂₁` dependen del orden elegido para las cámaras.

Las cámaras deben conservar foco, zoom, resolución y montaje. Una escena dinámica requiere capturas sincronizadas: una misma esquina del tablero que se movió entre exposiciones ya no representa la misma observación geométrica simultánea.

#### Rectificar y revisar las regiones válidas

`stereoRectify` calcula rotaciones de rectificación, matrices de proyección y regiones rectangulares válidas (`validPixROI1/2`). `initUndistortRectifyMap` construye los mapas y `remap` los aplica a cada imagen. La transformación es virtual: no mueve las cámaras; genera nuevas rejillas de píxeles, interpola intensidades y puede dejar zonas sin datos originales.

El parámetro `alpha` controla el encuadre. Con `alpha=0`, se ajusta el zoom para mostrar solo píxeles válidos; con `alpha=1`, se conserva el campo original y pueden aparecer bordes negros, que deben excluirse mediante las ROI. En el ejemplo se elige `alpha=1` para que ese recorte sea visible. La matriz `Q` también sale de `stereoRectify`, pero su uso para reproyectar disparidad pertenece al subapartado de profundidad.

La comprobación relevante después de rectificar es que los puntos simultáneos queden en la misma fila. Antes, las líneas epipolares pueden estar inclinadas, así que `|y₁-y₂|` sin rectificar es solo una descripción del desplazamiento vertical, no por sí sola un error geométrico. Después de rectificar, el residuo vertical en esquinas correspondientes sí sirve para verificar la alineación.

#### 🧪 Ejemplo integrado

El programa genera una pareja pinhole sintética con baseline conocida y 18 poses sincronizadas de un tablero de 7×6 esquinas interiores. Detecta y refina 756 pares de esquinas, calibra cada cámara, fija la distorsión a cero —la escena generada no incorpora distorsión de lente—, estima la pose relativa y rectifica una pareja. Un caso separado empareja deliberadamente la cámara izquierda de una pose con la derecha de la siguiente para mostrar qué puede ocurrir con un objeto móvil y una captura desfasada. Ese desplazamiento de una pose es una demostración controlada, no una tolerancia temporal general.

![Par estéreo sintético antes y después de rectificar, con correspondencias, regiones válidas y distribución del residuo vertical](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/2_calibracion_rectificacion.png)

Las líneas naranjas conectan esquinas homólogas. Tras rectificar, esas correspondencias quedan casi horizontales; el borde verde delimita la ROI válida de cada vista. La gráfica compara mediana y p90 del residuo vertical síncrono. También muestra el p90 alto del caso desfasado, separado de esa comparación.

| Implementación | RMS monocular C1/C2; estéreo | Baseline real / estimada | ROI común | Residuo vertical p90: antes / después | Desfase de una pose, p90 |
|---|---:|---:|---:|---:|---:|
| Python, OpenCV 4.14 | 0,1702 / 0,1727; 0,1755 px | 120,08 / 119,80 mm | 70,22 % | 3,20 / 0,30 px | 86,50 px |
| C++17, OpenCV 4.6 | 0,1702 / 0,1727; 0,1755 px | 120,08 / 119,80 mm | 70,53 % | 3,20 / 0,30 px | 86,50 px |

El valor «antes» describe cuánto difieren las coordenadas verticales de estas esquinas en las imágenes originales; no es una métrica de fallo de calibración. La medición posterior pasa de 756 correspondencias por pares y se realiza ya en coordenadas rectificadas. La estimación de la baseline queda a unos 0,29 mm de los 120,08 mm definidos por la escena. El desfase empareja poses distintas de un tablero móvil y sirve para ilustrar pérdida de sincronía, no para cuantificar un sistema real.

Consulta el [README del ejemplo 8.2](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/README_8_2.md), el [código Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/python/2_calibracion_estereo.py), el [código C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/cpp/2_calibracion_estereo.cpp), y los [CSV de Python](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/2_metricas_calibracion_estereo.csv) y [C++17](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/2_metricas_calibracion_estereo_cpp.csv).

La demostración usa cámaras ideales y bloquea los coeficientes de distorsión en cero para aislar la calibración del par y la rectificación. En una cámara real hay que modelar y comprobar la distorsión con imágenes que cubran el campo; las cifras sintéticas no son una garantía de precisión física.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar imágenes con resolución, foco o zoom distintos de los de la calibración | Repetir la calibración si cambian los parámetros que definen la proyección; comprobar tamaño y configuración antes de rectificar. |
| Cambiar el orden de cámaras, tablero o esquinas | Mantener la misma convención en las dos listas de puntos y documentar la dirección de `R,T`; invertir el par cambia esa transformación. |
| Tomar la baseline en unidades físicas sin conocer el tamaño del cuadrado | Expresar las coordenadas del tablero con una medida conocida; de lo contrario, la escala de `T` hereda unidades arbitrarias. |
| Interpretar el residuo vertical anterior como error de calibración | Verificar antes con la restricción epipolar; medir `|y₁-y₂|` como criterio de alineación después de rectificar. |
| Usar píxeles fuera de las ROI tras elegir `alpha=1` | Aplicar la intersección de las ROI o una máscara válida al evaluar puntos y al calcular disparidad. |
| Emparejar cuadros asíncronos de una escena móvil | Sincronizar la adquisición y registrar marcas temporales; una rectificación no corrige el movimiento ocurrido entre exposiciones. |
| Confiar solo en el RMS global | Revisar puntos y error por vista, cobertura del tablero, baseline, alineación rectificada y bordes válidos. |

**Resumen.** La calibración individual aporta intrínsecos; la calibración estéreo relaciona los marcos y fija la escala según las unidades del patrón. La rectificación alinea epipolares, pero genera nuevas coordenadas y ROI. Las parejas sincronizadas y los residuos posteriores permiten validar esa alineación antes de estimar disparidad.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración monocular](Vision-2D-geometria-y-caracteristicas#53-calibracion-y-correccion-de-distorsion) | Proporciona intrínsecos y distorsión para calibrar cada vista antes de fijarlos en el ajuste estéreo. |
| [Geometría epipolar](#81-geometria-epipolar) | Explica las líneas que la rectificación transforma en filas comunes. |
| [Correspondencia estéreo y mapas de disparidad](#83-correspondencia-estereo-y-mapas-de-disparidad) | Usa el par rectificado y sus ROI para restringir la búsqueda horizontal. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.13.0/d9/d0c/group__calib3d.html) | Convenciones de cámara, `stereoCalibrate`, recomendación de fijar intrínsecos fiables, `stereoRectify`, `alpha`, ROI, mapas y remapeo. |
| [OpenCV 4.13 — Camera Calibration tutorial](https://docs.opencv.org/4.13.0/dc/dbb/tutorial_py_calibration.html) | Detección/refinamiento de esquinas y correspondencia entre puntos del patrón y puntos de imagen para calibrar. |
| [OpenCV 4.13 — Depth Map from Stereo Images](https://docs.opencv.org/4.13.0/dd/d53/tutorial_py_depthmap.html) | Continuidad del flujo hacia correspondencias y disparidad a partir de imágenes estéreo. |

<a id="83-correspondencia-estereo-y-mapas-de-disparidad"></a>
### 8.3. Correspondencia estéreo y mapas de disparidad

Una vez rectificadas las imágenes, la correspondencia de un píxel se busca principalmente en su misma fila. Con la convención habitual para el par ordenado izquierda/derecha, la disparidad es `d = x_izquierda - x_derecha`; en el ejemplo es positiva y pertenece al rango de búsqueda `[0, 31] px`. No es profundidad: es el desplazamiento horizontal asociado a una pareja de píxeles. La relación con la profundidad y su incertidumbre se trata en [8.4](#84-triangulacion-profundidad-e-incertidumbre).

#### Ventanas de comparación y métodos

Un método local compara una región de una imagen con ventanas candidatas de la otra. La correlación normalizada (NCC) es una posible medida de similitud entre ventanas, pero la puntuación no elimina la ambigüedad cuando el parche es uniforme o periódico. Block matching (BM) evalúa candidatos en el rango horizontal configurado; el tamaño de bloque y los filtros de textura y unicidad afectan qué resultados se aceptan. StereoSGBM también compara bloques, pero agrega costes a lo largo de varias direcciones para favorecer una disparidad coherente en zonas próximas. Sus penalizaciones `P1` y `P2` controlan cuánto se penalizan cambios pequeños y grandes entre disparidades vecinas. Por eso las ventanas del mismo tamaño no hacen que BM y SGBM sean algoritmos equivalentes; en este ejemplo se mantienen iguales el par, rango y tamaños de ventana para comparar su comportamiento bajo una configuración concreta. [La documentación de OpenCV describe los parámetros de BM](https://docs.opencv.org/4.13.0/d9/dba/classcv_1_1StereoBM.html) y [la variante SGBM y sus penalizaciones](https://docs.opencv.org/4.13.0/d2/d85/classcv_1_1StereoSGBM.html).

Una ventana grande estabiliza regiones con ruido, pero mezcla superficies a ambos lados de un borde de profundidad y puede borrar detalles finos. Una ventana pequeña conserva mejor los bordes, aunque tiene menos evidencia para distinguir candidatos. Las superficies uniformes no aportan un patrón local distintivo; una textura repetida puede ofrecer varias coincidencias parecidas. En una oclusión, el píxel puede no tener pareja visible en la otra imagen. Los filtros de unicidad o consistencia izquierda-derecha ayudan a rechazar ciertos candidatos, pero no recuperan información que no está presente.

#### Salida y validez

El resultado es un mapa de disparidad, junto con píxeles descartados o inválidos. En OpenCV, `StereoBM` y `StereoSGBM` devuelven normalmente disparidad entera de punto fijo con cuatro bits fraccionarios: se divide por 16 para expresarla en píxeles. Además se debe aplicar la convención de inválidos y el intervalo configurado; no basta con colorear todos los números de la matriz. [OpenCV documenta el formato de `StereoMatcher`](https://docs.opencv.org/4.13.0/d9/d07/classcv_1_1stereo_1_1StereoMatcher.html).

**Resumen.** Disparidad es correspondencia convertida a desplazamiento; los valores inválidos deben identificarse antes de calcular 3D.

#### 🧪 Ejemplo integrado

El ejemplo crea una pareja rectificada sintética con disparidades verdaderas de 8 px para el fondo, 16 px para un objeto delante y 14 px para un objeto fino. La vista derecha se construye proyectando los píxeles de la izquierda, con el objeto cercano delante del fondo; así aparecen regiones ocluidas conocidas. También hay una zona uniforme y otra con franjas repetidas. La referencia de evaluación excluye oclusiones y márgenes de imagen, mientras que los mapas generados conservan los píxeles inválidos en negro.

![Par estéreo sintético, disparidad verdadera, máscara de evaluación, salidas de StereoBM y StereoSGBM con ventanas de 5 y 11 píxeles y errores absolutos](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/3_comparacion_disparidad.png)

Los cuatro mapas usan la misma escala de disparidad, `0–32 px`; los mapas de error usan `0–8 px`. Los puntos negros en los mapas de salida son inválidos o no puntuables. Las métricas se calculan sobre las 82 744 correspondencias visibles de referencia: cobertura respecto de ese conjunto, MAE y p90 entre predicciones válidas, y porcentaje de referencias con error de hasta 1 px.

La búsqueda usa `minDisparity=0` y `numDisparities=32`. En BM se fijan el filtro de textura a 0 y la unicidad a 10; en SGBM se usan `P1=8b²` y `P2=32b²` para cada ventana `b`, y unicidad 10. El filtrado de speckles se desactiva en ambos para mantener visible el efecto de sus salidas y máscaras.

| Método | Ventana | Cobertura | MAE entre válidos | p90 entre válidos |
|---|---:|---:|---:|---:|
| StereoBM | 5 px | 83,91 % | 0,082 px | 0,125 px |
| StereoSGBM | 5 px | 98,65 % | 0,029 px | 0,000 px |
| StereoBM | 11 px | 83,03 % | 0,053 px | 0,063 px |
| StereoSGBM | 11 px | 98,58 % | 0,039 px | 0,000 px |

En esta escena SGBM retuvo más referencias y sus predicciones válidas tuvieron menor error medio. Ese resultado describe esta textura, oclusión, rango y configuración: no establece un ganador universal. El error se calcula solo cuando la referencia tiene correspondencia visible; una oclusión no se cuenta como una predicción incorrecta. El CSV también incluye el porcentaje de referencias con error de hasta 1 px.

Consulta el [README del ejemplo 8.3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/README_8_3.md), el [código Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/python/3_correspondencia_estereo.py), el [código C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/cpp/3_correspondencia_estereo.cpp), y los [CSV de Python](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/3_metricas_disparidad.csv) y [C++17](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/3_metricas_disparidad_cpp.csv).

El ejemplo es sintético y emplea una escena de fondo mayoritariamente texturado con regiones difíciles insertadas. Evalúa cobertura y error bajo condiciones controladas; no modela todos los cambios fotométricos, reflejos ni artefactos de cámaras reales.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Interpretar todo valor de disparidad como válido | Aplicar máscara de validez y rango de búsqueda. |
| Comparar métodos con rangos distintos o normalizar cada mapa por separado | Mantener el par, el rango y la escala de visualización; documentar qué parámetros sí cambian. |
| Puntuar una oclusión como si existiera una correspondencia visible | Excluirla de la comparación contra referencia e informar qué parte del mapa es evaluable. |
| Olvidar la escala fija del resultado entero | Convertir `CV_16S` dividiendo por 16 y después aplicar el rango y la máscara de inválidos. |
| Concluir que una ventana grande siempre mejora el mapa | Revisar por separado regiones uniformes, bordes y objetos finos: suavizar puede borrar discontinuidades. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Rectificación](#82-calibracion-estereo-y-rectificacion) | Coloca correspondencias en filas compatibles. |
| [Triangulación](#84-triangulacion-profundidad-e-incertidumbre) | Convierte disparidad válida en profundidad 3D. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — StereoBM](https://docs.opencv.org/4.13.0/d9/dba/classcv_1_1StereoBM.html) | Búsqueda en el rango configurado, tamaño de bloque y filtros de textura y unicidad. |
| [OpenCV 4.13 — StereoSGBM](https://docs.opencv.org/4.13.0/d2/d85/classcv_1_1StereoSGBM.html) | Agregación semi-global, tamaño de bloque, rango de disparidad y penalizaciones `P1/P2`. |
| [OpenCV 4.13 — StereoMatcher](https://docs.opencv.org/4.13.0/d9/d07/classcv_1_1stereo_1_1StereoMatcher.html) | Formato de disparidad de punto fijo y fracción de cuatro bits en BM/SGBM. |

<a id="84-triangulacion-profundidad-e-incertidumbre"></a>
### 8.4. Triangulación, profundidad e incertidumbre

La triangulación combina observaciones de un mismo punto en varias cámaras con sus matrices de proyección para estimar una posición 3D. En estéreo rectificado, la geometría se simplifica porque las correspondencias quedan en la misma fila. Con el par ordenado izquierda/derecha y disparidad positiva `d = x_izquierda - x_derecha`, la profundidad ideal cumple

`Z = fB/d`.

Aquí `f` es la focal horizontal en píxeles; `B` es la baseline en una unidad física; `d` es disparidad en píxeles; y `Z` queda en la misma unidad física que `B`. Para un píxel `(u,v)` y punto principal `(c_x,c_y)`, `X=(u-c_x)Z/f_x` e `Y=(v-c_y)Z/f_y`. En el ejemplo se expresa la baseline y la nube en metros, y los puntos quedan en el marco de la cámara izquierda.

#### Triangulación dispersa

Para un punto observado como `x₁` y `x₂`, la triangulación general usa las matrices de proyección `P₁` y `P₂`. `cv2.triangulatePoints` entrega coordenadas homogéneas; se divide por la cuarta componente para obtener `(X,Y,Z)`. Con ruido, los rayos observados pueden no cruzarse exactamente, así que el resultado es una solución geométrica aproximada, no una intersección exacta. La matriz `F` restringe los pares a líneas epipolares, mientras que las proyecciones calibradas aportan escala y permiten recuperar 3D.

#### Reproyección densa con `Q`

Tras rectificar un par calibrado, `stereoRectify` proporciona `Q`, una transformación que lleva `(u,v,d)` a coordenadas 3D. `reprojectImageTo3D` aplica esa transformación al mapa denso. La máscara de disparidades válidas sigue siendo necesaria: cero, valores negativos, oclusiones y píxeles fuera de la región válida no deben convertirse en puntos de la nube. Si el matcher de 8.3 devuelve `CV_16S`, se convierte su salida a píxeles dividiendo por 16 antes de reproyectar; el ejemplo de este apartado entrega disparidad flotante en píxeles.

La proyección inversa ofrece una comprobación: proyectar los puntos 3D recuperados con `P₁/P₂` debe reproducir las coordenadas observadas. Un error de reproyección bajo muestra coherencia entre puntos y cámaras usados, pero no prueba por sí solo que la calibración real o las correspondencias sean correctas.

#### Incertidumbre de profundidad

Al diferenciar `Z=fB/d`, para perturbaciones pequeñas se obtiene aproximadamente `δZ/Z ≈ δf/f + δB/B − δd/d`. Si solo cambia la disparidad, `|δZ|/Z ≈ |δd|/d`: con el mismo error en píxeles, el error relativo aumenta cuando el punto está lejos y `d` es pequeña. Los errores de focal y baseline también cambian la escala; sus efectos pueden sumarse o compensarse parcialmente.

La incertidumbre no proviene solo de esta fórmula: calibración, sincronización, rectificación, matching y oclusiones afectan la geometría recuperada. La máscara y las unidades deben acompañar la nube para que sus puntos no parezcan mediciones válidas cuando son indefinidos o no fiables.

**Resumen.** La profundidad depende de disparidad y calibración; reportar máscara de validez, marco, unidad y error importa tanto como producir una nube.

#### 🧪 Ejemplo integrado

Los programas generan una cámara estéreo ideal rectificada con `f=320 px` y `B=0,12 m`. Una escena de 400×240 píxeles contiene superficies a distintas profundidades y 77 724 disparidades válidas. Se reproyecta el mapa completo con `Q` y seis correspondencias aisladas con `P₁/P₂`; ambas reconstrucciones se comparan con los puntos 3D de referencia. Después se introducen perturbaciones deterministas de hasta 0,25, 0,5 y 1 px en disparidad, o errores de 1 % en focal y baseline.

![Profundidad en función de la disparidad y bandas causadas por errores de ±0,5 y ±1 px](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/4_sensibilidad_profundidad.png)

![Rayos de dos cámaras con incertidumbre de correspondencia y mayor extensión de profundidad para puntos lejanos](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/4_rayos_incertidumbre.svg)

| Caso | MAE de profundidad | Error relativo medio |
|---|---:|---:|
| Disparidad perturbada hasta ±0,25 px | 0,0453 m | 1,052 % |
| Disparidad perturbada hasta ±0,5 px | 0,0905 m | 2,104 % |
| Disparidad perturbada hasta ±1 px | 0,1814 m | 4,218 % |
| Focal +1 %; baseline correcta | 0,0402 m | 1,000 % |
| Baseline −1 %; focal correcta | 0,0402 m | 1,000 % |
| Focal y baseline +1 % | 0,0808 m | 2,010 % |

Con la escena ideal y sin perturbaciones, `Q` recupera `Z` con MAE inferior a `3×10⁻⁸ m`. Los seis puntos dispersos se triangulan con error 3D máximo inferior a `2×10⁻¹⁴ m`; el error RMS máximo de reproyección fue menor que `5×10⁻¹⁴ px` en ambos builds. Esos residuos casi nulos reflejan datos sintéticos sin ruido, no el rendimiento esperado en una cámara real. La nube PLY contiene 19 431 puntos válidos, decimada cada dos píxeles.

Consulta el [README del ejemplo 8.4](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/README_8_4.md), los [programas Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/python/4_triangulacion_y_profundidad.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/19_estereo/cpp/4_triangulacion_y_profundidad.cpp), las métricas [densas de Python](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/4_metricas_profundidad.csv) y [C++17](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/4_metricas_profundidad_cpp.csv), y los CSV de puntos [Python](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/4_puntos_triangulados.csv) y [C++17](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/4_puntos_triangulados_cpp.csv). Las nubes descargables son [PLY de Python](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/4_nube_inicial_python.ply) y [PLY de C++17](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/OpenCV/assets/19_estereo/4_nube_inicial_cpp.ply).

La demostración usa una disparidad de referencia construida a partir de profundidades conocidas; no estima correspondencias. Las perturbaciones son escenarios controlados con una función espacial determinista, no una distribución estadística de ruido ni una garantía de precisión física.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Mezclar milímetros y metros en baseline/focal | Declarar unidades y comprobar unidad final. |
| Usar disparidad cero, negativa u ocluida como profundidad válida | Aplicar la máscara y excluir las correspondencias que no existen antes de dividir o reproyectar. |
| Comparar coordenadas de cámaras distintas como si compartieran marco | Indicar el marco de salida de `Q` o de `P₁/P₂` y transformarlo explícitamente si hace falta otro. |
| Tomar bajo error de reproyección como prueba de exactitud física | Contrastar también escala, calibración, correspondencias y puntos de referencia; un sistema coherente puede estar mal calibrado. |
| Informar solo el error en metros sin considerar distancia | Añadir error relativo o agrupar por profundidad; el mismo error absoluto puede tener distinta relevancia. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Correspondencia estéreo y disparidad](#83-correspondencia-estereo-y-mapas-de-disparidad) | Proporciona disparidad y máscara de validez para reconstruir puntos. |
| [Calibración estéreo y rectificación](#82-calibracion-estereo-y-rectificacion) | Proporciona baseline, proyecciones rectificadas y matriz `Q`. |
| [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D) | Continúa limpieza, filtrado y representación de la nube. |
| [Geometría 3D en Scene understanding](Scene-understanding-1-imagen-aislada#1-2-geometria-de-una-observacion) | Usa profundidad y marco de cámara para localizar objetos observados. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV 4.13 — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.13.0/d9/d0c/group__calib3d.html) | `stereoRectify`, matriz `Q`, `reprojectImageTo3D` y `triangulatePoints`. |
| [Hartley y Zisserman, *Multiple View Geometry in Computer Vision*](https://www.robots.ox.ac.uk/~vgg/hzbook/) | Triangulación por dos vistas, geometría de proyección y sensibilidad geométrica. |

---

## 🧭 Navegación

- ⬅️ [Geometría y características](Vision-2D-geometria-y-caracteristicas)
- ➡️ [Trabajo Final](Vision-2D-trabajo-final)
- 🏠 [Inicio del tema](Vision-2D-y-reconstruccion-geometrica)
