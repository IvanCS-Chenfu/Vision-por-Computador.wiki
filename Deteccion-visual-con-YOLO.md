# 🧠 Detección visual con YOLO

> Qué problema resuelven los detectores YOLO, cómo interpretar sus resultados y cómo ejecutar/evaluar modelos existentes en Python y C++.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Requisitos | Python y C++ básicos; imágenes y cajas delimitadoras; [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) y [Visión 2D](Vision-2D-y-reconstruccion-geometrica) |
| Resultado | Inferir detecciones, interpretar postprocesamiento y evaluar errores con datos etiquetados |
| Alcance | Modelos existentes; sin entrenamiento ni ajuste fino |

## 🧭 Antes de leer

YOLO se refiere a una familia de detectores y herramientas que ha cambiado con el tiempo. Las arquitecturas, formatos de salida, tareas y APIs dependen de la versión y del proveedor. Esta hoja explica los conceptos compartidos y señala los detalles que deben comprobarse en la documentación de la versión elegida.

El uso inicial se hará con Python. Para C++, un modelo se exporta a un formato como ONNX y se ejecuta mediante un runtime compatible; el preprocesamiento y postprocesamiento también deben coincidir. La documentación de Ultralytics no ofrece una API C++ nativa equivalente a su API Python, por lo que los ejemplos C++ no deben presentarse como una simple traducción de llamadas.

## 📑 Índice maestro

