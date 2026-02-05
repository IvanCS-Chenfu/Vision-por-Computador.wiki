# Índice

- [1. Segmentación](#1-Segmentación)
   - [1.1. Explicación](#11-Explicación)

- [2. Técnicas de Segmentación](#2-Técnicas-de-Segmentación)
   - [2.1. Basadas en Frontera](#21-Basadas-en-Frontera)
   - [2.2. Mediante Umbralización](#22-Mediante-Umbralización)
   - [2.3. Basadas en Regiones](#23-Basadas-en-Regiones)
   - [2.4. Regiones de Interés](#24-Regiones-de-Interés)


# 1. Segmentación
## 1.1. Explicación

Proceso el cual divide una imagen en regiones cuyos píxeles poseen atributos similares. Nos encontramos ya en el nivel medio del procesamiento de imágenes.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/e275fc00-5fee-43b2-914f-092283455cf9" />
</p>

# 2. Técnicas de Segmentación
## 2.1. Basadas en Frontera
### 2.1.1. Seguimiento de Contornos
Seleccionamos un punto arbitrario de la frontera.

Incorporamos pixeles a los puntos anteriores: El siguiente píxel tiene que cumplir 3 condiciones de similitud con el píxel anterior.7

- Conectividad: nivel de gris similar (que la resta sea menor a un umbral).

- Vector gradiente: magnitud y dirección similar (que la resta sea menor a un umbral).

Veremos si a 45º, 90º y 135º respecto a la dirección del vector gradiente, el píxel cumple las condiciones de similitud.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/e275fc00-5fee-43b2-914f-092283455cf9" />
</p>

Selección del siguiente punto: Entre los candidatos anteriores se selecciona aquél con el gradiente máximo. Si no hay candidatos, se salta a un píxel más alejado. Finalmente volveremos al paso anterior para obtener el
siguiente píxel.

Si se vuelve al punto inicial o si no se consiguen incorporar nuevos píxeles, se termina el proceso.

### 2.1.2. Transformada de Hough
Útil para obtener rectas y círculos de la imagen.

- Rectas: Sabemos que la ecuación de la recta es la siguiente:

$$
y = a * x + b
$$

Queremos saber cuales son los valores de "a" y "b" de nuestra recta teniendo varios píxeles. Para ello pasaremos cada píxel al espacio de Hough:

$$
b = -a *x + y
$$

Esto hace que cada píxel (x, y) sea una recta en el espacio de Hough. Si varios pixeles pertenecen a la misma recta, las rectas equivalentes en el espacio de Hough cortarán en un punto (a, b).

Lo único malo de esta técnica es que las rectas perpendiculares hacen que "a" tienda a infinito. Por eso se utilizan coordenadas polares.

$$
b = -a *x + y
$$
Ahora, cada punto será representado por una sinusoide en el
espacio de Hough. Si varias sinusoides cortan en un mismo
punto pertenecen a la misma recta.
## 2.2. Mediante Umbralización
### 2.2.1. Global Básica
### 2.2.2. Global Óptima (OTSU)
### 2.2.3. Adaptativa Básica
### 2.2.4. Adaptativa Estadística
### 2.2.5. Basada en Frontera
### 2.2.6. Conexión de Regiones

## 2.3. Basadas en Regiones
### 2.3.1. Crecimiento de Regiones
### 2.3.2. División y Fusión de Regiones
### 2.3.3. Algoritmo de las K-Medias
### 2.3.4. Agrupación en SuperPíxeles

## 2.4. Regiones de Interés

# [Bibliografía](https://github.com/user-attachments/files/25095730/Tema.6.pdf)
