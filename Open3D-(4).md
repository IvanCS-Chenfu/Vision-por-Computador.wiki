<a id="inicio-open3d-4"></a>

# Open3D (4)

> Continuación de la hoja **Open3D**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a Open3D-(3)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D-(3))
- [🏠 Primera página de Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)

---

<a id="indice-4"></a>

## 📑 Índice de esta página

- [6. Superficies](#6-superficies)
- [6.1. Métodos](#6-1-metodos)
- [7. Integración](#7-volumetrica)
- [7.1. TSDF](#7-1-tsdf)
- [7.2. Mallas](#7-2-mallas)
- [7.3. Gazebo](#7-3-gazebo)

---

<a id="6-superficies"></a>

# 6. Reconstrucción de superficies

Una nube muestrea una superficie, pero no contiene explícitamente conectividad. Reconstruir una malla exige supuestos sobre densidad, normales y topología. El método apropiado depende de si los datos son limpios, orientados, densos y si la superficie es cerrada.
### Bibliografía y enlaces de interés

- [Poisson Surface Reconstruction](https://hhoppe.com/poissonrecon.pdf) — Reconstrucción implícita con normales orientadas.
- [Open3D mesh tutorial](https://www.open3d.org/docs/release/tutorial/geometry/mesh.html) — Operaciones y reconstrucción de mallas.
- [Curless & Levoy 1996](https://graphics.stanford.edu/papers/volrange/) — Integración volumétrica de range images.

<a id="6-1-metodos"></a>

## 6.1. Alpha Shapes, Ball Pivoting y Poisson

**Alpha Shapes** depende de una escala $\alpha$ que controla qué simplices se conservan. **Ball Pivoting** imagina una esfera rodando sobre puntos y requiere radios relacionados con el espaciamiento. **Poisson** reconstruye una función implícita a partir de normales orientadas y genera superficies suaves, incluso cerrando huecos.

No existe un ranking universal. Deben compararse fidelidad, cierre de huecos, detalle, número de triángulos y artefactos en zonas sin datos.

### Implementación mínima con la API

Python:

```python
mesh,dens=o3d.geometry.TriangleMesh.create_from_point_cloud_poisson(pc,depth=9)
```

C++:

```cpp
auto [mesh,dens]=open3d::geometry::TriangleMesh::CreateFromPointCloudPoisson(*pc,9);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/11_reconstruccion_superficies)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/11_reconstruccion_superficies/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/11_reconstruccion_superficies/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/11_reconstruccion_superficies/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="7-volumetrica"></a>

# 7. Integración volumétrica, mallas y robótica

Cuando existen múltiples RGB-D con poses, una representación volumétrica puede integrar evidencia antes de extraer superficie. Esto conecta percepción 3D con odometría/SLAM: Open3D necesita poses; SLAM puede proporcionarlas.

<a id="7-1-tsdf"></a>

## 7.1. TSDF

TSDF almacena una distancia firmada truncada a la superficie observada y fusiona medidas de múltiples frames. El truncado limita la banda de actualización y el tamaño de voxel determina resolución y memoria. Integrar con poses erróneas produce superficies dobles o borrosas; una reconstrucción pobre puede ser un síntoma de tracking, no del volumen.

### Implementación mínima con la API

Python:

```python
volume = o3d.pipelines.integration.ScalableTSDFVolume(...)
```

C++:

```cpp
open3d::pipelines::integration::ScalableTSDFVolume volume(...);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/12_integracion_tsdf)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/12_integracion_tsdf/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/12_integracion_tsdf/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/12_integracion_tsdf/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="7-2-mallas"></a>

## 7.2. Mallas, muestreo y ray casting

Después de reconstruir pueden calcularse normales, simplificar triángulos, eliminar componentes y volver a muestrear puntos. Ray casting permite consultar intersecciones, profundidad sintética y visibilidad desde una cámara virtual, útil para validación, simulación y generación de datos.

Las operaciones sobre malla pueden alterar topología; conservar siempre el modelo previo y medir el efecto de simplificación si se usará para colisión o planificación.

### Implementación mínima con la API

Python:

```python
sampled=mesh.sample_points_poisson_disk(5000)
```

C++:

```cpp
auto sampled=mesh->SamplePointsPoissonDisk(5000);
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/13_mesh_raycasting)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/13_mesh_raycasting/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/13_mesh_raycasting/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/13_mesh_raycasting/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.

<a id="7-3-gazebo"></a>

## 7.3. Sensor de profundidad simulado con Gazebo

Un ejemplo final puede abrir un mundo Gazebo con un sensor RGB-D/depth y generar observaciones reproducibles. ROS 2 puede transportar los datos, pero **no se explica** en esta wiki. La documentación se centra en qué ve el sensor: resolución, intrínsecos, rango, ruido, sincronización, conversión a nube y efecto sobre filtros/registro.

Una práctica didáctica útil es comparar: nube ideal → nube con ruido → downsample → outlier removal → normales → registro. El mismo pipeline puede repetirse después con hardware real.

### Implementación mínima con la API

Python:

```python
print("RGB-D simulado -> point cloud -> filtering -> registration")
```

C++:

```cpp
std::cout << "RGB-D -> PointCloud -> filtering -> registration\n";
```



### Código, imagen y vídeo

- [Directorio completo del apartado](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/Open3D/14_pipeline_robotico)
- [Ejemplo Python](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/14_pipeline_robotico/python/main.py)
- [Ejemplo C++](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/Open3D/14_pipeline_robotico/cpp/main.cpp)

> **Resultado visual:** el directorio `assets/14_pipeline_robotico/` está reservado para las imágenes o vídeos definitivos generados por estos ejemplos. Durante esta primera reestructuración se conserva el material antiguo en `legacy/` y los resultados nuevos se producirán de forma reproducible en la fase visual.


### Reconstrucción de superficie: comparación conceptual

| Método | Necesita normales | Tiende a cerrar huecos | Parámetro de escala | Uso típico |
|---|---|---|---|---|
| Alpha Shape | no necesariamente | no | $\alpha$ | forma a partir de muestreo con escala conocida |
| Ball Pivoting | sí | limitado | radios de bola | superficies densas relativamente uniformes |
| Poisson | sí, orientadas | sí | profundidad octree | superficies suaves y completas |

Poisson puede inventar superficie en zonas no observadas. El campo de densidad devuelto permite eliminar regiones soportadas por pocos puntos.

### TSDF: idea matemática

Para un voxel y una observación, se estima una distancia firmada a la superficie a lo largo del rayo y se trunca a $[-\mu,\mu]$. Las observaciones se fusionan con pesos:

```math
D_{new}=\frac{wD+w_iD_i}{w+w_i},
\qquad
w_{new}=w+w_i.
```

La fórmula concreta depende de la implementación, pero la idea es acumular evidencia y promediar ruido. La pose errónea introduce evidencia sistemáticamente desplazada, que ningún promedio puede arreglar.

### De Gazebo a una prueba útil

Un mundo simulado debe permitir variar controladamente:

- ruido de profundidad;
- baseline/resolución/FOV;
- velocidad de movimiento;
- textura e iluminación (para RGB);
- superficies planas o repetitivas;
- objetos a distintas distancias.

Así el ejemplo no es una demo decorativa: se convierte en experimento para explicar cuándo fallan vecinos, normales, ICP o TSDF.

---

## ⬅️ Volver a las páginas anteriores

- [🏠 Volver a Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)

[⬆️ Volver al índice de esta página](#indice-4)
