<a id="inicio"></a>

# Reconocimiento de Patrones

> Preserva el esquema histórico de reconocimiento de patrones mientras se prepara su migración a la wiki de Inteligencia Artificial, evitando perder contenido ya documentado.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | Reconocimiento de Patrones |
| Nivel | Intermedio |
| Requisitos | Representación y Descripción |
| Herramientas | Clasificación · clustering |
| Repositorio práctico | [Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) |
| Aplicaciones | Percepción, procesamiento visual, geometría y robótica según el contenido de la hoja |

---

## 🧭 Antes de leer esta página

Para aprovechar la hoja conviene tener presentes los conceptos relacionados que ya están desarrollados en el ecosistema. La teoría transversal se enlaza en lugar de duplicarse.

- [Representación y Descripción](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Representación-y-Descripción)
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — cuando aparezcan cambios de sistema de referencia, poses u homografías.

---

<a id="indice"></a>

## 📑 Índice

- [1. Definiciones](#1-definiciones)
- [2. Etapas para Diseñar un Reconocimiento](#2-etapas-para-disenar-un-reconocimiento)
  - [2.1. Definir el Universo de Trabajo](#2-1-definir-el-universo-de-trabajo)
  - [2.2. Elección de los Descriptores](#2-2-eleccion-de-los-descriptores)
  - [2.3. Entrenar los Clasificadores](#2-3-entrenar-los-clasificadores)
- [3. Clustering](#3-clustering)
  - [3.1. K-Medias](#3-1-k-medias)
  - [3.2. Árboles Jerárquicos](#3-2-arboles-jerarquicos)
  - [3.3. DBscan](#3-3-dbscan)
- [4. Clasificadores](#4-clasificadores)
  - [4.1. Árboles de Decisión](#4-1-arboles-de-decision)
  - [4.2. Funciones de Decisión Lineales](#4-2-funciones-de-decision-lineales)
- [5. Funciones de Decisión Generalizadas](#5-funciones-de-decision-generalizadas)
- [6. Funciones de Decisión Basadas en Distancias](#6-funciones-de-decision-basadas-en-distancias)
- [7. Funciones de Decisión Óptimas](#7-funciones-de-decision-optimas)
  - [7.1. Sin Frontera](#7-1-sin-frontera)
  - [7.2. Con Frontera](#7-2-con-frontera)
- [8. Método del Perceptrón](#8-metodo-del-perceptron)
  - [8.1. Dos Clases](#8-1-dos-clases)
  - [8.2. Elección de "c"](#8-2-eleccion-de-c)
  - [8.3. Con "M" Clases](#8-3-con-m-clases)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    ROOT["Reconocimiento de Patrones"]
    ROOT --> S1["1. Definiciones"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#1-definiciones" "Ir a 1. Definiciones"
    ROOT --> S2["2. Etapas para Diseñar un Reconocimiento"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#2-etapas-para-disenar-un-reconocimiento" "Ir a 2. Etapas para Diseñar un Reconocimie…"
    ROOT --> S3["3. Clustering"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#3-clustering" "Ir a 3. Clustering"
    ROOT --> S4["4. Clasificadores"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#4-clasificadores" "Ir a 4. Clasificadores"
    ROOT --> S5["5. Funciones de Decisión Generalizadas"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#5-funciones-de-decision-generalizadas" "Ir a 5. Funciones de Decisión Generalizadas"
    ROOT --> S6["6. Funciones de Decisión Basadas en Distancias"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#6-funciones-de-decision-basadas-en-distancias" "Ir a 6. Funciones de Decisión Basadas en D…"
    ROOT --> S7["7. Funciones de Decisión Óptimas"]
    click S7 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#7-funciones-de-decision-optimas" "Ir a 7. Funciones de Decisión Óptimas"
    ROOT --> S8["8. Método del Perceptrón"]
    click S8 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#8-metodo-del-perceptron" "Ir a 8. Método del Perceptrón"
```

---

<a id="1-definiciones"></a>

# 1. Definiciones

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25096317/Tema.8.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Definiciones"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```




## 📝 Mini resumen del apartado 1

- El apartado desarrolla **1. Definiciones** como bloque conceptual completo dentro de esta hoja.

<a id="2-etapas-para-disenar-un-reconocimiento"></a>

# 2. Etapas para Diseñar un Reconocimiento

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25096317/Tema.8.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. Etapas para Diseñar un Reconocimiento"]
    A --> S1["2.1. Definir el Universo de Trabajo"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#2-1-definir-el-universo-de-trabajo" "Ir a 2.1. Definir el Universo de Trabajo"
    A --> S2["2.2. Elección de los Descriptores"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#2-2-eleccion-de-los-descriptores" "Ir a 2.2. Elección de los Descriptores"
    A --> S3["2.3. Entrenar los Clasificadores"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#2-3-entrenar-los-clasificadores" "Ir a 2.3. Entrenar los Clasificadores"
```


<a id="2-1-definir-el-universo-de-trabajo"></a>

## 2.1. Definir el Universo de Trabajo




### 📝 Mini resumen

- Este subapartado desarrolla 2.1. Definir el Universo de Trabajo.

### ➡️ Siguiente lectura recomendada

Continúa con [2.2. Elección de los Descriptores](#2-2-eleccion-de-los-descriptores).

<a id="2-2-eleccion-de-los-descriptores"></a>

## 2.2. Elección de los Descriptores




### 📝 Mini resumen

- Este subapartado desarrolla 2.2. Elección de los Descriptores.

### ➡️ Siguiente lectura recomendada

Continúa con [2.3. Entrenar los Clasificadores](#2-3-entrenar-los-clasificadores).

<a id="2-3-entrenar-los-clasificadores"></a>

## 2.3. Entrenar los Clasificadores





### 📝 Mini resumen

- Este subapartado desarrolla 2.3. Entrenar los Clasificadores.


## 📝 Mini resumen del apartado 2

- **2.1. Definir el Universo de Trabajo**
- **2.2. Elección de los Descriptores**
- **2.3. Entrenar los Clasificadores**

<a id="3-clustering"></a>

# 3. Clustering

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25096317/Tema.8.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Clustering"]
    A --> S1["3.1. K-Medias"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#3-1-k-medias" "Ir a 3.1. K-Medias"
    A --> S2["3.2. Árboles Jerárquicos"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#3-2-arboles-jerarquicos" "Ir a 3.2. Árboles Jerárquicos"
    A --> S3["3.3. DBscan"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#3-3-dbscan" "Ir a 3.3. DBscan"
```


<a id="3-1-k-medias"></a>

## 3.1. K-Medias




### 📝 Mini resumen

- Este subapartado desarrolla 3.1. K-Medias.

### ➡️ Siguiente lectura recomendada

Continúa con [3.2. Árboles Jerárquicos](#3-2-arboles-jerarquicos).

<a id="3-2-arboles-jerarquicos"></a>

## 3.2. Árboles Jerárquicos




### 📝 Mini resumen

- Este subapartado desarrolla 3.2. Árboles Jerárquicos.

### ➡️ Siguiente lectura recomendada

Continúa con [3.3. DBscan](#3-3-dbscan).

<a id="3-3-dbscan"></a>

## 3.3. DBscan





### 📝 Mini resumen

- Este subapartado desarrolla 3.3. DBscan.


## 📝 Mini resumen del apartado 3

- **3.1. K-Medias**
- **3.2. Árboles Jerárquicos**
- **3.3. DBscan**

<a id="4-clasificadores"></a>

# 4. Clasificadores

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25096317/Tema.8.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Clasificadores"]
    A --> S1["4.1. Árboles de Decisión"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#4-1-arboles-de-decision" "Ir a 4.1. Árboles de Decisión"
    A --> S2["4.2. Funciones de Decisión Lineales"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#4-2-funciones-de-decision-lineales" "Ir a 4.2. Funciones de Decisión Lineales"
```


<a id="4-1-arboles-de-decision"></a>

## 4.1. Árboles de Decisión




### 📝 Mini resumen

- Este subapartado desarrolla 4.1. Árboles de Decisión.

### ➡️ Siguiente lectura recomendada

Continúa con [4.2. Funciones de Decisión Lineales](#4-2-funciones-de-decision-lineales).

<a id="4-2-funciones-de-decision-lineales"></a>

## 4.2. Funciones de Decisión Lineales

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["4.2. Funciones de Decisión Lineales"]
    A --> I1["4.2.1. Caso 1"]
    A --> I2["4.2.2. Caso 2"]
    A --> I3["4.2.3. Caso 3"]
```

### 4.2.1. Caso 1
### 4.2.2. Caso 2
### 4.2.3. Caso 3


### 📝 Mini resumen

- Este subapartado desarrolla 4.2. Funciones de Decisión Lineales.


## 📝 Mini resumen del apartado 4

- **4.1. Árboles de Decisión**
- **4.2. Funciones de Decisión Lineales**

<a id="5-funciones-de-decision-generalizadas"></a>

# 5. Funciones de Decisión Generalizadas

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25096317/Tema.8.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    A["5. Funciones de Decisión Generalizadas"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```




## 📝 Mini resumen del apartado 5

- El apartado desarrolla **5. Funciones de Decisión Generalizadas** como bloque conceptual completo dentro de esta hoja.

<a id="6-funciones-de-decision-basadas-en-distancias"></a>

# 6. Funciones de Decisión Basadas en Distancias

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25096317/Tema.8.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    A["6. Funciones de Decisión Basadas en Distancias"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```




## 📝 Mini resumen del apartado 6

- El apartado desarrolla **6. Funciones de Decisión Basadas en Distancias** como bloque conceptual completo dentro de esta hoja.

<a id="7-funciones-de-decision-optimas"></a>

# 7. Funciones de Decisión Óptimas

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25096317/Tema.8.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    A["7. Funciones de Decisión Óptimas"]
    A --> S1["7.1. Sin Frontera"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#7-1-sin-frontera" "Ir a 7.1. Sin Frontera"
    A --> S2["7.2. Con Frontera"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#7-2-con-frontera" "Ir a 7.2. Con Frontera"
```


<a id="7-1-sin-frontera"></a>

## 7.1. Sin Frontera




### 📝 Mini resumen

- Este subapartado desarrolla 7.1. Sin Frontera.

### ➡️ Siguiente lectura recomendada

Continúa con [7.2. Con Frontera](#7-2-con-frontera).

<a id="7-2-con-frontera"></a>

## 7.2. Con Frontera





### 📝 Mini resumen

- Este subapartado desarrolla 7.2. Con Frontera.


## 📝 Mini resumen del apartado 7

- **7.1. Sin Frontera**
- **7.2. Con Frontera**

<a id="8-metodo-del-perceptron"></a>

# 8. Método del Perceptrón

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25096317/Tema.8.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    A["8. Método del Perceptrón"]
    A --> S1["8.1. Dos Clases"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#8-1-dos-clases" "Ir a 8.1. Dos Clases"
    A --> S2["8.2. Elección de 'c'"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#8-2-eleccion-de-c" "Ir a 8.2. Elección de 'c'"
    A --> S3["8.3. Con 'M' Clases"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconocimiento-de-Patrones#8-3-con-m-clases" "Ir a 8.3. Con 'M' Clases"
```


<a id="8-1-dos-clases"></a>

## 8.1. Dos Clases




### 📝 Mini resumen

- Este subapartado desarrolla 8.1. Dos Clases.

### ➡️ Siguiente lectura recomendada

Continúa con [8.2. Elección de "c"](#8-2-eleccion-de-c).

<a id="8-2-eleccion-de-c"></a>

## 8.2. Elección de "c"




### 📝 Mini resumen

- Este subapartado desarrolla 8.2. Elección de "c".

### ➡️ Siguiente lectura recomendada

Continúa con [8.3. Con "M" Clases](#8-3-con-m-clases).

<a id="8-3-con-m-clases"></a>

## 8.3. Con "M" Clases



### 📝 Mini resumen

- Este subapartado desarrolla 8.3. Con "M" Clases.


## 📝 Mini resumen del apartado 8

- **8.1. Dos Clases**
- **8.2. Elección de "c"**
- **8.3. Con "M" Clases**

---

## 🔗 Conexiones de la hoja

| Destino | Relación |
|---|---|
| [Representación y Descripción](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Representación-y-Descripción) | Continuación o concepto directamente relacionado con esta hoja. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Fuente canónica para álgebra, transformaciones y herramientas matemáticas generales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fuente canónica para detalles generales de Python, C++ y organización de código. |

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)  
[🌐 Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
