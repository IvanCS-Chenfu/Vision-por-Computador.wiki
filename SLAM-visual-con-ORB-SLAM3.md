# 🧭 SLAM visual con ORB-SLAM3 — Instalación, fundamentos e integración

> Primero se instala y observa una ejecución; después se explica el problema, el sistema, el wrapper y cómo comparar sus salidas. Las explicaciones que recorren clases y métodos concretos se completarán al trabajar cada subapartado.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Requisitos | Calibración, características, matching y estéreo de Visión 2D; marcos y transformaciones de Nubes de Puntos |
| Resultado | Explicar ORB-SLAM3, ejecutar una configuración validada y distinguir pose, mapa y referencia de Gazebo |

## 🧭 Antes de leer

El tema estudia una biblioteca existente, un wrapper ROS 2 y su integración con Gazebo. No implementa SLAM desde cero. Para ORB, descriptores y matching enlaza con [Visión 2D](Vision-2D-geometria-y-caracteristicas); para marcos y geometría dispersa enlaza con [Nubes de puntos con Open3D](Nubes-de-puntos-con-Open3D).

Del proyecto [Mapeado-con-Drones](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones) se consultan selectivamente el dron, la casa y el movimiento de referencia. No se trasladan su control autónomo, sistema multidron ni backend de mapa global. La ground truth de Gazebo se reserva para comparar; no se alimenta a ORB-SLAM3.

## 📑 Índice maestro del tema

