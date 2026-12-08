# 🧩 Scene understanding — Comprensión de una imagen aislada

> Qué podemos afirmar desde una observación, cómo añadir geometría cuando existe profundidad y cómo representar el resultado sin fingir que conocemos el pasado.

⬅️ [Página principal de Scene understanding](Scene-understanding) · ➡️ [Seguimiento de una escena cambiante con cámara fija](Scene-understanding-2-camara-fija-escena-dinamica)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Requisitos | Cajas/máscaras y score de un detector; píxel, intrínsecos y marcos de cámara para geometría métrica. |
| Entrada | Un único frame RGB; opcionalmente depth o par estéreo sincronizado y calibrado. |
| Resultado | Observaciones semánticas y, si los datos lo permiten, geometría de objetos en el marco de cámara; representación instantánea. |

## 🧭 Conocimientos previos

Una imagen es una proyección 2D de una escena 3D. Una caja delimita una región de píxeles, no el volumen completo del objeto. Una máscara de instancia separa píxeles asignados a una instancia, pero tampoco aporta por sí sola distancia. Para mayor detalle, véanse [detección, clasificación y segmentación con YOLO](Deteccion-visual-con-YOLO#1-1-deteccion-clasificacion-y-segmentacion), [proyección y calibración](Vision-2D-y-reconstruccion-geometrica#1-2-proyeccion-y-calibracion-de-camara) y [disparidad y profundidad](Vision-2D-y-reconstruccion-geometrica#4-2-disparidad-profundidad-y-nube-inicial).

## 📑 Índice de esta hoja

- [1. Comprensión de una imagen aislada](#1-comprension-de-una-imagen-aislada)

  - [1.1. Hipótesis semánticas en una imagen](#11-hipotesis-semanticas-en-una-imagen)

  - [1.2. Geometría de una observación](#12-geometria-de-una-observacion)

  - [1.3. Representación de una escena instantánea](#13-representacion-de-una-escena-instantanea)

<a id="1-comprension-de-una-imagen-aislada"></a>
### Apartado 1 — Comprensión de una imagen aislada

La pregunta es qué información procede directamente de los píxeles y qué necesita otros sensores o supuestos. El alcance es intencionadamente instantáneo: no asignamos IDs persistentes, no decimos que algo se mueve y no llamamos «mapa» a una sola vista.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["1.1 · Predicciones semánticas"] --> B["1.2 · Geometría opcional"]
    A --> C["1.3 · Representación instantánea"]
    B --> C
    click A "#11-hipotesis-semanticas-en-una-imagen" "Predicciones"
    click B "#12-geometria-de-una-observacion" "Geometría"
    click C "#13-representacion-de-una-escena-instantanea" "Representación"
```

<a id="1-1-hipotesis-semanticas-en-una-imagen"></a>
### 1.1. Hipótesis semánticas en una imagen

Una inferencia de detector transforma un frame en hipótesis: cada predicción puede contener una clase de un vocabulario fijo, score y localización. Según la cabeza/modelo, la localización será una caja, una máscara por instancia u otra estructura. La palabra **hipótesis** importa: el modelo puede omitir objetos, confundir clases, fusionar instancias próximas o dibujar límites imprecisos.

#### Qué representa cada salida

| Salida | Qué significa | Límite principal |
|---|---|---|
| Clase | Etiqueta elegida del vocabulario aprendido | No representa categorías desconocidas; errores de clasificación son posibles. |
| Score | Valor asociado por el modelo a esa predicción | No debe interpretarse automáticamente como probabilidad estadística calibrada. |
| Bounding box | Región rectangular que contiene aproximadamente el objeto | Incluye fondo y no especifica la forma ni la profundidad. |
| Máscara de instancia | Píxeles asignados a una instancia detectada | La silueta puede fallar en oclusiones, transparencia o límites finos. |
| Timestamp/frame | Instante y posición en la secuencia de origen | Sin él no se puede auditar ni relacionar temporalmente la observación. |

Una clase semántica tampoco es una identidad. Si una imagen contiene dos sillas de la clase `chair`, se necesitan dos instancias locales (por ejemplo `obs-0`, `obs-1`); esos IDs solo distinguen predicciones dentro de este resultado. No afirman que `obs-0` sea la misma silla en otro frame.

El detector puede operar con confianza y supresión de duplicados (NMS). Cambiar umbrales modifica el equilibrio entre predicciones omitidas y falsos positivos; nunca convierte una salida de baja calidad en certeza. El tema [YOLO: umbrales, NMS y límites](Deteccion-visual-con-YOLO#2-2-umbrales-nms-y-limites-de-las-predicciones) explica esas decisiones.

#### Ejemplo de interpretación

Supongamos que un frame produce `clase=silla`, `score=0.82`, `bbox=[120,80,260,310]`. Es lícito afirmar que el modelo propone una silla en esa región. No es lícito concluir solo de esos cuatro valores que está a 2 metros, que es la silla vista en otro momento, o que está detrás de la mesa. Cada frase requiere una fuente geométrica o temporal adicional.

```python
observacion = {"clase": "silla", "score": 0.82, "bbox_xyxy": [120, 80, 260, 310]}
# Una sola imagen: todavía no hay track_id ni posicion_3d medida.
```

> [!NOTE]
> Un score bajo no siempre indica un objeto irrelevante: objetos pequeños, lejanos o parcialmente tapados suelen ser más difíciles. Las decisiones dependen de la aplicación y deben validarse con sus imágenes.

#### 🧪 Ejemplo integrado

La práctica recibirá una imagen fija, ejecutará un modelo preentrenado y guardará las detecciones en una estructura independiente del dibujo de cajas. Así se podrá comparar la salida cruda con la visualización y observar cómo cambian las predicciones al variar umbral o tipo de salida.

> [!NOTE]
> TODO — Código: ejemplo Python que lea una imagen, ejecute inferencia de un modelo existente y exporte clase, score, caja/máscara, dimensiones y procedencia del modelo. No asignará profundidad ni IDs temporales.
>
> TODO — Imagen: comparación de una misma escena con caja y máscara de instancia; anotar una predicción correcta y una región ambigua para mostrar que ambas salidas son hipótesis.
>
> TODO — Vídeo: clip corto de una imagen procesada paso a paso, mostrando entrada, predicciones, umbral elegido y el registro tabular/JSON resultante.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Llamar identidad al nombre de clase | Varias instancias pueden compartir clase; usar un ID local distinto y reservar el ID persistente para el tracking. |
| Tratar el score como certeza universal | El score depende del modelo/datos; comprobar calibración y errores en el dominio objetivo. |
| Interpretar una caja como contorno | La caja es rectangular; usar segmentación por instancia cuando se necesite una silueta. |
| Suponer que una imagen resuelve tiempo | Una observación no informa de aparición, desaparición ni movimiento; necesita secuencia y asociación. |

#### 💡 Resumen

El detector propone semántica y localización 2D en un frame. Clase, score, caja, máscara e identidad temporal son conceptos diferentes. Toda representación posterior debería conservar la observación original y su procedencia.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [YOLO: detección, clasificación y segmentación](Deteccion-visual-con-YOLO#1-1-deteccion-clasificacion-y-segmentacion) | Define las salidas semánticas y las tareas del modelo. |
| [YOLO: inferencia con modelo existente](Deteccion-visual-con-YOLO#3-1-inferencia-de-un-modelo-existente-en-python) | Explica cómo obtener predicciones de una imagen. |
| [YOLO: umbrales y límites](Deteccion-visual-con-YOLO#2-2-umbrales-nms-y-limites-de-las-predicciones) | Aporta contexto para interpretar score, filtrado y duplicados. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [Documentación Ultralytics: Predict](https://docs.ultralytics.com/modes/predict/) | Salidas de inferencia de detección/segmentación y su acceso programático. |
| [Documentación Ultralytics: Results](https://docs.ultralytics.com/reference/engine/results/) | Estructuras de resultados, cajas, máscaras y scores disponibles en la API. |

<a id="1-2-geometria-de-una-observacion"></a>
### 1.2. Geometría de una observación

Para colocar semántica en el espacio hay que asociar los píxeles del objeto con una profundidad y una cámara calibrada. Si el sensor es RGB-D, el píxel puede tener profundidad directa dentro del rango válido. En estéreo, la profundidad se estima a partir de disparidad y geometría calibrada. Una imagen RGB monocular ordinaria no determina una escala métrica única: varios tamaños/distancias pueden generar proyecciones similares.

#### De píxel a punto 3D

En una cámara pinhole, si `Z` es profundidad axial y `(u,v)` un píxel, la retroproyección ideal es:

\[
X = (u-c_x)Z/f_x,\qquad Y = (v-c_y)Z/f_y,\qquad Z=Z.
\]

Los parámetros `(f_x,f_y,c_x,c_y)` son parte de la matriz intrínseca. Antes de usar esta ecuación hay que confirmar unidades/escala de depth, alineación RGB-depth, resolución, distorsión y convención de ejes. Una profundidad inválida no se debe reemplazar silenciosamente por cero ni por una predicción inventada.

Para una máscara de objeto, puede retroproyectarse cada píxel con profundidad válida. La mediana por eje o un centro robusto puede resistir algunos outliers mejor que la media, pero el resultado puede mezclar superficie frontal, fondo visible dentro de la máscara y oclusores. Hay que declarar qué se resume: centro de puntos observados, punto más cercano, caja 3D o centroide de una segmentación geométrica.

Si una caja 2D cubre un objeto a distintas distancias, asignarle la profundidad del píxel central es frágil: ese píxel puede pertenecer al fondo. Una máscara mejora la asociación de píxeles al objeto, pero aún puede contener errores y huecos. En objetos parcialmente ocluidos, la geometría calculada representa la parte visible salvo que se use un modelo adicional.

#### Coordenadas y ejemplo de cálculo

El punto retroproyectado está en **coordenadas de cámara**. Para expresarlo en el marco global se necesita una pose `T_world_camera` y aplicar una transformación homogénea consistente, como se explica en [sistemas de coordenadas y transformaciones](Nubes-de-puntos-con-Open3D#1-2-sistemas-de-coordenadas-y-transformaciones). La inversión de la pose depende de qué convención entregue la librería. No confundir pose de cámara-en-mundo con mundo-en-cámara.

Fragmento conceptual:

```python
X = (u - cx) * Z / fx
Y = (v - cy) * Z / fy
p_cam = (X, Y, Z)  # solo si Z es válida y está en las unidades documentadas
```

Un RGB-D puede aportar profundidad métrica en su rango y condiciones de uso; estéreo requiere correspondencias y calibración; monocular puede producir profundidad relativa o métrica bajo priors/modelos, pero no se debe presentar como medición directa universal. Revisar [estéreo y profundidad](Vision-2D-y-reconstruccion-geometrica#4-1-geometria-epipolar-y-rectificacion) y [profundidad/nube inicial](Vision-2D-y-reconstruccion-geometrica#4-2-disparidad-profundidad-y-nube-inicial).

#### 🧪 Ejemplo integrado

La demostración toma una máscara y un depth alineado, descarta muestras inválidas y calcula una estadística robusta para los puntos visibles. El resultado se acompaña de unidad, frame y número/porcentaje de píxeles válidos. La salida debe permitir inspeccionar la nube de puntos y detectar cuándo la máscara incluye fondo.

> [!NOTE]
> TODO — Código: ejemplo Python con intrínsecos y depth alineado para retroproyectar píxeles de máscara a un subconjunto de puntos y obtener mediana/dispersion; incluirá comprobaciones de unidades, rango e índices válidos.
>
> TODO — Imagen: diagrama píxel→rayo→punto en marco de cámara, indicando el plano de imagen, intrínsecos y una máscara con profundidad válida/inválida.
>
> TODO — Vídeo: mostrar máscara y depth sincronizados, nube parcial retroproyectada y cómo un borde de oclusión puede contaminar el resumen 3D.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Convertir tamaño de caja en distancia sin calibración | La caja cambia con tamaño real y perspectiva; exigir profundidad o declarar el modelo/prior usado. |
| Usar depth sin comprobar alineación | RGB y depth pueden tener distinto marco/resolución; verificar registro y timestamp antes de enmascarar. |
| Mezclar milímetros y metros | La escala del sensor puede variar; inspeccionar documentación y guardar la unidad en la salida. |
| Aplicar la transformación al revés | Verificar la convención de `T`; transformar un punto de prueba y comprobar ejes/unidades. |
| Llamar centro físico a la mediana visible | La mediana de la superficie observada no coincide necesariamente con el centro del objeto completo. |

#### 💡 Resumen

La semántica solo adquiere posición 3D si se asocia a geometría y calibración válidas. Las coordenadas calculadas pertenecen inicialmente a la cámara. Método, unidad, validez, marco e incertidumbre forman parte de la afirmación.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [Visión 2D: proyección y calibración](Vision-2D-y-reconstruccion-geometrica#1-2-proyeccion-y-calibracion-de-camara) | Define intrínsecos y proyección de cámara. |
| [Visión 2D: geometría epipolar](Vision-2D-y-reconstruccion-geometrica#4-1-geometria-epipolar-y-rectificacion) | Explica la geometría que permite emparejar vistas estéreo. |
| [Visión 2D: disparidad y profundidad](Vision-2D-y-reconstruccion-geometrica#4-2-disparidad-profundidad-y-nube-inicial) | Desarrolla cálculo estéreo de profundidad. |
| [Open3D: coordenadas y transformaciones](Nubes-de-puntos-con-Open3D#1-2-sistemas-de-coordenadas-y-transformaciones) | Profundiza en marcos y transformaciones rígidas. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [Open3D: RGB-D odometry](https://www.open3d.org/docs/latest/tutorial/pipelines/rgbd_odometry.html) | La entrada RGB-D presupone imágenes de color/depth sincronizadas y registradas en el mismo marco; la calibración forma parte del cálculo geométrico. |
| [Open3D: imágenes RGB-D](https://www.open3d.org/docs/latest/tutorial/geometry/rgbd_image.html) | Representación RGB-D en Open3D y uso de intrínsecos/depth en las operaciones geométricas. |

<a id="1-3-representacion-de-una-escena-instantanea"></a>
### 1.3. Representación de una escena instantánea

Una salida de una sola imagen se debe etiquetar como descripción del **frame**, no como conocimiento permanente del entorno. Puede combinar observaciones 2D, posiciones 3D parciales, relaciones y referencias a evidencia. Si no se conoce una relación o profundidad, es mejor omitirla o marcarla desconocida.

#### Lista, grafo y texto

Una lista es adecuada para almacenar detecciones. Un grafo es útil cuando necesitamos consultar relaciones entre entidades. Un resumen textual es una vista cómoda para una persona, que conviene generar desde los datos estructurados. Una división simple podría ser:

- `observaciones`: cada bbox/máscara y su score/frame.
- `entidades`: objetos que se consideran entidades en esa representación; en imagen aislada sus IDs son locales.
- `relaciones`: vínculos tipados con la evidencia/regla que los produjo.
- `metadatos`: origen, tiempo, calibración, marcos, modelos y versión del esquema.

Ejemplo ilustrativo de relación conservadora:

```json
{
  "entidades": [{"id":"obs-1","clase":"taza"}, {"id":"obs-2","clase":"mesa"}],
  "relaciones": [{"origen":"obs-1","tipo":"sobre","destino":"obs-2","evidencia":"geometria_rgbd","estado":"estimada"}]
}
```

`sobre` aquí no debe inferirse solo porque la caja de la taza esté dentro de la caja de la mesa: una caja 2D no resuelve oclusión ni profundidad. Para proponerla hacen falta una regla geométrica/semántica definida y evidencia suficiente; el sistema debe poder devolver «desconocido».

#### Interoperabilidad sin sobreinterpretar mensajes

Los mensajes ROS pueden normalizar el transporte de resultados. `vision_msgs/Detection3D`, por ejemplo, contiene una hipótesis de clase y una caja 3D con resultados asociados. Es una representación de detección, no un estándar que establezca cómo fusionar objetos, mantener identidad en sesiones, describir espacios o crear un grafo semántico completo. En el caso de la wiki, primero definiremos nuestro esquema pedagógico y después evaluaremos interfaces que puedan transportar algunas de sus piezas.

Un scene graph tampoco necesita ser un único tipo de dato rígido: un grafo dirigido con nodos de objetos/superficies y aristas tipadas basta para consultas didácticas; los mapas grandes pueden necesitar una jerarquía espacial, submapas y relaciones con timestamps. Hydra y SceneGraphFusion se estudian como sistemas concretos en la [página principal](Scene-understanding#4-salidas-e-interfaces-existentes), no como formatos universales.

#### 🧪 Ejemplo integrado

La práctica generará una descripción de un frame que conecte cada afirmación con la detección o medición correspondiente. Consultas como «¿qué elementos se detectaron?» devolverán una lista; «¿qué objeto se estima sobre la mesa?» recorrerá relaciones con fuente y estado. El resumen de texto describirá también ausencias de datos importantes.

> [!NOTE]
> TODO — Código: estructura de grafo pequeña en Python, serialización JSON, una relación con procedencia y una consulta; probar explícitamente el caso sin depth, que no debe responder una relación 3D como si estuviera medida.
>
> TODO — Imagen: mostrar objetos, nodos y aristas, con color distinto para observación 2D, geometría medida y relación estimada/desconocida.
>
> TODO — Vídeo: consultar dos relaciones de la escena, una sustentada por datos y otra que debe devolver desconocido; explicar qué evidencia faltaría.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Llamar scene graph a cualquier JSON | Comprobar si existen entidades, tipos de relación y semántica de consulta; JSON solo es serialización. |
| Inferir «encima/debajo» por cajas 2D | La superposición en imagen no prueba la relación 3D; usar geometría y política declarada. |
| Omitir procedencia | No se puede auditar si la relación vino de YOLO, depth, regla o anotación; almacenar fuente y tiempo. |
| Hacer afirmaciones de mundo desde una observación | Limitar el alcance al frame y mantener IDs locales sin historia. |

#### 💡 Resumen

La representación debe expresar entidades, relaciones y procedencia en el nivel que sostienen los datos. Mensajes de detección, scene graphs y texto son salidas complementarias, no sinónimos.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [YOLO: tareas y salidas](Deteccion-visual-con-YOLO#1-1-deteccion-clasificacion-y-segmentacion) | Fuente de hipótesis de clase y región. |
| [Trabajo Final de Scene understanding](Scene-understanding#5-trabajo-final-describir-una-habitacion-bajo-cuatro-condiciones) | Reutiliza el registro estructurado en los cuatro escenarios. |
| [`vision_msgs/Detection3D`](https://github.com/ros-perception/vision_msgs/blob/ros2/vision_msgs/msg/Detection3D.msg) | Ejemplo de interfaz de mensaje 3D; su alcance no es un grafo global. |

#### 📚 Bibliografía del subapartado

| Fuente utilizada | Afirmación o concepto respaldado |
|---|---|
| [`vision_msgs/Detection3D.msg`](https://github.com/ros-perception/vision_msgs/blob/ros2/vision_msgs/msg/Detection3D.msg) | Campos representados por el mensaje de detección 3D y alcance de esa interfaz. |
| [SceneGraphFusion](https://arxiv.org/abs/2103.14898) | Ejemplo de método de construcción incremental de escena semántica estructurada desde RGB-D. |

### 💡 Ideas clave

- Una imagen puede producir semántica rica sin producir distancia ni estado temporal.
- Máscara, depth y calibración permiten convertir píxeles visibles en puntos; no reconstruyen automáticamente el objeto oculto.
- Una lista de detecciones, un grafo y un texto contestan consultas distintas.
- Toda relación o posición debe conservar frame, marco, unidad, método y fuente.

### ⚠️ Errores habituales del apartado

| Confusión | Cómo reconocerla o corregirla |
|---|---|
| «YOLO entiende el entorno» | Precisar la salida concreta del modelo y qué módulos posteriores calculan geometría/relaciones. |
| «La caja me da tamaño y distancia real» | Es una región en píxeles; para métrica hace falta sensor/calibración o modelo explícito. |
| «La etiqueta de clase da identidad» | Una clase es compartida por muchas instancias; persistencia es un problema temporal. |
| «Si el grafo se dibuja, es verdad» | Evaluar cada nodo/arista y conservar incertidumbre/procedencia. |

---

## 🧭 Navegación

- ⬅️ [Página principal de Scene understanding](Scene-understanding)
- ➡️ [Seguimiento de una escena cambiante con cámara fija](Scene-understanding-2-camara-fija-escena-dinamica)
- 🏠 [Inicio de esta wiki](Home)
