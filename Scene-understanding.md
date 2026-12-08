# 🧩 Scene understanding

> Cómo pasar de reconocer elementos en una imagen a mantener una descripción espacial y temporal de un entorno observado.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio → avanzado |
| Requisitos | Imágenes y cámara; detección; geometría 3D; coordenadas y transformaciones. Para cámara móvil, conceptos de SLAM. Véanse las referencias enlazadas más abajo. |
| Resultado | Diseñar una descripción de escena apropiada para una imagen, vídeo de cámara fija o secuencia con cámara móvil, y explicar qué evidencia sostiene cada entidad, relación y cambio. |
| Alcance | Cuatro escenarios de complejidad creciente. Se estudia la integración; no se reimplementan YOLO, ORB-SLAM3 ni un sistema general de SLAM. |

## 🧭 Antes de leer

Comprender una escena no es una única operación ni tiene una salida universal. Un detector contesta principalmente «qué objetos candidatos aparecen en este fotograma y dónde están en la imagen». Para responder «dónde están en la habitación», «cuál es el mismo objeto que antes» o «se mueve respecto al suelo», hace falta añadir, respectivamente, geometría, asociación temporal y un marco de referencia que tenga en cuenta el movimiento de la cámara.

La progresión separa dos causas de cambio: **la cámara puede moverse** y **la escena puede cambiar**. En una imagen aislada no existe historia; con cámara fija la comparación entre fotogramas es sencilla pero sensible a iluminación y oclusión; con cámara móvil el fondo también se desplaza en la imagen; y con cámara y objetos móviles hay que estimar ambos movimientos.

