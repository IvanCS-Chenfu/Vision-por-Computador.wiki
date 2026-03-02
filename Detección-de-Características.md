# Índice
- [1. SIFT](#1-SIFT)
- [2. SURF](#2-SURF)
- [3. FAST Corner](#3-FAST-Corner)
- [4. BRIEF](#4-BRIEF)
- [5. ORB](#5-ORB)
- [6. Emparejamiento](#6-Emparejamiento)

# 1. SIFT
## 1.1. Introducción
El algoritmo SIFT (Scale-Invariant Feature Transform) es un algoritmo de detección y descripción de características locales en imágenes).

Detecta puntos clabe (keypoints) en una imagen y los describe de manera que sean invariantes a escala, rotación, cambios de iluminación y perspectiva.

## 1.2. Funcionamiento
1. Crea múltiples versiones suavizadas de la imagen usando filtros Gaussianos.

$$
L(x,y,\sigma) = G(x,y,\sigma) *  I(x,y)
$$

- $\sigma$: controla la escala.
- $G$: es el kernel gaussiano.
- $I$: es la imagen.

2. En vez de usar el Laplaciano (costoso), SIFT utiliza una aproximación utilizando DoG (Diferencia de Gaussianas) permitiendo detectar extremos (máximos y mínimos locales).

$$
DoG = L(x,y,\sigma_1) - L(x,y,\sigma_2)
$$

Cada pixel se compara con 8 vecinos de la misma escala (misma imagen), 9 vecinos de la escala superior ($\sigma$ mayor) y 9 vecinos de la escala inferior ($\sigma$ menor). Total 26 vecinos.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/36d8dbd0-f7dc-493e-87cf-a51e0813d6a1" />
</p>

# 2. SURF
# 3. FAST Corner
# 4. BRIEF
# 5. ORB
# 6. Emparejamiento