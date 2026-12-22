# 🧭 SLAM visual con ORB-SLAM3 — Fundamentos y arquitectura

> Esta hoja introduce el problema, qué estado mantiene ORB-SLAM3 y cómo se ve la frontera entre su biblioteca y ROS 2. La parte práctica prevista usa Gazebo Harmonic; la adaptación todavía no se ha implementado.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio → avanzado |
| Requisitos | Cámara, calibración, keypoints y estéreo de [Visión 2D](Vision-2D-y-reconstruccion-geometrica); marcos y transformaciones de [Nubes de Puntos](Nubes-de-puntos-con-Open3D) |
| Resultado | Explicar pose, deriva, mapa disperso, tracking, keyframes y el papel de ROS 2/RViz2 |
| Entorno previsto | Ubuntu 24.04, ROS 2 Jazzy y Gazebo Sim 8.15.0 Harmonic; el bridge `ros_gz` aún no está compilado en la instalación local |

## 🧭 Antes de leer

Una cámara no observa directamente su posición: registra intensidades y el sistema estima movimiento a partir de cambios en la imagen. Conviene conocer calibración, características y geometría estéreo de Visión 2D. Para comprender un mapa de puntos y compararlo con la salida de RViz2, sirven los marcos rígidos y la representación de Nubes de Puntos.

El tema no implementa SLAM desde cero. Distingue el problema general de la solución concreta de ORB-SLAM3, y esa solución de lo que hace el wrapper ROS 2. El mundo, el dron y el movimiento de referencia del proyecto [Mapeado-con-Drones](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones) se consultarán solo para adaptar las piezas necesarias. La ground truth del simulador se mantendrá separada de las entradas de ORB-SLAM3.

## 📑 Índice maestro del tema