Una detección 2D no trae distancia métrica por sí sola. La profundidad requiere una fuente geométrica —por ejemplo RGB-D o estéreo—, o una estimación monocular con supuestos/modelo y su incertidumbre. Para transformar coordenadas entre píxel, cámara y mundo se necesitan calibración y convenciones coherentes. La [proyección y calibración de cámara](Vision-2D-y-reconstruccion-geometrica#1-2-proyeccion-y-calibracion-de-camara), la [profundidad estéreo](Vision-2D-y-reconstruccion-geometrica#4-2-disparidad-profundidad-y-nube-inicial), las [transformaciones 3D](Nubes-de-puntos-con-Open3D#1-2-sistemas-de-coordenadas-y-transformaciones) y los [modos de sensor de ORB-SLAM3](SLAM-visual-con-ORB-SLAM3#1-2-modos-de-sensor-y-observabilidad) se explican en sus temas respectivos.

## 📑 Índice maestro del tema

- [1. Comprensión de una imagen aislada](Scene-understanding-1-imagen-aislada#1-comprension-de-una-imagen-aislada)

  - [1.1. Hipótesis semánticas en una imagen](Scene-understanding-1-imagen-aislada#11-hipotesis-semanticas-en-una-imagen)

  - [1.2. Geometría de una observación](Scene-understanding-1-imagen-aislada#12-geometria-de-una-observacion)

  - [1.3. Representación de una escena instantánea](Scene-understanding-1-imagen-aislada#13-representacion-de-una-escena-instantanea)

- [2. Seguimiento de una escena cambiante con cámara fija](Scene-understanding-2-camara-fija-escena-dinamica#2-seguimiento-de-una-escena-cambiante-con-camara-fija)

  - [2.1. Fondo, movimiento y semántica](Scene-understanding-2-camara-fija-escena-dinamica#21-fondo-movimiento-y-semantica)

  - [2.2. Identidad y estado a través del vídeo](Scene-understanding-2-camara-fija-escena-dinamica#22-identidad-y-estado-a-traves-del-video)

  - [2.3. Estado temporal y eventos de escena](Scene-understanding-2-camara-fija-escena-dinamica#23-estado-temporal-y-eventos-de-escena)

- [3. Mapeo semántico con cámara móvil en entorno estático](Scene-understanding-3-camara-movil-escena-estatica#3-mapeo-semantico-con-camara-movil-en-entorno-estatico)

  - [3.1. Pose de cámara como marco para fusionar vistas](Scene-understanding-3-camara-movil-escena-estatica#31-pose-de-camara-como-marco-para-fusionar-vistas)

  - [3.2. Fusionar semántica con MapPoints](Scene-understanding-3-camara-movil-escena-estatica#32-fusionar-semantica-con-mappoints)

  - [3.3. Del mapa disperso a mapa/objetos 3D](Scene-understanding-3-camara-movil-escena-estatica#33-del-mapa-disperso-a-mapaobjetos-3d)

- [4. Comprensión de una escena dinámica con cámara móvil](Scene-understanding-4-camara-movil-escena-dinamica#4-comprension-de-una-escena-dinamica-con-camara-movil)

  - [4.1. Separar ego-motion y movimiento de objetos](Scene-understanding-4-camara-movil-escena-dinamica#41-separar-ego-motion-y-movimiento-de-objetos)

  - [4.2. SLAM robusto y mapa estático en presencia de dinámicos](Scene-understanding-4-camara-movil-escena-dinamica#42-slam-robusto-y-mapa-estatico-en-presencia-de-dinamicos)

  - [4.3. Grafo temporal con objetos estáticos y dinámicos](Scene-understanding-4-camara-movil-escena-dinamica#43-grafo-temporal-con-objetos-estaticos-y-dinamicos)

- [5. Trabajo Final — Describir una habitación bajo cuatro condiciones](#5-trabajo-final-describir-una-habitacion-bajo-cuatro-condiciones)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    I["1 · Imagen aislada"] --> S["Semántica y geometría disponible"]
    S --> G["Descripción instantánea"]
    G --> F["2 · Cámara fija: comparar fotogramas"]
    F --> T["Tracks y eventos temporales"]
    G --> M["3 · Cámara móvil: estimar pose"]
    M --> P["Fusionar observaciones en marco común"]
    P --> D["4 · Cámara y escena dinámicas"]
    D --> R["Separar movimiento de cámara y objetos"]
    R --> O["Mapa estable + tracks dinámicos + relaciones"]
    O --> W["Trabajo Final"]
    click I "Scene-understanding-1-imagen-aislada#1-comprension-de-una-imagen-aislada" "Imagen aislada"
    click F "Scene-understanding-2-camara-fija-escena-dinamica#2-seguimiento-de-una-escena-cambiante-con-camara-fija" "Cámara fija"
    click M "Scene-understanding-3-camara-movil-escena-estatica#3-mapeo-semantico-con-camara-movil-en-entorno-estatico" "Mapeo semántico"
    click D "Scene-understanding-4-camara-movil-escena-dinamica#4-comprension-de-una-escena-dinamica-con-camara-movil" "Escena dinámica"
```

<a id="1-que-significa-describir-una-escena"></a>
## Qué significa describir una escena

### De píxeles a afirmaciones justificadas

Una descripción útil conserva la diferencia entre observación e inferencia. «La red neuronal detecta una silla con score 0,82» es una salida del modelo. «El centro de la silla está a 2,1 m» solo es defendible si hay profundidad, calibración, asociación píxel-profundidad y una definición reproducible de centro. «La silla está delante de la mesa» exige geometría y una regla para esa relación. «La misma silla aparece en dos imágenes» requiere asociación temporal; la clase no basta para distinguir instancias.

Por eso el flujo conceptual no es «YOLO devuelve la escena completa», sino una cadena de módulos con evidencia y límites:

1. **Observar:** adquirir imagen y, si existe, profundidad con marcas de tiempo y calibración.
2. **Proponer semántica:** detectar clases, cajas o máscaras; guardar score y modelo.
3. **Añadir geometría:** retroproyectar píxeles con profundidad válida o derivar geometría de estéreo; mantener el sistema de coordenadas.
4. **Asociar:** relacionar detecciones dentro del fotograma, con tracks anteriores o con entidades del mapa.
5. **Construir relaciones:** calcular relaciones geométricas o temporales explícitas; si falta evidencia, dejar el valor desconocido.
6. **Publicar una salida:** lista de instancias, mapa semántico, scene graph, secuencia de eventos o texto derivado.

### Representaciones complementarias

No hay un único formato que sea óptimo para toda aplicación. Cada formato responde preguntas distintas:

| Representación | Contenido típico | Pregunta que permite responder | Lo que no garantiza |
|---|---|---|---|
| Detecciones por fotograma | Clase, score, caja/máscara y tiempo | ¿Qué propone el detector en esta imagen? | Distancia, identidad persistente o relaciones globales. |
| Lista de objetos | Entidades y atributos observados | ¿Qué entidades tenemos registradas? | Estructura espacial completa o historia fiable. |
| Tracks | IDs temporales y observaciones por frame | ¿Qué detecciones parecen corresponder al mismo objeto durante este clip? | Identidad permanente entre sesiones o movimiento métrico. |
| Mapa geométrico/semántico | Superficie, puntos o vóxeles con etiquetas | ¿Dónde están las observaciones en un marco común? | Semántica completa ni identidad perfecta por objeto. |
| Scene graph | Nodos y relaciones tipadas | ¿Qué objetos/espacios y relaciones se conocen? | Verdad automática: depende de estimaciones y reglas previas. |
| Texto | Resumen generado a partir de campos estructurados | ¿Cómo comunicar una síntesis a una persona? | Trazabilidad si se redacta libremente sin datos fuente. |

Un **scene graph** suele representar entidades como nodos y relaciones como aristas. Puede combinar jerarquía (`habitación contiene mesa`), geometría (`vaso sobre mesa`) y tiempo (`persona se desplaza hacia puerta`). La taxonomía exacta depende del sistema. Una lista JSON de detecciones no se convierte en grafo solo por estar serializada como JSON.

Ejemplo mínimo de registro —no implica que se conozca todo el entorno—:

```json
{
  "id": "track-12",
  "clase": "silla",
  "observacion": {"frame": 48, "bbox_xyxy": [120, 80, 260, 310], "score": 0.82},
  "posicion_m": null,
  "relaciones": [],
  "estado": "observada",
  "procedencia": "detector:modelo-X"
}
```

`posicion_m: null` es más honesto que fabricar una distancia a partir de una caja RGB. En una aplicación real también se deben guardar unidades, marcos, timestamps, política de asociación y, cuando proceda, incertidumbre.

### Incertidumbre, procedencia y evaluación

Una descripción de escena acumula errores de percepción, geometría, pose y asociación. El score de un detector no es automáticamente una probabilidad calibrada de que la proposición sea cierta; tampoco resume la incertidumbre de profundidad o pose. Conviene conservar campos separados: confianza del detector, validez/rango de profundidad, covarianza de pose si la fuente la proporciona, edad del track y origen de la relación.

La evaluación depende de la salida: detecciones con métricas de detección/segmentación; tracking con métricas de asociación; trayectoria y mapa con métricas geométricas; relaciones con etiquetas de referencia; eventos con anotaciones temporales. Una escena visualmente convincente no es por sí sola prueba de exactitud. La calidad también se comprueba con casos de oclusión, cambios de iluminación, objetos no entrenados, deriva de pose y contradicciones entre fotogramas.

<a id="2-como-leer-los-cuatro-escenarios"></a>
## Cómo se organiza el tema

| Escenario | Qué permanece conocido | Problema nuevo | Salida que tiene sentido |
|---|---|---|---|
| Imagen aislada | Un único instante | No hay historia ni pose global | Detecciones/relaciones 2D; 3D solo con evidencia de profundidad. |
| Cámara fija, escena cambiante | Marco de cámara aproximadamente constante | Fondo, objetos y eventos cambian | Tracks, estado temporal e inventario con timestamps. |
| Cámara móvil, escena estática | El entorno se trata como rígido | Cada vista tiene distinto marco de cámara | Trayectoria y mapa común con semántica fusionada. |
| Cámara móvil, escena dinámica | Solo algunas partes se consideran estables | Ego-motion y movimiento de objetos se mezclan | Mapa estable más tracks/estados de objetos dinámicos. |

Estas condiciones son modelos didácticos, no etiquetas absolutas. Una cámara fija puede vibrar; una escena «estática» puede tener personas ocasionales; un sistema real debe detectar cuándo sus supuestos dejan de cumplirse.

<a id="3-dependencias-entre-temas-de-la-wiki"></a>
<a id="2-1-de-caja-2d-a-posicion-3d"></a>
La explicación antes titulada «De caja 2D a posición 3D» ahora está desarrollada en [Geometría de una observación](Scene-understanding-1-imagen-aislada#1-2-geometria-de-una-observacion).

## Dependencias entre temas de la wiki

| Tema | Se reutiliza para | Página de referencia |
|---|---|---|
| Visión 2D y reconstrucción geométrica | Modelo de cámara, keypoints, correspondencias, epipolaridad y profundidad | [Visión 2D y reconstrucción geométrica](Vision-2D-y-reconstruccion-geometrica) |
| Detección visual con YOLO | Clases, cajas/máscaras, inferencia y límites de score | [Detección visual con YOLO](Deteccion-visual-con-YOLO) |
| Nubes de puntos con Open3D | Sistemas de coordenadas, reducción, fusión y superficies | [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D) |
| SLAM visual con ORB-SLAM3 | Pose, tracking, mapa de landmarks y modos de sensor | [SLAM visual con ORB-SLAM3](SLAM-visual-con-ORB-SLAM3) |

La teoría de esta wiki resumirá la pieza necesaria para seguir cada integración y enlazará a la explicación completa. Una librería de tracking no sustituye un estimador de pose métrica; una nube densa no identifica objetos por sí sola; y un grafo semántico no corrige una mala calibración.

<a id="3-2-sistemas-de-scene-graph-y-percepcion-semantica-3d"></a>
<a id="4-salidas-e-interfaces-existentes"></a>
## Salidas e interfaces existentes

Las interfaces de robótica ayudan a transportar observaciones entre nodos, pero un mensaje no define automáticamente el algoritmo que las fusiona. Por ejemplo, [`vision_msgs/Detection3D`](https://github.com/ros-perception/vision_msgs/blob/ros2/vision_msgs/msg/Detection3D.msg) modela una detección 3D con hipótesis, caja y resultados asociados. Eso sirve para interoperabilidad de detecciones; no especifica un scene graph global, una política de IDs persistentes ni la relación completa entre objetos y habitaciones.

Existen sistemas de investigación y librerías que construyen mapas semánticos o grafos 3D. **Hydra** es un sistema incremental de scene graphs 3D, con componentes y dependencias propios; se presentará como alternativa a estudiar, no como dependencia garantizada de la práctica. **SceneGraphFusion** muestra construcción incremental de grafos desde secuencias RGB-D. Los trabajos de SLAM dinámico como **DynaSLAM** y **DynaSLAM II** muestran que la escena dinámica exige integrar segmentación/seguimiento con geometría; no consiste en pasar la salida de un detector a ORB-SLAM3 sin adaptación.

<a id="1-comprension-de-una-imagen-aislada"></a>
## 1. Comprensión de una imagen aislada

La primera hoja explica qué puede describirse desde un solo instante, cuándo una máscara puede aportar geometría y cómo construir una representación instantánea sin inventar historial. La salida puede ser útil aunque no sea un mapa 3D.

<a id="2-seguimiento-de-una-escena-cambiante-con-camara-fija"></a>
## 2. Seguimiento de una escena cambiante con cámara fija

El segundo apartado introduce el tiempo sin añadir ego-motion: fondo, detección, tracking e interpretación cauta de entradas, salidas y oclusiones.

<a id="3-mapeo-semantico-con-camara-movil-en-entorno-estatico"></a>
## 3. Mapeo semántico con cámara móvil en entorno estático

El tercer apartado usa la pose para transformar observaciones de distintos frames al mismo marco. Distingue el mapa disperso de SLAM de una reconstrucción densa y de una lista de objetos.

<a id="4-comprension-de-una-escena-dinamica-con-camara-movil"></a>
## 4. Comprensión de una escena dinámica con cámara móvil

El cuarto apartado estudia el caso más difícil: el movimiento global de cámara y el movimiento independiente de objetos. Combina semántica y consistencia geométrica, y conserva capas/estados diferentes para el mapa y los tracks.

<a id="5-trabajo-final-describir-una-habitacion-bajo-cuatro-condiciones"></a>
## 5. Trabajo Final — Describir una habitación bajo cuatro condiciones

### 📌 Ficha rápida

| Campo | Información |
|---|---|
| Requisitos | Los cuatro escenarios de este tema; conceptos selectivos de YOLO, geometría, Open3D y ORB-SLAM3. |
| Entregable | Una descripción estructurada de la misma habitación en cuatro entradas: imagen, cámara fija con cambios, cámara móvil en escena quieta y cámara móvil con un objeto móvil. |
| Criterio principal | Toda afirmación conserva su fuente y marco temporal/espacial; los casos no observables se marcan desconocidos. |

### Objetivo y decisiones

El trabajo compara qué información se puede añadir a medida que cambian los sensores y supuestos. No pretende crear un sistema universal ni entrenar un detector o SLAM desde cero. Para que la evaluación sea reproducible, se fija una habitación, una cámara, los datos de calibración disponibles, la fuente de profundidad (si la hay), las etiquetas que reconoce el detector y una secuencia corta con un objeto móvil.

El producto mantiene separadas estas capas:

1. **Observaciones:** resultados por frame con timestamp, clase, score, caja/máscara y procedencia.
2. **Geometría:** posición en el marco de cámara y, cuando se conozca pose fiable, en un marco global; registrar invalidez y unidad.
3. **Asociación temporal:** IDs de track acotados al clip y transiciones observado/ocluido/perdido/reaparecido.
4. **Mapa/relaciones:** entidades estáticas y relaciones justificadas; geometría densa solo cuando la fuente y el coste lo permitan.
5. **Resumen:** texto derivado de los campos estructurados, sin introducir afirmaciones nuevas.

### Desarrollo conceptual

Para la imagen única, crear detecciones y relaciones 2D; añadir posición 3D únicamente si se proporcionan profundidad y calibración compatibles. Para la cámara fija, procesar frames ordenados, asociar observaciones y registrar eventos con tiempos. Para la secuencia móvil estática, obtener poses de un sistema disponible y fusionar evidencia en un marco común; evaluar si el mapa sparse basta o si se requiere integración RGB-D. En la escena dinámica, estimar primero movimiento de cámara con puntos aparentemente estáticos, verificar candidatos dinámicos con movimiento residual y mantener tracks que no contaminen el mapa permanente.

Una comparación útil es que el mismo mueble puede aparecer con varios bboxes en cada caso, pero solo en la secuencia móvil y con pose común se intenta afirmar una posición global estable. En cambio, que una persona pertenezca a la clase «persona» no prueba que se haya movido: hacen falta observaciones en el tiempo y compensación de cámara.

### Recursos pendientes de esta fase

> [!NOTE]
> TODO — Código principal: crear una práctica modular con entradas pequeñas y salidas inspeccionables para los cuatro escenarios. Separar detector/tracker, estimador de pose y fusión; documentar qué dependencias se reutilizan y qué parte de asociación/grafo se implementa. No empezar hasta aceptar el texto teórico y acordar el diseño de los ejemplos prácticos.

> [!NOTE]
> TODO — Diagrama principal: mostrar las cuatro configuraciones, entradas/salidas y en qué punto aparecen profundidad, pose y estado temporal. Debe señalar explícitamente las salidas desconocidas cuando falte evidencia.

> [!NOTE]
> TODO — Vídeo del Trabajo Final: recorrer las cuatro condiciones con la misma habitación, enseñar una detección dudosa y una oclusión, e indicar qué afirmaciones sobreviven en cada representación. El usuario realizará la grabación; se preparará el guion en la fase de recursos.

### Posibles ampliaciones

- Añadir semántica de superficies/espacios además de objetos.
- Consultar un scene graph 3D incremental existente, verificando antes sus versiones, dependencias, sensores y formatos de entrada.
- Comparar poses de una sola fuente frente a una fusión geométrica y reportar deriva.
- Añadir evaluación cuantitativa de tracks, pose, geometría y relaciones, no una sola puntuación para todo.

### Fuentes del tema

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 (Campos et al.)](https://arxiv.org/abs/2007.11898) | Modos visual, visual-inercial y multi-mapa; uso con cámaras monoculares, estéreo y RGB-D. |
| [Open3D: RGB-D odometry](https://www.open3d.org/docs/latest/tutorial/pipelines/rgbd_odometry.html) | Estimación de transformación entre pares consecutivos RGB-D y requisitos de entrada sincronizada/registrada. |
| [Open3D: reconstruction system](https://www.open3d.org/docs/latest/tutorial/reconstruction_system/system_overview.html) | Pipeline de reconstrucción con registro de fragmentos, refinamiento e integración RGB-D. |
| [Ultralytics: tracking](https://docs.ultralytics.com/modes/track/) | Identificadores de track y compensación de movimiento de cámara en ciertos trackers; no equivalen a pose 3D métrica. |
| [Hydra (MIT SPARK)](https://github.com/MIT-SPARK/Hydra) | Sistema de construcción incremental de scene graphs 3D y existencia de una implementación de investigación. |
| [SceneGraphFusion](https://arxiv.org/abs/2103.14898) | Construcción incremental de scene graphs a partir de secuencias RGB-D. |
| [DynaSLAM](https://arxiv.org/abs/1806.05620) y [DynaSLAM II](https://arxiv.org/abs/2010.07820) | Por qué el SLAM dinámico combina segmentación/seguimiento con geometría y tratamiento específico de objetos móviles. |

---

## ➡️ Continuar

- [Comprensión de una imagen aislada](Scene-understanding-1-imagen-aislada) — interpretar una observación y marcar sus límites.
- [Volver al inicio de esta wiki](Home)