- [1. Qué es detectar objetos](#1-que-es-detectar-objetos)

  - [1.1. Detección, clasificación y segmentación](#1-1-deteccion-clasificacion-y-segmentacion)

  - [1.2. Datos, anotaciones y supuestos](#1-2-datos-anotaciones-y-supuestos)

- [2. Funcionamiento de YOLO](#2-funcionamiento-de-yolo)

  - [2.1. Del modelo a las predicciones](#2-1-del-modelo-a-las-predicciones)

  - [2.2. Umbrales, NMS y límites de las predicciones](#2-2-umbrales-nms-y-limites-de-las-predicciones)

- [3. Uso e inferencia](#3-uso-e-inferencia)

  - [3.1. Inferencia de un modelo existente en Python](#3-1-inferencia-de-un-modelo-existente-en-python)

  - [3.2. Exportación e inferencia en C++](#3-2-exportacion-e-inferencia-en-c)

- [4. Evaluación y comunicación de resultados](#4-evaluacion-y-comunicacion-de-resultados)

  - [4.1. Métricas de detección](#41-metricas-de-deteccion)

  - [4.2. Análisis de errores y límites](#4-2-analisis-de-errores-y-limites)

- [5. Trabajo Final](#5-trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["1. Tarea y etiquetas"] --> B["2. Modelo y salidas"]
    B --> C["Postprocesamiento"]
    C --> D["3. Inferencia Python/C++"]
    A --> E["4. Evaluación"]
    C --> E
    E --> F["Diagnóstico y límites"]
    click A "#1-que-es-detectar-objetos" "Tarea"
    click B "#2-funcionamiento-de-yolo" "Modelo"
    click D "#3-uso-e-inferencia" "Uso"
    click E "#4-evaluacion-y-comunicacion-de-resultados" "Evaluación"
```

<a id="1-que-es-detectar-objetos"></a>
## 1. Qué es detectar objetos

La detección responde qué objetos de clases conocidas aparecen y dónde están en la imagen. Se diferencia de clasificar una imagen completa y de asignar una clase a cada píxel.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["1.1 Tareas visuales"] --> B["1.2 Anotaciones y supuestos"]
    click A "#1-1-deteccion-clasificacion-y-segmentacion" "Tareas"
    click B "#1-2-datos-anotaciones-y-supuestos" "Datos"
```

<a id="1-1-deteccion-clasificacion-y-segmentacion"></a>
### 1.1. Detección, clasificación y segmentación

En **clasificación** el sistema asigna una o varias etiquetas a una imagen completa. En **detección** devuelve instancias localizadas, comúnmente como cajas delimitadoras, clase y puntuación. En **segmentación por instancia** se añade una máscara para cada objeto; en **segmentación semántica** cada píxel recibe una clase, pero las instancias de una misma clase pueden quedar mezcladas.

La caja suele ser un rectángulo alineado con los ejes de imagen, descrito por esquinas o centro, ancho y alto. No es el contorno exacto del objeto: incluye fondo y pierde forma. Una máscara por instancia aporta forma aproximada; keypoints pueden representar articulaciones, y una caja orientada puede encajar mejor objetos inclinados. Esas tareas no siempre están disponibles en todos los modelos.

Elegir detección tiene sentido cuando importa localizar objetos y distinguir instancias a un coste razonable. Si se necesita una silueta precisa, una caja quizá no basta; si se necesita posición métrica en el espacio, una caja 2D tampoco proporciona profundidad. Esta última puede combinarse con cámara/depth en [Scene understanding](Scene-understanding).

**Resumen.** Clasificar, detectar y segmentar producen salidas distintas. Antes de ejecutar un modelo, define qué información necesita el sistema consumidor.

> **Imagen principal — TODO:** mostrar la misma escena como clasificación, detección, máscaras semánticas y por instancia; aclarará qué salida añade cada tarea.
>
> **Vídeo — TODO:** cambiar el modo de salida en una escena fija y comparar las preguntas que se pueden contestar.
>
> **Código principal — TODO:** realizar una visualización didáctica de caja, clase y máscara con datos de ejemplo, en Python y, si el modelo elegido lo permite, C++.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar detección a una clasificación global | Revisar si hay coordenadas por instancia. |
| Interpretar una caja como silueta exacta | Recordar que encierra el objeto y fondo. |
| Suponer que una caja 2D da posición 3D | Hace falta profundidad y calibración. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Scene understanding](Scene-understanding) | Asocia detecciones con geometría y relaciones. |
| [Segmentación clásica](Vision-2D-procesamiento-y-segmentacion#41-umbralizacion-y-segmentacion-por-intensidad-o-color) | Separa regiones por reglas de imagen, con otra clase de salida. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ultralytics: Tasks](https://docs.ultralytics.com/tasks/) | Tareas y tipos de modelos admitidos por la herramienta. |

<a id="1-2-datos-anotaciones-y-supuestos"></a>
### 1.2. Datos, anotaciones y supuestos

Un detector aprende asociaciones entre imágenes y etiquetas durante su entrenamiento, aunque el lector aquí usará modelos ya entrenados. Para evaluar, hacen falta anotaciones de referencia: clases y cajas para cada objeto considerado. Conviene distinguir objetos omitidos, clases ambiguas, cajas mal trazadas y diferencias entre categorías de un dataset.

La evaluación requiere separar datos de uso y datos de medición: si se inspecciona el conjunto y se ajustan umbrales mirando sus resultados, deja de ser una prueba independiente. El mapa de clases del modelo también importa: un objeto puede estar visible pero no pertenecer a ninguna clase de entrenamiento.

Los datos representan contextos particulares. Un modelo entrenado con imágenes diurnas puede degradarse de noche, desde otro ángulo o con otra cámara. Esto se denomina cambio de dominio; no siempre se arregla ajustando confianza. La documentación de pesos, versión, licencia y categorías forma parte del resultado reproducible.

**Resumen.** Una métrica solo es interpretable si se sabe qué se anotó, qué clases existen y qué conjunto se usó.

> **Imagen principal — TODO:** mostrar una imagen y sus anotaciones correctas, omitidas y ambiguas; enseñará que la referencia también tiene decisiones humanas.
>
> **Vídeo — TODO:** inspeccionar ejemplos de dos dominios y sus etiquetas; destacará cómo cambian condiciones de captura.
>
> **Código principal — TODO:** preparar una herramienta pequeña para revisar anotaciones y clases en Python; una variante C++ solo si aporta valor para el formato seleccionado.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Medir con imágenes que se usaron para ajustar decisiones | Mantener evaluación separada. |
| Interpretar clase ausente como detector defectuoso | Revisar categorías disponibles y objetivo del modelo. |
| Ignorar licencia o procedencia de pesos | Registrar fuente, versión, condiciones de uso y hash cuando proceda. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Métricas de detección](#41-metricas-de-deteccion) | Compara predicciones con anotaciones. |
| [Análisis de errores](#4-2-analisis-de-errores-y-limites) | Interpreta sesgo y cambio de dominio. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ultralytics: Dataset Format](https://docs.ultralytics.com/datasets/detect/) | Formato de anotaciones y categorías de detección. |
| [Ultralytics: Model Licenses](https://www.ultralytics.com/license) | Licencias del software y modelos del ecosistema Ultralytics. |

<a id="2-funcionamiento-de-yolo"></a>
## 2. Funcionamiento de YOLO

La arquitectura predice candidatos en una pasada de inferencia, pero la forma exacta de producir y decodificar esos candidatos varía entre generaciones y tareas.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["2.1 Entrada y predicciones"] --> B["2.2 Decodificación y filtros"]
    click A "#2-1-del-modelo-a-las-predicciones" "Modelo"
    click B "#2-2-umbrales-nms-y-limites-de-las-predicciones" "Postprocesamiento"
```

<a id="2-1-del-modelo-a-las-predicciones"></a>
### 2.1. Del modelo a las predicciones

Una inferencia parte de una imagen, la transforma al tamaño y formato esperados y ejecuta el modelo. Conceptualmente se pueden describir bloques que extraen características, las combinan a distintas escalas y producen candidatos de localización y clase. Es una vista didáctica: las arquitecturas reales pueden cambiar bloques, cabezales, representación de cajas y decodificación.

La entrada puede incluir redimensionado con padding (*letterbox*), conversión de color, normalización y disposición de canales. Si se cambia la relación de aspecto sin registrar la transformación, las cajas dejan de corresponder con coordenadas originales. La salida cruda puede codificar varias cajas/clases por ubicación; la biblioteca decodifica tensores, limita candidatos y devuelve objetos estructurados.

La puntuación asociada a una detección no debe tratarse sin más como probabilidad estadística calibrada. Significa una confianza del modelo según una definición de versión/tarea; comparar puntuaciones de modelos distintos exige cautela.

```python
from ultralytics import YOLO
resultados = YOLO("modelo.pt")("imagen.jpg")
```

Este fragmento muestra el patrón de API Python de Ultralytics. Modelo, nombre, salida y comportamiento concreto deben verificarse en la documentación vigente.

**Resumen.** El sistema completo incluye transformación de entrada, inferencia, decodificación y restauración de coordenadas; no es solo el paso por la red.

> **Imagen principal — TODO:** mostrar imagen, tensor, bloques conceptuales y salidas; separar representación interna de detecciones decodificadas.
>
> **Vídeo — TODO:** visualizar cómo el redimensionado con padding se revierte al dibujar cajas sobre la imagen original.
>
> **Código principal — TODO:** inspeccionar entrada y resultado en Python y tensor/salida exportada en C++; documentar versión y formato.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Presentar una arquitectura concreta como común a todos los YOLO | Fijar modelo y revisión antes de describir bloques específicos. |
| Ignorar letterbox/normalización | Comparar cajas en imagen original y coordenadas del modelo. |
| Llamar probabilidad calibrada a cualquier score | Usar “puntuación/confianza” salvo calibración demostrada. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Umbrales y NMS](#2-2-umbrales-nms-y-limites-de-las-predicciones) | Convierte candidatos en detecciones finales. |
| [Inferencia Python](#3-1-inferencia-de-un-modelo-existente-en-python) | Aplica el flujo con una biblioteca concreta. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ultralytics Predict Mode](https://docs.ultralytics.com/modes/predict/) | API, entrada y resultados de inferencia. |

<a id="2-2-umbrales-nms-y-limites-de-las-predicciones"></a>
### 2.2. Umbrales, NMS y límites de las predicciones

Un umbral de confianza elimina predicciones cuyo score es menor que el elegido. Bajarlo suele aumentar detecciones y falsas alarmas; subirlo suele reducir ambas y omitir objetos difíciles. El umbral cambia el comportamiento de salida, no mejora los pesos del modelo.

Cuando dos cajas del mismo objeto se solapan, la supresión no máxima (NMS) suele conservar una y descartar otras si el IoU —intersección sobre unión— supera un umbral. IoU mide solapamiento entre cajas. Los detalles de clase, NMS agnóstica, límites máximos y NMS embebida en un modelo exportado dependen de configuración/versionado.

Hay fallos que los umbrales no arreglan: objetos pequeños, ocluidos, deformados o fuera de dominio; categorías no aprendidas; cajas con escala incorrecta por preprocesamiento. Las detecciones deben acompañarse de imagen y condiciones de captura para analizarse.

**Resumen.** Confianza filtra candidatos; IoU y NMS resuelven duplicados según una regla. Ambos parámetros intercambian omisiones y falsas alarmas.

> **Imagen principal — TODO:** dibujar cajas duplicadas, IoU, umbral y resultado NMS; clarificará criterios que parecen visualmente parecidos.
>
> **Vídeo — TODO:** variar confianza/NMS en el mismo clip y observar cambios, sin ocultar falsos positivos.
>
> **Código principal — TODO:** mostrar predicciones antes/después de filtros en Python/C++, con configuración y formato de salida fijados.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar score como exactitud garantizada | Calcular métricas sobre datos anotados. |
| Ajustar NMS pensando que mejora pesos | NMS solo filtra las predicciones disponibles. |
| Comparar IoU de cajas con confianza | IoU es solapamiento geométrico, score expresa salida del modelo. |
| Usar umbral de un modelo en otro | Medir curvas/resultados con cada versión. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Métricas de detección](#41-metricas-de-deteccion) | Cuantifica el compromiso de umbrales. |
| [Inferencia C++](#3-2-exportacion-e-inferencia-en-c) | Debe replicar correctamente filtros y decodificación. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ultralytics Predict](https://docs.ultralytics.com/modes/predict/) | Parámetros de inferencia y predicción. |
| [Ultralytics Configuration](https://docs.ultralytics.com/usage/cfg/) | Parámetros por tarea y modo. |

<a id="3-uso-e-inferencia"></a>
## 3. Uso e inferencia

El mismo modelo puede ejecutarse con bibliotecas distintas, pero el formato de pesos y runtime cambian el flujo y las garantías de compatibilidad.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["3.1 Uso Python"] --> B["3.2 Exportación y C++"]
    click A "#3-1-inferencia-de-un-modelo-existente-en-python" "Python"
    click B "#3-2-exportacion-e-inferencia-en-c" "C++"
```

<a id="3-1-inferencia-de-un-modelo-existente-en-python"></a>
### 3.1. Inferencia de un modelo existente en Python

La ruta Python permite cargar pesos compatibles, procesar imagen/vídeo y acceder a cajas, clases, scores y otras salidas. En una aplicación se debe registrar modelo, pesos, versión de biblioteca, fuente de entrada, resolución, dispositivo y opciones. La inferencia puede hacerse por lotes; vídeo agrega lectura de cuadros y continuidad temporal, pero no implica tracking salvo que se invoque una función de seguimiento específica.

Separar predicción y visualización ayuda a revisar resultados. Una imagen anotada es cómoda, pero para integraciones se necesitan datos estructurados y coordenadas originales. La salida visual no indica por sí sola el tiempo de ejecución, calidad, categoría del dataset ni limitaciones.

**Resumen.** La inferencia es la aplicación de un modelo fijo; el resultado reproducible incluye pesos, versión, parámetros y datos de entrada.

> **Imagen principal — TODO:** mostrar imagen original, cajas estructuradas y anotación final; enlazará datos con presentación.
>
> **Vídeo — TODO:** ejecutar un clip con escenas variadas y pausar en aciertos/fallos; demostrará qué revisar además de la caja.
>
> **Código principal — TODO:** desarrollar inferencia en Python sobre imagen y vídeo, guardando datos y visualización con versión fijada.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| No comprobar carga del modelo/entrada | Manejar excepciones y validar rutas/fuentes. |
| Tomar imagen anotada por salida estructurada | Recuperar resultados numéricos para análisis. |
| Confundir procesamiento de vídeo con tracking | Verificar si se asocian identidades entre cuadros. |
| Omitir versión de pesos | Registrar archivo y origen exactos. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Exportación C++](#3-2-exportacion-e-inferencia-en-c) | Contrasta el runtime Python con despliegue. |
| [Análisis de errores](#4-2-analisis-de-errores-y-limites) | Interpreta detecciones en datos reales. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ultralytics Predict Mode](https://docs.ultralytics.com/modes/predict/) | Inferencia en imágenes, vídeo y formatos de resultados. |

<a id="3-2-exportacion-e-inferencia-en-c"></a>
### 3.2. Exportación e inferencia en C++

La documentación de Ultralytics indica que no proporciona una API C++ dedicada equivalente a la interfaz Python. Para despliegue nativo se exporta el modelo, por ejemplo a ONNX, y se usa un runtime con API C++ como ONNX Runtime; también existen otros formatos/runtime con requisitos diferentes.

Exportar no garantiza equivalencia automática. El runtime debe recibir tensor con la forma, color, normalización y tamaño esperados. La salida puede contener predicciones crudas o postprocesadas, dependiendo de exportación. La aplicación C++ debe decodificar, aplicar NMS si no está incorporado y convertir cajas a las dimensiones originales. Hay que comparar sobre el mismo conjunto Python y C++: clases, coordenadas, puntuaciones y tiempos.

En OpenCV DNN se puede leer ONNX con `cv::dnn::readNetFromONNX`; pero compatibilidad de operador, versión de opset y aceleración dependen del modelo exportado. No conviene seleccionar backend por su nombre sin probarlo contra la exportación concreta.

**Resumen.** Python usa la API de alto nivel; C++ ejecuta el artefacto con un runtime y asume responsabilidad explícita sobre entrada/salida y postprocesamiento.

> **Imagen principal — TODO:** diagramar exportación, runtime C++, preprocesamiento, tensores y postprocesamiento; destacará puntos donde surgen diferencias.
>
> **Vídeo — TODO:** mostrar la misma imagen inferida por Python y C++, comparando cajas y latencias sin afirmar paridad antes de medir.
>
> **Código principal — TODO:** implementar un ejemplo C++ con ONNX Runtime o backend validado y comparar resultados con Python; la versión se elegirá en fase práctica.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que Ultralytics expone API C++ oficial | Usar runtime de exportación y documentar responsabilidades. |
| Saltarse normalización/letterbox | Comparar entrada tensor y coordenadas con Python. |
| Olvidar NMS en salida cruda | Revisar configuración de exportación y forma de salida. |
| Esperar velocidad superior por usar C++ | Medir sistema completo, incluido pre/postprocesamiento. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Predicciones y postprocesamiento](#2-funcionamiento-de-yolo) | Define interpretación que C++ debe reproducir. |
| [Evaluación](#4-evaluacion-y-comunicacion-de-resultados) | Comprueba paridad de resultados. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ultralytics ONNX Export](https://docs.ultralytics.com/integrations/onnx/) | Exportación, ejecución ONNX y limitaciones. |
| [Ultralytics Model Export](https://docs.ultralytics.com/modes/export/) | Formatos de despliegue y falta de API C++ dedicada. |
| [OpenCV `readNetFromONNX`](https://docs.opencv.org/4.x/d6/d0f/group__dnn.html) | Carga de modelos ONNX con DNN. |

<a id="4-evaluacion-y-comunicacion-de-resultados"></a>
## 4. Evaluación y comunicación de resultados

La evaluación compara predicciones con etiquetas de referencia usando criterios de coincidencia. Una métrica resume comportamiento en un conjunto; no sustituye análisis de casos.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["4.1 Métricas"] --> B["4.2 Errores y límites"]
    click A "#41-metricas-de-deteccion" "Métricas"
    click B "#4-2-analisis-de-errores-y-limites" "Diagnóstico"
```

<a id="4-1-metricas-de-deteccion"></a>
### 4.1. Métricas de detección

Una predicción se considera correcta si coincide en clase y supera un criterio de IoU con una anotación. **Precision** es proporción de predicciones aceptadas que son correctas; **recall** mide qué fracción de objetos anotados se detectó. Subir el umbral suele modificar ambos. La curva precision-recall recorre diferentes umbrales.

La **Average Precision (AP)** resume la curva precision-recall para una clase bajo un protocolo de evaluación. **mAP** promedia AP sobre clases y, en algunas definiciones, sobre varios umbrales IoU. Por ello, al citar “mAP” hay que indicar protocolo, umbrales y clases; diferentes herramientas pueden usar variantes.

```text
precision = TP / (TP + FP)     recall = TP / (TP + FN)
```

Las fórmulas dependen de asignar predicciones a objetos anotados sin duplicar matches. Una caja mal localizada reduce IoU y puede contar como error aunque la clase sea correcta. El resultado agregado debería acompañarse de métricas por clase y muestras de fallos.

**Resumen.** Precision, recall, IoU y AP/mAP capturan aspectos distintos; la definición de evaluación debe escribirse junto al valor.

> **Imagen principal — TODO:** presentar cajas de referencia/predicción, IoU y curva precision-recall; conectará regla de match con métrica.
>
> **Vídeo — TODO:** variar confianza y mostrar precision/recall por clase; explicará el compromiso de umbral.
>
> **Código principal — TODO:** evaluar con herramienta Python vigente y cálculo pedagógico reducido en C++; comparar resultados con el protocolo oficial fijado.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Reportar mAP sin protocolo | Especificar clases, IoU y versión de herramienta. |
| Confundir precision con recall | Identificar denominador y tipo de error. |
| Evaluar sobre datos usados para ajustar | Mantener partición independiente. |
| Usar solo promedio global | Revisar por clase y por condición. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Anotaciones](#1-2-datos-anotaciones-y-supuestos) | Define referencia para métricas. |
| [Análisis de errores](#4-2-analisis-de-errores-y-limites) | Explica casos detrás del agregado. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ultralytics Validation](https://docs.ultralytics.com/modes/val/) | Métricas de validación por tarea y clase. |

<a id="4-2-analisis-de-errores-y-limites"></a>
### 4.2. Análisis de errores y límites

Una falsa alarma puede proceder de una clase visualmente parecida, fondo repetido o anotación incompleta. Una omisión puede deberse a oclusión, tamaño pequeño, desenfoque, categoría no soportada o score bajo. Agrupar errores por causa ayuda a decidir si falta ajustar umbral, cambiar fuente/modelo o redefinir el problema.

También se evalúan latencia, memoria y dispositivo cuando el sistema tiene restricciones de tiempo. El tiempo total incluye lectura, redimensionado, inferencia, postprocesamiento y visualización. Una cifra solo de red no representa la aplicación completa.

La confianza del modelo no siempre refleja la frecuencia real de acierto. En un dominio nuevo se deben reunir ejemplos etiquetados antes de afirmar rendimiento. Como aquí no se incluye entrenamiento ni ajuste fino, las recomendaciones se limitan a elegir, configurar, medir y describir fallos.

**Resumen.** Un informe útil muestra aciertos, errores, condiciones, versión, pesos, parámetros y coste del pipeline.

> **Imagen principal — TODO:** mosaico de falsos positivos/negativos por causa; enseñará información que la métrica agregada oculta.
>
> **Vídeo — TODO:** revisar predicciones en condiciones diferentes y contrastarlas con anotaciones.
>
> **Código principal — TODO:** generar informe y mosaico de errores en Python; añadir equivalencia C++ para inferencia/latencia cuando aplique.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Culpar al umbral de todo fallo | Revisar clase, entrada, escala, dominio y etiqueta. |
| Reportar solo tiempo de inferencia | Medir pipeline completo y hardware concreto. |
| Tratar score como confianza calibrada | Comprobar calibración o describirlo solo como score. |
| Omitir casos fallidos | Mostrar ejemplos representativos y limitaciones. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Métricas](#41-metricas-de-deteccion) | Cuantifica errores por conjunto. |
| [Scene understanding](Scene-understanding) | Consume detecciones y debe conservar su incertidumbre. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ultralytics Validation](https://docs.ultralytics.com/modes/val/) | Resultados de evaluación y métricas. |
| [Ultralytics Export](https://docs.ultralytics.com/modes/export/) | Consideraciones de formato/runtime al desplegar. |

<a id="5-trabajo-final"></a>
## 5. Trabajo Final

### Evaluar y desplegar un modelo preentrenado

Elegir un modelo y conjunto pequeño etiquetado; ejecutar inferencia en Python y C++ a partir del mismo artefacto exportado; comparar cajas/clases y evaluar resultados con protocolo documentado. No se entrenará ni reajustará el modelo. Integrará [tarea](#1-que-es-detectar-objetos), [postprocesamiento](#2-funcionamiento-de-yolo), [despliegue](#3-uso-e-inferencia) y [evaluación](#4-evaluacion-y-comunicacion-de-resultados).

**Resultado esperado:** salidas comparables en ambos entornos, métricas reproducibles y análisis de errores. Registrar modelo, checksum/origen, versión, formato, runtime, parámetros, dispositivo y tiempo total.

> **Imagen principal — TODO:** presentar Python/C++ y resultados lado a lado, con discrepancias resaltadas.
>
> **Vídeo — TODO:** ejecutar un clip y revisar ejemplos correctos y fallidos, junto al reporte.
>
> **Código principal — TODO:** desarrollar clientes Python y C++ más evaluación reproducible una vez aprobadas las dependencias y el runtime.

## 📚 Fuentes del tema

| Fuente | Conceptos respaldados |
|---|---|
| [Ultralytics Tasks](https://docs.ultralytics.com/tasks/) | Tipos de tarea. |
| [Predict Mode](https://docs.ultralytics.com/modes/predict/) | Inferencia y salidas. |
| [Validation Mode](https://docs.ultralytics.com/modes/val/) | Métricas y evaluación. |
| [Export Mode](https://docs.ultralytics.com/modes/export/) | Formatos y despliegue C++. |

---

**Siguiente tema:** [SLAM visual con ORB-SLAM3](SLAM-visual-con-ORB-SLAM3).
