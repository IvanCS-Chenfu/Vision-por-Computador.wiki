# 🧩 Scene understanding

> Cómo combinar detecciones, geometría e incertidumbre para construir una descripción espacial consultable de una escena.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Avanzado / integrador |
| Requisitos | Detección YOLO, cámara/depth y geometría 3D; programación básica; [YOLO](Deteccion-visual-con-YOLO), [Visión 2D](Vision-2D-y-reconstruccion-geometrica) y [Open3D](Nubes-de-puntos-con-Open3D) |
| Resultado | Crear objetos espaciales, relaciones y una representación evaluable de escena |
| Enfoque | Cámara estática; sin tracking temporal avanzado ni planificación robótica |

## 🧭 Antes de leer

Una lista de cajas no es todavía una descripción de escena. Para construir una representación espacial hay que asociar instancias, clases, posiciones, marcos de coordenadas y relaciones; también hay que distinguir **predicción** de **medición** y conservar incertidumbre.

No existe un único protocolo universal que defina toda la comprensión de escenas. Sí existen interfaces para intercambiar detecciones y sistemas/librerías que construyen representaciones espaciales. Esta hoja diferencia esas funciones y estudia cuándo conviene reutilizarlas. La integración completa con ROS 2 no se asume como prerrequisito.

## 📑 Índice maestro

