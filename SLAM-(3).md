<a id="inicio-slam-3"></a>

# SLAM (3)

> Continuación de la hoja **SLAM**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a SLAM-(2)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2))
- [🏠 Primera página de SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)

## ➡️ Página siguiente

- [Ir a SLAM-(4)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(4))

---

<a id="indice-3"></a>

## 📑 Índice de esta página

- [6. Mapas](#6-mapas)
- [6.1. Keyframes](#6-1-keyframes)
- [6.2. Relocalización](#6-2-relocalizacion)
- [7. Visual SLAM](#7-visual)
- [8. Visual-Inertial](#8-vio)

---

<a id="6-mapas"></a>

# 6. Mapas, keyframes y relocalización

Un mapa SLAM no tiene por qué ser una reconstrucción densa. En sistemas feature-based suele contener keyframes, landmarks, observaciones y relaciones de covisibilidad. La representación se diseña para localización y optimización; una nube densa puede generarse después a partir de poses.
### Bibliografía y enlaces de interés

- [ORB-SLAM 2015](https://arxiv.org/abs/1502.00956) — Keyframes, covisibility, relocalización y loop closure.
- [ORB-SLAM2](https://arxiv.org/abs/1610.06475) — Extensión a stereo y RGB-D.

<a id="6-1-keyframes"></a>

## 6.1. Keyframes y landmarks

Guardar todos los frames hace crecer cómputo y redundancia. Un keyframe conserva una observación representativa cuando aporta baseline, nuevos puntos o cobertura. Los landmarks guardan posición y observaciones asociadas; su calidad depende de paralaje, número de vistas y reproyección.

La covisibility entre keyframes puede definirse por landmarks compartidos. Esta estructura guía selección de vecinos para tracking y local BA.

<a id="6-2-relocalizacion"></a>

## 6.2. Relocalización y recuperación

Cuando tracking se pierde, el sistema intenta reconocer un keyframe candidato y recuperar pose mediante correspondencias 2D–3D y PnP/RANSAC. Relocalización no es lo mismo que loop closure: ambas usan reconocimiento de lugar, pero una recupera tracking y otra introduce una restricción global entre regiones ya mapeadas.

<a id="7-visual"></a>

# 7. Visual SLAM

Visual SLAM puede ser feature-based, directo o híbrido. Feature-based minimiza errores sobre puntos/lineas; métodos directos usan intensidades fotométricas. Monocular necesita inicializar estructura y escala arbitraria; estéreo/RGB-D obtienen profundidad inicial de forma directa.

Las decisiones de frontend (features, exposición, rolling shutter) afectan al backend. Una escena sin textura es problemática para features; una variación fotométrica fuerte lo es para métodos directos.

<a id="8-vio"></a>

# 8. Visual-Inertial SLAM

VIO/VI-SLAM añade IMU: acelerómetros miden fuerza específica y giróscopos velocidad angular. El estado suele incluir pose, velocidad y biases. Como IMU funciona a alta frecuencia, integrar cada muestra como factor independiente sería caro; la **preintegración** resume las medidas entre keyframes manteniendo dependencia con biases.

Calibración cámara–IMU y sincronización temporal son críticas. La inicialización debe estimar escala, gravedad, velocidades y biases de forma consistente. Excitación insuficiente del movimiento produce baja observabilidad.
### Bibliografía y enlaces de interés

- [Forster et al. IMU Preintegration](https://arxiv.org/abs/1512.02363) — Preintegración on-manifold.
- [Campos et al. 2020](https://arxiv.org/abs/2003.05766) — Inicialización inercial usada por ORB-SLAM3.


### Política de keyframes

Insertar un keyframe es una decisión de información y recursos. Señales típicas:

- han pasado suficientes frames/tiempo;
- tracking sigue siendo válido;
- disminuye número de puntos seguidos;
- aparece suficiente baseline respecto a keyframes existentes;
- LocalMapping puede aceptar trabajo.

Una política demasiado frecuente aumenta mapa y BA; demasiado escasa reduce triangulación y cobertura.

### Estado visual-inercial típico

Un estado de keyframe puede incluir

```math
x_i=\{R_i,p_i,v_i,b_i^g,b_i^a\},
```

más landmarks y calibraciones según el sistema. La IMU conecta estados consecutivos mediante factores preintegrados que dependen de biases. La gravedad introduce una dirección física observable bajo movimiento suficiente.

### Preintegración conceptual

En vez de reintegrar cientos de muestras IMU cada vez que cambia la estimación de pose, se preintegran incrementos relativos entre dos instantes y se mantienen jacobianos respecto a bias para corregirlos eficientemente durante optimización.

### Relocalización vs loop vs merge

| Evento | Estado previo | Resultado |
|---|---|---|
| relocalización | tracking perdido | recuperar pose en un mapa existente |
| loop closure | tracking activo | restricción entre zona actual y pasada del mismo mapa |
| map merge | existen mapas separados | estimar relación y fusionar estructuras |

ORB-SLAM3 implementa los tres conceptos y por eso su Atlas merece un bloque propio.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [SLAM-(4) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(4))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(4))

---

[⬆️ Volver al índice de esta página](#indice-3)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)
