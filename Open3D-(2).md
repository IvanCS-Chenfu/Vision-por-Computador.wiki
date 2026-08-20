<a id="inicio-open3d-2"></a>

# Open3D (2)

> Continuación de la hoja **Open3D**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)
- [🏠 Primera página de Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)

## ➡️ Página siguiente

- [Ir a Open3D-(3)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(3))

---

<a id="indice-2"></a>

## 📑 Índice de esta página

- [3. Geometría local](#3-geometria-local)
- [3.1. KD-tree](#3-1-kdtree)
- [3.2. Normales](#3-2-normales)
- [3.3. Filtrado](#3-3-filtrado)
- [3.4. FPFH](#3-4-fpfh)

---

<a id="3-geometria-local"></a>

# 3. Geometría local, vecindarios y limpieza

Muchos algoritmos 3D dependen de un vecindario definido por radio o por número de vecinos. La escala del vecindario debe relacionarse con densidad de puntos, ruido y tamaño de la estructura física; usar el mismo radio en una nube en milímetros y otra en metros carece de sentido.
### Bibliografía y enlaces de interés

- [Open3D Point Cloud](https://www.open3d.org/docs/release/tutorial/geometry/pointcloud.html) — Downsampling, normales, distancias y clustering.
- [Rusu PhD / PCL features](https://www2.informatik.uni-freiburg.de/~rusu/publications/RusuPhDThesis.pdf) — Fundamentos de features 3D y FPFH.

<a id="3-1-kdtree"></a>

## 3.1. KD-tree y búsquedas de vecinos

Un KD-tree acelera consultas espaciales respecto a una búsqueda exhaustiva. Las estrategias comunes son k-NN, radio e híbrida (radio con máximo de vecinos). k-NN mantiene cantidad pero cambia escala física; radio mantiene escala física pero cambia cantidad. La búsqueda híbrida es un compromiso habitual en Open3D.

Los vecindarios aparecen en normales, descriptores, filtros, correspondencias y reconstrucción. Antes de afinar un algoritmo conviene visualizar o medir cuántos vecinos produce el parámetro elegido.

<a id="3-2-normales"></a>

## 3.2. Estimación y orientación de normales

Una normal local se estima ajustando un plano al vecindario, típicamente mediante PCA de su covarianza. El autovector asociado al menor autovalor aproxima la dirección normal. El signo es ambiguo: $n$ y $-n$ describen el mismo plano, por lo que muchas aplicaciones requieren orientar normales consistentemente.

Point-to-plane ICP y Poisson dependen especialmente de normales fiables. Un radio demasiado pequeño sigue el ruido; uno demasiado grande mezcla superficies distintas.

### Implementación mínima con la API

Python:

```python
pc.estimate_normals(o3d.geometry.KDTreeSearchParamHybrid(radius=0.05,max_nn=30))
```

C++:

```cpp
pc->EstimateNormals(open3d::geometry::KDTreeSearchParamHybrid(0.05,30));
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/04_vecindarios_normales)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/04_vecindarios_normales/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/04_vecindarios_normales/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/04_vecindarios_normales/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="3-3-filtrado"></a>

## 3.3. Submuestreo y eliminación de outliers

Voxel downsampling agrupa puntos en celdas y produce densidad más uniforme, reduce coste y define una escala de trabajo. Statistical outlier removal compara distancias a vecinos con la distribución global; radius outlier removal exige un número mínimo de vecinos dentro de un radio.

Filtrar no debe esconder errores de adquisición. Registrar siempre conteos antes/después y comprobar que no se eliminan geometrías finas relevantes.

### Implementación mínima con la API

Python:

```python
down=pc.voxel_down_sample(0.02)
clean,_=down.remove_statistical_outlier(30,2.0)
```

C++:

```cpp
auto down=pc->VoxelDownSample(0.02);
auto [clean,idx]=down->RemoveStatisticalOutliers(30,2.0);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/05_muestreo_outliers)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/05_muestreo_outliers/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/05_muestreo_outliers/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/05_muestreo_outliers/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="3-4-fpfh"></a>

## 3.4. FPFH: descriptor geométrico local

FPFH resume relaciones angulares entre normales dentro de un vecindario y permite comparar geometría local sin conocer todavía la pose entre nubes. Suele calcularse sobre nubes voxelizadas con normales estimadas a una escala menor y FPFH a un radio mayor.

El descriptor no garantiza unicidad: superficies repetitivas o planas producen asociaciones ambiguas. Por eso se combina con RANSAC/FGR y validadores geométricos antes de ICP.

### Implementación mínima con la API

Python:

```python
fpfh=o3d.pipelines.registration.compute_fpfh_feature(pc,search)
```

C++:

```cpp
auto fpfh=open3d::pipelines::registration::ComputeFPFHFeature(*pc,search);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/06_features_fpfh)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/06_features_fpfh/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/06_features_fpfh/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/06_features_fpfh/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.


### PCA local para normales

Dado un vecindario $\{p_i\}$ y centroide $\bar p$, se construye

```math
C=\frac{1}{N}\sum_i(p_i-\bar p)(p_i-\bar p)^T.
```

El autovector de menor autovalor aproxima la normal: es la dirección con menor dispersión. Los autovalores también informan de planitud/linealidad local y pueden usarse para detectar regiones degeneradas.

### Voxel grid como cambio de resolución

Voxelizar no es solo “hacer la nube más pequeña”: define una escala geométrica. Por eso una estrategia multi-scale puede expresar todos los radios como múltiplos del voxel:

```text
voxel = v
normal_radius ≈ 2v
feature_radius ≈ 5v
ICP coarse threshold ≈ 1.5–3v
```

Estos son órdenes de magnitud didácticos, no reglas universales. Deben adaptarse a densidad y ruido.

### Statistical vs radius outlier removal

- **Statistical:** detecta puntos cuyas distancias medias a vecinos son anómalas respecto a la distribución global. Puede comportarse mal si la densidad varía mucho por distancia al sensor.
- **Radius:** exige soporte local mínimo. Es interpretable físicamente, pero necesita un radio coherente con densidad.

### FPFH paso a paso

1. Estimar normales.
2. Para cada par punto–vecino construir un frame local.
3. Calcular relaciones angulares (PFH simplificado).
4. Agregar histogramas de vecinos ponderados para obtener FPFH.
5. Buscar vecinos en espacio de descriptor.
6. No aceptar esas asociaciones aún: verificarlas geométricamente.

El descriptor depende fuertemente de normales y radio; si la nube está mal escalada, FPFH también lo estará.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Open3D-(3) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(3))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(3))

---

[⬆️ Volver al índice de esta página](#indice-2)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)
