# Índice

- [1. Obtener Distancia con Imágenes](#1-Obtener-Distancia-con-Imágenes)

- [2. Imagen Digitalizada](#2-Imagen-Digitalizada)
   - [2.1. Blanco y Negro](#21-Blanco-y-Negro)
   - [2.2. Color](#22-Color)

- [3. Factores que Intervienen en una Imágen](#3-Factores-que-Intervienen-en-una-Imágen)
   - [3.1. Al Obtener la Imagen](#31-Al-Obtener-la-Imagen)
   - [3.2. Al Procesar la Imagen](#32-Al-Procesar-la-Imagen)

- [4. Etapas de un Proceso de Visión por Computador](#4-Etapas-de-un-Proceso-de-Visión-por-Computador)

- [5. Código](#5-Código)
 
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
- Cámara: El sensor utilizado es sensible a la cantidad de rojo, azul y verde que entra. Esto se puede conseguir de varias formas las cuales veremos en [Asquisición de Imágenes](https://github.com/IvanCS-Chenfu/OpenCV/wiki/Adquisici%C3%B3n-de-Im%C3%A1genes#43-De-Estado-S%C3%B3lido).

- Explicación Digital: El mecanismo es prácticamente igual que utilizando. Como la cámara es sensible a 3 colores en vez de a la cantidad de luz, en vez de tener un valor para cada pixel tendremos 3 valores (tendremos finalmente 3 matrices bidimensionales para cada imagen).

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/23f5d2e6-5e92-4cc2-8b62-8c02ce3149a5" />
</p>

# 3. Factores que Intervienen en una Imágen
## 3.1. Al Obtener la Imagen

- Iluminación de la Escena.
- La Geometría del Objeto.
- Color y Textura del Objeto.
- Distorsión de los Sistemas de Adquisición: En algunas lentes se puede apreciar un error y alargar los extremos al realizar la fotografía (por eso las fotos se hacen desde el centro).
- Ruido Externo.

## 3.2. Al Procesar la Imagen
- Gran Cantidad de Datos: Una imagen muy simple puede ocupar más que 100 páginas de texto.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/ba48b830-7762-419e-ac49-13b866fc6b6d" />
</p>

- Gran Capacidad de Procesamiento: Puede obtener información muy precisa en grandes cantidades y a una gran velocidad. El ojo humano procesa una imagen de forma relativa, sin embargo, un ordenador lo hace de forma absoluta.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/be756e85-37e9-442f-a514-3d08c1e7ad3a" />
</p>

- Espectro de la Luz: Nosotros solo observamos en el espectro visible, sin embargo, una cámara puede ser sensible a cualquier frecuencia del espectro de la luz. 

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/f708e6c6-cc79-42d5-aaf4-cd0cecc3314a" />
</p>

# 4. Etapas de un Proceso de Visión por Computador
- Todos los Niveles

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/0a3589ba-473e-4c59-a254-4cddad870d4e" />
</p>

- Nivel Bajo (Adquisición y Digitalización)

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/9106d3c2-ff6c-49f9-a697-65be21f64724" />
</p>


# [Bibliografía](https://github.com/user-attachments/files/25093461/Tema.1.pdf)


# 5. Código