- [1. De detecciones a comprensión de escena](#1-de-detecciones-a-comprension-de-escena)

  - [1.1. Niveles semánticos y geométricos](#1-1-niveles-semanticos-y-geometricos)

  - [1.2. Relaciones espaciales y scene graphs](#1-2-relaciones-espaciales-y-scene-graphs)

- [2. Asociación de semántica y geometría](#2-asociacion-de-semantica-y-geometria)

  - [2.1. De caja 2D a posición 3D](#2-1-de-caja-2d-a-posicion-3d)

  - [2.2. Objetos, atributos y relaciones derivadas](#2-2-objetos-atributos-y-relaciones-derivadas)

- [3. Interfaces y librerías existentes](#3-interfaces-y-librerias-existentes)

  - [3.1. Interfaces de datos e interoperabilidad](#3-1-interfaces-de-datos-e-interoperabilidad)

  - [3.2. Sistemas de scene graph y percepción semántica 3D](#3-2-sistemas-de-scene-graph-y-percepcion-semantica-3d)

- [4. Evaluación y límites](#4-evaluacion-y-limites)

  - [4.1. Consistencia y calidad de la escena](#4-1-consistencia-y-calidad-de-la-escena)

  - [4.2. Incertidumbre, ambigüedad y fallos](#4-2-incertidumbre-ambiguedad-y-fallos)

- [5. Trabajo Final](#5-trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["1. Entidades y relaciones"] --> B["2. Asociar 2D con 3D"]
    C["YOLO: clases y cajas"] --> B
    D["Cámara/depth: geometría"] --> B
    B --> E["Objetos y relaciones espaciales"]
    E --> F["3. Interfaces/librerías"]
    E --> G["4. Validación e incertidumbre"]
    click A "#1-de-detecciones-a-comprension-de-escena" "Representación"
    click B "#2-asociacion-de-semantica-y-geometria" "Asociación"
    click F "#3-interfaces-y-librerias-existentes" "Herramientas"
    click G "#4-evaluacion-y-limites" "Validación"
```

<a id="1-de-detecciones-a-comprension-de-escena"></a>
## 1. De detecciones a comprensión de escena

Scene understanding organiza evidencias visuales y geométricas para describir qué hay y cómo se relacionan los elementos.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["1.1 Niveles semánticos y geométricos"] --> B["1.2 Relaciones y scene graphs"]
    click A "#1-1-niveles-semanticos-y-geometricos" "Niveles"
    click B "#1-2-relaciones-espaciales-y-scene-graphs" "Grafo"
```

<a id="1-1-niveles-semanticos-y-geometricos"></a>
### 1.1. Niveles semánticos y geométricos

Una detección puede contener clase, caja, score e identificador local. La geometría agrega posición, orientación, escala y marco de coordenadas. El contexto agrega relaciones o estructura de lugares. Cada nivel responde preguntas distintas: “¿qué clase predice el modelo?”, “¿dónde se encuentra?” y “¿qué relación mantiene con otros elementos?”.

Conviene etiquetar el origen de cada valor. La clase y score pueden provenir de YOLO; la profundidad de estéreo/RGB-D; la pose 3D de una proyección calibrada; una relación puede inferirse de distancias, segmentación o contexto. Una inferencia no debe transformarse en una medida con apariencia de certeza.

Un objeto detectado en 2D aún puede carecer de ubicación 3D fiable. La caja puede incluir fondo, profundidad puede faltar en píxeles ocluidos y una sola vista no siempre revela forma y orientación. Scene understanding debe poder conservar “desconocido” o “no medido” sin inventar un valor.

**Resumen.** Integra semántica, geometría y contexto como datos con fuentes diferentes; conserva procedencia e incertidumbre.

> **Imagen principal — TODO:** presentar una escena como detecciones 2D, objetos 3D y estructura contextual; diferenciar predicción y medida.
>
> **Vídeo — TODO:** inspeccionar una escena con objetos bien localizados y otro sin profundidad válida; mostrará cuándo no asignar posición.
>
> **Código principal — TODO:** modelar un objeto con clase, fuente, posición opcional y marco en una estructura Python; elaborar equivalente C++ si sirve a la integración elegida.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar score de clase como exactitud espacial | Mantener separadas confianza semántica y precisión de posición. |
| Asignar 3D a toda caja | Rechazar si falta profundidad/calibración válida. |
| Perder procedencia de datos | Guardar fuente y transformación de cada atributo. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [YOLO](Deteccion-visual-con-YOLO) | Proporciona clases y cajas. |
| [Posición 3D desde caja](#2-1-de-caja-2d-a-posicion-3d) | Aporta geometría solo bajo condiciones explícitas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [vision_msgs: Detection3D](https://github.com/ros-perception/vision_msgs/blob/ros2/vision_msgs/msg/Detection3D.msg) | Datos estructurados de detección 3D: hipótesis, caja y encabezado. |

<a id="1-2-relaciones-espaciales-y-scene-graphs"></a>
### 1.2. Relaciones espaciales y scene graphs

Un **scene graph** representa entidades como nodos y relaciones como aristas. Un nodo puede representar objeto, habitación o estructura; sus atributos guardan clase, posición, tamaño, evidencia y confianza. Una arista puede expresar relación espacial o semántica: “sobre”, “dentro de”, “junto a” o “parte de”.

Algunas relaciones se derivan de geometría, como cercanía entre centroides. Otras requieren formas/superficies, por ejemplo “encima de” puede necesitar orientación, soporte y contacto; decidirla solo por coordenadas puede fallar con perspectiva o marcos incorrectos. Una descripción de escena debe indicar la regla o evidencia que genera cada arista.

Los grafos pueden ser jerárquicos, persistentes o actualizados con el tiempo. En el alcance inicial se estudia una escena estática; tracking, identidad persistente y cambio temporal quedan fuera. El grafo mínimo puede servir como representación didáctica aunque un sistema mayor incorpore más niveles.

**Resumen.** El grafo ofrece una estructura consultable de objetos y relaciones; su significado depende de los tipos de nodo/arista y reglas de construcción.

> **Imagen principal — TODO:** ilustrar un grafo de una mesa con objetos, atributos y relaciones; explicará nodos, aristas y jerarquía.
>
> **Vídeo — TODO:** consultar el grafo para responder qué objetos están sobre una superficie; mostrará utilidad y límites.
>
> **Código principal — TODO:** implementar nodos/aristas y consultas geométricas sencillas en Python, marcando relación no determinada cuando la evidencia no baste.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir grafo de escena con grafo de covisibilidad | Comparar tipo de nodo y relación representada. |
| Crear relaciones solo por distancia | Explicitar umbral y evidencia; permitir abstención. |
| Mezclar objeto e instancia | Distinguir clase general de entidad concreta observada. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Hydra](#3-2-sistemas-de-scene-graph-y-percepcion-semantica-3d) | Ejemplo de sistema que construye scene graphs 3D. |
| [Objetos y relaciones derivadas](#2-2-objetos-atributos-y-relaciones-derivadas) | Define entidades que llenan el grafo. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Hydra: Real-time Spatial Perception](https://github.com/MIT-SPARK/Hydra) | Construcción y optimización de 3D scene graphs desde sensores. |
| [Hughes et al., Foundations of Spatial Perception](https://arxiv.org/abs/2305.07154) | Representaciones jerárquicas de percepción espacial. |

<a id="2-asociacion-de-semantica-y-geometria"></a>
## 2. Asociación de semántica y geometría

Para colocar una detección en el espacio se asocian sus píxeles con profundidad y parámetros de cámara. La caja no debe proyectarse ciegamente como si todos sus píxeles fueran el mismo objeto.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["2.1 Caja, píxel y profundidad"] --> B["2.2 Entidad y relación"]
    click A "#2-1-de-caja-2d-a-posicion-3d" "Proyección"
    click B "#2-2-objetos-atributos-y-relaciones-derivadas" "Representación"
```

<a id="2-1-de-caja-2d-a-posicion-3d"></a>
### 2.1. De caja 2D a posición 3D

Con profundidad axial $Z$ en un píxel $(u,v)$ y parámetros intrínsecos $f_x,f_y,c_x,c_y$, un modelo pinhole obtiene $X=(u-c_x)Z/f_x$ y $Y=(v-c_y)Z/f_y$. El punto $(X,Y,Z)$ queda en marco de cámara; para expresarlo en mundo se aplica la pose inversa apropiada.

La parte difícil es elegir $u,v,Z$. El centro de una caja puede caer en fondo, hueco u oclusión. Si hay una máscara por instancia, se puede resumir profundidad sobre píxeles de la máscara y usar una estadística robusta; si solo hay caja, conviene descartar bordes y revisar dispersión. Superficies inclinadas, objetos extensos y profundidad estimada en estéreo cambian mucho dentro de una caja.

Para nube de puntos organizada se consulta el punto asociado al píxel; para nube no organizada se requiere proyección/intrínsecos y asociación con la imagen. Se comprueba sincronización, alineamiento RGB-depth, unidades y valores inválidos. Si esas precondiciones no se cumplen, se registra detección 2D sin ubicación 3D.

```python
x = (u - cx) * z / fx
```

La línea muestra la coordenada horizontal de cámara; usa profundidad válida en las mismas unidades del sistema.

**Resumen.** La proyección inversa exige intrínsecos, profundidad en el píxel correcto y marco de coordenadas explícito.

> **Imagen principal — TODO:** superponer caja/máscara sobre profundidad y trazar píxel-rayo-punto 3D; destacará píxeles inválidos y fondo.
>
> **Vídeo — TODO:** asociar YOLO con depth en una escena estática y visualizar casos descartados por falta de profundidad.
>
> **Código principal — TODO:** proyectar detecciones a 3D con Python y, si el formato de sensor lo justifica, C++; conservar fuente, unidad y marco.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tomar profundidad de centro de caja sin inspección | Usar máscara o estadística de región y comprobar dispersión. |
| Mezclar RGB y depth no alineados | Registrar/calibrar y sincronizar las imágenes. |
| No declarar marco/unidad | Guardar `camera`/`world` y unidades en cada posición. |
| Usar depth inválida como cero | Propagar estado inválido/ausente. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración de cámara](Vision-2D-y-reconstruccion-geometrica#1-2-proyeccion-y-calibracion-de-camara) | Proporciona intrínsecos y transformación. |
| [RGB-D en Open3D](Nubes-de-puntos-con-Open3D#1-1-nube-de-puntos-atributos-y-formatos) | Aporta representación geométrica. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenCV calib3d](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Proyección de puntos entre cámara e imagen. |
| [Open3D RGB-D image](https://www.open3d.org/docs/latest/tutorial/geometry/rgbd_image.html) | Asociación de color, profundidad e intrínsecos. |

<a id="2-2-objetos-atributos-y-relaciones-derivadas"></a>
### 2.2. Objetos, atributos y relaciones derivadas

Una entidad 3D mínima puede incluir `id`, clase, score, posición, dimensiones opcionales, marco, timestamp y procedencia. No todos los campos son igualmente fiables: clase puede ser ambigua; posición deriva de profundidad; orientación de una caja 2D puede no observarse. Conviene almacenar ausencias como tales y no rellenarlas con valores implícitos.

Relaciones geométricas se derivan con reglas explícitas. Para “cerca”, se necesita una distancia y escala de escena; para “sobre”, puede requerirse normal de superficie, altura y soporte; para “dentro de”, la caja quizá sea insuficiente y haga falta volumen o máscara 3D. Reglas simples son útiles como demostración, pero deben documentar umbrales y casos ambiguos.

La incertidumbre puede expresarse con rangos, covarianza si está disponible o etiquetas cualitativas (válida, débil, desconocida). Una posición cuyo depth varía mucho dentro de máscara no debe presentarse como punto preciso. El grafo debe permitir corregir/eliminar relaciones cuando nueva evidencia las contradiga.

**Resumen.** Una entidad es una hipótesis estructurada, no una verdad inmutable. Atributos, relaciones, evidencia y confianza deben permanecer trazables.

> **Imagen principal — TODO:** mostrar tabla de atributos de una entidad y su nodo/aristas con niveles de incertidumbre.
>
> **Vídeo — TODO:** comparar regla “cerca” y “encima de” en escenas distintas, incluyendo una relación que queda desconocida.
>
> **Código principal — TODO:** crear objetos/relaciones consultables en Python y validar campos, marcos y referencias.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Crear id persistente a partir de índice de detección | Distinguir identificador por cuadro de identidad temporal. |
| Inferir soporte por distancia solamente | Añadir normal, contacto y supuestos o abstenerse. |
| Descartar score/incertidumbre al exportar | Mantenerlos para consumidores posteriores. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Scene graphs](#1-2-relaciones-espaciales-y-scene-graphs) | Organiza nodos y relaciones. |
| [Interfaces de datos](#3-1-interfaces-de-datos-e-interoperabilidad) | Define cómo compartir atributos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [vision_msgs Detection3D](https://github.com/ros-perception/vision_msgs/blob/ros2/vision_msgs/msg/Detection3D.msg) | Campos de resultado, caja, encabezado e id de detección 3D. |

<a id="3-interfaces-y-librerias-existentes"></a>
## 3. Interfaces y librerías existentes

Hay que diferenciar esquemas de mensaje que transportan datos y sistemas que producen mapas/grafos. Ninguno cubre automáticamente todos los pasos semánticos y geométricos.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["3.1 Interfaces de mensajes"] --> B["3.2 Librerías/sistemas"]
    click A "#3-1-interfaces-de-datos-e-interoperabilidad" "Interfaces"
    click B "#3-2-sistemas-de-scene-graph-y-percepcion-semantica-3d" "Sistemas"
```

<a id="3-1-interfaces-de-datos-e-interoperabilidad"></a>
### 3.1. Interfaces de datos e interoperabilidad

ROS 2 define tipos de mensajes que facilitan que nodos de distintos paquetes intercambien resultados. `vision_msgs` incluye interfaces para clasificación y detección 2D/3D. `Detection3D`, por ejemplo, contiene encabezado, hipótesis/clasificaciones y una caja 3D, con identificador opcional; el mensaje no transporta por sí solo todos los datos de imagen que originaron la detección.

Eso es una **interfaz de mensajes**, no un protocolo universal completo de comprensión de escena ni un algoritmo. No decide cómo se obtiene profundidad, cómo se orienta un objeto ni qué relación significa “encima de”. Para datos temporales se deben conservar timestamp y frame; para datos geométricos, unidad y convención de coordenadas. La interoperabilidad depende de que productores y consumidores interpreten esos campos de forma coherente.

Si ROS 2 está disponible, adaptar una salida de detector a `vision_msgs` es una práctica útil. Si no se usa ROS, un esquema local/serializado puede servir para enseñar estructura, pero no se debe llamar mensaje ROS ni afirmar interoperabilidad con nodos ROS.

**Resumen.** `vision_msgs` estandariza tipos de resultado de percepción dentro del ecosistema ROS; no define todo un scene graph ni sustituye algoritmos de percepción.

> **Imagen principal — TODO:** dibujar productor YOLO, mensaje Detection2D/3D y consumidores, marcando campos que se transportan/no transportan.
>
> **Vídeo — TODO:** mostrar una detección serializada y un nodo/lector que la interpreta; si no hay ROS 2, usar lector local y explicitarlo.
>
> **Código principal — TODO:** adaptar una detección a `vision_msgs` en ROS 2 si el entorno se valida; mantener equivalente independiente solo como formato didáctico.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar protocolo universal a `vision_msgs` | Describirlo como paquete de interfaces ROS. |
| Perder timestamp/frame | Copiar encabezado y respetar sincronización. |
| Suponer que contiene imagen fuente | Consultar definición; referenciar sensor/datos aparte cuando proceda. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Detección YOLO](Deteccion-visual-con-YOLO) | Fuente posible de hipótesis de detección. |
| [Scene graphs](#1-2-relaciones-espaciales-y-scene-graphs) | Capa de representación más expresiva que detecciones. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [`vision_msgs` ROS 2 package](https://github.com/ros-perception/vision_msgs) | Tipos de mensajes del paquete. |
| [`Detection3D.msg`](https://github.com/ros-perception/vision_msgs/blob/ros2/vision_msgs/msg/Detection3D.msg) | Campos de detección 3D y límites del mensaje. |

<a id="3-2-sistemas-de-scene-graph-y-percepcion-semantica-3d"></a>
### 3.2. Sistemas de scene graph y percepción semántica 3D

Hay herramientas que cubren problemas diferentes. **Hydra**, del grupo MIT-SPARK, es un sistema robótico para construir y optimizar scene graphs 3D en tiempo real a partir de datos sensoriales. Su estructura es más amplia que un adaptador de detecciones: integra percepción espacial, mapas y capas jerárquicas. El repositorio actual apunta a una variante ROS 2; instalación y sensores compatibles deben verificarse antes de prometer ejecución.

**Open3D-ML** extiende Open3D con tareas de aprendizaje 3D, incluyendo segmentación semántica de nubes y detección 3D según modelos/datasets disponibles. Puede asignar clases a puntos o cajas; no debe confundirse con un sistema de escena completo que necesariamente relacione entidades y construya una jerarquía espacial.

La elección depende de entradas, hardware, ROS 2, licencia, mantenimiento y objetivo didáctico. Una herramienta madura se puede analizar como caso de estudio o ejecutar sobre datos compatibles; si sus requisitos son excesivos, un grafo local pequeño puede servir para explicar la idea, dejando documentada la barrera. Esta primera versión no afirma que las dependencias se hayan instalado ni que una demo haya sido ejecutada.

**Resumen.** Hydra es un sistema de scene graph; Open3D-ML aporta aprendizaje sobre nubes; `vision_msgs` intercambia detecciones. Son capas distintas que pueden complementarse.

> **Imagen principal — TODO:** comparar entradas/salidas y función de `vision_msgs`, Hydra y Open3D-ML; mostrará qué resuelve cada uno y qué no.
>
> **Vídeo — TODO:** cuando se elija y ejecute una librería, mostrar sus datos de entrada y escena/grafo de salida; si no es viable, enseñar una salida oficial y registrar la barrera.
>
> **Código principal — TODO:** probar una librería seleccionada con un dataset compatible y usar su salida en una escena; concretar versión/requisitos en la fase práctica.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir Hydra con `vision_msgs` | Hydra construye estructura de percepción; el mensaje transporta tipos de dato. |
| Suponer que Open3D-ML genera relaciones de escena | Verificar tarea concreta del modelo/pipeline. |
| Copiar una demo sin verificar dependencias | Registrar commit, ROS 2, dataset y hardware. |
| Tratar librería candidata como ya ejecutada | Marcar ejecución como pendiente hasta comprobarla. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D) | Open3D-ML se apoya en el ecosistema de Open3D. |
| [ORB-SLAM3](SLAM-visual-con-ORB-SLAM3) | Localización/mapa puede ser entrada de percepción espacial mayor. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Hydra official repository](https://github.com/MIT-SPARK/Hydra) | Sistema para construcción de 3D scene graphs desde sensor data. |
| [Open3D-ML documentation](https://www.open3d.org/docs/latest/open3d_ml.html) | Extensión de Open3D para tareas de machine learning 3D. |
| [Open3D-ML repository](https://github.com/isl-org/Open3D-ML) | Pipelines y tareas disponibles en la librería. |

<a id="4-evaluacion-y-limites"></a>
## 4. Evaluación y límites

Una escena estructurada debe ser coherente, rastreable y suficientemente honesta sobre aquello que los sensores no observan.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["4.1 Consistencia"] --> B["4.2 Incertidumbre y fallos"]
    click A "#4-1-consistencia-y-calidad-de-la-escena" "Validación"
    click B "#4-2-incertidumbre-ambiguedad-y-fallos" "Incertidumbre"
```

<a id="4-1-consistencia-y-calidad-de-la-escena"></a>
### 4.1. Consistencia y calidad de la escena

Las comprobaciones estructurales verifican que cada arista apunta a nodos existentes, cada posición tenga frame y unidad y cada timestamp corresponda a datos compatibles. Reglas geométricas pueden detectar cajas fuera de campo, posiciones detrás de cámara, duplicados cercanos o relaciones contradictorias. Estas reglas encuentran inconsistencias, no garantizan verdad semántica.

La calidad de un scene graph se evalúa según uso: precisión de clases, error de posición, calidad de cajas, cobertura de relaciones o desempeño en una tarea posterior. Si hay ground truth se pueden comparar nodos/aristas; si no, se usa revisión de casos y criterios explícitos. Una métrica de detección no mide por sí sola la calidad del grafo.

**Resumen.** Validar tipos, marcos, referencias y geometría detecta errores mecánicos; evaluar semántica requiere etiquetas o inspección del objetivo.

> **Imagen principal — TODO:** mostrar grafo válido y tres errores (marco ausente, nodo no referenciado, relación contradictoria).
>
> **Vídeo — TODO:** ejecutar validación y corregir datos inválidos; explicará qué comprueba automáticamente.
>
> **Código principal — TODO:** validar estructura, campos y relaciones geométricas simples en el grafo local.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir estructura válida con escena correcta | Complementar reglas con ground truth o revisión. |
| Medir solo mAP | Evaluar también asociación 3D y relaciones. |
| Comparar posiciones sin marco | Transformar a marco común y documentar unidades. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Métricas YOLO](Deteccion-visual-con-YOLO#4-1-metricas-de-deteccion) | Evalúan una fuente semántica del grafo. |
| [Registro Open3D](Nubes-de-puntos-con-Open3D#5-2-validacion-y-diagnostico-del-registro) | Evalúa fuente geométrica. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Hydra paper](https://arxiv.org/abs/2201.13360) | Construcción/optimización de scene graph y evaluación del sistema. |

<a id="4-2-incertidumbre-ambiguedad-y-fallos"></a>
### 4.2. Incertidumbre, ambigüedad y fallos

Una detección puede ser semánticamente incierta; una profundidad puede tener ruido o no existir; la transformación de cámara puede estar mal calibrada; una relación puede depender del contexto. Estas incertidumbres se propagan: un grafo construido a partir de detección y profundidad combina limitaciones de ambas.

Oclusión y cajas mixtas pueden hacer que la profundidad de región pertenezca al fondo. Una categoría desconocida puede recibir una clase conocida incorrecta. Una relación “dentro de” puede ser imposible de decidir desde una vista parcial. La representación debe permitir scores, intervalos, evidencia o estado desconocido. Una salida más completa no es mejor si rellena cada campo con una conjetura oculta.

**Resumen.** Comunicar incertidumbre preserva distinción entre observación, estimación y relación inferida, y evita que consumidores posteriores traten hipótesis como hechos.

> **Imagen principal — TODO:** mostrar oclusión, depth mezclado y etiqueta ambigua con indicadores de confianza separados.
>
> **Vídeo — TODO:** revisar casos ambiguos y mostrar cómo el grafo conserva “desconocido” en vez de asignar relación.
>
> **Código principal — TODO:** propagar estados de validez y procedencia de la detección a posición y arista.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Un score único representa toda incertidumbre | Separar score semántico, calidad de depth y confianza de relación. |
| Convertir desconocido en cero | Mantener estado ausente/invalidado, no valor geométrico. |
| Ocultar regla que crea una relación | Guardar evidencia y umbrales usados. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Postprocesamiento YOLO](Deteccion-visual-con-YOLO#2-2-umbrales-nms-y-limites-de-las-predicciones) | La confianza de detección afecta nodos entrantes. |
| [Profundidad estéreo](Vision-2D-y-reconstruccion-geometrica#4-2-disparidad-profundidad-y-nube-inicial) | Describe incertidumbre geométrica. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [vision_msgs Detection3D](https://github.com/ros-perception/vision_msgs/blob/ros2/vision_msgs/msg/Detection3D.msg) | Hipótesis/clasificaciones y datos espaciales estructurados. |
| [Hydra paper](https://arxiv.org/abs/2201.13360) | Representación incremental de percepción espacial. |

<a id="5-trabajo-final"></a>
## 5. Trabajo Final

### Construir una escena semántica y geométrica

Tomar una escena estática con detecciones YOLO y profundidad calibrada; crear entidades, asociar posiciones 3D válidas, derivar unas pocas relaciones justificadas y construir un grafo consultable. Añadir trazabilidad, frame, unidad y estado de incertidumbre. Integra [YOLO](Deteccion-visual-con-YOLO), [cámara/profundidad](Vision-2D-y-reconstruccion-geometrica) y [Open3D](Nubes-de-puntos-con-Open3D).

Revisar el ecosistema existente y usar una interfaz/librería compatible si aporta valor. `vision_msgs` puede transportar detecciones; Hydra construye scene graphs 3D; Open3D-ML aporta tareas semánticas sobre nubes. Si se selecciona una, registrar revisión, dependencias, licencia y datos; si no puede ejecutarse, explicar la incompatibilidad y mantener el grafo mínimo como demostración.

**Resultado esperado:** escena visualizada con nodos/relaciones, tabla de entidades, detecciones sin profundidad marcadas y validación de estructura. Las relaciones deben tener reglas explícitas y permitir abstención.

> **Imagen principal — TODO:** mostrar escena, depth, entidades 3D y scene graph conectado; incluir al menos un objeto incierto.
>
> **Vídeo — TODO:** grabar construcción/consulta del grafo y revisión de una detección ambigua.
>
> **Código principal — TODO:** implementar pipeline de Python y, si la herramienta seleccionada lo exige, adaptador C++/ROS; aprobación de dependencias antes de hacerlo.

## 📚 Fuentes del tema

| Fuente | Conceptos respaldados |
|---|---|
| [`vision_msgs`](https://github.com/ros-perception/vision_msgs) | Interfaces ROS para clasificación y detección. |
| [Hydra](https://github.com/MIT-SPARK/Hydra) | Sistema de construcción de 3D scene graphs. |
| [Hydra paper](https://arxiv.org/abs/2201.13360) | Diseño del sistema de percepción espacial. |
| [Open3D-ML](https://www.open3d.org/docs/latest/open3d_ml.html) | Extensión de ML para datos 3D. |

---

**Vuelve a:** [Visión 2D y reconstrucción geométrica](Vision-2D-y-reconstruccion-geometrica), [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D), [Detección visual con YOLO](Deteccion-visual-con-YOLO) o [SLAM visual con ORB-SLAM3](SLAM-visual-con-ORB-SLAM3).
