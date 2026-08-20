<a id="inicio-orb-slam3-4"></a>

# ORB-SLAM3 (4)

> Continuación de la hoja **ORB-SLAM3**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a ORB-SLAM3-(3)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(3))
- [🏠 Primera página de ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)

## ➡️ Página siguiente

- [Ir a ORB-SLAM3-(5)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(5))

---

<a id="indice-4"></a>

## 📑 Índice de esta página

- [10. Atlas](#10-atlas)
- [11. IMU](#11-imu)
- [12. Concurrencia](#12-concurrencia)

---

<a id="10-atlas"></a>

# 10. Atlas y multi-map

Atlas permite que el sistema conserve múltiples mapas cuando tracking se pierde y crea uno nuevo, y que posteriormente pueda reconocer solapamientos y fusionarlos. Esto mejora robustez respecto a una arquitectura que descarta todo el mapa tras una pérdida prolongada.

La jerarquía conceptual es Atlas → Maps → KeyFrames/MapPoints. Para comprender un merge hay que seguir cambios de ownership, transformaciones entre mapas y actualización de índices/DBoW.
### Bibliografía y enlaces de interés

- [ORBSLAM-Atlas](https://arxiv.org/abs/1908.11585) — Arquitectura multi-map.
- [Atlas.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Atlas.cc) — Gestión de mapas.

<a id="11-imu"></a>

# 11. IMU, preintegración e inicialización visual-inercial

Los modos inertiales añaden medidas IMU entre frames/keyframes. ORB-SLAM3 utiliza preintegración, estados con velocidad/bias y una inicialización inercial específica. La derivación completa de preintegración e inicialización se consulta en [SLAM → Visual-Inertial](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3)#8-vio).

En el código interesa localizar dónde se acumulan muestras, cómo se propaga estado, cuándo se optimizan biases y escala, y cómo cambian las restricciones según monocular-inertial o stereo-inertial.

- [ImuTypes.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/ImuTypes.cc)
- [Tracking.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Tracking.cc)
- [Optimizer.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Optimizer.cc)

Errores de timestamp o extrínsecos pueden parecer “fallos de ORB-SLAM3” aunque el algoritmo esté ejecutándose correctamente sobre datos inconsistentes.
### Bibliografía y enlaces de interés

- [Inertial-only optimization](https://arxiv.org/abs/2003.05766) — Inicialización inercial de ORB-SLAM3.
- [IMU preintegration](https://arxiv.org/abs/1512.02363) — Fundamentos generales.

<a id="12-concurrencia"></a>

# 12. Sincronización, threads y ciclo de vida

Tracking, LocalMapping, LoopClosing y Viewer pueden ejecutarse concurrentemente. Clases de mapa contienen mutexes y flags para evitar modificaciones incompatibles. Leer solo las funciones “algorítmicas” sin seguir los estados de parada/aceptación de keyframes puede dar una imagen incorrecta del sistema.

Para depurar deadlocks o condiciones de carrera conviene registrar thread, timestamp, mapa activo y keyframe. No añadir locks arbitrarios: un lock de mayor alcance puede eliminar tiempo real o introducir orden de adquisición inconsistente.

### Preguntas para leer cada thread

1. ¿Quién lo crea y destruye?
2. ¿Qué cola/flag consume?
3. ¿Qué objetos compartidos modifica?
4. ¿Cuándo puede solicitar parada/reset?
5. ¿Qué ocurre al cambiar de mapa?


### Atlas como mecanismo de robustez

Cuando tracking no puede continuar de forma fiable, iniciar un mapa nuevo evita contaminar el anterior con poses arbitrarias. Atlas mantiene ambos. Si place recognition encuentra solapamiento, el sistema estima la relación y ejecuta merge. Esto convierte una pérdida prolongada en una discontinuidad recuperable en vez de un fallo irreversible.

### Estado inercial y fases

En una modalidad visual-inercial puede existir tracking visual antes de que la inicialización inercial sea fiable. Deben distinguirse:

1. recolección inicial de movimiento;
2. estimación de gravedad/escala/bias;
3. optimización conjunta;
4. estado inertial estable;
5. posibles reinicializaciones o cambios de mapa.

Los flags del código reflejan estas transiciones; no deben interpretarse como simples booleanos aislados.

### Concurrencia y consistencia

Un keyframe puede estar siendo usado por LocalMapping mientras LoopClosing solicita detener el thread para una corrección global. El código utiliza protocolos de solicitud de stop, comprobación y release. Al modificar ORB-SLAM3, respetar esos protocolos es tan importante como mantener una ecuación correcta.

### Instrumentación recomendada

Añadir logs estructurados con:

```text
timestamp | thread | map_id | frame_id | keyframe_id | state | event | duration_ms
```

permite reconstruir temporalmente un fallo sin depender del Viewer.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [ORB-SLAM3-(5) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(5))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(5))

---

[⬆️ Volver al índice de esta página](#indice-4)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)
