<a id="inicio-open3d-3"></a>

# Open3D (3)

> Continuación de la hoja **Open3D**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a Open3D-(2)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(2))
- [🏠 Primera página de Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)

## ➡️ Página siguiente

- [Ir a Open3D-(4)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(4))

---

<a id="indice-3"></a>

## 📑 Índice de esta página

- [4. Registro](#4-registro)
- [4.1. Global](#4-1-global)
- [4.2. ICP](#4-2-icp)
- [4.3. Colored ICP](#4-3-color)
- [5. Multiway](#5-multiway)

---

<a id="4-registro"></a>

# 4. Registro de nubes de puntos

Registrar dos nubes significa estimar la transformación que expresa ambas en un frame común. Es un problema de optimización y asociación; no debe reducirse a “llamar ICP”. Si la inicialización está lejos, primero se necesita una estrategia global o una estimación externa.

La transformación resultante se interpreta con la convención de [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n).

### Bibliografía y enlaces de interés

- [Besl & McKay 1992](https://ieeexplore.ieee.org/document/121791) — Paper clásico de ICP.
- [Chen & Medioni 1992](https://ieeexplore.ieee.org/document/148069) — Point-to-plane para registro.
- [Fast Global Registration](https://vladlen.info/publications/fast-global-registration/) — Registro global robusto.
- [Colored Point Cloud Registration](https://arxiv.org/abs/1612.01960) — Colored ICP.

<a id="4-1-global"></a>

## 4.1. Registro global

Una cadena típica es: voxelizar → normales → FPFH → correspondencias → RANSAC/FGR → transformación inicial. RANSAC puede usar chequeos de distancia de aristas y distancia máxima de correspondencia. El objetivo no es alcanzar precisión final, sino entrar en la cuenca de convergencia de un refinamiento local.

Fitness alto con geometría repetitiva puede ser engañoso. Visualizar inliers y comparar transformaciones con conocimiento del escenario es parte de la validación.

### Implementación mínima con la API

Python:

```python
print("downsample -> normals -> FPFH -> RANSAC/FGR -> ICP")
```

C++:

```cpp
std::cout << "FPFH -> global registration -> ICP\n";
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/07_registro_global)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/07_registro_global/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/07_registro_global/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/07_registro_global/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="4-2-icp"></a>

## 4.2. ICP point-to-point y point-to-plane

ICP alterna correspondencias cercanas y minimización de un error. Point-to-point minimiza distancias euclídeas entre pares; point-to-plane proyecta el error sobre normales del target y suele converger más rápido en superficies densas si las normales son fiables.

ICP es local: una mala inicialización converge a un mínimo incorrecto. El `max_correspondence_distance` actúa como puerta de asociación y debe reducirse al refinar escalas. `fitness` mide proporción de inliers según la definición del registro; `inlier_rmse` mide error de esos inliers. Ninguno por sí solo garantiza pose correcta.

### Implementación mínima con la API

Python:

```python
result=o3d.pipelines.registration.registration_icp(source,target,0.05,T0)
```

C++:

```cpp
auto r=open3d::pipelines::registration::RegistrationICP(*s,*t,0.05,T0,estimation);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/08_icp)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/08_icp/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/08_icp/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/08_icp/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="4-3-color"></a>

## 4.3. Colored ICP

Colored ICP añade consistencia fotométrica a la geometría para resolver mejor deslizamientos sobre superficies con poca estructura geométrica pero textura. Requiere color registrado y condiciones razonables de iluminación/exposición. No corrige una calibración RGB-depth incorrecta.

Una estrategia multi-scale (voxel grande → pequeño) suele ser más robusta que ejecutar una única vez a resolución completa.

### Implementación mínima con la API

Python:

```python
r=o3d.pipelines.registration.registration_colored_icp(s,t,0.05,T0)
```

C++:

```cpp
auto r=open3d::pipelines::registration::RegistrationColoredICP(*s,*t,0.05,T0);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/09_icp_color)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/09_icp_color/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/09_icp_color/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/09_icp_color/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="5-multiway"></a>

# 5. Registro multiway y pose graph

Con más de dos capturas, encadenar transformaciones acumula deriva. Un pose graph representa cada captura/submapa como nodo y registros como restricciones. Las aristas consecutivas suelen considerarse odometría; asociaciones no consecutivas pueden actuar como cierres.

La teoría general de grafos se referencia en [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) y la optimización global se desarrolla en la hoja [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM). Open3D proporciona `PoseGraph` y optimización para fusionar múltiples fragmentos.

### Implementación mínima con la API

Python:

```python
pg=o3d.pipelines.registration.PoseGraph()
```

C++:

```cpp
open3d::pipelines::registration::PoseGraph pg;
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/10_multiway_pose_graph)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/10_multiway_pose_graph/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/10_multiway_pose_graph/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/10_multiway_pose_graph/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.


### Objetivos de ICP

Point-to-point minimiza

```math
E(R,t)=\sum_{(p,q)\in\mathcal C}\|Rp+t-q\|^2.
```

Con correspondencias fijas, la transformación rígida óptima puede obtenerse con SVD. ICP vuelve a calcular correspondencias y repite.

Point-to-plane minimiza

```math
E(R,t)=\sum_{(p,q)\in\mathcal C}\big(n_q^T(Rp+t-q)\big)^2,
```

que penaliza distancia a la superficie local del target. Cerca de la solución suele aprovechar mejor la geometría, pero exige normales coherentes.

### Multi-scale ICP

Una práctica robusta es ejecutar varias resoluciones:

| Escala | Voxel | Distancia de correspondencia | Iteraciones |
|---|---:|---:|---:|
| coarse | grande | grande | moderadas |
| medium | media | media | moderadas |
| fine | pequeña | pequeña | pocas |

En cada nivel se usa la transformación del anterior. La escala coarse amplía la cuenca de convergencia; la fina mejora precisión.

### Información de una arista de pose graph

No todas las restricciones tienen la misma certeza. Open3D puede calcular una matriz de información aproximada a partir de correspondencias. En optimización, una arista con mayor información pesa más. Marcar un loop incierto como si fuera odometría precisa puede deformar todo el mapa.

### Registro global: qué validar

- correspondencias FPFH distribuidas espacialmente;
- escala consistente;
- determinante de la rotación cercano a +1;
- inliers geométricos suficientes;
- fitness/RMSE a una distancia de evaluación independiente;
- visualización desde varias vistas.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Open3D-(4) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(4))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(4))

---

[⬆️ Volver al índice de esta página](#indice-3)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)
