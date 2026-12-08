# 🧭 SLAM visual con ORB-SLAM3

> Cómo un sistema visual estima el movimiento de una cámara y construye/reutiliza un mapa; qué papel cumplen los componentes de ORB-SLAM3 y cómo ejecutar y evaluar una secuencia.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio → avanzado |
| Requisitos | C++/terminal básicos, cámara/calibración, keypoints y transformaciones; [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki), [Visión 2D](Vision-2D-y-reconstruccion-geometrica) y [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) |
| Resultado | Configurar ORB-SLAM3, ejecutarlo en un conjunto compatible y analizar su trayectoria y estado de tracking |
| Sistema | ORB-SLAM3 del [repositorio oficial](https://github.com/UZ-SLAMLab/ORB_SLAM3); verificar revisión y dependencias antes de instalar |

## 🧭 Antes de leer

SLAM significa *Simultaneous Localization and Mapping*: estimar dónde está el sensor mientras se construye o actualiza una representación del entorno. En visión, el sistema obtiene evidencia de imágenes; en la variante visual-inercial también utiliza medidas de una IMU.

ORB-SLAM3 es una implementación concreta, no una definición universal de SLAM. Su repositorio oficial describe operación visual, visual-inercial y multi-map, con sensores monocular, estéreo y RGB-D y modelos pinhole/fisheye. Los detalles de interfaces, compilación y configuraciones deben referirse a una revisión concreta. El README aún enumera como plataformas probadas Ubuntu 16.04/18.04, dato histórico que no garantiza una compilación directa en sistemas actuales.

## 📑 Índice maestro

- [1. El problema de SLAM visual](#1-el-problema-de-slam-visual)

  - [1.1. Odometría visual, mapa y deriva](#1-1-odometria-visual-mapa-y-deriva)

  - [1.2. Modos de sensor y observabilidad](#1-2-modos-de-sensor-y-observabilidad)

- [2. Arquitectura de ORB-SLAM3](#2-arquitectura-de-orb-slam3)

  - [2.1. Tracking y características ORB](#2-1-tracking-y-caracteristicas-orb)

  - [2.2. Mapeado, cierre de bucle y Atlas](#2-2-mapeado-cierre-de-bucle-y-atlas)

- [3. Configuración y ejecución](#3-configuracion-y-ejecucion)

  - [3.1. Calibración, configuración y datos](#3-1-calibracion-configuracion-y-datos)

  - [3.2. Instalación, compilación y ejecución](#3-2-instalacion-compilacion-y-ejecucion)

- [4. Resultados y diagnóstico](#4-resultados-y-diagnostico)

  - [4.1. Trayectorias, mapas y métricas](#41-trayectorias-mapas-y-metricas)

  - [4.2. Fallos y límites de uso](#4-2-fallos-y-limites-de-uso)

- [5. Trabajo Final](#5-trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["1. Problema, sensores y mapa"] --> B["2. Tracking y mapeado"]
    B --> C["Relocalización y cierre de bucle"]
    A --> D["3. Calibración y configuración"]
    D --> E["Ejecución"]
    C --> F["4. Trayectoria y evaluación"]
    E --> F
    click A "#1-el-problema-de-slam-visual" "SLAM visual"
    click B "#2-arquitectura-de-orb-slam3" "Arquitectura"
    click D "#3-configuracion-y-ejecucion" "Uso"
    click F "#4-resultados-y-diagnostico" "Evaluación"
```

<a id="1-el-problema-de-slam-visual"></a>
## 1. El problema de SLAM visual

SLAM combina estimación de pose con un mapa que ayuda a interpretar observaciones nuevas y a corregir errores acumulados.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["1.1 Odometría, mapa y deriva"] --> B["1.2 Sensores y observabilidad"]
    click A "#1-1-odometria-visual-mapa-y-deriva" "Pose y mapa"
    click B "#1-2-modos-de-sensor-y-observabilidad" "Sensores"
```

<a id="1-1-odometria-visual-mapa-y-deriva"></a>
### 1.1. Odometría visual, mapa y deriva

La **pose** expresa posición y orientación del sensor en un marco de referencia. La odometría visual estima cambios entre cuadros apoyándose en correspondencias de imagen. Si cada estimación tiene un error pequeño, al componer muchos movimientos el error se acumula: es la **deriva**.

SLAM añade landmarks/mapa y mecanismos para mantener consistencia. Una cámara vuelve a observar lugares conocidos; el sistema puede reconocer esa región y corregir parte de la trayectoria. Un mapa es una estructura de estado, no necesariamente una reconstrucción densa: puede contener keyframes, puntos 3D y relaciones entre observaciones.

Con una cámara monocular sin referencia métrica, la reconstrucción suele tener una ambigüedad de escala global. El movimiento y la estructura pueden ser consistentes salvo un factor de escala. Estéreo, RGB-D o información inercial/calibración apropiada pueden aportar escala, aunque cada configuración tiene supuestos y errores propios.

**Resumen.** La odometría estima movimiento incremental; SLAM mantiene además una representación del entorno y corrige consistencia cuando dispone de evidencia suficiente.

> **Imagen principal — TODO:** dibujar trayectoria estimada, landmarks, observaciones y cierre de bucle; mostrará deriva y corrección global.
>
> **Vídeo — TODO:** visualizar una secuencia con revisita y comparar trayectoria antes/después de cerrar un bucle.
>
> **Código principal — TODO:** crear analizador Python que muestre poses y puntos de una salida verificable, sin reimplementar el algoritmo.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir odometría con mapa global | Preguntar si el método reutiliza observaciones anteriores y corrige deriva. |
| Suponer trayectoria métrica en monocular | Revisar fuente de escala y alineamiento con referencia. |
| Interpretar el mapa como nube densa | Identificar estructura concreta guardada por el sistema. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Sensores](#1-2-modos-de-sensor-y-observabilidad) | Determinan restricciones y escala disponible. |
| [Trayectorias y métricas](#41-trayectorias-mapas-y-metricas) | Evalúan deriva y consistencia. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 paper](https://arxiv.org/abs/2007.11898) | Sistemas visual, visual-inercial y multi-map. |
| [ORB-SLAM paper](https://arxiv.org/abs/1502.00956) | SLAM monocular basado en características y reconocimiento de lugar. |

<a id="1-2-modos-de-sensor-y-observabilidad"></a>
### 1.2. Modos de sensor y observabilidad

En modo **monocular**, cada cuadro aporta una imagen. En **estéreo**, se procesan imágenes sincronizadas de dos cámaras y se obtiene profundidad por disparidad/calibración. En **RGB-D**, se asocia profundidad por píxel con imagen de color. En modo **visual-inercial**, la cámara se combina con lecturas IMU, que informan aceleración y velocidad angular entre cuadros.

La calidad de datos importa tanto como el modo. Cámaras estéreo deben sincronizarse y calibrarse; ORB-SLAM3 documenta que `TrackStereo` espera imágenes sincronizadas y rectificadas. El mapa de profundidad RGB-D debe estar registrado al color. Un sistema visual-inercial necesita extrínsecos cámara-IMU, escala, sesgos y desfase temporal coherentes.

Más sensores no garantizan mejor resultado. La IMU mal sincronizada puede degradar estimación; estéreo con baseline pequeño o imágenes borrosas reduce información de profundidad. Hay que escoger modo según datos reales, movimiento, calibración y objetivo.

**Resumen.** Cada modalidad aporta restricciones diferentes. La configuración debe corresponder exactamente a forma, unidades y sincronización de las entradas.

> **Imagen principal — TODO:** tabla visual de monocular, estéreo, RGB-D e IMU con mediciones que aporta cada uno y ambigüedades restantes.
>
> **Vídeo — TODO:** mostrar imágenes estéreo rectificadas y flujo IMU sincronizado; explicará entradas válidas, sin simular datos inexistentes.
>
> **Código principal — TODO:** preparar una comprobación de timestamps/formatos para una secuencia de sensor elegida; no sustituirá calibración.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Pasar estéreo no sincronizado o no rectificado | Comprobar timestamps y reproyección antes de ejecutar. |
| Usar depth sin registro al RGB | Verificar alineamiento de píxeles y unidades. |
| Añadir IMU sin calibración temporal/extrínseca | Calibrar y validar sincronización antes de comparar. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración estéreo](Vision-2D-movimiento-y-estereo#82-calibracion-estereo-y-rectificacion) | Prepara cámaras estéreo. |
| [ORB-SLAM3 System API](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Define enum de sensor y contratos de entrada de `TrackStereo`, `TrackRGBD` y `TrackMonocular`. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Repositorio oficial ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Modos, sensores y ejemplos oficiales. |
| [System.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Requisitos de entradas de las llamadas principales. |

<a id="2-arquitectura-de-orb-slam3"></a>
## 2. Arquitectura de ORB-SLAM3

ORB-SLAM3 se organiza como componentes concurrentes con estado compartido controlado. Esta arquitectura explica por qué una pose de cámara depende de más que el cuadro actual.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["2.1 Tracking y ORB"] --> B["2.2 Local Mapping y Atlas"]
    B --> C["Loop Closing y relocalización"]
    C --> A
    click A "#2-1-tracking-y-caracteristicas-orb" "Tracking"
    click B "#2-2-mapeado-cierre-de-bucle-y-atlas" "Mapa"
```

<a id="2-1-tracking-y-caracteristicas-orb"></a>
### 2.1. Tracking y características ORB

El hilo principal recibe imágenes y hace **tracking**: extrae características ORB, busca asociaciones con el cuadro anterior, keyframe de referencia o mapa local, estima una pose y decide si la observación tiene calidad suficiente. Si pierde seguimiento, puede intentar relocalizar mediante reconocimiento de lugar y verificación geométrica.

ORB representa keypoints con descriptores binarios. La base visual está relacionada con el tema [Keypoints y descriptores](Vision-2D-geometria-y-caracteristicas#61-detectores-de-esquinas-y-puntos-clave), aunque el sistema añade pirámide de escalas, distribución, asociación con mapa y máquina de estados. No basta con detectar ORB en dos imágenes para realizar SLAM: falta estimar estado, mantener mapa, resolver optimización y gestionar fallos.

La clase pública `System` crea los componentes y ofrece métodos de entrada como `TrackMonocular`, `TrackStereo` y `TrackRGBD`. El ejemplo oficial construye `System`, lee cuadros con timestamps y llama al método apropiado. Los métodos devuelven una pose vacía si el tracking falla, por lo que un cliente debe atender ese estado.

**Resumen.** Tracking transforma observaciones visuales en una hipótesis de pose y decide cuándo sostenerla, actualizarla o recuperar seguimiento.

> **Imagen principal — TODO:** mostrar cuadro, keypoints, correspondencias, puntos del mapa local y pose; separará etapas de tracking.
>
> **Vídeo — TODO:** visualizar una ejecución donde varía el número de puntos seguidos y se recupera tracking; enseñará estados observables.
>
> **Código principal — TODO:** analizar estados y keypoints expuestos por `System` en un ejemplo C++ oficial adaptado y un visualizador Python de salida.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Reducir ORB-SLAM3 a detector ORB | Reconocer tracking, mapa, optimización y recuperación como partes acopladas. |
| Ignorar pose vacía/fallo de tracking | Comprobar estado antes de usar la pose. |
| Interpretar keypoints como landmarks 3D | Distinguir observación de imagen y punto del mapa asociado. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Matching y geometría](Vision-2D-geometria-y-caracteristicas#63-matching-y-criterios-de-correspondencia) | Prerrequisito visual del tracking. |
| [Mapeado y Atlas](#2-2-mapeado-cierre-de-bucle-y-atlas) | Tracking consulta y alimenta el mapa. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 `System.h`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Métodos de tracking, estados y estructura general. |
| [ORB-SLAM3 mono EuRoC example](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/Examples/Monocular/mono_euroc.cc) | Flujo de lectura, timestamp y llamada `TrackMonocular`. |

<a id="2-2-mapeado-cierre-de-bucle-y-atlas"></a>
### 2.2. Mapeado, cierre de bucle y Atlas

Un **keyframe** es una observación persistente seleccionada para representar información útil del entorno. Los **MapPoints** son landmarks asociados a observaciones de keyframes. Un grafo de covisibilidad conecta keyframes que comparten puntos; el mapa local permite buscar correspondencias y optimizar una porción relevante sin recalcular todo el historial.

El *Local Mapping* procesa nuevos keyframes, crea/actualiza puntos y aplica optimización local. El módulo *Loop Closing* busca lugares visitados antes; si verifica una coincidencia, estima una corrección y optimiza relaciones del mapa. Reconocer un sitio no basta: apariencia similar debe confirmarse con geometría.

ORB-SLAM3 usa **Atlas** para manejar varios mapas. Si el seguimiento se pierde, puede empezar otro mapa; más tarde, reconocimiento y geometría pueden unir mapas que corresponden al mismo entorno. Esto ayuda a sesiones largas y recuperación, pero no significa que toda pérdida vaya a recuperarse ni que mapas separados siempre puedan fusionarse.

**Resumen.** Keyframes y puntos forman mapa local; cierre de bucle corrige deriva; Atlas organiza mapas múltiples y su posible unión.

> **Imagen principal — TODO:** representar System, Tracking, Local Mapping, Loop Closing, Atlas, keyframes y MapPoints; aclarará relaciones entre módulos.
>
> **Vídeo — TODO:** mostrar una secuencia que vuelve a zona conocida y visualiza corrección o cambio de mapa en una ejecución comprobada.
>
> **Código principal — TODO:** inspeccionar keyframes/trayectorias de una secuencia y visualizar submapas; no modificar algoritmo en esta fase.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Creer que toda revisita produce cierre de bucle | Revisar si hay candidato y verificación geométrica suficiente. |
| Tratar Atlas como una nube única | Distinguir mapas activos/no activos y marco de cada uno. |
| Asumir que optimización elimina todo error | Evaluar residuos y deriva que permanece. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Deriva](#1-1-odometria-visual-mapa-y-deriva) | Explica por qué el cierre puede ayudar. |
| [Hydra y Scene graphs](Scene-understanding#3-2-sistemas-de-scene-graph-y-percepcion-semantica-3d) | Sistema de percepción espacial distinto que puede consumir mapas/sensores. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 paper](https://arxiv.org/abs/2007.11898) | Multi-map, reconocimiento de lugar y visual-inercial. |
| [ORB-SLAM3 official repository](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Componentes y alcance de la implementación. |

<a id="3-configuracion-y-ejecucion"></a>
## 3. Configuración y ejecución

Para que una ejecución sea interpretable, sensor, calibración, secuencia y archivo de settings deben corresponder. Los comandos/dependencias concretos se fijarán al validar un entorno actual.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["3.1 Calibración y datos"] --> B["3.2 Compilar y ejecutar"]
    click A "#3-1-calibracion-configuracion-y-datos" "Configuración"
    click B "#3-2-instalacion-compilacion-y-ejecucion" "Ejecución"
```

<a id="3-1-calibracion-configuracion-y-datos"></a>
### 3.1. Calibración, configuración y datos

El archivo de configuración enlaza sensores con el sistema: modelo de cámara, resolución, intrínsecos, distorsión, baseline o extrínsecos IMU, frecuencia y parámetros ORB. Cada valor tiene unidades y marco. Un nombre de campo válido con un valor de otra cámara puede producir una ejecución aparentemente normal pero geométricamente incorrecta.

La secuencia debe describir formato de imágenes, timestamps y sincronización. En EuRoC, los ejemplos oficiales recorren estructura de dataset y guardan trayectorias en formato asociado a ese conjunto. Los datos TUM-VI tienen cámaras fisheye y sincronización visual-inercial; el ground truth está disponible solo en ciertos tramos según README. No mezclar herramientas de evaluación o archivos de calibración entre conjuntos sin revisar convención.

Antes de ejecutar, verifica que resolución y modelo óptico coinciden, estéreo está rectificado cuando la API lo requiere y profundidad está registrada en RGB. Para visual-inercial, comprueba sincronización temporal y transformación cámara-IMU. Un chequeo de YAML puede verificar presencia de campos, no verdad física de una calibración.

**Resumen.** Una configuración es un contrato entre datos y sistema; comprueba valores, unidades y sincronización antes de investigar parámetros del algoritmo.

> **Imagen principal — TODO:** tabla de modalidad y campos de configuración que determinan geometría/sincronización; incluir marcos y unidades.
>
> **Vídeo — TODO:** inspeccionar YAML y secuencia, marcando campos y verificaciones antes de iniciar SLAM.
>
> **Código principal — TODO:** crear validador de estructura/unidades plausibles y timestamps, declarando explícitamente qué no puede validar.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Reusar YAML de otra cámara | Comparar resolución, intrínsecos, lente y extrínsecos. |
| Mezclar timestamps o unidades | Validar orden, escala temporal y frecuencia esperada. |
| Creer que YAML presente implica calibración válida | Revisar captura y reproyección independientemente. |
| Suponer rectificación universal | Consultar contrato del modo y modelo de cámara. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración y estéreo](Vision-2D-movimiento-y-estereo#8-geometria-multivista-estereo-y-profundidad) | Prepara parámetros de cámara. |
| [Ejecución](#3-2-instalacion-compilacion-y-ejecucion) | Usa los datos/configuración ya comprobados. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 Calibration Tutorial](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/Calibration_Tutorial.pdf) | Calibración y campos de configuración del sistema. |
| [ORB-SLAM3 README](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/README.md) | Datasets, modos y guía oficial de uso. |

<a id="3-2-instalacion-compilacion-y-ejecucion"></a>
### 3.2. Instalación, compilación y ejecución

El repositorio oficial contiene biblioteca, ejemplos C++, vocabulario visual, dependencias integradas y scripts. El README muestra un proceso de compilación con CMake y dependencias como OpenCV, Eigen y Pangolin, pero también describe versiones/plataformas antiguas. Antes de ejecutar instrucciones actuales se debe fijar una revisión y comprobar documentación de build, versiones instaladas y compatibilidad real; no copiar sin revisar instrucciones antiguas.

Un ejemplo típico construye `System` con archivo de vocabulario, settings y tipo de sensor; carga imágenes/timestamps; llama a `TrackMonocular`, `TrackStereo` o `TrackRGBD`; finalmente pide detener hilos y exporta trayectoria. Los cuadros deben llegar con tiempos y formatos correctos. Las imágenes estéreo se sincronizan/rectifican; depth se registra a color.

```cpp
ORB_SLAM3::System slam(vocabulary, settings, ORB_SLAM3::System::STEREO);
auto pose = slam.TrackStereo(left, right, timestamp);
slam.Shutdown();  // Espera al cierre de los hilos del sistema.
```

El extracto ilustra el ciclo de API, pero no compila aislado: faltan inicialización de matrices, gestión de frames, control de fallos y dependencias. El `System.h` oficial indica que la trayectoria debe guardarse tras `Shutdown`; también documenta qué formatos de trayectoria son compatibles con cada modalidad.

**Resumen.** Instalar, configurar y alimentar correctamente el programa forma parte del uso; identifica upstream y entorno antes de atribuir fallos al método.

> **Imagen principal — TODO:** diagramar datos → vocabulario/settings → System → Tracking → archivos de trayectoria; mostrará el flujo de uso.
>
> **Vídeo — TODO:** grabar una secuencia oficial reproducible en el entorno elegido y mostrar logs, visualización y archivos de salida.
>
> **Código principal — TODO:** preparar comandos y cliente mínimo C++ o Python de análisis, una vez comprobados versiones y compilación disponibles.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Ejecutar con vocabulario/settings de rutas distintas | Confirmar cada argumento y modo del sensor. |
| Guardar trayectoria antes de detener sistema | Llamar a `Shutdown()` y comprobar escritura. |
| Tomar README histórico por receta actual | Fijar revisión y probar dependencias en plataforma elegida. |
| Interpretar ejecución sin crash como tracking correcto | Inspeccionar estado, trayectoria y datos. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [System API](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Contrato de llamadas y guardado. |
| [Trayectorias](#41-trayectorias-mapas-y-metricas) | Analiza artefactos de ejecución. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 README](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/README.md) | Dependencias, modos, datasets y ciclo de build/run. |
| [System.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Contratos de entrada, shutdown y exportación. |

<a id="4-resultados-y-diagnostico"></a>
## 4. Resultados y diagnóstico

Una trayectoria tiene marco, unidad, timestamps y estado de seguimiento. Compararla exige alinear convenciones y comprender qué representa cada fila.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["4.1 Trayectoria y métricas"] --> B["4.2 Fallos y diagnóstico"]
    click A "#41-trayectorias-mapas-y-metricas" "Evaluación"
    click B "#4-2-fallos-y-limites-de-uso" "Diagnóstico"
```

<a id="4-1-trayectorias-mapas-y-metricas"></a>
### 4.1. Trayectorias, mapas y métricas

La trayectoria exportada puede representar poses de cámara o keyframes y utiliza convenciones de formato específicas. ORB-SLAM3 ofrece guardado en formatos como TUM, EuRoC y KITTI, con restricciones por modalidad. El marco de cámara puede diferir del cuerpo/IMU o ground truth del dataset. Alinear incorrectamente referencias produce métricas sin sentido.

ATE (Absolute Trajectory Error) compara poses tras asociación temporal y posible alineamiento global; muestra error acumulado respecto de referencia. RPE (Relative Pose Error) compara movimiento relativo en intervalos; puede resaltar error local aunque la trayectoria global esté desplazada. En monocular puede requerirse alineamiento que estime escala, y eso debe indicarse. No mezclar ATE/RPE sin aclarar protocolo y referencia.

Para interpretar resultado, dibuja trayectoria estimada/referencia en el mismo marco, examina timestamps asociados y localiza intervalos de pérdida. La evaluación depende de ground truth; en algunos datasets solo existe para regiones concretas.

**Resumen.** La métrica solo es significativa si unidades, marcos, alineamiento y asociación temporal corresponden.

> **Imagen principal — TODO:** comparar trayectoria estimada/referencia, ATE/RPE en el tiempo y zonas de deriva; mostrará qué mide cada vista.
>
> **Vídeo — TODO:** recorrer una secuencia, mapa y gráfica de error sincronizados, señalando tramo de pérdida.
>
> **Código principal — TODO:** analizar trayectoria y calcular métricas con herramienta documentada; incluir variante monocular alineada en escala cuando corresponda.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Comparar marcos distintos | Transformar referencia y estimación con protocolo declarado. |
| Calcular error sin asociación temporal | Sincronizar timestamps/interpolar apropiadamente. |
| Omitir alineamiento/escala | Declarar si se estimó y por qué. |
| Reportar un promedio sin trayectoria de error | Inspeccionar evolución temporal y pérdidas. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Configuración/datos](#3-1-calibracion-configuracion-y-datos) | Define marcas temporales y marco del sensor. |
| [Validación de nubes](Nubes-de-puntos-con-Open3D#5-2-validacion-y-diagnostico-del-registro) | Comparte disciplina de métricas dependientes del marco. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 README: Evaluation](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/README.md) | Evaluación EuRoC/TUM-VI y condiciones de ground truth. |
| [evo toolkit](https://github.com/MichaelGrupp/evo) | Herramientas de evaluación de odometría y SLAM. |

<a id="4-2-fallos-y-limites-de-uso"></a>
### 4.2. Fallos y límites de uso

Pérdida de tracking puede deberse a movimiento rápido, desenfoque, poca textura, repetición visual, exposición, calibración incorrecta o timestamps. Si falla desde el inicio, revisa entrada, calibración y modalidad; si funciona y deriva lentamente, examina escala, cobertura, cierres y calidad de correspondencias.

El *viewer* permite inspeccionar cámara y mapa, pero no prueba exactitud. Las métricas requieren referencia y la ejecución depende de hardware, dataset y revisión de software. ORB-SLAM3 resuelve SLAM visual/inercial; no hace detección semántica general ni produce necesariamente una nube densa para navegación. Para integrar detecciones y relaciones, consulta Scene understanding.

**Resumen.** Diagnosticar separa errores de datos/configuración, observabilidad, algoritmo y evaluación. Reproducir condiciones es necesario para comparar cambios.

> **Imagen principal — TODO:** mapa de síntomas con estado de tracking, cámara, keyframes y tipos de fallo; guiará un orden de comprobación.
>
> **Vídeo — TODO:** mostrar una secuencia estable y otra degradada, sin atribuir causalidad no verificada.
>
> **Código principal — TODO:** generar informe de configuración, frames, estados y tiempos para apoyar diagnóstico.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Cambiar muchos parámetros a la vez | Aislar una hipótesis y comparar misma secuencia. |
| Usar viewer como métrica | Añadir ground truth o análisis cuantitativo. |
| Culpar al algoritmo sin revisar sincronización | Verificar timestamps y entrada cruda primero. |
| Esperar semántica o nube densa | Escoger herramienta adicional según el objetivo. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Sensores](#1-2-modos-de-sensor-y-observabilidad) | Límites de cada modalidad. |
| [YOLO](Deteccion-visual-con-YOLO) | Proporciona detecciones semánticas que SLAM no sustituye. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 paper](https://arxiv.org/abs/2007.11898) | Alcance del sistema y configuración multi-map/visual-inercial. |
| [ORB-SLAM3 official repository](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Modos de sensor y ejemplos oficiales. |

<a id="5-trabajo-final"></a>
## 5. Trabajo Final

### Ejecutar y evaluar una secuencia visual

Seleccionar un conjunto de datos y modalidad compatible; comprobar calibración, timestamps y settings; ejecutar ORB-SLAM3; inspeccionar tracking, mapa y trayectoria; y comparar con referencia si existe. Integrará [sensores](#1-el-problema-de-slam-visual), [arquitectura](#2-arquitectura-de-orb-slam3), [configuración](#3-configuracion-y-ejecucion) y [evaluación](#4-resultados-y-diagnostico).

El informe registrará revisión, dependencias, sistema operativo, parámetros, fuente de datos, modalidad, estado de seguimiento y protocolo de métricas. Si no hay ground truth para toda la secuencia, se indicará explícitamente y no se extrapolará una cifra.

> **Imagen principal — TODO:** presentar secuencia, mapa y trayectoria/error; permitirá revisar el producto final.
>
> **Vídeo — TODO:** el usuario graba ejecución, visualización y análisis de una limitación; se preparará guion cuando apruebe esa fase.
>
> **Código principal — TODO:** preparar comandos y análisis de trayectoria para el dataset elegido tras confirmar plataforma y ejecución.

## 📚 Fuentes del tema

| Fuente | Conceptos respaldados |
|---|---|
| [Campos et al., ORB-SLAM3 paper](https://arxiv.org/abs/2007.11898) | Sistema visual, visual-inercial, multi-map y modalidades de cámara. |
| [Repositorio oficial ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Implementación, ejemplos, configuración, dependencias y evaluación. |
| [System.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | API pública, requisitos de entrada y exportación de trayectorias. |

---

**Siguiente tema:** [Scene understanding](Scene-understanding), que añade semántica y relaciones espaciales a la percepción.
