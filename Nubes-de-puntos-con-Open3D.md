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

  - [4.1. Características locales y correspondencias 3D](#4-1-caracteristicas-locales-y-correspondencias-3d)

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

Una nube no define por sí misma una superficie continua. Dos capturas de la misma pared pueden tener distinta densidad por distancia, ángulo, resolución o reflectividad. Los puntos pueden tener o no orden significativo. Una **malla** agrega caras/conectividad entre vértices; un mapa RGB-D relaciona imagen de color y profundidad por píxel. Estas representaciones no son intercambiables sin conversión y supuestos.

Open3D permite leer, escribir, visualizar, filtrar y transformar geometría. Una nube visualizada puede parecer correcta aunque sus unidades estén mal: una pared de 3 mm y una pared de 3 m pueden aparecer en pantalla si el visor reajusta la cámara. Conviene inspeccionar límites, número de puntos, atributos y escala numérica antes de operar.

**Resumen.** La estructura más básica es una lista de posiciones; atributos, unidades, origen y representación deben documentarse para interpretar el resultado.

> **Imagen principal — TODO:** comparar nube, RGB-D y malla de una escena, destacando atributos y ausencia/presencia de conectividad.
>
> **Vídeo — TODO:** cargar una nube y activar color, normales y ejes; mostrará qué información existe en los datos.
>
> **Código principal — TODO:** ejemplos Python/C++ de lectura, inspección de atributos, caja envolvente, visualización y guardado, con validación de ruta.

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
| [Profundidad estéreo](Vision-2D-y-reconstruccion-geometrica#4-2-disparidad-profundidad-y-nube-inicial) | Una fuente posible de nube de puntos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D: Point Cloud](https://www.open3d.org/docs/latest/tutorial/geometry/pointcloud.html) | Representación, atributos y operaciones de nubes. |
| [Open3D: File IO](https://www.open3d.org/docs/latest/tutorial/geometry/file_io.html) | Lectura y escritura de geometría. |

<a id="1-2-sistemas-de-coordenadas-y-transformaciones"></a>
### 1.2. Sistemas de coordenadas y transformaciones

Una posición numérica solo tiene significado respecto de un marco: cámara, sensor, robot, mapa o mundo. Una transformación rígida conserva distancias y ángulos; combina rotación $R$ y traslación $t$. En coordenadas homogéneas se escribe $T=[R\ t; 0\ 1]$ y un punto se transforma como $p'=Rp+t$.

Si $T_{AB}$ convierte coordenadas de marco B a A y $T_{BC}$ convierte C a B, entonces $T_{AC}=T_{AB}T_{BC}$. El orden importa. La inversa convierte de A a B; no se obtiene cambiando solo el signo de la traslación si hay rotación: $T^{-1}=[R^T,-R^Tt]$.

En Open3D se puede aplicar una transformación a una geometría. Se debe registrar convención de ejes, unidades y dirección de cada transformación, sobre todo al mezclar nubes de diferentes sensores. Una transformación aplicada dos veces puede producir una nube visualmente plausible pero situada en un marco incorrecto.

**Resumen.** Antes de fusionar nubes, expresa todas en el mismo marco y comprueba composición, sentido y unidades.

> **Imagen principal — TODO:** ilustrar marcos de cámara y mundo, ejes y transformación de una nube; mostrará cómo rota y traslada un punto.
>
> **Vídeo — TODO:** aplicar transformación y su inversa a una nube en el visor; comprobará que vuelve a la pose de partida.
>
> **Código principal — TODO:** ejemplos Python/C++ de composición, transformación e inversión, imprimiendo un punto de prueba antes/después.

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
| [Open3D: Transformation](https://www.open3d.org/docs/latest/tutorial/geometry/transformation.html) | Transformaciones geométricas de Open3D. |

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

> **Imagen principal — TODO:** mostrar cuadrícula voxel, puntos originales y representantes con tres tamaños; hará visible el compromiso resolución/coste.
>
> **Vídeo — TODO:** alternar nubes voxelizadas en el mismo visor e indicar recuento y detalles que desaparecen.
>
> **Código principal — TODO:** comparar voxelización Python/C++ con recuento, tamaño y visualización reproducible.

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
| [Open3D: Point Cloud downsampling](https://www.open3d.org/docs/latest/tutorial/geometry/pointcloud.html) | Voxel downsampling y otros métodos de muestreo. |

<a id="2-2-filtros-de-ruido-y-outliers"></a>
### 2.2. Filtros de ruido y outliers

Un outlier es un punto que no concuerda con vecindarios o límites esperados; puede ser ruido, reflejo, medición ambigua o un objeto pequeño real. El filtro estadístico examina distancias medias a vecinos y retira puntos con distancias atípicas. El filtro de radio conserva puntos que tienen suficientes vecinos dentro de una esfera. Un recorte espacial elimina fuera de una región de interés sin usar estadística local.

Los filtros asumen distribuciones distintas. Un filtro de radio puede eliminar una superficie lejana legítima porque allí la nube es menos densa. El estadístico puede confundir bordes finos con ruido. Por eso se comparan la nube antes/después y los puntos rechazados. El preprocesamiento debe preservar lo que la tarea necesita, no producir una nube visualmente lisa a cualquier precio.

**Resumen.** El rechazo de puntos aislados es una decisión basada en supuestos de densidad y ruido; evalúa qué geometría se descarta.

> **Imagen principal — TODO:** representar vecindarios, puntos aislados y puntos válidos a distintas distancias; comparará filtro de radio y estadístico.
>
> **Vídeo — TODO:** activar/desactivar filtros sobre una nube desigual en densidad, destacando estructuras finas que podrían borrarse.
>
> **Código principal — TODO:** implementar comparación Python/C++ de filtros con visualización de puntos eliminados y parámetros documentados.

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
| [Open3D: Point Cloud Outlier Removal](https://www.open3d.org/docs/latest/tutorial/geometry/pointcloud_outlier_removal.html) | Filtros estadístico y de radio. |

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

El vecindario puede seleccionarse con radio físico o cantidad fija de vecinos. Radio pequeño conserva esquinas pero amplifica ruido; radio grande suaviza la normal y puede mezclar superficies diferentes. La normal tiene dos sentidos posibles; orientarla de manera coherente exige una referencia, como posición del sensor o propagación entre vecinos.

Las normales apoyan descriptores locales y estimadores punto-a-plano. Una normal errónea contamina ambas etapas. Después de filtrar o transformar la nube, revisa si las normales siguen siendo válidas y están expresadas en el mismo marco.

**Resumen.** Estimar una normal implica escoger escala, vecindario y orientación; no es una propiedad exacta derivada de un único punto.

> **Imagen principal — TODO:** dibujar vecindario de puntos, plano ajustado, normal y dos radios distintos; explicará escala local.
>
> **Vídeo — TODO:** variar el radio de búsqueda y visualizar orientaciones, señalando mezcla de superficies y ruido.
>
> **Código principal — TODO:** estimar normales en Python/C++ con radio configurable y visualización por color/orientación.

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
| [FPFH](#4-1-caracteristicas-locales-y-correspondencias-3d) | Usa geometría local y normales para describir puntos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D: Point Cloud](https://www.open3d.org/docs/latest/tutorial/geometry/pointcloud.html) | Estimación de normales y parámetros de vecindario. |

<a id="3-2-ajuste-de-modelos-y-ransac"></a>
### 3.2. Ajuste de modelos y RANSAC

El ajuste de un plano busca parámetros de una superficie que minimicen la distancia de puntos. Los mínimos cuadrados son sensibles a outliers: unos pocos puntos alejados pueden inclinar el plano. RANSAC (Random Sample Consensus) toma muestras pequeñas, construye hipótesis, cuenta **inliers** dentro de una distancia umbral y conserva/refina la hipótesis con mayor consenso.

La probabilidad de hallar una muestra libre de outliers depende de la proporción de inliers, el tamaño mínimo de muestra y el número de iteraciones. El umbral debe concordar con unidades y ruido. Si es demasiado estrecho, puntos válidos quedan fuera; si es amplio, diferentes superficies se mezclan.

Separar un plano dominante puede ayudar a encontrar suelo o mesa, pero no identifica semánticamente esas superficies. Además, RANSAC para ajustar un plano no es lo mismo que RANSAC para registro: el primero consensúa parámetros de un modelo sobre puntos; el segundo consensúa correspondencias entre dos nubes.

**Resumen.** RANSAC busca un modelo que explique un subconjunto consistente, no una garantía de que el modelo sea el correcto para la tarea.

> **Imagen principal — TODO:** animar selección de muestras, plano candidato, inliers y outliers; mostrará cómo resiste observaciones erróneas.
>
> **Vídeo — TODO:** variar umbral e iteraciones en una escena con plano y objetos, observando cambios del consenso.
>
> **Código principal — TODO:** segmentar un plano con RANSAC en Python/C++ y visualizar consenso, parámetros y limitaciones.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Creer que RANSAC siempre encuentra la verdad | Revisar modelo, consenso y geometría degenerada. |
| Elegir distancia sin considerar unidad | Ajustar umbral al ruido y escala de la nube. |
| Confundir segmentación de plano con registro | Distinguir modelo de superficie y pares de correspondencias. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Matching robusto 2D](Vision-2D-y-reconstruccion-geometrica#3-2-matching-y-verificacion-geometrica) | Comparte consenso robusto, pero usa otro modelo y observaciones. |
| [Registro global](#4-2-registro-global-ransac-e-icp) | Usa RANSAC sobre correspondencias de dos nubes. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D: Point Cloud](https://www.open3d.org/docs/latest/tutorial/geometry/pointcloud.html) | Segmentación de plano mediante `segment_plane`. |

<a id="4-descriptores-y-registro"></a>
## 4. Descriptores y registro

El registro estima una transformación que alinea nube fuente y nube destino. Un método global obtiene una inicialización sin pose cercana; ICP refina localmente esa inicialización.

### 🧠 Grafo del apartado

```mermaid
flowchart LR
    A["4.1 Descriptores y correspondencias"] --> B["4.2 RANSAC global e ICP"]
    click A "#4-1-caracteristicas-locales-y-correspondencias-3d" "Descriptores"
    click B "#4-2-registro-global-ransac-e-icp" "Registro"
```

<a id="4-1-caracteristicas-locales-y-correspondencias-3d"></a>
### 4.1. Características locales y correspondencias 3D

FPFH (Fast Point Feature Histograms) resume relaciones geométricas en un vecindario usando posiciones y normales. Cada descriptor es un vector asociado a un punto; buscar vecinos cercanos entre descriptores de dos nubes produce correspondencias candidatas. La calidad depende de normales, escala, ruido, densidad y solapamiento.

Una correspondencia de descriptor no garantiza que los puntos representen la misma zona. Simetría, superficies lisas y poco solapamiento generan ambigüedad. Se aplican filtros de distancia, pruebas de consistencia geométrica y estimadores robustos. Voxel, radio de normales y radio FPFH deben elegirse como una escala coherente, no como constantes independientes sin unidades.

**Resumen.** Los descriptores convierten geometría local en una representación comparable; las correspondencias requieren verificación antes de estimar una pose.

> **Imagen principal — TODO:** ilustrar superficie, vecindario, normal, histograma FPFH y match candidato; conectará datos 3D con vector de características.
>
> **Vídeo — TODO:** inspeccionar matches candidatos en nubes con solapamiento alto y bajo, mostrando ambiguos.
>
> **Código principal — TODO:** calcular normales/FPFH y correspondencias en Python/C++, con radios dependientes del voxel.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar FPFH sin normales válidas | Comprobar orientación y escala de normales. |
| Tomar todo match descriptivo como verdadero | Estimar modelo robusto y revisar consenso. |
| Ignorar solapamiento | Identificar regiones compartidas y descartar pares sin evidencia suficiente. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Normales](#3-1-vecindarios-y-normales) | Entrada geométrica de descriptores locales. |
| [RANSAC e ICP](#4-2-registro-global-ransac-e-icp) | Usa correspondencias para inicializar el alineamiento. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D: Global Registration](https://www.open3d.org/docs/latest/tutorial/pipelines/global_registration.html) | Preprocesamiento, normales, FPFH y registro global. |

<a id="4-2-registro-global-ransac-e-icp"></a>
### 4.2. Registro global, RANSAC e ICP

Dada una nube fuente $P$ y destino $Q$, el registro busca $R,t$ que minimicen discrepancia entre puntos emparejados. RANSAC global toma pares candidatos, estima transformaciones rígidas y comprueba su consistencia. Open3D combina características FPFH con pruebas de distancia y longitud de aristas para descartar correspondencias incompatibles.

ICP (Iterative Closest Point) alterna asociación de vecinos cercanos y actualización de transformación. Es **local**: necesita una inicialización razonable y puede converger a un mínimo incorrecto en geometrías repetidas, poca superposición o gran desplazamiento. Point-to-point minimiza distancias entre puntos; point-to-plane usa normales destino y suele comportarse mejor cerca de la solución en superficies apropiadas.

La secuencia típica es reducir nubes, estimar normales/descriptores, obtener una inicialización global y refinar con ICP a resoluciones sucesivamente menores. La transformación resultante lleva fuente al marco destino (revisar convención de API). Un RMSE bajo puede ocultar poco solapamiento; analizar fitness, error, correspondencias y visualización juntos.

```python
resultado = o3d.pipelines.registration.registration_icp(fuente, destino, umbral, inicial)
```

La firma exacta y parámetros pueden variar con interfaz/versiones; este ejemplo es orientativo y no se debe presentar como validado en un entorno concreto.

**Resumen.** RANSAC aporta una inicialización global robusta; ICP refina si la inicialización, geometría y solapamiento permiten converger.

> **Imagen principal — TODO:** mostrar nubes fuente/destino antes, tras RANSAC y tras ICP, con regiones solapadas; distinguirá alineamiento aparente de refinamiento.
>
> **Vídeo — TODO:** visualizar progresión coarse-to-fine y comparar un buen inicio con otro que cae en mínimo local.
>
> **Código principal — TODO:** preparar registro Python/C++ con transformaciones, métricas y visualización por etapa; validar APIs/versiones al implementar.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Esperar que ICP resuelva gran desplazamiento | Buscar inicialización global o pose inicial. |
| Leer RMSE como puntuación absoluta | Revisar fitness, solapamiento y residuos. |
| Invertir fuente/destino | Comprobar a qué marco transforma la matriz. |
| Confiar en visualización sola | Medir y revisar correspondencias/validez geométrica. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Validación del registro](#5-2-validacion-y-diagnostico-del-registro) | Define evidencia complementaria de calidad. |
| [Scene understanding](Scene-understanding) | Puede usar geometría registrada para ubicar entidades. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D: Global Registration](https://www.open3d.org/docs/latest/tutorial/pipelines/global_registration.html) | FPFH y RANSAC para alineación global. |
| [Open3D: ICP Registration](https://www.open3d.org/docs/latest/tutorial/pipelines/icp_registration.html) | Refinamiento ICP, point-to-point y point-to-plane. |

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

Una vez alineada cada captura en un marco común, se pueden concatenar puntos o integrar medidas en una representación volumétrica. La concatenación conserva ruido y puntos duplicados; la fusión puede requerir voxelización, color consistente y poses confiables. Una malla conecta vértices; una nube no. La reconstrucción de superficie estima una superficie posible a partir de muestras dispersas, pero puede cerrar huecos o introducir artefactos.

TSDF (Truncated Signed Distance Function) integra profundidades en una rejilla truncada y facilita reconstrucción RGB-D densa. Necesita poses y escala; errores de trayectoria producen superficies borrosas o dobles. Es una extensión del tema, no una condición para completar el registro de dos capturas.

**Resumen.** Fusionar agrega datos en una representación común. Una superficie reconstruida es una estimación con supuestos, no observación directa.

> **Imagen principal — TODO:** comparar dos capturas alineadas, nube fusionada, malla y volumen TSDF; indicará qué estructura agrega cada representación.
>
> **Vídeo — TODO:** girar una escena fusionada y resaltar duplicados o huecos que quedan por pose incompleta.
>
> **Código principal — TODO:** fusionar dos capturas registradas; explorar superficie/TSDF solo con datos y versión compatibles, en Python/C++.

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
| [Open3D: RGB-D Integration](https://www.open3d.org/docs/latest/tutorial/pipelines/rgbd_integration.html) | Integración RGB-D en TSDF. |
| [Open3D: Surface Reconstruction](https://www.open3d.org/docs/latest/tutorial/geometry/surface_reconstruction.html) | Métodos para producir superficies desde geometría. |

<a id="5-2-validacion-y-diagnostico-del-registro"></a>
### 5.2. Validación y diagnóstico del registro

La inspección visual detecta fallos evidentes, pero no basta para comparar métodos. El **fitness** aproxima proporción de puntos fuente con correspondencia dentro de un umbral; el RMSE resume distancias de esas correspondencias. Ambos dependen del umbral, densidad, marco y solapamiento. Métricas de nube contra referencia pueden incluir distancia Chamfer, Hausdorff o comparación con ground truth si se conoce.

La evaluación debe declarar qué nube se transforma, umbral, resolución, unidades y si hubo filtrado. Un resultado puede tener error bajo en una región pequeña pero dejar gran parte sin alinear. Inspecciona residuos espacialmente: errores concentrados en bordes, superficies planas o zonas lejanas cuentan historias distintas.

**Resumen.** Ninguna métrica única resume alineamiento. Combina cobertura, residuos, solapamiento, visualización y una referencia si existe.

> **Imagen principal — TODO:** graficar residuos sobre la nube y comparar alineamiento completo con solapamiento parcial; enseñará límites del promedio.
>
> **Vídeo — TODO:** recorrer síntomas de mala transformación, poco solapamiento y umbral incorrecto, indicando comprobación para cada uno.
>
> **Código principal — TODO:** calcular/representar métricas y residuos Python/C++, con un caso de referencia reproducible.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Comparar RMSE con umbrales distintos | Fijar y documentar umbral/resolución. |
| Confundir fitness alto con alineamiento completo | Revisar cobertura en ambas direcciones y visualmente. |
| Medir nubes en marcos/unidades diferentes | Transformar primero al marco compartido. |

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Registro global e ICP](#4-2-registro-global-ransac-e-icp) | Produce métricas a interpretar. |
| [Evaluación de trayectoria ORB-SLAM3](SLAM-visual-con-ORB-SLAM3#4-1-trayectorias-mapas-y-metricas) | Comparte el principio de documentar marco y referencia. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Open3D: ICP Registration](https://www.open3d.org/docs/latest/tutorial/pipelines/icp_registration.html) | Fitness, RMSE y criterios de convergencia ICP. |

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
