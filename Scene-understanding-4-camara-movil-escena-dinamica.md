# 🧩 Scene understanding — Comprensión de una escena dinámica con cámara móvil

> Cómo separar el movimiento propio de la cámara del movimiento independiente de objetos y mantener una descripción útil mientras ambos ocurren.

⬅️ [Mapeo semántico con cámara móvil en entorno estático](Scene-understanding-3-camara-movil-escena-estatica) · ➡️ [Trabajo Final](Scene-understanding#5-trabajo-final-describir-una-habitacion-bajo-cuatro-condiciones)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Avanzado |
| Requisitos | Pose y mapa; detecciones/segmentación; tracking; geometría de cámara y relaciones temporales. |
| Entrada | Secuencia de cámara móvil con fondo y al menos un objeto potencialmente móvil. |
| Resultado | Estimación más robusta del movimiento de cámara, mapa estático razonable y tracks/relaciones temporales separados. |

## 🧭 Conocimientos previos

El [apartado 3](Scene-understanding-3-camara-movil-escena-estatica) describe el caso en que todos los puntos válidos se suponen estáticos. Aquí ese supuesto se rompe. Un detector puede sugerir categorías que a menudo se mueven, pero solo una observación temporal y geométrica puede mostrar que una instancia concreta se desplaza. Se reutilizan [tracking](Scene-understanding-2-camara-fija-escena-dinamica#22-identidad-y-estado-a-traves-del-video), la [geometría epipolar](Vision-2D-y-reconstruccion-geometrica#4-1-geometria-epipolar-y-rectificacion) y los [límites de ORB-SLAM3](SLAM-visual-con-ORB-SLAM3#4-2-fallos-y-limites-de-uso).

## 📑 Índice de esta hoja

- [4. Comprensión de una escena dinámica con cámara móvil](#4-comprension-de-una-escena-dinamica-con-camara-movil)

  - [4.1. Separar ego-motion y movimiento de objetos](#41-separar-ego-motion-y-movimiento-de-objetos)

  - [4.2. SLAM robusto y mapa estático en presencia de dinámicos](#42-slam-robusto-y-mapa-estatico-en-presencia-de-dinamicos)

  - [4.3. Grafo temporal con objetos estáticos y dinámicos](#43-grafo-temporal-con-objetos-estaticos-y-dinamicos)

<a id="4-comprension-de-una-escena-dinamica-con-camara-movil"></a>
### Apartado 4 — Comprensión de una escena dinámica con cámara móvil

La escena observada cambia por dos causas: la cámara se traslada/rota y ciertas entidades tienen movimiento propio. Para una cámara monocular, el flujo de casi todo el fondo puede ser grande aunque nada en el mundo se mueva. El problema consiste en estimar una explicación global del movimiento y analizar los residuos, considerando que la profundidad y la pose también son inciertas.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["4.1 · Pose y movimiento residual"] --> B["4.2 · Proteger tracking/mapa estático"]
    A --> C["4.3 · Representar capas y tiempo"]
    B --> C
    click A "#41-separar-ego-motion-y-movimiento-de-objetos" "Separar movimientos"
    click B "#42-slam-robusto-y-mapa-estatico-en-presencia-de-dinamicos" "SLAM robusto"
    click C "#43-grafo-temporal-con-objetos-estaticos-y-dinamicos" "Grafo temporal"
```

<a id="4-1-separar-ego-motion-y-movimiento-de-objetos"></a>
### 4.1. Separar ego-motion y movimiento de objetos

**Ego-motion** es el movimiento de la cámara. Un punto estático del entorno puede moverse por la imagen a causa de la cámara; su desplazamiento depende de la rotación, traslación, profundidad e intrínsecos. Por tanto, observar flujo/píxeles cambiantes no demuestra que el objeto se mueva en el mundo.

#### Modelo global y residuo

Si una estimación de pose y profundidad predice dónde debería proyectarse un punto estático en el siguiente frame, la diferencia entre proyección predicha y observada es un **residuo de movimiento**. Un residuo sostenido y coherente dentro de una instancia puede apoyar la hipótesis de que se mueve. Pero también puede originarse en pose equivocada, depth ruidoso, correspondencia incorrecta, rolling shutter, oclusión o movimiento de partes articuladas.

Sin depth, se pueden usar correspondencias y modelos geométricos (p. ej. epipolaridad/homografía bajo supuestos apropiados) para estimar la transformación dominante o encontrar outliers; estos métodos no producen automáticamente velocidad 3D de cada objeto. La [geometría epipolar](Vision-2D-y-reconstruccion-geometrica#4-1-geometria-epipolar-y-rectificacion) ayuda a validar correspondencias, no a reemplazar el análisis completo de escena.

Una inferencia robusta combina pistas:

1. **Semántica como prior:** detección/máscara propone regiones candidatas; las clases no conocidas siguen siendo posibles dinámicos.
2. **Pose/cámara:** estimar movimiento a partir de puntos que parecen estáticos y geometría disponible.
3. **Predicción estática:** proyectar puntos/estructura con la pose y comparar con la observación.
4. **Residuo temporal:** buscar desplazamiento consistente, no un único outlier.
5. **Depth/escala:** cuando disponible, estimar movimiento relativo métrico con timestamps/unidades compatibles.
6. **Decisión con incertidumbre:** dinámico, estático probable, ambiguo o no evaluable; permitir que nuevas vistas cambien la decisión.

Un automóvil estacionado no es dinámico solo por su clase. Una caja que se desplaza en imagen al girar la cámara puede ser estática. La categoría semántica aporta expectativa; el movimiento requiere evidencia de cambio respecto a un marco compensado.

Los trackers de detección pueden incluir compensación de movimiento global para ayudar a asociar cajas entre frames. Esa compensación (por ejemplo un warp afín estimado sobre el plano de imagen) mejora tracking, pero no equivale por sí sola a una pose rígida métrica, mapa 3D o velocidad mundial. Hay que distinguir la tarea de tracking de la estimación de movimiento de cámara.

#### 🧪 Ejemplo integrado

La práctica contrastará un paneo de cámara sobre muebles quietos y un objeto que sí se desplaza. Primero se dibujará flujo bruto; después se compensará movimiento global/pose; finalmente se examinarán residuos por instancia y se marcarán ambiguos los casos con profundidad o pose insuficiente.

> [!NOTE]
> TODO — Código: ejemplo Python con secuencia de cámara móvil, detecciones y poses/depth suministradas; calcular desplazamiento esperado/observado o compensación 2D y clasificar estados bajo umbrales explícitos, sin presentar el umbral como verdad universal.
>
> TODO — Imagen: vectores de movimiento aparente y residuos tras compensar paneo; destacar un objeto estático del fondo y uno móvil.
>
> TODO — Vídeo: cámara panea por la sala mientras un objeto se mueve; comparar cajas/flujo antes y después de compensar la cámara.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Inferir movimiento por cambio de píxeles | Compensar cámara/escena estática antes de interpretar residuo. |
| Marcar dinámica toda clase «persona/coche» | Una instancia puede estar parada; clase es prior, no estado cinemático. |
| Declarar velocidad 3D desde flujo 2D | Se necesita geometría/escala y tiempo; sin ellos indicar movimiento aparente. |
| Usar compensación afín de tracker como pose métrica | La compensación reubica estados de imagen para matching; no entrega necesariamente transformación 3D. |
| Tomar un residuo aislado como prueba | Pedir consistencia temporal y controlar error de pose/depth/oclusión. |

#### 💡 Resumen

Movimiento en imagen mezcla ego-motion y movimiento de escena. Semántica sirve de prior; para decidir si una instancia se mueve se necesita compensación geométrica/temporal y una salida que admita ambigüedad.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [ORB-SLAM3: tracking y características ORB](SLAM-visual-con-ORB-SLAM3#2-1-tracking-y-caracteristicas-orb) | Fuente posible de seguimiento y movimiento de cámara. |
| [Visión 2D: geometría epipolar](Vision-2D-y-reconstruccion-geometrica#4-1-geometria-epipolar-y-rectificacion) | Restricciones para correspondencias entre vistas. |
| [YOLO: límites de las predicciones](Deteccion-visual-con-YOLO#4-2-analisis-de-errores-y-limites) | Errores de clase/máscara que afectan selección de regiones dinámicas. |
| [Ultralytics: tracking](https://docs.ultralytics.com/modes/track/) | Compensación de movimiento de cámara en ciertos trackers y su alcance. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [Ultralytics: tracking](https://docs.ultralytics.com/modes/track/) | Algunos trackers configuran camera-motion compensation para matching de estados en imagen; no se describe como pose SLAM métrica. |
| [ORB-SLAM3 (paper)](https://arxiv.org/abs/2007.11898) | Estimación de estado de cámara a partir de observaciones visuales y modos de sensor. |

<a id="4-2-slam-robusto-y-mapa-estatico-en-presencia-de-dinamicos"></a>
### 4.2. SLAM robusto y mapa estático en presencia de dinámicos

Un SLAM visual estándar suele apoyarse en la hipótesis de que la mayoría de características observadas son estáticas. Una persona que cruza puede aportar correspondencias incompatibles con el movimiento de cámara y contaminar pose/mapa. Sin embargo, borrar cualquier feature en una caja de una clase potencialmente móvil puede dejar pocas correspondencias, especialmente si una gran parte de la imagen contiene objetos de esa categoría inmóviles.

#### Semántica como pista, geometría como comprobación

Un enfoque posible aplica una máscara semántica como **prior**: evita inicialmente usar píxeles de clases dinámicas probables. Una etapa geométrica/temporal comprueba si las observaciones restantes apoyan el modelo de cámara, y puede identificar outliers dinámicos o corregir clasificación. La política puede ser suave (reducir peso) o fuerte (excluir); el coste de falsos positivos/falsos negativos debe considerarse.

| Caso | Riesgo si se filtra solo por clase | Comprobación o respuesta |
|---|---|---|
| Silla etiquetada como clase potencialmente móvil | Eliminar features estáticas útiles | Usar evidencia de movimiento, no solo etiqueta. |
| Persona no detectada | Sus features contaminan estimación | Verificación geométrica y detección de outliers independiente de clases conocidas. |
| Máscara imprecisa en borde | Filtrar puntos de pared o dejar puntos del objeto | Dilatar/erosionar con criterio y validar efecto; combinar con residuo/profundidad. |
| Escena con muchos dinámicos | Pocos puntos estáticos y tracking mal condicionado | Reconocer baja observabilidad; usar sensores/fuentes adicionales o fallar de forma explícita. |

La integración no es un simple «conectar YOLO a ORB-SLAM3»: se deben sincronizar frames, alinear resolución y calibración, transformar máscaras al nivel de características, definir el filtro/ponderación, tratar mapas y tracks, medir coste y evaluar pose/mapa. La implementación estándar de ORB-SLAM3 no debe darse por capaz de realizar filtrado semántico dinámico automáticamente; el tema [fallos y límites de uso](SLAM-visual-con-ORB-SLAM3#4-2-fallos-y-limites-de-uso) detalla sus supuestos.

#### Qué muestran sistemas integrados

La literatura ofrece sistemas de investigación que combinan estos módulos. DynaSLAM se construyó sobre ORB-SLAM2 y añadió tratamiento de objetos dinámicos/ocultamientos. DynaSLAM II integra tracking multiobjeto y SLAM en configuraciones estéreo/RGB-D. SEG-SLAM informa una integración basada en ORB-SLAM3, YOLOv5/segmentación y filtrado geométrico. Estos trabajos demuestran que la combinación tiene sentido técnico; no aseguran que el código sea plug-and-play, actual, compatible con nuestras versiones o adecuado para la práctica. Primero se estudia el pipeline y los requisitos; si la reproducción no es viable, se hará una comparación conceptual y un filtro offline acotado.

En una arquitectura práctica pueden existir dos mapas: un mapa estático de fondo para localización y reconstrucción, y una capa de objetos dinámicos con tracks/estado temporal. No es obligación que cada sistema tenga dos estructuras físicas; es una separación lógica para no integrar una persona cambiante como pared permanente y para poder preguntar dónde se observó.

#### 🧪 Ejemplo integrado

La práctica comparará un mapa sin filtrar y otro con prior semántico y comprobación geométrica. Medirá el efecto en número de features inliers y estabilidad de pose/mapa, no solo la apariencia. Se incluirán límites: una clase mal detectada y un objeto móvil no reconocido.

> [!NOTE]
> TODO — Código: evaluación offline sobre secuencia reproducible; comparar máscara semántica simple con máscara más verificación geométrica o adaptar un sistema existente solo después de comprobar repositorio, licencia, dependencias y compatibilidad.
>
> TODO — Imagen: misma reconstrucción/mapa antes y después de filtrar, junto a la máscara utilizada y leyenda de falsos positivos/falsos negativos.
>
> TODO — Vídeo: persona en movimiento mientras cámara recorre el fondo; mostrar pose/mapa con contaminación y resultado de la estrategia filtrada.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Quitar todos los puntos de clases candidatas | Puede destruir observabilidad; verificar movimiento y preservar regiones quietas cuando sea seguro. |
| Pensar que YOLO ve cualquier objeto dinámico | Detectores tienen vocabulario/errores; complementar con geometría y outlier detection. |
| Asumir que ORB-SLAM3 estándar ignora dinámicos | Leer configuración/API; el filtrado integrado requiere modificación/sistema específico. |
| Presentar un paper como paquete listo para usar | Verificar repositorio, licencia, estado, versión, hardware y datos. |
| Evaluar solo una captura bonita | Comparar trayectoria/mapa con referencia o métricas y probar entradas difíciles. |

#### 💡 Resumen

Para SLAM dinámico se combinan pistas semánticas con geometría y consistencia temporal. La etiqueta de clase sola puede excluir demasiado o dejar contaminantes. La integración tiene costes de ingeniería y debe evaluarse como sistema completo.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [ORB-SLAM3: fallos y límites](SLAM-visual-con-ORB-SLAM3#4-2-fallos-y-limites-de-uso) | Supuestos y fallos del sistema base. |
| [YOLO: umbrales y límites](Deteccion-visual-con-YOLO#2-2-umbrales-nms-y-limites-de-las-predicciones) | Incertidumbre de detecciones/máscaras usadas como prior. |
| [Open3D: validar registro](Nubes-de-puntos-con-Open3D#5-2-validacion-y-diagnostico-del-registro) | Diagnosticar consistencia geométrica en mapas fusionados. |
| [DynaSLAM](https://arxiv.org/abs/1806.05620) | Ejemplo académico de SLAM visual con tratamiento de elementos dinámicos, basado en ORB-SLAM2. |
| [DynaSLAM II](https://arxiv.org/abs/2010.07820) | Integración estrecha de tracking multiobjeto y SLAM para estéreo/RGB-D. |
| [SEG-SLAM](https://www.mdpi.com/1424-8220/24/7/2102) | Ejemplo publicado de segmentación YOLOv5, filtrado geométrico y ORB-SLAM3. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [DynaSLAM](https://arxiv.org/abs/1806.05620) | Añade detección de regiones dinámicas y tratamiento del fondo sobre ORB-SLAM2. |
| [DynaSLAM II](https://arxiv.org/abs/2010.07820) | Integra multi-object tracking y SLAM, con uso de segmentación semántica y características geométricas. |
| [SEG-SLAM](https://www.mdpi.com/1424-8220/24/7/2102) | Caso de estudio publicado de YOLOv5 + filtrado + ORB-SLAM3. La implementación no se asume compatible sin revisión. |
| [ORB-SLAM3 (paper)](https://arxiv.org/abs/2007.11898) | Características y alcance del sistema SLAM base. |

<a id="4-3-grafo-temporal-con-objetos-estaticos-y-dinamicos"></a>
### 4.3. Grafo temporal con objetos estáticos y dinámicos

Una descripción temporal puede combinar un mapa geométrico estable con objetos/actores que tienen observaciones y trayectorias. Un grafo aporta consultas como «¿qué elementos se estiman dentro de la habitación?» o «¿qué track cruzó delante de la mesa entre 4 y 6 segundos?». Las relaciones deben incluir tiempo y estado porque una afirmación puede ser válida solo durante un intervalo.

#### Capas y tipos de relación

Una estructura conceptual sencilla puede contener:

- **Espacios/superficies:** habitación, suelo, pared, mesa; normalmente relacionados con mapa estático.
- **Entidades estáticas estimadas:** mueble o estructura, con posición/forma y evidencias de varios frames.
- **Tracks dinámicos:** hipótesis de instancia con ID local al clip, clase, observaciones y trayectoria relativa/global si la escala lo permite.
- **Relaciones:** `dentro_de`, `sobre`, `delante_de`, `se_mueve_hacia`, `observado_en`; cada tipo debe definir su evidencia y marco.
- **Eventos:** inicio/fin estimado, entrada/salida de vista, oclusión, cruce; guardar ventana temporal y confianza/procedencia.

Los objetos también pueden cambiar de estado: una puerta puede pasar de cerrada a abierta, aunque el sistema la represente como entidad persistente. El mapa estático y escena dinámica no siempre son una partición perfecta; una entidad puede ser «estática durante el intervalo actual» pero cambiar más tarde.

Un registro de track global requiere resolver asociación y marco espacial. Sin relocalización fiable, la trayectoria puede ser solo en imagen o local al clip. Sin ReID, no se debe prometer que el mismo ID se conserva al cerrar y reiniciar sesión.

#### Sistemas y formatos: elegir según la pregunta

Hydra construye grafos de escena 3D incrementalmente y se orienta a robótica; su uso requiere revisar dependencias y entradas concretas. SceneGraphFusion presenta una construcción incremental de escena semántica basada en secuencias RGB-D. ROS `vision_msgs` transporta tipos de detección (2D/3D y otros mensajes), mientras que una aplicación puede necesitar su propio almacenamiento/scene graph. No se debe adoptar un paquete solo porque el nombre coincida: comprobar sensores soportados, versión ROS, runtime, representación de espacios/objetos y capacidad temporal.

El texto final debe generarse desde los nodos/aristas y respetar las etiquetas de incertidumbre. Ejemplo: «Se observó una persona (track 3) moviéndose hacia el pasillo entre 2,1 y 3,4 s; la pose global es relativa y su identidad fuera del clip es desconocida». Esa frase explicita tiempo, evidencia e incertidumbre en vez de inventar una historia.

#### 🧪 Ejemplo integrado

La práctica mostrará un grafo de una habitación con habitación/superficies, mesa como entidad estática y track de una persona, con posiciones asociadas a tiempo. Una consulta recuperará el evento y el sistema responderá «desconocido» si falta pose/relación, en lugar de fabricar una respuesta en lenguaje natural.

> [!NOTE]
> TODO — Código: grafo temporal Python mínimo con nodos, aristas tipadas, intervalos y procedencia; generar resumen textual determinista a partir de campos, y comparar con una interfaz existente que se haya verificado.
>
> TODO — Imagen: diagrama de grafo/mapa donde se distingan capa geométrica estable, entidad estática, track dinámico y relación temporal con su intervalo.
>
> TODO — Vídeo: consulta de escena antes/durante/después del paso de una persona; mostrar tracks, mapa y resumen con una afirmación desconocida explícita.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Mezclar objeto y píxel detectado como si fueran lo mismo | Separar observaciones de frame, entidad fusionada y track, y enlazarlos por asociación. |
| Guardar relación sin marco/tiempo | Una relación puede cambiar; incluir coordenadas, frame o intervalo temporal pertinente. |
| Prometer identidad permanente con tracker de clip | Documentar alcance del ID; usar ReID/relocalización solo si se implementan y evalúan. |
| Narrar más de lo que contiene el grafo | Restringir generación a campos disponibles y mostrar desconocidos/hipótesis. |
| Adoptar Hydra/ROS como formato universal | Verificar el modelo de datos y su interoperabilidad con el caso y versiones del proyecto. |

#### 💡 Resumen

La representación dinámica separa mapa estable, entidades y tracks temporales sin olvidar que sus relaciones tienen alcance temporal. Un grafo permite consultas; un resumen legible debe derivarse de sus datos y señalar incertidumbre.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [Representación instantánea](Scene-understanding-1-imagen-aislada#13-representacion-de-una-escena-instantanea) | Base de nodos/relaciones que se amplía con tiempo. |
| [Open3D: fusión de capturas](Nubes-de-puntos-con-Open3D#5-1-fusion-de-capturas-y-superficies) | Capa geométrica global. |
| [YOLO: clases y máscaras](Deteccion-visual-con-YOLO#1-1-deteccion-clasificacion-y-segmentacion) | Evidencia semántica de objetos observados. |
| [ORB-SLAM3: trayectoria y mapas](SLAM-visual-con-ORB-SLAM3#4-1-trayectorias-mapas-y-metricas) | Pose/estructura para ubicar observaciones. |
| [Hydra — MIT SPARK](https://github.com/MIT-SPARK/Hydra) | Implementación incremental de 3D scene graphs; compatibilidad se debe verificar. |
| [SceneGraphFusion](https://arxiv.org/abs/2103.14898) | Método publicado de fusión semántica/geométrica y grafo incremental RGB-D. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [Hydra: repo oficial](https://github.com/MIT-SPARK/Hydra) | Alcance del sistema y documentación/dependencias del código. No asegura compatibilidad con el entorno de prácticas. |
| [SceneGraphFusion](https://arxiv.org/abs/2103.14898) | Scene graphs incrementales desde secuencias RGB-D. |
| [`vision_msgs` ROS 2](https://github.com/ros-perception/vision_msgs) | Tipos de mensajes para detecciones y segmentos de percepción, cuyo alcance no equivale a un grafo temporal universal. |

### 💡 Ideas clave

- Un movimiento aparente debe explicarse con cámara y profundidad antes de atribuir movimiento propio.
- YOLO aporta una prior semántica; geometría y tiempo ayudan a validarla.
- Los sistemas dinámicos requieren una estrategia explícita para no contaminar el mapa estático.
- Mapa, objeto, track y evento son capas distintas que pueden conectarse con procedencia.

### ⚠️ Errores habituales del apartado

| Confusión | Cómo reconocerla o corregirla |
|---|---|
| «Todo lo que cambia en cámara es dinámico» | Medir/compensar ego-motion y comprobar residuos persistentes. |
| «YOLO + ORB-SLAM3 es una integración trivial» | Enumerar sincronización, máscaras, features, filtrado, mapas, coste y evaluación. |
| «Scene graph es una frase libre» | Definir nodos/aristas consultables y derivar la frase desde ellos. |
| «Dinámico significa siempre móvil» | Guardar estado/intervalo; una puerta cambia estado aunque luego quede quieta. |

---

## 🧭 Navegación

- ⬅️ [Mapeo semántico con cámara móvil en entorno estático](Scene-understanding-3-camara-movil-escena-estatica)
- ➡️ [Trabajo Final — Cuatro condiciones](Scene-understanding#5-trabajo-final-describir-una-habitacion-bajo-cuatro-condiciones)
- 🏠 [Inicio de esta wiki](Home)
