<a id="inicio"></a>

# Introducción a la Visión por Computador

> Presenta el objetivo de la visión por computador, la imagen digital y las etapas generales de un sistema de percepción antes de entrar en técnicas específicas.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | Introducción a la Visión por Computador |
| Nivel | Básico |
| Requisitos | Nociones básicas de programación |
| Herramientas | OpenCV 4.x · Python / C++ |
| Repositorio práctico | [Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) |
| Aplicaciones | Percepción, procesamiento visual, geometría y robótica según el contenido de la hoja |

---

## 🧭 Antes de leer esta página

Para aprovechar la hoja conviene tener presentes los conceptos relacionados que ya están desarrollados en el ecosistema. La teoría transversal se enlaza en lugar de duplicarse.

- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — cuando aparezcan cambios de sistema de referencia, poses u homografías.

---

<a id="indice"></a>

## 📑 Índice

- [1. Obtener Distancia con Imágenes](#1-obtener-distancia-con-imagenes)
- [2. Imagen Digitalizada](#2-imagen-digitalizada)
  - [2.1. Blanco y Negro](#2-1-blanco-y-negro)
  - [2.2. Color](#2-2-color)
- [3. Factores que Intervienen en una Imágen](#3-factores-que-intervienen-en-una-imagen)
  - [3.1. Al Obtener la Imagen](#3-1-al-obtener-la-imagen)
  - [3.2. Al Procesar la Imagen](#3-2-al-procesar-la-imagen)
- [4. Etapas de un Proceso de Visión por Computador](#4-etapas-de-un-proceso-de-vision-por-computador)
- [5. Operaciones básicas con imágenes y vídeo](#5-operaciones-basicas-con-imagenes-y-video)
  - [5.1. Leer y Escribir Imágenes](#5-1-leer-y-escribir-imagenes)
  - [5.2. Leer y Escribir Videos](#5-2-leer-y-escribir-videos)
  - [5.3. Manipular Píxeles](#5-3-manipular-pixeles)
  - [5.4. RGB y Gray](#5-4-rgb-y-gray)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    ROOT["Introducción a la Visión por Computador"]
    ROOT --> S1["1. Obtener Distancia con Imágenes"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#1-obtener-distancia-con-imagenes" "Ir a 1. Obtener Distancia con Imágenes"
    ROOT --> S2["2. Imagen Digitalizada"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#2-imagen-digitalizada" "Ir a 2. Imagen Digitalizada"
    ROOT --> S3["3. Factores que Intervienen en una Imágen"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#3-factores-que-intervienen-en-una-imagen" "Ir a 3. Factores que Intervienen en una Im…"
    ROOT --> S4["4. Etapas de un Proceso de Visión por Computador"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#4-etapas-de-un-proceso-de-vision-por-computador" "Ir a 4. Etapas de un Proceso de Visión por…"
    ROOT --> S5["5. Operaciones básicas con imágenes y vídeo"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#5-operaciones-basicas-con-imagenes-y-video" "Ir a 5. Operaciones básicas con imágenes y…"
```

---

<a id="1-obtener-distancia-con-imagenes"></a>

# 1. Obtener Distancia con Imágenes

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25093461/Tema.1.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Obtener Distancia con Imágenes"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```

- Error: Plasma una imagen 2D de un espacio 3D. No tenemos profundidad.
- Solución: Si ponemos dos cámaras separadas, realizamos 2 fotos y nos enfocamos en el mismo objeto en ambas fotos, si sabemos la distancia entre ambas cámaras podremos saber la distancia a la que las cámaras están de dicho objeto.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/254cbf06-c933-42a1-8aa7-d8747c2c134a" />
</p>



## 📝 Mini resumen del apartado 1

- El apartado desarrolla **1. Obtener Distancia con Imágenes** como bloque conceptual completo dentro de esta hoja.

<a id="2-imagen-digitalizada"></a>

# 2. Imagen Digitalizada

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25093461/Tema.1.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. Imagen Digitalizada"]
    A --> S1["2.1. Blanco y Negro"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#2-1-blanco-y-negro" "Ir a 2.1. Blanco y Negro"
    A --> S2["2.2. Color"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#2-2-color" "Ir a 2.2. Color"
```


<a id="2-1-blanco-y-negro"></a>

## 2.1. Blanco y Negro



- Cámara: El sensor utilizado es sensible a la cantidad de luz que entra. Si entra poca luz (píxel negro), la señal dada es pequeña. Si entra mucha luz (píxel blanco), la señal dada es alta.

- Explicación Digital: Se divide la imagen en Pixeles. A cada píxel se le asigna un valor desde el 0 (ausencia de luz o negro absoluto) al 255 (luz máxima o blanco absoluto). Finalmente se crea una matriz bidimensional (cada celda representa a un píxel) en la cual se escriben dichos valores.

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/19f152bf-e8c2-4093-874d-9c730b5c42df" />
</p>


### 📝 Mini resumen

- Este subapartado desarrolla 2.1. Blanco y Negro.

### ➡️ Siguiente lectura recomendada

Continúa con [2.2. Color](#2-2-color).

<a id="2-2-color"></a>

## 2.2. Color



- Cámara: El sensor utilizado es sensible a la cantidad de rojo, azul y verde que entra. Esto se puede conseguir de varias formas las cuales veremos en [Asquisición de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Adquisición-de-Imágenes#4-3-de-estado-solido).

- Explicación Digital: El mecanismo es prácticamente igual que utilizando. Como la cámara es sensible a 3 colores en vez de a la cantidad de luz, en vez de tener un valor para cada pixel tendremos 3 valores (tendremos finalmente 3 matrices bidimensionales para cada imagen).

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/23f5d2e6-5e92-4cc2-8b62-8c02ce3149a5" />
</p>


### 📝 Mini resumen

- Este subapartado desarrolla 2.2. Color.


## 📝 Mini resumen del apartado 2

- **2.1. Blanco y Negro**
- **2.2. Color**

<a id="3-factores-que-intervienen-en-una-imagen"></a>

# 3. Factores que Intervienen en una Imágen

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25093461/Tema.1.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Factores que Intervienen en una Imágen"]
    A --> S1["3.1. Al Obtener la Imagen"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#3-1-al-obtener-la-imagen" "Ir a 3.1. Al Obtener la Imagen"
    A --> S2["3.2. Al Procesar la Imagen"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#3-2-al-procesar-la-imagen" "Ir a 3.2. Al Procesar la Imagen"
```


<a id="3-1-al-obtener-la-imagen"></a>

## 3.1. Al Obtener la Imagen




- Iluminación de la Escena.
- La Geometría del Objeto.
- Color y Textura del Objeto.
- Distorsión de los Sistemas de Adquisición: En algunas lentes se puede apreciar un error y alargar los extremos al realizar la fotografía (por eso las fotos se hacen desde el centro).
- Ruido Externo.


### 📝 Mini resumen

- Este subapartado desarrolla 3.1. Al Obtener la Imagen.

### ➡️ Siguiente lectura recomendada

Continúa con [3.2. Al Procesar la Imagen](#3-2-al-procesar-la-imagen).

<a id="3-2-al-procesar-la-imagen"></a>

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


### 📝 Mini resumen

- Este subapartado desarrolla 3.2. Al Procesar la Imagen.


## 📝 Mini resumen del apartado 3

- **3.1. Al Obtener la Imagen**
- **3.2. Al Procesar la Imagen**

<a id="4-etapas-de-un-proceso-de-vision-por-computador"></a>

# 4. Etapas de un Proceso de Visión por Computador

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25093461/Tema.1.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Etapas de un Proceso de Visión por Computador"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```

- Todos los Niveles

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/0a3589ba-473e-4c59-a254-4cddad870d4e" />
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/4bb1a1ad-0205-4690-829a-ba3a3fffa1d4" />
</p>

- Nivel Bajo (Adquisición y Digitalización)

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/9106d3c2-ff6c-49f9-a697-65be21f64724" />
</p>






## 📝 Mini resumen del apartado 4

- El apartado desarrolla **4. Etapas de un Proceso de Visión por Computador** como bloque conceptual completo dentro de esta hoja.

<a id="5-operaciones-basicas-con-imagenes-y-video"></a>

# 5. Operaciones básicas con imágenes y vídeo

## 📚 Bibliografía y enlaces de interés
- [Material original de la asignatura](https://github.com/user-attachments/files/25093461/Tema.1.pdf) — Fuente histórica utilizada por la hoja y preservada durante la normalización editorial.
- [OpenCV Tutorials](https://docs.opencv.org/4.12.0/d9/df8/tutorial_root.html) — Documentación oficial utilizada para relacionar la teoría con la biblioteca.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Referencia general de visión por computador.
- [OpenCV — Image Processing](https://docs.opencv.org/4.13.0/d7/da8/tutorial_table_of_content_imgproc.html) — Referencia oficial para operaciones sobre imágenes y estructuras de datos.


## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    A["5. Operaciones básicas con imágenes y vídeo"]
    A --> S1["5.1. Leer y Escribir Imágenes"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#5-1-leer-y-escribir-imagenes" "Ir a 5.1. Leer y Escribir Imágenes"
    A --> S2["5.2. Leer y Escribir Videos"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#5-2-leer-y-escribir-videos" "Ir a 5.2. Leer y Escribir Videos"
    A --> S3["5.3. Manipular Píxeles"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#5-3-manipular-pixeles" "Ir a 5.3. Manipular Píxeles"
    A --> S4["5.4. RGB y Gray"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Introducción-a-la-Visión-por-Computador#5-4-rgb-y-gray" "Ir a 5.4. RGB y Gray"
```


<a id="5-1-leer-y-escribir-imagenes"></a>

## 5.1. Leer y Escribir Imágenes



En el código [read_write_im.py](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/2026_pre_reestructuracion/Introducci%23U00f3n%20a%20la%20Visi%23U00f3n%20por%20Computador/read_write_im.py) se realiza lo siguiente.

Se obtiene el "Path" de una imagen
```python
root = os.getcwd()
imgPath = os.path.join(root, 'Nombre_Imagen.png')
```

Se obtiene la imagen (matriz de numpy)
```python
img = cv.imread(imgPath)
```

Se muestra la imagen
```python
cv.imshow('titulo_de_imagen',img)
```

Se guarda esa imagen en un path dado y con otro nombre.
```python
root = os.getcwd()
imgPath = os.path.join(root, 'Nombre_Imagen_Guardar.png')
cv.imwrite(outPath, img)
```

También se muestran ciertos datos de la imagen
```pyhton
# Tipo de Datos
tipo_dato = img.dtype

# Valores máximos y mínimos
max = img.max()
min = img.min()

# Tamaño
tam = img.shape
tam_x = img.shape[0]
tam_y = img.shape[1]
tam_z = img.shape[2]
```


### 📝 Mini resumen

- En el código readwriteim.py se realiza lo siguiente.

### ➡️ Siguiente lectura recomendada

Continúa con [5.2. Leer y Escribir Videos](#5-2-leer-y-escribir-videos).

<a id="5-2-leer-y-escribir-videos"></a>

## 5.2. Leer y Escribir Videos



En el código [read_write_video.py](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/2026_pre_reestructuracion/Introducci%23U00f3n%20a%20la%20Visi%23U00f3n%20por%20Computador/read_write_video.py) se realiza lo siguiente.

Una vez obtenido el "Path" de un video, se obtiene el objeto de dicho video. Si ```videoPath``` es un número, estamos abriendo una webcam del ordenador.
```python
video = cv.VideoCapture(videoPath)
```

Se muestra cada frame del video (o los frames mostrados por la webcam) y se guardan en un array.
```python
frames = [] # Array para guardar el video

if not video.isOpened(): # Da "false" cuando no encuentra la cámara
    exit()

ret = True
while ret:          
    ret, frame = video.read()   # Obtiene un booleano (ret) que dice si se ha leido bien la imagen (al terminar el video devuelve false). Obtiene cada imagen del video (frame)
    
    fps = 30.0
    delay = int(1000/(fps*2))   # Tiempo de espera en "ms" entre frames (se multiplica x2 para que cuadre)
    
    if ret:
        cv.imshow('Nombre_Video',frame)     # Muestra cada imagen del video (formando el video)
        frames.append(frame)                # Guarda cada frame del video
    
    if cv.waitKey(delay) == ord('q'):       # si el usuario pulsa "q", sale del bucle (se para el video)
        break
```

Finalmente se guarda el video (los frames obtenidos) en un nuevo "Path".
```python
fourcc = cv.VideoWriter_fourcc(*'XVID')     # Formato del video (MP4)
fps = 30.0                                  # FPS que quiero guardarlo
frame_size = (640,480)                      # Tamaño del Frame a guardar

out = cv.VideoWriter(outPath,fourcc,fps,frame_size)     # Objeto del video a Guardar

# Se lee el video que queremos guardar y guardamos cada uno de sus frames
for frame in frames:

    out.write(frame)    # Guardamos (o sobrescribimos) los frames en el path mencionado
        
out.release()       # Obligatorio cerrar el objeto del video a guardar
```

Es oligatorio siempre cerrar el objeto del video (para no dejar la webcam abierta)
```python
video.release()     # Obligatorio cerrar el objeto del video
cv.destroyAllWindows()  # Cerrar todas las ventanas
```


### 📝 Mini resumen

- En el código readwritevideo.py se realiza lo siguiente.

### ➡️ Siguiente lectura recomendada

Continúa con [5.3. Manipular Píxeles](#5-3-manipular-pixeles).

<a id="5-3-manipular-pixeles"></a>

## 5.3. Manipular Píxeles



En el código [manipular_pixeles.py](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/2026_pre_reestructuracion/Introducci%23U00f3n%20a%20la%20Visi%23U00f3n%20por%20Computador/manipular_pixeles.py) se realiza lo siguiente.

Se muestra como OpenCV utiliza color BGR (la matriz "Blue" primer, "Green" segundo y "Red" tercero) mientras que MatPlotLib usa RGB.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/f7559c84-7a85-4c17-8a9c-5411e1394b52" />
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/51835316-a677-4dcb-b910-faad6e15ea6f" />
</p>

Se obtienen subimagenes de la imagen principal
```python
ojos = im_RGB[274:372, 203:602]  # Los pixeles en MatPlotLib están alreves "[y,x]"
```

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/bbee7916-ce0d-47bb-8169-16893122f88a" />
</p>

Se edita la imagen principal
```python
im_RGB[311, 347] = (255, 0, 0)
im_RGB[274:372, 203:602] = (0, 255, 0)
```
<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/37e2cc2e-c3cb-4fb0-9ce8-882944420e89" />
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/3ff70e14-974d-4411-9357-d8a95f39acd8" />
</p>


### 📝 Mini resumen

- En el código manipularpixeles.py se realiza lo siguiente.

### ➡️ Siguiente lectura recomendada

Continúa con [5.4. RGB y Gray](#5-4-rgb-y-gray).

<a id="5-4-rgb-y-gray"></a>

## 5.4. RGB y Gray



En el código [RGB_gray.py](https://github.com/IvanCS-Chenfu/Vision-por-Computador/blob/main/OpenCV/legacy/2026_pre_reestructuracion/Introducci%23U00f3n%20a%20la%20Visi%23U00f3n%20por%20Computador/RGB_gray.py) se realiza lo siguiente.

Se muestran como los colores son matrices con distintos valores.
```python
tam = (100,100)

zeros = np.zeros(tam)
ones = np.ones(tam)

b = cv.merge((zeros,zeros,255*ones))
g = cv.merge((zeros,255*ones,zeros))
r = cv.merge((255*ones,zeros,zeros))

bg = cv.merge((zeros,255*ones,255*ones))
gr = cv.merge((255*ones,255*ones,zeros))
br = cv.merge((255*ones,zeros,255*ones))

negro = cv.merge((zeros,zeros,zeros))
blanco = cv.merge((255*ones,255*ones,255*ones))
```

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/55a27c9d-b5b3-4ebc-9c84-b64403c65afd" />
</p>

Se separa la imagen RGB en submatrices R, G y B. 
```python
r,g,b = cv.split(im_RGB)
```

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/925dcd64-dd11-4f6f-bb40-d5210d719acc" />
</p>

Se pasa una imagen a escala de grises
```python
im_gray = cv.cvtColor(im,cv.COLOR_BGR2GRAY)
```
<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/5fba20e2-4cff-45b3-9689-abb0d6effdba" />
</p>

### 📝 Mini resumen

- En el código RGBgray.py se realiza lo siguiente.


## 📝 Mini resumen del apartado 5

- **5.1. Leer y Escribir Imágenes**
- **5.2. Leer y Escribir Videos**
- **5.3. Manipular Píxeles**
- **5.4. RGB y Gray**

---

## 🔗 Conexiones de la hoja

| Destino | Relación |
|---|---|
| [Adquisición de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Adquisición-de-Imágenes) | Continuación o concepto directamente relacionado con esta hoja. |
| [Procesamiento de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Procesamiento-de-Imágenes) | Continuación o concepto directamente relacionado con esta hoja. |
| [Formación de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes) | Continuación o concepto directamente relacionado con esta hoja. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Fuente canónica para álgebra, transformaciones y herramientas matemáticas generales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fuente canónica para detalles generales de Python, C++ y organización de código. |

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)  
[🌐 Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
