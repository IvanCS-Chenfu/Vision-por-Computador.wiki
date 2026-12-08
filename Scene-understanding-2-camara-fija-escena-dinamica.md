# 🧩 Scene understanding — Seguimiento de una escena cambiante con cámara fija

> Cómo describir cambios en una secuencia cuando el marco de cámara se mantiene aproximadamente constante.

⬅️ [Comprensión de una imagen aislada](Scene-understanding-1-imagen-aislada) · ➡️ [Mapeo semántico con cámara móvil en entorno estático](Scene-understanding-3-camara-movil-escena-estatica)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Requisitos | Detección 2D; lectura ordenada de vídeo; nociones de máscaras y umbrales. |
| Entrada | Vídeo de cámara fija o cuasi fija; opcionalmente detector de objetos. |
| Resultado | Máscaras de cambio, tracks acotados al clip e interpretación temporal cauta de eventos. |

## 🧭 Conocimientos previos

La hoja amplía la [representación instantánea](Scene-understanding-1-imagen-aislada#13-representacion-de-una-escena-instantanea): ahora hay timestamps y asociaciones posibles entre frames. Se reutilizan las predicciones de [YOLO](Deteccion-visual-con-YOLO#3-1-inferencia-de-un-modelo-existente-en-python) y herramientas de [procesamiento/segmentación de imagen](Vision-2D-y-reconstruccion-geometrica). La premisa de cámara fija simplifica la comparación, pero no garantiza una iluminación constante ni elimina vibración, autoexposición o movimiento de sombras.

## 📑 Índice de esta hoja

- [2. Seguimiento de una escena cambiante con cámara fija](#2-seguimiento-de-una-escena-cambiante-con-camara-fija)

  - [2.1. Fondo, movimiento y semántica](#21-fondo-movimiento-y-semantica)

  - [2.2. Identidad y estado a través del vídeo](#22-identidad-y-estado-a-traves-del-video)

  - [2.3. Estado temporal y eventos de escena](#23-estado-temporal-y-eventos-de-escena)

<a id="2-seguimiento-de-una-escena-cambiante-con-camara-fija"></a>
### Apartado 2 — Seguimiento de una escena cambiante con cámara fija

La cámara sirve como marco de referencia aproximadamente constante. Se puede comparar el aspecto de cada píxel con un modelo de fondo, y asociar las nuevas detecciones con tracks recientes. «Aproximadamente» es importante: si la cámara se mueve, las diferencias se disparan y el escenario deja de satisfacer el supuesto.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["2.1 · Cambio visual + semántica"] --> B["2.2 · Asociación e IDs temporales"]
    B --> C["2.3 · Estados y eventos"]
    A --> C
    click A "#21-fondo-movimiento-y-semantica" "Fondo y semántica"
    click B "#22-identidad-y-estado-a-traves-del-video" "Seguimiento"
    click C "#23-estado-temporal-y-eventos-de-escena" "Eventos"
```

<a id="2-1-fondo-movimiento-y-semantica"></a>
### 2.1. Fondo, movimiento y semántica

La sustracción de fondo intenta distinguir píxeles compatibles con un modelo de fondo de aquellos que difieren y podrían ser primer plano. No «reconoce» objetos. Métodos adaptativos como MOG2 mantienen modelos por píxel y actualizan qué aspecto se considera habitual; KNN es otra familia disponible en OpenCV. El aprendizaje/actualización puede incorporar gradualmente un objeto que permanece quieto, por lo que la máscara responde a cambio estadístico, no a ontología.

#### Dos pistas, dos preguntas

| Pista | Responde aproximadamente | Fallos característicos |
|---|---|---|
| Máscara de foreground | ¿Qué píxeles difieren del fondo aprendido? | Sombras, reflejos, ruido, hojas/pantallas, iluminación global y vibración. |
| Detector/segmentador semántico | ¿Qué regiones se parecen a clases conocidas? | Clases no vistas, oclusión, objetos pequeños, cajas/máscaras imprecisas. |
| Combinación | ¿Qué regiones cambiantes tienen una interpretación semántica plausible? | Un objeto estacionario puede dejar de ser foreground; la semántica puede incluir objetos inmóviles. |

La unión/intersección de las pistas no es una verdad automática. Si interesa detectar personas, una región semántica puede seguir siendo relevante aunque se detenga. Si interesa cualquier cambio, el fondo puede captar un objeto desconocido que el detector no clasifica. Una arquitectura robusta conserva ambas señales y deja que la tarea determine cómo combinarlas.

Flujo conceptual por frame:

1. Decodificar frame y comprobar su timestamp; aplicar una política fija de resolución/color.
2. Actualizar modelo de fondo y calcular máscara de primer plano.
3. Ejecutar detector/segmentador en el frame o con una frecuencia apropiada al coste.
4. Comparar regiones y conservar señales independientes: máscara de cambio, clase, score, bbox/máscara.
5. Si se requiere, limpiar ruido pequeño con morfología, guardando el efecto de sus parámetros.

El API de OpenCV proporciona sustractores de fondo como MOG2/KNN. Conceptualmente, `fgmask = background.apply(frame)` produce una máscara; el significado preciso de valores, tasa de aprendizaje y modo de actualización depende de la versión y configuración. Una línea suelta no reemplaza la validación del clip.

#### Ejemplo interpretado

Una persona cruza una habitación y crea foreground; una sombra también cambia píxeles, pero no produce necesariamente detección persona. Una silla movida unos centímetros puede detectarse semánticamente aunque el cambio sea débil. Una televisión con contenido cambiante puede generar foreground persistente sin ser un objeto que atraviese la habitación. Es necesario evitar la regla «foreground = objeto móvil».

#### 🧪 Ejemplo integrado

La práctica comparará el frame original, la máscara MOG2 y las detecciones semánticas. Se estudiará una persona, un cambio de luz y una región animada; la visualización permitirá ver cómo cambian las señales y probar actualización/adaptación sin ocultar falsos positivos.

> [!NOTE]
> TODO — Código: ejemplo Python/OpenCV que lea un vídeo reproducible, permita inicializar MOG2, obtenga foreground y dibuje por separado detecciones YOLO. Guardará parámetros, tasa de frames y al menos un falso positivo observado.
>
> TODO — Imagen: tripleta frame RGB, máscara de fondo/foreground y salida semántica para el mismo instante, con leyenda que no llame «objeto» a toda región de cambio.
>
> TODO — Vídeo: mostrar entrada de persona, sombra y cambio de iluminación; comparar cómo responde el fondo y cómo responde el detector.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Tratar foreground como detección de objeto | El método produce diferencias respecto al fondo; comprobar sombra, reflejo y variación de luz. |
| Creer que detección semántica equivale a movimiento | Una clase es una categoría; comprobar si la instancia cambia de posición entre frames. |
| Permitir que el fondo absorba el objeto sin registrarlo | Elegir y documentar tasa de aprendizaje; para objetos persistentes usar semántica/estado complementario. |
| Comparar frames con cámara vibrando como si fuera fija | Medir desplazamiento global; estabilizar o pasar al caso de cámara móvil. |

#### 💡 Resumen

La sustracción de fondo detecta cambio estadístico y YOLO propone categorías. Ambas son pistas imperfectas que responden preguntas diferentes. Se deben conservar antes de fusionarlas.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [OpenCV: sustracción de fondo](https://docs.opencv.org/3.4.14/d1/dc5/tutorial_background_subtraction.html) | Explica modelos de fondo y métodos MOG2/KNN disponibles en la documentación citada. |
| [YOLO: detección, clasificación y segmentación](Deteccion-visual-con-YOLO#1-1-deteccion-clasificacion-y-segmentacion) | Añade hipótesis semánticas que la máscara de cambio no ofrece. |
| [Visión 2D: segmentación](Vision-2D-procesamiento-y-segmentacion#41-umbralizacion-y-segmentacion-por-intensidad-o-color) | Contexto de máscaras y operaciones de imagen. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [OpenCV 3.4: Background Subtraction](https://docs.opencv.org/3.4.14/d1/dc5/tutorial_background_subtraction.html) | Uso conceptual de sustractores de fondo y presentación de MOG2/KNN. Se verificará la API contra la versión elegida para el ejemplo final. |

<a id="2-2-identidad-y-estado-a-traves-del-video"></a>
### 2.2. Identidad y estado a través del vídeo

Un tracker asocia observaciones de frames distintos y les asigna IDs temporales. En general combina predicción del estado (por ejemplo movimiento de caja), solapamiento, score, apariencia u otras pistas. La asociación es difícil cuando un objeto desaparece, cambia de aspecto, se tapa o dos detecciones se cruzan.

#### Asociación no equivale a identidad permanente

El ciclo básico es: detectar candidatos; predecir dónde podría aparecer cada track activo; calcular costes de asociación (distancia, IoU, aspecto); asignar pares bajo restricciones; iniciar tracks nuevos; mantener durante un intervalo tracks perdidos; eliminar o cerrar los que superen la política. Un ID como `track-7` identifica una hipótesis de continuidad en esa secuencia. Si se procesa otro clip desde cero, `track-7` puede ser otra instancia.

Ultralytics integra detector y tracker en su modo `track`; los resultados añaden IDs cuando se procesa una secuencia y el estado del tracker se conserva de frame a frame. La documentación actual incluye varias implementaciones y parámetros; su disponibilidad exacta depende de la versión instalada. Para una cámara fija, un tracker sencillo puede bastar; las oclusiones complejas pueden causar fragmentación o intercambio de ID.

Estados útiles para un track:

| Estado | Significado operacional |
|---|---|
| `tentativo` | Visto pocas veces; todavía puede ser falso positivo. |
| `observado` | Asociado a una detección actual. |
| `perdido_temporalmente` | No detectado ahora, pero conservado durante una ventana de oclusión. |
| `terminado` | El sistema ha dejado de mantener la hipótesis dentro de este clip. |

«Terminado» no significa que el objeto haya desaparecido del mundo; puede haber salido del campo, quedar oculto o haber fallado el detector.

#### Posición en imagen frente a movimiento del objeto

Con cámara fija, el desplazamiento del centro de caja entre frames puede servir como indicador de movimiento en píxeles. No es una velocidad métrica: depende de distancia, perspectiva, tamaño, frame rate y movimiento de caja. Si se dispone de profundidad calibrada y timestamps, se pueden comparar posiciones 3D aproximadas y calcular velocidad, filtrando ruido y especificando el marco de referencia.

Ejemplo de registro temporal:

```python
track = {"id": "track-7", "clase": "persona", "ultima_observacion": 104,
         "estado": "observado", "bbox_xyxy": [80, 40, 170, 290]}
```

El campo `ultima_observacion` es un índice de frame del ejemplo; una implementación real debería guardar timestamp de captura porque los frames pueden perderse o tener tasa variable.

#### 🧪 Ejemplo integrado

La demostración mostrará cajas y colores por track durante un clip con cruce y oclusión breve. Debe visualizar IDs fragmentados/intercambiados cuando ocurran, en lugar de esconderlos. Una tabla por frame permitirá observar cómo una detección se asocia, se pierde y puede reaparecer.

> [!NOTE]
> TODO — Código: práctica Python que procese vídeo con `model.track`, preserve estado entre frames de la misma secuencia y exporte `frame/timestamp`, ID, clase, score y bbox. Añadir una comparación de comportamiento en una oclusión.
>
> TODO — Imagen: secuencia de tres fotogramas con el mismo track-ID, una zona ocluida y una alternativa de asociación ambigua.
>
> TODO — Vídeo: clip donde dos objetos se cruzan y uno queda oculto unos frames; enseñar cuándo el ID se mantiene, se pierde o se intercambia.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Afirmar que el tracker conoce la identidad real | El ID es una hipótesis de asociación dentro del stream/instancia de tracker. |
| Reiniciar tracker cada frame | Los IDs y el estado requieren procesar la secuencia conservando el estado entre frames. |
| Considerar todo ID nuevo un objeto nuevo | Puede ser reaparición tras oclusión o fragmentación; revisar historial y tracker. |
| Inferir velocidad real del desplazamiento de bbox | Sin geometría y timestamps fiables solo se obtiene movimiento en imagen. |
| Usar un tracker de una versión sin comprobar argumentos | Registrar versión/documentación instalada y validar nombres/opciones de API. |

#### 💡 Resumen

Tracking resuelve asociación temporal aproximada y facilita hablar de trayectorias por clip. Sus IDs pueden fragmentarse o cambiar; no son identificadores permanentes ni una medición de movimiento 3D.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [Ultralytics: modo Track](https://docs.ultralytics.com/modes/track/) | API, estado entre frames, salida con IDs y opciones actuales de tracking. |
| [YOLO: inferencia](Deteccion-visual-con-YOLO#3-1-inferencia-de-un-modelo-existente-en-python) | La detección por frame alimenta al tracker. |
| [YOLO: límites](Deteccion-visual-con-YOLO#4-2-analisis-de-errores-y-limites) | Contexto sobre errores del detector que fragmentan tracks. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [Ultralytics: Multi-Object Tracking](https://docs.ultralytics.com/modes/track/) | El modo Track agrega IDs a las predicciones y mantiene estado de tracker a través de frames; las opciones y métodos dependen de la versión. |

<a id="2-3-estado-temporal-y-eventos-de-escena"></a>
### 2.3. Estado temporal y eventos de escena

Un inventario temporal no debe borrar una entidad en el primer frame donde falta. «No detectado» es un hecho sobre la observación actual; «desaparecido» es una hipótesis sobre el mundo. El objeto puede estar ocluido, fuera del campo de visión, quieto y absorbido por el fondo o no detectado por el modelo.

#### De tracks a eventos

El sistema puede derivar eventos sencillos de una ventana de observaciones:

- **Aparición observada:** se inicia un track con evidencias suficientes en la región visible.
- **Movimiento en imagen:** la posición proyectada varía más allá de un umbral de ruido durante varios frames.
- **Parada aparente:** la variación cae por debajo del umbral durante una ventana.
- **Oclusión/pérdida temporal:** hay una hipótesis de continuidad, pero no detección actual.
- **Salida de campo probable:** el track se pierde cerca del borde; no prueba que haya abandonado la habitación.
- **Reaparición asociada:** una observación posterior coincide según el tracker; la asociación tiene incertidumbre.

Un evento requiere reglas, ventanas, hysteresis o confirmaciones para evitar que el ruido genere alternancias rápidas (`moviendo`/`quieto`). Conviene guardar qué frames y detecciones lo apoyan. Los eventos semánticos son interpretaciones de tracks, no clases directas del detector.

#### Ejemplo de estado explícito

```text
track-7: observado(frame 104) → perdido_temporalmente(105–107)
         → observado(frame 108, asociación del tracker)
evento: posible reaparición; no identidad confirmada fuera de este clip
```

Si una silla está en el mismo sitio durante muchos frames, el foreground puede dejar de marcarla tras adaptación del fondo. La detección semántica puede seguir existiendo. Si cambia la iluminación, muchas diferencias pueden aparecer a la vez. La lógica temporal debe tolerar esas contradicciones en vez de forzar una única etiqueta.

#### 🧪 Ejemplo integrado

La práctica mantendrá un inventario del clip y emitirá eventos solo después de criterios explícitos. El resultado mostrará `observado`, `no_observado/posible_ocluido` y `terminado`, conservando historial y evitando borrar un objeto al perderlo durante un único frame.

> [!NOTE]
> TODO — Código: máquina de estados mínima sobre IDs de tracker, ventana de tolerancia y marcas de tiempo; registrar evento y evidencias sin afirmar desaparición del entorno cuando solo hay pérdida de detección.
>
> TODO — Imagen: diagrama temporal de un objeto que entra, se mueve, se ocluye y reaparece; distinguir observaciones del sistema e interpretación del evento.
>
> TODO — Vídeo: reproducir el mismo clip junto a la línea temporal del inventario/eventos y pausar en una pérdida ambigua para explicar las alternativas.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Convertir ausencia de bbox en desaparición real | Usar estados intermedios y una ventana temporal; considerar oclusión y campo visual. |
| Emitir evento por un solo frame | Requerir persistencia/confirmación acorde a la tasa de falsos positivos. |
| Definir quietud solo por bbox inmóvil | Revisar vibración, detector tembloroso y profundidad; declarar umbral y ventana. |
| No almacenar evidencia del evento | Guardar IDs, timestamps, fuentes y reglas que permitieron auditarlo. |

#### 💡 Resumen

La salida temporal es un historial con estados e incertidumbre, no una lista que se reemplaza en cada frame. La falta de observación no prueba ausencia, y los eventos deben poder rastrearse a frames y reglas.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [Representación instantánea](Scene-understanding-1-imagen-aislada#13-representacion-de-una-escena-instantanea) | Base estructurada que se amplía con timestamps e historial. |
| [Ultralytics: Track](https://docs.ultralytics.com/modes/track/) | Fuente posible de IDs frame-a-frame. |
| [ORB-SLAM3: trayectoria y mapas](SLAM-visual-con-ORB-SLAM3#41-trayectorias-mapas-y-metricas) | Se necesitará en el apartado siguiente, donde también se mueve la cámara. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [Ultralytics: Multi-Object Tracking](https://docs.ultralytics.com/modes/track/) | Los IDs son salida de asociación temporal; el tracker se aplica a una secuencia y puede requerir estado persistente entre frames. |

### 💡 Ideas clave

- En cámara fija, fondo y detector semántico aportan pistas complementarias.
- Track ID significa asociación temporal tentativa dentro del clip, no identidad global.
- Un track puede pasar por estados no observado sin que sepamos si el objeto salió, se ocultó o se perdió.
- Los eventos son inferencias con reglas, ventanas y evidencias que se deben conservar.

### ⚠️ Errores habituales del apartado

| Confusión | Cómo reconocerla o corregirla |
|---|---|
| «Si el fondo lo detecta, el objeto se mueve» | La máscara también responde a sombras, luz y pantallas. |
| «El tracker nunca cambia de ID» | Inspeccionar oclusiones y cruces; contemplar fragmentación/intercambio. |
| «Dejó de verse, luego desapareció» | Registrar la última observación y estado de oclusión/campo visual. |

---

## 🧭 Navegación

- ⬅️ [Comprensión de una imagen aislada](Scene-understanding-1-imagen-aislada)
- ➡️ [Mapeo semántico con cámara móvil en entorno estático](Scene-understanding-3-camara-movil-escena-estatica)
- 🏠 [Inicio de esta wiki](Home)
