<a id="inicio"></a>

# ORB-SLAM3 — Arquitectura, frontend visual, optimización, Atlas y sistema visual-inercial

> Esta hoja estudia **ORB-SLAM3 como una implementación concreta de SLAM visual y visual-inercial**, no como sustituto de la teoría general de SLAM. Los conceptos de observabilidad, bundle adjustment, pose graphs, relocalización, loop closure, odometría visual, ATE/RPE o preintegración se recuerdan únicamente hasta el nivel necesario para entender el código y se enlazan a la hoja [[SLAM]] cuando la explicación general pertenece allí.
>
> La referencia canónica para la arquitectura interna es el repositorio oficial `UZ-SLAMLab/ORB_SLAM3`, fijado en el commit `4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4`. Esto permite que los enlaces a clases y archivos sigan describiendo exactamente la misma revisión aunque existan forks o cambie la rama principal en el futuro.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador / SLAM visual y visual-inercial |
| Tema | Arquitectura interna y funcionamiento de ORB-SLAM3 |
| Nivel | Intermedio → Avanzado |
| Requisitos | [[OpenCV]], [[SLAM]], matrices de transformación, optimización no lineal y C++ |
| Lenguaje de los ejemplos futuros | C++17 |
| Fuente canónica | `UZ-SLAMLab/ORB_SLAM3` |
| Revisión fijada | `4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4` |
| Modalidades | Monocular, stereo, RGB-D, monocular-inercial, stereo-inercial y RGB-D-inercial |
| Componentes clave | System, Tracking, LocalMapping, LoopClosing, Atlas, Optimizer, DBoW2, g2o |
| Aplicaciones | Localización, mapping, reconstrucción, navegación y percepción robótica |

---

## 🧭 Antes de leer esta hoja

La hoja se apoya en varias fuentes canónicas del proyecto:

- [[SLAM]]: teoría general de frontend/backend, landmarks, keyframes, bundle adjustment, pose graphs, relocalización, loop closure y visual-inertial SLAM. Esta hoja se migrará en el futuro a la wiki de Robótica; ORB-SLAM3 solo tendrá que actualizar sus enlaces.
- [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV): formación de imagen, calibración, ORB, matching, geometría epipolar, triangulación y reconstrucción multivista.
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n): frames, composición, inversión, SE(3), Sim(3) y representación de poses.
- [C++ — Wiki de Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): sintaxis, clases, punteros, STL, concurrencia y CMake. Aquí solo se comentará C++ cuando ayude a comprender la arquitectura.

No se explicará ROS 2. Puede utilizarse en ejemplos futuros como transporte de sensores, del mismo modo que Gazebo puede utilizarse para producir datos reproducibles, pero el contenido de esta hoja se mantiene centrado en percepción y SLAM.

---

<a id="indice"></a>

## 📑 Índice general

