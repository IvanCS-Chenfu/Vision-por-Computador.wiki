<a id="inicio"></a>

# Instalación

> Prepara un entorno reproducible para ejecutar los ejemplos de la wiki con OpenCV y Open3D, tanto en Python como en C++, y proporciona comprobaciones mínimas para detectar problemas de instalación.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | Instalación |
| Nivel | Básico |
| Requisitos | Terminal Linux y nociones básicas de Python/C++ |
| Herramientas | Ubuntu 24.04 LTS · Python 3 · C++17 · CMake · OpenCV · Open3D |
| Repositorio práctico | [Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) |
| Aplicaciones | Percepción, procesamiento visual, geometría y robótica según el contenido de la hoja |

---

## 🧭 Antes de leer esta página

Para aprovechar la hoja conviene tener presentes los conceptos relacionados que ya están desarrollados en el ecosistema. La teoría transversal se enlaza en lugar de duplicarse.

- [Introducción a la Visión por Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador)
- [Comandos y referencia rápida](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos)
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — cuando aparezcan cambios de sistema de referencia, poses u homografías.

---

<a id="indice"></a>

## 📑 Índice

- [1. Entorno de referencia](#1-entorno-de-referencia)
  - [1.1. Herramientas mínimas](#1-1-herramientas-minimas)
  - [1.2. Entorno virtual de Python](#1-2-entorno-virtual-de-python)
- [2. OpenCV](#2-opencv)
  - [2.1. Python](#2-1-python)
  - [2.2. C++](#2-2-c)
- [3. Open3D](#3-open3d)
  - [3.1. Python](#3-1-python)
  - [3.2. C++ y visor](#3-2-c-y-visor)
- [4. Compilación del repositorio](#4-compilacion-del-repositorio)
  - [4.1. Patrón de compilación](#4-1-patron-de-compilacion)
  - [4.2. Python](#4-2-python)
- [5. Comprobación y diagnóstico](#5-comprobacion-y-diagnostico)
  - [5.1. Checklist mínimo](#5-1-checklist-minimo)
  - [5.2. Errores frecuentes](#5-2-errores-frecuentes)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    ROOT["Instalación"]
    ROOT --> S1["1. Entorno de referencia"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#1-entorno-de-referencia" "Ir a 1. Entorno de referencia"
    ROOT --> S2["2. OpenCV"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#2-opencv" "Ir a 2. OpenCV"
    ROOT --> S3["3. Open3D"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#3-open3d" "Ir a 3. Open3D"
    ROOT --> S4["4. Compilación del repositorio"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#4-compilacion-del-repositorio" "Ir a 4. Compilación del repositorio"
    ROOT --> S5["5. Comprobación y diagnóstico"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#5-comprobacion-y-diagnostico" "Ir a 5. Comprobación y diagnóstico"
```

---
<a id="1-entorno-de-referencia"></a>

# 1. Entorno de referencia

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Installation in Linux](https://docs.opencv.org/4.12.0/d7/d9f/tutorial_linux_install.html) — Procedimiento oficial de instalación y compilación en Linux.
- [Open3D — Getting started](https://www.open3d.org/docs/latest/getting_started.html) — Instalación oficial de Open3D, paquetes Python y notas de compatibilidad.
- [Repositorio Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) — Código y estructura que deben poder ejecutarse tras preparar el entorno.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Entorno de referencia"]
    A --> S1["1.1. Herramientas mínimas"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#1-1-herramientas-minimas" "Ir a 1.1. Herramientas mínimas"
    A --> S2["1.2. Entorno virtual de Python"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#1-2-entorno-virtual-de-python" "Ir a 1.2. Entorno virtual de Python"
```


La wiki utiliza **Ubuntu 24.04 LTS**, **Python 3**, **C++17**, **CMake**, **OpenCV 4.x** y **Open3D** como entorno de referencia. No significa que otras plataformas no funcionen, sino que los ejemplos y diagnósticos se documentan contra una base común.


<a id="1-1-herramientas-minimas"></a>

## 1.1. Herramientas mínimas




Para trabajar con los ejemplos C++ conviene disponer de compilador, CMake, Git y utilidades de construcción.

```bash
sudo apt update
sudo apt install -y build-essential cmake git python3 python3-venv python3-pip
```


### 📝 Mini resumen

- Para trabajar con los ejemplos C++ conviene disponer de compilador, CMake, Git y utilidades de construcción.

### ➡️ Siguiente lectura recomendada

Continúa con [1.2. Entorno virtual de Python](#1-2-entorno-virtual-de-python).

<a id="1-2-entorno-virtual-de-python"></a>

## 1.2. Entorno virtual de Python




Usar un entorno virtual evita mezclar dependencias del sistema con las del proyecto.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```


### 📝 Mini resumen

- Usar un entorno virtual evita mezclar dependencias del sistema con las del proyecto.


## 📝 Mini resumen del apartado 1

- **1.1. Herramientas mínimas**
- **1.2. Entorno virtual de Python**

<a id="2-opencv"></a>

# 2. OpenCV

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Installation in Linux](https://docs.opencv.org/4.12.0/d7/d9f/tutorial_linux_install.html) — Procedimiento oficial de instalación y compilación en Linux.
- [Open3D — Getting started](https://www.open3d.org/docs/latest/getting_started.html) — Instalación oficial de Open3D, paquetes Python y notas de compatibilidad.
- [Repositorio Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) — Código y estructura que deben poder ejecutarse tras preparar el entorno.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. OpenCV"]
    A --> S1["2.1. Python"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#2-1-python" "Ir a 2.1. Python"
    A --> S2["2.2. C++"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#2-2-c" "Ir a 2.2. C++"
```


OpenCV se utiliza tanto desde Python como desde C++. La instalación exacta depende de si se necesita únicamente la API habitual o una compilación personalizada.


<a id="2-1-python"></a>

## 2.1. Python




Para los ejemplos didácticos de Python puede instalarse el paquete de PyPI:

```bash
python -m pip install opencv-python numpy
```

Comprueba la instalación:

```bash
python -c "import cv2; print(cv2.__version__)"
```


### 📝 Mini resumen

- Para los ejemplos didácticos de Python puede instalarse el paquete de PyPI: Comprueba la instalación:

### ➡️ Siguiente lectura recomendada

Continúa con [2.2. C++](#2-2-c).

<a id="2-2-c"></a>

## 2.2. C++




Para C++ se recomienda utilizar los paquetes de desarrollo de la distribución cuando sean suficientes o compilar OpenCV siguiendo la documentación oficial si se necesita una configuración concreta.

```bash
sudo apt install -y libopencv-dev
pkg-config --modversion opencv4
```


### 📝 Mini resumen

- Para C++ se recomienda utilizar los paquetes de desarrollo de la distribución cuando sean suficientes o compilar OpenCV siguiendo la documentación oficial si se necesita una configuración concreta.


## 📝 Mini resumen del apartado 2

- **2.1. Python**
- **2.2. C++**

<a id="3-open3d"></a>

# 3. Open3D

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Installation in Linux](https://docs.opencv.org/4.12.0/d7/d9f/tutorial_linux_install.html) — Procedimiento oficial de instalación y compilación en Linux.
- [Open3D — Getting started](https://www.open3d.org/docs/latest/getting_started.html) — Instalación oficial de Open3D, paquetes Python y notas de compatibilidad.
- [Repositorio Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) — Código y estructura que deben poder ejecutarse tras preparar el entorno.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Open3D"]
    A --> S1["3.1. Python"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#3-1-python" "Ir a 3.1. Python"
    A --> S2["3.2. C++ y visor"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#3-2-c-y-visor" "Ir a 3.2. C++ y visor"
```


Open3D se utiliza para nubes de puntos, RGB-D, registro, TSDF, superficies y visualización 3D.


<a id="3-1-python"></a>

## 3.1. Python




```bash
python -m pip install open3d
python -c "import open3d as o3d; print(o3d.__version__)"
```


### 📝 Mini resumen

- Este subapartado desarrolla 3.1. Python.

### ➡️ Siguiente lectura recomendada

Continúa con [3.2. C++ y visor](#3-2-c-y-visor).

<a id="3-2-c-y-visor"></a>

## 3.2. C++ y visor




Cuando se trabaje en C++, utiliza una distribución compatible de Open3D o compílala siguiendo su documentación. El visor independiente puede ser útil para inspeccionar nubes y mallas, pero no sustituye las comprobaciones reproducibles de los ejemplos.


### 📝 Mini resumen

- Cuando se trabaje en C++, utiliza una distribución compatible de Open3D o compílala siguiendo su documentación.


## 📝 Mini resumen del apartado 3

- **3.1. Python**
- **3.2. C++ y visor**

<a id="4-compilacion-del-repositorio"></a>

# 4. Compilación del repositorio

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Installation in Linux](https://docs.opencv.org/4.12.0/d7/d9f/tutorial_linux_install.html) — Procedimiento oficial de instalación y compilación en Linux.
- [Open3D — Getting started](https://www.open3d.org/docs/latest/getting_started.html) — Instalación oficial de Open3D, paquetes Python y notas de compatibilidad.
- [Repositorio Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) — Código y estructura que deben poder ejecutarse tras preparar el entorno.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Compilación del repositorio"]
    A --> S1["4.1. Patrón de compilación"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#4-1-patron-de-compilacion" "Ir a 4.1. Patrón de compilación"
    A --> S2["4.2. Python"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#4-2-python" "Ir a 4.2. Python"
```


El repositorio contiene ejemplos organizados por tema. Los directorios C++ incluyen sus propios `CMakeLists.txt` cuando el ejemplo es independiente.


<a id="4-1-patron-de-compilacion"></a>

## 4.1. Patrón de compilación




```bash
cmake -S . -B build
cmake --build build -j
```

Consulta el `README.md` del ejemplo si necesita datos, argumentos o dependencias adicionales.


### 📝 Mini resumen

- Consulta el README.md del ejemplo si necesita datos, argumentos o dependencias adicionales.

### ➡️ Siguiente lectura recomendada

Continúa con [4.2. Python](#4-2-python).

<a id="4-2-python"></a>

## 4.2. Python




Ejecuta los scripts desde el entorno virtual activo y, cuando el ejemplo genere resultados, conserva los archivos de salida para poder comparar ejecuciones.


### 📝 Mini resumen

- Ejecuta los scripts desde el entorno virtual activo y, cuando el ejemplo genere resultados, conserva los archivos de salida para poder comparar ejecuciones.


## 📝 Mini resumen del apartado 4

- **4.1. Patrón de compilación**
- **4.2. Python**

<a id="5-comprobacion-y-diagnostico"></a>

# 5. Comprobación y diagnóstico

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Installation in Linux](https://docs.opencv.org/4.12.0/d7/d9f/tutorial_linux_install.html) — Procedimiento oficial de instalación y compilación en Linux.
- [Open3D — Getting started](https://www.open3d.org/docs/latest/getting_started.html) — Instalación oficial de Open3D, paquetes Python y notas de compatibilidad.
- [Repositorio Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) — Código y estructura que deben poder ejecutarse tras preparar el entorno.


## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    A["5. Comprobación y diagnóstico"]
    A --> S1["5.1. Checklist mínimo"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#5-1-checklist-minimo" "Ir a 5.1. Checklist mínimo"
    A --> S2["5.2. Errores frecuentes"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Instalación#5-2-errores-frecuentes" "Ir a 5.2. Errores frecuentes"
```


Una instalación no se considera correcta únicamente porque el `import` funcione. Hay que comprobar captura, lectura/escritura de imágenes, visualización 3D y compilación de al menos un ejemplo C++.


<a id="5-1-checklist-minimo"></a>

## 5.1. Checklist mínimo




- `cv2.__version__` devuelve una versión de OpenCV.
- `o3d.__version__` devuelve una versión de Open3D.
- CMake detecta las bibliotecas necesarias.
- Una imagen puede leerse y guardarse.
- Un ejemplo Open3D puede crear y visualizar o exportar geometría.


### 📝 Mini resumen

- Este subapartado desarrolla 5.1. Checklist mínimo.

### ➡️ Siguiente lectura recomendada

Continúa con [5.2. Errores frecuentes](#5-2-errores-frecuentes).

<a id="5-2-errores-frecuentes"></a>

## 5.2. Errores frecuentes




| Problema | Causa habitual | Comprobación |
|---|---|---|
| `ModuleNotFoundError` | entorno virtual incorrecto | `which python` y `python -m pip list` |
| CMake no encuentra OpenCV | falta paquete de desarrollo o `OpenCV_DIR` | `pkg-config --modversion opencv4` |
| Ventana gráfica no aparece | sesión remota / backend gráfico | prueba exportar el resultado a fichero |
| ABI incompatible | bibliotecas C++ compiladas con configuraciones distintas | revisar compilador y binarios enlazados |

### 📝 Mini resumen

- Este subapartado desarrolla 5.2. Errores frecuentes.


## 📝 Mini resumen del apartado 5

- **5.1. Checklist mínimo**
- **5.2. Errores frecuentes**

---

## 🔗 Conexiones de la hoja

| Destino | Relación |
|---|---|
| [Introducción a la Visión por Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador) | Continuación o concepto directamente relacionado con esta hoja. |
| [Comandos y referencia rápida](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos) | Continuación o concepto directamente relacionado con esta hoja. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Fuente canónica para álgebra, transformaciones y herramientas matemáticas generales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fuente canónica para detalles generales de Python, C++ y organización de código. |

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)  
[🌐 Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
