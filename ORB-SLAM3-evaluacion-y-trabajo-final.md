# 📊 ORB-SLAM3 — Diagnóstico, evaluación y Trabajo Final

> Esta hoja enseña a preparar configuraciones coherentes, reconocer degradación y comparar trayectoria y mapa con la referencia del simulador.

⬅️ [ROS 2, Gazebo Harmonic y pruebas](ORB-SLAM3-ROS2-Gazebo-Harmonic) · [Fundamentos y arquitectura](SLAM-visual-con-ORB-SLAM3)

## 📑 Índice de esta hoja

- [6. Calibración y diagnóstico](#6-calibracion-y-diagnostico)

  - [6.1. Parámetros y calibración por modalidad](#61-parametros-y-calibracion-por-modalidad)

  - [6.2. Fallos visuales y sensoriales controlados](#62-fallos-visuales-y-sensoriales-controlados)

- [7. Evaluación de trayectoria y mapa](#7-evaluacion-de-trayectoria-y-mapa)

  - [7.1. Marcos y archivos de trayectoria](#71-marcos-y-archivos-de-trayectoria)

  - [7.2. Alineamiento, ATE y RPE](#72-alineamiento-ate-y-rpe)

  - [7.3. Tracking y mapa disperso](#73-tracking-y-mapa-disperso)

- [8. Trabajo Final](#8-trabajo-final)

## 6. Calibración y diagnóstico

Una configuración no es una colección de números intercambiables: expresa modelo de cámara, geometría, timing y características del sensor. Un fallo de escala, sincronización o frame puede presentarse como error de SLAM aunque el origen esté antes del estimador.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["6.1 Calibración y YAML"] --> B["6.2 Pruebas de degradación"]
    B --> C["7. Evaluación"]
    click A "#61-parametros-y-calibracion-por-modalidad" "Preparar entrada"
    click B "#62-fallos-visuales-y-sensoriales-controlados" "Observar fallos"
    click C "#7-evaluacion-de-trayectoria-y-mapa" "Medir resultado"
```

### 6.1. Parámetros y calibración por modalidad

La calibración vincula parámetros con mediciones. Intrínsecos describen proyección; distorsión describe desviaciones de lente; estéreo añade baseline/extrínsecos entre cámaras; RGB-D requiere transformar/registrar la profundidad al color; visual-inercial añade extrínsecos cámara-IMU y desplazamiento temporal. Las settings de ORB-SLAM3 también contienen opciones de extracción ORB, modelo de cámara, tasas y parámetros de IMU cuando corresponde.

Al pasar de simulación al wrapper hay varias representaciones: SDF/URDF define pose del sensor en el dron, `CameraInfo` comunica parámetros ROS, YAML configura la biblioteca, y `tf2` representa transformaciones. Deben describir la misma geometría. La misma orientación expresada en un eje distinto puede producir tracking aparente pero un mapa rotado.

Un checker estructural puede detectar parámetros ausentes, matriz de tamaño incorrecto o unidad fuera de rango esperado. No puede demostrar que una calibración coincide con la cámara simulada sin medir proyección y verificar TF/observaciones. Por eso se separa “archivo parseable”, “contratos coherentes” y “calibración validada”.

El README upstream incluye settings para secuencias/cámaras y un tutorial de calibración. Se usarán como referencia, no se copiará una YAML de otro sensor como si calibrara la casa del laboratorio. Antes de implementar ejemplos, la configuración se fijará junto al sensor y wrapper probados.

**TODO — Tabla y verificador:** mapear cada campo clave a su modalidad, unidad, origen y comprobación. El script comprobará estructura de YAML, valores requeridos y metadatos de cámara, sin certificar exactitud geométrica.

**TODO — Workspace Gazebo (si hace falta):** publicar `CameraInfo` y TF estáticos del montaje para contrastar sensor model, wrapper y archivo settings.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Mezclar settings de cámaras distintas | Vincular cada archivo a sensor, resolución, modelo y commit. |
| Validar extrínsecos solo por forma de matriz | Comprobar marco, convención, unidades y dirección de transformación. |
| Confundir parseo correcto con calibración correcta | Separar pruebas estructurales de reproyección/medición y validación visual. |
| Aplicar ajuste de conversión de depth sin confirmar fuente | Documentar encoding y unidad del mensaje antes de convertir. |

#### 💡 Resumen

- SDF/URDF, CameraInfo, TF y settings deben representar una geometría coherente.
- Las pruebas estructurales ayudan, pero no sustituyen calibración y validación de observaciones.
- Se identificará qué versión/settings corresponde a cada ejecución.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Calibración de cámara](Vision-2D-geometria-y-caracteristicas#53-calibracion-y-correccion-de-distorsion) | Base de intrínsecos y distorsión. |
| [Estéreo y profundidad](Vision-2D-movimiento-y-estereo#8-geometria-multivista-estereo-y-profundidad) | Explica baseline, rectificación y disparidad. |
| [Sensores/IMU](ORB-SLAM3-ROS2-Gazebo-Harmonic#54-visual-inercial) | Requiere calibración espacial y temporal adicional. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial de calibración upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/Calibration_Tutorial.pdf) | Calibración y contenido de settings para ORB-SLAM3. |
| [ORB-SLAM3: ejemplos](https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/master/Examples) | Configuraciones de cámara/modalidad del repositorio. |
| [tf2](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Tf2.html) | Representación de relaciones entre marcos. |

### 6.2. Fallos visuales y sensoriales controlados

Un síntoma no identifica por sí mismo la causa. “Tracking se perdió” puede venir de blur, falta de textura, exposición, calibración, sincronización, movimiento degenerado o bugs del wrapper. El diagnóstico compara señales: último frame válido, asociaciones/inliers, recepción de sensor, timestamp, TF, logs, cambios de mapa y perfil de trayectoria.

La casa permite diseñar contrastes controlados, pero no todas las perturbaciones se simulan o parametrizan igual. Si queremos estudiar un factor, se cambia uno cada vez y se registran los demás. Cambiar simultáneamente velocidad, iluminación y configuración impide atribuir una diferencia a una causa única.

Los datos de Gazebo también tienen límites: los sensores simulados idealizan ciertos errores de óptica, rolling shutter, motion blur, ruido o sincronización. Una corrida virtual puede comprobar integración y tendencias; no reemplaza validación con cámara física ni demuestra precisión general.

**TODO — Pruebas de degradación:** seleccionar factores simulables disponibles, variar uno por corrida, registrar configuración y observar estado/frames/mapa. Preparar tabla síntoma → hipótesis → evidencia que confirmaría/refutaría.

**TODO — Capturas:** GUI/RViz2 de tracking funcional y un caso degradado solo si ambos estados se reproducen con el mismo setup salvo el factor ensayado.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Cambiar varios factores y decir cuál causó el fallo | Diseñar una comparación con una sola variable principal. |
| Inferir precisión en el mundo real de Gazebo | Acotar la conclusión a sensor/modelo/condiciones simuladas. |
| Diagnosticar por la imagen de RViz2 únicamente | Revisar mensajes, timestamps, estado, inliers y logs. |
| Interpretar una métrica alta solo como mala calibración | Contrastar calidad visual, modo, frames y alineamiento también. |

#### 💡 Resumen

- El diagnóstico es una secuencia de hipótesis y comprobaciones, no una causa a partir del síntoma.
- Registrar cambios de una variable mejora la atribución.
- La simulación prueba comportamiento bajo un modelo, no todo comportamiento físico.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Pruebas por modalidad](ORB-SLAM3-ROS2-Gazebo-Harmonic#5-pruebas-por-modalidad) | Establece condiciones reproducibles para cada entrada. |
| [ORB y tracking](SLAM-visual-con-ORB-SLAM3#22-caracteristicas-orb-y-tracking) | Señala qué señales de imagen afectan asociación/pose. |
| [Evaluación](#7-evaluacion-de-trayectoria-y-mapa) | Comprueba si una degradación también afecta el resultado de trayectoria. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Supuestos y funcionamiento visual/visual-inercial del método. |
| [Gazebo Harmonic: sensores](https://gazebosim.org/docs/harmonic/sensors/) | Sensores y parámetros disponibles en simulación. |

## 7. Evaluación de trayectoria y mapa

Una curva superpuesta es una primera inspección, no una evaluación completa. Antes de calcular métricas hay que establecer qué pose representa cada línea, en qué frame, con qué asociación temporal y qué alineamiento permite el protocolo.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["7.1 Frames y trayectoria"] --> B["7.2 Alineamiento y métricas"]
    A --> C["7.3 Tracking y mapa"]
    B --> C
    click A "#71-marcos-y-archivos-de-trayectoria" "Interpretar datos"
    click B "#72-alineamiento-ate-y-rpe" "Comparar trayectorias"
    click C "#73-tracking-y-mapa-disperso" "Añadir estado y mapa"
```

### 7.1. Marcos y archivos de trayectoria

Una trayectoria es una serie de poses con tiempo, marco y convención de formato. `System.h` ofrece rutinas de salida TUM y EuRoC, pero no todo formato se guarda para todos los modos: documenta que `SaveTrajectoryTUM` y `SaveTrajectoryKITTI` no son para entrada monocular, mientras que las trayectorias de keyframes tienen otras restricciones. El wrapper puede publicar o guardar un formato distinto; se leerá su código y cabeceras, no se inferirá solo del nombre de archivo.

En ROS 2 un `PoseStamped` o una trayectoria necesita `header.stamp` y `frame_id`. En TF2, `world`, `map`, `odom`, `base_link`, cámara y sensor tienen relaciones y semánticas distintas. La referencia de Gazebo puede expresar pose del cuerpo en world, mientras ORB-SLAM3 estima pose de cámara en un mapa con origen arbitrario. Antes de comparar hay que convertir cámara↔cuerpo y alinear map↔world.

Ground truth puede tener frecuencia distinta de la cámara; no se deben emparejar muestras solo por índice. Se asocian temporalmente según un umbral documentado/interpolación apropiada, registrando qué muestras se excluyeron.

**TODO — Ejercicio:** exportar trayectoria de ORB-SLAM3 y referencia Gazebo, inspeccionar campos/unidades, asociar timestamps y transformar ambos a un marco de evaluación común.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Comparar pose del cuerpo con pose de cámara | Aplicar el extrínseco cámara-cuerpo con dirección explícita. |
| Alinear por número de fila | Usar timestamps y tolerancia temporal explícita. |
| Leer unidades/convenios por intuición | Consultar la función exportadora y documentar formato. |
| Mezclar pose estimada y ground truth en el mismo topic fuente | Mantener productores y etiquetas de origen separados. |

#### 💡 Resumen

- Un archivo de trayectoria sin timestamp/frame/convención es insuficiente para comparar.
- Estimación y ground truth pueden usar marcos y tasas diferentes.
- Se declara la transformación que hace comparables ambas poses.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [TF2 ROS 2](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Tf2.html) | Mantiene transformaciones temporales entre marcos. |
| [Salida de `System`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Documenta funciones de guardado de trayectoria. |
| [Ground truth y sensores](ORB-SLAM3-ROS2-Gazebo-Harmonic#41-dron-casa-y-trayectoria-de-referencia) | Aclara qué produce Gazebo y cómo se separa de SLAM. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [API `System.h`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Funciones de guardar trayectoria y limitaciones declaradas. |
| [tf2](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Tf2.html) | Transformación de datos entre marcos y tiempos. |

### 7.2. Alineamiento, ATE y RPE

El **APE** mide discrepancia absoluta después del alineamiento elegido; el **RPE** compara cambios relativos entre poses separadas por un intervalo. ATE resume consistencia global, mientras RPE ayuda a estudiar deriva/localización del movimiento a cierta escala temporal/espacial. El resultado depende del tipo de pose (traslación, rotación, SE(3)), intervalos, sincronización y alineamiento.

En monocular se permite con frecuencia alinear también escala (`Sim(3)`) porque la escala absoluta no está observada; en sistemas métricos ese ajuste podría ocultar un error de escala. Por ello, el informe indica si el alineamiento es SE(3), Sim(3), solo origen u otro protocolo, y por qué corresponde a la modalidad.

Un valor ATE bajo no demuestra por sí solo buen tracking, calidad de mapa, precisión local o rendimiento en otros recorridos. Conviene conservar distribución temporal de error, porcentaje de trayectoria válida, número de pérdidas y un protocolo repetible. RPE no es “el mismo error con otro nombre”: depende del delta (frames, tiempo o distancia) que se elija.

`evo` ofrece herramientas `evo_ape`, `evo_rpe` y `evo_traj`; más adelante se elegirá una versión y se fijarán opciones. Los comandos no se copian hasta comprobar formatos y asociación de la corrida objetivo.

**TODO — Código Python:** analizar trayectorias, emparejar tiempos y calcular/plotear APE/RPE con alineamiento y delta declarados. Producirá CSV/figuras y mostrará cómo cambia la conclusión al cambiar protocolo, no una puntuación universal.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar Sim(3) en modalidad métrica sin justificarlo | Declarar el alineamiento y comprobar que no oculta error de escala. |
| Reportar ATE solo | Añadir RPE, cobertura/estado y definición del protocolo. |
| Comparar RPE con deltas distintos | Igualar unidades e intervalo o explicar que los resultados no son directamente comparables. |
| Descartar poses fallidas como si fueran cero | Contabilizar cobertura y explicar cómo trata el evaluador los huecos. |

#### 💡 Resumen

- APE y RPE responden preguntas diferentes sobre trayectoria global y movimiento relativo.
- Alineamiento y delta forman parte del resultado reportado.
- Métricas deben ir acompañadas de estado de tracking y condiciones del experimento.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Escala monocular](SLAM-visual-con-ORB-SLAM3#11-odometria-visual-mapa-y-deriva) | Determina qué alineamiento puede tener sentido. |
| [evo](https://github.com/MichaelGrupp/evo) | Herramientas para inspeccionar y comparar trayectorias. |
| [EuRoC MAV](https://projects.asl.ethz.ch/datasets/euroc-mav/) | Ejemplo documentado de ground truth, cámaras, IMU y calibración. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [evo — métricas](https://github.com/MichaelGrupp/evo/wiki/Metrics) | APE/RPE y parámetros de alineamiento/intervalo. |
| [EuRoC MAV](https://projects.asl.ethz.ch/datasets/euroc-mav/) | Datos, calibración, sincronía y límites de ground truth. |

### 7.3. Tracking y mapa disperso

La trayectoria no resume toda la ejecución. Interesan también estados de tracking válido/perdido, tiempo de inicialización, frecuencia/coste, eventos de relocalización cuando se expongan y cantidad/distribución de keyframes/MapPoints. Un mapa grande puede ser redundante o tener puntos malos; un mapa pequeño puede deberse a escena poco texturada, recorrido corto o configuración.

La inspección visual en RViz2 ayuda a localizar saltos y cobertura espacial; para atribuirlos hay que consultar timestamps, marco fijo y cambios de mapa. Comparar MapPoints exige describir qué subsets se cuentan, si los puntos fueron corregidos/retirados y qué alineamiento se aplicó. No se iguala una nube dispersa ORB con una nube densa simulada sin definir correspondencia y protocolo.

**TODO — Figura/ejercicio:** timeline de estado/poses válidas más conteos de keyframes y MapPoints, junto a captura RViz2. Se generará desde salidas medidas del wrapper; las gráficas tendrán número de frames, seed/ruta y configuración asociados.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar puntos totales como métrica directa de calidad | Revisar observaciones, cobertura, persistencia y precisión disponible. |
| Interpretar hueco de trayectoria como inmovilidad | Distinguir tracking inválido de pose válida estacionaria. |
| Comparar densidad simulada con MapPoints por conteo | Definir regiones, escala y propiedad de correspondencia antes de evaluar. |

#### 💡 Resumen

- Estado de tracking y mapa complementan APE/RPE.
- Las métricas visuales de mapa dependen de la interfaz y semántica publicadas.
- Toda comparación debe preservar cobertura, marco y procedencia de datos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Keyframes/MapPoints](SLAM-visual-con-ORB-SLAM3#23-keyframes-mappoints-y-mapa-disperso) | Define las entidades que se observan. |
| [RViz2 y GUI](SLAM-visual-con-ORB-SLAM3#32-visualizacion-en-rviz2-y-gui-de-orb-slam3) | Da contexto a las capturas. |
| [Fallos controlados](#62-fallos-visuales-y-sensoriales-controlados) | Relaciona cambio observado con hipótesis. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3, artículo](https://arxiv.org/abs/2007.11898) | Estructuras de mapa, tracking y arquitectura multi-map. |
| [API `System.h`](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/include/System.h) | Estado y exportación de trayectorias disponible en upstream. |

## 8. Trabajo Final

### Objetivo

Realizar un recorrido reproducible de la casa con una modalidad que haya superado la validación del wrapper. Observar tracking y mapa en GUI/RViz2, guardar la trayectoria estimada, obtener ground truth separado y comparar resultados con alineamiento y métricas declarados.

### Secuencia de trabajo

1. Registrar commit/versión de ORB-SLAM3, wrapper, ROS 2 y Gazebo.
2. Elegir sensor y revisar settings, marco y reloj.
3. Ejecutar el mismo escenario/ruta y guardar la configuración usada.
4. Verificar tópicos, estado de tracking y transformación de cámara a cuerpo.
5. Asociar la estimación y ground truth temporalmente y declararlo.
6. Calcular APE/RPE según modalidad, reportando alineamiento, delta y cobertura.
7. Añadir capturas que ilustren tracking/mapa y discutir límites de simulación.

El informe no necesita decir que ORB-SLAM3 “funciona” de manera universal. Debe decir qué modalidad, configuración, ruta, versión y condiciones se ejecutaron; qué segmentos tuvieron tracking; qué errores se midieron; y qué hipótesis siguen sin verificarse en sensor físico.

**TODO — Workspace integrador Gazebo:** launch de la modalidad elegida y ruta de referencia con variables/versiones documentadas. **TODO — script Python:** generar asociación, gráficas, métricas y resumen de configuración desde los archivos capturados. **TODO — diagrama:** sensor → wrapper/System → visualización → evaluación. **TODO — vídeo del usuario:** recorrido breve y revisión de una salida; el guion identificará tracking, mapa, referencia y un límite observado.

### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Código, modos y formatos de salida de la biblioteca. |
| [Gazebo Harmonic y ROS 2](https://gazebosim.org/docs/harmonic/ros2_integration/) | Integración y bridge para transportar datos simulados. |
| [evo](https://github.com/MichaelGrupp/evo) | Inspección y evaluación de trayectorias. |
| [EuRoC MAV](https://projects.asl.ethz.ch/datasets/euroc-mav/) | Ejemplo de dataset con cámara, IMU, calibración y ground truth. |

---

## 🧭 Navegación

- ⬅️ [ROS 2, Gazebo Harmonic y pruebas por modalidad](ORB-SLAM3-ROS2-Gazebo-Harmonic)
- ⬅️ [Fundamentos y arquitectura](SLAM-visual-con-ORB-SLAM3)
- 🏠 [Inicio de esta wiki](Home)