El índice muestra únicamente los niveles **`X` y `X.Y`**. Dentro del texto se utilizan niveles `X.Y.Z` para estudiar funciones, estados, estructuras y algoritmos sin hacer ilegible el índice maestro.
- [1. ORB-SLAM3 como sistema y fuente de estudio](#sistema)
  - [1.1. Fuente canónica, versión fijada y árbol del proyecto](#fuente-version)
  - [1.2. Modalidades de sensor y alcance funcional](#modalidades-sensor)
  - [1.3. Qué aporta ORB-SLAM3 respecto a ORB-SLAM y ORB-SLAM2](#novedades)
  - [1.4. Flujo completo desde una medida hasta el mapa](#flujo-completo)
  - [1.5. Frontera entre teoría general de SLAM y ORB-SLAM3](#frontera-slam)
- [2. Arquitectura del sistema, System y concurrencia](#arquitectura)
  - [2.1. System como fachada y coordinador](#system)
  - [2.2. Tracking, LocalMapping, LoopClosing y Viewer](#hilos-principales)
  - [2.3. Threads, colas, mutex y sincronización](#concurrencia)
  - [2.4. Modo SLAM frente a localization-only](#localization-mode)
  - [2.5. Reset, cambio de mapa, shutdown y ciclo de vida](#ciclo-vida)
- [3. Estructuras de datos: Frame, KeyFrame, MapPoint, Map y Atlas](#datos)
  - [3.1. Modelos de cámara y GeometricCamera](#geometric-camera)
  - [3.2. Frame: observación temporal y estado instantáneo](#frame)
  - [3.3. KeyFrame: observación persistente y nodo del mapa](#keyframe)
  - [3.4. MapPoint: landmark, observaciones y calidad](#mappoint)
  - [3.5. Map, covisibility graph y spanning tree](#map-grafos)
  - [3.6. Atlas: múltiples mapas y persistencia](#atlas-datos)
- [4. Frontend ORB: extracción, descripción y matching](#frontend-orb)
  - [4.1. Por qué ORB es el frontend compartido](#orb-frontend)
  - [4.2. ORBextractor: pirámide, FAST y distribución espacial](#orbextractor)
  - [4.3. Orientación y descriptor binario](#orb-descriptor)
  - [4.4. ORBmatcher y estrategias de asociación](#orbmatcher)
  - [4.5. Matching por BoW frente a matching por proyección](#matching-bow-proyeccion)
  - [4.6. Fallos del frontend y consecuencias para el sistema](#fallos-frontend)
- [5. Tracking: inicialización, seguimiento y relocalización](#tracking)
  - [5.1. Entrada de imágenes y preprocesado](#grab-image)
  - [5.2. Máquina de estados del tracking](#estados-tracking)
  - [5.3. Inicialización monocular](#inicializacion-mono)
  - [5.4. Inicialización stereo y RGB-D](#inicializacion-stereo-rgbd)
  - [5.5. Motion model y tracking contra keyframe de referencia](#motion-reference)
  - [5.6. Tracking del mapa local](#tracking-local-map)
  - [5.7. Relocalización, RECENTLY_LOST y LOST](#relocalizacion)
  - [5.8. Decisión e inserción de nuevos keyframes](#nuevo-keyframe)
- [6. Local Mapping: creación, mantenimiento y optimización local](#localmapping)
  - [6.1. Cola de keyframes y ProcessNewKeyFrame](#procesar-keyframe)
  - [6.2. Creación y triangulación de MapPoints](#crear-mappoints)
  - [6.3. MapPoint culling y control de calidad](#mappoint-culling)
  - [6.4. SearchInNeighbors, fusión y consistencia local](#search-neighbors)
  - [6.5. Local Bundle Adjustment](#local-ba)
  - [6.6. KeyFrame culling](#keyframe-culling)
  - [6.7. Responsabilidades adicionales en modo inercial](#localmapping-inercial)
- [7. Optimización no lineal y representación del problema en g2o](#optimizacion)
  - [7.1. Familias de problemas resueltas por Optimizer](#optimizer-familias)
  - [7.2. Pose optimization de un frame](#pose-optimization)
  - [7.3. Bundle Adjustment local y global](#ba-local-global)
  - [7.4. Sim(3), Essential Graph y correcciones globales](#sim3-essential)
  - [7.5. G2oTypes: vértices, aristas y residuos](#g2otypes)
  - [7.6. Kernels robustos, chi-cuadrado y clasificación de outliers](#robustos-outliers)
- [8. DBoW2, KeyFrameDatabase y reconocimiento de lugar](#place-recognition)
  - [8.1. Vocabulario visual y árbol de palabras](#vocabulario)
  - [8.2. BowVector y FeatureVector](#bow-feature-vector)
  - [8.3. KeyFrameDatabase como índice invertido](#keyframe-database)
  - [8.4. Candidatos de loop y relocalización](#candidatos)
  - [8.5. De la similitud BoW a la verificación geométrica](#verificacion-lugar)
- [9. Loop Closing y fusión de mapas](#loop-merge)
  - [9.1. Detección de regiones comunes](#detect-common-regions)
  - [9.2. Diferencia entre loop closure y map merge](#loop-vs-merge)
  - [9.3. Estimación y refinamiento de Sim(3)](#estimacion-sim3)
  - [9.4. CorrectLoop, SearchAndFuse y propagación de la corrección](#correct-loop)
  - [9.5. MergeLocal, welding window y unión de mapas](#merge-local)
  - [9.6. Global Bundle Adjustment después de una corrección](#gba)
- [10. Atlas y comportamiento multi-map](#atlas)
  - [10.1. Mapa activo y mapas no activos](#mapa-activo)
  - [10.2. Creación de un nuevo mapa tras una pérdida](#nuevo-mapa)
  - [10.3. Reconocimiento entre mapas](#reconocimiento-mapas)
  - [10.4. Fusión y cambio de sistema de referencia](#fusion-mapas)
  - [10.5. Implicaciones para sesiones largas y multi-sesión](#multisesion)
- [11. ORB-SLAM3 visual-inercial](#visual-inercial)
  - [11.1. Estado visual-inercial y variables adicionales](#estado-inercial)
  - [11.2. ImuTypes: Calib, Bias y Preintegrated](#imutypes)
  - [11.3. Cola de IMU y preintegración entre frames](#preintegracion)
  - [11.4. Inicialización visual-inercial](#inicializacion-inercial)
  - [11.5. Predicción de estado y optimización visual-inercial](#prediccion-inercial)
  - [11.6. Scale refinement y refinamientos posteriores](#scale-refinement)
  - [11.7. Sincronización temporal, excitación y fallos típicos](#fallos-inercial)
- [12. Configuración, modelos de cámara y parámetros](#configuracion)
  - [12.1. Settings, YAML y contrato de configuración](#settings-yaml)
  - [12.2. Parámetros de ORB](#parametros-orb)
  - [12.3. Parámetros stereo y RGB-D](#parametros-stereo-rgbd)
  - [12.4. Parámetros de IMU](#parametros-imu)
  - [12.5. Vocabulario y recursos externos](#recursos-externos)
  - [12.6. Validación de configuración antes de ejecutar](#validar-config)
- [13. Compilación, ejemplos y datasets reproducibles](#compilacion-ejecucion)
  - [13.1. Dependencias y Thirdparty](#dependencias)
  - [13.2. Compilación reproducible en Ubuntu](#build-ubuntu)
  - [13.3. EuRoC MAV](#euroc)
  - [13.4. TUM-VI](#tumvi)
  - [13.5. RGB-D y cámaras reales](#camaras-reales)
  - [13.6. Salidas de trayectoria y artefactos de ejecución](#salidas-trayectoria)
- [14. Extender, instrumentar y depurar ORB-SLAM3](#extender-depurar)
  - [14.1. Instrumentación sin alterar el algoritmo](#instrumentacion)
  - [14.2. Modificar el frontend de features](#modificar-frontend)
  - [14.3. Modificar optimización y criterios de outlier](#modificar-optimizacion)
  - [14.4. Añadir fuentes de datos o sensores](#nuevos-sensores)
  - [14.5. Concurrencia, deadlocks y rendimiento](#depurar-concurrencia)
  - [14.6. Parches reproducibles y comparación con upstream](#parches-reproducibles)
- [15. Recorrido recomendado por el código fuente](#recorrido-codigo)
  - [15.1. System → Tracking: la ruta de entrada](#ruta-system-tracking)
  - [15.2. Frame → KeyFrame → MapPoint → Map](#ruta-datos)
  - [15.3. LocalMapping → Optimizer](#ruta-local-optimizer)
  - [15.4. DBoW2 → KeyFrameDatabase → LoopClosing](#ruta-loop)
  - [15.5. Atlas e IMU](#ruta-atlas-imu)
  - [15.6. Construir un mapa mental del proyecto](#mapa-mental-codigo)
- [16. Evaluación, diagnóstico y criterios de aceptación](#evaluacion)
  - [16.1. Estados, inliers y estadísticas internas](#estadisticas)
  - [16.2. Formatos de trayectoria y consistencia de frames](#formatos-trayectoria)
  - [16.3. ATE, RPE y alineamiento con ground truth](#ate-rpe)
  - [16.4. Evaluación según modalidad de sensor](#evaluacion-modalidad)
  - [16.5. Reproducibilidad experimental](#reproducibilidad)
  - [16.6. Qué significa que ORB-SLAM3 funciona correctamente](#criterios-aceptacion)
---

## 🧠 Mapa general de la hoja

```mermaid
flowchart LR
    A[Sensor] --> B[System]
    B --> C[Tracking]
    C --> D[Frame / ORB]
    C --> E[Local Map]
    C --> F[New KeyFrame]
    F --> G[LocalMapping]
    G --> H[MapPoints + Local BA]
    F --> I[LoopClosing]
    I --> J[DBoW2 + Geometric Verification]
    J --> K[Loop Correction / Map Merge]
    K --> L[Atlas]
    H --> L
    M[IMU] --> C
    M --> G
    N[Optimizer / g2o] --> C
    N --> G
    N --> I
```

Una buena lectura del proyecto separa tres niveles. El primero es **qué problema SLAM se está resolviendo**, que pertenece a [[SLAM]]. El segundo es **qué decisiones algorítmicas toma ORB-SLAM3** —ORB, mapas múltiples, DBoW2, inicialización inercial, políticas de keyframes—. El tercero es **cómo esas decisiones aparecen materializadas en clases, estados, colas y threads de C++**. Confundir estos niveles conduce a leer archivos sin entender por qué existen.

<a id="sistema"></a>

# 1. ORB-SLAM3 como sistema y fuente de estudio

ORB-SLAM3 no debe estudiarse como una única función que recibe imágenes y devuelve poses. Es un sistema concurrente que mantiene estado a lo largo del tiempo, selecciona observaciones persistentes, optimiza subconjuntos del mapa, reconoce lugares previamente observados, puede crear mapas nuevos cuando se pierde y puede fusionarlos cuando detecta que pertenecen al mismo entorno. La dificultad real aparece en la interacción entre esos mecanismos.

La hoja adopta deliberadamente una lectura de **sistema**. Cada vez que aparezca una clase se preguntará qué información posee, quién la modifica, qué invariantes intenta mantener y con qué otros componentes se comunica. Así resulta más fácil entender por qué una decisión aparentemente local —por ejemplo, aceptar un nuevo keyframe— modifica posteriormente la carga de Local Mapping, el grafo de covisibilidad y la probabilidad de detectar un loop.

## Bibliografía y enlaces de interés

- [Repositorio oficial ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3): fuente primaria para código, ejemplos y dependencias.
- [Campos et al. — *ORB-SLAM3: An Accurate Open-Source Library for Visual, Visual-Inertial and Multi-Map SLAM*](https://arxiv.org/abs/2007.11898): descripción global del sistema.
- [Elvira et al. — *ORBSLAM-Atlas: a robust and accurate multi-map system*](https://arxiv.org/abs/1908.11585): base conceptual de Atlas y multi-map.
- [Mur-Artal & Tardós — ORB-SLAM2](https://arxiv.org/abs/1610.06475): antecedente directo para monocular, stereo y RGB-D.

<a id="fuente-version"></a>

## 1.1. Fuente canónica, versión fijada y árbol del proyecto

La fuente canónica de esta hoja es el repositorio oficial de los autores, no un fork de instalación. Se fija la revisión `4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4` porque una explicación de arquitectura debe ser reproducible: si en el futuro una clase cambia de nombre o una función se mueve, seguirá siendo posible abrir el enlace original y verificar exactamente qué versión se estaba estudiando.

Los archivos se agrupan de forma útil en varias familias. `include/` contiene las interfaces de las clases principales; `src/` contiene su implementación; `Examples/` muestra cómo alimentar el sistema en distintas modalidades; `Thirdparty/` contiene versiones integradas de dependencias como DBoW2 y g2o; y `Vocabulary/` contiene el vocabulario ORB utilizado para reconocimiento de lugar. El fichero [System.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/System.h) ofrece una entrada especialmente buena porque declara los modos de sensor, la API pública y los componentes principales que coordina el sistema.

Fijar una revisión no significa declarar que sea “la mejor para siempre”. Significa separar dos preguntas: **qué arquitectura estamos explicando** y **qué parches son necesarios para compilarla en Ubuntu moderno**. La primera se responde con upstream fijado; la segunda se resolverá en los ejemplos de instalación mediante parches documentados y reproducibles.

### 1.1.1. Upstream, forks y parches locales

Un fork puede ser valioso para compilar en una distribución reciente, pero mezclarlo con la explicación del algoritmo dificulta saber si una línea pertenece a los autores o a quien adaptó dependencias. Por eso cualquier parche local futuro deberá vivir fuera de la copia upstream: como archivo `.patch`, script de preparación o documentación de cambios. El repositorio `bharath5673/ORB-SLAM3`, utilizado anteriormente, se conserva como referencia auxiliar de instalación, no como autoridad sobre la arquitectura.

<a id="modalidades-sensor"></a>

## 1.2. Modalidades de sensor y alcance funcional

La enumeración `System::eSensor` de [System.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/System.h) distingue seis modalidades: monocular, stereo, RGB-D y sus tres variantes con IMU. Esta distinción afecta mucho más que al formato de entrada. Cambia qué magnitudes son observables desde el inicio, cómo se inicializa el mapa, cómo se obtiene profundidad y qué términos intervienen en la optimización.

En monocular puro no existe escala métrica observable a partir de imágenes sin información adicional. Stereo y RGB-D disponen de profundidad métrica condicionada por calibración y ruido. Al añadir IMU aparecen velocidad, bias de acelerómetro y giróscopo, gravedad, preintegración y requisitos de sincronización temporal. La misma clase `Tracking` debe decidir rutas distintas sin duplicar el sistema entero.

### 1.2.1. Una API común no implica un problema idéntico

Que `TrackMonocular`, `TrackStereo` y `TrackRGBD` devuelvan una pose con una interfaz semejante no significa que el problema de estimación sea equivalente. Para interpretar un resultado hay que conocer la modalidad, la calibración y el estado de inicialización. Esta regla será importante al analizar métricas: una trayectoria monocular suele requerir alineamiento de escala frente al ground truth, mientras que un sistema stereo o inercial pretende conservar escala métrica.

<a id="novedades"></a>

## 1.3. Qué aporta ORB-SLAM3 respecto a ORB-SLAM y ORB-SLAM2

ORB-SLAM original estableció una arquitectura keyframe-based muy influyente: tracking, local mapping y loop closing, ORB como feature compartida y optimización geométrica. ORB-SLAM2 extendió el diseño a stereo y RGB-D. ORB-SLAM3 añade una integración visual-inercial más completa y una arquitectura multi-map basada en Atlas, además de un reconocimiento de lugar capaz de soportar tanto cierre de bucle como fusión de mapas.

El salto conceptual importante no consiste en “añadir una IMU”. El sistema debe decidir qué hacer cuando una sesión o un tramo queda desconectado del mapa activo, cómo inicializar variables inerciales, cómo mantener varios mapas y cómo detectar posteriormente que dos mapas representan regiones comunes. Esto introduce estados y transiciones que no aparecen en un pipeline de odometría visual simple.

<a id="flujo-completo"></a>

## 1.4. Flujo completo desde una medida hasta el mapa

Una ejecución puede resumirse como una cadena de decisiones: System recibe la medida y la entrega a Tracking; Tracking crea un Frame, extrae ORB, predice o estima una pose, asocia observaciones con MapPoints y decide si necesita un nuevo KeyFrame; LocalMapping incorpora ese KeyFrame, crea y depura landmarks y ejecuta optimización local; LoopClosing consulta la base de keyframes, verifica geométricamente candidatos y corrige loops o fusiona mapas; Atlas mantiene el conjunto de mapas y el mapa activo.

Este resumen es útil, pero el comportamiento real es asíncrono. Local Mapping puede estar procesando un keyframe mientras Tracking ya recibe frames posteriores. Loop Closing puede iniciar una corrección global mientras continúan nuevas observaciones. Por eso la noción de “estado actual” no pertenece a una única variable global: diferentes componentes mantienen colas y snapshots relacionados mediante sincronización.

<a id="frontera-slam"></a>

## 1.5. Frontera entre teoría general de SLAM y ORB-SLAM3

Conceptos como bundle adjustment, pose graph, observabilidad, error de reproyección o ATE no son exclusivos de ORB-SLAM3. Repetirlos aquí desde cero crearía dos fuentes canónicas que acabarían divergiendo. La hoja [[SLAM]] desarrolla esa teoría y está marcada para migrarse en el futuro a Robótica.

Aquí la pregunta será siempre más concreta: **¿dónde y para qué usa ORB-SLAM3 ese concepto?** Por ejemplo, en vez de volver a deducir bundle adjustment, se estudia qué variables optimiza `Optimizer`, qué ventanas fija, cuándo se aborta un local BA y qué componentes desencadenan un global BA. Cuando SLAM se migre, bastará con cambiar el enlace a la nueva ubicación.

### Implementación práctica prevista — inspector de modalidades y árbol del proyecto

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. leer una configuración y clasificar la modalidad de sensor sin ejecutar todavía SLAM
2. mostrar qué archivos y clases principales participan en esa modalidad
3. registrar el commit upstream esperado y avisar si la copia local no coincide
4. producir un pequeño grafo de dependencias didáctico entre System, Tracking, LocalMapping, LoopClosing y Atlas

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/01_project_inspector/`

**Recursos que deberá generar:**
- resumen textual de modalidad y parámetros
- diagrama Mermaid o DOT generado desde una descripción mantenida en el ejemplo
- informe de revisión/commit

**Criterios de validación:**
- la modalidad identificada debe coincidir con el YAML y el ejecutable seleccionado
- el ejemplo debe fallar de forma explícita si la revisión upstream no coincide con la documentada

<a id="arquitectura"></a>

# 2. Arquitectura del sistema, System y concurrencia

La arquitectura de ORB-SLAM3 está diseñada para mantener tiempo real en el frontend sin obligar a que cada operación de mapa termine antes de aceptar el siguiente frame. Esa decisión conduce a una estructura con varios threads y responsabilidades diferenciadas. Entenderla es imprescindible antes de depurar condiciones de carrera, latencias o estados aparentemente contradictorios.

## Bibliografía y enlaces de interés

- [System.h — revisión fijada](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/System.h): API pública, objetos principales y threads.
- [Tracking.h — revisión fijada](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Tracking.h): frontend y estado temporal.
- [LocalMapping.h — revisión fijada](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/LocalMapping.h): mantenimiento del mapa local.
- [LoopClosing.h — revisión fijada](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/LoopClosing.h): reconocimiento, corrección y merge.
- [Paper ORB-SLAM3](https://arxiv.org/abs/2007.11898): arquitectura desde el punto de vista del algoritmo.

<a id="system"></a>

## 2.1. System como fachada y coordinador

`System` es la frontera entre la aplicación y el núcleo SLAM. En [System.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/System.h) se encuentran las funciones públicas de tracking para cada modalidad, el cambio a modo solo-localización, los resets, el shutdown y la exportación de trayectorias. Internamente mantiene punteros a `Tracking`, `LocalMapping`, `LoopClosing`, `Atlas`, la base de keyframes, el vocabulario y los componentes de visualización.

Una idea importante es que `System` no “hace SLAM” por sí solo. Orquesta el ciclo de vida y ofrece un contrato estable al programa cliente. Esta separación permite que el código de un dataset o de una cámara real se limite a preparar medidas, timestamps y configuración, mientras el estado persistente queda encapsulado en el sistema.

### 2.1.1. Contrato de entrada

El contrato no se reduce al tipo `cv::Mat`. Stereo exige imágenes sincronizadas y coherentes con la calibración; RGB-D exige una profundidad registrada respecto a la imagen; IMU exige muestras temporales correspondientes al intervalo de la imagen. Una API puede aceptar datos formalmente válidos y producir estimaciones deficientes si estas precondiciones semánticas se incumplen.

<a id="hilos-principales"></a>

## 2.2. Tracking, LocalMapping, LoopClosing y Viewer

Tracking vive en el thread que invoca a System y representa el camino crítico de cada frame. LocalMapping procesa keyframes y optimiza el mapa local. LoopClosing examina keyframes para detectar regiones ya observadas, corrige loops y fusiona mapas. Viewer consume estado para visualización, pero no debe confundirse con el algoritmo.

Esta división permite ritmos distintos. Tracking trabaja a frecuencia de cámara; los keyframes son menos frecuentes; los loops son todavía más esporádicos. Diseñar un solo bucle secuencial obligaría a pagar el coste máximo en todos los frames. A cambio, el sistema concurrente necesita políticas de interrupción: por ejemplo, un local BA puede abortarse cuando llega trabajo más urgente.

<a id="concurrencia"></a>

## 2.3. Threads, colas, mutex y sincronización

Las colas desacoplan producción y consumo. `LocalMapping` mantiene una cola de nuevos keyframes; `LoopClosing` tiene otra cola para el reconocimiento de lugar; Tracking mantiene una cola temporal de IMU. Los mutex protegen tanto esas colas como flags de reset, stop, finish o cambio de modo.

No basta con localizar un `std::mutex` para entender la sincronización. Hay que estudiar la **propiedad protegida** y el orden de adquisición relativo a otros locks. Un deadlock puede surgir aunque cada acceso aislado sea correcto. En una modificación futura se deberá evitar mantener locks durante operaciones costosas cuando no sea imprescindible y documentar cualquier nueva dependencia de orden.

### 2.3.1. Consistencia eventual y snapshots

Al trabajar con threads, un componente puede observar el mapa antes o después de una actualización concreta. El objetivo no es que todos los objetos se congelen simultáneamente, sino que cada operación trabaje con un estado internamente coherente. Esto explica por qué existen mecanismos para informar de cambios importantes de mapa y por qué ciertas correcciones se propagan después a frames relacionados.

<a id="localization-mode"></a>

## 2.4. Modo SLAM frente a localization-only

El modo solo-localización detiene la expansión normal del mapa local y utiliza el mapa existente para estimar poses. Esto no equivale a borrar LocalMapping ni a transformar el sistema en una función stateless. Tracking mantiene referencias, puede entrar en comportamiento de odometría visual temporal y busca relocalizarse respecto al mapa para recuperar una localización consistente.

Didácticamente, este modo permite separar dos preguntas: “¿soy capaz de seguir la cámara usando este mapa?” y “¿soy capaz de seguir ampliando y optimizando el mapa?”. Una prueba de regresión útil debe evaluarlas por separado.

<a id="ciclo-vida"></a>

## 2.5. Reset, cambio de mapa, shutdown y ciclo de vida

Resetear no es una operación trivial en un sistema concurrente. Debe coordinar Tracking, colas de keyframes, estado del mapa activo y threads auxiliares. ORB-SLAM3 distingue además reset global y reset del mapa activo. De forma similar, `Shutdown()` solicita terminar los threads y espera su finalización antes de operaciones como guardar ciertas trayectorias.

Una integración robusta debe respetar este ciclo de vida. Cerrar la aplicación destruyendo objetos mientras otro thread todavía los usa produce fallos difíciles de reproducir. Los ejemplos futuros deberán terminar de forma ordenada incluso al interrumpirse con una señal de usuario.

### Implementación práctica prevista — timeline de threads, colas y eventos

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. instrumentar una ejecución corta sin cambiar las decisiones del algoritmo
2. registrar llegada de frames, inserción/consumo de keyframes, eventos de loop y resets
3. representar cada componente como una línea temporal
4. medir latencia de Tracking separada del trabajo asíncrono

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/02_thread_timeline/`

**Recursos que deberá generar:**
- CSV/JSON de eventos
- diagrama temporal
- histograma de latencias de tracking
- marcas de backlog en las colas

**Observaciones de diseño:**
- se aplicará como parche mínimo o mediante hooks de logging claramente delimitados

**Criterios de validación:**
- la instrumentación no debe cambiar de forma significativa la trayectoria respecto a una ejecución de control
- los timestamps deberán usar un reloj monotónico para medir duración

<a id="datos"></a>

# 3. Estructuras de datos: Frame, KeyFrame, MapPoint, Map y Atlas

ORB-SLAM3 convierte un flujo de sensores en estructuras con distinta persistencia. Un Frame representa una observación temporal; un KeyFrame conserva una observación seleccionada porque resulta útil para el mapa; un MapPoint representa un landmark 3D observado desde varios frames/keyframes; un Map agrupa keyframes y landmarks conectados; Atlas permite mantener varios mapas. La arquitectura se entiende mejor siguiendo esa escala temporal.

## Bibliografía y enlaces de interés

- [Frame.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Frame.h) y [KeyFrame.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/KeyFrame.h): representación de observaciones.
- [MapPoint.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/MapPoint.h) y [Map.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Map.h): landmarks y mapa.
- [Atlas.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Atlas.h): colección multi-map.
- [CameraModels](https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/CameraModels): modelos geométricos de cámara.

<a id="geometric-camera"></a>

## 3.1. Modelos de cámara y GeometricCamera

La geometría de proyección no debería quedar dispersa en condicionales por tipo de lente. ORB-SLAM3 encapsula operaciones de cámara en modelos geométricos, incluyendo pinhole y fisheye. Esto afecta a proyección, unprojection y evaluación de correspondencias.

La teoría de cámara se estudia en [[OpenCV]]. Aquí interesa la consecuencia arquitectónica: Tracking, matching y triangulación deben poder solicitar operaciones geométricas sin asumir siempre el mismo modelo. Al añadir una cámara nueva, el reto no es solo leer nuevos parámetros, sino satisfacer el contrato geométrico esperado por todos los consumidores.

<a id="frame"></a>

## 3.2. Frame: observación temporal y estado instantáneo

[Frame.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Frame.h) concentra datos de una observación: features, descriptores, información de cámara, pose, asociaciones con MapPoints y, cuando corresponde, estado inercial. El Frame es suficientemente rico como para que Tracking pueda decidir una pose y buscar correspondencias sin convertir cada función en una lista interminable de argumentos.

Un Frame no debe confundirse con un nodo persistente del mapa. Muchos frames nunca se convertirán en KeyFrame. Esta diferencia es fundamental para controlar memoria y complejidad: la cámara puede producir decenas de frames por segundo, mientras el backend conserva solo una selección informativa.

### 3.2.1. Pose y convenciones

Al inspeccionar una matriz o un `SE3f` hay que confirmar qué transformación representa. No se debe inferir por la variable “parece cámara”. Las convenciones se documentarán enlazando a Matrices de Transformación y verificando en el punto de uso qué frame es origen y cuál destino. Esta disciplina evita errores al exportar trayectorias o comparar con Open3D.

<a id="keyframe"></a>

## 3.3. KeyFrame: observación persistente y nodo del mapa

Un KeyFrame hereda conceptualmente gran parte de la información visual de un Frame, pero añade relaciones de mapa: observaciones persistentes, conexiones de covisibilidad, relaciones de árbol y datos necesarios para reconocimiento de lugar. Su selección es una forma de compresión: intenta conservar suficiente geometría para estimar y optimizar el mapa sin almacenar cada imagen como nodo de optimización.

Por eso el criterio de inserción y el posterior keyframe culling forman una pareja. El sistema puede aceptar temporalmente información y eliminar keyframes redundantes cuando dejan de aportar observabilidad significativa.

<a id="mappoint"></a>

## 3.4. MapPoint: landmark, observaciones y calidad

Un MapPoint es más que una coordenada 3D. Debe relacionarse con las observaciones 2D que lo justifican, disponer de un descriptor representativo, permitir comprobar desde qué distancias o direcciones resulta razonable observarlo y soportar sustitución/fusión cuando dos landmarks terminan representando la misma estructura física.

La calidad de un landmark se evalúa con historial: número de observaciones, ratio de detecciones, consistencia geométrica y supervivencia tras optimización. Esto permite que Local Mapping elimine puntos recientes poco fiables antes de que contaminen el mapa.

<a id="map-grafos"></a>

## 3.5. Map, covisibility graph y spanning tree

El mapa mantiene KeyFrames y MapPoints y sus relaciones. El grafo de covisibilidad conecta keyframes según landmarks compartidos; permite definir vecindarios relevantes para tracking y optimización local. El spanning tree conserva una estructura de conectividad útil al retirar keyframes y propagar relaciones. Además, el Essential Graph utiliza una selección de restricciones para correcciones globales.

La teoría general de grafos pertenece a la wiki de Métodos Matemáticos. En ORB-SLAM3 interesa qué semántica tiene cada arista y qué decisiones se apoyan en ella. Dos grafos con los mismos nodos pueden representar información distinta: compartir landmarks, parentesco de árbol o restricciones de optimización global.

<a id="atlas-datos"></a>

## 3.6. Atlas: múltiples mapas y persistencia

Atlas eleva el contenedor del estado desde “un mapa” a “un conjunto de mapas”. Mantiene el mapa activo, permite crear mapas nuevos y conserva otros para reconocimiento y eventual fusión. Esta abstracción reduce la necesidad de destruir todo el conocimiento cuando Tracking no puede continuar de forma fiable en el mapa actual.

El multi-map también cambia la depuración. Un contador total de keyframes puede no describir el mapa activo; una relocalización puede ocurrir dentro del mismo mapa o conducir a una relación entre mapas. Las herramientas futuras deberán etiquetar siempre a qué mapa pertenece cada entidad.

### Implementación práctica prevista — inspector de Frame, KeyFrame, MapPoint y Atlas

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. crear un ejecutable de diagnóstico que lea snapshots de una ejecución instrumentada
2. mostrar número de features, asociaciones y estado de pose de un Frame seleccionado
3. resumir observaciones y conexiones de un KeyFrame y un MapPoint
4. listar mapas de Atlas, mapa activo y tamaños sin alterar el estado

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/03_data_model_inspector/`

**Recursos que deberá generar:**
- tablas de entidades
- grafo de covisibilidad de una ventana pequeña
- resumen de Atlas por mapa
- capturas del mapa con IDs de depuración

**Criterios de validación:**
- los conteos deberán coincidir con los contenedores internos en el instante del snapshot
- la herramienta deberá distinguir claramente datos temporales de persistentes

<a id="frontend-orb"></a>

# 4. Frontend ORB: extracción, descripción y matching

ORB-SLAM3 utiliza ORB de manera coherente a lo largo del frontend y del reconocimiento de lugar. Esa uniformidad evita mantener descriptores incompatibles para tracking y loop closing, y permite búsquedas eficientes con distancia de Hamming. Sin embargo, “usar ORB” no elimina decisiones importantes: pirámide, número de features, umbrales FAST, distribución espacial y estrategias de matching condicionan todo el sistema.

La derivación completa de FAST, BRIEF y ORB se estudia en [[OpenCV]]. Aquí se analiza cómo su comportamiento afecta a Tracking, KeyFrames y DBoW2.

## Bibliografía y enlaces de interés

- [Rublee et al. — ORB](https://ieeexplore.ieee.org/document/6126544): detector/descriptor original.
- [ORBextractor.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/ORBextractor.h) y [ORBmatcher.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/ORBmatcher.h): implementación integrada.
- [DBoW2](https://github.com/dorian3d/DBoW2): vocabulario de palabras binarias utilizado por la familia ORB-SLAM.
- [[OpenCV]]: explicación canónica de ORB y matching binario.

<a id="orb-frontend"></a>

## 4.1. Por qué ORB es el frontend compartido

ORB produce descriptores binarios compactos y relativamente rápidos de comparar. ORB-SLAM aprovecha esa propiedad no solo para correspondencias locales, sino también para cuantizar descriptores en palabras visuales. La elección crea una dependencia deliberada entre frontend y place recognition.

El beneficio es coherencia y rendimiento. El coste es que cambiar el descriptor no consiste en sustituir una llamada: obliga a reconsiderar la métrica, el vocabulario, las búsquedas BoW, los thresholds de matching y quizá la compatibilidad con bases existentes.

<a id="orbextractor"></a>

## 4.2. ORBextractor: pirámide, FAST y distribución espacial

La pirámide de imagen permite detectar features a varias escalas. Los niveles introducen un compromiso: más niveles cubren cambios de escala más amplios, pero distribuyen el presupuesto de features y consumen tiempo. ORBextractor intenta además evitar que miles de puntos se concentren en una pequeña región muy texturada, porque un conjunto espacialmente distribuido aporta mejores restricciones geométricas.

FAST puede necesitar umbrales alternativos en zonas de bajo contraste. Interpretar el número final de keypoints sin considerar dónde están distribuidos es insuficiente: cien puntos repartidos por toda la imagen pueden ser más útiles para pose que cientos alineados sobre una sola textura repetitiva.

<a id="orb-descriptor"></a>

## 4.3. Orientación y descriptor binario

ORB asigna orientación y construye un descriptor binario. La comparación natural es la distancia de Hamming:

```math
d_H(a,b)=\operatorname{popcount}(a\oplus b)
```

El valor absoluto de esa distancia solo es interpretable respecto a la distribución esperada y al contexto de matching. Un threshold demasiado permisivo aumenta asociaciones falsas; uno demasiado estricto reduce correspondencias y puede llevar a que Tracking declare pérdida aunque la escena siga visible.

<a id="orbmatcher"></a>

## 4.4. ORBmatcher y estrategias de asociación

ORBmatcher reúne estrategias para problemas geométricos distintos. No existe un único “match ORB”: puede buscarse por ventana alrededor de una proyección, por BoW entre keyframes, para triangulación entre vistas o durante Sim(3). Cada caso dispone de predicciones geométricas y candidatos distintos.

La regla de diseño es usar toda la información disponible antes de comparar descriptores. Si se conoce una pose aproximada, proyectar un MapPoint y buscar en una región local reduce drásticamente ambigüedad frente a comparar contra todas las features de la imagen.

<a id="matching-bow-proyeccion"></a>

## 4.5. Matching por BoW frente a matching por proyección

BoW agrupa features según ramas del vocabulario y facilita encontrar candidatos visualmente parecidos sin comparar todos contra todos. El matching por proyección utiliza una estimación geométrica para predecir dónde debería aparecer un landmark. El primero es potente para recuperar correspondencias cuando la pose no se conoce bien; el segundo es eficiente cuando existe una buena predicción.

Tracking alterna estrategias según el estado. Una lectura útil del código consiste en anotar para cada etapa qué información previa existe: velocidad, keyframe de referencia, mapa local, candidato de relocalización o Sim(3).

<a id="fallos-frontend"></a>

## 4.6. Fallos del frontend y consecuencias para el sistema

Bajo blur, baja textura, exposición extrema o patrones repetitivos disminuye la calidad de las features. El efecto se propaga: menos matches producen pose más débil; una pose débil reduce proyecciones correctas; se insertan keyframes en condiciones poco informativas; el backend recibe landmarks de peor calidad.

Por eso un diagnóstico serio debe registrar la cadena y no limitarse a “se perdió Tracking”. Conviene observar número y distribución de keypoints, matches iniciales, inliers tras optimización, cobertura espacial y evolución temporal.

### Implementación práctica prevista — visualizador del frontend ORB y sus decisiones

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. ejecutar ORBextractor sobre una secuencia controlada con los mismos parámetros de ORB-SLAM3
2. visualizar keypoints por nivel de pirámide y su distribución espacial
3. medir Hamming de matches aceptados y rechazados en un caso conocido
4. comparar matching por proyección y matching global didáctico sin alterar el núcleo

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/04_orb_frontend_visualizer/`

**Recursos que deberá generar:**
- imagen por niveles de escala
- histograma de distancia Hamming
- vídeo con distribución de keypoints y matches
- CSV de features/matches por frame

**Criterios de validación:**
- el conteo de features deberá coincidir con la salida real del extractor
- las comparaciones deberán utilizar exactamente la misma entrada y parámetros

<a id="tracking"></a>

# 5. Tracking: inicialización, seguimiento y relocalización

Tracking es el componente que transforma cada nueva medida en una estimación de estado compatible con el mapa. Su lógica está condicionada por una máquina de estados: al principio no existe mapa, después se intenta inicializar, en funcionamiento normal se explota movimiento y mapa local, y ante degradación se intenta recuperar antes de declarar una pérdida completa.

## Bibliografía y enlaces de interés

- [Tracking.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Tracking.h) y [Tracking.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Tracking.cc): ruta principal de tracking.
- [[SLAM]]: teoría de odometría visual, relocalización y estimación de pose.
- [[OpenCV]]: PnP, geometría epipolar, triangulación y ORB.

<a id="grab-image"></a>

## 5.1. Entrada de imágenes y preprocesado

`GrabImageMonocular`, `GrabImageStereo` y `GrabImageRGBD` preparan los datos y terminan entrando en la lógica de `Track()`. En esta frontera se convierten imágenes cuando hace falta, se extraen features y se asocian datos adicionales como profundidad o IMU.

Un error anterior a Track puede parecer un fallo del algoritmo. Por ejemplo, una imagen stereo no rectificada viola las hipótesis usadas por las correspondencias de profundidad. Una depth map con factor de escala incorrecto contamina las coordenadas 3D desde el primer frame. La validación de entrada debe ocurrir antes de buscar culpables en Optimizer.

<a id="estados-tracking"></a>

## 5.2. Máquina de estados del tracking

La revisión fijada declara estados como `NO_IMAGES_YET`, `NOT_INITIALIZED`, `OK`, `RECENTLY_LOST` y `LOST`. La existencia de `RECENTLY_LOST` expresa una idea importante: una degradación temporal no obliga inmediatamente a abandonar el mapa. El sistema puede intentar recuperarse aprovechando información reciente e inercial cuando esté disponible.

Los estados deben interpretarse como una **máquina**, no como etiquetas independientes. Para depurar conviene registrar transición, causa aproximada y número de frames permanecido en cada estado. Un sistema que alterna continuamente OK/RECENTLY_LOST puede requerir un diagnóstico distinto de uno que pasa directamente a LOST.

<a id="inicializacion-mono"></a>

## 5.3. Inicialización monocular

La inicialización monocular necesita crear una geometría consistente desde correspondencias entre vistas y resolver la ambigüedad inicial propia de monocular. La teoría de homografía, matriz fundamental/esencial y triangulación pertenece a [[OpenCV]] y [[SLAM]]. En ORB-SLAM3 interesa cómo Tracking conserva un frame inicial, busca matches y decide si existe una configuración suficientemente buena para crear el mapa.

Las degeneraciones clásicas —paralaje insuficiente, movimiento casi rotacional, escena planar dominante— no desaparecen por usar una implementación madura. Un buen dataset de pruebas debe incluir casos que inicializan y casos que deliberadamente no deberían inicializar.

<a id="inicializacion-stereo-rgbd"></a>

## 5.4. Inicialización stereo y RGB-D

Stereo y RGB-D pueden crear puntos con profundidad desde el primer frame si la calibración y las medidas son válidas. Esto simplifica la observabilidad inicial, pero introduce otros riesgos: disparidades incorrectas, profundidad inválida, baseline mal configurado o unidad de depth equivocada.

La inicialización debe verse como una construcción de estado inicial confiable, no como una formalidad. Empezar con un mapa denso de puntos malos puede ser peor que retrasar el inicio hasta tener una observación más fiable.

<a id="motion-reference"></a>

## 5.5. Motion model y tracking contra keyframe de referencia

Cuando el sistema funciona normalmente, puede predecir la pose actual a partir del movimiento reciente y buscar landmarks proyectados alrededor de posiciones esperadas. Si esa ruta no produce suficiente soporte, puede recurrir al keyframe de referencia y matching basado en BoW.

Esta cascada ilustra un patrón general: empezar por la hipótesis más informativa y barata; ampliar la búsqueda cuando falla. El orden reduce coste en movimiento suave sin renunciar a rutas de recuperación.

<a id="tracking-local-map"></a>

## 5.6. Tracking del mapa local

Después de obtener una pose provisional, Tracking actualiza el conjunto de keyframes y MapPoints locales y busca nuevas correspondencias por proyección. La pose se refina usando landmarks del vecindario relevante, no todo el mapa global.

Definir correctamente el mapa local es crucial para escalabilidad. La covisibilidad permite seleccionar keyframes conectados por observaciones comunes, proporcionando contexto geométrico sin convertir cada frame en un problema global.

<a id="relocalizacion"></a>

## 5.7. Relocalización, RECENTLY_LOST y LOST

Relocalizar significa recuperar una pose respecto a un mapa conocido después de perder el seguimiento directo. La base de keyframes aporta candidatos por apariencia; después se exige verificación geométrica. Esto evita aceptar una imagen visualmente parecida que no produzca una pose coherente.

Si no se recupera la localización, ORB-SLAM3 puede terminar creando un nuevo mapa en Atlas en vez de destruir el anterior. Esa decisión enlaza Tracking con el comportamiento multi-map estudiado más adelante.

<a id="nuevo-keyframe"></a>

## 5.8. Decisión e inserción de nuevos keyframes

Insertar un KeyFrame mejora cobertura y ofrece nueva geometría al backend, pero cuesta memoria y optimización. `NeedNewKeyFrame()` debe equilibrar calidad del tracking, tiempo desde el último keyframe, disponibilidad de Local Mapping y cantidad de puntos bien seguidos.

El threshold perfecto no existe de forma universal. Una secuencia rápida o con poca textura puede requerir comportamiento distinto de una cámara lenta en escena rica. Por eso los experimentos de segunda fase registrarán densidad temporal de keyframes junto con ATE y tiempo de CPU.

### Implementación práctica prevista — visualizador de la máquina de estados de Tracking

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. registrar cada estado de Tracking y sus transiciones en una secuencia EuRoC corta
2. anotar inliers, keyframes activos y eventos de relocalización
3. producir una línea temporal sincronizada con el vídeo
4. permitir comparar una secuencia nominal y otra degradada artificialmente

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/05_tracking_state_visualizer/`

**Recursos que deberá generar:**
- timeline de estados
- vídeo con estado/inliers superpuestos
- CSV por frame
- marcas de creación de keyframes y mapas

**Criterios de validación:**
- la instrumentación deberá reproducir la misma transición de estados en ejecuciones equivalentes
- las degradaciones artificiales deberán estar parametrizadas y registradas

<a id="localmapping"></a>

# 6. Local Mapping: creación, mantenimiento y optimización local

Local Mapping convierte keyframes aceptados por Tracking en una estructura local más consistente. Crea landmarks, elimina observaciones débiles, fusiona duplicados, ejecuta bundle adjustment local y retira keyframes redundantes. Es el componente que evita que el mapa crezca como una simple acumulación de decisiones irreversibles del frontend.

## Bibliografía y enlaces de interés

- [LocalMapping.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/LocalMapping.h) y [LocalMapping.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/LocalMapping.cc).
- [Optimizer.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Optimizer.h): optimizaciones invocadas desde mapping.
- [[SLAM]]: landmarks, BA local y selección de keyframes.

<a id="procesar-keyframe"></a>

## 6.1. Cola de keyframes y ProcessNewKeyFrame

Tracking inserta keyframes en una cola y LocalMapping los consume. `ProcessNewKeyFrame()` actualiza relaciones y observaciones necesarias para incorporar el nuevo nodo. Esta cola permite que Tracking continúe, pero también crea backpressure: si Local Mapping no alcanza el ritmo de inserción, la política de nuevos keyframes debe tenerlo en cuenta.

<a id="crear-mappoints"></a>

## 6.2. Creación y triangulación de MapPoints

Los nuevos MapPoints aparecen a partir de correspondencias geométricamente compatibles entre keyframes vecinos. La triangulación fiable exige baseline/paralaje suficientes y reproyección consistente. En stereo/RGB-D parte de la profundidad puede venir de la medida directa, pero la calidad sigue dependiendo del rango y ruido.

No se deben interpretar todos los puntos creados como landmarks definitivos. Los puntos recientes pasan por una etapa de evaluación posterior precisamente porque algunas asociaciones iniciales resultarán inestables.

<a id="mappoint-culling"></a>

## 6.3. MapPoint culling y control de calidad

El culling elimina landmarks que no obtienen suficientes observaciones o que muestran un historial pobre. Esta limpieza temprana protege a los pasos de optimización y matching: un punto malo puede proyectarse en numerosos frames y producir falsos candidatos.

La política combina edad e historial. Un punto recién creado merece una oportunidad para ser reobservado, pero no debe permanecer indefinidamente si las vistas posteriores no lo confirman.

<a id="search-neighbors"></a>

## 6.4. SearchInNeighbors, fusión y consistencia local

Cuando distintas triangulaciones representan la misma estructura física, mantener MapPoints duplicados fragmenta las observaciones. Las búsquedas entre vecinos y la fusión intentan consolidar esos landmarks. La covisibilidad define qué keyframes son relevantes para buscar duplicados sin comparar el mapa entero.

Fusionar requiere prudencia: dos puntos cercanos en 3D no son necesariamente el mismo landmark. Se combinan evidencia de descriptor, proyección, escala y observaciones.

<a id="local-ba"></a>

## 6.5. Local Bundle Adjustment

El local BA refina poses de keyframes locales y MapPoints mientras fija un conjunto de keyframes que anclan la ventana respecto al resto del mapa. La formulación matemática general se encuentra en [[SLAM]]. En el código interesa cómo se construye la ventana, qué observaciones se incluyen y cómo se descartan residuos incompatibles.

Local Mapping puede solicitar abortar la optimización cuando llega trabajo nuevo. Esta decisión favorece tiempo real: una solución óptima demasiado tarde puede ser menos útil que una mejora parcial a tiempo.

<a id="keyframe-culling"></a>

## 6.6. KeyFrame culling

Conservar todos los keyframes haría crecer el coste del backend. El culling detecta keyframes cuyas observaciones están suficientemente cubiertas por otros keyframes y puede retirarlos preservando la conectividad necesaria.

La redundancia es contextual. Un keyframe con muchas observaciones compartidas puede ser prescindible, mientras uno que conecta regiones o aporta un punto de vista raro puede ser importante incluso con menor cantidad de features.

<a id="localmapping-inercial"></a>

## 6.7. Responsabilidades adicionales en modo inercial

En configuración inercial, Local Mapping participa en la inicialización IMU y refinamientos de escala/gravedad/bias. Esto introduce dependencias temporales y requisitos de excitación de movimiento que no existen en visual puro.

El backend no puede inventar observabilidad. Si el movimiento no excita adecuadamente los grados necesarios o los timestamps son incorrectos, la optimización puede estar bien implementada y aun así producir una inicialización pobre.

### Implementación práctica prevista — observador de creación y culling de landmarks

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. registrar para cada KeyFrame cuántos MapPoints se crean, fusionan y eliminan
2. seleccionar una pequeña ventana y visualizar los landmarks por edad/estado
3. marcar cuándo se ejecuta local BA y cuándo se aborta
4. comparar una secuencia rica en textura con otra pobre

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/06_local_mapping_observer/`

**Recursos que deberá generar:**
- CSV de eventos de mapping
- nube/mapa coloreado por edad o estado
- gráfico de crecimiento de keyframes y MapPoints
- timeline de local BA

**Criterios de validación:**
- los conteos acumulados deberán cerrar con el número de entidades vivas más las eliminadas
- no deberá modificarse la política de culling durante la medición

<a id="optimizacion"></a>

# 7. Optimización no lineal y representación del problema en g2o

El backend de ORB-SLAM3 formula varios problemas de mínimos cuadrados sobre poses, landmarks y, en modo inercial, estados adicionales. `Optimizer` actúa como una capa de construcción de problemas; `G2oTypes` define tipos de vértices y aristas específicos. Estudiar esta separación permite distinguir la matemática del problema de la mecánica concreta de g2o.

## Bibliografía y enlaces de interés

- [Optimizer.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Optimizer.h) / [Optimizer.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Optimizer.cc).
- [G2oTypes.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/G2oTypes.h) / [G2oTypes.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/G2oTypes.cc).
- [g2o](https://github.com/RainerKuemmerle/g2o): framework general de optimización de grafos.
- [[SLAM]]: derivación conceptual de BA, pose graph y funciones de coste.

<a id="optimizer-familias"></a>

## 7.1. Familias de problemas resueltas por Optimizer

No todas las llamadas a Optimizer resuelven “el mismo BA”. Hay optimizaciones de pose de un solo frame con mapa fijo, BA local, BA global, optimizaciones de Essential Graph y variantes visual-inerciales. Cada una decide qué variables son libres, qué datos se consideran fijos y qué residuos se incluyen.

Una lectura eficaz empieza por escribir esa tabla de variables antes de seguir el código. Si no se sabe qué está fijo, resulta fácil interpretar mal una actualización o atribuir al optimizador información que en realidad viene de otro componente.

<a id="pose-optimization"></a>

## 7.2. Pose optimization de un frame

En pose optimization los landmarks se consideran conocidos y se refina la pose del frame para minimizar residuos de observación. Esto es más pequeño que BA y encaja en el camino temporal de Tracking. Se alternan evaluación de residuos y clasificación de outliers para evitar que correspondencias incorrectas dominen la solución.

<a id="ba-local-global"></a>

## 7.3. Bundle Adjustment local y global

El BA local optimiza una ventana conectada al keyframe actual; el global puede involucrar una parte mucho mayor del mapa. Su coste y papel son distintos. El global BA es apropiado tras ciertas correcciones grandes, pero no se puede ejecutar en cada frame.

La implementación debe mantener coherencia entre la solución de optimización y los objetos de mapa concurrentes. De ahí la necesidad de coordinar actualizaciones y, en algunos casos, invalidar o abortar trabajos si el mapa ha cambiado de forma significativa.

<a id="sim3-essential"></a>

## 7.4. Sim(3), Essential Graph y correcciones globales

En monocular, una corrección de loop puede necesitar Sim(3) para absorber error de escala acumulado. Stereo y RGB-D tienen escala métrica observable y pueden fijarla. El Essential Graph proporciona una representación más compacta de relaciones relevantes para distribuir una corrección sin ejecutar inmediatamente un BA denso sobre todas las observaciones.

La teoría de SE(3)/Sim(3) se referencia a Matrices de Transformación. Aquí debe comprobarse siempre si una optimización permite escala o la fija, porque utilizar el grupo equivocado cambia el problema físico.

<a id="g2otypes"></a>

## 7.5. G2oTypes: vértices, aristas y residuos

Un vértice representa una variable optimizable; una arista representa una medida/residuo que relaciona variables. ORB-SLAM3 añade tipos para proyección, poses y factores inerciales. La estructura exacta de cada arista determina qué jacobianos y dimensiones intervienen.

En vez de memorizar nombres, conviene leer cada tipo con cuatro preguntas: ¿cuál es el estado?, ¿cuál es la medida?, ¿qué predice el modelo?, ¿qué dimensión tiene el error? Esa plantilla permite entender tanto residuos visuales como inerciales.

<a id="robustos-outliers"></a>

## 7.6. Kernels robustos, chi-cuadrado y clasificación de outliers

Los residuos de correspondencias contienen outliers. Las funciones robustas reducen la influencia de errores grandes durante las primeras iteraciones y los umbrales basados en chi-cuadrado ayudan a clasificar observaciones incompatibles con el modelo.

Un threshold no debe copiarse sin contexto. Depende de la dimensionalidad del residuo, la escala de incertidumbre y el modelo de medida. Al modificar noise models o cámaras se debe revisar también la interpretación estadística de esos límites.

### Implementación práctica prevista — inspector de un problema de optimización

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. instrumentar una optimización pequeña y exportar tipos/conteos de vértices y aristas
2. mostrar qué variables están fijas y cuáles libres
3. registrar distribución de residuos antes y después
4. marcar observaciones clasificadas como outlier

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/07_optimizer_inspector/`

**Recursos que deberá generar:**
- grafo reducido del problema
- histograma de residuos
- tabla de variables y dimensiones
- comparación pre/post optimización

**Criterios de validación:**
- la herramienta no deberá cambiar el orden ni los parámetros de la optimización original
- el descenso de coste se interpretará junto con el número de outliers, no como única métrica

<a id="place-recognition"></a>

# 8. DBoW2, KeyFrameDatabase y reconocimiento de lugar

El reconocimiento de lugar permite proponer keyframes potencialmente relacionados aunque estén separados en el tiempo. ORB-SLAM3 utiliza un vocabulario jerárquico de descriptores binarios y una base de keyframes para recuperar candidatos. La similitud visual es solo la primera etapa: aceptar un lugar exige consistencia y verificación geométrica.

## Bibliografía y enlaces de interés

- [Gálvez-López & Tardós — Bags of Binary Words](https://doriangalvez.com/php/dl.php?dlp=GalvezTRO12.pdf): DBoW2 y reconocimiento de lugar.
- [KeyFrameDatabase.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/KeyFrameDatabase.h): índice de keyframes.
- [ORBVocabulary.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/ORBVocabulary.h): vocabulario adaptado al sistema.
- [[SLAM]]: place recognition y relocalización como conceptos generales.

<a id="vocabulario"></a>

## 8.1. Vocabulario visual y árbol de palabras

El vocabulario cuantiza descriptores ORB en palabras organizadas jerárquicamente. Una imagen o keyframe se representa por la distribución de palabras observadas. El objetivo no es describir exactamente la geometría, sino obtener una firma eficiente para recuperar candidatos visualmente similares.

La cuantización pierde información deliberadamente. Dos descriptores diferentes pueden caer en la misma palabra; por eso BoW no sustituye al matching geométrico. Su trabajo es reducir el espacio de búsqueda.

<a id="bow-feature-vector"></a>

## 8.2. BowVector y FeatureVector

BowVector resume pesos de palabras para comparar imágenes; FeatureVector mantiene agrupaciones que facilitan buscar correspondencias entre features compatibles dentro del árbol. Esta doble representación permite usar el vocabulario tanto para scoring global como para acelerar matching local entre candidatos.

<a id="keyframe-database"></a>

## 8.3. KeyFrameDatabase como índice invertido

Una base invertida permite recuperar rápidamente qué keyframes contienen determinadas palabras, en vez de comparar la consulta con todos los keyframes del Atlas. Al crecer el mapa, esta diferencia es esencial para mantener un coste razonable.

La base debe mantenerse coherente con el ciclo de vida de los keyframes y mapas. Al resetear o cambiar Atlas, las referencias obsoletas no pueden permanecer como candidatos válidos.

<a id="candidatos"></a>

## 8.4. Candidatos de loop y relocalización

Loop closure y relocalización reutilizan infraestructura de reconocimiento, pero parten de contextos distintos. En loop closing existe una pose/mapa actual y se busca una región no local compatible; en relocalización Tracking intenta recuperar una pose tras perder correspondencias directas.

La puntuación BoW debe combinarse con consistencia entre grupos/covisibilidad y filtros posteriores. Un candidato aislado con gran similitud en una escena repetitiva no es evidencia suficiente.

<a id="verificacion-lugar"></a>

## 8.5. De la similitud BoW a la verificación geométrica

Después de proponer candidatos se buscan correspondencias y se estima una transformación geométrica, típicamente con mecanismos robustos y refinamiento. Solo si existe suficiente soporte geométrico se convierte la similitud visual en una hipótesis de lugar aceptable.

Esta separación appearance→geometry es una de las ideas más importantes de ORB-SLAM. Los ejemplos futuros mostrarán deliberadamente falsos positivos BoW que se descartan por geometría.

### Implementación práctica prevista — place recognition con DBoW2 y verificación geométrica

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. cargar el vocabulario oficial y construir firmas BoW para un pequeño conjunto de keyframes
2. consultar candidatos y mostrar puntuaciones
3. realizar una verificación geométrica didáctica sobre los mejores candidatos
4. incluir una secuencia con aspecto repetitivo para producir falsos positivos

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/08_bow_place_recognition/`

**Recursos que deberá generar:**
- matriz de similitud BoW
- ranking de candidatos
- montaje visual de matches para candidato aceptado/rechazado
- tabla appearance score vs inliers geométricos

**Criterios de validación:**
- un candidato no se marcará como válido únicamente por score BoW
- el vocabulario y la revisión utilizada deberán quedar registrados

<a id="loop-merge"></a>

# 9. Loop Closing y fusión de mapas

LoopClosing desempeña dos trabajos relacionados pero distintos: detectar que el mapa activo vuelve a una región ya conocida y detectar que dos mapas de Atlas representan regiones solapadas. Ambos comienzan con reconocimiento de lugar y verificación geométrica, pero la corrección final afecta a estructuras diferentes.

## Bibliografía y enlaces de interés

- [LoopClosing.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/LoopClosing.h) / [LoopClosing.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/LoopClosing.cc).
- [ORB-SLAM3 paper](https://arxiv.org/abs/2007.11898).
- [ORBSLAM-Atlas paper](https://arxiv.org/abs/1908.11585).
- [[SLAM]]: teoría general de loop closure y pose graph.

<a id="detect-common-regions"></a>

## 9.1. Detección de regiones comunes

La revisión fijada incorpora una ruta de detección de regiones comunes que combina candidatos BoW, seguimiento de hipótesis entre keyframes y búsqueda por proyección. Mantener una hipótesis durante varias observaciones reduce la probabilidad de aceptar coincidencias espurias de un solo frame.

El nombre de una función como `NewDetectCommonRegions()` no debe interpretarse aislado. Para entender el algoritmo hay que seguir qué estado conserva entre llamadas: keyframe candidato, número de coincidencias consecutivas, Sim(3) estimada y MapPoints asociados.

<a id="loop-vs-merge"></a>

## 9.2. Diferencia entre loop closure y map merge

Un loop ocurre cuando la región común pertenece al mismo mapa activo: existe una inconsistencia acumulada dentro de una estructura que debe corregirse. Un merge conecta mapas previamente separados: hay que transformar y fusionar dos conjuntos de entidades y decidir una referencia común.

La detección de lugar puede ser similar, pero la operación topológica posterior no lo es. Confundirlas conduce a interpretar “loop detected” como sinónimo de “same place” sin considerar la pertenencia a mapas.

<a id="estimacion-sim3"></a>

## 9.3. Estimación y refinamiento de Sim(3)

La transformación entre regiones se estima a partir de correspondencias de landmarks y se refina. En monocular Sim(3) permite corregir escala relativa; en modalidades con escala observable se fija la escala cuando corresponde.

Antes de aplicar una Sim(3) hay que comprobar su dirección y el frame de cada conjunto. Un error de inversión puede producir un mapa aparentemente “explosionado” aunque la estimación numérica sea razonable.

<a id="correct-loop"></a>

## 9.4. CorrectLoop, SearchAndFuse y propagación de la corrección

Una vez verificado el loop, la corrección ajusta poses relacionadas y fusiona landmarks duplicados encontrados desde ambos lados. La corrección debe propagarse de forma consistente por el grafo y actualizar relaciones, no limitarse a mover el keyframe actual.

SearchAndFuse intenta eliminar duplicados que se vuelven evidentes después de alinear las regiones. Sin esa fase, la geometría podría superponerse visualmente pero seguir representada por dos conjuntos de MapPoints independientes.

<a id="merge-local"></a>

## 9.5. MergeLocal, welding window y unión de mapas

El merge crea una “zona de soldadura” alrededor de la región común donde se optimizan y fusionan entidades de ambos mapas. El objetivo es producir una unión local consistente antes de propagar la relación al resto.

Al depurar un merge conviene visualizar IDs de mapa antes/después, qué keyframes forman la ventana y cuántos landmarks se fusionan. Un mapa final continuo no demuestra por sí solo que la topología interna haya quedado limpia.

<a id="gba"></a>

## 9.6. Global Bundle Adjustment después de una corrección

Tras grandes correcciones puede ejecutarse un Global BA en un thread separado. Es costoso y puede quedar obsoleto si se produce otra corrección antes de terminar, por lo que existen flags e índices para coordinar su validez.

El hecho de que GBA sea asíncrono refuerza una regla: una herramienta de monitorización debe distinguir “loop detectado”, “corrección aplicada”, “GBA iniciado” y “GBA finalizado”. Son eventos distintos.

### Implementación práctica prevista — visualizador de loop closure y map merge

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. instrumentar una secuencia con al menos un loop conocido y registrar candidatos/confirmaciones
2. mostrar evolución de la Sim(3) y número de matches de proyección
3. visualizar poses antes y después de la corrección
4. si se dispone de una prueba multi-map, etiquetar entidades por mapa y mostrar la fusión

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/09_loop_merge_visualizer/`

**Recursos que deberá generar:**
- vídeo del mapa antes/durante/después
- timeline de detección y confirmación
- grafo simplificado pre/post corrección
- tabla de MapPoints fusionados

**Criterios de validación:**
- el evento visual deberá corresponder con los logs internos de loop/merge
- la evaluación numérica deberá comparar trayectoria antes y después sin cambiar parámetros entre ejecuciones

<a id="atlas"></a>

# 10. Atlas y comportamiento multi-map

Atlas permite tratar la pérdida prolongada no como destrucción del conocimiento, sino como separación temporal entre mapas. Esta arquitectura es especialmente útil en sesiones largas, cambios bruscos de escena o secuencias con tramos difíciles. El sistema puede comenzar un mapa nuevo y conservar la posibilidad de unirlo al anterior si más tarde reconoce una región común.

## Bibliografía y enlaces de interés

- [Atlas.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Atlas.h) / [Atlas.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Atlas.cc).
- [Map.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Map.h) / [Map.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Map.cc).
- [ORBSLAM-Atlas paper](https://arxiv.org/abs/1908.11585).

<a id="mapa-activo"></a>

## 10.1. Mapa activo y mapas no activos

Solo un mapa actúa como referencia principal de Tracking en cada momento, pero Atlas puede mantener otros mapas. Las herramientas de diagnóstico deben distinguir conteos globales de conteos del mapa activo y no asumir que todos los KeyFrames se encuentran en la misma referencia.

<a id="nuevo-mapa"></a>

## 10.2. Creación de un nuevo mapa tras una pérdida

Cuando no resulta fiable continuar el mapa actual, Tracking puede solicitar la creación de un nuevo mapa. La decisión protege el mapa anterior de incorporar geometría arbitraria durante una pérdida. El nuevo mapa necesita su propia inicialización y referencia.

Esta estrategia es preferible a forzar una pose sin soporte solo para mantener una trayectoria continua. La discontinuidad topológica explícita puede repararse posteriormente mediante reconocimiento y merge; una estimación falsa contaminando el mismo mapa es más difícil de detectar.

<a id="reconocimiento-mapas"></a>

## 10.3. Reconocimiento entre mapas

Los keyframes de mapas distintos pueden aparecer como candidatos de place recognition. Si la verificación geométrica confirma una región común, existe información suficiente para estimar la relación entre mapas. DBoW2 actúa así como puente entre sesiones o fragmentos antes independientes.

<a id="fusion-mapas"></a>

## 10.4. Fusión y cambio de sistema de referencia

Fusionar requiere expresar entidades en una referencia compatible, actualizar conexiones y evitar duplicados. La transformación estimada no solo alinea dos nubes: debe integrarse en la estructura de keyframes, MapPoints y grafos.

La wiki de Matrices de Transformación será la fuente canónica para composición/inversión. En los ejemplos se verificará la transformación mediante puntos de control y reproyección antes de modificar objetos persistentes.

<a id="multisesion"></a>

## 10.5. Implicaciones para sesiones largas y multi-sesión

Atlas permite razonar sobre mapas como unidades. En una aplicación multi-sesión aparecen decisiones adicionales: cuándo guardar/cargar un Atlas, cómo versionar vocabulario y configuración, y cómo evaluar un merge entre sesiones con iluminación o condiciones distintas.

No se asumirá que “persistencia” equivale a serializar cualquier estado interno sin control. Los ejemplos futuros documentarán revisión del código, vocabulario y calibración junto al artefacto de mapa.

### Implementación práctica prevista — Atlas y fusión de dos mapas controlados

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. generar o seleccionar dos fragmentos de una secuencia con región solapada
2. forzar una separación didáctica en dos mapas sin alterar la geometría de entrada
3. registrar creación, reconocimiento y merge
4. visualizar IDs y sistemas de referencia antes/después

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/10_atlas_merge_demo/`

**Recursos que deberá generar:**
- mapas coloreados por ID
- transformación estimada entre mapas
- grafo de Atlas antes/después
- tabla de entidades fusionadas

**Criterios de validación:**
- el solape transformado deberá comprobarse con error geométrico y no solo por visualización
- se conservará un log que permita reconstruir la secuencia de eventos

<a id="visual-inercial"></a>

# 11. ORB-SLAM3 visual-inercial

La IMU aporta información de movimiento a alta frecuencia, pero también introduce estados y errores propios: bias, ruido, gravedad, integración temporal y calibración extrínseca cámara–IMU. ORB-SLAM3 no trata la IMU como un simple “sensor de velocidad”; la integra en el problema de estimación y en la inicialización del sistema.

La derivación completa de preintegración e inicialización pertenece a [[SLAM]]. Esta sección se centra en cómo ORB-SLAM3 materializa esas ideas.

## Bibliografía y enlaces de interés

- [Campos et al. — *Inertial-Only Optimization for Visual-Inertial Initialization*](https://arxiv.org/abs/2003.05766).
- [ImuTypes.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/ImuTypes.h) / [ImuTypes.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/ImuTypes.cc).
- [Tracking.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Tracking.h) y [LocalMapping.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/LocalMapping.h): uso de preintegración e inicialización.
- [[SLAM]]: teoría visual-inercial canónica.

<a id="estado-inercial"></a>

## 11.1. Estado visual-inercial y variables adicionales

Además de pose, el estado necesita velocidad y bias. La gravedad y escala deben quedar consistentes con el mapa. Esto incrementa la dimensión del problema y acopla frames temporalmente mediante medidas inerciales.

Un fallo de bias puede manifestarse como deriva de pose; un error temporal puede parecer una mala calibración extrínseca. El diagnóstico debe separar estas causas mediante experimentos controlados.

<a id="imutypes"></a>

## 11.2. ImuTypes: Calib, Bias y Preintegrated

`IMU::Calib` representa parámetros de calibración relevantes; `IMU::Bias` conserva estimaciones de bias; `IMU::Preintegrated` acumula el efecto de medidas IMU entre estados de referencia junto con jacobianos/covarianzas necesarias para actualizar la estimación.

La preintegración evita re-integrar ingenuamente todas las muestras desde cero cada vez que cambia una estimación, pero necesita mecanismos para corregir el efecto de biases actualizados.

<a id="preintegracion"></a>

## 11.3. Cola de IMU y preintegración entre frames

Tracking recibe muestras IMU mediante una cola temporal y selecciona las correspondientes al intervalo entre imágenes. `PreintegrateIMU()` construye la información que enlaza el estado previo con el actual.

La validez depende de timestamps. Orden incorrecto, huecos grandes o unidades equivocadas producen un factor matemáticamente computable pero físicamente falso. Antes de ejecutar SLAM se deben validar frecuencia, monotonicidad y cobertura temporal.

<a id="inicializacion-inercial"></a>

## 11.4. Inicialización visual-inercial

La inicialización debe estimar magnitudes que no se conocen de forma fiable al arrancar, como escala/gravedad/bias según configuración. Necesita un movimiento suficientemente excitante; una cámara inmóvil o movimiento degenerado no contiene la información necesaria.

ORB-SLAM3 reparte responsabilidades entre Tracking y Local Mapping para construir el historial visual y ejecutar la inicialización/refinamientos. El paper de inicialización inercial es la referencia para la formulación; aquí se seguirá qué variables del código cambian antes y después de inicializar.

<a id="prediccion-inercial"></a>

## 11.5. Predicción de estado y optimización visual-inercial

Una vez inicializado, la IMU permite predecir el estado entre frames y aporta restricciones adicionales a optimizaciones. Esto mejora robustez durante movimientos rápidos o degradación visual, pero no elimina la necesidad de features y mapa: errores de bias y calibración se acumulan si la parte visual no corrige.

<a id="scale-refinement"></a>

## 11.6. Scale refinement y refinamientos posteriores

La escala y parámetros inerciales pueden refinarse tras acumular más movimiento. El sistema incorpora etapas posteriores porque la información disponible al inicio es limitada. Este diseño recuerda que la inicialización no produce una verdad final; produce un estado suficientemente bueno para continuar y mejorar con nuevas observaciones.

<a id="fallos-inercial"></a>

## 11.7. Sincronización temporal, excitación y fallos típicos

Los fallos visual-inerciales más costosos suelen estar fuera de la “ecuación bonita”: desfase temporal, extrínsecos invertidos, unidad de aceleración, frecuencia declarada incorrecta, ruido subestimado o movimiento insuficiente. Un pipeline serio valida estas propiedades antes de ajustar thresholds del algoritmo.

En simulación con Gazebo/ROS 2, ROS 2 se usará solo como transporte. El ejemplo deberá registrar timestamps de publicación/medida y demostrar que la percepción recibe una secuencia temporal coherente, sin convertir la hoja en un tutorial de middleware.

### Implementación práctica prevista — inspector de preintegración IMU y sincronización

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. leer una secuencia EuRoC y mostrar qué muestras IMU corresponden a cada par de frames
2. registrar duración de integración, bias y norma de incrementos preintegrados
3. inyectar de forma opcional un offset temporal controlado para visualizar su efecto
4. comparar tracking visual-inercial nominal y perturbado

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/11_imu_preintegration_inspector/`

**Recursos que deberá generar:**
- timeline cámara/IMU
- gráficas de bias
- estadísticas de muestras por intervalo
- trayectoria nominal vs offset temporal

**Criterios de validación:**
- la secuencia nominal deberá conservar timestamps originales
- cualquier perturbación se aplicará en una copia y quedará registrada explícitamente

<a id="configuracion"></a>

# 12. Configuración, modelos de cámara y parámetros

Un YAML de ORB-SLAM3 no es un archivo administrativo: define el modelo físico asumido por el estimador. Intrínsecos, distorsión, baseline, escala de profundidad, extrínsecos IMU, frecuencias y ruidos cambian las ecuaciones que el sistema considera correctas. Un error de configuración puede producir resultados plausibles pero sesgados.

## Bibliografía y enlaces de interés

- [Examples — upstream fijado](https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/Examples): configuraciones de referencia.
- [Settings.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Settings.h): lectura de configuración moderna de la revisión fijada.
- [[OpenCV]]: calibración de cámara, stereo y modelos ópticos.
- [[SLAM]]: modelos de ruido IMU y visual-inercial.

<a id="settings-yaml"></a>

## 12.1. Settings, YAML y contrato de configuración

Cada clave del YAML debe documentarse con unidad, frame y procedencia. “fx = 500” no basta: debe saberse para qué resolución/calibración y si la imagen se redimensiona antes de Tracking. Lo mismo ocurre con una matriz extrínseca: hay que declarar dirección de transformación.

La validación futura tratará el YAML como esquema: claves obligatorias por modalidad, tipos, rangos razonables y consistencia entre parámetros.

<a id="parametros-orb"></a>

## 12.2. Parámetros de ORB

Número de features, factor de escala, niveles de pirámide y thresholds FAST afectan velocidad y robustez. Aumentar features no garantiza mejorar: puede elevar coste y añadir puntos redundantes. Los parámetros se evaluarán junto con inliers, distribución espacial, keyframes y tiempo por frame.

<a id="parametros-stereo-rgbd"></a>

## 12.3. Parámetros stereo y RGB-D

Stereo necesita intrínsecos, baseline/transformación y coherencia con la rectificación esperada. RGB-D necesita factor de profundidad y registro entre color y depth. La profundidad máxima útil no debe confundirse con un límite físico universal; depende del sensor y ruido.

<a id="parametros-imu"></a>

## 12.4. Parámetros de IMU

Frecuencia, ruido, random walk y transformación cámara–IMU condicionan los factores inerciales. Los valores deben proceder de especificación/calibración y expresarse con unidades correctas. Copiar parámetros de otro sensor puede dar una confianza estadística completamente falsa aunque el programa ejecute.

<a id="recursos-externos"></a>

## 12.5. Vocabulario y recursos externos

El vocabulario ORB es parte del estado experimental: cargar otro vocabulario puede cambiar candidatos de place recognition. También lo son versión de Pangolin, Eigen, OpenCV y las versiones modificadas de g2o/DBoW2 incluidas en Thirdparty. Un experimento reproducible registra esas revisiones.

<a id="validar-config"></a>

## 12.6. Validación de configuración antes de ejecutar

Antes de lanzar una secuencia se verificarán: resolución esperada, intrínsecos positivos, distorsión con longitud correcta, timestamps monotónicos, baseline no nulo cuando corresponde, factor de depth, matriz extrínseca válida y parámetros IMU presentes solo cuando la modalidad los necesita.

La comprobación temprana transforma fallos silenciosos en mensajes accionables. Es preferible abortar por una matriz no ortonormal que “ajustar ORB” durante horas intentando compensarla.

### Implementación práctica prevista — validador de YAML y coherencia física

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. parsear configuraciones de todas las modalidades sin arrancar SLAM
2. comprobar presencia, tipo, rango y coherencia de claves
3. validar matrices de rotación/extrínsecos y documentar dirección esperada
4. emitir warnings para parámetros sospechosos y errores para inconsistencias físicas

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/12_config_validator/`

**Recursos que deberá generar:**
- informe Markdown/JSON
- tabla de parámetros con unidades
- resumen PASS/WARN/FAIL

**Criterios de validación:**
- las configuraciones oficiales usadas como referencia deberán pasar las reglas aplicables
- una batería de YAMLs deliberadamente corruptos deberá activar el diagnóstico esperado

<a id="compilacion-ejecucion"></a>

# 13. Compilación, ejemplos y datasets reproducibles

La instalación no debe mezclarse con la arquitectura, pero un sistema que no puede reproducirse tampoco puede estudiarse. Se distinguirá siempre entre **upstream fijado** y **adaptaciones necesarias para Ubuntu 24.04/C++17**. Los parches se documentarán de manera que puedan volver a aplicarse sobre una copia limpia.

## Bibliografía y enlaces de interés

- [README oficial fijado](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/README.md) y [CMakeLists.txt](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/CMakeLists.txt).
- [Repositorio auxiliar de instalación de Bharath5673](https://github.com/bharath5673/ORB-SLAM3): referencia secundaria, no fuente canónica del algoritmo.
- [EuRoC MAV Dataset](https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets).
- [TUM-VI Dataset](https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset).

<a id="dependencias"></a>

## 13.1. Dependencias y Thirdparty

ORB-SLAM3 depende de OpenCV, Eigen, Pangolin y componentes integrados como DBoW2/g2o. Antes de actualizar una dependencia hay que identificar si upstream espera una API concreta o lleva modificaciones locales. Sustituir Thirdparty por paquetes del sistema sin comparar cambios puede alterar el comportamiento.

<a id="build-ubuntu"></a>

## 13.2. Compilación reproducible en Ubuntu

La segunda fase creará un bootstrap para Ubuntu 24.04 que descargue la revisión fijada, aplique parches mínimos y genere un informe de versiones. No se modificará upstream manualmente sin dejar diff. El objetivo es que una máquina limpia pueda repetir el proceso.

La compilación se tratará como parte del experimento: compilador, flags, OpenCV, Eigen, Pangolin y commit quedarán registrados. C++17 será el estándar de los ejemplos didácticos, aunque el código upstream fijado tenga requisitos históricos distintos.

<a id="euroc"></a>

## 13.3. EuRoC MAV

EuRoC ofrece cámaras stereo e IMU con ground truth y es una referencia natural para probar monocular/stereo con o sin inercial. Los datasets grandes no se subirán al repositorio; habrá scripts de descarga/verificación y rutas configurables.

Una prueba reproducible debe especificar secuencia exacta, modalidad, YAML, vocabulario, seed si aplica y comando de ejecución.

<a id="tumvi"></a>

## 13.4. TUM-VI

TUM-VI aporta secuencias visual-inerciales con cámaras fisheye y escenarios de distinta escala. Resulta útil para estudiar modelos de cámara y robustez VI. La comparación con EuRoC permite evitar conclusiones basadas en un único sensor/entorno.

<a id="camaras-reales"></a>

## 13.5. RGB-D y cámaras reales

Los ejemplos con cámara real requerirán calibración propia y comprobación temporal. No se copiará un YAML de ejemplo cambiando solo resolución. Para RGB-D se verificará registro color-depth; para stereo, rectificación y baseline; para IMU, extrínsecos y timestamps.

Gazebo puede proporcionar un escenario reproducible para probar el pipeline, usando ROS 2 solo como transporte si resulta práctico. La explicación seguirá centrada en qué observa ORB-SLAM3 y cómo se valida esa observación.

<a id="salidas-trayectoria"></a>

## 13.6. Salidas de trayectoria y artefactos de ejecución

System ofrece formatos de trayectoria asociados a datasets como TUM, EuRoC y KITTI. Guardar una trayectoria exige conocer si representa cámara o keyframes, convención de pose y escala. El archivo de resultados deberá acompañarse de metadatos de ejecución para no convertirse en una lista de números sin procedencia.

### Implementación práctica prevista — bootstrap reproducible y runner de datasets

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. descargar/clonar upstream en el commit fijado
2. comprobar e instalar/documentar dependencias sin copiar datasets al repo
3. aplicar parches versionados para Ubuntu 24.04 cuando sean necesarios
4. ejecutar una secuencia EuRoC corta y guardar comando/configuración/resultados

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/13_reproducible_build_runner/`

**Recursos que deberá generar:**
- manifest de versiones
- log de compilación
- archivo de trayectoria
- README reproducible del experimento

**Criterios de validación:**
- el bootstrap deberá poder empezar desde un checkout limpio
- el hash upstream después de aplicar patches conocidos deberá quedar verificable
- ningún dataset grande deberá añadirse accidentalmente a Git

<a id="extender-depurar"></a>

# 14. Extender, instrumentar y depurar ORB-SLAM3

Modificar un sistema concurrente de SLAM sin metodología puede introducir regresiones invisibles. La regla del repositorio didáctico será realizar cambios pequeños, trazables y comparables contra upstream. La instrumentación debe ser separable del cambio algorítmico para saber si una mejora aparente proviene del algoritmo o del entorno de medición.

## Bibliografía y enlaces de interés

- [Repositorio oficial fijado](https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4).
- [C++ — Wiki de Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): threads, mutex, RAII, profiling y CMake.
- [[SLAM]]: criterios de evaluación antes de aceptar cambios de estimación.

<a id="instrumentacion"></a>

## 14.1. Instrumentación sin alterar el algoritmo

Antes de modificar una decisión se mide el baseline. Logs estructurados, timers y contadores deben poder desactivarse y no introducir I/O pesado en el camino crítico. Una técnica útil es almacenar eventos ligeros y volcarlos después.

Cada métrica necesita semántica: “nMatches=80” debe indicar en qué etapa, antes o después de outlier rejection, y respecto a qué conjunto de candidatos.

<a id="modificar-frontend"></a>

## 14.2. Modificar el frontend de features

Cambiar ORB implica revisar dependencias descendentes: tipo de descriptor, matching, vocabulario y thresholds. Una prueba A/B debe conservar dataset, calibración y backend antes de atribuir cambios a la feature.

Si se estudia otro detector/descripor, se hará como rama experimental o adaptador claramente separado. No se convertirá la wiki en una explicación general de features; esa teoría permanece en OpenCV.

<a id="modificar-optimizacion"></a>

## 14.3. Modificar optimización y criterios de outlier

Cambiar un kernel o threshold puede aumentar inliers a costa de aceptar errores. Toda modificación debe registrar distribución de residuos, ATE/RPE y estabilidad de tracking. Además debe mantenerse la correspondencia entre modelo de ruido y umbral estadístico.

<a id="nuevos-sensores"></a>

## 14.4. Añadir fuentes de datos o sensores

Una fuente nueva debe satisfacer el contrato temporal y geométrico existente. La capa de adquisición convierte sus mensajes/archivos en imágenes, profundidad e IMU con timestamps; el núcleo no debería depender de detalles del middleware.

Para Gazebo+ROS 2, un nodo adaptador puede existir en ejemplos, pero la explicación documentará frames, frecuencia, latencia y calibración, no publishers/subscribers.

<a id="depurar-concurrencia"></a>

## 14.5. Concurrencia, deadlocks y rendimiento

Los síntomas de concurrencia incluyen freezes no deterministas, uso de CPU inesperado y estado incompleto al cerrar. Se deben registrar threads y locks relevantes, usar sanitizers cuando sea posible y evitar depurar solo con `printf` dentro de secciones críticas.

El rendimiento se mide por componentes: extracción ORB, tracking, local mapping, loop detection, optimización. FPS promedio puede ocultar picos de latencia que son los que rompen tiempo real.

<a id="parches-reproducibles"></a>

## 14.6. Parches reproducibles y comparación con upstream

Cada cambio didáctico importante tendrá un patch o commit pequeño sobre la revisión fijada. El README describirá objetivo, archivos tocados, métrica y cómo revertirlo. Nunca se copiará el árbol completo de ORB-SLAM3 al repositorio como si fuese código propio.

### Implementación práctica prevista — generador de informe de instrumentación y patches

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. aplicar una instrumentación mínima sobre upstream limpio mediante patch
2. compilar y ejecutar baseline e instrumentado
3. comparar trayectoria y tiempos
4. generar automáticamente un informe con commit base, patch y diferencias

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/14_instrumentation_patch_workflow/`

**Recursos que deberá generar:**
- patch reproducible
- manifest de build
- tabla baseline/instrumentado
- gráficas de latencia

**Criterios de validación:**
- la trayectoria instrumentada deberá permanecer dentro de una tolerancia definida frente al baseline
- el patch deberá aplicar limpiamente sobre el commit fijado

<a id="recorrido-codigo"></a>

# 15. Recorrido recomendado por el código fuente

Leer ORB-SLAM3 alfabéticamente es ineficiente. Los archivos contienen detalles de muchas etapas y referencias cruzadas; conviene seguir el flujo de datos y posponer subsistemas hasta tener una pregunta concreta. Esta sección propone un recorrido que construye un mapa mental progresivo.

## Bibliografía y enlaces de interés

- [include/](https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include) y [src/](https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src) en la revisión fijada.
- [Paper ORB-SLAM3](https://arxiv.org/abs/2007.11898): úsalo en paralelo para relacionar componentes con objetivos algorítmicos.

<a id="ruta-system-tracking"></a>

## 15.1. System → Tracking: la ruta de entrada

Primero se lee System para conocer objetos y API, después la función Track* de la modalidad elegida y finalmente `Tracking::Track()`. No es necesario entender cada rama en la primera pasada; basta marcar estados y llamadas principales.

Un ejercicio útil es dibujar un sequence diagram para un frame nominal en estado OK y otro para un frame que termina en relocalización.

<a id="ruta-datos"></a>

## 15.2. Frame → KeyFrame → MapPoint → Map

Después se estudian las estructuras que aparecen en Tracking. Esto convierte punteros y contenedores en entidades con significado. Se anotan quién crea cada objeto, quién puede marcarlo bad, qué relaciones mantiene y qué mutex protege modificaciones relevantes.

<a id="ruta-local-optimizer"></a>

## 15.3. LocalMapping → Optimizer

Con las entidades claras se sigue la inserción de un nuevo KeyFrame: procesamiento, nuevos puntos, culling, búsqueda en vecinos, BA local y keyframe culling. Solo entonces se baja a Optimizer para entender cómo la matemática se convierte en un grafo de optimización.

<a id="ruta-loop"></a>

## 15.4. DBoW2 → KeyFrameDatabase → LoopClosing

El siguiente recorrido parte del descriptor ORB de un KeyFrame, sigue su representación BoW y la consulta de candidatos, y termina en la verificación/corrección de LoopClosing. Esto separa claramente retrieval de geometric verification.

<a id="ruta-atlas-imu"></a>

## 15.5. Atlas e IMU

Atlas se estudia después de conocer Map; IMU después de dominar Tracking/LocalMapping visual. Hacerlo al revés añade estados y transformaciones antes de disponer del esqueleto conceptual necesario.

<a id="mapa-mental-codigo"></a>

## 15.6. Construir un mapa mental del proyecto

El resultado final del recorrido no debería ser memorizar funciones, sino responder preguntas: ¿dónde entra una imagen?, ¿quién decide un KeyFrame?, ¿quién crea MapPoints?, ¿qué desencadena relocalización?, ¿dónde se optimiza una pose?, ¿cómo se detecta un loop?, ¿quién crea un mapa nuevo?, ¿dónde se integra IMU?

Cuando esas respuestas son claras, navegar a una función concreta se vuelve una consulta local y no una exploración a ciegas.

### Implementación práctica prevista — generador de mapa de navegación del código

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. mantener una lista curada de clases y funciones importantes de esta hoja
2. verificar automáticamente que existen en el commit fijado
3. generar un grafo de relaciones didáctico y enlaces permanentes a GitHub
4. producir recorridos separados para tracking, mapping, loop y visual-inercial

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/utils/source_map_generator/`

**Recursos que deberá generar:**
- grafo DOT/Mermaid
- índice HTML/Markdown de enlaces fijados
- informe de símbolos faltantes si cambia la revisión

**Criterios de validación:**
- todos los enlaces deberán incluir el commit fijado
- la herramienta no intentará inferir arquitectura completa solo por includes; las relaciones semánticas serán curadas

<a id="evaluacion"></a>

# 16. Evaluación, diagnóstico y criterios de aceptación

Una ejecución con un mapa “bonito” no demuestra precisión, y una trayectoria con ATE bajo no demuestra que el sistema sea robusto a pérdidas, loops o cambios de modalidad. La evaluación combinará métricas geométricas, estados internos, coste temporal y reproducibilidad.

## Bibliografía y enlaces de interés

- [[SLAM]]: fuente canónica para ATE, RPE, alineamiento y criterios de evaluación de SLAM.
- [evo](https://github.com/MichaelGrupp/evo): herramienta habitual para evaluar trayectorias TUM/KITTI/EuRoC.
- [EuRoC](https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets) y [TUM-VI](https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset): ground truth y secuencias de referencia.

<a id="estadisticas"></a>

## 16.1. Estados, inliers y estadísticas internas

Se registrarán estados de Tracking, número de inliers, keyframes, MapPoints, loops/merges y tiempos por etapa. Estas métricas explican por qué una trayectoria se degrada. Por ejemplo, un pico de error precedido por caída de inliers y RECENTLY_LOST tiene una interpretación distinta de un salto justo después de una corrección de loop.

<a id="formatos-trayectoria"></a>

## 16.2. Formatos de trayectoria y consistencia de frames

Antes de evaluar se debe saber qué frame y convención contiene el archivo, qué timestamps utiliza y si la pose es camera-to-world o world-to-camera. Convertir sin documentar puede producir una gráfica aparentemente razonable pero invertida.

La herramienta de evaluación guardará el transform de alineamiento utilizado, no solo la métrica final.

<a id="ate-rpe"></a>

## 16.3. ATE, RPE y alineamiento con ground truth

ATE resume error global de trayectoria después del alineamiento definido; RPE observa error relativo sobre intervalos y ayuda a caracterizar deriva local. La derivación y variantes se explican en [[SLAM]], evitando duplicidad.

Para monocular se debe decidir explícitamente si el alineamiento permite escala. Para stereo/VI métrico, permitir Sim(3) sin justificar puede ocultar un fallo de escala que precisamente se desea medir.

<a id="evaluacion-modalidad"></a>

## 16.4. Evaluación según modalidad de sensor

Cada modalidad exige preguntas adicionales. Monocular: estabilidad de escala relativa y fallos de inicialización. Stereo/RGB-D: sensibilidad a profundidad/calibración. VI: tiempo de inicialización, bias, escala, sincronización y recuperación visual-inercial. Una única tabla de ATE no cubre estas propiedades.

<a id="reproducibilidad"></a>

## 16.5. Reproducibilidad experimental

Cada resultado deberá registrar: commit upstream, patches, compilador, dependencias, dataset/secuencia, configuración, vocabulario, comando, hardware y timestamp del experimento. Los datasets grandes se descargan externamente; el repositorio almacena scripts y checksums cuando sea posible.

<a id="criterios-aceptacion"></a>

## 16.6. Qué significa que ORB-SLAM3 funciona correctamente

Un criterio de aceptación completo puede incluir: inicializa en secuencias válidas, no inicializa de forma espuria en casos degenerados, mantiene tracking con porcentaje esperado, recupera tras degradaciones previstas, detecta loops conocidos sin falsos positivos importantes, conserva escala cuando debe, termina threads de forma limpia y cumple presupuesto temporal.

El objetivo de la segunda fase no será perseguir un número “bonito”, sino construir pruebas que detecten regresiones cuando cambiemos una pieza del sistema.

### Implementación práctica prevista — runner de evaluación y diagnóstico

> Esta implementación se realizará en la **segunda pasada**. En esta fase se define qué debe demostrar el ejemplo, qué entradas necesitará, qué resultados tendrá que producir y cómo se comprobará que es correcto. El programa definitivo será **C++17**; ORB-SLAM3 no tendrá una implementación paralela en Python.

El ejemplo deberá:
1. ejecutar una matriz pequeña de secuencias/modalidades con configuraciones versionadas
2. capturar trayectoria y logs internos
3. invocar una herramienta de evaluación externa de forma reproducible
4. combinar ATE/RPE con estados, inliers, loops y tiempos
5. generar un informe autocontenido por experimento

**Implementación prevista:**

- C++17 + CMake. Se enlazará con las dependencias estrictamente necesarias y se evitará copiar el código completo de ORB-SLAM3 al repositorio didáctico.

**Ruta propuesta para la segunda pasada:**

- `ORB-SLAM3/examples/16_evaluation_runner/`

**Recursos que deberá generar:**
- tabla de métricas
- trayectorias alineadas
- timeline de estados/inliers
- resumen de tiempos
- manifest completo de reproducción

**Criterios de validación:**
- el alineamiento deberá declararse explícitamente y ser adecuado a la modalidad
- el runner deberá distinguir fallo de ejecución de resultado geométricamente malo
- repetir el experimento con los mismos artefactos deberá producir resultados compatibles dentro de la variabilidad esperada

---

## 🧾 Resumen de la hoja

ORB-SLAM3 puede entenderse como una cadena de capas que cooperan:

```text
sensor
→ System
→ Tracking + ORB
→ Frame / pose provisional
→ mapa local
→ KeyFrame
→ Local Mapping + BA local
→ DBoW2 / KeyFrameDatabase
→ Loop Closing o Map Merge
→ Atlas
→ optimización global
```

En modo visual-inercial, la IMU añade preintegración, bias, velocidad, gravedad y etapas de inicialización/refinamiento que atraviesan Tracking, Local Mapping y Optimizer. La arquitectura multi-map evita convertir una pérdida prolongada en destrucción inmediata del conocimiento y permite fusionar mapas cuando el reconocimiento de lugar confirma una región común.

La idea de estudio más importante es mantener separadas tres preguntas: **qué problema general de SLAM se resuelve**, **qué estrategia concreta elige ORB-SLAM3** y **qué clases/threads implementan esa estrategia**. La primera pertenece a [[SLAM]], la segunda y tercera a esta hoja.

> **Siguiente lectura recomendada:** vuelve a [[SLAM]] cuando necesites profundizar en la teoría general de optimización o evaluación, y consulta [[OpenCV]] para la geometría de cámara/ORB. Para reconstrucción densa y tratamiento de los mapas 3D, continúa con [[Open3D]].

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)
