<a id="inicio"></a>

# Comandos y referencia rápida de OpenCV

> Hoja de consulta práctica que conserva los ejemplos y llamadas de API históricas, ahora organizadas como referencia complementaria a las hojas conceptuales. La teoría principal permanece en las hojas correspondientes.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | Comandos y referencia rápida de OpenCV |
| Nivel | Básico → Intermedio |
| Requisitos | Introducción y procesamiento de imágenes |
| Herramientas | OpenCV 4.x · Python |
| Repositorio práctico | [Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) |
| Aplicaciones | Percepción, procesamiento visual, geometría y robótica según el contenido de la hoja |

---

## 🧭 Antes de leer esta página

Para aprovechar la hoja conviene tener presentes los conceptos relacionados que ya están desarrollados en el ecosistema. La teoría transversal se enlaza en lugar de duplicarse.

- [Introducción a la Visión por Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador)
- [Procesamiento de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes)
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — cuando aparezcan cambios de sistema de referencia, poses u homografías.

---

<a id="indice"></a>

## 📑 Índice

- [1. Cámara](#1-camara)
  - [1.1. Utilizar Cámara [(1_Abrir_Camara.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/1_Abrir_Camara.py)](#1-1-utilizar-camara-1-abrir-camara-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-1-abrir-camara-py)
  - [1.2. Guardar Video [(2_Guardar_Video.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/2_Guardar_Video.py)](#1-2-guardar-video-2-guardar-video-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-2-guardar-video-py)
  - [1.3. Condición](#1-3-condicion)
- [2. Imágenes](#2-imagenes)
  - [2.1. Filtros [(3_Filtros.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/3_Filtros.py)](#2-1-filtros-3-filtros-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-3-filtros-py)
  - [2.2. Dibujos en Imagenes [(4_Figuras_Click.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/4_Figuras_Click.py)](#2-2-dibujos-en-imagenes-4-figuras-click-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-4-figuras-click-py)
  - [2.3. Obtener el Punto Clicado [(4_Figuras_Click.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/4_Figuras_Click.py)](#2-3-obtener-el-punto-clicado-4-figuras-click-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-4-figuras-click-py)
  - [2.4. Binarización de una Imagen](#2-4-binarizacion-de-una-imagen)
  - [2.5. Colores](#2-5-colores)
  - [2.6. Contornos [(8_Detectar_Contornos.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/8_Detectar_Contornos.py)](#2-6-contornos-8-detectar-contornos-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-8-detectar-contornos-py)
  - [2.7. Características](#2-7-caracteristicas)
  - [2.8. Juntar Imágenes [(9_Juntar_Imagenes.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/9_Juntar_Imagenes.py)](#2-8-juntar-imagenes-9-juntar-imagenes-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-9-juntar-imagenes-py)
  - [2.9. Transformar Imágenes [(11_Transformaciones.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/11_Transformaciones.py)](#2-9-transformar-imagenes-11-transformaciones-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-11-transformaciones-py)
- [3. Comunes](#3-comunes)
- [4. Cosas a Futuro](#4-cosas-a-futuro)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    ROOT["Comandos y referencia rápida de OpenCV"]
    ROOT --> S1["1. Cámara"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#1-camara" "Ir a 1. Cámara"
    ROOT --> S2["2. Imágenes"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#2-imagenes" "Ir a 2. Imágenes"
    ROOT --> S3["3. Comunes"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#3-comunes" "Ir a 3. Comunes"
    ROOT --> S4["4. Cosas a Futuro"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#4-cosas-a-futuro" "Ir a 4. Cosas a Futuro"
```

---
<a id="1-camara"></a>

# 1. Cámara

## 📚 Bibliografía y enlaces de interés
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Índice oficial de tutoriales y módulos de OpenCV.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia de operaciones de procesamiento, contornos, umbralización y transformaciones.
- [Repositorio Vision-por-Computador — OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV) — Ejemplos Python/C++ mantenidos junto a la documentación.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Cámara"]
    A --> S1["1.1. Utilizar Cámara (1AbrirCamara.py)"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#1-1-utilizar-camara-1-abrir-camara-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-1-abrir-camara-py" "Ir a 1.1. Utilizar Cámara (1AbrirCamara.py)"
    A --> S2["1.2. Guardar Video (2GuardarVideo.py)"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#1-2-guardar-video-2-guardar-video-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-2-guardar-video-py" "Ir a 1.2. Guardar Video (2GuardarVideo.py)"
    A --> S3["1.3. Condición"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#1-3-condicion" "Ir a 1.3. Condición"
```


<a id="1-1-utilizar-camara-1-abrir-camara-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-1-abrir-camara-py"></a>

## 1.1. Utilizar Cámara [(1_Abrir_Camara.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/1_Abrir_Camara.py)



`cap = cv2.VideoCapture(0)`: Abre la cámara.

`ret, frame = cap.read()`: Obtiene el frame de la cámara y un booleano `ret` que indica si se ha conseguido leer el frame.

`cap.release()`: Necesario para liberar la cámara.


### 📝 Mini resumen

- cap = cv2.VideoCapture(0): Abre la cámara.

### ➡️ Siguiente lectura recomendada

Continúa con [1.2. Guardar Video [(2_Guardar_Video.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/2_Guardar_Video.py)](#1-2-guardar-video-2-guardar-video-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-2-guardar-video-py).

<a id="1-2-guardar-video-2-guardar-video-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-2-guardar-video-py"></a>

## 1.2. Guardar Video [(2_Guardar_Video.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/2_Guardar_Video.py)



`Video = "Nombre.mp4"`: Asignar un nombre al video.

`fourcc = cv2.VideoWriter_fourcc(*"mp4v")`: Asignar formato `mp4` al video.

`fps = 30`: Asignar velocidad de fps al video.

`frame_width = int(cap.get(3))`: Asignar anchura al video.

`frame_height = int(cap.get(4))`: Asignar altura al video.

`out = cv2.VideoWriter(Video, fourcc, fps, (frame_width, frame_height))`: Crear el objeto del video.

`out.write(frame)`: Guardar cada fotograma en el objeto del video.

`out.release()`: Parar la grabación.


### 📝 Mini resumen

- Video = "Nombre.mp4": Asignar un nombre al video.

### ➡️ Siguiente lectura recomendada

Continúa con [1.3. Condición](#1-3-condicion).

<a id="1-3-condicion"></a>

## 1.3. Condición



`cap.isOpened()`: Devuelve "true" cuando la cámara esta abierta.


### 📝 Mini resumen

- cap.isOpened(): Devuelve "true" cuando la cámara esta abierta.


## 📝 Mini resumen del apartado 1

- **1.1. Utilizar Cámara [(1_Abrir_Camara.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/1_Abrir_Camara.py)**
- **1.2. Guardar Video [(2_Guardar_Video.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/2_Guardar_Video.py)**
- **1.3. Condición**

<a id="2-imagenes"></a>

# 2. Imágenes

## 📚 Bibliografía y enlaces de interés
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Índice oficial de tutoriales y módulos de OpenCV.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia de operaciones de procesamiento, contornos, umbralización y transformaciones.
- [Repositorio Vision-por-Computador — OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV) — Ejemplos Python/C++ mantenidos junto a la documentación.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. Imágenes"]
    A --> S1["2.1. Filtros (3Filtros.py)"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#2-1-filtros-3-filtros-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-3-filtros-py" "Ir a 2.1. Filtros (3Filtros.py)"
    A --> S2["2.2. Dibujos en Imagenes (4FigurasClick.py)"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#2-2-dibujos-en-imagenes-4-figuras-click-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-4-figuras-click-py" "Ir a 2.2. Dibujos en Imagenes (4FigurasCli…"
    A --> S3["2.3. Obtener el Punto Clicado (4FigurasClick.py)"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#2-3-obtener-el-punto-clicado-4-figuras-click-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-4-figuras-click-py" "Ir a 2.3. Obtener el Punto Clicado (4Figur…"
    A --> S4["2.4. Binarización de una Imagen"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#2-4-binarizacion-de-una-imagen" "Ir a 2.4. Binarización de una Imagen"
    A --> S5["2.5. Colores"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#2-5-colores" "Ir a 2.5. Colores"
    A --> S6["2.6. Contornos (8DetectarContornos.py)"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#2-6-contornos-8-detectar-contornos-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-8-detectar-contornos-py" "Ir a 2.6. Contornos (8DetectarContornos.py)"
    A --> S7["2.7. Características"]
    click S7 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#2-7-caracteristicas" "Ir a 2.7. Características"
    A --> S8["2.8. Juntar Imágenes (9JuntarImagenes.py)"]
    click S8 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#2-8-juntar-imagenes-9-juntar-imagenes-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-9-juntar-imagenes-py" "Ir a 2.8. Juntar Imágenes (9JuntarImagenes…"
    A --> S9["2.9. Transformar Imágenes (11Transformaciones.py)"]
    click S9 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Comandos#2-9-transformar-imagenes-11-transformaciones-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-11-transformaciones-py" "Ir a 2.9. Transformar Imágenes (11Transfor…"
```



<a id="2-1-filtros-3-filtros-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-3-filtros-py"></a>

## 2.1. Filtros [(3_Filtros.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/3_Filtros.py)




`im_blur = cv2.GaussianBlur(im, (n,m), sigma)`: Aplica en `im` un filtro Gaussiano de tamaño `n*m` y de desviación típica `sigma`.

`im_canny = cv2.Canny(im_gray, 100, 200)`: Aplica en una imagen gris `im_gray` un filtro Canny (bordes). `100 y 200`¿?¿?¿?¿?.

`im_mb = cv2.medianBlur(im,13)`: ¿?¿?¿


### 📝 Mini resumen

- imblur = cv2.GaussianBlur(im, (n,m), sigma): Aplica en im un filtro Gaussiano de tamaño nm y de desviación típica sigma.

### ➡️ Siguiente lectura recomendada

Continúa con [2.2. Dibujos en Imagenes [(4_Figuras_Click.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/4_Figuras_Click.py)](#2-2-dibujos-en-imagenes-4-figuras-click-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-4-figuras-click-py).

<a id="2-2-dibujos-en-imagenes-4-figuras-click-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-4-figuras-click-py"></a>

## 2.2. Dibujos en Imagenes [(4_Figuras_Click.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/4_Figuras_Click.py)




`cv2.line(im,(PX1, PY1),(PX2,PY2), (B, G, R), gros)`: Pinto en `im` una linea que va del punto `P1` al `P2` del color `BGR` y del grosor `gros`.

`cv2.rectangle(im,(PX1, PY1),(PX2,PY2), (B, G, R), gros)`: Pinto en `im` un rectángulo cuyas esquinas diagonales sean `P1` y `P2`, el color sea `BGR` y el grosor sea `gros`.

`cv2.circle(im,(CX, CY), r, (B, G, R), gros)`: Pinto en `im` un círculo con centro en `C`,  el color sea `BGR` y el grosor sea `gros`. Si `gros` es `-1`, el círculo se llena.

`cv2.putText(im,"Text", (PX, PY), cv2.FONT_HERSHEY_SCRIPT_COMPLEX, tam, (B, G, R), gros)`: Pinto en `im` en texto `text` empezando desde el punto `P`. Los demás parámetros son la fuente, el tamaño de la letra, el color y el grosor.


### 📝 Mini resumen

- cv2.line(im,(PX1, PY1),(PX2,PY2), (B, G, R), gros): Pinto en im una linea que va del punto P1 al P2 del color BGR y del grosor gros.

### ➡️ Siguiente lectura recomendada

Continúa con [2.3. Obtener el Punto Clicado [(4_Figuras_Click.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/4_Figuras_Click.py)](#2-3-obtener-el-punto-clicado-4-figuras-click-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-4-figuras-click-py).

<a id="2-3-obtener-el-punto-clicado-4-figuras-click-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-4-figuras-click-py"></a>

## 2.3. Obtener el Punto Clicado [(4_Figuras_Click.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/4_Figuras_Click.py)




Función necesaria la cual se llamada cada vez que se clica en la imagen.
```python
def evento_mouse(evento, x, y, flags, parameters):
    if evento == cv2.EVENT_LBUTTONDOWN:
        print(f"coordenadas en x: {x}, y: {y}")
```

`cv2.namedWindow("Nombre")`: Asignar el nombre de la ventana.

`cv2.setMouseCallback("Nombre", evento_mouse)`: Asignar la ventana a la función anterior.

`cv2.imshow("Nombre", im)`: Se muestra la imagen en la cual se podrá clicar para obterner las coordenadas de la misma.


### 📝 Mini resumen

- Función necesaria la cual se llamada cada vez que se clica en la imagen.

### ➡️ Siguiente lectura recomendada

Continúa con [2.4. Binarización de una Imagen](#2-4-binarizacion-de-una-imagen).

<a id="2-4-binarizacion-de-una-imagen"></a>

## 2.4. Binarización de una Imagen

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.4. Binarización de una Imagen"]
    A --> I1["2.4.1. Umbralización (5Umbralizacion.py)"]
```

### 2.4.1. Umbralización [(5_Umbralizacion.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/5_Umbralizacion.py)

`_,binarizada=cv2.threshold(im_gray,umbral,255,cv2.THRESH_BINARY)`: Pone a `255` todos los tonos mayores a `umbral` y a 0 los menores.

`_,binarizada_inv=cv2.threshold(im_gray,umbral,255,cv2.THRESH_BINARY_INV)`: Pone a `255` todos los tonos menores a `umbral` y a 0 los mayores.

`_,truncada=cv2.threshold(im_gray,umbral,255,cv2.THRESH_TRUNC)`: Mantiene la imagen igual excepto los tonos mayores al `umbral`, los cuales se ponen en el color del `umbral`.

`_,toz=cv2.threshold(im_gray,umbral,255,cv2.THRESH_TOZERO)`: Deja igual todos los tonos mayores a `umbral` y a 0 los menores.

`_,toz_inv=cv2.threshold(im_gray,umbral,255,cv2.THRESH_TOZERO_INV)`: Deja igual todos los tonos menores a `umbral` y a 0 los mayores.


### 📝 Mini resumen

- ,binarizada=cv2.threshold(imgray,umbral,255,cv2.THRESHBINARY): Pone a 255 todos los tonos mayores a umbral y a 0 los menores.

### ➡️ Siguiente lectura recomendada

Continúa con [2.5. Colores](#2-5-colores).

<a id="2-5-colores"></a>

## 2.5. Colores

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.5. Colores"]
    A --> I1["2.5.1. Cambiar Colores (6Colores.py)"]
    A --> I2["2.5.2. Detectar Colores (7DetectarColores.py)"]
```


### 2.5.1. Cambiar Colores [(6_Colores.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/6_Colores.py)

`rgb = cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB)`: OpenCV funciona en BGR. Esto cambia de BGR a RGB.

`im_gray = cv2.cvtColor(im, cv2.COLOR_BGR2GRAY)`: Cambiar de BGR a Escala de Grises.

`hsv = cv2.cvtColor(bgr, cv2.COLOR_BGR2HSV)`: Cambia de BGR a HSV.

### 2.5.2. Detectar Colores [(7_Detectar_Colores.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/7_Detectar_Colores.py)

Umbrales entre los que tienen que estar los valores de cada pixel para obtenerlo. `0 <= H <= 179`, `0 <= S <= 255` y `0 <= V <= 255`
```python
umb_abajo = np.array([0,100,20],np.uint8)
umb_arriba = np.array([8,255,255],np.uint8)
```

`maskR_1=cv2.inRange(hsv,umb_abajo,umb_arriba)`: Crea una matriz binaria. Los valores que se encuentran entre los umbrales se ponen a 1. Los que no, a 0.

`maskR = cv2.add(maskR_1,maskR_2)`: Junta varias máscaras.

`mask_aplicada = cv2.bitwise_and(im, im, mask= maskR)`: Aplica la máscara `maskR` a la imagen `im`.


### 📝 Mini resumen

- rgb = cv2.cvtColor(bgr, cv2.COLORBGR2RGB): OpenCV funciona en BGR.

### ➡️ Siguiente lectura recomendada

Continúa con [2.6. Contornos [(8_Detectar_Contornos.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/8_Detectar_Contornos.py)](#2-6-contornos-8-detectar-contornos-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-8-detectar-contornos-py).

<a id="2-6-contornos-8-detectar-contornos-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-8-detectar-contornos-py"></a>

## 2.6. Contornos [(8_Detectar_Contornos.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/8_Detectar_Contornos.py)




`contornos,jerarquia = cv2.findContours(im_bin, cv2.RETR_EXTERNAL,cv2.CHAIN_APPROX_SIMPLE)`: Obtiene los contornos de una imagen binarizada `im_bin`.
El segundo parámetro es el Modo: `RETR_LIST`, `RETR_EXTERNAL`, `RETR_CCOMP`y `RETR_TREE`.
El tercer parámetro es el Método: `CHAIN_APPROX_NONE` y `CHAIN_APPROX_SIMPLE`.
En cuanto a la Jerarquía: `[Next,Previous,First_Child,Parent]`. Esto muestra los contornos en el mismo nivel `Next` y `Previous`, y los de distintos niveles `First_Child` y `Parent`.

`cv2.drawContours(im,contornos, -1 ,(B,G,R), gros)`: Dibuja todos (-1) los contornos en `BGR` con grosor `gros` en la imagen `im`.


### 📝 Mini resumen

- contornos,jerarquia = cv2.findContours(imbin, cv2.RETREXTERNAL,cv2.CHAINAPPROXSIMPLE): Obtiene los contornos de una imagen binarizada imbin.

### ➡️ Siguiente lectura recomendada

Continúa con [2.7. Características](#2-7-caracteristicas).

<a id="2-7-caracteristicas"></a>

## 2.7. Características




`ancho = im.shape[1]`: Devuelve el ancho de la imagen `im`.

`alto = im.shape[0]`: Devuelve el alto de la imagen `im`.

`area = cv2.contourArea(contornos)`: Area de una figura dado su contorno.

`cerco_convexo = cv2.convexHull(contorno)`: Crea el cerco convexo de un contorno.

Coordenadas del punto medio de un contorno.
```python
M = cv2.moments(contorno)
x = int(M["m10"]/M["m00"])
y = int(M["m01"]/M["m00"])
```

`x,y,w,h = cv2.boundingRect(contorno)`: Devuelve el rectángulo que envuelve el contorno en los cuales los puntos de las esquinas diagonáles son `P1 = (x,y)` y `P2 = (x+w,y+h)`.

`epsilon = beta*cv2.arcLength(contorno,True)`: Parámetro que sirve para la precisión de la aproximación siguiente. `Beta` es un parámetro que debemos variar y `True` es debido a si `contorno` es una curva cerrada. 

`approx = cv2.approxPolyDP(contorno,epsilon,True)`: Aproxima un contorno a un polígono. La longitud de `approx` es el número de vértices.


### 📝 Mini resumen

- ancho = im.shape[1]: Devuelve el ancho de la imagen im.

### ➡️ Siguiente lectura recomendada

Continúa con [2.8. Juntar Imágenes [(9_Juntar_Imagenes.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/9_Juntar_Imagenes.py)](#2-8-juntar-imagenes-9-juntar-imagenes-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-9-juntar-imagenes-py).

<a id="2-8-juntar-imagenes-9-juntar-imagenes-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-9-juntar-imagenes-py"></a>

## 2.8. Juntar Imágenes [(9_Juntar_Imagenes.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/9_Juntar_Imagenes.py)




`add = cv2.add(im1,im2)`: Suma ambas. Si se pasa de 255, se queda en 255.

`add_weight = cv2.addWeighted(im1,alpha1,im2,0.5,beta)`: Cada imagen la multiplica por el numero de su derecha (`alpha1` / `alpha2`) y le suma el último número `beta`.

`sub = cv2.subtract(im1,im2)`: Resta ambas. Si se pasa de 0, se queda en 0.

`absdif = cv2.absdiff(im1,im2)`: Resta ambas y le realiza el absoluto.


### 📝 Mini resumen

- add = cv2.add(im1,im2): Suma ambas.

### ➡️ Siguiente lectura recomendada

Continúa con [2.9. Transformar Imágenes [(11_Transformaciones.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/11_Transformaciones.py)](#2-9-transformar-imagenes-11-transformaciones-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-11-transformaciones-py).

<a id="2-9-transformar-imagenes-11-transformaciones-py-https-github-com-ivancs-chenfu-vision-por-computador-blob-main-opencv-legacy-tutorial2d-11-transformaciones-py"></a>

## 2.9. Transformar Imágenes [(11_Transformaciones.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/11_Transformaciones.py)




`T_tras = np.float32([[1,0,-180],[0,1,100]])`: Crea una matriz de Transformación con una traslación.

`T_rot = cv2.getRotationMatrix2D((ancho//2,alto//2),angulo,escala)`: Crea una matriz de Transformación con una rotación. Los parámetros son: Centro de la rotación `ancho//2,alto//2`, `angulo` y `escala`).

`im_tras = cv2.warpAffine(im,T_tras,(ancho,alto))`: Aplica a la imagen una matriz de Transformación y deja igual el alto y el ancho de la ventana.

`im_resize = cv2.resize(im,(ancho_querido,alto_querido), interpolation=cv2.INTER_CUBIC)`: Escala la imagen sin mantener la relación entre la altura y el ancho.

`im_altura = imutils.resize(im, height=50)`: Escala la imagen manteniendo la relación altura-ancho.

`im_ancho = imutils.resize(im, width = 500)`: Escala la imagen manteniendo la relación altura-ancho.

`im_recorte = im[150:300,200:400]`: Recorta la imagen.

`im_flip = cv2.flip(im,a)`: Realiza el espejo de la imagen `im`. Si `a` es `0`, `1` o `-1`, realiza el espejo horizontal, vertical o ambas respectivamente.


### 📝 Mini resumen

- Ttras = np.float32([ [1,0,-180],[0,1,100]]): Crea una matriz de Transformación con una traslación.


## 📝 Mini resumen del apartado 2

- **2.1. Filtros [(3_Filtros.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/3_Filtros.py)**
- **2.2. Dibujos en Imagenes [(4_Figuras_Click.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/4_Figuras_Click.py)**
- **2.3. Obtener el Punto Clicado [(4_Figuras_Click.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/4_Figuras_Click.py)**
- **2.4. Binarización de una Imagen**
- **2.5. Colores**
- **2.6. Contornos [(8_Detectar_Contornos.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/8_Detectar_Contornos.py)**
- **2.7. Características**
- **2.8. Juntar Imágenes [(9_Juntar_Imagenes.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/9_Juntar_Imagenes.py)**
- **2.9. Transformar Imágenes [(11_Transformaciones.py)](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/Tutorial2D/11_Transformaciones.py)**

<a id="3-comunes"></a>

# 3. Comunes

## 📚 Bibliografía y enlaces de interés
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Índice oficial de tutoriales y módulos de OpenCV.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia de operaciones de procesamiento, contornos, umbralización y transformaciones.
- [Repositorio Vision-por-Computador — OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV) — Ejemplos Python/C++ mantenidos junto a la documentación.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Comunes"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


`cv2.imshow("Nombre", im)`: Se habre una ventana llamada `Nombre` en la cual se muestra la imagen `im`

`cv2.destroyAllWindows()`: Cierra todas las ventanas.

`cv2.waitKey(n)`: espera `n` milisegundos a que el usuario presione una tecla. Si la presiona, devuelve el código ASCII de la misma y si no la prisiona, sigue el programa. Si `n` es 0, el tiempo de espera es infinito.

```python
cv2.namedWindow('Ventana')
cv2.createTrackbar('Nombre','Ventana',valor_ini,max,callback)
val = cv2.getTrackbarPos('Nombre','Ventana')
```
Crea una barra en una Ventana y se obtiene el valor de la barra. `Nombre` es el nombre de la barra, `Ventana` es en nombre de la ventana, `valor_ini` es el valor inicial de la barra, `max` es el umbral superior de la barra, y `callback` es una función que se llamará cuando se accione la barra.




## 📝 Mini resumen del apartado 3

- El apartado desarrolla **3. Comunes** como bloque conceptual completo dentro de esta hoja.

<a id="4-cosas-a-futuro"></a>

# 4. Cosas a Futuro

## 📚 Bibliografía y enlaces de interés
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Índice oficial de tutoriales y módulos de OpenCV.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia de operaciones de procesamiento, contornos, umbralización y transformaciones.
- [Repositorio Vision-por-Computador — OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/tree/main/OpenCV) — Ejemplos Python/C++ mantenidos junto a la documentación.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Cosas a Futuro"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```

- Tesseract y Pytesseract


## 📝 Mini resumen del apartado 4

- El apartado desarrolla **4. Cosas a Futuro** como bloque conceptual completo dentro de esta hoja.

---

## 🔗 Conexiones de la hoja

| Destino | Relación |
|---|---|
| [Introducción a la Visión por Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador) | Continuación o concepto directamente relacionado con esta hoja. |
| [Procesamiento de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes) | Continuación o concepto directamente relacionado con esta hoja. |
| [Segmentación de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Segmentación-de-Imágenes) | Continuación o concepto directamente relacionado con esta hoja. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Fuente canónica para álgebra, transformaciones y herramientas matemáticas generales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fuente canónica para detalles generales de Python, C++ y organización de código. |

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)  
[🌐 Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
