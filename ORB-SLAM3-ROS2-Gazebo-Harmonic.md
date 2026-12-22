# 🧪 ORB-SLAM3 — ROS 2, Gazebo Harmonic y pruebas por modalidad

> Esta hoja describe el laboratorio acordado. Cada apartado práctico que use simulación tendrá su workspace ROS 2 `gazebo` dentro de la carpeta de ejercicios del apartado principal; no se creará ese workspace para explicar conceptos que una figura resuelva mejor.

⬅️ [Fundamentos y arquitectura](SLAM-visual-con-ORB-SLAM3) · ➡️ [Evaluación y Trabajo Final](ORB-SLAM3-evaluacion-y-trabajo-final)

## 📑 Índice de esta hoja

- [4. Laboratorio en Gazebo Harmonic](#4-laboratorio-en-gazebo-harmonic)

  - [4.1. Dron, casa y trayectoria de referencia](#41-dron-casa-y-trayectoria-de-referencia)

  - [4.2. Cámaras, IMU y sincronización simuladas](#42-camaras-imu-y-sincronizacion-simuladas)

- [5. Pruebas por modalidad](#5-pruebas-por-modalidad)

  - [5.1. Monocular](#51-monocular)

  - [5.2. Estéreo](#52-estereo)

  - [5.3. RGB-D](#53-rgb-d)

  - [5.4. Visual-inercial](#54-visual-inercial)

## 4. Laboratorio en Gazebo Harmonic

El laboratorio pretende mantener constante el escenario y cambiar de forma controlada los sensores. El material de `Mapeado-con-Drones` se consultará para localizar modelo del dron, casa y seguimiento de trayectoria con ground truth; su configuración Gazebo Classic y la integración ROS 2 Foxy no se asumirán compatibles con Harmonic/Jazzy. Habrá que adaptar y probar los elementos necesarios.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["4.1 Escenario, dron y ground truth"] --> B["4.2 Sensores y ROS-Gazebo"]
    B --> C["5.1–5.4 Corridas por modalidad"]
    click A "#41-dron-casa-y-trayectoria-de-referencia" "Preparar recorrido"
    click B "#42-camaras-imu-y-sincronizacion-simuladas" "Comprobar entradas"
    click C "#5-pruebas-por-modalidad" "Probar sensores"
```

### 4.1. Dron, casa y trayectoria de referencia

Se separan dos funciones que suelen mezclarse en una simulación. El control hace que el modelo del dron recorra una trayectoria conocida; ORB-SLAM3 estima su estado a partir de las imágenes y/o IMU que recibe. El estado de referencia se guarda para evaluación y visualización comparativa, no se conecta al estimador.

Una ruta útil debe incluir traslación, cambios de orientación y zonas reconocibles suficientes para las modalidades probadas. Si se busca estudiar revisita, la ruta puede volver a un lugar. Eso no fuerza al algoritmo a detectar ni aceptar un loop. El resultado depende de imágenes, calibración, configuración y movimiento.

Gazebo Classic y Gazebo Harmonic no comparten necesariamente los mismos plugins, nombres, sistemas de simulación ni formas de exponer sensores. El portado se dividirá: inspeccionar el mundo/modelo, resolver meshes y recursos, adaptar plugins/control, luego comprobar sensores y el bridge. Solo se transportarán los componentes del escenario y trayectoria que apoyen la prueba.

En la estructura prevista, este apartado tendrá su workspace en `repo/slam-visual-con-orbslam3/Ejercicios/4_Laboratorio_En_Gazebo_Harmonic/gazebo/`. El workspace se creará y validará durante su fase práctica; por ahora es una propuesta, no un paquete existente.

**TODO — Workspace ROS 2:** lanzar la casa y el dron, ejecutar una ruta determinista con referencia de simulador y guardar la pose de referencia con timestamps. El criterio será poder repetir la misma ruta y distinguir referencia de estimación.

**TODO — Figura:** captura anotada de casa, posición de cámara, ruta de referencia y fixed frame de RViz2. Se añadirá una imagen real solo después de comprobar el escenario portado.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Conectar pose de ground truth al nodo SLAM | Mantener topics/nodos de referencia y estimación separados y registrar el grafo ROS. |
| Suponer que los plugins Classic funcionan en Harmonic | Identificar cada plugin y sustituir/adaptar con sistemas compatibles con Gazebo Sim. |
| Tratar ruta repetible como corrida determinista completa | Registrar también seed, configuración, reloj, rates, versión y condiciones de imagen. |

#### 💡 Resumen

- Gazebo da un entorno y una referencia para experimentar; el estimador recibe solo sensores.
- La migración del mundo y control es una tarea de portado, no una copia literal.
- El escenario se valida por capas antes de medir ORB-SLAM3.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Odometría, mapa y deriva](SLAM-visual-con-ORB-SLAM3#11-odometria-visual-mapa-y-deriva) | Explica qué se contrastará con la referencia. |
| [Mundo `house_1.world`](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/blob/main/simulacion/simulacion_dron/worlds/house_1.world) | Punto de partida para el escenario de la casa; referencia modelos mediante `model://` y usa SDF 1.6, por lo que habrá que comprobar recursos y compatibilidad al portarlo a Harmonic. |
| [Perfil `trajectory_gt_orb.yaml`](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/blob/main/simulacion/simulacion_dron/config/mission_profiles/trajectory_gt_orb.yaml) | Muestra la selección de una ruta con `navigation_source: gt`; sirve como referencia para separar control y ground truth de la estimación de ORB-SLAM3. |
| [Evaluación en este tema](ORB-SLAM3-evaluacion-y-trabajo-final#7-evaluacion-de-trayectoria-y-mapa) | Define alineamiento y medidas posteriores. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Gazebo Harmonic: comparación con Classic](https://gazebosim.org/docs/harmonic/comparison/) | Estado de migración de sensores y plugins entre Classic y Gazebo Sim. |
| [Mapeado-con-Drones: mundo de la casa](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/blob/main/simulacion/simulacion_dron/worlds/house_1.world) | World Gazebo Classic que se usará como referencia para preparar el escenario de Harmonic. |
| [Mapeado-con-Drones: perfil de trayectoria con GT](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/blob/main/simulacion/simulacion_dron/config/mission_profiles/trajectory_gt_orb.yaml) | Configuración de misión que declara `navigation_source: gt`; ayuda a planificar la referencia de evaluación. |

### 4.2. Cámaras, IMU y sincronización simuladas

Gazebo Harmonic puede producir imágenes, profundidad y mediciones IMU mediante sensores y sistemas de simulación. ROS 2 no consume automáticamente todos los tópicos de Gazebo Transport: el bridge `ros_gz` traduce mensajes compatibles, y cada tipo debe comprobarse en la versión instalada.

Para monocular se necesita una stream de imagen. Estéreo requiere dos cámaras calibradas con una relación espacial conocida y datos temporalmente compatibles. RGB-D exige que depth corresponda a la imagen RGB y tenga encoding/unidades que el wrapper pueda convertir a la entrada esperada. Visual-inercial suma una stream de IMU con marco, timestamp, tasa y unidades. Configurar cada sensor en SDF no prueba que ORB-SLAM3 reciba datos válidos.

El ordenador tiene ROS 2 Jazzy y Gazebo Sim 8.15.0 Harmonic instalados. La documentación local indica que `ros_gz` aún no está compilado en esta instalación; por ello el puente y sus launch/spawn tools no están disponibles todavía. La primera fase práctica tendrá que resolver esa dependencia y verificar los mensajes antes de ejecutar el wrapper. No se dan comandos o resultados como si esa ruta ya funcionara.

El reloj de simulación puede avanzar en `use_sim_time`; los nodos deben usarlo consistentemente cuando se comparan headers y TF. `frame_id` debe identificar el marco real del sensor y corresponder a la transformación estática montada en el dron. Un mensaje con frecuencia plausible aún puede contener una fecha, optical frame o escala incorrectos.

**TODO — Workspace ROS 2:** configurar sensors/bridge y probar visualización aislada de imagen, estéreo, depth e IMU. El ejercicio registrará `header.stamp`, `frame_id`, encoding, frecuencia y diferencias temporales de los pares antes de arrancar SLAM.

**TODO — Figura de flujo temporal:** cámara izquierda/derecha, depth/color e IMU con sus timestamps y marcos; mostrará qué mediciones se agrupan para cada llamada.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Que Gazebo publique implica que ROS lo recibe | Comprobar bridge, tipo ROS, contenido del mensaje y QoS. |
| Reutilizar frame de una cámara genérica | Comparar `frame_id` y TF con el modelo y orientación óptica real. |
| Emparejar cámaras o depth por frecuencia nominal solamente | Comparar timestamps por mensaje y validar registro/calibración. |
| Confiar en IMU simulada porque aparece en un topic | Revisar marco, unidades, orientación/axes, timestamps y tasas efectivas. |

#### 💡 Resumen

- Definir sensores, exponerlos a ROS y alimentar el wrapper son pasos diferentes.
- Sincronización, encoding, escala y TF forman parte de la validez del experimento.
- Primero se verifica la interfaz del sensor; después se evalúa SLAM.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Sensores y observabilidad](SLAM-visual-con-ORB-SLAM3#12-sensores-escala-y-observabilidad) | Razona qué información aporta cada modalidad. |
| [Wrapper ROS 2](SLAM-visual-con-ORB-SLAM3#31-wrapper-nodos-y-flujo-de-datos) | Explica quién sincroniza y convierte los mensajes. |
| [TF2](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Tf2.html) | Mantiene transformaciones entre frames en el tiempo. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Gazebo Harmonic: sensores](https://gazebosim.org/docs/harmonic/sensors/) | Configuración de sensores en Gazebo Sim, incluido IMU. |
| [Gazebo Harmonic: integración ROS 2](https://gazebosim.org/docs/harmonic/ros2_integration/) | Función y limitaciones de `ros_gz_bridge`. |
| [Gazebo/ROS compatibility](https://gazebosim.org/docs/harmonic/ros_installation/) | Combinación recomendada Jazzy–Harmonic. |

## 5. Pruebas por modalidad

Una modalidad se considera probada cuando se verifica la cadena completa: sensor en Gazebo → tópico ROS → conversión/sincronización del wrapper → llamada al modo de ORB-SLAM3 → salida inspeccionable. La biblioteca upstream enumera seis valores de sensor; los nodos y launch del wrapper del proyecto de referencia tienen una matriz diferente. Se registrará cada diferencia en vez de asumir equivalencia.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["5.1 Monocular"] --> E["5.4 Visual-inercial"]
    B["5.2 Estéreo"] --> E
    C["5.3 RGB-D"] --> E
    D["Mismo mundo/ruta"] --> A
    D --> B
    D --> C
    D --> E
    click A "#51-monocular" "Una cámara"
    click B "#52-estereo" "Par calibrado"
    click C "#53-rgb-d" "Color y profundidad"
    click E "#54-visual-inercial" "Visual más IMU"
```

### 5.1. Monocular

El modo monocular procesa una imagen cada vez. Durante la inicialización, el sistema necesita suficientes observaciones y paralaje para establecer una estructura útil. La escala global no queda determinada solo por la secuencia monocular; por tanto la comparación con Gazebo debe permitir la alineación de escala apropiada y declararla.

**TODO — Workspace `gazebo`:** publicar una cámara, ejecutar una trayectoria de la casa y guardar salida del wrapper. Revisar inicialización, continuidad de pose, GUI/RViz2 y estimación frente a ground truth. La prueba no alimentará pose simulada al nodo.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Comparar coordenadas monoculares directamente con metros de Gazebo | Declarar alineamiento Sim(3) u otro protocolo permitido. |
| Interpretar ausencia de puntos como trayectoria estacionaria | Tratar tracking perdido como dato ausente/estado de fallo. |

#### 💡 Resumen

Monocular permite estudiar tracking y mapa a partir de una sola vista temporal, con ambigüedad de escala y necesidad de inicialización no degenerada.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Escala y observabilidad](SLAM-visual-con-ORB-SLAM3#12-sensores-escala-y-observabilidad) | Explica el límite métrico. |
| [ATE/RPE y alineamiento](ORB-SLAM3-evaluacion-y-trabajo-final#72-alineamiento-ate-y-rpe) | Define una comparación válida. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 `System.h`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | `MONOCULAR` y `IMU_MONOCULAR`; contrato de `TrackMonocular`. |

### 5.2. Estéreo

El estéreo utiliza dos vistas con calibración conocida. Correspondencias entre imagen izquierda y derecha proporcionan disparidad; con intrínsecos y baseline se estima profundidad. ORB-SLAM3 espera imágenes sincronizadas y rectificadas en `TrackStereo`; un wrapper puede rectificarlas antes o configurar el sistema para hacerlo según la modalidad/cámara.

**TODO — Workspace `gazebo`:** publicar y visualizar el par; comprobar timestamps, dimensiones, rectificación, baseline y configuración. Ejecutar misma ruta y guardar pose/mapa. Una figura de las dos cámaras y sus ejes enlazará con estéreo de Visión 2D.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Intercambiar izquierda/derecha | Comparar nombres, extrínsecos y dirección de disparidad. |
| Configurar rectificación dos veces o ninguna | Seguir el flujo real desde Gazebo hasta `TrackStereo`. |
| Interpretar escala métrica como ausencia de error | Revisar calibration, baseline, timestamps y errores de profundidad. |

#### 💡 Resumen

Estéreo puede aportar profundidad métrica, pero requiere geometría calibrada y pares temporales/geométricos consistentes.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración estéreo y rectificación](Vision-2D-movimiento-y-estereo#8-geometria-multivista-estereo-y-profundidad) | Fundamento de la entrada estéreo. |
| [Tópicos y sincronización](#42-camaras-imu-y-sincronizacion-simuladas) | Verifica el stream antes del estimador. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [API `System.h`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | `TrackStereo` requiere imágenes sincronizadas y rectificadas. |

### 5.3. RGB-D

RGB-D aporta imagen de color y un mapa de profundidad registrado a ella. A diferencia del estéreo, la profundidad procede del sensor/configuración RGB-D simulada, no de buscar disparidad entre el par de cámaras en ORB-SLAM3. Registro, encoding y escala deben convertirse al contrato de entrada esperado.

La API de ORB-SLAM3 documenta depth como matriz `CV_32F`; profundidad mal escalada puede producir un mapa con proporciones incorrectas aunque la imagen parezca normal. Píxeles sin medición y discontinuidades también afectan triangulación/mapa.

**TODO — Workspace `gazebo`:** publicar color/depth, visualizar ambos y comprobar alineación, encoding y unidades antes de ejecutar. Guardar una captura de entrada y salida de mapa disperso.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que depth está alineado porque las dimensiones coinciden | Comprobar extrínsecos, proyección y correspondencia en escena. |
| Pasar milímetros como metros o viceversa | Verificar escala del mensaje y conversión del wrapper. |
| Confundir missing depth con cero métrico | Identificar la convención de inválidos que usa el sensor y conversor. |

#### 💡 Resumen

RGB-D entrega profundidad asociada a imagen, pero el registro y las unidades forman parte de la calibración.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Procesamiento RGB-D en Nubes de Puntos](Nubes-de-puntos-con-Open3D) | Relaciona depth con geometría 3D. |
| [Contrato `TrackRGBD`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Define formato esperado de imagen y depth. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [API `System.h`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Depth debe estar registrado al RGB y se recibe como `CV_32F`. |
| [Gazebo Harmonic: sensores](https://gazebosim.org/docs/harmonic/sensors/) | Sensores simulados que se pueden incorporar al modelo. |

### 5.4. Visual-inercial

Visual-inercial combina una modalidad visual con muestras IMU. La IMU aporta movimiento angular y aceleración a mayor frecuencia; la cámara observa estructura y restringe deriva. El estado incluye variables adicionales y los sensores deben calibrarse en espacio y tiempo.

La biblioteca upstream declara `IMU_MONOCULAR`, `IMU_STEREO` e `IMU_RGBD` y permite pasar medidas IMU a las llamadas `Track*`. El README oficial describe ejemplos ROS para mono-inercial y estéreo-inercial, entre otros. Esto no significa que el wrapper de referencia implemente los tres modos: su README solo enumera MONO, STEREO, RGBD y STEREO-INERTIAL, y su árbol actual contiene nodos mono, estéreo, RGB-D y estéreo-inercial. Mono-inercial o RGB-D-inercial podrían requerir adaptación. La matriz final se fijará después de inspeccionar y compilar el wrapper en Jazzy.

**TODO — Workspace `gazebo`:** probar primero el caso visual-inercial que el wrapper pueda ejecutar sin ambigüedad; registrar IMU, cámara, transformaciones y sincronización. Extender a otros modos solo tras acordar cambios del wrapper y validar la cadena completa.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Integrar aceleración como pose absoluta | Tratar IMU como medición con bias/incertidumbre y fusionarla con visión. |
| Usar rates altos como sustituto de sincronización | Revisar timestamps y cámara-IMU extrinsics. |
| Dar por disponible RGB-D-inercial por existir enum | Verificar implementación de tracking, wrapper, launch y configuración. |

#### 💡 Resumen

- La IMU complementa observaciones visuales, pero añade variables y calibraciones.
- Upstream, ejemplos ROS y wrapper pueden soportar conjuntos distintos de modos.
- Se probarán únicamente combinaciones ejecutables con entradas y referencias coherentes.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Observabilidad de IMU](SLAM-visual-con-ORB-SLAM3#12-sensores-escala-y-observabilidad) | Explica qué aporta y bajo qué límites. |
| [Configuración cámara-IMU](ORB-SLAM3-evaluacion-y-trabajo-final#61-parametros-y-calibracion-por-modalidad) | Da marco, extrínsecos y tiempos. |
| [EuRoC MAV](https://projects.asl.ethz.ch/datasets/euroc-mav/) | Referencia externa con estéreo, IMU sincronizada y ground truth. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [API `System.h`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Enumera variantes IMU y firmas para pasar medidas. |
| [README oficial de ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/README.md) | Ejemplos y modos ROS que documenta upstream. |
| [README wrapper de referencia](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/blob/main/dron/orbslam3_ros2/README.md) | Modos anunciados por la adaptación del proyecto. |

---

## 🧭 Navegación

- ⬅️ [Fundamentos y arquitectura](SLAM-visual-con-ORB-SLAM3)
- ➡️ [Evaluación y Trabajo Final](ORB-SLAM3-evaluacion-y-trabajo-final)
- 🏠 [Inicio de esta wiki](Home)
