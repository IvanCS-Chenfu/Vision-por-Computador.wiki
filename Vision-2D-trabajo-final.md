# 🧪 Visión 2D — Trabajo Final

⬅️ [Movimiento y estéreo](Vision-2D-movimiento-y-estereo) · [Inicio del tema](Vision-2D-y-reconstruccion-geometrica)

<a id="9-trabajo-final"></a>
## 9. Trabajo Final — De la captura a una reconstrucción estéreo medible

El trabajo integra captura, caracterización de imagen, calibración geométrica, correspondencia entre dos vistas y evaluación de profundidad. La pregunta central no es solo si se genera una nube, sino qué partes de ella están respaldadas por la calibración y las observaciones.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Requisitos | Apartados [1](Vision-2D-adquisicion-y-fundamentos#1-adquisicion-digitalizacion-y-representacion)–[8](Vision-2D-movimiento-y-estereo#8-geometria-multivista-estereo-y-profundidad), especialmente calibración y estéreo |
| Entregable | Pipeline reproducible con rectificación, disparidad, profundidad/nube inicial e informe de error y zonas inválidas |
| Alcance | Escena pequeña/controlada; no pretende reconstrucción densa industrial ni desarrollo de SLAM |

## 🧭 Antes de empezar

Se necesita un par estéreo sincronizado o una secuencia estática capturada desde dos posiciones conocidas, patrón de calibración adecuado, escala física del patrón, parámetros de cámara y una escena con textura. Se debe conservar imagen original, resolución, configuración, versiones de OpenCV y unidades.

Si se usan dos cámaras independientes, la sincronización y diferencias entre sensores pueden limitar medición. Si se mueve una sola cámara, los objetos deben permanecer quietos y las poses relativas deben estimarse o conocerse. El método concreto se fijará después de verificar disponibilidad de datos y herramientas.

## Objetivo

Construir un flujo que permita responder:

1. ¿La adquisición conserva información suficiente para la escena?
2. ¿La calibración y rectificación alinean las vistas?
3. ¿Qué zonas tienen correspondencias fiables?
4. ¿Qué profundidad y precisión pueden afirmarse?

## Conceptos integrados

- Calidad de captura, tipos de dato y configuración de cámara ([apartado 1](Vision-2D-adquisicion-y-fundamentos#1-adquisicion-digitalizacion-y-representacion)).
- Filtrado, bordes y máscaras para inspeccionar regiones ([apartados 3–4](Vision-2D-procesamiento-y-segmentacion#3-filtrado-mejora-y-bordes)).
- Sistema de cámara, calibración y residuales ([apartado 5](Vision-2D-geometria-y-caracteristicas#5-geometria-de-camara-y-transformaciones)).
- Correspondencias y verificación geométrica ([apartado 6](Vision-2D-geometria-y-caracteristicas#6-caracteristicas-locales-y-correspondencias)).
- Rectificación, disparidad, triangulación y error ([apartado 8](Vision-2D-movimiento-y-estereo#8-geometria-multivista-estereo-y-profundidad)).

## Desarrollo conceptual

### 1. Caracterizar la captura

Registrar iluminación, resolución, exposición, formato, frecuencia y sincronización. Visualizar ambas imágenes sin alterar las originales; determinar si se necesitan máscaras/ROIs para excluir zonas sin textura o reflejos.

### 2. Calibrar y validar

Obtener intrínsecos/distorsión por cámara y transformación estéreo. Revisar cantidad y distribución de vistas, detección del patrón y residuales de reproyección. Corregir distorsión y rectificar; inspeccionar alineamiento vertical de puntos correspondientes.

### 3. Calcular y revisar disparidad

Escoger un rango de disparidad respaldado por la geometría y la escena. Probar parámetros de búsqueda, ventana y regularización en un conjunto identificado. Mantener una máscara que diferencie valores calculados de regiones inválidas; no rellenar huecos como si fueran mediciones observadas.

### 4. Reproyectar a 3D

Convertir disparidad válida con la matriz de reproyección correspondiente. Mantener marco y unidades. Revisar una o varias medidas conocidas, residuales de reproyección y sensibilidad de profundidad a error de disparidad.

### 5. Comunicar límites

El informe describe datos, configuración, versión, calibración, cobertura válida, métrica de error y fallos visibles. Las limitaciones se vinculan a causas concretas: oclusión, textura, saturación, sincronización, reflejo, calibración o rango.

## Resultado esperado

El resultado es un flujo que produce imágenes rectificadas, mapa de disparidad con validez explícita y nube 3D inicial en unidades declaradas. El lector puede explicar qué partes son mediciones geométricas y qué partes son huecos o estimaciones poco fiables.

## Código y recursos

> **Código — TODO:** desarrollar Python y una ruta C++ acotada para calibración, rectificación, disparidad, reproyección y reporte; ambos usarán los mismos datos y registrarán parámetros/versiones para comparar resultados.
>
> **Diagrama — TODO:** mostrar la cadena de datos, transformaciones y unidades desde imágenes crudas hasta nube; hará visible dónde se aplica calibración y filtrado.
>
> **Gráfica — TODO:** comparar error de profundidad frente a distancia y cobertura válida frente a textura/oclusiones; apoyará la evaluación de precisión y límites.

## Vídeo

> **Vídeo — TODO:** grabación del usuario con captura del pipeline sobre una escena pequeña; debe mostrar imágenes rectificadas, mapa de disparidad, nube y una región fallida, para que se entienda qué partes del resultado son fiables.

## Posibles ampliaciones

- Comparar estéreo con profundidad RGB-D como otra fuente de medida.
- Enlazar la nube inicial con limpieza/registro de [Open3D](Nubes-de-puntos-con-Open3D).
- Añadir semántica de [YOLO](Deteccion-visual-con-YOLO) o relaciones de escena después de validar la geometría.

## Cierre

Este trabajo une procesamiento 2D y reconstrucción geométrica, manteniendo explícitas las suposiciones entre captura, correspondencia y profundidad. La nube generada es una entrada a otros temas, no una reconstrucción universalmente completa.

## 📚 Fuentes

| Fuente | Decisión o concepto respaldado |
|---|---|
| [OpenCV — Camera calibration and 3D reconstruction](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | Funciones para calibración, rectificación, disparidad y reproyección. |
| [Zhang (2000)](https://doi.org/10.1109/34.888718) | Ruta de calibración con patrón plano y varias poses. |
