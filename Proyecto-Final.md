<a id="inicio"></a>

# Proyecto Final — Percepción visual y reconstrucción 3D

> Proyecto integrador diseñado para conectar adquisición, calibración, características, geometría multivista, reconstrucción 3D, Open3D y SLAM dentro de un pipeline reproducible. Las partes aún no implementadas se marcan explícitamente como TODO.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | Proyecto Final — Percepción visual y reconstrucción 3D |
| Nivel | Avanzado |
| Requisitos | Hojas principales de la wiki |
| Herramientas | OpenCV · Open3D · C++ / Python · SLAM |
| Repositorio práctico | [Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) |
| Aplicaciones | Percepción, procesamiento visual, geometría y robótica según el contenido de la hoja |

---

## 🧭 Antes de leer esta página

Para aprovechar la hoja conviene tener presentes los conceptos relacionados que ya están desarrollados en el ecosistema. La teoría transversal se enlaza en lugar de duplicarse.

- [Reconstrucción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-reconstruccion)
- [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D)
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — cuando aparezcan cambios de sistema de referencia, poses u homografías.

---

<a id="indice"></a>

## 📑 Índice

- [1. Problema y objetivo del sistema](#1-problema-y-objetivo-del-sistema)
  - [1.1. Objetivo técnico](#1-1-objetivo-tecnico)
  - [1.2. Criterios de éxito](#1-2-criterios-de-exito)
- [2. Conocimientos integrados](#2-conocimientos-integrados)
  - [2.1. Visión 2D y geometría de cámara](#2-1-vision-2d-y-geometria-de-camara)
  - [2.2. Geometría 3D](#2-2-geometria-3d)
  - [2.3. Localización y mapeado](#2-3-localizacion-y-mapeado)
- [3. Arquitectura prevista](#3-arquitectura-prevista)
  - [3.1. Adquisición y calibración](#3-1-adquisicion-y-calibracion)
  - [3.2. Frontend visual](#3-2-frontend-visual)
  - [3.3. Geometría y reconstrucción](#3-3-geometria-y-reconstruccion)
  - [3.4. Registro y mapa](#3-4-registro-y-mapa)
  - [3.5. Extensión a SLAM](#3-5-extension-a-slam)
- [4. Implementación y repositorio](#4-implementacion-y-repositorio)
  - [4.1. Estructura prevista](#4-1-estructura-prevista)
  - [4.2. Código principal](#4-2-codigo-principal)
  - [4.3. Datos y configuración](#4-3-datos-y-configuracion)
- [5. Pruebas y evaluación](#5-pruebas-y-evaluacion)
  - [5.1. Pruebas de calibración](#5-1-pruebas-de-calibracion)
  - [5.2. Pruebas de correspondencias y geometría](#5-2-pruebas-de-correspondencias-y-geometria)
  - [5.3. Pruebas 3D](#5-3-pruebas-3d)
  - [5.4. Pruebas de trayectoria](#5-4-pruebas-de-trayectoria)
- [6. Resultados y recursos visuales](#6-resultados-y-recursos-visuales)
  - [6.1. Imagen principal](#6-1-imagen-principal)
  - [6.2. Vídeo principal](#6-2-video-principal)
  - [6.3. Informe de resultados](#6-3-informe-de-resultados)
- [7. Integración con otras disciplinas](#7-integracion-con-otras-disciplinas)
  - [7.1. Gazebo](#7-1-gazebo)
  - [7.2. ROS 2](#7-2-ros-2)
  - [7.3. Métodos Matemáticos](#7-3-metodos-matematicos)
- [8. Fases de desarrollo](#8-fases-de-desarrollo)
  - [8.1. Fase 1 — Dataset y calibración](#8-1-fase-1-dataset-y-calibracion)
  - [8.2. Fase 2 — Frontend y geometría](#8-2-fase-2-frontend-y-geometria)
  - [8.3. Fase 3 — Open3D](#8-3-fase-3-open3d)
  - [8.4. Fase 4 — SLAM / ORB-SLAM3](#8-4-fase-4-slam-orb-slam3)
  - [8.5. Fase 5 — Evaluación y documentación](#8-5-fase-5-evaluacion-y-documentacion)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    ROOT["Proyecto Final — Percepción visual y reconstrucción 3D"]
    ROOT --> S1["1. Problema y objetivo del sistema"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#1-problema-y-objetivo-del-sistema" "Ir a 1. Problema y objetivo del sistema"
    ROOT --> S2["2. Conocimientos integrados"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#2-conocimientos-integrados" "Ir a 2. Conocimientos integrados"
    ROOT --> S3["3. Arquitectura prevista"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#3-arquitectura-prevista" "Ir a 3. Arquitectura prevista"
    ROOT --> S4["4. Implementación y repositorio"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#4-implementacion-y-repositorio" "Ir a 4. Implementación y repositorio"
    ROOT --> S5["5. Pruebas y evaluación"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#5-pruebas-y-evaluacion" "Ir a 5. Pruebas y evaluación"
    ROOT --> S6["6. Resultados y recursos visuales"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#6-resultados-y-recursos-visuales" "Ir a 6. Resultados y recursos visuales"
    ROOT --> S7["7. Integración con otras disciplinas"]
    click S7 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#7-integracion-con-otras-disciplinas" "Ir a 7. Integración con otras disciplinas"
    ROOT --> S8["8. Fases de desarrollo"]
    click S8 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#8-fases-de-desarrollo" "Ir a 8. Fases de desarrollo"
```

---
<a id="1-problema-y-objetivo-del-sistema"></a>

# 1. Problema y objetivo del sistema

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para calibración y geometría multivista.
- [Open3D pipelines](https://www.open3d.org/docs/latest/tutorial/pipelines/index.html) — Referencia oficial para registro, odometría e integración 3D.
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema de referencia para la fase de SLAM.
- [Gazebo Harmonic — Sensors](https://gazebosim.org/docs/harmonic/sensors/) — Referencia para una futura fuente de sensores simulados reproducible.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Problema y objetivo del sistema"]
    A --> S1["1.1. Objetivo técnico"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#1-1-objetivo-tecnico" "Ir a 1.1. Objetivo técnico"
    A --> S2["1.2. Criterios de éxito"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#1-2-criterios-de-exito" "Ir a 1.2. Criterios de éxito"
```


El proyecto final propone construir un **pipeline reproducible de percepción visual y reconstrucción 3D** que reciba datos de cámara, estime geometría útil, genere una representación 3D y permita conectar los resultados con localización y mapeado.

No se fija un robot concreto para no inventar una plataforma que todavía no forme parte del repositorio. El mismo diseño podrá ejecutarse con un dataset real o con sensores simulados cuando estén disponibles.


<a id="1-1-objetivo-tecnico"></a>

## 1.1. Objetivo técnico




El sistema deberá transformar observaciones visuales en resultados verificables: imágenes calibradas, correspondencias, profundidad o triangulación, nube de puntos y, en una fase posterior, una trayectoria o mapa coherente.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.1. Objetivo técnico"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- El sistema deberá transformar observaciones visuales en resultados verificables: imágenes calibradas, correspondencias, profundidad o triangulación, nube de puntos y, en una fase posterior, una trayectoria o mapa cohe…

### ➡️ Siguiente lectura recomendada

Continúa con [1.2. Criterios de éxito](#1-2-criterios-de-exito).

<a id="1-2-criterios-de-exito"></a>

## 1.2. Criterios de éxito

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["1.2. Criterios de éxito"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```





- Cada etapa debe poder ejecutarse y validarse de forma independiente.
- Los parámetros y datos utilizados deben quedar versionados o documentados.
- Los resultados visuales deben ir acompañados de métricas o comprobaciones geométricas.
- Los fallos de calibración, matching o registro deben poder diagnosticarse.


### 📝 Mini resumen

- Este subapartado desarrolla 1.2. Criterios de éxito.


## 📝 Mini resumen del apartado 1

- **1.1. Objetivo técnico**
- **1.2. Criterios de éxito**

<a id="2-conocimientos-integrados"></a>

# 2. Conocimientos integrados

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para calibración y geometría multivista.
- [Open3D pipelines](https://www.open3d.org/docs/latest/tutorial/pipelines/index.html) — Referencia oficial para registro, odometría e integración 3D.
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema de referencia para la fase de SLAM.
- [Gazebo Harmonic — Sensors](https://gazebosim.org/docs/harmonic/sensors/) — Referencia para una futura fuente de sensores simulados reproducible.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. Conocimientos integrados"]
    A --> S1["2.1. Visión 2D y geometría de cámara"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#2-1-vision-2d-y-geometria-de-camara" "Ir a 2.1. Visión 2D y geometría de cámara"
    A --> S2["2.2. Geometría 3D"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#2-2-geometria-3d" "Ir a 2.2. Geometría 3D"
    A --> S3["2.3. Localización y mapeado"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#2-3-localizacion-y-mapeado" "Ir a 2.3. Localización y mapeado"
```


El proyecto reutiliza las hojas existentes en lugar de volver a explicar toda su teoría.


<a id="2-1-vision-2d-y-geometria-de-camara"></a>

## 2.1. Visión 2D y geometría de cámara




Se utilizarán [Formación de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#2-formacion-geometrica), [Calibración de la Cámara](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#3-calibracion-pose), [Detección de Keypoints](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#8-features) y [Reconstrucción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-reconstruccion).


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.1. Visión 2D y geometría de cámara"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Se utilizarán Formación de Imágenes, Calibración de la Cámara, Detección de Keypoints y Reconstrucción 3D.

### ➡️ Siguiente lectura recomendada

Continúa con [2.2. Geometría 3D](#2-2-geometria-3d).

<a id="2-2-geometria-3d"></a>

## 2.2. Geometría 3D




La nube de puntos, su limpieza, registro y representación se desarrollarán con [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D).


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.2. Geometría 3D"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- La nube de puntos, su limpieza, registro y representación se desarrollarán con Open3D.

### ➡️ Siguiente lectura recomendada

Continúa con [2.3. Localización y mapeado](#2-3-localizacion-y-mapeado).

<a id="2-3-localizacion-y-mapeado"></a>

## 2.3. Localización y mapeado




La teoría general se toma de [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM) y la implementación de referencia se estudia en [ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3).


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.3. Localización y mapeado"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- La teoría general se toma de SLAM y la implementación de referencia se estudia en ORB-SLAM3.


## 📝 Mini resumen del apartado 2

- **2.1. Visión 2D y geometría de cámara**
- **2.2. Geometría 3D**
- **2.3. Localización y mapeado**

<a id="3-arquitectura-prevista"></a>

# 3. Arquitectura prevista

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para calibración y geometría multivista.
- [Open3D pipelines](https://www.open3d.org/docs/latest/tutorial/pipelines/index.html) — Referencia oficial para registro, odometría e integración 3D.
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema de referencia para la fase de SLAM.
- [Gazebo Harmonic — Sensors](https://gazebosim.org/docs/harmonic/sensors/) — Referencia para una futura fuente de sensores simulados reproducible.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Arquitectura prevista"]
    A --> S1["3.1. Adquisición y calibración"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#3-1-adquisicion-y-calibracion" "Ir a 3.1. Adquisición y calibración"
    A --> S2["3.2. Frontend visual"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#3-2-frontend-visual" "Ir a 3.2. Frontend visual"
    A --> S3["3.3. Geometría y reconstrucción"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#3-3-geometria-y-reconstruccion" "Ir a 3.3. Geometría y reconstrucción"
    A --> S4["3.4. Registro y mapa"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#3-4-registro-y-mapa" "Ir a 3.4. Registro y mapa"
    A --> S5["3.5. Extensión a SLAM"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#3-5-extension-a-slam" "Ir a 3.5. Extensión a SLAM"
```


La arquitectura se divide en etapas observables para poder aislar errores.


<a id="3-1-adquisicion-y-calibracion"></a>

## 3.1. Adquisición y calibración




Entrada de imágenes o RGB-D, comprobación de resolución, timestamps y parámetros intrínsecos/extrínsecos.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.1. Adquisición y calibración"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Entrada de imágenes o RGB-D, comprobación de resolución, timestamps y parámetros intrínsecos/extrínsecos.

### ➡️ Siguiente lectura recomendada

Continúa con [3.2. Frontend visual](#3-2-frontend-visual).

<a id="3-2-frontend-visual"></a>

## 3.2. Frontend visual




Detección y descripción de características, matching y rechazo geométrico de correspondencias inconsistentes.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.2. Frontend visual"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Detección y descripción de características, matching y rechazo geométrico de correspondencias inconsistentes.

### ➡️ Siguiente lectura recomendada

Continúa con [3.3. Geometría y reconstrucción](#3-3-geometria-y-reconstruccion).

<a id="3-3-geometria-y-reconstruccion"></a>

## 3.3. Geometría y reconstrucción




Estimación de pose relativa cuando aplique, triangulación o profundidad y generación de nube de puntos.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.3. Geometría y reconstrucción"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Estimación de pose relativa cuando aplique, triangulación o profundidad y generación de nube de puntos.

### ➡️ Siguiente lectura recomendada

Continúa con [3.4. Registro y mapa](#3-4-registro-y-mapa).

<a id="3-4-registro-y-mapa"></a>

## 3.4. Registro y mapa




Alineamiento de geometría 3D, acumulación en un frame común y preparación de una representación apta para evaluación o navegación.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.4. Registro y mapa"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Alineamiento de geometría 3D, acumulación en un frame común y preparación de una representación apta para evaluación o navegación.

### ➡️ Siguiente lectura recomendada

Continúa con [3.5. Extensión a SLAM](#3-5-extension-a-slam).

<a id="3-5-extension-a-slam"></a>

## 3.5. Extensión a SLAM




La última fase podrá sustituir o complementar la odometría propia con ORB-SLAM3, manteniendo documentada la frontera entre el pipeline didáctico y el sistema externo.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["3.5. Extensión a SLAM"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- La última fase podrá sustituir o complementar la odometría propia con ORB-SLAM3, manteniendo documentada la frontera entre el pipeline didáctico y el sistema externo.


## 📝 Mini resumen del apartado 3

- **3.1. Adquisición y calibración**
- **3.2. Frontend visual**
- **3.3. Geometría y reconstrucción**
- **3.4. Registro y mapa**
- **3.5. Extensión a SLAM**

<a id="4-implementacion-y-repositorio"></a>

# 4. Implementación y repositorio

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para calibración y geometría multivista.
- [Open3D pipelines](https://www.open3d.org/docs/latest/tutorial/pipelines/index.html) — Referencia oficial para registro, odometría e integración 3D.
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema de referencia para la fase de SLAM.
- [Gazebo Harmonic — Sensors](https://gazebosim.org/docs/harmonic/sensors/) — Referencia para una futura fuente de sensores simulados reproducible.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Implementación y repositorio"]
    A --> S1["4.1. Estructura prevista"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#4-1-estructura-prevista" "Ir a 4.1. Estructura prevista"
    A --> S2["4.2. Código principal"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#4-2-codigo-principal" "Ir a 4.2. Código principal"
    A --> S3["4.3. Datos y configuración"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#4-3-datos-y-configuracion" "Ir a 4.3. Datos y configuración"
```


El código completo vivirá en el repositorio; la wiki mostrará únicamente los fragmentos necesarios para comprender cada decisión.


<a id="4-1-estructura-prevista"></a>

## 4.1. Estructura prevista

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.1. Estructura prevista"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```





> **TODO:** crear el directorio definitivo del Proyecto Final cuando comience la fase práctica. No se inventa una ruta hasta que exista en el repositorio.


### 📝 Mini resumen

- Este subapartado desarrolla 4.1. Estructura prevista.

### ➡️ Siguiente lectura recomendada

Continúa con [4.2. Código principal](#4-2-codigo-principal).

<a id="4-2-codigo-principal"></a>

## 4.2. Código principal

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.2. Código principal"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```





> **TODO:** implementar la primera versión integradora después de validar individualmente los ejemplos OpenCV, Open3D y SLAM.


### 📝 Mini resumen

- Este subapartado desarrolla 4.2. Código principal.

### ➡️ Siguiente lectura recomendada

Continúa con [4.3. Datos y configuración](#4-3-datos-y-configuracion).

<a id="4-3-datos-y-configuracion"></a>

## 4.3. Datos y configuración

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.3. Datos y configuración"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```





> **TODO:** seleccionar un dataset o una fuente de sensores reproducible y documentar licencias, descarga, checksums, calibración y secuencias utilizadas.


### 📝 Mini resumen

- Este subapartado desarrolla 4.3. Datos y configuración.


## 📝 Mini resumen del apartado 4

- **4.1. Estructura prevista**
- **4.2. Código principal**
- **4.3. Datos y configuración**

<a id="5-pruebas-y-evaluacion"></a>

# 5. Pruebas y evaluación

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para calibración y geometría multivista.
- [Open3D pipelines](https://www.open3d.org/docs/latest/tutorial/pipelines/index.html) — Referencia oficial para registro, odometría e integración 3D.
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema de referencia para la fase de SLAM.
- [Gazebo Harmonic — Sensors](https://gazebosim.org/docs/harmonic/sensors/) — Referencia para una futura fuente de sensores simulados reproducible.


## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    A["5. Pruebas y evaluación"]
    A --> S1["5.1. Pruebas de calibración"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#5-1-pruebas-de-calibracion" "Ir a 5.1. Pruebas de calibración"
    A --> S2["5.2. Pruebas de correspondencias y geometría"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#5-2-pruebas-de-correspondencias-y-geometria" "Ir a 5.2. Pruebas de correspondencias y ge…"
    A --> S3["5.3. Pruebas 3D"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#5-3-pruebas-3d" "Ir a 5.3. Pruebas 3D"
    A --> S4["5.4. Pruebas de trayectoria"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#5-4-pruebas-de-trayectoria" "Ir a 5.4. Pruebas de trayectoria"
```


La validación se realizará por capas para evitar que una salida visual convincente oculte errores geométricos.


<a id="5-1-pruebas-de-calibracion"></a>

## 5.1. Pruebas de calibración




Comprobar error de reproyección, estabilidad de intrínsecos y coherencia de unidades.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.1. Pruebas de calibración"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Comprobar error de reproyección, estabilidad de intrínsecos y coherencia de unidades.

### ➡️ Siguiente lectura recomendada

Continúa con [5.2. Pruebas de correspondencias y geometría](#5-2-pruebas-de-correspondencias-y-geometria).

<a id="5-2-pruebas-de-correspondencias-y-geometria"></a>

## 5.2. Pruebas de correspondencias y geometría




Registrar número de features, matches, inliers, distribución espacial, error epipolar y sensibilidad a parámetros.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.2. Pruebas de correspondencias y geometría"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Registrar número de features, matches, inliers, distribución espacial, error epipolar y sensibilidad a parámetros.

### ➡️ Siguiente lectura recomendada

Continúa con [5.3. Pruebas 3D](#5-3-pruebas-3d).

<a id="5-3-pruebas-3d"></a>

## 5.3. Pruebas 3D




Evaluar densidad, outliers, consistencia de normales, fitness/error de registro y coherencia métrica cuando exista referencia.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.3. Pruebas 3D"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Evaluar densidad, outliers, consistencia de normales, fitness/error de registro y coherencia métrica cuando exista referencia.

### ➡️ Siguiente lectura recomendada

Continúa con [5.4. Pruebas de trayectoria](#5-4-pruebas-de-trayectoria).

<a id="5-4-pruebas-de-trayectoria"></a>

## 5.4. Pruebas de trayectoria




Cuando se integre SLAM, documentar modalidad, frames, alineamiento y métricas adecuadas. No se utilizará una única cifra sin explicar qué representa.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["5.4. Pruebas de trayectoria"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Cuando se integre SLAM, documentar modalidad, frames, alineamiento y métricas adecuadas.


## 📝 Mini resumen del apartado 5

- **5.1. Pruebas de calibración**
- **5.2. Pruebas de correspondencias y geometría**
- **5.3. Pruebas 3D**
- **5.4. Pruebas de trayectoria**

<a id="6-resultados-y-recursos-visuales"></a>

# 6. Resultados y recursos visuales

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para calibración y geometría multivista.
- [Open3D pipelines](https://www.open3d.org/docs/latest/tutorial/pipelines/index.html) — Referencia oficial para registro, odometría e integración 3D.
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema de referencia para la fase de SLAM.
- [Gazebo Harmonic — Sensors](https://gazebosim.org/docs/harmonic/sensors/) — Referencia para una futura fuente de sensores simulados reproducible.


## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    A["6. Resultados y recursos visuales"]
    A --> S1["6.1. Imagen principal"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#6-1-imagen-principal" "Ir a 6.1. Imagen principal"
    A --> S2["6.2. Vídeo principal"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#6-2-video-principal" "Ir a 6.2. Vídeo principal"
    A --> S3["6.3. Informe de resultados"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#6-3-informe-de-resultados" "Ir a 6.3. Informe de resultados"
```


El Proyecto Final debe terminar mostrando resultados reales, no imágenes decorativas.


<a id="6-1-imagen-principal"></a>

## 6.1. Imagen principal

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.1. Imagen principal"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```





> **TODO:** añadir una imagen real del pipeline completo cuando exista una ejecución estable.


### 📝 Mini resumen

- Este subapartado desarrolla 6.1. Imagen principal.

### ➡️ Siguiente lectura recomendada

Continúa con [6.2. Vídeo principal](#6-2-video-principal).

<a id="6-2-video-principal"></a>

## 6.2. Vídeo principal

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.2. Vídeo principal"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```





> **TODO:** grabar o enlazar una demostración cuando el pipeline pueda reproducirse de extremo a extremo.


### 📝 Mini resumen

- Este subapartado desarrolla 6.2. Vídeo principal.

### ➡️ Siguiente lectura recomendada

Continúa con [6.3. Informe de resultados](#6-3-informe-de-resultados).

<a id="6-3-informe-de-resultados"></a>

## 6.3. Informe de resultados

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.3. Informe de resultados"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```





> **TODO:** incluir tablas y gráficas de métricas junto con una explicación de qué demuestra cada resultado.


### 📝 Mini resumen

- Este subapartado desarrolla 6.3. Informe de resultados.


## 📝 Mini resumen del apartado 6

- **6.1. Imagen principal**
- **6.2. Vídeo principal**
- **6.3. Informe de resultados**

<a id="7-integracion-con-otras-disciplinas"></a>

# 7. Integración con otras disciplinas

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para calibración y geometría multivista.
- [Open3D pipelines](https://www.open3d.org/docs/latest/tutorial/pipelines/index.html) — Referencia oficial para registro, odometría e integración 3D.
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema de referencia para la fase de SLAM.
- [Gazebo Harmonic — Sensors](https://gazebosim.org/docs/harmonic/sensors/) — Referencia para una futura fuente de sensores simulados reproducible.


## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    A["7. Integración con otras disciplinas"]
    A --> S1["7.1. Gazebo"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#7-1-gazebo" "Ir a 7.1. Gazebo"
    A --> S2["7.2. ROS 2"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#7-2-ros-2" "Ir a 7.2. ROS 2"
    A --> S3["7.3. Métodos Matemáticos"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#7-3-metodos-matematicos" "Ir a 7.3. Métodos Matemáticos"
```


El proyecto puede utilizar ROS 2 y Gazebo como infraestructura de sensores o simulación, pero esta wiki no duplicará su teoría.


<a id="7-1-gazebo"></a>

## 7.1. Gazebo




[Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) puede proporcionar cámaras, profundidad, LiDAR y escenarios reproducibles. La configuración de sensores se documentará en su wiki canónica.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.1. Gazebo"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Gazebo puede proporcionar cámaras, profundidad, LiDAR y escenarios reproducibles.

### ➡️ Siguiente lectura recomendada

Continúa con [7.2. ROS 2](#7-2-ros-2).

<a id="7-2-ros-2"></a>

## 7.2. ROS 2




[ROS2](https://github.com/IvanCS-Chenfu/ROS2/wiki) puede transportar imágenes, parámetros y resultados del pipeline. Los conceptos de nodos, topics, launch y mensajes permanecen en la wiki ROS2.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.2. ROS 2"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- ROS2 puede transportar imágenes, parámetros y resultados del pipeline.

### ➡️ Siguiente lectura recomendada

Continúa con [7.3. Métodos Matemáticos](#7-3-metodos-matematicos).

<a id="7-3-metodos-matematicos"></a>

## 7.3. Métodos Matemáticos




[Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) permanece como fuente canónica para transformaciones, álgebra y formulaciones generales que se reutilicen durante la estimación.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["7.3. Métodos Matemáticos"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Métodos Matemáticos permanece como fuente canónica para transformaciones, álgebra y formulaciones generales que se reutilicen durante la estimación.


## 📝 Mini resumen del apartado 7

- **7.1. Gazebo**
- **7.2. ROS 2**
- **7.3. Métodos Matemáticos**

<a id="8-fases-de-desarrollo"></a>

# 8. Fases de desarrollo

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para calibración y geometría multivista.
- [Open3D pipelines](https://www.open3d.org/docs/latest/tutorial/pipelines/index.html) — Referencia oficial para registro, odometría e integración 3D.
- [ORB-SLAM3 upstream](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Sistema de referencia para la fase de SLAM.
- [Gazebo Harmonic — Sensors](https://gazebosim.org/docs/harmonic/sensors/) — Referencia para una futura fuente de sensores simulados reproducible.


## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    A["8. Fases de desarrollo"]
    A --> S1["8.1. Fase 1 — Dataset y calibración"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#8-1-fase-1-dataset-y-calibracion" "Ir a 8.1. Fase 1 — Dataset y calibración"
    A --> S2["8.2. Fase 2 — Frontend y geometría"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#8-2-fase-2-frontend-y-geometria" "Ir a 8.2. Fase 2 — Frontend y geometría"
    A --> S3["8.3. Fase 3 — Open3D"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#8-3-fase-3-open3d" "Ir a 8.3. Fase 3 — Open3D"
    A --> S4["8.4. Fase 4 — SLAM / ORB-SLAM3"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#8-4-fase-4-slam-orb-slam3" "Ir a 8.4. Fase 4 — SLAM / ORB-SLAM3"
    A --> S5["8.5. Fase 5 — Evaluación y documentación"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Proyecto-Final#8-5-fase-5-evaluacion-y-documentacion" "Ir a 8.5. Fase 5 — Evaluación y documentac…"
```


El proyecto se desarrollará cuando se complete la revisión práctica de las hojas, sin inventar recursos que todavía no existan.


<a id="8-1-fase-1-dataset-y-calibracion"></a>

## 8.1. Fase 1 — Dataset y calibración




Seleccionar datos, fijar convenciones, calibrar y guardar una configuración reproducible.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.1. Fase 1 — Dataset y calibración"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Seleccionar datos, fijar convenciones, calibrar y guardar una configuración reproducible.

### ➡️ Siguiente lectura recomendada

Continúa con [8.2. Fase 2 — Frontend y geometría](#8-2-fase-2-frontend-y-geometria).

<a id="8-2-fase-2-frontend-y-geometria"></a>

## 8.2. Fase 2 — Frontend y geometría




Validar features, matching, epipolaridad y triangulación.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.2. Fase 2 — Frontend y geometría"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Validar features, matching, epipolaridad y triangulación.

### ➡️ Siguiente lectura recomendada

Continúa con [8.3. Fase 3 — Open3D](#8-3-fase-3-open3d).

<a id="8-3-fase-3-open3d"></a>

## 8.3. Fase 3 — Open3D




Construir, limpiar y registrar la representación 3D.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.3. Fase 3 — Open3D"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Construir, limpiar y registrar la representación 3D.

### ➡️ Siguiente lectura recomendada

Continúa con [8.4. Fase 4 — SLAM / ORB-SLAM3](#8-4-fase-4-slam-orb-slam3).

<a id="8-4-fase-4-slam-orb-slam3"></a>

## 8.4. Fase 4 — SLAM / ORB-SLAM3




Integrar localización cuando las etapas geométricas previas estén verificadas.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.4. Fase 4 — SLAM / ORB-SLAM3"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```


### 📝 Mini resumen

- Integrar localización cuando las etapas geométricas previas estén verificadas.

### ➡️ Siguiente lectura recomendada

Continúa con [8.5. Fase 5 — Evaluación y documentación](#8-5-fase-5-evaluacion-y-documentacion).

<a id="8-5-fase-5-evaluacion-y-documentacion"></a>

## 8.5. Fase 5 — Evaluación y documentación




Generar métricas, visualizaciones, vídeo y conclusiones, dejando trazabilidad de versiones y parámetros.


### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.5. Fase 5 — Evaluación y documentación"]
    A --> I1["Idea central"]
    A --> I2["Criterios y funcionamiento"]
    A --> I3["Papel dentro del sistema"]
```

### 📝 Mini resumen

- Generar métricas, visualizaciones, vídeo y conclusiones, dejando trazabilidad de versiones y parámetros.


## 📝 Mini resumen del apartado 8

- **8.1. Fase 1 — Dataset y calibración**
- **8.2. Fase 2 — Frontend y geometría**
- **8.3. Fase 3 — Open3D**
- **8.4. Fase 4 — SLAM / ORB-SLAM3**
- **8.5. Fase 5 — Evaluación y documentación**

---

## 🔗 Conexiones de la hoja

| Destino | Relación |
|---|---|
| [Reconstrucción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV#10-reconstruccion) | Continuación o concepto directamente relacionado con esta hoja. |
| [Open3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Open3D) | Continuación o concepto directamente relacionado con esta hoja. |
| [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM) | Continuación o concepto directamente relacionado con esta hoja. |
| [ORB-SLAM3](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3) | Continuación o concepto directamente relacionado con esta hoja. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Fuente canónica para álgebra, transformaciones y herramientas matemáticas generales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fuente canónica para detalles generales de Python, C++ y organización de código. |

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)  
[🌐 Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
