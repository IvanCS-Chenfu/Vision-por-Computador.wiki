# 🧪 ORB-SLAM3 — Gazebo Harmonic, sensores y pruebas

> Esta hoja describe escenario, sensores, YAML y experimentos. La teoría enlaza con [Fundamentos y funcionamiento](SLAM-visual-con-ORB-SLAM3); la calibración se explica aquí, antes de las pruebas.

⬅️ [Instalación, fundamentos e integración](SLAM-visual-con-ORB-SLAM3) · ➡️ [Diagnóstico y evaluación](ORB-SLAM3-evaluacion-y-trabajo-final)

## 📑 Índice de esta hoja

- [4. Laboratorio en Gazebo Harmonic](#4-laboratorio-en-gazebo-harmonic)

  - [4.1. Dron, edificio y trayectoria de referencia](#41-dron-edificio-y-trayectoria-de-referencia)

  - [4.2. Sensores simulados, tópicos y sincronización](#42-sensores-simulados-topicos-y-sincronizacion)

  - [4.3. YAML de cámara, estéreo, profundidad e IMU](#43-yaml-de-camara-estereo-profundidad-e-imu)

- [5. Pruebas por modalidad y cierre de bucle](#5-pruebas-por-modalidad-y-cierre-de-bucle)

  - [5.1. Prueba monocular](#51-prueba-monocular)

  - [5.2. Prueba estéreo](#52-prueba-estereo)

  - [5.3. Prueba RGB-D](#53-prueba-rgb-d)

  - [5.4. Pruebas visual-inerciales](#54-pruebas-visual-inerciales)

  - [5.5. Revisitación y cierre de bucle](#55-revisitacion-y-cierre-de-bucle)

## 4. Laboratorio en Gazebo Harmonic

El laboratorio mantiene edificio y dron mientras cambia las entradas del estimador. El mundo del proyecto de referencia es de Gazebo Classic y debe adaptarse; no se presuponen compatibles sus plugins, nombres ni interfaces Foxy.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["4.1 Casa, dron y referencia"] --> B["4.2 Sensores, topics y tiempo"]
    B --> C["4.3 YAML y geometría"]
    C --> D["5 Pruebas"]
    click A "#41-dron-edificio-y-trayectoria-de-referencia" "Escenario"
    click B "#42-sensores-simulados-topicos-y-sincronizacion" "Entradas ROS"
    click C "#43-yaml-de-camara-estereo-profundidad-e-imu" "Parámetros"
    click D "#5-pruebas-por-modalidad-y-cierre-de-bucle" "Experimentos"
```

### 4.1. Dron, edificio y trayectoria de referencia

Gazebo simula un dron dinámico de cuatro rotores y ORB-SLAM3 estima pose usando imagen y/o IMU. `OdometryPublisher` expone la pose y velocidad Ground Truth de Gazebo en `/orbslam3_drone/odometry`; el controlador las usa como realimentación, pero no las entrega al estimador. La ruta se elige con `Publish Point` en RViz; el controlador C++ usa `lib_tray::GenTrayPol3` para generar un tramo cúbico de 20 s, calcula fuerza/torque a partir del error de pose y velocidad, y ordena los motores por velocidad angular. La ruta de comprobación fue `(-6,-10,1,90°) → (6,-10,1,90°)`; ambas metas se alcanzaron y ORB-SLAM3 mantuvo tracking 2 en esa corrida. Para cerrar un bucle hará falta una ruta que vuelva a una región observada.

Se adaptan House 1 y sensores del laboratorio a Gazebo Harmonic. El dron usa `MulticopterMotorModel` y `OdometryPublisher`; no se usa el plugin Classic del proyecto Mapeado-con-Drones. El launch, el bridge y el controlador están en el paquete existente `orbslam3_ros2` y no se agrega otro paquete. En la prueba monocular de la trayectoria de 20 s por tramo, Ground Truth registró `(-6.01,-10.00,1.00)` y `(5.96,-10.00,1.00)`, con yaw de 90° en ambos puntos. ORB-SLAM3 mantuvo tracking 2 durante esa corrida. Esto comprueba esa ejecución, no precisión de SLAM ni todos los modos.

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

### 4.2. Sensores simulados, tópicos y sincronización

La cadena que se valida es sensor SDF → Gazebo Transport → bridge → tópico ROS 2 → wrapper. En el laboratorio los nombres de entrada previstos son:

| Familia | Tópicos ROS 2 |
|---|---|
| Monocular | /camera/mono/image_raw |
| Estéreo | /camera/left/image_raw y /camera/right/image_raw |
| RGB-D | /camera/rgbd/image y /camera/rgbd/depth_image |
| IMU | /camera/imu, junto con una entrada visual |

El estéreo necesita frames y timestamps compatibles; RGB-D requiere que profundidad corresponda a píxeles de color y conserve encoding/unidades; la IMU necesita marco, ejes, frecuencia y tiempo coherentes. Que un sensor exista en Gazebo no demuestra que ORB-SLAM3 reciba datos válidos. El reloj simulado debe usarse consistentemente.

**TODO — Inspección ROS:** registrar tipo, frecuencia real, header.stamp, frame_id, encoding/QoS y diferencia temporal entre pares antes de ejecutar SLAM.

**TODO — Diagrama temporal:** mostrar imágenes izquierda/derecha, color/depth e IMU con tiempos y frames para explicar cómo se agrupan las entradas.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Ver tópico Gazebo y suponer que ROS lo recibe | Comprobar bridge y muestras ROS |
| Emparejar cámaras por frecuencia nominal | Revisar timestamps |
| Suponer depth registrado porque coincide resolución | Validar geometría |
| Considerar calibrada una IMU publicada | Revisar ejes, unidades, frame y tiempo |

#### 💡 Resumen

Publicar en Gazebo, transportar por ROS y entregar entradas válidas al estimador son pasos distintos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Wrapper ROS 2](SLAM-visual-con-ORB-SLAM3#31-biblioteca-wrapper-nodos-y-topicos) | Recibe y convierte mensajes |
| [YAML de sensores](#43-yaml-de-camara-estereo-profundidad-e-imu) | Describe sensores |
| [TF2 Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Tf2.html) | Mantiene transformaciones |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Gazebo Harmonic: sensores](https://gazebosim.org/docs/harmonic/sensors/) | Sensores simulados |
| [Gazebo Harmonic: ROS 2](https://gazebosim.org/docs/harmonic/ros2_integration/) | Bridge y mensajes |
| [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/) | Interfaces ROS |

### 4.3. YAML de cámara, estéreo, profundidad e IMU

Los YAML de ORB-SLAM3 describen el modelo que el algoritmo supone. Intrínsecos, distorsión y resolución deben corresponder a la cámara; estéreo requiere baseline/extrínsecos; RGB-D, escala y registro; visual-inercial, extrínsecos cámara-IMU, unidades y sincronización. Los valores deben ser coherentes con SDF, CameraInfo/TF y mensajes recibidos.

No existe un archivo intercambiable entre cámaras o resoluciones. Un YAML parseable no certifica que describa el sensor. Se separa validación estructural de validación geométrica.

**TODO — Tabla YAML:** explicar campo, significado, unidad, modalidad, fuente del valor y comprobación para enseñar qué debe cambiar al modificar la cámara.

**TODO — Verificador:** comprobar estructura, resolución, matrices y campos requeridos; dejar claro que no certifica exactitud física.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Copiar YAML de otra cámara | Asociar archivo, modelo y resolución |
| Invertir extrínsecos | Declarar marcos y dirección |
| Mezclar milímetros y metros | Comprobar unidad de profundidad |
| Dar YAML válido por calibración correcta | Separar parseo, coherencia y validación geométrica |

#### 💡 Resumen

La configuración debe coincidir con SDF, topics y wrapper; los valores se revisan por etapas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración en Visión 2D](Vision-2D-geometria-y-caracteristicas#53-calibracion-y-correccion-de-distorsion) | Intrínsecos y distorsión |
| [Geometría estéreo](Vision-2D-movimiento-y-estereo#8-geometria-multivista-estereo-y-profundidad) | Baseline y rectificación |
| [Visual-inercial](SLAM-visual-con-ORB-SLAM3#23-funcionamiento-segun-la-modalidad-del-sensor) | Extrínsecos y sincronía |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial de calibración ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/Calibration_Tutorial.pdf) | Settings y calibración |
| [Ejemplos ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/master/Examples) | Configuración por modalidad |
| [TF2 Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Tf2.html) | Relaciones entre frames |

## 5. Pruebas por modalidad y cierre de bucle

Todas las pruebas documentan versiones, escena, ruta y entradas. La primera ejecución del apartado 1 solo acredita arranque; aquí se comparan entradas, continuidad y salida.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["5.1 Mono"] --> E["5.5 Revisita"]
    B["5.2 Estéreo"] --> E
    C["5.3 RGB-D"] --> E
    D["5.4 Visual-inercial"] --> E
    E --> F["Vídeo RViz2"]
    click A "#51-prueba-monocular" "Una cámara"
    click B "#52-prueba-estereo" "Par calibrado"
    click C "#53-prueba-rgb-d" "Color y depth"
    click D "#54-pruebas-visual-inerciales" "Combinaciones IMU"
    click E "#55-revisitacion-y-cierre-de-bucle" "Comprobar loop"
    click F "#55-revisitacion-y-cierre-de-bucle" "Vídeo"
```

### 5.1. Prueba monocular

Se observa inicialización, continuidad de pose, puntos y escala. En la ruta actual mono inicializó 185 MapPoints y mantuvo tracking 2 durante la observación posterior. Es un resultado de esa corrida, no una garantía de precisión.

**TODO — Evidencia:** captura GUI/RViz2 con entrada, salida, estado y marco identificados, junto con comandos reproducibles.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Comparar coordenadas arbitrarias con metros | Declarar alineamiento y escala |
| Interpretar ausencia de puntos como parada | Consultar estado y mensajes |

#### 💡 Resumen

Monocular estima desde secuencia visual y conserva ambigüedad global de escala.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Modalidad monocular](SLAM-visual-con-ORB-SLAM3#23-funcionamiento-segun-la-modalidad-del-sensor) | Explica la entrada |
| [ATE/RPE](ORB-SLAM3-evaluacion-y-trabajo-final#72-alineamiento-ate-y-rpe) | Evalúa trayectoria |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Modos visuales |

### 5.2. Prueba estéreo

Se comprueban par temporal, calibración, rectificación, tracking y salida. En la ruta actual estéreo llegó a estado 2 durante la observación posterior; ese estado no mide error de pose.

**TODO — Evidencia:** captura del par y salida de ORB-SLAM3; registrar configuración y observaciones de la corrida.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Intercambiar cámaras | Verificar nombres y baseline |
| Evaluar sin rectificación | Comprobar flujo real |
| Tratar tracking válido como exactitud | Medir frente a referencia |

#### 💡 Resumen

El par aporta restricción métrica si geometría y tiempos son coherentes.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Estéreo en Visión 2D](Vision-2D-movimiento-y-estereo#8-geometria-multivista-estereo-y-profundidad) | Fundamento |
| [YAML estéreo](#43-yaml-de-camara-estereo-profundidad-e-imu) | Parámetros |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [System.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Contrato estéreo |

### 5.3. Prueba RGB-D

Se comprueban registro de depth, encoding, escala y valores inválidos. En la corrida actual RGB-D creó 1101 MapPoints y se mantuvo en estado 2 durante la observación posterior. El recuento depende de esta escena y configuración.

**TODO — Evidencia RGB-D:** imagen de color/depth y salida de tracking en una misma ejecución, con encoding y conversión anotados.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Depth con otra unidad | Verificar factor de conversión |
| Profundidad sin registrar | Comprobar geometría |
| Usar conteo como calidad directa | Añadir tracking y evaluación |

#### 💡 Resumen

RGB-D aporta profundidad registrada cuya semántica debe conservarse hasta el estimador.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D) | Profundidad y geometría |
| [YAML de depth](#43-yaml-de-camara-estereo-profundidad-e-imu) | Escala y registro |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [System.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Entrada RGB-D |
| [Gazebo sensores](https://gazebosim.org/docs/harmonic/sensors/) | Sensores simulados |

### 5.4. Pruebas visual-inerciales

Se probaron mono+IMU, estéreo+IMU y RGB-D+IMU con el modelo dinámico. Los tres llegan a tracking `OK (2)` durante parte de las ejecuciones, pero las modalidades inerciales reinician el mapa repetidamente cuando la aceleración disponible no basta para inicializar el IMU. Mono+IMU terminó una ejecución en estado 1; RGB-D+IMU informó `not enough acceleration`; estéreo+IMU mantuvo tracking durante la ruta probada, con reinicios por movimiento insuficiente. No se consideran validados de forma estable.

El wrapper descarta pares de cámara con timestamps no crecientes y espera a tener al menos dos medidas IMU entre imágenes antes de llamar a ORB-SLAM3, porque su preintegrador necesita muestras adyacentes. La corrección evita pasar intervalos IMU vacíos al arranque; no sustituye una trayectoria con excitación suficiente.

| Modo | Resultado observado | Captura Pangolin |
|---|---|---|
| `mono_imu` | Tracking 2 intermitente; pérdida/reinicio del mapa y estado 1 al final de una corrida. | [Ver captura](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_mono_imu_pangolin.png) |
| `stereo_imu` | Tracking 2 durante la ruta; reinicios repetidos por movimiento insuficiente. | [Ver captura](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_stereo_imu_pangolin.png) |
| `rgbd_imu` | Reinicio del mapa, mensaje `not enough acceleration` y estado 1. | [Ver captura](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_rgbd_imu_pangolin.png) |

Las modalidades visuales `mono`, `stereo` y `rgbd` mantuvieron tracking `OK (2)` durante las pasadas probadas. El README del laboratorio enlaza sus seis capturas y sus resultados observados.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer soporte porque existe un enum | Verificar biblioteca, wrapper y launch |
| Dar por calibrada una IMU porque arranca | Comprobar extrínsecos y tiempos |
| Dar por validado el modo al ver tracking 2 unos instantes | Mantener una trayectoria excitante y observar reinicios/estado durante todo el recorrido |

#### 💡 Resumen

Cada combinación visual-inercial necesita excitación suficiente y validación independiente.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Visual-inercial](SLAM-visual-con-ORB-SLAM3#23-funcionamiento-segun-la-modalidad-del-sensor) | Teoría |
| [Fallos sensoriales](ORB-SLAM3-evaluacion-y-trabajo-final#62-problemas-de-sensores-y-sincronizacion) | Diagnóstico |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Integración visual-inercial |
| [System.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Modos upstream |
| [Wrapper de referencia](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/tree/main/dron/orbslam3_ros2) | Alcance de esa implementación |

### 5.5. Revisitación y cierre de bucle

Una ruta de revisitación debe regresar a un lugar observado después de recorrer suficiente distancia. Volver al punto inicial no demuestra que el algoritmo haya aceptado el cierre. Se debe verificar detección, comprobación geométrica y cambio de mapa/pose con evidencia del sistema.

El vídeo previsto en RViz2 mostrará trayectoria, puntos/keyframes disponibles y revisita. Mantendrá separadas pose estimada y referencia Gazebo; solo afirmará cierre si el evento está confirmado.

**TODO — Ruta y vídeo:** diseñar ruta exterior que vuelva a la fachada, verificar si ORB-SLAM3 cierra el bucle y preparar guion. Si no se confirma, describir la revisita sin atribuir una corrección.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Declarar cierre por volver al inicio | Comprobar evento y geometría |
| Inferir corrección por aspecto de RViz | Revisar evidencia de ORB-SLAM3 |
| Mezclar estimación y GT en una trayectoria | Separar estilos y productores |

#### 💡 Resumen

Una ruta cerrada permite intentar loop closure; el cierre es una decisión verificada del estimador.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [BoW y Atlas](SLAM-visual-con-ORB-SLAM3#25-bow-reconocimiento-de-lugares-y-atlas) | Explicación teórica |
| [Evaluación](ORB-SLAM3-evaluacion-y-trabajo-final#7-evaluacion-de-trayectoria-y-mapa) | Mide el cambio |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Reconocimiento y corrección de mapas |

---

## 🧭 Navegación

- ⬅️ [Instalación, fundamentos e integración](SLAM-visual-con-ORB-SLAM3)
- ➡️ [Diagnóstico y evaluación](ORB-SLAM3-evaluacion-y-trabajo-final)
- 🏠 [Inicio de esta wiki](Home)
