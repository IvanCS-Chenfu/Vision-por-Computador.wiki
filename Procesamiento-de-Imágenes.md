<a id="inicio"></a>

# Procesamiento de Imágenes

> Desarrolla ruido, suavizado, realce y detección de discontinuidades, manteniendo la explicación histórica y conectándola con las operaciones de OpenCV.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | Procesamiento de Imágenes |
| Nivel | Básico → Intermedio |
| Requisitos | Imagen digital y convolución |
| Herramientas | OpenCV imgproc |
| Repositorio práctico | [Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) |
| Aplicaciones | Percepción, procesamiento visual, geometría y robótica según el contenido de la hoja |

---

## 🧭 Antes de leer esta página

Para aprovechar la hoja conviene tener presentes los conceptos relacionados que ya están desarrollados en el ecosistema. La teoría transversal se enlaza en lugar de duplicarse.

- [Herramientas Matemáticas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas)
- [Segmentación de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Segmentación-de-Imágenes)
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — cuando aparezcan cambios de sistema de referencia, poses u homografías.

---

<a id="indice"></a>

## 📑 Índice

- [1. Ruidos en la Imagen](#1-ruidos-en-la-imagen)
  - [1.1. Objetivo](#1-1-objetivo)
  - [1.2. Fuentes de Ruido](#1-2-fuentes-de-ruido)
  - [1.3. Tipos de Ruido](#1-3-tipos-de-ruido)
- [2. Suavizado de Imágenes](#2-suavizado-de-imagenes)
  - [2.1. Dominio Espacial](#2-1-dominio-espacial)
  - [2.2. Dominio Frecuencial](#2-2-dominio-frecuencial)
- [3. Realce de Imágenes](#3-realce-de-imagenes)
  - [3.1. Explicación](#3-1-explicacion)
  - [3.2. Transformaciones Básicas](#3-2-transformaciones-basicas)
  - [3.3. Igualación de Histograma](#3-3-igualacion-de-histograma)
  - [3.4. Especificación de Histograma](#3-4-especificacion-de-histograma)
  - [3.5. Realce Local](#3-5-realce-local)
  - [3.6. Dominio Frecuencial](#3-6-dominio-frecuencial)
- [4. Detección de Discontinuidades](#4-deteccion-de-discontinuidades)
  - [4.1. Explicación](#4-1-explicacion)
  - [4.2. Derivada](#4-2-derivada)
  - [4.3. Gradiente](#4-3-gradiente)
  - [4.4. Laplaciana](#4-4-laplaciana)
  - [4.5. Algoritmo de Canny](#4-5-algoritmo-de-canny)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    ROOT["Procesamiento de Imágenes"]
    ROOT --> S1["1. Ruidos en la Imagen"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#1-ruidos-en-la-imagen" "Ir a 1. Ruidos en la Imagen"
    ROOT --> S2["2. Suavizado de Imágenes"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#2-suavizado-de-imagenes" "Ir a 2. Suavizado de Imágenes"
    ROOT --> S3["3. Realce de Imágenes"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#3-realce-de-imagenes" "Ir a 3. Realce de Imágenes"
    ROOT --> S4["4. Detección de Discontinuidades"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#4-deteccion-de-discontinuidades" "Ir a 4. Detección de Discontinuidades"
```

---

<a id="1-ruidos-en-la-imagen"></a>

# 1. Ruidos en la Imagen

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25095445/Tema.5.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Documentación oficial para filtrado, gradientes, morfología, umbralización, histogramas y contornos.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Tutoriales oficiales de la biblioteca y sus módulos de visión.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general para procesamiento, segmentación, características y reconocimiento.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Ruidos en la Imagen"]
    A --> S1["1.1. Objetivo"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#1-1-objetivo" "Ir a 1.1. Objetivo"
    A --> S2["1.2. Fuentes de Ruido"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#1-2-fuentes-de-ruido" "Ir a 1.2. Fuentes de Ruido"
    A --> S3["1.3. Tipos de Ruido"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#1-3-tipos-de-ruido" "Ir a 1.3. Tipos de Ruido"
```


<a id="1-1-objetivo"></a>

## 1.1. Objetivo



Mejorar la imagen inicial para evitar problemas y mejorar a la hora de procesarla. Se puede realizar tanto en espacial como en el dominio frecuencial.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/e275fc00-5fee-43b2-914f-092283455cf9" />
</p>


### 📝 Mini resumen

- Mejorar la imagen inicial para evitar problemas y mejorar a la hora de procesarla.

### ➡️ Siguiente lectura recomendada

Continúa con [1.2. Fuentes de Ruido](#1-2-fuentes-de-ruido).

<a id="1-2-fuentes-de-ruido"></a>

## 1.2. Fuentes de Ruido



- Adquisición: Depende de la calidad y temperatura alcanzada por el CCD empleado.

- Transmisión: Interferencias durante la transmisión.

- Ambiental: Partículas en el entorno.


### 📝 Mini resumen

- Este subapartado desarrolla 1.2. Fuentes de Ruido.

### ➡️ Siguiente lectura recomendada

Continúa con [1.3. Tipos de Ruido](#1-3-tipos-de-ruido).

<a id="1-3-tipos-de-ruido"></a>

## 1.3. Tipos de Ruido



- Ruido Blanco (espectro de Fourier uniforme).
   - Gaussiano.
   - Gamma.
   - Exponencial.
   - Uniforme.
   - Impulso ("Salt and Pepper").

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/a0335c68-eb97-4793-9719-b64e43dad355" />
</p>

- Ruido Periódico Espacial

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/26fa15f8-7463-4813-bb72-f94d0c22bc27" />
</p>


### 📝 Mini resumen

- Este subapartado desarrolla 1.3. Tipos de Ruido.


## 📝 Mini resumen del apartado 1

- **1.1. Objetivo**
- **1.2. Fuentes de Ruido**
- **1.3. Tipos de Ruido**

<a id="2-suavizado-de-imagenes"></a>

# 2. Suavizado de Imágenes

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25095445/Tema.5.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Documentación oficial para filtrado, gradientes, morfología, umbralización, histogramas y contornos.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Tutoriales oficiales de la biblioteca y sus módulos de visión.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general para procesamiento, segmentación, características y reconocimiento.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. Suavizado de Imágenes"]
    A --> S1["2.1. Dominio Espacial"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#2-1-dominio-espacial" "Ir a 2.1. Dominio Espacial"
    A --> S2["2.2. Dominio Frecuencial"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#2-2-dominio-frecuencial" "Ir a 2.2. Dominio Frecuencial"
```


<a id="2-1-dominio-espacial"></a>

## 2.1. Dominio Espacial

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.1. Dominio Espacial"]
    A --> I1["2.1.1. Filtros de Media"]
    A --> I2["2.1.2. Filtrado Gaussiano"]
    A --> I3["2.1.3. Filtros Estadísticos"]
    A --> I4["2.1.4. Filtros Adaptables"]
    A --> I5["2.1.5. Promediado de Imágenes"]
```

### 2.1.1. Filtros de Media
- Aritmética: Se realiza una convolución con una máscara en la que todas sus celdas sean iguales y su suma sea igual a 1.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/f77da63e-ab62-401e-8a8a-e49ca4028bbc" />
</p>

- Aritmética Modificada: Se aplica solo en ciertos píxeles que cumplan una condición.

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/ee6d6e93-d98d-437f-be5c-6b8755a8dde8" />
</p>

### 2.1.2. Filtrado Gaussiano
La máscara empleada no tiene todas sus celdas iguales, sino que le da más valor a las céntricas como si de una campana de gauss se tratase. El tamaño depende de "\sigma"

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/a6151b99-2f64-4889-b6bb-b0a8080eac00" />
</p>

La gaussiana en 2 dimensiones es separable. Esto es útil para reducir el costo.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/16831d3c-bb07-4f3e-9244-33b133375cd8" />
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/b235079d-2ad7-41d3-b607-4e1364a8f911" />
</p>

### 2.1.3. Filtros Estadísticos
- Mediana: Colocas tanto un pixel como los de su alrededor de menor a mayor. De esa lista, eliges la del centro.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/01f03a50-9b56-463d-b8b3-ab3e1b3a8e7f" />
</p>

### 2.1.4. Filtros Adaptables

Dependiendo del entorno de vecindad de un píxel se le aplicará un filtro u otro.

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/6fc2f0af-1c11-47e6-bb91-da289aaa434e" />
</p>

- $`f(x,y)`$` : el valor de gris de un píxel situado en `$`(x, y)`$ .
- $`\sigma_\eta^2`$ : varianza del ruido en la imagen.
- $`\sigma_L^2`$` : varianza de los pixeles en un entorno de vecindad de `$`(x, y)`$ .
- $`m_L`$ : media de los pixeles en el entorno de vecindad.
   - Para evitar valores negativos, si $`\sigma_\eta^2 > \sigma_L^2 \rightarrow \sigma_\eta^2 = \sigma_L^2 \rightarrow f(x,y) = m_L`$ .

### 2.1.5. Promediado de Imágenes
Se obtienen "N" imágenes de la misma forma. Cada una de estas imágenes tendrá un ruido diferente, pero mantendrán la esencia de la foto. Al hacer una media entre todas las fotos obtendremos esa esencia sin errores.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/ec509919-0e45-46ed-ae88-aba866208f7f" />
</p>


### 📝 Mini resumen

- La máscara empleada no tiene todas sus celdas iguales, sino que le da más valor a las céntricas como si de una campana de gauss se tratase.

### ➡️ Siguiente lectura recomendada

Continúa con [2.2. Dominio Frecuencial](#2-2-dominio-frecuencial).

<a id="2-2-dominio-frecuencial"></a>

## 2.2. Dominio Frecuencial

Pasaremos nuestra imagen al dominio frecuencial, le aplicaremos un filtro (normalmente tendremos que centrar la imagen) y devolveremos la imagen al dominio espacial.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.2. Dominio Frecuencial"]
    A --> I1["2.2.1. Filtros Paso Bajo"]
    A --> I2["2.2.2. Filtros Rechazo Banda"]
    A --> I3["2.2.3. Otros Filtros"]
```

<p align="center">
   <img height="325" alt="image" src="https://github.com/user-attachments/assets/da080cb5-7c1f-4000-a669-296de07a769e" />
</p>

### 2.2.1. Filtros Paso Bajo
- Ideal

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/bf6e1303-f12d-48f1-839e-3e06d909ce3d" />
</p>

- Butterworth

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/39e57a6d-e6cf-4242-b874-877b056813a9" />
</p>

### 2.2.2. Filtros Rechazo Banda
- Ideal

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/cb81763b-5915-4488-80bc-19999967cdcd" />
</p>

- Butterworth

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/07ab3241-76c6-4d9d-95ba-25299a55e579" />
</p>

### 2.2.3. Otros Filtros
Se pueden aplicar filtros no centrados en la imagen:

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/3886a2eb-094b-419d-b1c6-a90e196d2e0f" />
</p>


### 📝 Mini resumen

- Pasaremos nuestra imagen al dominio frecuencial, le aplicaremos un filtro (normalmente tendremos que centrar la imagen) y devolveremos la imagen al dominio espacial.


## 📝 Mini resumen del apartado 2

- **2.1. Dominio Espacial**
- **2.2. Dominio Frecuencial**

<a id="3-realce-de-imagenes"></a>

# 3. Realce de Imágenes

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25095445/Tema.5.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Documentación oficial para filtrado, gradientes, morfología, umbralización, histogramas y contornos.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Tutoriales oficiales de la biblioteca y sus módulos de visión.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general para procesamiento, segmentación, características y reconocimiento.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Realce de Imágenes"]
    A --> S1["3.1. Explicación"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#3-1-explicacion" "Ir a 3.1. Explicación"
    A --> S2["3.2. Transformaciones Básicas"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#3-2-transformaciones-basicas" "Ir a 3.2. Transformaciones Básicas"
    A --> S3["3.3. Igualación de Histograma"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#3-3-igualacion-de-histograma" "Ir a 3.3. Igualación de Histograma"
    A --> S4["3.4. Especificación de Histograma"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#3-4-especificacion-de-histograma" "Ir a 3.4. Especificación de Histograma"
    A --> S5["3.5. Realce Local"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#3-5-realce-local" "Ir a 3.5. Realce Local"
    A --> S6["3.6. Dominio Frecuencial"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#3-6-dominio-frecuencial" "Ir a 3.6. Dominio Frecuencial"
```


<a id="3-1-explicacion"></a>

## 3.1. Explicación



Aumenta el contraste redistribuyendo los niveles de grises de una imagen.

### 📝 Mini resumen

- Aumenta el contraste redistribuyendo los niveles de grises de una imagen.

### ➡️ Siguiente lectura recomendada

Continúa con [3.2. Transformaciones Básicas](#3-2-transformaciones-basicas).

<a id="3-2-transformaciones-basicas"></a>

## 3.2. Transformaciones Básicas



Aplicar LUTs.

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/7c1bd3a9-18d1-4d39-9b5f-4f9d07b1f42b" />
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/9c5e326f-c583-4d46-9968-d0c276a428d6" />
</p>




### 📝 Mini resumen

- Aplicar LUTs.

### ➡️ Siguiente lectura recomendada

Continúa con [3.3. Igualación de Histograma](#3-3-igualacion-de-histograma).

<a id="3-3-igualacion-de-histograma"></a>

## 3.3. Igualación de Histograma



Igualación de Histograma: Se intenta aprovechar todo el rango de niveles de grises. Si un histograma está muy centrado a la izquierda (imagen muy oscura) o a la derecha (imagen muy clara) se intentan repartir por todo el rango de grises.

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/07c20340-267d-4a81-812b-524a9c92b43b" />
</p>

Crearemos una LUT explicita para la imagen que queremos realizar. Esta LUT se realizará de la siguiente forma:
- Normalizar el histograma: Dividir el histograma entre su número de elementos con el fin de tener una función de densidad (la suma de todos los elementos nuevos es igual a 1).

- Suma acumulada de todos los elementos del histograma normalizado: Esto realizará una LUT que vaya de "0" a "1", que no sea multievaluada y que sea monótona creciente.

- Multiplicar la LUT por 255.


### 📝 Mini resumen

- Igualación de Histograma: Se intenta aprovechar todo el rango de niveles de grises.

### ➡️ Siguiente lectura recomendada

Continúa con [3.4. Especificación de Histograma](#3-4-especificacion-de-histograma).

<a id="3-4-especificacion-de-histograma"></a>

## 3.4. Especificación de Histograma



Queremos que una imagen tenga un histograma específico. 

- Utilizaremos otra imagen la cual tenga el histograma que nosotros queremos.

- Mediante el método de igualación de histograma crearemos dos imágenes igualadas (la de la imagen con el histograma requerido y la de nuestra imagen).

- Utilizaremos la inversa de la LUT que hemos aplicado a la imagen con el histograma requerido. Esta se aplicará sobre la imagen igualada proveniente de nuestra imagen inicial.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/3886a2eb-094b-419d-b1c6-a90e196d2e0f" />
</p>


### 📝 Mini resumen

- Queremos que una imagen tenga un histograma específico.

### ➡️ Siguiente lectura recomendada

Continúa con [3.5. Realce Local](#3-5-realce-local).

<a id="3-5-realce-local"></a>

## 3.5. Realce Local



Aplicamos lo anterior pero solo a una zona de la imagen
- Si hay mucho contraste me quedo con la media y si hay poco contraste le doy más contraste.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/2c9f721d-4979-4794-a6eb-c629d7983b2c" />
</p>

- Aumento de nitidez: Tengo una imagen, la suavizo, la resto por la imagen original, entonces, le sumo a la imagen original la resta.


### 📝 Mini resumen

- Aplicamos lo anterior pero solo a una zona de la imagen

### ➡️ Siguiente lectura recomendada

Continúa con [3.6. Dominio Frecuencial](#3-6-dominio-frecuencial).

<a id="3-6-dominio-frecuencial"></a>

## 3.6. Dominio Frecuencial



Los contornos y cambios abruptos se asocian con las altas frecuencias. Si queremos realzar los contornos de una imagen podremos utilizar filtros paso alto.


### 📝 Mini resumen

- Los contornos y cambios abruptos se asocian con las altas frecuencias.


## 📝 Mini resumen del apartado 3

- **3.1. Explicación**
- **3.2. Transformaciones Básicas**
- **3.3. Igualación de Histograma**
- **3.4. Especificación de Histograma**
- **3.5. Realce Local**
- **3.6. Dominio Frecuencial**

<a id="4-deteccion-de-discontinuidades"></a>

# 4. Detección de Discontinuidades

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25095445/Tema.5.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Documentación oficial para filtrado, gradientes, morfología, umbralización, histogramas y contornos.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Tutoriales oficiales de la biblioteca y sus módulos de visión.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general para procesamiento, segmentación, características y reconocimiento.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Detección de Discontinuidades"]
    A --> S1["4.1. Explicación"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#4-1-explicacion" "Ir a 4.1. Explicación"
    A --> S2["4.2. Derivada"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#4-2-derivada" "Ir a 4.2. Derivada"
    A --> S3["4.3. Gradiente"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#4-3-gradiente" "Ir a 4.3. Gradiente"
    A --> S4["4.4. Laplaciana"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#4-4-laplaciana" "Ir a 4.4. Laplaciana"
    A --> S5["4.5. Algoritmo de Canny"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes#4-5-algoritmo-de-canny" "Ir a 4.5. Algoritmo de Canny"
```


<a id="4-1-explicacion"></a>

## 4.1. Explicación



Las discontinuidades son representadas por pixeles en los que alrededor suyo existe una variación brusca en los niveles de grises. Las discontinuidades no son perfectas (escalón), sino que se realizan de forma gradual. Para realizar una buena detección de la discontinuidad deberemos eliminar el ruido en un principio.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/2862c188-4d58-4e1d-baf3-daa388ee2ba7" />
</p>

En la detección de discontinuidades hay 3 problemas típicos: Errores en la detección (falsos positivos y falsos negativos), errores en la localizacion y múltiples respuestas para un mismo borde.

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/3c92ac94-ebe4-4e75-b149-7f5bca1b36e6" />
</p>


### 📝 Mini resumen

- Las discontinuidades son representadas por pixeles en los que alrededor suyo existe una variación brusca en los niveles de grises.

### ➡️ Siguiente lectura recomendada

Continúa con [4.2. Derivada](#4-2-derivada).

<a id="4-2-derivada"></a>

## 4.2. Derivada



Proporciona información de la velocidad de variación de los niveles de grises. El ruido afecta demasiado. Al tratarse de imágenes, todas las derivadas son discretas y se aproximan por diferencias.

- Primera Derivada: Es "0" en las regiones con intensidad constante y tiene un valor constante en la transición de intensidad. (La discontinuidad es el máximo).

- Segunda Derivada: Es "0" en todos los puntos menos al comienzo y al final de una transición. (La discontinuidad es un paso por cero de un máximo a un mínimo relativo y viceversa)

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/0d240f75-818a-4f19-9714-e5f97b9e6ea7" />
</p>


### 📝 Mini resumen

- Proporciona información de la velocidad de variación de los niveles de grises.

### ➡️ Siguiente lectura recomendada

Continúa con [4.3. Gradiente](#4-3-gradiente).

<a id="4-3-gradiente"></a>

## 4.3. Gradiente



Vector formado por las derivadas parciales. Su dirección apunta a la máxima variación de los niveles de grises (perpendicular a la dirección de la discontinuidad). Son interesantes el módulo y la dirección del vector gradiente.

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/58aeb25e-3833-4f34-8d70-e339594baf92" />
</p>

Procedimiento: Tenemos una imagen normal y aplicando la máscara gradiente obtenemos la imagen gradiente. Vemos que valores superan un umbral, los volvemos a "1" y todos los demás los volvemos a "0" obteniendo una imagen binaria ("1" representa discontinuidad y "0" no). Finalmente adelgazamos los píxeles haciendo que nuestra discontinuidad sea del tamaño de 1 píxel.

<p align="center">
   <img height="325" alt="image" src="https://github.com/user-attachments/assets/7758f3da-9747-4e99-9edf-2b8968821834" />
</p>

Tipos de Máscara Gradiente: Relación inmunidad ante el ruido, coste computacional y precisión de la localización. Cuanto mayor es el tamaño menor es la inmunidad ante el ruido y la precisión, pero mayor es el coste. Por otro lado, por convolución podremos obtener una máscara que suavice y a la vez detecte discontinuidades.

- Diferencia: Poco coste computacional pero sensible al ruido.

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/b9d38a8c-f339-4ae6-b30c-74d00d4b0e9c" />
</p>

- Operador de PreWitt: Mayor coste computacional pero más inmune al ruido.

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/38a007d5-378b-4e5e-a501-c57670f29f68" />
</p>

- Operador de Sobel

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/4b17c02f-d556-475b-afe4-affcbc25ff23" />
</p>

- Operador de Frei-Chen

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/5da56f52-2131-4e89-9281-42125395147e" />
</p>

- Suavizar y encontrar Discontinuidades: Existen 2, con media y con gausiana (DroG). DroG (Diferencia de Gauusianas) es separable

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/91b5d66b-bd9e-4dd3-ae0a-ee01c75986af" />
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/94e838e0-4aad-44fc-b71d-c278b7ad4bfb" />
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/9d1fd656-2942-4b3f-87e8-760d28b44a03" />
</p>

Adelgazamiento: Me sitúo en un píxel y miro la dirección del vector gradiente en ese punto. Si el módulo de su vector gradiente es menor que alguno de sus dos vecinos en la dirección del gradiente, lo ponemos a "0". Solo detecta un píxel por borde (no hay problema de múltiple respuesta)

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/7139977e-9203-4a7e-a617-0cdb41875851" />
</p>


### 📝 Mini resumen

- Vector formado por las derivadas parciales.

### ➡️ Siguiente lectura recomendada

Continúa con [4.4. Laplaciana](#4-4-laplaciana).

<a id="4-4-laplaciana"></a>

## 4.4. Laplaciana



Prácticamente igual que lo anterior, pero utilizando la segunda derivada en vez de la primera. No es un vector así que no obtendremos información acerca de la dirección del contorno. Extremadamente sensible al ruido. Al ser la segunda derivada, se necesita un algoritmo que detecte los pasos por 0.

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/5e5c4d8f-8aea-4ad1-b457-242ad8c48796" />
</p>

Tipos de Máscara:
- 4 vecinos

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/252ec46b-a14f-4464-9add-f603113b754d" />
</p>

- 8 Vecinos

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/7d6ada0d-ba72-4113-8e0e-920d686647ae" /></p>
</p>

Como es muy sensible al ruido, se suavizaa y se encuentran discontinuidades mediante el laplaciano de la gaussiana (LoG):

<p align="center">
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/0b3e0998-6ce7-4409-8d58-70fecfd32390" />
   <img height="225" alt="image" src="https://github.com/user-attachments/assets/857c2349-9d65-491f-aff7-adfbf2426c39" />
</p>

LoG no es separable y es costoso computacionalmente. Debido a eso existe una aproximación restando 2 gaussianas (DoG). El ratio $`\sigma_1 / \sigma_2 = 1.6`$ es la mejor aproximación del LoG.

<p align="center">
   <img width="328" height="256" alt="image" src="https://github.com/user-attachments/assets/8bac5495-42fc-4585-b556-60ec9d5d4d19" />
</p>

Dominio Frecuencial:

<p align="center">
   <img height="75" alt="image" src="https://github.com/user-attachments/assets/62d7bdff-9df2-4d13-b0bb-1a919651eb8c" />
</p>



### 📝 Mini resumen

- Prácticamente igual que lo anterior, pero utilizando la segunda derivada en vez de la primera.

### ➡️ Siguiente lectura recomendada

Continúa con [4.5. Algoritmo de Canny](#4-5-algoritmo-de-canny).

<a id="4-5-algoritmo-de-canny"></a>

## 4.5. Algoritmo de Canny



El algoritmo completo sigue estos 3 pasos:

- Cálculo del gradiente (intensidad y dirección): Se calcula el gradiente usando DroG (suavizando y derivando). 
- Supresión de no-máximos: Se adelgaza utilizando la dirección del gradiente (como se ha explicado anteriormente).
- Umbralización con histéresis: Se utiliza histéresis ya que queremos los puntos cuyo gradiente sea máximo pero prevenir la desconexión del contorno. Los bordes que superan el umbral fuerte, se mantienen. Los bordes que están entre ambos umbrales pero están conectados a píxeles fuertes, se mantienen. Los píxeles que están entre los dos umbrales pero no se conectan a píxeles fuertes, se eliminan. Los píxeles menores al umbral menor, se eliminan.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/b5378117-f031-4963-8889-063953138641" />
</p>

### 📝 Mini resumen

- El algoritmo completo sigue estos 3 pasos:


## 📝 Mini resumen del apartado 4

- **4.1. Explicación**
- **4.2. Derivada**
- **4.3. Gradiente**
- **4.4. Laplaciana**
- **4.5. Algoritmo de Canny**

---

## 🔗 Conexiones de la hoja

| Destino | Relación |
|---|---|
| [Herramientas Matemáticas](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Herramientas-Matemáticas) | Continuación o concepto directamente relacionado con esta hoja. |
| [Segmentación de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Segmentación-de-Imágenes) | Continuación o concepto directamente relacionado con esta hoja. |
| [Detección de Keypoints](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Detección-de-Keypoints) | Continuación o concepto directamente relacionado con esta hoja. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Fuente canónica para álgebra, transformaciones y herramientas matemáticas generales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fuente canónica para detalles generales de Python, C++ y organización de código. |

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)  
[🌐 Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
