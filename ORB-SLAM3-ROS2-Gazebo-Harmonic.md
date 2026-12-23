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

### 4.1. Dron, edificio y trayectoria de referencia

Gazebo simula un dron dinámico de cuatro rotores y ORB-SLAM3 estima pose usando imagen y/o IMU. La odometría del simulador sirve para controlar y registrar ground truth, pero no se entrega al estimador. La ruta se elige con `Publish Point` en RViz; el controlador conserva altura/yaw y crea una referencia cúbica hacia el destino. Para cerrar un bucle hará falta una ruta que vuelva a una región observada.

Se adaptan House 1 y sensores del laboratorio a Gazebo Harmonic. El dron integra los sistemas nativos `MulticopterVelocityControl`, `MulticopterMotorModel` y `OdometryPublisher`; no se usa el plugin Classic del proyecto Mapeado-con-Drones. El launch, el bridge y el controlador están en el paquete existente `orbslam3_ros2` y no se agrega otro paquete. Una prueba con ORB-SLAM3 en modo monocular llegó al punto seleccionado `(-8,-8)` desde el inicio aproximado `(-10,-10)`; Gazebo reportó al final `(-8.01,-8.01,0.82)` y el wrapper observó tracking 2. Esto comprueba esa corrida, no precisión de SLAM ni todos los modos.

El [README del laboratorio](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Ejercicios/1_El_Problema_De_Slam_Visual/README.md) explica el launch y cómo seleccionar destinos. La odometría de `/orbslam3_drone/odometry` es ground truth; las publicaciones `/orbslam3/pose` y `/orbslam3/trajectory` son salidas del estimador.

**TODO — Figura del escenario:** anotar edificio, fachada, posición de cámara, ruta de prueba y frames para comprobar que el movimiento queda fuera de la casa.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Conectar ground truth al estimador | Mantener productores separados |
| Copiar plugins Classic directamente | Adaptar y probar cada sistema en Harmonic |
| Llamar cierre de bucle a una ruta sin revisita | Volver a una zona observada y verificar el evento |

#### 💡 Resumen

Gazebo aporta escena, sensores y referencia independiente. La ruta lineal de smoke test no demuestra cierre.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [House 1](https://app.gazebosim.org/OpenRobotics/fuel/models/House%201) | Modelo seleccionado |
| [Mapeado-con-Drones](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones) | Referencia selectiva del dron y movimiento |
| [Evaluación](ORB-SLAM3-evaluacion-y-trabajo-final#7-evaluacion-de-trayectoria-y-mapa) | Compara estimación y referencia |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Gazebo Harmonic: comparación con Classic](https://gazebosim.org/docs/harmonic/comparison/) | Diferencias de versiones |
| [House 1 de Gazebo Fuel](https://app.gazebosim.org/OpenRobotics/fuel/models/House%201) | Modelo fuente |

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

El wrapper local implementa y carga los tres modos visual-inerciales. En las pruebas con Gazebo y movimiento dinámico, todos llegaron a tracking `OK (2)` durante parte de la ejecución, pero reiniciaron el mapa repetidamente cuando la aceleración no bastó para inicializar el IMU. Mono-inercial terminó una ejecución en estado 1; RGB-D-inercial informó `not enough acceleration`; estéreo-inercial mantuvo tracking durante la ruta probada, con reinicios por movimiento insuficiente. No se consideran validados de forma estable.

El wrapper espera al menos dos medidas IMU entre imágenes antes de llamar a ORB-SLAM3 y descarta pares de cámara con timestamps no crecientes. La preintegración necesita muestras adyacentes; este filtro evita intervalos vacíos en el wrapper, pero no sustituye una trayectoria con excitación suficiente.

| Modo | Resultado observado | Captura Pangolin |
|---|---|---|
| `mono_imu` | Tracking 2 intermitente; pérdida/reinicio del mapa y estado 1 al final de una corrida. | [Ver captura](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_mono_imu_pangolin.png) |
| `stereo_imu` | Tracking 2 durante la ruta; reinicios repetidos por movimiento insuficiente. | [Ver captura](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_stereo_imu_pangolin.png) |
| `rgbd_imu` | Reinicio del mapa, mensaje `not enough acceleration` y estado 1. | [Ver captura](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_rgbd_imu_pangolin.png) |

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Dar por validado el modo al ver tracking 2 unos instantes | Mantener movimiento excitante y observar reinicios/estado durante todo el recorrido. |
| Usar rates altos como sustituto de sincronización | Revisar timestamps y extrínsecos cámara-IMU. |
| Interpretar la preintegración como navegación robusta | Validar calibración, excitación y continuidad del mapa. |

#### 💡 Resumen

- La IMU complementa observaciones visuales, pero añade variables y calibraciones.
- Las tres combinaciones compilan y procesan datos, aunque la trayectoria probada no sostiene una inicialización estable.
- Cada variante necesita validación independiente con movimiento suficiente.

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
