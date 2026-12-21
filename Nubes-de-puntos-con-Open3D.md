# ☁️ Nubes de puntos con Open3D

> Cómo inspeccionar geometría 3D muestreada, reducir ruido, extraer estructura local y alinear capturas con Open3D en Python y C++.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Requisitos | Python y C++ básicos; vectores, matrices, transformaciones rígidas; [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) y [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) |
| Resultado | Filtrar, voxelizar, segmentar y registrar nubes, evaluando el alineamiento |
| Herramienta | Open3D: API Python y C++ |

## 🧭 Antes de leer

Una nube de puntos es una colección discreta de posiciones 3D. Puede proceder de un sensor de profundidad, LiDAR, escáner, estéreo o una reconstrucción. No siempre tiene conectividad, densidad uniforme ni coordenadas absolutas; atributos como color, intensidad y normales solo existen si se midieron o estimaron.

Si los puntos proceden de estéreo, primero consulta [Visión 2D y reconstrucción geométrica](Vision-2D-y-reconstruccion-geometrica). La tarea aquí es procesar y comparar geometría 3D. La interpretación de objetos y relaciones se desarrolla en [Scene understanding](Scene-understanding).

## 📑 Índice maestro

- [1. Representación y operaciones básicas](#1-representacion-y-operaciones-basicas)

  - [1.1. Nube de puntos, atributos y formatos](#1-1-nube-de-puntos-atributos-y-formatos)

  - [1.2. Sistemas de coordenadas y transformaciones](#1-2-sistemas-de-coordenadas-y-transformaciones)

- [2. Limpieza y reducción de datos](#2-limpieza-y-reduccion-de-datos)

  - [2.1. Voxelización y muestreo](#2-1-voxelizacion-y-muestreo)

  - [2.2. Filtros de ruido y outliers](#2-2-filtros-de-ruido-y-outliers)

- [3. Geometría local y segmentación](#3-geometria-local-y-segmentacion)

  - [3.1. Vecindarios y normales](#3-1-vecindarios-y-normales)

  - [3.2. Ajuste de modelos y RANSAC](#3-2-ajuste-de-modelos-y-ransac)

- [4. Descriptores y registro](#4-descriptores-y-registro)

  - [4.1. Características locales y correspondencias 3D](#41-caracteristicas-locales-y-correspondencias-3d)

  - [4.2. Registro global, RANSAC e ICP](#4-2-registro-global-ransac-e-icp)

- [5. Reconstrucción y evaluación](#5-reconstruccion-y-evaluacion)

  - [5.1. Fusión de capturas y superficies](#5-1-fusion-de-capturas-y-superficies)

  - [5.2. Validación y diagnóstico del registro](#5-2-validacion-y-diagnostico-del-registro)

- [6. Trabajo Final](#6-trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["1. Representar y ubicar"] --> B["2. Filtrar y reducir"]
    B --> C["3. Normales y modelos geométricos"]
    C --> D["4. Características y registro"]
    A --> E["5. Fusionar y evaluar"]
    D --> E
    click A "#1-representacion-y-operaciones-basicas" "Representación"
    click B "#2-limpieza-y-reduccion-de-datos" "Preprocesamiento"
    click C "#3-geometria-local-y-segmentacion" "Geometría local"
    click D "#4-descriptores-y-registro" "Registro"
    click E "#5-reconstruccion-y-evaluacion" "Evaluación"
```

<a id="1-representacion-y-operaciones-basicas"></a>
## 1. Representación y operaciones básicas

Este apartado sitúa los atributos de la nube y la importancia de saber en qué coordenadas está expresada.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["1.1 Datos y formatos"] --> B["1.2 Marcos y transformaciones"]
    click A "#1-1-nube-de-puntos-atributos-y-formatos" "Datos"
    click B "#1-2-sistemas-de-coordenadas-y-transformaciones" "Transformaciones"
```

<a id="1-1-nube-de-puntos-atributos-y-formatos"></a>
### 1.1. Nube de puntos, atributos y formatos

Una nube se puede modelar como puntos $p_i=(x_i,y_i,z_i)$ y, opcionalmente, atributos asociados: color, intensidad, normales, etiquetas u origen de cada punto. Las coordenadas pueden estar en metros, milímetros u otra unidad; el archivo puede no guardarla. Debe conocerse mediante el sensor, el proceso de captura o metadatos externos.

Una nube no define por sí misma una superficie continua. Dos capturas de la misma pared pueden tener distinta densidad por distancia, ángulo, resolución o reflectividad. Los puntos pueden tener o no orden significativo. Una **malla** agrega caras/conectividad entre vértices; un mapa RGB-D relaciona imagen de color y profundidad por píxel. Para convertir una imagen RGB-D en puntos 3D hacen falta la profundidad válida, la calibración y la correspondencia espacial entre color y profundidad. Estas representaciones no son intercambiables sin conversión y supuestos.

Open3D permite leer, escribir, visualizar, filtrar y transformar geometría. Una nube visualizada puede parecer correcta aunque sus unidades estén mal: una pared de 3 mm y una pared de 3 m pueden aparecer en pantalla si el visor reajusta la cámara. Conviene inspeccionar límites, número de puntos, atributos y escala numérica antes de operar. En la API geométrica clásica de Open3D, las posiciones se guardan en `points`; colores y normales son atributos opcionales asociados punto a punto y, cuando están presentes, deben tener la misma cantidad de elementos.

Los formatos no guardan necesariamente los mismos campos. Open3D admite, entre otros, PLY, PCD, XYZ, XYZN y XYZRGB. En esta práctica, PLY guarda coordenadas, colores y normales; XYZ guarda únicamente las coordenadas. La tabla describe el uso de estos formatos en el lector/escritor probado, no una garantía de que cualquier software implemente todas las variantes de sus especificaciones.

| Formato de ejemplo | Información escrita | Uso en la práctica |
|---|---|---|
| PLY | Posiciones 3D, colores y normales | Intercambiar la nube con los atributos que se inspeccionan aquí. |
| XYZ | Posiciones `x y z`, una fila por punto | Contrastar una representación que no conserva los atributos del ejemplo. |

Las unidades, el marco de coordenadas, el sensor y el significado de cada atributo siguen necesitando documentación fiable. Que un archivo se lea correctamente no demuestra que esas convenciones sean conocidas.

**Resumen.** La estructura más básica es una lista de posiciones; atributos, unidades, origen y representación deben documentarse para interpretar el resultado.

![Esquema conceptual de una imagen RGB-D, una nube sin conectividad y una malla triangular](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/01-representacion-y-operaciones-basicas/1_Comparacion_RGBD_Nube_Malla.svg)

*El esquema compara qué estructura aporta cada representación: una rejilla de píxeles con color y profundidad, muestras 3D con atributos opcionales y vértices conectados por caras. En una captura real, los datos de color y profundidad deben estar espacialmente registrados.*

#### 🧪 Ejemplo integrado

Los programas [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/01-representacion-y-operaciones-basicas/1_inspeccionar_nube.py) y [C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/01-representacion-y-operaciones-basicas/1_inspeccionar_nube.cpp) generan la misma esfera unitaria como conjunto determinista de muestras. Asignan a cada muestra una normal radial conocida y un color derivado de su posición; luego escriben archivos PLY y XYZ, los vuelven a leer e inspeccionan cantidad de puntos, colores, normales y límites numéricos. El programa comprueba que PLY conserva los atributos de esta nube y que XYZ conserva las posiciones, pero no los colores ni las normales. También compara los valores antes y después de guardar para detectar conversiones o pérdida de precisión.

Ejecuta cada versión desde la carpeta del apartado siguiendo el [README de los recursos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/01-representacion-y-operaciones-basicas/README.md). Añade `--visualizar` para abrir la nube coloreada y mostrar sus normales en el visor. No hace falta descargar un dataset.

La esfera es una geometría sintética, no una captura de sensor. Sus normales se conocen por construcción y el resultado no representa el ruido, los huecos ni las incertidumbres de una adquisición real.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que los puntos describen una superficie cerrada | Comprobar si existe malla o reconstruirla con método apropiado. |
| Desconocer las unidades | Confirmar sensor y metadatos; comparar distancias con objeto conocido. |
| Creer que toda nube tiene color/normales | Inspeccionar atributos antes de usarlos. |
| Aceptar una visualización como prueba de escala | Revisar coordenadas, límites y unidades numéricas. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Transformaciones](#1-2-sistemas-de-coordenadas-y-transformaciones) | Sitúa cada captura en un marco común. |
| [Profundidad estéreo](Vision-2D-movimiento-y-estereo#84-triangulacion-profundidad-e-incertidumbre) | Una fuente posible de nube de puntos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D 0.19 — API `PointCloud`](https://www.open3d.org/docs/0.19.0/python_api/open3d.geometry.PointCloud.html) | Campos y dimensiones de las posiciones, colores y normales de la nube geométrica. |
| [Open3D 0.19 — File IO](https://www.open3d.org/docs/0.19.0/tutorial/geometry/file_io.html) | Formatos de nube admitidos y organización de XYZ, XYZN, XYZRGB, PLY y PCD. |
| [Open3D 0.19 — API `write_point_cloud`](https://www.open3d.org/docs/0.19.0/python_api/open3d.io.write_point_cloud.html) | Parámetros de escritura ASCII/binaria y selección automática del formato por extensión. |

<a id="1-2-sistemas-de-coordenadas-y-transformaciones"></a>
### 1.2. Sistemas de coordenadas y transformaciones

Una posición numérica solo tiene significado respecto de un marco: cámara, sensor, robot, mapa o mundo. El punto $(0.2, 0.1, 0.3)$ no describe una ubicación completa hasta saber en qué marco y unidad se midió. Una transformación rígida conserva distancias y ángulos; combina rotación $R$ y traslación $t$. Con vectores columna, un punto cambia de coordenadas según $p_A=R_{AB}p_B+t_{AB}$, donde $T_{AB}$ expresa coordenadas del marco B en el marco A. En coordenadas homogéneas, $\tilde p_A=T_{AB}\tilde p_B$ y $T_{AB}=[R_{AB},t_{AB};0,1]$.

Si $T_{AB}$ convierte coordenadas de marco B a A y $T_{BC}$ convierte C a B, entonces $T_{AC}=T_{AB}T_{BC}$. El orden importa porque cada matriz opera sobre las coordenadas del marco que nombra como origen. La inversa convierte de A a B; no se obtiene cambiando solo el signo de la traslación si hay rotación: $T_{AB}^{-1}=[R_{AB}^T,-R_{AB}^Tt_{AB};0,1]$.

El ejemplo fija una convención de mano derecha, metros y vectores columna. Es una elección explícita para el ejercicio, no una propiedad que pueda deducirse de cualquier archivo. En Open3D 0.19, `PointCloud.transform` en Python y `PointCloud::Transform` en C++ aplican una matriz 4 × 4 a la geometría. Se debe registrar la dirección de cada transformación y la unidad de cada nube, sobre todo al mezclar sensores. Una transformación aplicada dos veces puede producir una nube visualmente plausible pero situada en un marco incorrecto. En esta explicación la matriz se interpreta como conversión de coordenadas entre marcos; describir el mismo cálculo como movimiento activo de la nube exige declarar desde qué marco se observa.

**Resumen.** Antes de fusionar nubes, expresa todas en el mismo marco y comprueba composición, sentido, convención de ejes y unidades.

![Tres marcos locales enlazados por transformaciones rígidas y composición de matrices](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/01-representacion-y-operaciones-basicas/2_Transformacion_Marcos.svg)

*El esquema sigue un punto desde el sensor C hasta el mundo A a través del marco B. Los ejes están dibujados de forma conceptual; no representan una captura medida.*

![Render Open3D de la misma nube expresada en los marcos C, B y A](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/01-representacion-y-operaciones-basicas/2_Transformacion_Visualizacion.png)

*Cada panel muestra los mismos cinco puntos tras expresarlos en otro marco. En A aparecen tanto sus ejes como los ejes C transformados. El PNG se genera con `OffscreenRenderer`, por lo que puede producirse sin abrir una ventana interactiva.*

#### 🧪 Ejemplo integrado

Las implementaciones [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/01-representacion-y-operaciones-basicas/2_transformaciones_marcos.py) y [C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/01-representacion-y-operaciones-basicas/2_transformaciones_marcos.cpp) construyen una nube sintética asimétrica y aplican `T_BC` y `T_AB`. Verifican que la composición coincide con la aplicación secuencial, que la inversa recupera los puntos y que invertir el orden cambia el resultado. El [generador de la figura renderizada](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/01-representacion-y-operaciones-basicas/2_renderizar_transformaciones.py) usa `OffscreenRenderer` sin abrir una ventana. El [README de ejecución](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/01-representacion-y-operaciones-basicas/README.md) contiene los comandos.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Cambiar el orden de transformaciones | Declarar marcos de origen/destino y verificar producto. |
| Invertir solo el signo de traslación | Aplicar $-R^Tt$ en la inversa rígida. |
| Mezclar centímetros y metros | Convertir unidades antes de estimar o fusionar. |
| Confundir transformación activa/pasiva | Indicar si se mueve la nube o se cambia el marco. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Nube y atributos](#1-1-nube-de-puntos-atributos-y-formatos) | Aclara marco y unidades de la entrada. |
| [Registro global](#4-2-registro-global-ransac-e-icp) | Estima una transformación entre capturas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D 0.19 — `Geometry3D.transform` (Python)](https://www.open3d.org/docs/0.19.0/python_api/open3d.geometry.Geometry3D.html) | Aplicación de una matriz 4 × 4 a una geometría. |
| [Open3D 0.19 — `PointCloud::Transform` (C++)](https://www.open3d.org/docs/0.19.0/cpp_api/classopen3d_1_1geometry_1_1_point_cloud.html) | API C++ para transformar coordenadas de una nube. |
| [Open3D 0.19 — `OffscreenRenderer`](https://www.open3d.org/docs/0.19.0/python_api/open3d.visualization.rendering.OffscreenRenderer.html) | Renderizado de la escena a una imagen, sin depender de un visor interactivo. |

<a id="2-limpieza-y-reduccion-de-datos"></a>
## 2. Limpieza y reducción de datos

La densidad y el ruido afectan coste y estabilidad. Reducir puntos ayuda, pero cada filtro modifica la información disponible.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["2.1 Voxelización"] --> B["2.2 Filtros de outliers"]
    click A "#2-1-voxelizacion-y-muestreo" "Voxelización"
    click B "#2-2-filtros-de-ruido-y-outliers" "Filtros"
```

<a id="2-1-voxelizacion-y-muestreo"></a>
### 2.1. Voxelización y muestreo

La voxelización divide el espacio en celdas cúbicas de lado $s$. Cada punto se asigna a una celda según su coordenada; la nube reducida conserva un representante de cada celda ocupada, en Open3D normalmente el promedio de puntos. Así se disminuye densidad y se aproxima un muestreo más uniforme en el espacio.

Un tamaño pequeño retiene detalle pero reduce menos puntos; uno grande suaviza superficies, borra rasgos pequeños y puede separar o unir estructuras. El voxel size debe relacionarse con la escala del objeto, ruido y distancia entre capturas. Los descriptores y umbrales posteriores suelen escalarse también con ese tamaño.

```python
nube_reducida = nube.voxel_down_sample(voxel_size=0.03)
```

La llamada produce una aproximación más ligera, no una copia exacta. La agregación por celda puede promediar puntos de lados distintos en un borde y generar un representante que no coincide con una observación original.

**Resumen.** Voxelizar limita densidad y coste a cambio de perder detalle por debajo de la resolución elegida.

![Esquema de puntos agrupados en celdas voxel y promediados en un representante por celda ocupada](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/02-limpieza-y-reduccion-de-datos/1_Concepto_Voxel.svg)

*Las celdas vacías no producen puntos. El representante de una celda ocupada es el promedio de sus mediciones y puede no coincidir con ninguna de ellas.*

![Comparación visual de la nube original y tres tamaños de voxel](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/02-limpieza-y-reduccion-de-datos/1_Comparativa_Voxelizacion.png)

*En este ejemplo sintético, la nube pasa de 3108 puntos a 1954 con `s = 0,02 m`, 332 con `s = 0,05 m` y 87 con `s = 0,10 m`. Son resultados de esta geometría y estos parámetros, no una regla universal. El último tamaño deja de representar con claridad algunos rasgos estrechos.*

#### 🧪 Ejemplo integrado

Los programas [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/02-limpieza-y-reduccion-de-datos/1_voxelizar_nube.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/02-limpieza-y-reduccion-de-datos/1_voxelizar_nube.cpp) generan la misma escena sintética y aplican tres tamaños de voxel. Escriben las nubes PLY y un CSV con cantidad, retención y reducción; el script Python también genera la comparativa con `OffscreenRenderer`, sin abrir una ventana. Las instrucciones para ejecutar y regenerar la figura están en el [README de recursos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/02-limpieza-y-reduccion-de-datos/README.md).

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Elegir voxel demasiado grande | Revisar si desaparece la geometría mínima que se necesita. |
| Pensar que un punto por voxel es una observación medida | Aclarar que puede ser un promedio sintetizado. |
| Usar escala de voxel sin unidades | Confirmar unidad de nube antes de parametrizar. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Normales](#3-1-vecindarios-y-normales) | La densidad reducida afecta vecindarios y escala. |
| [Registro global](#4-2-registro-global-ransac-e-icp) | Preprocesamiento habitual antes de alineación. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D 0.19: Point Cloud downsampling](https://www.open3d.org/docs/0.19.0/tutorial/geometry/pointcloud.html) | Voxel downsampling y otros métodos de muestreo. |

<a id="2-2-filtros-de-ruido-y-outliers"></a>
### 2.2. Filtros de ruido y outliers

Un outlier es un punto que no concuerda con vecindarios o límites esperados; puede ser ruido, reflejo, medición ambigua o un objeto pequeño real. No todo punto aislado es ruido: también puede pertenecer a una estructura fina o a una superficie lejana.

El filtro **estadístico** calcula para cada punto la distancia media a un número elegido de vecinos y compara esos valores con el promedio y la desviación global de la nube. `nb_neighbors` cambia el tamaño de la vecindad; un `std_ratio` menor fija un criterio más estricto. El filtro **de radio** cuenta vecinos dentro de una esfera y rechaza el punto si no alcanza `nb_points`; `radius` fija la escala espacial del conteo. Ambos dependen de la densidad: una zona lejana y válida puede tener menos vecinos que otra cercana.

El recorte por profundidad o por una región de interés aplica límites espaciales explícitos. Es útil cuando se conoce qué parte de la escena importa, pero no estima si cada punto es ruido y elimina geometría válida que quede fuera de esos límites. Los tres procedimientos responden a criterios diferentes:

| Operación | Cuándo puede servir | Parámetros que controlan la decisión | Riesgo principal |
|---|---|---|---|
| Estadístico | Puntos anómalos respecto a una densidad aproximadamente comparable en la nube | Número de vecinos y `std_ratio` | Un umbral global puede rechazar superficies válidas más dispersas o bordes. |
| Radio | Vecindarios que deberían alcanzar una densidad local mínima conocida | Radio de búsqueda y mínimo de vecinos | Puede borrar regiones lejanas, finas o muestreadas con menor densidad. |
| Recorte espacial (ROI) | La tarea solo necesita un volumen delimitado | Límites de profundidad o de la caja espacial | Elimina todo lo que cae fuera, aunque sea una observación válida. |

Por eso se comparan la nube antes y después y los puntos rechazados; conviene comprobar qué clases de geometría conserva cada configuración. El preprocesamiento debe preservar lo que la tarea necesita, no producir una nube visualmente lisa a cualquier precio.

**Resumen.** El rechazo de puntos aislados es una decisión basada en supuestos de densidad y ruido; evalúa qué geometría se descarta.

#### 🧪 Ejemplo integrado

Los programas [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/02-limpieza-y-reduccion-de-datos/2_filtrar_outliers.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/02-limpieza-y-reduccion-de-datos/2_filtrar_outliers.cpp) construyen una misma escena sintética de 1771 puntos: una superficie densa, una continuación dispersa válida, una estructura lineal fina y 24 outliers inyectados. Comparan dos valores de `std_ratio`, dos radios del filtro de radio y una caja ROI. Cada programa guarda una nube PLY por decisión con los retenidos en verde y los rechazados en rojo, otra PLY solo con los retenidos y un CSV con recuentos por clase. Las instrucciones están en el [README de recursos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/02-limpieza-y-reduccion-de-datos/README.md).

En esta escena, todas las configuraciones estadísticas y de radio eliminan los 24 outliers inyectados, pero no conservan la misma geometría válida. Con `std_ratio = 1`, el filtro estadístico rechaza también los 45 puntos de la zona dispersa; con `std_ratio = 2`, conserva 9. El radio de 0,07 m con mínimo de 8 vecinos elimina la estructura fina, mientras que 0,12 m la conserva y retiene 7 puntos de la superficie dispersa. El recorte ROI conserva las tres clases válidas y elimina esos 24 outliers porque se colocaron fuera de la caja. Son resultados de esta escena sintética, no una recomendación universal de parámetros.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar ruido a todo punto aislado | Comprobar si puede ser objeto fino o estructura distante. |
| Usar un radio fijo en densidad variable | Medir distribución y ajustar por escala/alcance. |
| Comparar solo la visualización final | Mostrar explícitamente puntos aceptados y rechazados. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Voxelización](#2-1-voxelizacion-y-muestreo) | Puede uniformar densidad antes de filtrar. |
| [Validación](#5-2-validacion-y-diagnostico-del-registro) | Permite comprobar si la limpieza favoreció el registro. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D 0.19: Point Cloud Outlier Removal](https://www.open3d.org/docs/0.19.0/tutorial/geometry/pointcloud_outlier_removal.html) | Parámetros y supuestos de los filtros estadístico y de radio. |
| [Open3D 0.19: API C++ de `geometry::PointCloud`](https://www.open3d.org/docs/0.19.0/cpp_api/classopen3d_1_1geometry_1_1_point_cloud.html) | Firmas C++ de `RemoveStatisticalOutliers` y `RemoveRadiusOutliers`. |

<a id="3-geometria-local-y-segmentacion"></a>
## 3. Geometría local y segmentación

La forma de un vecindario permite estimar orientación y ajustar modelos sencillos como planos. La escala de vecindad condiciona qué estructura se observa.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["3.1 Vecindarios y normales"] --> B["3.2 Ajuste de modelos y RANSAC"]
    click A "#3-1-vecindarios-y-normales" "Normales"
    click B "#3-2-ajuste-de-modelos-y-ransac" "RANSAC"
```

<a id="3-1-vecindarios-y-normales"></a>
### 3.1. Vecindarios y normales

Una normal describe la orientación local de una superficie. Para estimarla se reúnen vecinos alrededor de un punto y se ajusta un plano por mínimos cuadrados. La matriz de covarianza resume la dispersión del vecindario; su autovector asociado al menor autovalor aproxima la dirección normal al plano.

Conceptualmente, si los puntos vecinos centrados son $q_i=p_i-\bar p$, la covarianza local es $C=\frac{1}{k}\sum_i q_iq_i^T$. La PCA obtiene tres autovectores; en una superficie aproximadamente plana, el asociado al menor autovalor apunta en la dirección de menor dispersión y aproxima la normal. Si el vecindario cae en una arista, dos caras pueden contribuir a la covarianza y producir una normal intermedia.

El vecindario puede seleccionarse con un radio físico o un número fijo de vecinos. Open3D también ofrece una búsqueda híbrida: usa un radio y limita la cantidad máxima de puntos examinados. Un radio pequeño conserva mejor los cambios locales, pero en zonas dispersas puede dejar pocos vecinos y dar una estimación inestable. Uno grande reduce sensibilidad al ruido, aunque puede suavizar una esquina y mezclar superficies. Un límite `max_nn` acota el coste, pero en zonas densas puede hacer que no se usen todos los puntos dentro del radio.

| Búsqueda | Qué mantiene fijo | Qué cambia con la densidad | Precaución |
|---|---|---|---|
| Radio | Escala física del entorno | Cantidad de vecinos | Puede reunir muy pocos puntos en regiones dispersas. |
| K vecinos | Cantidad de muestras | Alcance físico del vecindario | En zonas poco densas, se extiende más lejos y puede cruzar una arista. |
| Híbrida | Radio y máximo de vecinos | La cantidad usada, hasta el máximo | El radio define la escala, pero `max_nn` puede limitar la muestra en zonas densas. |

La PCA obtiene un eje sin distinguir entre $n$ y $-n$. Orientar las normales con respecto a la cámara o a una convención puede resolver el signo para una captura concreta; propagar orientaciones consistentes por una nube no garantiza por sí solo que todas apunten hacia fuera de un objeto.

Las normales apoyan descriptores locales y estimadores punto-a-plano. Una normal errónea contamina ambas etapas. Después de filtrar o transformar la nube, revisa si las normales siguen siendo válidas y están expresadas en el mismo marco.

**Resumen.** Estimar una normal implica escoger escala, vecindario y orientación; no es una propiedad exacta derivada de un único punto.

![Esquema de vecindarios pequeños y grandes alrededor de una esquina y de la normal obtenida con PCA](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/03-geometria-local-y-segmentacion/1_Concepto_Normal.svg)

*Un vecindario pequeño puede describir una sola cara; uno mayor puede cruzar la esquina. La normal estimada depende de las muestras que entran en el ajuste local.*

![Comparación renderizada de normales estimadas con tres radios](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/03-geometria-local-y-segmentacion/1_Comparativa_Radios_Normales.png)

*El color RGB muestra los valores absolutos de las componentes; los trazos indican el sentido de las normales. Las tres vistas usan `max_nn = 60` y solo cambia el radio.*

En esta escena sintética, la mediana angular global baja de 1,41° a 0,64° al ampliar el radio de 0,05 a 0,20 m, pero el percentil 90 sube de 2,53° a 13,04°. En la banda próxima a la arista, el percentil 90 queda entre 31,04° y 34,06°. La mediana global por sí sola oculta el error localizado donde el vecindario mezcla las caras.

#### 🧪 Ejemplo integrado

Los programas [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/03-geometria-local-y-segmentacion/1_estimar_normales.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/03-geometria-local-y-segmentacion/1_estimar_normales.cpp) generan el mismo suelo y pared perpendiculares, con zonas de densidad distinta y una perturbación pequeña conocida. Estiman normales con radios de 0,05, 0,10 y 0,20 m, `max_nn = 60`, y las orientan hacia una cámara sintética. Escriben PLY con los vectores y colores derivados de sus componentes; un CSV compara error angular medio, mediano y percentil 90 por superficie y banda de arista. El script Python permite regenerar la comparativa con `OffscreenRenderer`. Las instrucciones están en el [README de recursos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/03-geometria-local-y-segmentacion/README.md).

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Calcular normales con vecindario arbitrario | Relacionar radio con voxel y escala geométrica. |
| Interpretar el signo como orientación absoluta | Orientar respecto a sensor o convención explícita. |
| No recalcular tras cambios de escala/filtrado | Verificar normales después de modificar la nube. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Voxelización](#2-1-voxelizacion-y-muestreo) | Ayuda a determinar separación y radio. |
| [FPFH](#41-caracteristicas-locales-y-correspondencias-3d) | Usa geometría local y normales para describir puntos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D 0.19: Point Cloud](https://www.open3d.org/docs/0.19.0/tutorial/geometry/pointcloud.html) | Búsqueda híbrida, análisis de covarianza y ambigüedad de orientación. |
| [Open3D 0.19: API C++ de `geometry::PointCloud`](https://www.open3d.org/docs/0.19.0/cpp_api/classopen3d_1_1geometry_1_1_point_cloud.html) | Estimación y orientación de normales en C++. |

<a id="3-2-ajuste-de-modelos-y-ransac"></a>
### 3.2. Ajuste de modelos y RANSAC

Una nube puede contener varias superficies y puntos que no pertenecen a ninguna de ellas. Ajustar un plano con mínimos cuadrados sobre todos los puntos puede sesgar la solución si hay outliers. RANSAC (*Random Sample Consensus*) afronta el problema generando modelos candidatos a partir de muestras pequeñas y buscando el modelo que recibe mayor apoyo de los datos.

#### Cómo se forma el consenso

Un plano se representa como $ax+by+cz+d=0$. Para cada punto se calcula su distancia perpendicular al plano. Con un umbral $\tau$, un punto es **inlier** si su distancia no supera $\tau$; los demás son **outliers** para esa hipótesis. RANSAC conserva el modelo con mayor consenso y Open3D devuelve sus coeficientes y los índices de los inliers. Esos índices identifican qué puntos cumplen el criterio geométrico, no por qué pertenecen a una categoría de objeto.

![Esquema de muestreo, hipótesis de plano, clasificación por distancia y selección del consenso](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/03-geometria-local-y-segmentacion/2_RANSAC_Plano.svg)

Para un plano hacen falta tres puntos no colineales para crear una hipótesis. Si $w$ es la fracción de inliers, $s$ el tamaño de muestra y $p$ la probabilidad deseada de obtener al menos una muestra formada solo por inliers, la estimación habitual del número de iteraciones es $N=\lceil\log(1-p)/\log(1-w^s)\rceil$. La fracción $w$ no se conoce de antemano y puede cambiar mientras se encuentran mejores consensos. Por eso, más iteraciones mejoran la oportunidad de encontrar una hipótesis adecuada, pero no garantizan por sí solas que el modelo responda al objetivo de la aplicación.

#### Elegir los parámetros

| Parámetro | Efecto práctico | Si se elige mal |
|---|---|---|
| `distance_threshold` ($\tau$) | Define el grosor de la banda que se considera compatible con el plano. Debe expresarse en las mismas unidades que la nube y reflejar el ruido esperado. | Un valor pequeño descarta puntos válidos; uno grande mezcla superficies cercanas. |
| `ransac_n` ($s$) | Número de puntos de cada muestra con la que se propone una hipótesis. Para un plano, tres puntos no colineales son suficientes. | Una muestra más grande necesita que más puntos aleatorios sean inliers a la vez; una muestra degenerada no define bien un plano. |
| `num_iterations` | Máximo de intentos para proponer y comparar hipótesis. | Un presupuesto bajo puede no muestrear una combinación que represente la superficie dominante. |
| `probability` | Probabilidad de éxito que Open3D usa como criterio para ajustar cuántos intentos realiza, hasta el máximo indicado. | No sustituye una revisión del consenso ni corrige un umbral, una escala o una escena mal planteados. |

#### Experimento: umbral y presupuesto de muestreo

La escena sintética contiene 800 puntos de un plano objetivo ruidoso, 100 puntos de un escalón cercano, 220 de una pared perpendicular y 700 puntos dispersos. Las etiquetas permiten medir el resultado frente a la construcción conocida. La tabla resume el total de inliers y las métricas respecto al plano objetivo; precisión es la proporción de inliers que sí pertenecen a ese plano, y recall la proporción de puntos objetivo recuperados.

| Variación | Inliers / 1820 | Precisión | Recall | Lectura del resultado |
|---|---:|---:|---:|---|
| Umbral 0,003 m, 500 iteraciones | 694 | 1,000 | 0,868 | No incorpora otras clases, pero excluye 106 puntos válidos del plano ruidoso. |
| Umbral 0,015 m, 500 iteraciones | 800 | 1,000 | 1,000 | En esta escena acepta el plano objetivo completo y excluye las otras superficies. |
| Umbral 0,040 m, 500 iteraciones | 920 | 0,870 | 1,000 | Añade los 100 puntos del escalón y 20 de la pared secundaria. |
| Muestra de 4 puntos, umbral 0,015 m, 500 iteraciones | 800 | 1,000 | 1,000 | En esta escena obtiene el mismo consenso que la muestra mínima de tres puntos. |
| 1 iteración, umbral 0,015 m, muestra de 3 | 87 | 0,460 | 0,050 | El primer modelo aleatorio no representa el plano objetivo. |
| 5 iteraciones, umbral 0,015 m, muestra de 3 | 126 | 0,659 | 0,104 | El mejor modelo sigue siendo pobre con este presupuesto. |
| 500 iteraciones, umbral 0,015 m, muestra de 3 | 800 | 1,000 | 1,000 | Hay más oportunidades de muestrear el plano y encontrar su consenso. |

El resultado intermedio depende de la semilla y del conjunto de puntos. No debe interpretarse el valor `0,015 m` como umbral universal: funciona aquí porque el ruido y la distancia al escalón se diseñaron para hacer visible el compromiso entre omisión y mezcla. La selección de un plano es geométrica, no semántica; el consenso mayor de otra escena podría representar una pared u otra superficie.

#### Implementación y resultados

Los programas [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/03-geometria-local-y-segmentacion/2_segmentar_plano_ransac.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/03-geometria-local-y-segmentacion/2_segmentar_plano_ransac.cpp) llaman a `segment_plane`/`SegmentPlane` y escriben una nube PLY por configuración: verde marca inliers y rojo, outliers. También generan un CSV con conteos por clase, precisión, recall y coeficientes del plano. El [README de ejecución](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/03-geometria-local-y-segmentacion/README.md) incluye comandos para Python y C++ y explica cómo regenerar la figura sin abrir una ventana.

![Comparación renderizada del consenso con umbral de 0,003 m y de 0,040 m; verde son inliers y rojo outliers](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/03-geometria-local-y-segmentacion/2_Comparativa_Umbral_RANSAC.png)

Las dos implementaciones generaron los mismos conteos, métricas y coeficientes en Open3D 0.19. Con 0,003 m obtuvieron 694 inliers; con 0,015 m, 800; y con 0,040 m, 920. Al aumentar el umbral, el recall subió hasta 1, pero el escalón y parte de la pared entraron en el consenso. La comparación de iteraciones también coincide: 1 y 5 intentos hallaron solo 87 y 126 inliers; 500 intentos encontraron los 800 puntos del plano objetivo. Estos son resultados de la escena controlada, no una garantía de rendimiento en datos reales.

**Resumen.** RANSAC compara hipótesis por consenso geométrico. El umbral fija qué distancia es compatible con el modelo; el tamaño de muestra y el presupuesto de iteraciones condicionan qué hipótesis pueden encontrarse. El resultado debe verificarse frente a las unidades, la escala, el ruido y el objetivo de la tarea.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Creer que RANSAC siempre encuentra la verdad | Revisar modelo, consenso y geometría degenerada. |
| Elegir distancia sin considerar unidad | Ajustar umbral al ruido y escala de la nube. |
| Aumentar iteraciones para corregir un umbral inadecuado | Ajustar primero la tolerancia geométrica; más hipótesis no evita mezclar superficies dentro de la banda. |
| Confundir segmentación de plano con registro | Distinguir modelo de superficie y pares de correspondencias. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Matching robusto 2D](Vision-2D-geometria-y-caracteristicas#63-matching-y-criterios-de-correspondencia) | Comparte consenso robusto, pero usa otro modelo y observaciones. |
| [Registro global](#4-2-registro-global-ransac-e-icp) | Usa RANSAC sobre correspondencias de dos nubes. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D 0.19: Point Cloud](https://www.open3d.org/docs/0.19.0/tutorial/geometry/pointcloud.html) | Parámetros de `segment_plane` y retorno de los coeficientes del modelo y los índices inlier. |
| [Open3D 0.19: API C++ de PointCloud](https://www.open3d.org/docs/0.19.0/cpp_api/classopen3d_1_1geometry_1_1_point_cloud.html) | Firma de `SegmentPlane` y parámetros de segmentación en C++. |

<a id="4-descriptores-y-registro"></a>
## 4. Descriptores y registro

El registro estima una transformación que alinea nube fuente y nube destino. Un método global obtiene una inicialización sin pose cercana; ICP refina localmente esa inicialización.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["4.1 Descriptores y correspondencias"] --> B["4.2 RANSAC global e ICP"]
    click A "#41-caracteristicas-locales-y-correspondencias-3d" "Descriptores"
    click B "#4-2-registro-global-ransac-e-icp" "Registro"
```

<a id="4-1-caracteristicas-locales-y-correspondencias-3d"></a>
### 4.1. Características locales y correspondencias 3D

Para alinear dos capturas se necesitan pares de puntos que probablemente describan la misma zona. Un **descriptor local** codifica la geometría alrededor de un punto para poder compararlo con puntos de otra nube, aunque las capturas estén en marcos distintos. FPFH (*Fast Point Feature Histograms*) es un descriptor geométrico local que Open3D calcula a partir de puntos y sus normales. En la implementación clásica de Open3D, cada punto queda asociado a un vector de 33 componentes.

![Diagrama desde vecindario y normales hasta descriptor FPFH, búsqueda de vecinos y filtrado de correspondencias](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/04-descriptores-y-registro-de-nubes/1_FPFH_y_Correspondencias.svg)

#### De los puntos al descriptor

La secuencia básica es reducir o muestrear la nube, estimar normales y calcular FPFH para cada punto de interés. El radio de normales determina la superficie local de la que se estima orientación; el radio FPFH recoge un vecindario más amplio para resumir relaciones entre puntos y normales. Estos radios deben entenderse respecto a la resolución de la nube. El tutorial de Open3D 0.19, por ejemplo, reduce con un voxel de 0,05 m y usa radios de 0,10 m para normales y 0,25 m para FPFH; son valores de ese ejemplo, no una receta universal.

Los vectores FPFH de ambas nubes se comparan por distancia en el espacio de características. Para cada descriptor origen se puede proponer el descriptor destino más cercano. En el ejemplo se comparan dos filtros:

| Criterio | Qué conserva | Límite |
|---|---|---|
| Vecino más cercano | El destino con menor distancia de descriptor para cada punto origen. | Cada origen obtiene un candidato, aunque el destino esté lejos o el match sea ambiguo. Varios orígenes pueden elegir el mismo destino. |
| Correspondencia mutua | Pares en que origen y destino se eligen mutuamente como vecinos más cercanos. | Reduce asociaciones unidireccionales, pero no descarta toda ambigüedad. |
| Prueba de razón | Compara la distancia al primer y segundo vecino; se retiene el match si $d_1/d_2 < 0,8$. | El umbral es heurístico: un valor más estricto elimina más candidatos, incluidos algunos correctos. |

Una correspondencia aceptada por estos filtros sigue siendo una **candidata**. El patrón local puede repetirse en otra zona, las superficies lisas ofrecen poca información y una nube con poco solapamiento contiene puntos sin pareja. El 4.2 usa métodos robustos para evaluar consistencia geométrica y estimar una transformación; aquí todavía no se calcula ni se aplica una pose.

#### Experimento: correspondencias en dos capturas parciales

La escena sintética tiene 884 puntos en el origen y 790 en el destino. Ambas capturas comparten 720 identificadores; el destino contiene además 70 puntos distractores. Se aplica al destino una rotación, traslación y ruido pequeño conocidos. Esa pose se utiliza únicamente para generar la escena y etiquetar los matches correctos, no para calcular los descriptores ni las correspondencias.

| Método de correspondencia | Candidatas | Correctas | Precisión | Recall |
|---|---:|---:|---:|---:|
| Vecino más cercano | 884 | 450 | 0,509 | 0,625 |
| Mutua y razón $d_1/d_2 < 0,8$ | 468 | 418 | 0,893 | 0,581 |

Precisión es la fracción de candidatos que corresponden al mismo identificador compartido; recall es la fracción de los 720 puntos compartidos recuperada como match correcto. En esta escena el filtro elimina muchos pares falsos y mejora la precisión, pero también descarta algunos matches verdaderos y reduce el recall. El equilibrio cambia con la geometría, los radios, el ruido y el solapamiento.

![Comparación renderizada de los vecinos FPFH y los candidatos tras aplicar correspondencia mutua y prueba de razón](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/04-descriptores-y-registro-de-nubes/1_Comparativa_Correspondencias_FPFH.png)

Los programas [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/04-descriptores-y-registro-de-nubes/1_calcular_fpfh_correspondencias.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/04-descriptores-y-registro-de-nubes/1_calcular_fpfh_correspondencias.cpp) generan las dos nubes, normales y FPFH, y escriben CSV con los matches y las métricas. Los PLY de origen, destino y decisiones permiten inspeccionar los puntos; verde indica una correspondencia filtrada correcta, rojo una filtrada falsa y gris un punto cuyo match se rechazó. El [README de ejecución](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/04-descriptores-y-registro-de-nubes/README.md) explica los comandos y la escala elegida. Ambas implementaciones producen los mismos resultados en Open3D 0.19. El color de acierto se añade después del filtrado para evaluar la escena sintética; no está disponible en una captura real.

**Resumen.** FPFH convierte la geometría de un vecindario en un descriptor comparable. Sus vecinos cercanos ofrecen correspondencias candidatas, no una alineación confirmada. La mutualidad y la prueba de razón pueden reducir falsos pares; el registro robusto del 4.2 comprobará si un conjunto de correspondencias sostiene una transformación coherente.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar FPFH sin normales válidas | Comprobar que existan normales y que el radio corresponda a la densidad local. |
| Tomar todo match descriptivo como verdadero | Considerar los pares como candidatos y comprobar su consistencia geométrica. |
| Tratar el umbral de razón como garantía | Medir su efecto sobre falsos y verdaderos matches; no es una verificación geométrica completa. |
| Ignorar solapamiento | Identificar regiones compartidas; los puntos fuera de ellas pueden no tener pareja real. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Normales](#3-1-vecindarios-y-normales) | Entrada geométrica de descriptores locales. |
| [RANSAC e ICP](#4-2-registro-global-ransac-e-icp) | Usa correspondencias para inicializar el alineamiento. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D 0.19: Global Registration](https://www.open3d.org/docs/0.19.0/tutorial/pipelines/global_registration.html) | Escalas de voxel, normales y FPFH; descriptores de 33 dimensiones y búsqueda de correspondencias. |
| [Open3D 0.19: `compute_fpfh_feature`](https://www.open3d.org/docs/0.19.0/python_api/open3d.pipelines.registration.compute_fpfh_feature.html) | Entrada y parámetros de búsqueda usados para calcular FPFH. |

<a id="4-2-registro-global-ransac-e-icp"></a>
### 4.2. Registro global, RANSAC e ICP

El registro busca una transformación rígida $T$ que lleve la nube **fuente** al marco de la nube **destino**. El proceso de este apartado separa dos problemas: encontrar una pose inicial aunque las nubes estén lejos y refinarla cuando ya existe un solapamiento aproximado.

![Esquema de correspondencias, consenso RANSAC global y refinamiento ICP local](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/04-descriptores-y-registro-de-nubes/2_RANSAC_ICP.svg)

#### Inicialización global con RANSAC

El registro global basado en FPFH parte de las correspondencias candidatas del [subapartado 4.1](#4-1-caracteristicas-locales-y-correspondencias-3d). RANSAC selecciona grupos pequeños de pares, estima una transformación y comprueba si otros pares son compatibles. En Open3D se pueden descartar hipótesis mediante chequeos de longitud de aristas y de distancia tras aplicar la pose. La hipótesis se valida con el conjunto de datos y se conserva la de mayor apoyo. En el ejemplo se fija un máximo de 10 000 iteraciones y `confidence=1.0`, valor que evita la parada temprana por confianza. Más iteraciones y chequeos no garantizan la pose correcta si los descriptores no distinguen la geometría, el solapamiento es insuficiente o la escena tiene simetrías.

#### Refinamiento local con ICP

ICP (*Iterative Closest Point*) alterna dos operaciones: busca correspondencias geométricas bajo la transformación actual y actualiza la pose para reducir un residuo. Necesita una inicialización suficientemente cercana: no suele resolver por sí mismo una rotación o traslación grande, y puede converger a otra alineación compatible con la geometría local.

| Variante | Residuo que minimiza | Cuándo resulta útil | Dependencia importante |
|---|---|---|---|
| Point-to-point | Distancia euclídea entre cada par de puntos asociados. | Refinamiento geométrico general cuando las asociaciones son razonables. | La calidad y estabilidad de las asociaciones más cercanas. |
| Point-to-plane | Distancia del punto transformado al plano local descrito por la normal destino. | Puede converger deprisa cerca de la solución en superficies con normales útiles. | Normales fiables; en geometría plana puede quedar poco restringido el movimiento tangencial. |

El ejercicio aplica ambos métodos en dos escalas: ICP sobre nubes reducidas con una distancia de correspondencia más amplia y después sobre nubes completas con un umbral más estricto. `ICPConvergenceCriteria` permite limitar iteraciones y declarar convergencia por cambios relativos de fitness y RMSE; llegar al máximo de iteraciones no demuestra que la solución sea correcta.

#### Medir la alineación

`evaluate_registration` evalúa una transformación con una distancia máxima fija. `fitness` resume el soporte de correspondencias dentro de esa tolerancia; `inlier_rmse` mide el error cuadrático medio entre los inliers. Para comparar etapas hay que conservar el mismo umbral de evaluación y revisar también el número de correspondencias y la transformación. Un RMSE igual a cero cuando no hay correspondencias no indica una alineación perfecta: no hay residuos inlier que calcular. Incluso con fitness alto y RMSE bajo, una región pequeña o repetida puede explicar los datos; cuando se conoce la pose verdadera, el error de rotación y traslación aporta una comprobación adicional.

#### Experimento: RANSAC e ICP sobre capturas parciales

Se reproducen las dos nubes sintéticas de 4.1: 884 puntos de origen; 720 identificadores compartidos y 70 distractores en destino. La transformación verdadera, una rotación y traslación conocidas, genera la segunda captura y se reserva para evaluar la pose estimada. El registro no recibe esa transformación. RANSAC trabaja con nubes voxelizadas a 0,03 m; la evaluación de cada etapa usa las nubes completas y umbral fijo de 0,03 m.

| Etapa | Implementación | Fitness | RMSE inlier (m) | Error de pose |
|---|---|---:|---:|---:|
| Etapa | Fitness | RMSE inlier (m) | Error de pose |
|---|---:|---:|---:|
| Pose identidad e ICP desde mala inicialización | 0,000 | 0,00000 | 32,549° / 0,42919 m; cero correspondencias |
| RANSAC global | 0,819 | 0,01730 | 1,730° / 0,05680 m |
| ICP point-to-point fino | 0,867 | 0,01176 | 1,993° / 0,03866 m |
| ICP point-to-plane grueso | 0,840 | 0,00487 | 0,238° / 0,00096 m |
| ICP point-to-plane fino | 0,839 | 0,00458 | 0,016° / 0,00010 m |

Desde la identidad, ICP no encuentra pares dentro del umbral y no logra salir de esa pose. RANSAC encuentra una inicialización global; point-to-point aumenta fitness, pero en esta escena su error de pose no mejora frente a la verdad conocida. Point-to-plane llega más cerca de la pose real y reduce RMSE, mientras su fitness queda algo por debajo del point-to-point: por eso ninguna métrica aislada basta. El RMSE cero de la identidad es el caso límite sin inliers, no un buen resultado. En esta ejecución de Open3D 0.19, los CSV y las transformaciones de Python y C++ coinciden. RANSAC es estocástico y otra ejecución puede elegir una hipótesis distinta incluso con la semilla fijada; los valores de la tabla son el resultado de esta corrida validada, no constantes del algoritmo.

![Comparación visual de la pose inicial, RANSAC y los refinamientos ICP point-to-point y point-to-plane](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/04-descriptores-y-registro-de-nubes/2_Comparativa_Registro_CoarseFine.png)

Los programas [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/04-descriptores-y-registro-de-nubes/2_registrar_nubes_ransac_icp.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/04-descriptores-y-registro-de-nubes/2_registrar_nubes_ransac_icp.cpp) generan PLY por etapa y CSV de métricas y matrices. El [README de ejecución](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/04-descriptores-y-registro-de-nubes/README.md) documenta radios, umbrales, comandos y resultados. Se usan las APIs de Open3D 0.19 para registro global y point-to-point/point-to-plane; no hacen falta datos descargados.

**Colored ICP** combina un residuo geométrico point-to-plane con información fotométrica. Puede restringir deslizamiento tangencial cuando el color entre capturas está bien registrado y es comparable. Sigue siendo un refinamiento local y depende de la calidad del color; se mantiene aquí como extensión conceptual, fuera del experimento geométrico principal. [Tutorial de Colored ICP en Open3D 0.19](https://www.open3d.org/docs/0.19.0/tutorial/pipelines/colored_pointcloud_registration.html)

**Resumen.** RANSAC busca una transformación global apoyada por correspondencias consistentes; ICP refina localmente desde esa pose. Valorar el resultado requiere métricas con umbral común, cantidad de inliers y, si está disponible, error frente a una transformación verdadera.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Esperar que ICP resuelva gran desplazamiento | Buscar inicialización global o pose inicial. |
| Leer RMSE como puntuación absoluta | Revisar fitness, solapamiento y residuos. |
| Invertir fuente/destino | Comprobar a qué marco transforma la matriz. |
| Confiar en visualización sola | Medir y revisar correspondencias/validez geométrica. |
| Interpretar RMSE cero como ajuste perfecto | Comprobar que existan correspondencias inlier y revisar fitness y recuento. |
| Comparar fitness con umbrales distintos | Evaluar todas las etapas con la misma distancia de correspondencia. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Validación del registro](#5-2-validacion-y-diagnostico-del-registro) | Define evidencia complementaria de calidad. |
| [Scene understanding](Scene-understanding) | Puede usar geometría registrada para ubicar entidades. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D 0.19: Global Registration](https://www.open3d.org/docs/0.19.0/tutorial/pipelines/global_registration.html) | Correspondencias FPFH, RANSAC, chequeos geométricos y convergencia. |
| [Open3D 0.19: ICP Registration](https://www.open3d.org/docs/0.19.0/tutorial/pipelines/icp_registration.html) | Evaluación, `fitness`, `inlier_rmse`, point-to-point y point-to-plane. |
| [Open3D 0.19: Colored ICP](https://www.open3d.org/docs/0.19.0/tutorial/pipelines/colored_pointcloud_registration.html) | Combina evidencia geométrica y de color en un refinamiento local. |
| [Park, Zhou y Koltun (2017)](https://openaccess.thecvf.com/content_ICCV_2017/papers/Park_Colored_Point_Cloud_ICCV_2017_paper.pdf) | Formulación de registro de nubes coloreadas. |

<a id="5-reconstruccion-y-evaluacion"></a>
## 5. Reconstrucción y evaluación

El registro permite fusionar capturas si las transformaciones y el marco global son coherentes. Las superficies y métricas añaden información, pero traen sus propios supuestos.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["5.1 Fusión y superficies"] --> B["5.2 Validación y diagnóstico"]
    click A "#5-1-fusion-de-capturas-y-superficies" "Fusión"
    click B "#5-2-validacion-y-diagnostico-del-registro" "Evaluación"
```

<a id="5-1-fusion-de-capturas-y-superficies"></a>
### 5.1. Fusión de capturas y superficies

Una vez alineada cada captura en un marco común, se pueden acumular sus puntos o integrar medidas en una representación volumétrica. La acumulación conserva ruido y puntos duplicados; el *voxel downsampling* reduce densidad, pero no sustituye al registro. Una malla conecta vértices; una nube no. La reconstrucción de superficie estima una superficie posible a partir de muestras dispersas, pero puede cerrar huecos o introducir artefactos.

#### Registro de varias capturas

Al encadenar registros solo entre capturas consecutivas, pequeños errores de pose se acumulan como **deriva**. El registro multiway representa cada fragmento como un nodo con una pose global; las aristas guardan transformaciones relativas estimadas entre pares que se solapan. Las conexiones entre fragmentos vecinos suelen tener una inicialización más fiable; una revisita puede añadir una arista de cierre de bucle que vuelve a relacionar fragmentos alejados en el tiempo.

La optimización del *pose graph* ajusta conjuntamente las poses para hacer compatibles esas restricciones. Así reparte la inconsistencia acumulada por la cadena, pero no garantiza una solución correcta: una correspondencia falsa de cierre también puede deformar el mapa. Por eso se conserva la incertidumbre de las aristas, se verifican cierres y se examinan las poses antes de fusionar la geometría.

#### De RGB-D a volumen y superficie

Una secuencia RGB-D aporta color y profundidad por píxel. Para integrar sus cuadros, color y profundidad deben estar registrados en el mismo marco y resolución; también hacen falta intrínsecos, escala/unidades de profundidad y una pose por cuadro. Las profundidades válidas se proyectan al espacio y se llevan al marco global con esas poses.

TSDF (*Truncated Signed Distance Function*) acumula observaciones de distancia firmada cerca de las superficies dentro de voxels. La integración ponderada puede reducir ruido entre vistas; no recupera lo que ninguna cámara observó, y una trayectoria/calibración errónea deja superficies dobles o borrosas. El tamaño del voxel controla resolución y coste, mientras que el truncamiento limita qué vecindad de la superficie aporta cada medida.

La conversión de nube a malla exige elegir qué supuestos convienen:

| Método | Idea y condición útil | Límite que conviene vigilar |
|---|---|---|
| Alpha shapes | Controla el nivel de concavidad mediante un parámetro de escala. | Cambios pequeños del parámetro pueden cerrar huecos o separar componentes; la escala debe corresponder a la densidad. |
| Ball pivoting (BPA) | Forma triángulos localmente al hacer pivotar bolas de radios elegidos; necesita normales. | Depende de radios y muestreo; zonas con huecos o densidad desigual pueden quedar abiertas. |
| Poisson | Ajusta una superficie suave a partir del campo de normales; requiere normales coherentes. | Puede extrapolar y generar caras en zonas de poca evidencia; inspeccionar densidad y recortar regiones poco soportadas. |

Ningún método demuestra que la malla sea la superficie real. La salida depende de cobertura, ruido, normales, escala y parámetro; hay que visualizarla junto a los puntos que la sustentan.

**Resumen.** Fusionar agrega datos en una representación común. Una superficie reconstruida es una estimación con supuestos, no observación directa.

![Capturas en marcos distintos y comunes, acumulación de puntos y malla BPA](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/05-reconstruccion-y-evaluacion/3_Comparativa_Fusion_Superficie.png)

*La comparación usa azul para la captura A, naranja para la captura B y verde para los triángulos BPA. Al llevar B al marco de A las capturas se superponen; la acumulación mantiene ambas muestras y la malla añade conectividad estimada. Los puntos fuera del parche principal son distractores de la escena sintética.*

#### 🧪 Ejemplo integrado

Los programas [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/05-reconstruccion-y-evaluacion/3_fusionar_capturas_y_reconstruir_superficie.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/05-reconstruccion-y-evaluacion/3_fusionar_capturas_y_reconstruir_superficie.cpp) aplican una transformación conocida a la segunda captura para centrar el ejemplo en la fusión. Guardan capturas, nube acumulada, reducción por vóxeles, malla BPA y recuentos en CSV. El [README del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/05-reconstruccion-y-evaluacion/README.md) contiene los comandos de ejecución y explica sus parámetros; Python también genera la figura comparativa sin abrir una ventana.

En Open3D 0.19 se acumulan 1.674 puntos (884 de A y 790 de B); el voxel de 0,035 m deja 679. BPA crea una malla con 679 vértices y 1.239 triángulos en esta escena. Los recuentos coinciden en Python y C++; el CSV informa del tamaño de cada representación, no de la exactitud de la superficie. La pose es conocida y sintética, por lo que este ejemplo no evalúa el registro. TSDF permanece como extensión conceptual: no se integra aquí una secuencia RGB-D.

![Esquema de la transformación al marco común, acumulación, reconstrucción BPA y extensión TSDF](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/05-reconstruccion-y-evaluacion/3_Flujo_Fusion_Superficie.svg)

*TSDF sigue una ruta de entrada distinta: integra observaciones RGB-D junto con parámetros intrínsecos y poses para extraer una superficie.*

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Fusionar sin llevar todas las nubes al mismo marco | Aplicar y verificar transformaciones antes de acumular. |
| Interpretar malla como verdad observada | Señalar interpolación, oclusiones y artefactos de reconstrucción. |
| Esperar que TSDF corrija malas poses | Revisar trayectoria y calibración antes de integrar. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Registro](#4-2-registro-global-ransac-e-icp) | Proporciona poses para fusionar vistas. |
| [Scene understanding](Scene-understanding) | Puede incorporar superficies y semántica. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D 0.19: RGB-D Integration](https://www.open3d.org/docs/release/tutorial/pipelines/rgbd_integration.html) | Integración RGB-D en TSDF, resolución de vóxel y extracción de malla. |
| [Open3D 0.19: Multiway Registration](https://www.open3d.org/docs/release/tutorial/pipelines/multiway_registration.html) | Nodos, aristas vecinas/cierres y optimización de pose graph. |
| [Open3D 0.19: Surface Reconstruction](https://www.open3d.org/docs/release/tutorial/geometry/surface_reconstruction.html) | Alpha shapes, ball pivoting, Poisson y sus entradas requeridas. |

<a id="5-2-validacion-y-diagnostico-del-registro"></a>
### 5.2. Validación y diagnóstico del registro

La inspección visual detecta fallos evidentes, pero no basta para comparar métodos. `evaluate_registration` cuenta las correspondencias cuyo vecino más cercano queda dentro del umbral y calcula el RMSE sobre ellas. El *fitness* es direccional: se interpreta respecto a la nube fuente de esa evaluación. Invertir origen y destino permite medir cobertura en el otro sentido. La función de distancias de nube también es direccional: para cada punto fuente devuelve su distancia al punto destino más cercano. El RMSE y la cobertura dependen del umbral, densidad, marco y solapamiento.

La distancia punto-superficie requiere una superficie de referencia. En los ejemplos de este tema no se trata la malla estimada de [5.1](#5-1-fusion-de-capturas-y-superficies) como verdad geométrica; se usan residuos punto a punto al vecino más cercano. Si existe *ground truth*, el error de pose se informa por separado del residuo geométrico: son comprobaciones distintas.

La evaluación debe declarar qué nube se transforma, umbral, resolución, unidades y si hubo filtrado. Un resultado puede tener error bajo en una región pequeña pero dejar gran parte sin alinear. Inspecciona residuos espacialmente: errores concentrados en bordes, superficies planas o zonas lejanas cuentan historias distintas.

**Resumen.** Ninguna métrica única resume alineamiento. Combina cobertura, residuos, solapamiento, visualización y una referencia si existe.

![Mapas de residuos para la alineación correcta, una inicialización incorrecta y un solapamiento limitado](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/05-reconstruccion-y-evaluacion/4_Comparativa_Diagnostico_Registro.png)

*El color muestra el residuo origen→destino con umbral τ = 0,030 m: verde hasta τ/2, amarillo hasta τ y rojo por encima. La figura muestra el sentido de ida; las métricas también se calculan invirtiendo las nubes.*

#### 🧪 Ejemplo integrado

Los programas [Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/05-reconstruccion-y-evaluacion/4_diagnosticar_registro_y_residuos.py) y [C++17](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/05-reconstruccion-y-evaluacion/4_diagnosticar_registro_y_residuos.cpp) reutilizan la escena sintética de 4.1/4.2 y comparan tres casos controlados. Evalúan los umbrales de 0,015, 0,030 y 0,060 m en ambos sentidos, guardan métricas y distancias por punto en CSV y escriben nubes coloreadas en PLY. El [README del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/nubes-de-puntos-con-open3d/ejercicios/05-reconstruccion-y-evaluacion/README.md) contiene los comandos y define los casos.

Con τ = 0,030 m, la alineación correcta obtiene cobertura origen→destino 0,838 y destino→origen 0,911, con RMSE de 0,00446 m en el primer sentido. La inicialización identidad no tiene correspondencias; el RMSE se informa como no disponible, aunque Open3D devuelva cero. En el caso de solapamiento limitado, los 64 puntos del parche se corresponden todos (cobertura 1,000), pero al invertir la evaluación solo se corresponden 81 de los 790 puntos de la captura completa (0,103). Así, una cobertura direccional alta no implica que ambas capturas cubran la misma escena. Estos números describen la geometría sintética del ejemplo, no un registro real.

![Esquema de residuos al vecino más cercano, umbral y cobertura en los dos sentidos](https://raw.githubusercontent.com/IvanCS-Chenfu/Vision-por-Computador/main/nubes-de-puntos-con-open3d/figuras/05-reconstruccion-y-evaluacion/4_Diagnostico_Residuos_Cobertura.svg)

#### ⚠️ Errores frecuentes

| Síntoma | Causas posibles | Comprobación |
|---|---|---|
| RMSE = 0 y cero correspondencias | No hay inliers; el cero es el valor centinela de la API. | Consultar el número de correspondencias y mostrar RMSE como no disponible. |
| *Fitness* alto en una dirección y bajo al invertirlas | Solapamiento parcial o tamaños/coberturas diferentes. | Calcular ambas direcciones y revisar los mapas de residuos. |
| RMSE crece al aumentar el umbral | Se han admitido pares más alejados. | Comparar umbrales explícitos y mantener uno fijo al comparar casos. |
| Residuos grandes agrupados en bordes o zonas concretas | Oclusión, poco solapamiento, densidad desigual o pose localmente incorrecta. | Localizar el patrón en el mapa y contrastarlo con la escena y la pose. |
| Residuos altos en casi toda la nube | Transformación, unidades o marco inconsistentes. | Confirmar el sentido de la transformación, escala y marco común. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Registro global e ICP](#4-2-registro-global-ransac-e-icp) | Produce métricas a interpretar. |
| [Evaluación de trayectoria ORB-SLAM3](SLAM-visual-con-ORB-SLAM3#4-1-trayectorias-mapas-y-metricas) | Comparte el principio de documentar marco y referencia. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D 0.19: ICP Registration](https://www.open3d.org/docs/0.19.0/tutorial/pipelines/icp_registration.html) | Correspondencias, umbral, *fitness* y RMSE de inliers. |
| [Open3D 0.19: PointCloud API](https://www.open3d.org/docs/0.19.0/python_api/open3d.geometry.PointCloud.html) | Distancia desde cada punto fuente al vecino más cercano del destino. |
| [Open3D 0.19: Registration.cpp](https://github.com/isl-org/Open3D/blob/v0.19.0/cpp/open3d/pipelines/registration/Registration.cpp) | La API devuelve fitness y RMSE iguales a cero cuando el conjunto de correspondencias está vacío. |

<a id="6-trabajo-final"></a>
## 6. Trabajo Final

### Alinear y fusionar dos capturas parciales

Inspeccionar dos nubes de una escena parcialmente compartida; comprobar unidades y marcos; filtrar y voxelizar; estimar normales y FPFH; obtener transformación global con RANSAC; refinar con ICP; y evaluar cobertura y residuos. Integra [representación](#1-representacion-y-operaciones-basicas), [preprocesamiento](#2-limpieza-y-reduccion-de-datos), [geometría local](#3-geometria-local-y-segmentacion) y [registro](#4-descriptores-y-registro).

**Resultado esperado:** nubes alineadas y fusionadas, transformación declarada, parámetros registrados, métricas de evaluación y explicación de limitaciones. La reconstrucción de una superficie será una ampliación si los datos lo permiten.

> **Imagen principal — TODO:** mostrar etapas desde fuente/destino hasta fusión y evaluación; explicará las dependencias.
>
> **Vídeo — TODO:** grabar visualización por etapas, mostrando la mejora y al menos un fallo diagnosticable.
>
> **Código principal — TODO:** desarrollar versiones Python/C++ con dataset y parámetros comunes tras aprobación del usuario.

## 📚 Fuentes del tema

| Fuente | Conceptos respaldados |
|---|---|
| [Open3D Point Cloud](https://www.open3d.org/docs/latest/tutorial/geometry/pointcloud.html) | Representación, muestreo y propiedades geométricas. |
| [Open3D Outlier Removal](https://www.open3d.org/docs/latest/tutorial/geometry/pointcloud_outlier_removal.html) | Filtros de puntos aislados. |
| [Open3D Global Registration](https://www.open3d.org/docs/latest/tutorial/pipelines/global_registration.html) | FPFH y RANSAC global. |
| [Open3D ICP Registration](https://www.open3d.org/docs/latest/tutorial/pipelines/icp_registration.html) | Registro local y métricas. |

---

**Siguiente tema:** [Detección visual con YOLO](Deteccion-visual-con-YOLO).
