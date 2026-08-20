<a id="inicio-orb-slam3-5"></a>

# ORB-SLAM3 (5)

> Continuación de la hoja **ORB-SLAM3**. Esta página desarrolla una parte del temario manteniendo la numeración conceptual.

## ⬅️ Páginas anteriores

- [Volver a ORB-SLAM3-(4)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(4))
- [🏠 Primera página de ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)

---

<a id="indice-5"></a>

## 📑 Índice de esta página

- [13. Configuración](#13-config)
- [14. Build/datasets](#14-build)
- [15. Walkthrough](#15-walkthrough)
- [16. Extender](#16-extender)

---

<a id="13-config"></a>

# 13. Configuración, cámaras y vocabulario

Los YAML de `Examples/` codifican modelo de cámara, intrínsecos, distorsión, transformación cámara–IMU, frecuencia y parámetros ORB. Una configuración no debe copiarse entre sensores solo porque el ejecutable arranque.

La forma correcta de estudiar un YAML es relacionar cada parámetro con dónde se lee y qué ecuación/objeto afecta. El ejemplo local `02_configuracion_yaml` muestra la lectura con `cv::FileStorage` sin pretender sustituir el parser real de ORB-SLAM3.

### Implementación didáctica en C++

```cpp
cv::FileStorage fs(argv[1], cv::FileStorage::READ);
double fx = (double)fs["Camera1.fx"];
```



### Código, imagen y vídeo

- [Directorio del ejemplo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/ORB-SLAM3/examples/02_configuracion_yaml)

ORB-SLAM3 se estudia en C++ y el código de terceros **no se copia** dentro de este repositorio. Cuando se comenta una clase real se enlaza al repositorio oficial fijado en la revisión `4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4`.

<a id="14-build"></a>

# 14. Compilación, Ubuntu 24.04 y datasets

El README oficial fue probado originalmente en distribuciones más antiguas, por lo que en Ubuntu 24.04 conviene distinguir **código canónico** de **adaptaciones de compilación**. La fuente del algoritmo se mantiene en `4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4`; si son necesarios parches de Pangolin/CMake/OpenCV se documentan aparte.

El repositorio de Bharath es una referencia secundaria útil para Ubuntu 22.04 y OpenCV 4.6, pero la compilación final se validará sobre Ubuntu 24.04 antes de fijar instrucciones definitivas.

### Flujo reproducible

```bash
cd repositorio/ORB-SLAM3
./utils/obtener_orbslam3.sh
# instalar dependencias documentadas
# compilar third_party/ORB_SLAM3 sin modificar la copia documentada salvo parche explícito
```

Para EuRoC:

```bash
./datasets/download_euroc.sh
```

Las ejecuciones deben guardar configuración, secuencia, modalidad y trayectoria. Python puede usarse externamente para evaluación, pero **la explicación de ORB-SLAM3 y sus ejemplos propios es C++**.
### Bibliografía y enlaces de interés

- [ORB-SLAM3 README](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/README.md) — Compilación y ejemplos oficiales.
- [EuRoC](https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets) — Dataset visual-inercial.
- [TUM-VI](https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset) — Dataset fisheye visual-inercial.

<a id="15-walkthrough"></a>

# 15. Recorrido recomendado por el código fuente

En lugar de leer `src/` alfabéticamente, conviene seguir el flujo de una imagen:

1. **`System::Track*`** — entrada pública y validación de modalidad.
2. **`Tracking::GrabImage*`** — construcción del Frame.
3. **`Tracking::Track`** — máquina de estados.
4. **ORBextractor / Frame** — features y estructuras de búsqueda.
5. **Tracking local / Optimizer** — pose y outliers.
6. **`NeedNewKeyFrame` / `CreateNewKeyFrame`** — decisión de mapa.
7. **LocalMapping** — puntos, culling y Local BA.
8. **KeyFrameDatabase / LoopClosing** — reconocimiento y loops.
9. **Atlas/Map** — persistencia y multi-map.
10. **IMU** — repetir el recorrido activando una modalidad inertial.

Para cada función anotar entradas, salidas, objetos compartidos y frame de referencia. Los enlaces se fijan al commit documentado para que los números de línea no cambien inesperadamente.

[Explorar `src/` en la revisión fijada](https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src)

<a id="16-extender"></a>

# 16. Extender, depurar y evaluar ORB-SLAM3

Modificar un SLAM grande exige aislar hipótesis. Antes de sustituir un algoritmo, crear una baseline reproducible y medir tracking, ATE/RPE, tiempo por thread y número de keyframes/MapPoints.

### Estrategia recomendada

- reproducir un ejemplo oficial sin cambios;
- fijar dataset y YAML;
- instrumentar sin cambiar comportamiento;
- cambiar una sola decisión;
- comparar métricas y logs;
- revisar efectos secundarios en LocalMapping/LoopClosing;
- mantener el parche separado del checkout canónico.

El ejemplo local [trayectorias](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/ORB-SLAM3/examples/03_trayectorias) muestra un lector mínimo de formato TUM. Para evaluación completa se puede usar `evo`; Python es una herramienta de análisis externa, no una reimplementación de ORB-SLAM3.

### Conexiones finales

- Teoría general: [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM)
- ORB y matching: [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV-(4)#5-4-orb)
- Geometría 3D: [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)
- Poses: [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n)
- Grafos: [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos)


### Reproducibilidad de la compilación

La revisión oficial se mantiene inmutable y cualquier adaptación moderna debe registrarse como parche separado. Un buen experimento conserva:

```text
ORB-SLAM3 commit
patch commit/hash
Ubuntu version
compiler version
CMake version
OpenCV version
Pangolin version
Eigen version
dataset + sequence
YAML checksum
```

Así se puede distinguir un cambio algorítmico de un cambio de dependencia.

### Leer YAML con significado físico

Agrupar parámetros por función:

- **camera model:** intrínsecos/distorsión/resolución;
- **stereo/RGB-D:** baseline o factor depth;
- **IMU:** ruido, random walk, frecuencia, extrínsecos;
- **ORB:** features, niveles, scale factor y thresholds FAST;
- **viewer:** solo visualización, no percepción.

No ajustar parámetros ORB para compensar intrínsecos incorrectos.

### Estrategia para estudiar una clase nueva

1. Abrir header: estado y contratos públicos.
2. Identificar quién construye la clase.
3. Buscar todas las llamadas a la función objetivo.
4. Dibujar objetos que lee/escribe.
5. Anotar locks.
6. Relacionar cada residual/criterio con teoría SLAM.
7. Crear un log o ejemplo mínimo antes de modificar.

### Prácticas futuras sugeridas

- visualizar la distribución real de `ORBextractor` y compararla con `cv::ORB`;
- inspeccionar candidatos de `KeyFrameDatabase` antes de verificación;
- registrar número de inliers tras cada fase de Tracking;
- representar covisibility y essential graph;
- comparar monocular/stereo en EuRoC;
- perturbar timestamps IMU para observar degradación controlada;
- simular pérdida de tracking y estudiar creación/merge de mapas.

Estas prácticas deben añadirse como programas C++ o herramientas de instrumentación sin copiar innecesariamente el proyecto oficial dentro de este repositorio.

---

## ⬅️ Volver a las páginas anteriores

- [🏠 Volver a ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)

[⬆️ Volver al índice de esta página](#indice-5)
