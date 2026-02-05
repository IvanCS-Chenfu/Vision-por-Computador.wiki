# Índice

- [1. Obtener Distancia con Imágenes](#1-Obtener-Distancia-con-Imágenes)

- [2. Imagen Digitalizada](#2-Imagen-Digitalizada)
   - [2.1. Blanco y Negro](#21-Blanco-y-Negro)
   - [2.2. Color](#22-Color)

- [3. Factores que Intervienen en una Imágen](#3-Factores-que-Intervienen-en-una-Imágen)
   - [3.1. Al Obtener la Imagen](#31-Al-Obtener-la-Imagen)
   - [3.2. Al Procesar la Imagen](#32-Al-Procesar-la-Imagen)

- [4. Etapas de un Proceso de Visión por Computador](#4-Etapas-de-un-Proceso-de-Visión-por-Computador)
 
# 1. Obtener Distancia con Imágenes
- Error: Plasma una imagen 2D de un espacio 3D. No tenemos profundidad.
- Solución: Si ponemos dos cámaras separadas, realizamos 2 fotos y nos enfocamos en el mismo objeto en ambas fotos, si sabemos la distancia entre ambas cámaras podremos saber la distancia a la que las cámaras están de dicho objeto.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/254cbf06-c933-42a1-8aa7-d8747c2c134a" />
</p>

# 2. Imagen Digitalizada
## 2.1. Blanco y Negro
- Cámara: El sensor utilizado es sensible a la cantidad de luz que entra. Si entra poca luz (píxel negro), la señal dada es pequeña. Si entra mucha luz (píxel blanco), la señal dada es alta.

- Explicación Digital: Se divide la imagen en Pixeles. A cada píxel se le asigna un valor desde el 0 (ausencia de luz o negro absoluto) al 255 (luz máxima o blanco absoluto). Finalmente se crea una matriz bidimensional (cada celda representa a un píxel) en la cual se escriben dichos valores.

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/19f152bf-e8c2-4093-874d-9c730b5c42df" />
</p>

## 2.2. Color
- Cámara: El sensor utilizado es sensible a la cantidad de rojo, azul y verde que entra. Esto se puede conseguir de varias formas las cuales veremos en [Asquisición de Imágenes]().

- Explicación Digital: El mecanismo es prácticamente igual que utilizando. Como la cámara es sensible a 3 colores en vez de a la cantidad de luz, en vez de tener un valor para cada pixel tendremos 3 valores (tendremos finalmente 3 matrices bidimensionales para cada imagen).

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/23f5d2e6-5e92-4cc2-8b62-8c02ce3149a5" />
</p>

# 3. Factores que Intervienen en una Imágen
## 3.1. Al Obtener la Imagen
## 3.2. Al Procesar la Imagen
# 4. Etapas de un Proceso de Visión por Computador