- [1. Instalación de ORB-SLAM3 y del wrapper ROS 2](#1-instalacion-de-orb-slam3-y-del-wrapper-ros-2)

  - [1.1. Organización del repositorio e instalación de ORB-SLAM3](#11-organizacion-del-repositorio-e-instalacion-de-orb-slam3)

  - [1.2. Instalación y compilación del wrapper ROS 2](#12-instalacion-y-compilacion-del-wrapper-ros-2)

  - [1.3. Primera ejecución y comprobación visual](#13-primera-ejecucion-y-comprobacion-visual)

- [2. Fundamentos y funcionamiento de ORB-SLAM3](#2-fundamentos-y-funcionamiento-de-orb-slam3)

  - [2.1. Odometría visual, mapa y deriva](#21-odometria-visual-mapa-y-deriva)

  - [2.2. Flujo de procesamiento y tracking con ORB](#22-flujo-de-procesamiento-y-tracking-con-orb)

  - [2.3. Funcionamiento según la modalidad del sensor](#23-funcionamiento-segun-la-modalidad-del-sensor)

  - [2.4. Keyframes, MapPoints y covisibilidad](#24-keyframes-mappoints-y-covisibilidad)

  - [2.5. BoW, reconocimiento de lugares y Atlas](#25-bow-reconocimiento-de-lugares-y-atlas)

- [3. Wrapper ROS 2, API ampliada y visualización](#3-wrapper-ros-2-api-ampliada-y-visualizacion)

  - [3.1. Biblioteca, wrapper, nodos y tópicos](#31-biblioteca-wrapper-nodos-y-topicos)

  - [3.2. Ampliar ORB-SLAM3 para exponer información interna](#32-ampliar-orb-slam3-para-exponer-informacion-interna)

  - [3.3. Marcos de coordenadas y visualización en RViz2](#33-marcos-de-coordenadas-y-visualizacion-en-rviz2)

- [4. Laboratorio en Gazebo Harmonic](ORB-SLAM3-ROS2-Gazebo-Harmonic#4-laboratorio-en-gazebo-harmonic)

  - [4.1. Dron, edificio y trayectoria de referencia](ORB-SLAM3-ROS2-Gazebo-Harmonic#41-dron-edificio-y-trayectoria-de-referencia)

  - [4.2. Sensores simulados, tópicos y sincronización](ORB-SLAM3-ROS2-Gazebo-Harmonic#42-sensores-simulados-topicos-y-sincronizacion)

  - [4.3. YAML de cámara, estéreo, profundidad e IMU](ORB-SLAM3-ROS2-Gazebo-Harmonic#43-yaml-de-camara-estereo-profundidad-e-imu)

- [5. Pruebas por modalidad y cierre de bucle](ORB-SLAM3-ROS2-Gazebo-Harmonic#5-pruebas-por-modalidad-y-cierre-de-bucle)

  - [5.1. Prueba monocular](ORB-SLAM3-ROS2-Gazebo-Harmonic#51-prueba-monocular)

  - [5.2. Prueba estéreo](ORB-SLAM3-ROS2-Gazebo-Harmonic#52-prueba-estereo)

  - [5.3. Prueba RGB-D](ORB-SLAM3-ROS2-Gazebo-Harmonic#53-prueba-rgb-d)

  - [5.4. Pruebas visual-inerciales](ORB-SLAM3-ROS2-Gazebo-Harmonic#54-pruebas-visual-inerciales)

  - [5.5. Revisitación y cierre de bucle](ORB-SLAM3-ROS2-Gazebo-Harmonic#55-revisitacion-y-cierre-de-bucle)

- [6. Diagnóstico mediante fallos controlados](ORB-SLAM3-evaluacion-y-trabajo-final#6-diagnostico-mediante-fallos-controlados)

  - [6.1. Calidad visual y textura](ORB-SLAM3-evaluacion-y-trabajo-final#61-calidad-visual-y-textura)

  - [6.2. Problemas de sensores y sincronización](ORB-SLAM3-evaluacion-y-trabajo-final#62-problemas-de-sensores-y-sincronizacion)

- [7. Evaluación de trayectoria y mapa](ORB-SLAM3-evaluacion-y-trabajo-final#7-evaluacion-de-trayectoria-y-mapa)

  - [7.1. Marcos y archivos de trayectoria](ORB-SLAM3-evaluacion-y-trabajo-final#71-marcos-y-archivos-de-trayectoria)

  - [7.2. Alineamiento, ATE y RPE](ORB-SLAM3-evaluacion-y-trabajo-final#72-alineamiento-ate-y-rpe)

  - [7.3. Continuidad del tracking y mapa disperso](ORB-SLAM3-evaluacion-y-trabajo-final#73-continuidad-del-tracking-y-mapa-disperso)

- [8. Trabajo Final](ORB-SLAM3-evaluacion-y-trabajo-final#8-trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["1. Instalar y observar"] --> B["2. Entender el sistema"]
    B --> C["3. Exponer y visualizar datos"]
    C --> D["4. Preparar simulación y sensores"]
    D --> E["5. Probar modos y revisitas"]
    E --> F["6. Diagnosticar fallos"]
    F --> G["7. Medir trayectoria y mapa"]
    G --> H["8. Integrar en Trabajo Final"]
    click A "#1-instalacion-de-orb-slam3-y-del-wrapper-ros-2" "Preparación"
    click B "#2-fundamentos-y-funcionamiento-de-orb-slam3" "Teoría"
    click C "#3-wrapper-ros-2-api-ampliada-y-visualizacion" "Interfaces"
    click D "ORB-SLAM3-ROS2-Gazebo-Harmonic#4-laboratorio-en-gazebo-harmonic" "Gazebo"
    click E "ORB-SLAM3-ROS2-Gazebo-Harmonic#5-pruebas-por-modalidad-y-cierre-de-bucle" "Pruebas"
    click F "ORB-SLAM3-evaluacion-y-trabajo-final#6-diagnostico-mediante-fallos-controlados" "Diagnóstico"
    click G "ORB-SLAM3-evaluacion-y-trabajo-final#7-evaluacion-de-trayectoria-y-mapa" "Evaluación"
    click H "ORB-SLAM3-evaluacion-y-trabajo-final#8-trabajo-final" "Integración"
```

## 1. Instalación de ORB-SLAM3 y del wrapper ROS 2

Este apartado explica cómo preparar la instalación y comprobar que funciona. Las primeras capturas mostrarán salida visible en Pangolin, sin desarrollar aún el funcionamiento de tracking, MapPoints ni keyframes.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["1.1 Fuentes y dependencias"] --> B["1.2 Wrapper ROS 2"]
    B --> C["1.3 Primera ejecución"]
    click A "#11-organizacion-del-repositorio-e-instalacion-de-orb-slam3" "Ubicación"
    click B "#12-instalacion-y-compilacion-del-wrapper-ros-2" "Enlace y compilación"
    click C "#13-primera-ejecucion-y-comprobacion-visual" "Comprobación"
```

### 1.1. Organización del repositorio e instalación de ORB-SLAM3

La instalación se reparte en tres zonas. ROS 2 Jazzy y Gazebo Harmonic pertenecen al sistema; las fuentes, builds y prefijos de dependencias compartidas están en `Ejercicios/Comun/.deps/`; y el paquete `orbslam3_ros2`, el mundo, el dron y los launch viven en el workspace `Ejercicios/1_El_Problema_De_Slam_Visual/Gazebo/`.

ORB-SLAM3 aporta la biblioteca y el vocabulario; Pangolin, el viewer interno; `cv_bridge`, la conversión entre mensajes ROS e imágenes OpenCV; y `ros_gz`, el puente entre ROS 2 y Gazebo. La guía de [dependencias compartidas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/slam-visual-con-orbslam3/Ejercicios/Comun) recoge las revisiones fijadas, rutas y comandos completos.

![Organización de las dependencias compartidas y del workspace del wrapper ORB-SLAM3](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/1_organizacion_instalacion.svg)

La carpeta `.deps/` contiene instalaciones locales ignoradas por Git. En otro equipo se reproducen desde la guía; no se espera que los binarios, clones o prefijos locales lleguen con el repositorio.

| Componente | Ruta local preparada | Función |
|---|---|---|
| Fuentes ORB-SLAM3 | Ejercicios/Comun/.deps/orbslam3-src | Biblioteca y vocabulario |
| Build ORB-SLAM3 | Ejercicios/Comun/.deps/orbslam3-build | Biblioteca compilada |
| Pangolin | Ejercicios/Comun/.deps/pangolin-install | Viewer |
| cv_bridge | Ejercicios/Comun/.deps/cvbridge-install | Conversión de imagen |
| ros_gz | Ejercicios/Comun/.deps/ros_gz-install | Bridge ROS/Gazebo |

El diagrama distingue la ubicación de las fuentes, los directorios de compilación y los prefijos instalados; no representa una estructura obligatoria para ROS 2 o Gazebo fuera de este laboratorio.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Buscar vocabulario y Pangolin dentro del paquete ROS | Comprobar la instalación común |
| Dar por instalada una biblioteca solo porque se clonó | Distinguir fuentes, build y prefijo |
| Suponer que .deps se publica en Git | Repetir la preparación desde la guía en otro equipo |

#### 💡 Resumen

Las dependencias compartidas se mantienen fuera del workspace Gazebo y en prefijos locales reproducibles.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Guía de dependencias](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/slam-visual-con-orbslam3/Ejercicios/Comun) | Pasos, versiones y rutas |
| [Pangolin](https://github.com/stevenlovegrove/Pangolin) | Viewer usado por el laboratorio |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Código, vocabulario y requisitos |
| [Pangolin](https://github.com/stevenlovegrove/Pangolin) | Biblioteca de visualización |

### 1.2. Instalación y compilación del wrapper ROS 2

El paquete `orbslam3_ros2` vive dentro del workspace `Gazebo`. Compilarlo requiere que CMake encuentre tanto las dependencias ROS 2 como la biblioteca de ORB-SLAM3 y Pangolin. La activación prepara ese entorno; `colcon` construye e instala el paquete; después el launch localiza el vocabulario y el YAML del modo seleccionado.

Desde la raíz del workspace, el recorrido de compilación es:

```bash
source activar.sh
"$COLCON_EXECUTABLE" build --symlink-install
```

La opción `--symlink-install` hace que `colcon` use enlaces simbólicos en lugar de copiar archivos de fuentes/compilación cuando es posible; no evita compilar el nodo C++.

El script del workspace carga primero `Ejercicios/Comun/activar.sh`. Este exporta, entre otras rutas, `ORB_SLAM3_ROOT` y `PANGOLIN_ROOT`, y configura los prefijos de ROS, `cv_bridge`, `ros_gz` y Gazebo. El activador de Gazebo añade el `install/` del paquete y selecciona `colcon`. Hay que usar `source`: así las variables permanecen en la terminal desde la que se compila y se lanza.

| Archivo | Responsabilidad en la compilación o ejecución |
|---|---|
| [`Comun/activar.sh`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Ejercicios/Comun/activar.sh) | Define rutas de las dependencias compartidas y de ROS 2. |
| [`Gazebo/activar.sh`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Ejercicios/1_El_Problema_De_Slam_Visual/Gazebo/activar.sh) | Encadena la activación común y prepara el overlay y recursos del workspace. |
| [`CMakeLists.txt`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Ejercicios/1_El_Problema_De_Slam_Visual/Gazebo/src/orbslam3_ros2/CMakeLists.txt) | Comprueba variables y dependencias, compila el nodo y lo enlaza con `libORB_SLAM3.so`, Pangolin y OpenCV. |
| [`package.xml`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Ejercicios/1_El_Problema_De_Slam_Visual/Gazebo/src/orbslam3_ros2/package.xml) | Declara el tipo de paquete y sus dependencias ROS. |
| [`orbslam3.launch.py`](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Ejercicios/1_El_Problema_De_Slam_Visual/Gazebo/src/orbslam3_ros2/launch/orbslam3.launch.py) | Selecciona modo y tópicos; forma las rutas del vocabulario y de `config/<modo>.yaml`. |

En CMake, `ORB_SLAM3_ROOT` conduce a los headers y a la biblioteca compilada; `PANGOLIN_ROOT` conduce a su configuración de CMake y biblioteca. El launch obtiene el vocabulario desde `ORB_SLAM3_ROOT` y los settings desde el directorio `share` instalado del paquete. En este último YAML se agrupan parámetros que consume ORB-SLAM3; los campos que describen intrínsecos, baseline, profundidad o IMU se estudiarán en [4.3](ORB-SLAM3-ROS2-Gazebo-Harmonic#43-yaml-de-camara-estereo-profundidad-e-imu).

La guía de [dependencias compartidas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/slam-visual-con-orbslam3/Ejercicios/Comun) describe cómo preparar las fuentes y prefijos. El [README del workspace](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Ejercicios/1_El_Problema_De_Slam_Visual/README.md) conserva la secuencia completa para compilar y lanzar el laboratorio. Las rutas por defecto de ROS 2 y Gazebo reflejan este equipo; en otra instalación pueden requerir ajustar `ROS_BASE`, `ROS_WS` o `GZ_ROOT`.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Ejecutar `activar.sh` como programa | Usar `source activar.sh` para conservar las variables en la terminal. |
| Compilar desde una carpeta que no es la raíz del workspace | Entrar en `.../Gazebo`, donde se encuentran `src/` y el activador local. |
| Confundir el YAML de settings con la instalación del vocabulario | Seguir por separado la ruta que construye el launch para cada recurso. |
| Cambiar una ruta y asumir que el ejecutable ya la encuentra | Recompilar si cambian dependencias/CMake y verificar el launch después de activar el entorno. |

#### 💡 Resumen

La activación expone dependencias y prefijos, CMake configura los enlaces, `colcon` instala el wrapper y el launch resuelve vocabulario y settings. Los comandos son reproducibles dentro de la instalación documentada, tras ajustar las rutas locales cuando haga falta.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Guía del workspace y comandos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Ejercicios/1_El_Problema_De_Slam_Visual/README.md) | Secuencia completa para compilar y lanzar el paquete. |
| [YAML de cámara, estéreo, profundidad e IMU](ORB-SLAM3-ROS2-Gazebo-Harmonic#43-yaml-de-camara-estereo-profundidad-e-imu) | Explica los parámetros físicos que aquí solo se localizan. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [colcon: `build`](https://colcon.readthedocs.io/en/main/reference/verb/build.html) | Construcción del workspace y significado de `--symlink-install`. |
| [Guía de dependencias compartidas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/slam-visual-con-orbslam3/Ejercicios/Comun) | Fuentes, prefijos y activación de dependencias locales. |
| [Código del paquete y guía del workspace](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/slam-visual-con-orbslam3/Ejercicios/1_El_Problema_De_Slam_Visual) | Variables, enlaces, launch y secuencia local de compilación. |

### 1.3. Primera ejecución y comprobación visual

El launch `lab.launch.py` arranca Gazebo Harmonic, el modelo dinámico del dron, el bridge, ORB-SLAM3 y RViz2. En RViz se elige `Publish Point` y se hace clic en el destino. El controlador usa X/Y del punto, conserva altura y yaw, genera un perfil cúbico y manda velocidades corporales; los sistemas nativos `MulticopterVelocityControl` y `MulticopterMotorModel` calculan actitud, velocidades de rotor y empuje. No se usa `SetEntityPose`.

La realimentación de posición usa `/orbslam3_drone/odometry`, la odometría de Gazebo. Es ground truth de simulación y no la estimación ORB-SLAM3. En una prueba física con `mono`, el dron llegó desde aproximadamente `(-10,-10)` al punto seleccionado `(-8,-8)` y el wrapper pasó a `Tracking::OK` (2). El punto conserva la altura alcanzada durante el arranque; en esa ejecución fue aproximadamente `0,82 m`.

Las capturas y resultados siguientes son de la **prueba inicial anterior**, cuyo modelo cinemático se movía con `SetEntityPose`. Se conservan como evidencia histórica de que los seis modos arrancaban y procesaban las imágenes, pero no describen el movimiento físico actual. Hay que repetir las capturas con la nueva dinámica para comparar modos bajo la misma prueba.

La tabla resume el último estado de tracking observado al terminar la pasada. En ORB-SLAM3, el valor `2` corresponde a `Tracking::OK` en la [revisión fijada](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Tracking.h).

| Familia | Modo | Resultado observado |
|---|---|---|
| Monocular | `mono` | Terminó la pasada en `Tracking::OK` (2). |
| Estéreo | `stereo` | Terminó la pasada en `Tracking::OK` (2). |
| RGB-D | `rgbd` | Terminó la pasada en `Tracking::OK` (2). |
| Visual-inercial | `mono_imu` | Alcanzó 2 antes de terminar; luego reinició el mapa y acabó en `NOT_INITIALIZED` (1). |
| Visual-inercial | `stereo_imu` | Terminó la pasada en `Tracking::OK` (2). |
| Visual-inercial | `rgbd_imu` | Reinició el mapa, informó `not enough acceleration` y acabó en estado 1. |

La prueba inicial no simulaba dinámica de vuelo. Sus resultados de `mono_imu` y `rgbd_imu` no demuestran que ORB-SLAM3 carezca de esos modos. La nueva prueba física tampoco es una evaluación de precisión, deriva ni cierre de bucle: la referencia de control procede de Gazebo y los frames de la ruta SLAM aún no se alinean con el mundo.

Cada captura combina las ventanas reales `Current Frame` y `Map Viewer` de Pangolin. Muestra los puntos dibujados en la imagen y la visualización del mapa de esa ejecución. Los contadores que aparecen en la interfaz son contexto visual de una corrida, no métricas comparables de precisión.

**Monocular — `mono`**

![Captura de Pangolin en modo monocular: imagen actual y Map Viewer al completar la pasada](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_mono_pangolin.png)

**Estéreo — `stereo`**

![Captura de Pangolin en modo estéreo: imagen actual y Map Viewer al completar la pasada](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_stereo_pangolin.png)

**RGB-D — `rgbd`**

![Captura de Pangolin en modo RGB-D: imagen actual y Map Viewer al completar la pasada](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_rgbd_pangolin.png)

**Visual-inercial — `mono_imu`**

![Captura final de Pangolin en modo monocular con IMU después del reinicio del mapa](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_mono_imu_pangolin.png)

**Visual-inercial — `stereo_imu`**

![Captura de Pangolin en modo estéreo con IMU al completar la pasada](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_stereo_imu_pangolin.png)

**Visual-inercial — `rgbd_imu`**

![Captura final de Pangolin en modo RGB-D con IMU tras el reinicio del mapa](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/3_rgbd_imu_pangolin.png)

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tomar la ventana abierta como prueba de tracking | Comprobar que hay estado válido y salida |
| Interpretar una pasada como cierre de bucle | Reservar la revisita deliberada para 5.5 |
| Llamar mapa denso a los puntos visibles | Describir solo la salida realmente mostrada |

#### 💡 Resumen

La primera prueba acredita que las configuraciones arrancan y muestran salida; no intenta enseñar todavía el algoritmo.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Modalidades](#23-funcionamiento-segun-la-modalidad-del-sensor) | Explica diferencias entre entradas |
| [Pruebas](ORB-SLAM3-ROS2-Gazebo-Harmonic#5-pruebas-por-modalidad-y-cierre-de-bucle) | Analiza resultados con más detalle |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [README del laboratorio](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Ejercicios/1_El_Problema_De_Slam_Visual/README.md) | Comandos, ruta común y resultados de esta comprobación. |
| [Tracking.h de la revisión fijada](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/include/Tracking.h) | Nombres y valores de los estados que interpreta el wrapper. |
| [Controlador de trayectorias del laboratorio](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/slam-visual-con-orbslam3/Ejercicios/1_El_Problema_De_Slam_Visual/Gazebo/src/orbslam3_ros2/scripts/trajectory_controller.py) | Perfil cúbico y selección de destino desde RViz. |

## 2. Fundamentos y funcionamiento de ORB-SLAM3

Este apartado explica conceptos generales y los relacionará con la implementación de la versión concreta de ORB-SLAM3 instalada. Las explicaciones detalladas de clases, métodos y fragmentos quedan como TODOs hasta trabajar cada subapartado.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["2.1 Odometría y deriva"] --> B["2.2 Tracking y ORB"]
    B --> C["2.3 Modalidades"]
    B --> D["2.4 Keyframes y MapPoints"]
    D --> E["2.5 BoW y Atlas"]
    E --> A
    click A "#21-odometria-visual-mapa-y-deriva" "Problema"
    click B "#22-flujo-de-procesamiento-y-tracking-con-orb" "Observaciones"
    click C "#23-funcionamiento-segun-la-modalidad-del-sensor" "Entradas"
    click D "#24-keyframes-mappoints-y-covisibilidad" "Mapa"
    click E "#25-bow-reconocimiento-de-lugares-y-atlas" "Revisitas"
```

### 2.1. Odometría visual, mapa y deriva

La odometría visual estima cambios de pose entre imágenes y compone esas estimaciones. El error puede acumularse como deriva. SLAM conserva mapa y observaciones para volver a relacionar la cámara con zonas previas; una asociación verificada puede aportar restricciones que mejoran la consistencia global, sin garantizar trayectoria perfecta.

El mapa de características suele ser disperso: keyframes, landmarks 3D y relaciones de observación. No equivale por defecto a nube densa ni a malla. La escala monocular visual no es métrica sin referencia adicional.

![Esquema conceptual de deriva en odometría visual y restricciones entre keyframes y landmarks](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/slam-visual-con-orbslam3/Figuras/1_El_Problema_De_Slam_Visual/1_deriva_y_correccion_slam.svg)

El dibujo es conceptual, no una salida de ORB-SLAM3. Gazebo podrá aportar ground truth separada para comparar, sin entregarla al estimador.

**TODO — Recorrido por código:** conectar pose, mapa y restricciones con las clases de la versión fijada; añadir enlaces por archivo cuando se desarrolle 2.1.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar SLAM a cualquier trayectoria visual | Comprobar que mantiene mapa y reutiliza observaciones |
| Suponer escala métrica monocular | Identificar la referencia que fija escala |
| Confundir MapPoints con nube densa | Distinguir landmarks de superficie |

#### 💡 Resumen

La odometría estima movimiento; SLAM mantiene además un mapa que puede ayudar con observaciones previas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Keypoints y matching](Vision-2D-geometria-y-caracteristicas#6-caracteristicas-locales-y-correspondencias) | Prerrequisito visual |
| [Marcos y transformaciones](Nubes-de-puntos-con-Open3D#1-2-sistemas-de-coordenadas-y-transformaciones) | Sitúa pose y mapa |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | SLAM visual, visual-inercial y mapas múltiples |
| [ORB-SLAM, artículo](https://arxiv.org/abs/1502.00956) | Tracking y mapa basado en keyframes |

### 2.2. Flujo de procesamiento y tracking con ORB

En términos generales, cada imagen se prepara, se detectan características y se asocian con observaciones previas. El sistema estima pose, actualiza el mapa y decide cuándo conservar una vista como keyframe. Mapeado local y reconocimiento de lugar actúan sobre estructuras compartidas; el flujo conceptual no implica un único hilo secuencial.

ORB combina punto clave y descriptor binario. Matching compara descriptores y filtra asociaciones; la geometría y optimización usan correspondencias para estimar la pose. Una característica 2D no es por sí sola un MapPoint 3D. La explicación de ORB y matching se enlaza con [Visión 2D](Vision-2D-geometria-y-caracteristicas), evitando repetir sus fundamentos.

**TODO — Recorrido por código:** trazar entrada visual, extracción/asociación, estimación de pose y actualización del mapa mediante clases y métodos de la revisión instalada.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar MapPoint a cada keypoint | Exigir asociación geométrica 3D |
| Suponer que más matches garantizan pose correcta | Considerar geometría, inliers y estado |
| Presentar el sistema como una secuencia lineal de un hilo | Separar flujo conceptual de concurrencia |

#### 💡 Resumen

ORB-SLAM3 utiliza observaciones ORB para tracking y mantenimiento del mapa.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Características y matching](Vision-2D-geometria-y-caracteristicas#6-caracteristicas-locales-y-correspondencias) | Explica el fundamento reutilizado |
| [Keyframes y MapPoints](#24-keyframes-mappoints-y-covisibilidad) | Estructuras del sistema |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Arquitectura y asociación visual |
| [Repositorio oficial](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Implementación a enlazar por revisión |

### 2.3. Funcionamiento según la modalidad del sensor

| Familia | Información principal | Límite |
|---|---|---|
| Monocular | Secuencia de imágenes y paralaje temporal | Escala global ambigua |
| Estéreo | Dos vistas calibradas; correspondencias y disparidad | Depende de baseline, rectificación y sincronización |
| RGB-D | Imagen de color con profundidad registrada | Registro, encoding y unidades |
| Visual-inercial | Una familia visual más gyro y acelerómetro | Calibración y movimiento observable |

Monocular no forma un par físico ni es pseudoestéreo literal. El paralaje entre vistas tomadas en poses sucesivas aporta estructura multivista, pero no escala métrica absoluta. En estéreo, la disparidad entre imágenes y la baseline permiten estimar profundidad. RGB-D recibe profundidad alineada a color. La IMU aporta movimiento angular y aceleraciones de alta frecuencia; ORB-SLAM3 usa estimación visual-inercial basada en optimización y no debe describirse simplemente como un filtro de Kalman. La escala requiere calibración y movimiento apropiado.

**TODO — Recorrido por código:** relacionar cada modelo con entradas, configuración y llamada de tracking de la versión fijada, sin adelantar ejemplos de ejecución.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar pseudoestéreo a monocular temporal | Hablar de paralaje entre vistas sucesivas |
| Suponer que estéreo siempre da profundidad precisa | Revisar baseline, rectificación y sincronía |
| Afirmar que cualquier movimiento IMU fija escala | Declarar calibración y observabilidad |

#### 💡 Resumen

Las cuatro familias ofrecen restricciones diferentes; visual-inercial se divide en tres combinaciones concretas con IMU.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Geometría estéreo](Vision-2D-movimiento-y-estereo#8-geometria-multivista-estereo-y-profundidad) | Disparidad, baseline y profundidad |
| [YAML de sensores](ORB-SLAM3-ROS2-Gazebo-Harmonic#43-yaml-de-camara-estereo-profundidad-e-imu) | Parámetros de esas entradas |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Modos visuales e integración de IMU |
| [System.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Modos de entrada upstream |

### 2.4. Keyframes, MapPoints y covisibilidad

Un frame es una medición; un keyframe es una vista seleccionada que se conserva para sostener el mapa. Un MapPoint es un landmark 3D asociado a observaciones, no el pixel ni el descriptor aislado. Conserva información para volver a asociarlo. La covisibilidad relaciona keyframes que observan puntos en común; su peso no es una puntuación universal de calidad de cada punto.

El mapa sparse no reconstruye automáticamente todas las superficies. Las optimizaciones pueden revisar poses y puntos y mantener relaciones entre observaciones.

**TODO — Recorrido por código:** estudiar KeyFrame, MapPoint, observaciones, descriptor representativo y covisibility graph en la revisión fijada; precisar qué significa cada score que se publique.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar covisibilidad como distancia física | Relacionarla con observaciones compartidas |
| Llamar score a valores distintos | Separar BoW, covisibilidad y estadísticas de tracking |
| Interpretar el mapa sparse como superficie | Identificar qué geometría no representa |

#### 💡 Resumen

Keyframes guardan vistas seleccionadas; MapPoints son landmarks; covisibilidad expresa soporte visual compartido.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Nubes de puntos](Nubes-de-puntos-con-Open3D) | Contrasta nube geométrica y mapa de landmarks |
| [Visualización en RViz2](#33-marcos-de-coordenadas-y-visualizacion-en-rviz2) | Enseña salidas publicadas |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Keyframes, landmarks y mapas |
| [MapPoint.h](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/MapPoint.h) | Representación de MapPoint |

### 2.5. BoW, reconocimiento de lugares y Atlas

Bag of Words convierte descriptores locales en una representación que permite buscar keyframes visualmente parecidos. Una puntuación BoW compara candidatos, pero no demuestra que correspondan a una misma pose. La geometría debe verificar la asociación.

Relocalización intenta recuperar pose tras perder tracking. El cierre de bucle añade una restricción entre una vista actual y una zona previamente mapeada y puede corregir consistencia global. Atlas organiza mapas y cambios entre ellos; no es una nube densa. La prueba de 5.5 comprobará si la revisita produce evidencia de cierre.

**TODO — Recorrido por código:** seguir base de datos BoW, candidatos, verificación geométrica, relocalización, LoopClosing y Atlas en la revisión fijada.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar un candidato BoW como cierre confirmado | Exigir verificación geométrica |
| Confundir relocalización y loop closure | Distinguir recuperación local y restricción global |
| Suponer que una ruta cerrada fuerza el evento | Revisar evidencia interna del sistema |

#### 💡 Resumen

BoW propone lugares; la verificación decide asociaciones. Atlas organiza mapas y el cierre añade restricciones.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Prueba de revisita](ORB-SLAM3-ROS2-Gazebo-Harmonic#55-revisitacion-y-cierre-de-bucle) | Comprueba el fenómeno |
| [Tracking y mapa](ORB-SLAM3-evaluacion-y-trabajo-final#73-continuidad-del-tracking-y-mapa-disperso) | Analiza sus resultados |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Atlas y reconocimiento de lugares |
| [ORB-SLAM, artículo](https://arxiv.org/abs/1502.00956) | BoW, relocalización y cierre |

## 3. Wrapper ROS 2, API ampliada y visualización

La biblioteca estima; el wrapper adapta entradas y decide qué publica. Para visualizar más estado interno puede ser necesario ampliar la API y el wrapper y preservar tiempo y marco de cada dato.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["3.1 Interfaz y tópicos"] --> B["3.2 API ampliada"]
    B --> C["3.3 Frames y RViz2"]
    click A "#31-biblioteca-wrapper-nodos-y-topicos" "Interfaz ROS"
    click B "#32-ampliar-orb-slam3-para-exponer-informacion-interna" "Exponer estado"
    click C "#33-marcos-de-coordenadas-y-visualizacion-en-rviz2" "Ver salidas"
```

### 3.1. Biblioteca, wrapper, nodos y tópicos

El wrapper recibe mensajes, convierte imágenes, sincroniza cuando se necesita, llama a ORB-SLAM3 y publica algunas salidas. ROS 2 aporta tópicos, tipos, QoS, parámetros y TF; lo disponible depende del wrapper concreto. Un mapa de interfaz debe incluir nombres, tipos, timestamps, frame_id y tasas observadas.

**TODO — Recorrido por código:** seguir callbacks, conversión, selección de modo, llamadas a la API, publicación y control de estado en el wrapper local. El diagrama se basará en interfaces comprobadas.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que dos wrappers publican lo mismo | Inspeccionar código y tipos |
| Usar hora de callback como captura | Conservar timestamp del sensor |
| Conectar solo por nombre de tópico | Verificar tipo, QoS, frame y contenido |

#### 💡 Resumen

El wrapper implementa el contrato ROS 2 y decide qué parte del estado interno se hace pública.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/) | Nodos, mensajes y QoS |
| [Sensores Gazebo](ORB-SLAM3-ROS2-Gazebo-Harmonic#42-sensores-simulados-topicos-y-sincronizacion) | Origen de entradas |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Concepts.html) | Comunicación entre nodos |
| [System.h upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Interfaz pública |

### 3.2. Ampliar ORB-SLAM3 para exponer información interna

La API disponible puede ofrecer pose y puntos seguidos sin ofrecer todos los keyframes, sus poses e IDs o sus eventos de creación. En el proyecto de referencia se modifican la biblioteca y el wrapper: se añaden recibos/eventos y acceso a estructuras internas, y luego se publica información necesaria para sus nodos y visualizadores.

El patrón útil para este tema es identificar el dato interno, exponerlo asociado al frame/tiempo correcto, convertirlo en mensaje ROS con semántica definida y comprobarlo en el visualizador. Interesan las poses/IDs de keyframes, MapPoints y evidencia de tracking; no se copiará la infraestructura multidron, fiducial ni backend global.

**TODO — Comparación de código:** seguir un evento de keyframe o dato de tracking desde la API modificada del fork hasta el publicador del wrapper; compararlo con la API local y proponer el cambio mínimo.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir fork y upstream | Marcar API original y añadida |
| Asociar datos de frames distintos | Preservar ID y timestamp comunes |
| Publicar estado sin definir frame/unidad | Documentar contrato de mensaje |
| Copiar el sistema multidron para publicar un keyframe | Implementar solo la salida necesaria |

#### 💡 Resumen

Exponer keyframes exige coordinar cambios de API y wrapper y definir bien el mensaje ROS.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [ORB-SLAM3 modificado](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/tree/main/dron/ORB_SLAM3) | Ejemplo de API extendida |
| [Wrapper de referencia](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/tree/main/dron/orbslam3_ros2) | Ejemplo de consumo y publicación |
| [Keyframes y MapPoints](#24-keyframes-mappoints-y-covisibilidad) | Define datos expuestos |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) | API original |
| [Mapeado-con-Drones](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones) | Modificaciones de referencia |

### 3.3. Marcos de coordenadas y visualización en RViz2

Una pose y una nube se dibujan correctamente solo si el frame_id describe el marco donde están expresadas. En el wrapper local, la pose y los MapPoints se expresan en el mapa ORB-SLAM3; la nube actual procede de puntos seguidos en esa muestra, no necesariamente del mapa persistente entero. Para mostrar keyframes en RViz2 se deben publicar sus poses o markers mediante una interfaz ROS.

El frame orbslam3_map no es automáticamente el world de Gazebo. Para superponer estimación y referencia hay que alinear mapa↔mundo y cámara↔cuerpo. En monocular puede requerirse Sim(3), incluida escala; la alineación de modos métricos suele ser rígida si la calibración y convención lo justifican. Pangolin puede mostrar estado que RViz2 no recibe.

**TODO — Vista RViz2:** mostrar trayectoria ORB, nube publicada, keyframes cuando se expongan y referencia Gazebo alineada. Rotular frame fijo, origen de cada capa y si son puntos seguidos o mapa persistente.

**TODO — Recorrido por código:** enlazar transformación de pose, coordenadas de MapPoints y publicación en el wrapper; contrastar con las salidas extra del proyecto de referencia.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar mapa ORB como Gazebo world | Aplicar alineación explícita |
| Transformar dos veces los puntos | Revisar frame y código de publicación |
| Llamar mapa completo a puntos seguidos | Rotular la selección publicada |
| Concluir loop closure por la curva | Comprobar evento y corrección |

#### 💡 Resumen

RViz2 muestra los mensajes publicados; Pangolin puede acceder a más estado interno. La alineación de frames no es automática.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Marcos y trayectorias](ORB-SLAM3-evaluacion-y-trabajo-final#71-marcos-y-archivos-de-trayectoria) | Formaliza la comparación |
| [RViz2](https://github.com/ros2/rviz) | Visualiza mensajes ROS |
| [Nubes de puntos](Nubes-de-puntos-con-Open3D) | Prerrequisito de marcos |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [TF2 Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Tf2.html) | Transformaciones entre marcos |
| [RViz2](https://github.com/ros2/rviz) | Displays ROS 2 |

---

## ➡️ Continuar

- [Laboratorio y pruebas](ORB-SLAM3-ROS2-Gazebo-Harmonic) — sensores y modalidades.
- [Evaluación y Trabajo Final](ORB-SLAM3-evaluacion-y-trabajo-final) — diagnóstico y medidas.
