<a id="inicio"></a>

# Herramientas Matemáticas

> Reúne las herramientas matemáticas que aparecen directamente en procesamiento de imagen: vecindarios, histogramas, LUT, convolución, correlación y Fourier, enlazando la teoría general a Métodos Matemáticos.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | Herramientas Matemáticas |
| Nivel | Básico → Intermedio |
| Requisitos | Álgebra y funciones básicas |
| Herramientas | NumPy · OpenCV |
| Repositorio práctico | [Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) |
| Aplicaciones | Percepción, procesamiento visual, geometría y robótica según el contenido de la hoja |

---

## 🧭 Antes de leer esta página

Para aprovechar la hoja conviene tener presentes los conceptos relacionados que ya están desarrollados en el ecosistema. La teoría transversal se enlaza en lugar de duplicarse.

- [Procesamiento de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes)
- [Segmentación de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Segmentación-de-Imágenes)
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — cuando aparezcan cambios de sistema de referencia, poses u homografías.

---

<a id="indice"></a>

## 📑 Índice

- [1. Relaciones entre Píxeles](#1-relaciones-entre-pixeles)
  - [1.1. Explicación](#1-1-explicacion)
  - [1.2. Tipos](#1-2-tipos)
- [2. Histogramas](#2-histogramas)
  - [2.1. Explicación](#2-1-explicacion)
  - [2.2. Ejemplos](#2-2-ejemplos)
- [3. Tablas de Consulta (LUTs)](#3-tablas-de-consulta-luts)
  - [3.1. Explicación](#3-1-explicacion)
  - [3.2. Ejemplos](#3-2-ejemplos)
- [4. Convolución](#4-convolucion)
  - [4.1. Explicación](#4-1-explicacion)
  - [4.2. Ejemplos](#4-2-ejemplos)
- [5. Correlación Cruzada Normalizada](#5-correlacion-cruzada-normalizada)
  - [5.1. Explicación](#5-1-explicacion)
  - [5.2. Proceso](#5-2-proceso)
  - [5.3. Ejemplos](#5-3-ejemplos)
- [6. Transformada de Fourier](#6-transformada-de-fourier)
  - [6.1. Explicación](#6-1-explicacion)
  - [6.2. Propiedades](#6-2-propiedades)
  - [6.3. Transformada de Fourier Rápida](#6-3-transformada-de-fourier-rapida)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    ROOT["Herramientas Matemáticas"]
    ROOT --> S1["1. Relaciones entre Píxeles"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#1-relaciones-entre-pixeles" "Ir a 1. Relaciones entre Píxeles"
    ROOT --> S2["2. Histogramas"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#2-histogramas" "Ir a 2. Histogramas"
    ROOT --> S3["3. Tablas de Consulta (LUTs)"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#3-tablas-de-consulta-luts" "Ir a 3. Tablas de Consulta (LUTs)"
    ROOT --> S4["4. Convolución"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#4-convolucion" "Ir a 4. Convolución"
    ROOT --> S5["5. Correlación Cruzada Normalizada"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#5-correlacion-cruzada-normalizada" "Ir a 5. Correlación Cruzada Normalizada"
    ROOT --> S6["6. Transformada de Fourier"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#6-transformada-de-fourier" "Ir a 6. Transformada de Fourier"
```

---

<a id="1-relaciones-entre-pixeles"></a>

# 1. Relaciones entre Píxeles

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25094119/Tema.4.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Documentación oficial para filtrado, gradientes, morfología, umbralización, histogramas y contornos.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Tutoriales oficiales de la biblioteca y sus módulos de visión.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general para procesamiento, segmentación, características y reconocimiento.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Relaciones entre Píxeles"]
    A --> S1["1.1. Explicación"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#1-1-explicacion" "Ir a 1.1. Explicación"
    A --> S2["1.2. Tipos"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#1-2-tipos" "Ir a 1.2. Tipos"
```


<a id="1-1-explicacion"></a>

## 1.1. Explicación



Queremos obtener un objeto entero. Para ello miremos el valor de grises de un pixel y obtendremos tanto ese pixel como los pixeles del alrededor que tengan un valor de gris parecido. Esto solo es para explicar como se llaman dichas relaciones. En un futuro se utilizarán.


### 📝 Mini resumen

- Queremos obtener un objeto entero.

### ➡️ Siguiente lectura recomendada

Continúa con [1.2. Tipos](#1-2-tipos).

<a id="1-2-tipos"></a>

## 1.2. Tipos



- Vecindad: Un pixel es vecino de otro si se encuentra al lado de la siguiente forma:
   - 4-Vecinos

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/75a81a57-39ee-4564-849e-447a994656e8" />
</p>

   - 8-Vecinos

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/033289b2-67c6-4966-932e-19472bb7b6fb" />
</p>

- Distancia
   - Euclídea (Norma " $`L_2`$ ").

<p align="center">
  <img width="139" height="142" alt="image" src="https://github.com/user-attachments/assets/e204dd17-7d97-4e5c-92ea-72efafb03819" />
  <img width="631" height="55" alt="image" src="https://github.com/user-attachments/assets/a736118b-09f8-44f2-b4e6-e2c6d7b2eb28" />
</p>

   - Manhattan (Normal " $`L_1`$ ").

<p align="center">
   <img width="139" height="142" alt="image" src="https://github.com/user-attachments/assets/5cd2064b-47b8-4fc8-81ec-68424b65d363" />
   <img width="548" height="54" alt="image" src="https://github.com/user-attachments/assets/96d2fb18-3115-4272-b5ce-4e016380f8d7" />
</p>

   - Distancia 8 (Normal " $`L_{\infty}`$ ")

<p align="center">
   <img width="139" height="142" alt="image" src="https://github.com/user-attachments/assets/f669a028-01f1-49d2-bd17-af07ddb73246" />
   <img width="570" height="54" alt="image" src="https://github.com/user-attachments/assets/bb75fe3b-c452-46c3-b7a1-174a39a38611" />
</p>


- Conectividad: A parte de ser vecinos, dos pixeles están conectados si tienen un valor de gris parecido. Los pixeles en azul son aquellos que tienen un valor de gris parecido.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/a38926e8-6b7b-4e8c-affd-ce850cfb4293" />
</p>

- Distancia: La distancia de un pixel y otro depende de si son 4-vecinos u 8-vecinos.

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/dddf547e-8d1b-4651-a09f-310483d575a6" />
</p>


### 📝 Mini resumen

- Este subapartado desarrolla 1.2. Tipos.


## 📝 Mini resumen del apartado 1

- **1.1. Explicación**
- **1.2. Tipos**

<a id="2-histogramas"></a>

# 2. Histogramas

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25094119/Tema.4.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Documentación oficial para filtrado, gradientes, morfología, umbralización, histogramas y contornos.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Tutoriales oficiales de la biblioteca y sus módulos de visión.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general para procesamiento, segmentación, características y reconocimiento.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. Histogramas"]
    A --> S1["2.1. Explicación"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#2-1-explicacion" "Ir a 2.1. Explicación"
    A --> S2["2.2. Ejemplos"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#2-2-ejemplos" "Ir a 2.2. Ejemplos"
```


<a id="2-1-explicacion"></a>

## 2.1. Explicación




Se obtienen todos los valores de gris de la imagen y se ponen en una gráfica. En el eje " $`x`$` " se encuentra el nivel de gris y en el eje " `$`y`$ " se encuentra el número de pixeles que tienen dicho nivel de gris. Normalmente normalizamos el histograma dividiéndolo entre el número total de píxeles (formando una función de densidad de probabilidad).


### 📝 Mini resumen

- Se obtienen todos los valores de gris de la imagen y se ponen en una gráfica.

### ➡️ Siguiente lectura recomendada

Continúa con [2.2. Ejemplos](#2-2-ejemplos).

<a id="2-2-ejemplos"></a>

## 2.2. Ejemplos




<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/87de2c20-593a-48f8-9069-0c0878b35785" />
</p>


### 📝 Mini resumen

- Este subapartado desarrolla 2.2. Ejemplos.


## 📝 Mini resumen del apartado 2

- **2.1. Explicación**
- **2.2. Ejemplos**

<a id="3-tablas-de-consulta-luts"></a>

# 3. Tablas de Consulta (LUTs)

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25094119/Tema.4.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Documentación oficial para filtrado, gradientes, morfología, umbralización, histogramas y contornos.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Tutoriales oficiales de la biblioteca y sus módulos de visión.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general para procesamiento, segmentación, características y reconocimiento.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Tablas de Consulta (LUTs)"]
    A --> S1["3.1. Explicación"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#3-1-explicacion" "Ir a 3.1. Explicación"
    A --> S2["3.2. Ejemplos"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#3-2-ejemplos" "Ir a 3.2. Ejemplos"
```


<a id="3-1-explicacion"></a>

## 3.1. Explicación



Una "LUT" es una función. A cada pixel (dependiendo de su nivel de gris) se le asigna una transformación dándole otro nivel de gris.


### 📝 Mini resumen

- Una "LUT" es una función.

### ➡️ Siguiente lectura recomendada

Continúa con [3.2. Ejemplos](#3-2-ejemplos).

<a id="3-2-ejemplos"></a>

## 3.2. Ejemplos




<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/94fd790e-6a59-4f76-b894-5075fa1f5765" />
</p>


### 📝 Mini resumen

- Este subapartado desarrolla 3.2. Ejemplos.


## 📝 Mini resumen del apartado 3

- **3.1. Explicación**
- **3.2. Ejemplos**

<a id="4-convolucion"></a>

# 4. Convolución

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25094119/Tema.4.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Documentación oficial para filtrado, gradientes, morfología, umbralización, histogramas y contornos.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Tutoriales oficiales de la biblioteca y sus módulos de visión.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general para procesamiento, segmentación, características y reconocimiento.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Convolución"]
    A --> S1["4.1. Explicación"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#4-1-explicacion" "Ir a 4.1. Explicación"
    A --> S2["4.2. Ejemplos"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#4-2-ejemplos" "Ir a 4.2. Ejemplos"
```


<a id="4-1-explicacion"></a>

## 4.1. Explicación



En procesamiento de imágenes, se hace la convolución entre la imagen y una máscara (matriz de un tamaño menor a la imagen y con valores arbitrarios). Sobre cada píxel se pondrá el centro de la máscara. Finalmente, tanto el valor de ese píxel como el de los alrededores, se multiplicará por el valor correspondido por la máscara y se sumarán formando el nuevo pixel. La convolución es un operador matemático que transforma dos funciones f y g en una tercera función que en cierto sentido representa la magnitud en la que se superponen f y una versión trasladada e invertida de g.


### 📝 Mini resumen

- En procesamiento de imágenes, se hace la convolución entre la imagen y una máscara (matriz de un tamaño menor a la imagen y con valores arbitrarios).

### ➡️ Siguiente lectura recomendada

Continúa con [4.2. Ejemplos](#4-2-ejemplos).

<a id="4-2-ejemplos"></a>

## 4.2. Ejemplos



- Imagen más Borrosa (media).

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/e9f88a32-8400-4c32-aab3-85c0fc3d616d" />
</p>

- Cambios Bruscos de un Pixel a otro en el eje " $`y`$ ".

<p align="center">
   <img height="174" alt="image" src="https://github.com/user-attachments/assets/7bec929e-7c24-4178-b028-fbdbe64f4c70" />
</p>


### 📝 Mini resumen

- Este subapartado desarrolla 4.2. Ejemplos.


## 📝 Mini resumen del apartado 4

- **4.1. Explicación**
- **4.2. Ejemplos**

<a id="5-correlacion-cruzada-normalizada"></a>

# 5. Correlación Cruzada Normalizada

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25094119/Tema.4.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Documentación oficial para filtrado, gradientes, morfología, umbralización, histogramas y contornos.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Tutoriales oficiales de la biblioteca y sus módulos de visión.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general para procesamiento, segmentación, características y reconocimiento.


## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    A["5. Correlación Cruzada Normalizada"]
    A --> S1["5.1. Explicación"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#5-1-explicacion" "Ir a 5.1. Explicación"
    A --> S2["5.2. Proceso"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#5-2-proceso" "Ir a 5.2. Proceso"
    A --> S3["5.3. Ejemplos"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#5-3-ejemplos" "Ir a 5.3. Ejemplos"
```


<a id="5-1-explicacion"></a>

## 5.1. Explicación



Buscamos la similitud entre 2 imágenes (un patrón/ventana y una imagen completa). Para ello se podría restar el patrón (ventana) sobre ventanas de la imagen global y ver cual es la que más se acerca a 0. Sin embargo, esto es invariante al brillo y al contraste.

Debido a esto, se utilizará la correlación cruzada: Deslizas el patrón sobre la imagen y calculas el producto escalar de los elementos de ambas ventanas (se ponen las filas de cada ventana seguidas formando un vector). Si el producto escalar es alto, las ventanas son similares. Para ello se utilizará la convolución. 

La correlación cruzada tampoco es invariante ni al brillo ni al contraste. Por ello se podrá en cada imagen el brillo medio a 0 (media 0) y la varianza a 1 (normalizar contraste). 

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/c6e966b5-13da-44f1-9274-11bf59f9f6b8" />
</p>

Se utilizará el producto escalar obteniendo el coseno del ángulo entre ambos vectores. Debido a eso, los valores dados estarán entre -1 y 1 (para evitar respuestas elevadas). 

NCC no es invariante ni a escala ni a rotación.


### 📝 Mini resumen

- Buscamos la similitud entre 2 imágenes (un patrón/ventana y una imagen completa).

### ➡️ Siguiente lectura recomendada

Continúa con [5.2. Proceso](#5-2-proceso).

<a id="5-2-proceso"></a>

## 5.2. Proceso



La máscara utilizada será la imagen que queremos encontrar. Se irá colocando dicha máscara sobre todos los pixeles de la imagen completa. Al aplicar convolución, cuando todos los pixeles de la máscara sean iguales a todos los pixeles de la imagen completa donde se sitúa la máscara, a ese pixel se le dará un valor de 1 (significando que son iguales).


### 📝 Mini resumen

- La máscara utilizada será la imagen que queremos encontrar.

### ➡️ Siguiente lectura recomendada

Continúa con [5.3. Ejemplos](#5-3-ejemplos).

<a id="5-3-ejemplos"></a>

## 5.3. Ejemplos



Buscamos la segunda imagen en la primera imagen:

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/a1974fb5-b5b8-4479-981e-7177e8de7973" />
</p>


### 📝 Mini resumen

- Buscamos la segunda imagen en la primera imagen:


## 📝 Mini resumen del apartado 5

- **5.1. Explicación**
- **5.2. Proceso**
- **5.3. Ejemplos**

<a id="6-transformada-de-fourier"></a>

# 6. Transformada de Fourier

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25094119/Tema.4.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Documentación oficial para filtrado, gradientes, morfología, umbralización, histogramas y contornos.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Tutoriales oficiales de la biblioteca y sus módulos de visión.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general para procesamiento, segmentación, características y reconocimiento.


## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    A["6. Transformada de Fourier"]
    A --> S1["6.1. Explicación"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#6-1-explicacion" "Ir a 6.1. Explicación"
    A --> S2["6.2. Propiedades"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#6-2-propiedades" "Ir a 6.2. Propiedades"
    A --> S3["6.3. Transformada de Fourier Rápida"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas#6-3-transformada-de-fourier-rapida" "Ir a 6.3. Transformada de Fourier Rápida"
```


<a id="6-1-explicacion"></a>

## 6.1. Explicación



Pasamos del dominio temporal/espacial al dominio frecuencial. Tendremos en un principio una onda formada por otras ondas con distintas amplitudes y frecuencias. Con la transformada de Fourier obtendremos las amplitudes, las frecuencias y los desfases de dichas ondas.


### 📝 Mini resumen

- Pasamos del dominio temporal/espacial al dominio frecuencial.

### ➡️ Siguiente lectura recomendada

Continúa con [6.2. Propiedades](#6-2-propiedades).

<a id="6-2-propiedades"></a>

## 6.2. Propiedades



- Separabilidad: Para el cálculo de la transformada 2D, se puede realizar la transformada en uno de los ejes y después en otro.

- Translación:

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/fbbae6c2-97a5-4dc3-907f-c07744fa6288" />
</p>

- Periodicidad y Simetría: Siendo " $`𝑀`$` " y " `$`𝑁`$ " el número de valores de ambos ejes.

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/70f95b2a-fe32-4e66-8eda-9c272220655e" />
</p>

- Rotación: Una rotación en la transformada es también producida en la imagen normal.

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/c83dd8a0-aa00-4475-9be2-ce36c73efb3e" />
</p>

- Linealidad:

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/41c66bbe-ff2d-400c-a191-c0387adf67d9" />
</p>

- Convolución:

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/65263b4e-0eee-4895-9fb1-687d8525703c" />
</p>

- Laplaciano: Se emplea para delimitar los bordes de una imagen.

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/5dd5de26-15b3-49b0-8ff4-7dc6ee0ed9a0" />
</p>


### 📝 Mini resumen

- Este subapartado desarrolla 6.2. Propiedades.

### ➡️ Siguiente lectura recomendada

Continúa con [6.3. Transformada de Fourier Rápida](#6-3-transformada-de-fourier-rapida).

<a id="6-3-transformada-de-fourier-rapida"></a>

## 6.3. Transformada de Fourier Rápida



Sabiendo que:

<p align="center">
   <img height="50" alt="image" src="https://github.com/user-attachments/assets/c9692fae-fdf5-469d-b059-52cd24cb406d" />
</p>

### 📝 Mini resumen

- Sabiendo que:


## 📝 Mini resumen del apartado 6

- **6.1. Explicación**
- **6.2. Propiedades**
- **6.3. Transformada de Fourier Rápida**

---

## 🔗 Conexiones de la hoja

| Destino | Relación |
|---|---|
| [Procesamiento de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes) | Continuación o concepto directamente relacionado con esta hoja. |
| [Segmentación de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Segmentación-de-Imágenes) | Continuación o concepto directamente relacionado con esta hoja. |
| [Reconstrucción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconstrucción-3D) | Continuación o concepto directamente relacionado con esta hoja. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Fuente canónica para álgebra, transformaciones y herramientas matemáticas generales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fuente canónica para detalles generales de Python, C++ y organización de código. |

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)  
[🌐 Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