- [1. El problema de SLAM visual](#1-el-problema-de-slam-visual)

  - [1.1. Odometría visual, mapa y deriva](#11-odometria-visual-mapa-y-deriva)

  - [1.2. Sensores, escala y observabilidad](#12-sensores-escala-y-observabilidad)

- [2. Qué hace ORB-SLAM3](#2-que-hace-orb-slam3)

  - [2.1. Cadena de procesamiento](#21-cadena-de-procesamiento)

  - [2.2. Características ORB y tracking](#22-caracteristicas-orb-y-tracking)

  - [2.3. Keyframes, MapPoints y mapa disperso](#23-keyframes-mappoints-y-mapa-disperso)

  - [2.4. Relocalización, cierre de bucle y Atlas](#24-relocalizacion-cierre-de-bucle-y-atlas)

- [3. Integración con ROS 2](#3-integracion-con-ros-2)

  - [3.1. Wrapper, nodos y flujo de datos](#31-wrapper-nodos-y-flujo-de-datos)

  - [3.2. Visualización en RViz2 y GUI de ORB-SLAM3](#32-visualizacion-en-rviz2-y-gui-de-orb-slam3)

- [4. Laboratorio en Gazebo Harmonic](ORB-SLAM3-ROS2-Gazebo-Harmonic#4-laboratorio-en-gazebo-harmonic)

  - [4.1. Dron, casa y trayectoria de referencia](ORB-SLAM3-ROS2-Gazebo-Harmonic#41-dron-casa-y-trayectoria-de-referencia)

  - [4.2. Cámaras, IMU y sincronización simuladas](ORB-SLAM3-ROS2-Gazebo-Harmonic#42-camaras-imu-y-sincronizacion-simuladas)

- [5. Pruebas por modalidad](ORB-SLAM3-ROS2-Gazebo-Harmonic#5-pruebas-por-modalidad)

  - [5.1. Monocular](ORB-SLAM3-ROS2-Gazebo-Harmonic#51-monocular)

  - [5.2. Estéreo](ORB-SLAM3-ROS2-Gazebo-Harmonic#52-estereo)

  - [5.3. RGB-D](ORB-SLAM3-ROS2-Gazebo-Harmonic#53-rgb-d)

  - [5.4. Visual-inercial](ORB-SLAM3-ROS2-Gazebo-Harmonic#54-visual-inercial)

- [6. Calibración y diagnóstico](ORB-SLAM3-evaluacion-y-trabajo-final#6-calibracion-y-diagnostico)

  - [6.1. Parámetros y calibración por modalidad](ORB-SLAM3-evaluacion-y-trabajo-final#61-parametros-y-calibracion-por-modalidad)

  - [6.2. Fallos visuales y sensoriales controlados](ORB-SLAM3-evaluacion-y-trabajo-final#62-fallos-visuales-y-sensoriales-controlados)

- [7. Evaluación de trayectoria y mapa](ORB-SLAM3-evaluacion-y-trabajo-final#7-evaluacion-de-trayectoria-y-mapa)

  - [7.1. Marcos y archivos de trayectoria](ORB-SLAM3-evaluacion-y-trabajo-final#71-marcos-y-archivos-de-trayectoria)

  - [7.2. Alineamiento, ATE y RPE](ORB-SLAM3-evaluacion-y-trabajo-final#72-alineamiento-ate-y-rpe)

  - [7.3. Tracking y mapa disperso](ORB-SLAM3-evaluacion-y-trabajo-final#73-tracking-y-mapa-disperso)

- [8. Trabajo Final](ORB-SLAM3-evaluacion-y-trabajo-final#8-trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["Problema: pose, mapa y deriva"] --> B["ORB-SLAM3: tracking y mapa"]
    C["Sensores y calibración"] --> B
    B --> D["Wrapper ROS 2 y visualización"]
    D --> E["Pruebas en Gazebo"]
    E --> F["Diagnóstico y evaluación"]
    click A "#1-el-problema-de-slam-visual" "Ir a fundamentos"
    click B "#2-que-hace-orb-slam3" "Ir a arquitectura"
    click D "#3-integracion-con-ros-2" "Ir a integración"
    click E "ORB-SLAM3-ROS2-Gazebo-Harmonic#4-laboratorio-en-gazebo-harmonic" "Ir al laboratorio"
    click F "ORB-SLAM3-evaluacion-y-trabajo-final#7-evaluacion-de-trayectoria-y-mapa" "Ir a evaluación"
```

## 1. El problema de SLAM visual

¿Cómo se estima el movimiento de una cámara y se usa una representación del entorno para corregir errores? Primero se distingue odometría de SLAM; después se comparan las restricciones que ofrecen las modalidades de sensor.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["1.1 Odometría, mapa y deriva"] --> B["1.2 Sensores, escala y observabilidad"]
    click A "#11-odometria-visual-mapa-y-deriva" "Pose, mapa y error acumulado"
    click B "#12-sensores-escala-y-observabilidad" "Qué mide cada modalidad"
```

### 1.1. Odometría visual, mapa y deriva

La **pose** describe posición y orientación en un marco de coordenadas. La odometría visual estima cambios de pose entre imágenes, usando la apariencia de la escena y correspondencias entre observaciones. Esos cambios se componen a lo largo del tiempo; pequeños errores de posición y orientación pueden acumularse como **deriva**.

SLAM conserva una representación del entorno y relaciona observaciones actuales con anteriores. Si el sistema reconoce una zona ya visitada y verifica que las observaciones son geométricamente coherentes, puede añadir restricciones que mejoran la consistencia global. Esto no garantiza trayectoria perfecta: una revisita puede no detectarse, una asociación puede ser falsa o la incertidumbre puede seguir creciendo.

Un mapa de SLAM basado en características suele ser **disperso**: keyframes, landmarks y relaciones de observación. No es automáticamente una nube densa ni una malla. La posición de un landmark solo tiene significado junto al marco, escala y estado del mapa donde se expresa.

#### Escala monocular

Con una cámara monocular y sin otra referencia, la geometría reconstruida normalmente queda determinada solo hasta una escala global. Por ejemplo, duplicar todas las distancias de la reconstrucción monocular puede producir las mismas proyecciones ideales. Una baseline estéreo calibrada o una profundidad registrada aporta una referencia métrica; una IMU puede ayudar a observar escala bajo movimiento y calibración adecuados, pero no la garantiza en todo movimiento.

![Esquema conceptual de deriva en odometría visual y de restricciones entre keyframes y landmarks en SLAM](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/1_deriva_y_correccion_slam.svg)

El esquema separa el error acumulado de la odometría incremental de las relaciones de observación que un mapa de SLAM puede mantener. La trayectoria corregida es ilustrativa: una revisita solo ayuda si se reconoce y verifica, y no implica que toda ejecución de ORB-SLAM3 cierre un bucle.

La trayectoria de Gazebo podrá servir de ground truth para evaluar una corrida. Se conservará separada de la entrada visual e inercial. Así se podrá comparar la estimación sin que el algoritmo reciba la respuesta que se quiere medir.

**TODO — Prueba Gazebo:** recorrer una ruta en la casa y mostrar en RViz2 la estimación y la referencia del simulador como series identificadas por separado. Su objetivo será observar deriva y diferencias de marco, no demostrar que ORB-SLAM3 siempre cierra un bucle.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar SLAM a cualquier trayectoria visual | Comprobar si mantiene mapa/estado y puede reutilizar observaciones previas. |
| Esperar escala métrica monocular sin ancla | Identificar de dónde procede la escala y qué alineamiento permite la evaluación. |
| Confundir MapPoints con nube densa | Revisar qué representa cada punto y qué observaciones/keyframes lo sostienen. |

#### 💡 Resumen

- Odometría visual estima movimiento incremental y puede acumular deriva.
- SLAM mantiene mapa y relaciones con observaciones previas; correcciones dependen de evidencia válida.
- Monocular no determina escala métrica global por sí solo.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Keypoints y correspondencias](Vision-2D-geometria-y-caracteristicas#6-caracteristicas-locales-y-correspondencias) | Base visual para asociar observaciones de distintos cuadros. |
| [Marcos y transformaciones](Nubes-de-puntos-con-Open3D) | Permite interpretar en qué sistema se expresan pose y mapa. |
| [Alineamiento y métricas](ORB-SLAM3-evaluacion-y-trabajo-final#72-alineamiento-ate-y-rpe) | Compara estimación con ground truth según modalidad. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Sistema visual, visual-inercial y multi-map basado en features. |
| [ORB-SLAM, artículo](https://arxiv.org/abs/1502.00956) | Tracking, mapas basados en keyframes y reconocimiento visual en SLAM. |

<a id="1-2-modos-de-sensor-y-observabilidad"></a>
### 1.2. Sensores, escala y observabilidad

Las modalidades determinan qué mediciones recibe el estimador. En la biblioteca ORB-SLAM3, `System::eSensor` enumera `MONOCULAR`, `STEREO`, `RGBD`, `IMU_MONOCULAR`, `IMU_STEREO` e `IMU_RGBD`. Que exista una modalidad en la API no significa que un wrapper ROS 2 concreto tenga un nodo o launch para ella.

| Modalidad | Mediciones visuales/de sensor | Información útil | Condición importante |
|---|---|---|---|
| Monocular | Una imagen por instante | Cambios de apariencia y movimiento | Escala global ambigua sin información adicional |
| Estéreo | Par de imágenes | Disparidad y profundidad condicionadas por baseline | Sincronización, rectificación y calibración |
| RGB-D | Imagen de color y profundidad | Profundidad asociada a píxeles | Profundidad registrada al color y unidades correctas |
| Visual-inercial | Una de las entradas visuales anteriores e IMU | Rotación/aceleración de alta frecuencia junto a evidencia visual | Extrínsecos, sesgos, escalas y tiempos coherentes |

Una IMU informa aceleración específica y velocidad angular, no una trayectoria absoluta. Integrar sus mediciones acumula error de bias; la visión ayuda a acotarlo. La ganancia depende del movimiento y de la calidad temporal/espacial de las calibraciones.

Los requisitos de entrada de la API son concretos: `TrackStereo` espera imágenes sincronizadas y rectificadas; `TrackRGBD` espera depth registrado al RGB y expresado como `CV_32F`; `TrackMonocular` puede recibir mediciones IMU cuando el sistema se configura en modo visual-inercial. Estos requisitos describen la biblioteca; el wrapper debe además convertir y sincronizar mensajes ROS correctamente.

**TODO — Figura SVG:** comparar las líneas temporales de mono, estéreo, RGB-D e IMU y marcar qué medición llega en cada instante. Servirá para anticipar la ambigüedad de escala y la necesidad de sincronización.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que dos cámaras crean profundidad válida automáticamente | Confirmar calibración, rectificación, sincronía y baseline. |
| Entregar depth no alineado a color | Comprobar correspondencia de píxeles, marco y unidades. |
| Afirmar que “ORB-SLAM3 soporta X” implica que el wrapper también | Separar biblioteca, ejemplos upstream y nodos realmente presentes en el wrapper fijado. |

#### 💡 Resumen

- Sensor y calibración forman juntos la entrada efectiva.
- Estéreo/RGB-D aportan restricciones de profundidad; IMU aporta movimiento de alta frecuencia con incertidumbre propia.
- La API y el wrapper tienen capacidades distintas y se deben verificar por separado.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración estéreo y rectificación](Vision-2D-movimiento-y-estereo#8-geometria-multivista-estereo-y-profundidad) | Explica la geometría que permite usar disparidad. |
| [Cámaras e IMU en Gazebo](ORB-SLAM3-ROS2-Gazebo-Harmonic#42-camaras-imu-y-sincronizacion-simuladas) | Convertirá cada modalidad en streams comprobables. |
| [Configuración por modalidad](ORB-SLAM3-evaluacion-y-trabajo-final#61-parametros-y-calibracion-por-modalidad) | Relaciona mediciones con los parámetros requeridos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [API `System.h` de ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Enumeración de modos y contratos de `TrackStereo`, `TrackRGBD` y `TrackMonocular`. |
| [README oficial de ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/README.md) | Ejemplos y configuraciones de sensor documentadas por upstream. |

## 2. Qué hace ORB-SLAM3

ORB-SLAM3 es una implementación concreta de SLAM visual, visual-inercial y multi-map. La siguiente estructura separa el flujo principal, las observaciones visuales, el mapa y la recuperación.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["2.1 Cadena de procesamiento"] --> B["2.2 ORB y tracking"]
    B --> C["2.3 Keyframes y MapPoints"]
    C --> D["2.4 Relocalización, loop y Atlas"]
    D --> B
    click A "#21-cadena-de-procesamiento" "Entrada y componentes"
    click B "#22-caracteristicas-orb-y-tracking" "Observaciones y pose"
    click C "#23-keyframes-mappoints-y-mapa-disperso" "Estado persistente del mapa"
    click D "#24-relocalizacion-cierre-de-bucle-y-atlas" "Recuperación y mapas"
```

### 2.1. Cadena de procesamiento

La clase `System` recibe el vocabulario, la configuración, el modo de sensor y la opción de visualización. Para cada medición, el cliente llama a `TrackMonocular`, `TrackStereo` o `TrackRGBD`; los métodos pueden devolver pose vacía si no hay tracking válido. Con una modalidad inercial se pasan también muestras IMU asociadas a la ventana temporal pertinente.

La llamada de tracking no equivale a todo el sistema. ORB-SLAM3 crea componentes para tracking, mapeado local, cierre de bucle y visualización. Estos componentes comparten y actualizan estructuras del mapa; por eso una pose visualizada puede cambiar después de una optimización global. El wrapper es una capa externa que entrega las medidas y decide qué estados/salidas ROS publica.

```text
sensores → wrapper → System/Tracking → pose y estado visual
                                  ↘ Local Mapping → keyframes/MapPoints
                                  ↘ Loop Closing → restricciones/corrección
```

Este esquema resume responsabilidades, no el orden exacto de cada thread. Las decisiones concretas dependen del modo, inicialización, estado de tracking y versión del código.

**TODO — Diagrama:** separar biblioteca ORB-SLAM3, wrapper, tópicos ROS y visualizadores; permitirá localizar qué proceso calcula, transporta y presenta cada salida.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar `Track*` como API de todo el pipeline | Identificar también los módulos concurrentes y el estado del mapa. |
| Usar siempre el valor de pose como válido | Comprobar el resultado/estado de tracking antes de publicarlo o evaluarlo. |
| Atribuir salidas ROS a la biblioteca | Seguir cada mensaje hasta el wrapper que lo publica. |

#### 💡 Resumen

- `System` configura y coordina componentes; las llamadas `Track*` consumen mediciones.
- Tracking, mapeado, cierre y visualización tienen responsabilidades relacionadas pero distintas.
- El wrapper define la frontera con ROS 2.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Wrapper ROS 2](SLAM-visual-con-ORB-SLAM3#31-wrapper-nodos-y-flujo-de-datos) | Explica cómo llegan los mensajes a las llamadas de ORB-SLAM3. |
| [Keyframes y MapPoints](#23-keyframes-mappoints-y-mapa-disperso) | Describe el mapa que alimentan los componentes. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [API `System.h`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Constructor, entradas, modos y ciclos de vida del sistema. |
| [Artículo ORB-SLAM3](https://arxiv.org/abs/2007.11898) | Arquitectura del sistema visual-inercial y multi-map. |

<a id="2-1-tracking-y-caracteristicas-orb"></a>
### 2.2. Características ORB y tracking

ORB detecta puntos de interés y describe su vecindad mediante bits. Una pirámide de escalas permite tratar cambios de tamaño; la orientación ayuda a describir puntos bajo rotación. La selección distribuida espacialmente evita concentrar todos los puntos en una sola zona, aunque una escena lisa o borrosa puede seguir aportando poca evidencia.

En cada cuadro, tracking extrae características, establece asociaciones y estima una pose compatible con el mapa y el movimiento esperado. Los descriptores permiten proponer asociaciones; la geometría y optimización ayudan a validar cuáles son consistentes. El número bruto de keypoints no equivale al número de inliers ni a la calidad de pose.

Un keypoint es una observación 2D en una imagen. Puede asociarse a un MapPoint, pero no es por sí mismo una coordenada 3D. Si hay muy pocas correspondencias válidas o el movimiento es difícil de observar, tracking puede degradarse o perderse; el sistema mantiene estados internos y puede intentar recuperación.

**TODO — Captura/ejercicio:** mostrar sobre cuadros de la casa los puntos detectados y seguidos, y registrar una ruta por zonas texturadas y poco texturadas. El objetivo es relacionar apariencia y continuidad del tracking, no atribuir un umbral universal a la cantidad de features.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Considerar todos los keypoints correspondencias correctas | Distinguir detecciones, matches candidatos e inliers geométricos. |
| Interpretar feature 2D como landmark 3D | Buscar si existe asociación y estimación de profundidad/triangulación. |
| Asumir que más puntos siempre mejoran pose | Revisar distribución, repetibilidad y consistencia geométrica. |

#### 💡 Resumen

- ORB aporta observaciones y descriptores; tracking estima pose usando asociaciones verificadas.
- La pose depende de inliers y mapa/contexto, no del recuento bruto de detecciones.
- Una falla de tracking debe propagarse como estado inválido, no convertirse en una pose ficticia.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Detectores, descriptores y matching](Vision-2D-geometria-y-caracteristicas#6-caracteristicas-locales-y-correspondencias) | Presenta los fundamentos de las características ORB. |
| [Diagnóstico de degradación](ORB-SLAM3-evaluacion-y-trabajo-final#62-fallos-visuales-y-sensoriales-controlados) | Relaciona observaciones visuales con condiciones de escena. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB, artículo original](https://doi.org/10.1109/ICCV.2011.6126544) | FAST orientado y descriptor binario BRIEF rotado. |
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Uso de ORB dentro de tracking y mapeado. |

### 2.3. Keyframes, MapPoints y mapa disperso

No todos los cuadros se guardan como estado persistente. El sistema selecciona **keyframes** cuando una observación aporta información al mapa. Un **MapPoint** representa una posición 3D asociada a observaciones en keyframes. Con suficientes observaciones, el sistema puede estimar y revisar su posición y calidad.

La covisibilidad conecta keyframes que observan landmarks comunes y ayuda a elegir una zona local relevante. El mapeado local crea/actualiza puntos y optimiza un subconjunto. Esa estructura sirve para localizar y mantener consistencia; no es una reconstrucción superficial completa del edificio.

La comparación con Nubes de Puntos ayuda a evitar confusiones: ambas pueden contener coordenadas 3D, pero sus criterios de creación, densidad y uso difieren. Además, puntos/poses deben dibujarse en un marco común. Un Marker sin `frame_id` correcto puede aparentar un salto, inversión de eje o escala errónea aunque el dato original sea correcto.

**TODO — Prueba Gazebo/RViz2:** visualizar keyframes y MapPoints publicados por el wrapper sobre la casa, con una leyenda de capas y marco fijo explícitos. Verificar primero que el wrapper realmente expone esos datos.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar nube densa a un mapa de MapPoints | Comprobar densidad, cobertura y semántica de cada punto. |
| Confundir Frame con KeyFrame | Frame es observación temporal; KeyFrame se retiene como parte persistente del mapa. |
| Dibujar datos en un frame arbitrario | Revisar `frame_id`, transformaciones TF y unidades antes de interpretar RViz2. |

#### 💡 Resumen

- Keyframes y MapPoints forman una representación escasa orientada a tracking/optimización.
- Covisibilidad ayuda a delimitar la vecindad del mapa.
- Visualizar requiere conservar la semántica y los marcos de cada dato.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Representación de nubes](Nubes-de-puntos-con-Open3D) | Compara representación dispersa, atributos y visualización 3D. |
| [Salidas en RViz2](SLAM-visual-con-ORB-SLAM3#32-visualizacion-en-rviz2-y-gui-de-orb-slam3) | Explica cómo presentar poses y puntos publicados. |
| [Frames ROS 2](https://github.com/ros2/ros2_documentation/blob/rolling/source/ROS-Framework/interfaces/About-Tf2/About-Tf2.rst) | Describe relaciones temporales entre marcos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Keyframes, landmarks, mapas y optimización. |
| [ORB-SLAM3 `Atlas.h`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/Atlas.h) | Estructuras de mapas administradas por Atlas. |

<a id="2-2-mapeado-cierre-de-bucle-y-atlas"></a>
### 2.4. Relocalización, cierre de bucle y Atlas

**Relocalización** intenta recuperar la pose cuando el tracking se pierde, buscando una región previamente observada y comprobando correspondencias. **Cierre de bucle** detecta que la cámara volvió a una zona anterior y añade una restricción que puede corregir deriva global. Son tareas relacionadas, pero no iguales: la primera recupera estado local; la segunda ajusta consistencia entre partes del mapa.

El reconocimiento visual genera candidatos; no debe aceptarse una coincidencia por apariencia solamente. La verificación geométrica reduce falsos positivos antes de modificar el mapa. DBoW2 usa un vocabulario visual para organizar y consultar descriptores. Un ejemplo didáctico de BoW no representa cada paso del verificador concreto de ORB-SLAM3.

Atlas organiza varios mapas y puede cambiar de mapa activo; reconocimiento y geometría pueden permitir fusionar mapas compatibles. Esta capacidad propia del sistema se explica separada de la arquitectura multidron del proyecto Mapeado-con-Drones, que queda fuera del tema.

**TODO — Figura/captura opcional:** esquema de candidato, verificación, relocalización/corrección y mapa activo. Solo se añadirá una secuencia visual de cierre si una prueba reproducible muestra el evento y el before/after sin ambigüedad.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar candidato BoW como cierre confirmado | Exigir verificación geométrica y estado aceptado por el sistema. |
| Confundir relocalización con loop closure | Preguntar si el tracking estaba perdido o si se corrige una trayectoria activa. |
| Atribuir a ORB-SLAM3 el servidor de mapas del proyecto | Separar Atlas local de ORB-SLAM3 de las capas multidron externas. |

#### 💡 Resumen

- Reconocimiento propone lugares; geometría debe verificar la asociación.
- Relocalización recupera tracking; loop closure añade consistencia global.
- Atlas gestiona mapas de ORB-SLAM3, no sustituye un backend multidron externo.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Deriva](#11-odometria-visual-mapa-y-deriva) | Motiva las restricciones de revisita. |
| [Evaluación de trayectoria y mapa](ORB-SLAM3-evaluacion-y-trabajo-final#7-evaluacion-de-trayectoria-y-mapa) | Permite valorar cambios globales sin depender solo de capturas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Atlas, reconocimiento de lugar, relocalización y cierre de bucle. |
| [ORB-SLAM3, código upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Implementación versionada y componentes del sistema. |

## 3. Integración con ROS 2

La biblioteca ORB-SLAM3 no define por sí sola el contrato de un nodo ROS 2. El wrapper conecta sensores, configuración y ciclo de vida; otro nodo o el propio wrapper decide qué publica para RViz2.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["3.1 Wrapper y mensajes"] --> B["3.2 Visualización"]
    C["Biblioteca ORB-SLAM3"] --> A
    A --> D["Tópicos de salida"]
    D --> B
    click A "#31-wrapper-nodos-y-flujo-de-datos" "Contrato ROS 2"
    click B "#32-visualizacion-en-rviz2-y-gui-de-orb-slam3" "Presentación en RViz2/GUI"
```

### 3.1. Wrapper, nodos y flujo de datos

Un wrapper adapta mensajes ROS a las llamadas de la biblioteca. Puede convertir imágenes con `cv_bridge`, emparejar izquierda/derecha o cámara/IMU, cargar vocabulario/configuración y gestionar `System`. La calidad del resultado depende de esa frontera además del estimador.

Cada mensaje espaciotemporal necesita timestamp y marco coherentes. El tiempo de llegada al callback no sustituye necesariamente al tiempo de captura. Estéreo necesita pares temporalmente compatibles; RGB-D necesita registro; visual-inercial depende de una ventana IMU correctamente relacionada con la imagen. En ROS 2, QoS incompatible puede impedir que dos extremos intercambien datos aunque sus nombres de tópico coincidan.

El wrapper ROS 2 legado del proyecto enlazado se anuncia como probado con Ubuntu 20.04, Foxy y OpenCV 4.2 y enumera monocular, estéreo, RGB-D y estéreo-inercial. Es una base histórica de lectura, no una garantía de funcionamiento con Jazzy/Harmonic ni de soporte de mono-inercial o RGB-D-inercial. Antes de fijar instrucciones se inspeccionarán commit, interfaces, build y pruebas del wrapper elegido.

**TODO — Ejercicio ROS 2:** lanzar cada nodo disponible y registrar nombre/tipo/frecuencia de tópicos, headers, QoS, parámetros y mensajes recibidos. Servirá para documentar la interfaz efectiva, no solo el README del wrapper.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Emparejar imágenes por llegada | Asociar por timestamp y medir diferencias temporales. |
| Elegir distro por el README viejo | Verificar dependencias y compilar en Jazzy antes de publicar comandos. |
| Dar por implementado un modo por existir en `System.h` | Buscar nodo, conversión, parámetros y prueba de extremo a extremo en el wrapper. |

#### 💡 Resumen

- El wrapper es código funcional con contratos propios, no un pasamuros transparente.
- Timestamps, marcos, QoS, encoding y sincronización son parte de la entrada.
- La matriz de modos tiene que documentar upstream y wrapper por separado.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Interfaces ROS-Gazebo](ORB-SLAM3-ROS2-Gazebo-Harmonic#42-camaras-imu-y-sincronizacion-simuladas) | Describe cómo llegan sensores desde la simulación. |
| [Frames y trayectorias](ORB-SLAM3-evaluacion-y-trabajo-final#71-marcos-y-archivos-de-trayectoria) | Evita mezclar sistemas de referencia. |
| [Wrapper del proyecto de referencia](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/tree/main/dron/orbslam3_ros2) | Código y configuraciones que se auditarán selectivamente. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ROS 2: `tf2`](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Tf2.html) | Transformaciones entre marcos con información temporal. |
| [Wrapper del proyecto](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/blob/main/dron/orbslam3_ros2/README.md) | Base histórica, dependencias declaradas y modos que enumera. |
| [Gazebo Harmonic: integración ROS 2](https://gazebosim.org/docs/harmonic/ros2_integration/) | Función y límites del bridge `ros_gz`. |

### 3.2. Visualización en RViz2 y GUI de ORB-SLAM3

La GUI asociada a ORB-SLAM3 puede enseñar cuadros, features y relaciones del mapa conforme al estado interno. RViz2 presenta mensajes ROS: trayectoria, `Pose`, `PointCloud2` o markers, según publique el wrapper. La segunda herramienta no obtiene automáticamente todas las estructuras internas.

Para mostrar MapPoints, keyframes o trayectoria se necesita una interfaz de salida. Puede existir ya, o requerir un nodo visualizador que convierta la salida del wrapper en mensajes estándar. Ese conversor debe conservar timestamp, frame, escala e identidad de cada entidad. Una lista incremental también necesita manejar borrados, correcciones de pose y cambios de mapa.

La comparación de ambas vistas permite formular preguntas diferentes: “¿qué puntos sigue la cámara en la imagen?” frente a “¿qué pose/mapa expone ROS?”. Una visualización convincente no sustituye la evaluación ni prueba precisión métrica.

**TODO — Capturas anotadas:** una captura de GUI con features/tracking y otra de RViz2 con capas publicadas, fixed frame y leyenda. **TODO — Ejercicio:** comparar qué observación está disponible en una, en otra o en ambas.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que RViz2 muestra todo el estado interno | Inspeccionar qué mensajes publica el wrapper. |
| Ver puntos desplazados y concluir que el algoritmo falló | Comprobar frame fijo, TF, unidad y timestamp. |
| Tratar screenshot como medida de error | Usar trayectorias exportadas y protocolo métrico explícito. |

#### 💡 Resumen

- GUI y RViz2 pueden mostrar capas distintas del mismo sistema.
- Para cada visualización hay que identificar productor, mensaje, marco y momento.
- La vista sirve para inspección, mientras que métricas y logs responden otras preguntas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [MapPoints y keyframes](#23-keyframes-mappoints-y-mapa-disperso) | Da semántica a los elementos del mapa. |
| [Frames ROS 2](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Tf2.html) | Define cómo transformar visualizaciones. |
| [Evaluar el mapa](ORB-SLAM3-evaluacion-y-trabajo-final#73-tracking-y-mapa-disperso) | Complementa la lectura visual con estados cuantificables. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [RViz2](https://github.com/ros2/rviz) | Visualizador ROS 2 alimentado por displays y mensajes configurados. |
| [API `System.h`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Opción de viewer y métodos de sistema; las salidas ROS dependen del wrapper. |

---

<a id="3-1-calibracion-configuracion-y-datos"></a>
<a id="4-1-trayectorias-mapas-y-metricas"></a>
<a id="41-trayectorias-mapas-y-metricas"></a>
<a id="4-2-fallos-y-limites-de-uso"></a>

Los enlaces de versiones anteriores que lleguen aquí pueden continuar por [calibración y diagnóstico](ORB-SLAM3-evaluacion-y-trabajo-final#61-parametros-y-calibracion-por-modalidad), [evaluación de trayectoria y mapa](ORB-SLAM3-evaluacion-y-trabajo-final#7-evaluacion-de-trayectoria-y-mapa) o [fallos visuales y sensoriales](ORB-SLAM3-evaluacion-y-trabajo-final#62-fallos-visuales-y-sensoriales-controlados).

## ➡️ Continuar

- [ROS 2, Gazebo Harmonic y pruebas por modalidad](ORB-SLAM3-ROS2-Gazebo-Harmonic) — adaptación del laboratorio y entradas de sensores.
- [Evaluación y Trabajo Final](ORB-SLAM3-evaluacion-y-trabajo-final) — calibración, diagnóstico y comparación con ground truth.
- [Volver al inicio de esta wiki](Home)
