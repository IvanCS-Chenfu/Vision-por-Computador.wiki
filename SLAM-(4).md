<a id="inicio-slam-4"></a>

# SLAM (4)

> Continuación de la hoja **SLAM**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a SLAM-(3)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(3))
- [🏠 Primera página de SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)

---

<a id="indice-4"></a>

## 📑 Índice de esta página

- [9. Inicialización](#9-inicializacion)
- [10. Evaluación](#10-evaluacion)
- [11. Fallos y migración](#11-fallos)

---

<a id="9-inicializacion"></a>

# 9. Inicialización, escala y degeneraciones

Un estimador no lineal necesita una estimación inicial suficientemente cercana. En monocular, iniciar mapa exige paralaje y decidir entre modelos como homografía o fundamental según geometría/movimiento. En estéreo/RGB-D la profundidad simplifica arranque. En visual-inercial hay que estimar además gravedad, escala y biases.

Degeneraciones típicas: rotación pura monocular, escena casi plana para ciertos modelos, poca excitación IMU, movimientos repetitivos, blur y sincronización incorrecta. Detectarlas es preferible a “forzar” una solución numérica.
### Bibliografía y enlaces de interés

- [ORB-SLAM initialization](https://arxiv.org/abs/1502.00956) — Inicialización automática monocular.
- [Observability-aware VINS](https://arxiv.org/abs/1711.02508) — Contexto sobre observabilidad visual-inercial.

<a id="10-evaluacion"></a>

# 10. Evaluación y datasets

Una trayectoria debe evaluarse con ground truth cuando exista. **ATE** mide error absoluto de trayectoria tras el alineamiento apropiado; **RPE** evalúa movimiento relativo y deriva local. En monocular puede requerirse alineamiento Sim(3) por escala; en sistemas métricos, SE(3) según protocolo.

Datasets recomendados: EuRoC MAV, TUM RGB-D, TUM-VI y KITTI. El repositorio contiene scripts de descarga o instrucciones, pero no versiona datasets grandes.

### Protocolo mínimo

1. fijar secuencia y configuración;
2. guardar commit del código;
3. ejecutar varias veces si hay no determinismo;
4. conservar trayectoria estimada;
5. aplicar el mismo alineamiento/métrica a todas las variantes;
6. acompañar una captura con ATE/RPE y tasa de tracking.
### Bibliografía y enlaces de interés

- [TUM RGB-D benchmark](https://cvg.cit.tum.de/data/datasets/rgbd-dataset) — Dataset y herramientas de evaluación.
- [EuRoC MAV](https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets) — Visual-inercial.
- [evo](https://github.com/MichaelGrupp/evo) — Herramienta habitual para evaluar trayectorias.

<a id="11-fallos"></a>

# 11. Fallos, diseño y migración futura

### Fallos habituales

| Síntoma | Posibles causas |
|---|---|
| pérdida frecuente de tracking | blur, poca textura, exposición, pocos inliers, mala calibración |
| escala incorrecta | monocular sin referencia métrica, inicialización VI defectuosa |
| mapa doble tras loop | falso positivo, mala verificación geométrica, optimización inconsistente |
| deriva rápida | asociaciones pobres, baseline insuficiente, mala incertidumbre |
| VIO inestable | timestamps, extrínsecos cámara–IMU, biases, poca excitación |

### Frontera de esta hoja

La teoría general termina aquí. La implementación concreta continúa en [ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3). ORB-SLAM3 no repite BA, pose graph, relocalización ni preintegración: enlaza a estos apartados y explica **cómo los implementa**.

### Migración futura a Robótica

Cuando exista la wiki de Robótica:

1. copiar `SLAM`, `SLAM-(2)`, `SLAM-(3)` y `SLAM-(4)` sin reescribir;
2. conservar anclas;
3. actualizar las URLs de ORB-SLAM3 para apuntar al nuevo repositorio;
4. retirar las entradas SLAM del sidebar de Visión por Computador.

Este diseño evita modificar el contenido de ORB-SLAM3 al migrar.


### Métricas de trayectoria

Si $T_i^{gt}$ es ground truth y $T_i^{est}$ estimación alineada, un error absoluto puede definirse mediante

```math
E_i=(T_i^{gt})^{-1}ST_i^{est},
```

con $S$ la alineación permitida por el protocolo. ATE suele resumir las traslaciones de $E_i$ con RMSE. Para RPE se comparan movimientos relativos separados por un intervalo $\Delta$.

El protocolo debe indicar si la alineación es $SE(3)$ o $Sim(3)$; permitir escala en un método métrico puede ocultar un error real.

### Evaluar más que ATE

- porcentaje de frames con tracking;
- tiempo hasta inicialización;
- número de pérdidas y relocalizaciones;
- tamaño de mapa;
- coste por thread;
- error tras loops;
- consumo de memoria;
- sensibilidad a seed/orden cuando exista no determinismo.

### Diseño para la migración

Las páginas SLAM contienen teoría general y no dependen de rutas internas del repositorio OpenCV salvo enlaces de contexto. Esto permite copiar los cuatro `.md` a Robótica, actualizar el prefijo de URL y conservar anclas. ORB-SLAM3 apunta a anclas semánticas (`4-1-ba`, `5-loop`, `8-vio`...), por lo que no requiere reescritura.

---

## ⬅️ Volver a las páginas anteriores

- [🏠 Volver a SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)

[⬆️ Volver al índice de esta página](#indice-4)
