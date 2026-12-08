# 🧩 Scene understanding — Mapeo semántico con cámara móvil en entorno estático

> Cómo convertir observaciones tomadas desde distintas posiciones en información semántica y geométrica expresada en un marco común.

⬅️ [Seguimiento de una escena cambiante con cámara fija](Scene-understanding-2-camara-fija-escena-dinamica) · ➡️ [Comprensión de una escena dinámica con cámara móvil](Scene-understanding-4-camara-movil-escena-dinamica)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Avanzado |
| Requisitos | Marcos de coordenadas, intrínsecos, pose, profundidad; conceptos de SLAM visual. |
| Entrada | Secuencia ordenada de cámara móvil, preferiblemente estéreo/RGB-D para escala métrica; calibración. |
| Resultado | Observaciones alineadas en un marco global aproximado, mapa semántico disperso o mapa denso según sensores/objetivo. |

## 🧭 Conocimientos previos

El [apartado 1](Scene-understanding-1-imagen-aislada) explica la semántica y geometría por frame; aquí añadimos pose. ORB-SLAM3 puede estimar trayectoria y mantener MapPoints, con diferencias según modo de cámara y sistema de coordenadas. Sus MapPoints son landmarks dispersos, no una nube de superficie completa. Para densidad y transformaciones se enlaza a [Open3D](Nubes-de-puntos-con-Open3D#1-2-sistemas-de-coordenadas-y-transformaciones).

## 📑 Índice de esta hoja

- [3. Mapeo semántico con cámara móvil en entorno estático](#3-mapeo-semantico-con-camara-movil-en-entorno-estatico)

  - [3.1. Pose de cámara como marco para fusionar vistas](#31-pose-de-camara-como-marco-para-fusionar-vistas)

  - [3.2. Fusionar semántica con MapPoints](#32-fusionar-semantica-con-mappoints)

  - [3.3. Del mapa disperso a mapa/objetos 3D](#33-del-mapa-disperso-a-mapaobjetos-3d)

<a id="3-mapeo-semantico-con-camara-movil-en-entorno-estatico"></a>
### Apartado 3 — Mapeo semántico con cámara móvil en entorno estático

Cuando la cámara se mueve, un objeto inmóvil se desplaza en la imagen. Para describir el entorno necesitamos relacionar cada observación con la pose desde la que se tomó y llevar geometría/semántica al mismo marco. Suponemos que el entorno es suficientemente estático durante el recorrido para que una solución SLAM/registro sea válida.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["3.1 · Poses y marcos"] --> B["3.2 · Evidencia semántica en MapPoints"]
    A --> C["3.3 · Mapa denso opcional"]
    B --> D["Objetos y relaciones globales"]
    C --> D
    click A "#31-pose-de-camara-como-marco-para-fusionar-vistas" "Pose"
    click B "#32-fusionar-semantica-con-mappoints" "Fusión semántica"
    click C "#33-del-mapa-disperso-a-mapaobjetos-3d" "Mapa denso"
```

<a id="3-1-pose-de-camara-como-marco-para-fusionar-vistas"></a>
### 3.1. Pose de cámara como marco para fusionar vistas

La pose conecta el sistema de coordenadas de la cámara con un marco de referencia elegido. Con una trayectoria fiable, un punto observado en una imagen se puede expresar en coordenadas comunes. La transformación rígida no «crea» geometría: solo cambia su marco. La calidad depende de calibración, sincronización, estimador y textura/iluminación del entorno.

#### Qué aporta y qué no aporta SLAM

Un sistema visual SLAM estima movimiento de cámara y una representación del entorno para localizarse mientras mapea. ORB-SLAM3 trabaja con modos monocular, estéreo, RGB-D y configuraciones visual-inerciales compatibles. En modo monocular sin otra referencia de escala, la reconstrucción tiene una ambigüedad de escala global; en estéreo/RGB-D hay fuentes de escala métrica bajo calibración y rango adecuados. Hay que consultar el modo exacto, configuración y API de la versión elegida: no todas las salidas tienen la misma escala ni están en el mismo marco.

Los MapPoints de ORB-SLAM3 corresponden a landmarks 3D asociados a características visuales que el sistema observa y mantiene. Son útiles para estimación/localización y estructura escasa. No cubren necesariamente superficies lisas, textura pobre, el interior de objetos ni todos los píxeles. La [arquitectura de tracking y mapas](SLAM-visual-con-ORB-SLAM3#2-1-tracking-y-caracteristicas-orb) y [mapeado/cierre de bucle](SLAM-visual-con-ORB-SLAM3#2-2-mapeado-cierre-de-bucle-y-atlas) se desarrolla en ese tema.

#### Transformaciones y sincronización

Sea `T_world_camera` la transformación que lleva puntos de cámara a mundo; para un punto homogéneo `p_camera`, `p_world = T_world_camera · p_camera`. Otra API puede entregar la transformación inversa (`T_camera_world`). Hay que verificarlo con la documentación, un frame de prueba y la visualización, no por el nombre del archivo. Todas las capturas, depth, pose y detecciones deben referirse al mismo tiempo o a una sincronización definida.

Las poses pueden ser ruidosas y acumular deriva. El cierre de bucle puede corregir parte de ella, pero los mapas o trayectorias pueden reajustarse; una entidad asociada a puntos de un mapa mutable necesita actualizarse o conservar su procedencia. No sumar posiciones de cámara como vectores en píxeles.

#### 🧪 Ejemplo integrado

La práctica reproducirá una secuencia y guardará por frame su pose y timestamp. Se mostrarán ejes de cámara y landmarks en el marco elegido. Un punto de prueba se transformará ida/vuelta para detectar errores de convención; la escala de la trayectoria se documentará.

> [!NOTE]
> TODO — Código: ejemplo Python que lea poses previamente calculadas (o salida de ORB-SLAM3 acordada), identifique el marco y convierta puntos/cajas de una observación al marco global; no implementará SLAM.
>
> TODO — Imagen: vista con dos o tres poses de cámara, ejes locales, trayectoria y un landmark fijo que cae en la misma ubicación global.
>
> TODO — Vídeo: reproducción de trayectoria estimada y keyframes sobre una escena de prueba, mostrando la diferencia entre coordenada de cámara y coordenada global.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Afirmar escala métrica en monocular sin referencia | Comprobar modo de sensor y existencia de escala externa; informar escala arbitraria si aplica. |
| Confundir transformación mundo-cámara con cámara-mundo | Revisar convención de la salida y probar transformación/inversa con puntos conocidos. |
| Tratar MapPoints como malla completa | Visualizar su distribución: son landmarks escasos; no representan todas las superficies. |
| Fusionar frames sin sincronía | Comparar timestamps de imagen/depth/pose; filtrar o sincronizar con política declarada. |
| Ignorar cierre de bucle/ajustes | El estimador puede reajustar poses; actualizar entidades dependientes o asociar a keyframes/mapa. |

#### 💡 Resumen

La pose permite unificar observaciones solo si marcos, escala y timestamps son compatibles. SLAM aporta localización y landmarks dispersos, no una verdad geométrica densa y definitiva.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [ORB-SLAM3: modos de sensor](SLAM-visual-con-ORB-SLAM3#1-2-modos-de-sensor-y-observabilidad) | Límites de observabilidad y diferencias entre sensores. |
| [ORB-SLAM3: tracking y ORB](SLAM-visual-con-ORB-SLAM3#2-1-tracking-y-caracteristicas-orb) | Tracking visual y características que sustentan las poses. |
| [ORB-SLAM3: mapas y cierre de bucle](SLAM-visual-con-ORB-SLAM3#2-2-mapeado-cierre-de-bucle-y-atlas) | MapPoints y optimización/mantenimiento del mapa. |
| [ORB-SLAM3: configuración/calibración](SLAM-visual-con-ORB-SLAM3#3-1-calibracion-configuracion-y-datos) | Preparación de sensores y secuencias. |
| [Open3D: sistemas de coordenadas](Nubes-de-puntos-con-Open3D#1-2-sistemas-de-coordenadas-y-transformaciones) | Transformaciones para geometría 3D. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [ORB-SLAM3 (paper)](https://arxiv.org/abs/2007.11898) | Modos monocular/estéreo/RGB-D, seguimiento, mapa y sistemas visual-inerciales/multimapa. |
| [ORB-SLAM3: repositorio oficial](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Implementación, configuración e interfaces disponibles en el repositorio. La API exacta debe verificarse para la versión usada. |

<a id="3-2-fusionar-semantica-con-mappoints"></a>
### 3.2. Fusionar semántica con MapPoints

Una forma de construir un mapa semántico disperso es proyectar MapPoints en los frames donde podrían ser visibles y recoger qué máscaras/clases los cubren. Cada punto acumula evidencia a lo largo de varias vistas. Esto da etiquetas asociadas a landmarks, no detecciones nuevas ni segmentación completa de objetos.

#### Proyección, visibilidad y evidencia

Para un MapPoint `P_world`, se transforma a la cámara del frame y se proyecta con intrínsecos. Solo puede compararse con una máscara si queda delante de la cámara, dentro de la imagen y es visible (no ocluido por otro objeto). Un test de profundidad o visibilidad ayuda; usar únicamente la proyección 2D puede asignar la etiqueta del objeto delantero a puntos del fondo.

Un flujo razonable:

1. Recibir frame, detecciones/máscaras y pose correspondiente.
2. Convertir o recuperar MapPoints en el marco correcto.
3. Proyectar los puntos; descartar los que quedan fuera o detrás de cámara.
4. Comprobar máscara, profundidad/oclusiones y calidad de detección.
5. Añadir evidencia ponderada a la etiqueta/instancia candidata, guardando vistas fuente.
6. Resolver o mantener conflictos; no forzar etiqueta si los votos están equilibrados.

La clase es más estable que la pertenencia a una instancia. Dos objetos de igual clase pueden compartir puntos cercanos en proyección; cajas sobrepuestas y límites de máscara imprecisos crean contaminación. Un voto mayoritario no corrige una mala pose sistemática: si todos los frames están mal alineados, el error se refuerza.

#### MapPoint no significa objeto

Un MapPoint es un landmark geométrico. Un objeto semántico suele abarcar múltiples puntos y puede contener zonas sin puntos. Agrupar puntos para una instancia requiere una capa de asociación adicional; además, los puntos de objetos dinámicos no pertenecen a un mapa estático consistente. En este apartado suponemos entorno estático. El apartado siguiente explicará cómo revisar ese supuesto.

Una puntuación acumulada se puede representar como evidencia (cuentas o vector de votos) y no como certeza infalible:

```text
map_point_42: {mesa: 5, silla: 1}, vistas_validas: 6, estado: etiqueta_provisional
```

Si una imagen no se ve con claridad, no debe sumar el mismo peso que una vista nítida. Tampoco se deben contar repetidamente frames casi idénticos como evidencia independiente sin tenerlo en cuenta.

#### 🧪 Ejemplo integrado

La práctica coloreará MapPoints según detecciones/máscaras y permitirá inspeccionar puntos de borde o conflicto. Se comparará una sola vista con evidencia de varias vistas; las etiquetas sin votos suficientes se dejarán como desconocidas.

> [!NOTE]
> TODO — Código: fusión Python de votos por landmark usando secuencia preparada de poses, puntos, máscaras y scores; guardar observaciones fuente y aplicar umbral explícito de validez/visibilidad.
>
> TODO — Imagen: proyección de MapPoints sobre una máscara, con fondo ocluido y puntos limítrofes destacados para mostrar asociaciones inseguras.
>
> TODO — Vídeo: caminar alrededor de un objeto estático y mostrar cómo varias vistas aumentan/corrigen el consenso de etiquetas en puntos dispersos.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Etiquetar todos los puntos dentro de una caja 2D | Usar máscara y comprobar oclusión/profundidad; una caja incluye fondo. |
| Confundir landmark con instancia | Agrupar landmarks por objeto explícitamente; la etiqueta del punto no crea por sí sola el nodo objeto. |
| Acumular votos de pose incorrecta como evidencia | Inspeccionar reproyección/residuales y descartar frames mal localizados. |
| Convertir mayoría en confianza calibrada | Guardar conteos, número de vistas y política; calibrar si se requiere probabilidad. |

#### 💡 Resumen

La semántica puede fusionarse sobre landmarks dispersos mediante proyección, visibilidad y votos temporales. Las máscaras y pose pueden fallar, y la agrupación de puntos en objetos es una operación adicional.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [ORB-SLAM3: mapeado y MapPoints](SLAM-visual-con-ORB-SLAM3#2-2-mapeado-cierre-de-bucle-y-atlas) | Fuente de landmarks dispersos y su relación con el mapa. |
| [YOLO: detección/segmentación](Deteccion-visual-con-YOLO#1-1-deteccion-clasificacion-y-segmentacion) | Proporciona etiquetas y regiones por frame. |
| [Visión 2D: keypoints y descriptores](Vision-2D-geometria-y-caracteristicas#61-detectores-de-esquinas-y-puntos-clave) | Describe features que apoyan tracking y correspondencias. |
| [Visión 2D: matching/verificación](Vision-2D-geometria-y-caracteristicas#63-matching-y-criterios-de-correspondencia) | Contexto de correspondencias geométricamente verificadas. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [ORB-SLAM3 (paper)](https://arxiv.org/abs/2007.11898) | Mapa de landmarks y observaciones asociadas en el sistema SLAM. |
| [SceneGraphFusion](https://arxiv.org/abs/2103.14898) | Ejemplo de fusión semántica/geométrica incremental a nivel de escena desde RGB-D. |

<a id="3-3-del-mapa-disperso-a-mapaobjetos-3d"></a>
### 3.3. Del mapa disperso a mapa/objetos 3D

Si se necesita la forma de superficies o una asociación espacial más densa, la salida escasa de SLAM puede no bastar. Una fuente RGB-D o estéreo crea puntos de superficie observada; sus puntos se transforman con poses y se integran en mapa común. Open3D proporciona herramientas de nube, registro e integración, pero no identifica semánticamente objetos por sí mismo.

#### Cuándo elegir sparse, nube o superficie

| Salida | Adecuada cuando | Coste/límite |
|---|---|---|
| MapPoints sparse | Localización, estructura aproximada y asociación económica | No cubre superficies densas ni todo objeto. |
| Nube acumulada | Inspeccionar/medir geometría observada | Memoria, duplicados, ruido y solapes entre vistas. |
| Volumen TSDF/malla | Obtener superficie integrada de secuencia RGB-D | Requiere depth/pose; errores se acumulan y la integración puede borrar o suavizar detalles. |
| Objetos 3D segmentados | Consultar instancias geométricas | Requiere separar puntos/superficies por máscara y mantener identidad/asociación. |

La transformación de cada nube local a global depende de la pose y convención. Voxelizar puede reducir coste y hacer comparable la densidad, pero pierde detalle: se elige un tamaño de voxel ligado a escala y uso posterior. La fusión de muchas capturas requiere poses suficientemente consistentes; un registro defectuoso produce paredes dobles o superficies fantasma. Véanse [voxelización](Nubes-de-puntos-con-Open3D#2-1-voxelizacion-y-muestreo), [fusión de capturas](Nubes-de-puntos-con-Open3D#5-1-fusion-de-capturas-y-superficies) y [validación del registro](Nubes-de-puntos-con-Open3D#5-2-validacion-y-diagnostico-del-registro).

Open3D documenta un sistema RGB-D con fragmentos, registro/alineación y luego integración para generar una reconstrucción. Su odometría RGB-D entre pares calcula una transformación, pero no debe confundirse con un SLAM general equivalente a ORB-SLAM3 ni asumir que resuelve todos los cierres de bucle/escenas dinámicas. Es necesario escoger un pipeline compatible con el sensor y objetivo.

#### Asociación semántica de geometría densa

Una máscara por frame puede seleccionar puntos de depth de esa observación; tras transformar los puntos por pose, se pueden integrar en una capa con etiquetas. Persisten problemas de oclusión, bordes, máscaras incompletas, deriva y apariciones dinámicas. El mapa de superficie, los nodos de objetos y las relaciones espaciales deben seguir siendo capas distinguibles para no perder procedencia.

#### 🧪 Ejemplo integrado

La práctica compara landmarks de SLAM con nube de RGB-D fusionada. Se usarán poses proporcionadas y capturas cortas, para no mezclar la implementación de odometría con el propósito de estudiar escena semántica. Se observarán zonas sin depth y el efecto de una pose mal alineada.

> [!NOTE]
> TODO — Código: ejemplo Python/Open3D que transforme y fusione nube RGB-D de varios frames con poses suministradas, reduzca por voxel y preserve una etiqueta/índice de observación para estudiar la asociación.
>
> TODO — Imagen: comparación lado a lado de mapa de landmarks, nube acumulada y superficie integrada, indicando qué consultas permite cada una.
>
> TODO — Vídeo: mostrar integración incremental de una habitación y un error de alineamiento con geometría doble, seguido de una inspección/validación.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Pedir geometría densa a un mapa de puntos ORB | Inspeccionar cobertura; usar depth/estéreo e integración si hace falta superficie. |
| Suponer que Open3D reconoce clases | Es biblioteca de geometría 3D; semántica debe venir de modelo/etiquetas y asociarse. |
| Integrar con poses desalineadas | Buscar superficies dobles y revisar error de registro/loop closure antes de fusionar. |
| Usar voxel grande sin medir pérdida | Comparar con resolución objetivo y tamaño de objetos; justificar el voxel. |
| Fusionar una persona en un mapa asumido estático | Filtrar o tratar aparte dinámicos; este apartado presupone escena estática. |

#### 💡 Resumen

Sparse, nube y malla son representaciones con densidad/coste distintos. Open3D ayuda a procesar/fusionar geometría; la semántica, la pose y la identidad de objetos requieren módulos y políticas adicionales.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [Open3D: fusión de capturas y superficies](Nubes-de-puntos-con-Open3D#5-1-fusion-de-capturas-y-superficies) | Fusión geométrica de varias vistas. |
| [Open3D: voxelización](Nubes-de-puntos-con-Open3D#2-1-voxelizacion-y-muestreo) | Reducción de densidad y coste de nube. |
| [Open3D: validación del registro](Nubes-de-puntos-con-Open3D#5-2-validacion-y-diagnostico-del-registro) | Diagnóstico de alineamientos incorrectos. |
| [ORB-SLAM3: mapas y métricas](SLAM-visual-con-ORB-SLAM3#41-trayectorias-mapas-y-metricas) | Inspección de trayectoria/mapa del SLAM. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [Open3D: Reconstruction system overview](https://www.open3d.org/docs/latest/tutorial/reconstruction_system/system_overview.html) | Pipeline documentado con fragmentos RGB-D, registro, refinamiento e integración de escena. |
| [Open3D: RGB-D odometry](https://www.open3d.org/docs/latest/tutorial/pipelines/rgbd_odometry.html) | Transformación estimada entre pares RGB-D y supuestos de entrada. |
| [Open3D: RGB-D integration](https://www.open3d.org/docs/latest/tutorial/pipelines/rgbd_integration.html) | Integración de imágenes RGB-D en representación geométrica. |

### 💡 Ideas clave

- La pose es la bisagra entre percepciones locales y un mapa global.
- Monocular puede carecer de escala métrica absoluta; revisar modo de sensor/calibración.
- MapPoints son landmarks escasos; no son nube densa ni nodos de objeto automáticamente.
- Open3D procesa geometría; la asociación semántica y dinámica es una responsabilidad adicional.

### ⚠️ Errores habituales del apartado

| Confusión | Cómo reconocerla o corregirla |
|---|---|
| «ORB-SLAM3 me da la nube de toda la habitación» | Distinguir mapa disperso y reconstrucción de superficie. |
| «La pose transforma un detector en objeto 3D perfecto» | Comprobar profundidad, máscara, calibración, visibilidad y error de pose. |
| «Un punto en máscara pertenece seguro al objeto» | Evaluar oclusión, profundidad y bordes, y acumular evidencia con cautela. |

---

## 🧭 Navegación

- ⬅️ [Seguimiento de una escena cambiante con cámara fija](Scene-understanding-2-camara-fija-escena-dinamica)
- ➡️ [Comprensión de una escena dinámica con cámara móvil](Scene-understanding-4-camara-movil-escena-dinamica)
- 🏠 [Inicio de esta wiki](Home)
