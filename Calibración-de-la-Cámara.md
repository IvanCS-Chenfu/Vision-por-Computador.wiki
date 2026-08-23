<a id="inicio"></a>

# Calibración de la Cámara

> Explica qué parámetros se estiman al calibrar una cámara, cómo aparece la distorsión, cómo se evalúa la reproyección y cómo se entienden DLT y Zhang.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | Calibración de la Cámara |
| Nivel | Intermedio → Avanzado |
| Requisitos | Formación de Imágenes y álgebra lineal |
| Herramientas | OpenCV calib3d · patrones de calibración |
| Repositorio práctico | [Vision-por-Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador) |
| Aplicaciones | Percepción, procesamiento visual, geometría y robótica según el contenido de la hoja |

---

## 🧭 Antes de leer esta página

Para aprovechar la hoja conviene tener presentes los conceptos relacionados que ya están desarrollados en el ecosistema. La teoría transversal se enlaza en lugar de duplicarse.

- [Formación de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes)
- [Reconstrucción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconstrucción-3D)
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — cuando aparezcan cambios de sistema de referencia, poses u homografías.

---

<a id="indice"></a>

## 📑 Índice

- [0. Introducción](#0-introduccion)
- [1. Qué significa calibrar una cámara](#1-que-significa-calibrar-una-camara)
  - [1.1 Parámetros extrínsecos](#1-1-parametros-extrinsecos)
  - [1.2 Parámetros intrínsecos](#1-2-parametros-intrinsecos)
  - [1.3 Matriz de proyección](#1-3-matriz-de-proyeccion)
- [2. Distorsión de lente](#2-distorsion-de-lente)
  - [2.1 Por qué aparece la distorsión](#2-1-por-que-aparece-la-distorsion)
  - [2.2 Distorsión radial](#2-2-distorsion-radial)
  - [2.3 Distorsión en coordenadas de píxel](#2-3-distorsion-en-coordenadas-de-pixel)
  - [2.4 Distorsión de barril y de cojín](#2-4-distorsion-de-barril-y-de-cojin)
  - [2.5 La distorsión no es una homografía](#2-5-la-distorsion-no-es-una-homografia)
- [3. Cámara calibrada y cámara no calibrada](#3-camara-calibrada-y-camara-no-calibrada)
  - [3.1 Cámara calibrada](#3-1-camara-calibrada)
  - [3.2 Cámara no calibrada](#3-2-camara-no-calibrada)
- [4. Procedimiento general de calibración](#4-procedimiento-general-de-calibracion)
  - [4.1 Paso 1: proporcionar puntos 3D conocidos](#4-1-paso-1-proporcionar-puntos-3d-conocidos)
  - [4.2 Paso 2: detectar las proyecciones en la imagen](#4-2-paso-2-detectar-las-proyecciones-en-la-imagen)
  - [4.3 Paso 3: aplicar el modelo de cámara](#4-3-paso-3-aplicar-el-modelo-de-camara)
  - [4.4 Paso 4: aplicar el modelo de distorsión](#4-4-paso-4-aplicar-el-modelo-de-distorsion)
- [5. Error de reproyección](#5-error-de-reproyeccion)
- [6. Método DLT para calibración](#6-metodo-dlt-para-calibracion)
  - [6.1 Modelo usado por DLT](#6-1-modelo-usado-por-dlt)
  - [6.2 Ecuaciones lineales del DLT](#6-2-ecuaciones-lineales-del-dlt)
  - [6.3 Sistema homogéneo](#6-3-sistema-homogeneo)
  - [6.4 Descomposición de P en K, R y t](#6-4-descomposicion-de-p-en-k-r-y-t)
  - [6.5 Factorización de B](#6-5-factorizacion-de-b)
  - [6.6 Ambigüedad de signo](#6-6-ambiguedad-de-signo)
  - [6.7 Limitaciones del método DLT](#6-7-limitaciones-del-metodo-dlt)
- [7. Método de Zhang](#7-metodo-de-zhang)
  - [7.1 Idea principal del método](#7-1-idea-principal-del-metodo)
  - [7.2 Por qué se necesitan varias imágenes](#7-2-por-que-se-necesitan-varias-imagenes)
- [8. Procedimiento del método de Zhang](#8-procedimiento-del-metodo-de-zhang)
  - [8.1 Adquisición de datos](#8-1-adquisicion-de-datos)
  - [8.2 Paso 1: solución cerrada para K, R y t](#8-2-paso-1-solucion-cerrada-para-k-r-y-t)
  - [8.3 Restricciones geométricas usadas por Zhang](#8-3-restricciones-geometricas-usadas-por-zhang)
  - [8.4 Cálculo de R y t a partir de H](#8-4-calculo-de-r-y-t-a-partir-de-h)
  - [8.5 Por qué la solución cerrada no es exacta](#8-5-por-que-la-solucion-cerrada-no-es-exacta)
- [9. Estimación de la distorsión en Zhang](#9-estimacion-de-la-distorsion-en-zhang)
- [10. Refinamiento no lineal](#10-refinamiento-no-lineal)
- [11. Número mínimo de imágenes en Zhang](#11-numero-minimo-de-imagenes-en-zhang)
- [12. Comparación entre DLT y Zhang](#12-comparacion-entre-dlt-y-zhang)
- [13. Interpretación conceptual](#13-interpretacion-conceptual)
  - [13.1 Cómo es la cámara por dentro](#13-1-como-es-la-camara-por-dentro)
  - [13.2 Dónde estaba la cámara en cada imagen](#13-2-donde-estaba-la-camara-en-cada-imagen)
  - [13.3 Cómo de deformada está la imagen](#13-3-como-de-deformada-esta-la-imagen)
  - [13.4 Qué tan buena es la calibración](#13-4-que-tan-buena-es-la-calibracion)
- [14. Relación con la formación de imágenes](#14-relacion-con-la-formacion-de-imagenes)
- [15. Síntesis de la calibración de cámara](#15-sintesis-de-la-calibracion-de-camara)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    ROOT["Calibración de la Cámara"]
    ROOT --> S1["0. Introducción"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#0-introduccion" "Ir a 0. Introducción"
    ROOT --> S2["1. Qué significa calibrar una cámara"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#1-que-significa-calibrar-una-camara" "Ir a 1. Qué significa calibrar una cámara"
    ROOT --> S3["2. Distorsión de lente"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#2-distorsion-de-lente" "Ir a 2. Distorsión de lente"
    ROOT --> S4["3. Cámara calibrada y cámara no calibrada"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#3-camara-calibrada-y-camara-no-calibrada" "Ir a 3. Cámara calibrada y cámara no calib…"
    ROOT --> S5["4. Procedimiento general de calibración"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#4-procedimiento-general-de-calibracion" "Ir a 4. Procedimiento general de calibraci…"
    ROOT --> S6["5. Error de reproyección"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#5-error-de-reproyeccion" "Ir a 5. Error de reproyección"
    ROOT --> S7["6. Método DLT para calibración"]
    click S7 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#6-metodo-dlt-para-calibracion" "Ir a 6. Método DLT para calibración"
    ROOT --> S8["7. Método de Zhang"]
    click S8 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#7-metodo-de-zhang" "Ir a 7. Método de Zhang"
    ROOT --> S9["8. Procedimiento del método de Zhang"]
    click S9 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#8-procedimiento-del-metodo-de-zhang" "Ir a 8. Procedimiento del método de Zhang"
    ROOT --> S10["9. Estimación de la distorsión en Zhang"]
    click S10 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#9-estimacion-de-la-distorsion-en-zhang" "Ir a 9. Estimación de la distorsión en Zha…"
    ROOT --> S11["10. Refinamiento no lineal"]
    click S11 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#10-refinamiento-no-lineal" "Ir a 10. Refinamiento no lineal"
    ROOT --> S12["11. Número mínimo de imágenes en Zhang"]
    click S12 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#11-numero-minimo-de-imagenes-en-zhang" "Ir a 11. Número mínimo de imágenes en Zhang"
    ROOT --> S13["12. Comparación entre DLT y Zhang"]
    click S13 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#12-comparacion-entre-dlt-y-zhang" "Ir a 12. Comparación entre DLT y Zhang"
    ROOT --> S14["13. Interpretación conceptual"]
    click S14 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#13-interpretacion-conceptual" "Ir a 13. Interpretación conceptual"
    ROOT --> S15["14. Relación con la formación de imágenes"]
    click S15 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#14-relacion-con-la-formacion-de-imagenes" "Ir a 14. Relación con la formación de imág…"
    ROOT --> S16["15. Síntesis de la calibración de cámara"]
    click S16 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#15-sintesis-de-la-calibracion-de-camara" "Ir a 15. Síntesis de la calibración de cám…"
```

---

<a id="0-introduccion"></a>

# 0. Introducción

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 0

```mermaid
flowchart LR
    A["0. Introducción"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


En la página de [Formación de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes) se estudia cómo una cámara transforma un punto tridimensional del mundo en una posición bidimensional de la imagen.

De forma resumida, el modelo geométrico completo puede escribirse como:

$$
\lambda \tilde{m}' = K [R|t] \tilde{M}_W
$$

donde:

- $`\tilde{M}_W`$ es un punto 3D del mundo en coordenadas homogéneas.
- $`\tilde{m}'`$ es el punto proyectado en la imagen, expresado en píxeles y coordenadas homogéneas.
- $`R`$` y `$`t`$ son los **parámetros extrínsecos**.
- $`K`$ es la **matriz de parámetros intrínsecos**.
- $`\lambda`$ es un factor de escala homogéneo.

Esta ecuación ya se explica en la sección [8.4 Matriz de proyección de la cámara](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes#8-4-matriz-de-proyeccion-de-la-camara).

La **calibración de la cámara** aparece como el problema inverso: si conocemos puntos 3D del mundo y somos capaces de detectar sus proyecciones en la imagen, queremos estimar los parámetros de la cámara que explican esa proyección.

Es decir, en formación de imágenes se parte de:

$$
K, R, t, M_W
\quad \longrightarrow \quad
m'
$$

mientras que en calibración se plantea el problema:

$$
M_W, m'
\quad \longrightarrow \quad
K, R, t
$$

y, además, en cámaras reales también se estiman los parámetros de distorsión de la lente:

$$
k_1, k_2
$$

Por tanto, la calibración de cámara es el proceso mediante el cual se calculan los parámetros que intervienen en el modelo de cámara:

$$
K, R, t, k_1, k_2
$$

En muchos textos este proceso también se conoce como **camera resectioning**, porque consiste en recuperar la cámara a partir de correspondencias entre puntos 3D y sus proyecciones 2D.

---



## 📝 Mini resumen del apartado 0

- El apartado desarrolla **0. Introducción** como bloque conceptual completo dentro de esta hoja.

<a id="1-que-significa-calibrar-una-camara"></a>

# 1. Qué significa calibrar una cámara

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["1. Qué significa calibrar una cámara"]
    A --> S1["1.1 Parámetros extrínsecos"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#1-1-parametros-extrinsecos" "Ir a 1.1 Parámetros extrínsecos"
    A --> S2["1.2 Parámetros intrínsecos"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#1-2-parametros-intrinsecos" "Ir a 1.2 Parámetros intrínsecos"
    A --> S3["1.3 Matriz de proyección"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#1-3-matriz-de-proyeccion" "Ir a 1.3 Matriz de proyección"
```


Calibrar una cámara significa encontrar los parámetros que permiten relacionar correctamente el mundo 3D con la imagen 2D capturada por la cámara.

En el modelo ideal sin distorsión, el proceso completo es:

$$
M_W \longrightarrow M_C \longrightarrow m \longrightarrow m'
$$

donde:

- $`M_W`$ es el punto expresado en el sistema del mundo.
- $`M_C`$ es el mismo punto expresado en el sistema de la cámara.
- $`m`$ es el punto proyectado sobre el plano sensor.
- $`m'`$ es el punto final en coordenadas de imagen, normalmente píxeles.

Este proceso coincide con el descrito en [2. El proceso geométrico completo](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes#2-el-proceso-geometrico-completo).

La calibración intenta estimar los parámetros de cada una de esas transformaciones.

---


<a id="1-1-parametros-extrinsecos"></a>

## 1.1 Parámetros extrínsecos




Los parámetros extrínsecos describen la posición y orientación de la cámara respecto al sistema de coordenadas del mundo.

Están formados por:

$$
R
$$

y:

$$
t
$$

donde:

- $`R`$` es una matriz de rotación `$`3 \times 3`$.
- $`t`$` es un vector de traslación `$`3 \times 1`$.

Permiten transformar un punto desde coordenadas del mundo a coordenadas de cámara:

$$
M_C = R M_W + t
$$

En coordenadas homogéneas:

$$
\tilde{M}_C =
\begin{bmatrix}
R & t \\
0_3^T & 1
\end{bmatrix}
\tilde{M}_W
$$

La matriz:

$$
D =
\begin{bmatrix}
R & t \\
0_3^T & 1
\end{bmatrix}
$$

representa la transformación rígida entre el sistema del mundo y el sistema de la cámara.

Estos parámetros dependen de la posición de la cámara. Si la cámara se mueve, cambian $`R`$` y `$`t`$.

Por eso, cuando se habla de calibrar una cámara de forma práctica, normalmente se está más interesado en encontrar los parámetros que son propios de la cámara, es decir, los intrínsecos y la distorsión. Sin embargo, durante el proceso de calibración también se calculan los extrínsecos de cada imagen usada.

---


### 📝 Mini resumen

- Los parámetros extrínsecos describen la posición y orientación de la cámara respecto al sistema de coordenadas del mundo.

### ➡️ Siguiente lectura recomendada

Continúa con [1.2 Parámetros intrínsecos](#1-2-parametros-intrinsecos).

<a id="1-2-parametros-intrinsecos"></a>

## 1.2 Parámetros intrínsecos




Los parámetros intrínsecos describen las propiedades internas de la cámara y la conversión entre coordenadas del plano sensor y coordenadas de imagen.

La matriz intrínseca suele escribirse como:

$$
K =
\begin{bmatrix}
s_x & 0 & u_0 \\
0 & s_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
$$

donde:

- $`s_x`$ es la distancia focal expresada en píxeles en el eje horizontal.
- $`s_y`$ es la distancia focal expresada en píxeles en el eje vertical.
- $`(u_0, v_0)`$ son las coordenadas del punto principal en la imagen.
- El término de skew se suele considerar cero en el modelo simplificado.

En otros textos se puede ver una notación similar:

$$
K =
\begin{bmatrix}
f_x & \gamma & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}
$$

donde:

- $`f_x`$` y `$`f_y`$ equivalen a las focales en píxeles.
- $`(c_x,c_y)`$ equivalen al punto principal.
- $`\gamma`$ representa el skew o falta de perpendicularidad entre los ejes de la imagen.

Nosotros utilizaremos la notación:

$$
K =
\begin{bmatrix}
s_x & 0 & u_0 \\
0 & s_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
$$

asumiendo skew nulo.

---


### 📝 Mini resumen

- Los parámetros intrínsecos describen las propiedades internas de la cámara y la conversión entre coordenadas del plano sensor y coordenadas de imagen.

### ➡️ Siguiente lectura recomendada

Continúa con [1.3 Matriz de proyección](#1-3-matriz-de-proyeccion).

<a id="1-3-matriz-de-proyeccion"></a>

## 1.3 Matriz de proyección




El modelo completo sin distorsión se puede escribir como:

$$
\lambda \tilde{m}' = K [R|t] \tilde{M}_W
$$

Si definimos:

$$
P = K [R|t]
$$

entonces:

$$
\lambda \tilde{m}' = P \tilde{M}_W
$$

La matriz $`P`$ se llama **matriz de proyección de la cámara**.

Tiene tamaño:

$$
3 \times 4
$$

y transforma puntos 3D homogéneos del mundo en puntos 2D homogéneos de la imagen.

Este modelo coincide con el que ya se explica en la sección [8. Modelo completo de cámara](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes#8-modelo-completo-de-camara).

---

<img width="1248" height="567" alt="image" src="https://github.com/user-attachments/assets/54ab5116-1c12-4796-9d1f-f41b64731d0f" />

---


### 📝 Mini resumen

- El modelo completo sin distorsión se puede escribir como: $$ \lambda \tilde{m}' = K [R|t] \tilde{M}W $$ Si definimos: $$ P = K [R|t] $$ entonces: $$ \lambda \tilde{m}' = P \tilde{M}W $$ La matriz $P$ se llama matriz d…


## 📝 Mini resumen del apartado 1

- **1.1 Parámetros extrínsecos**
- **1.2 Parámetros intrínsecos**
- **1.3 Matriz de proyección**

<a id="2-distorsion-de-lente"></a>

# 2. Distorsión de lente

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    A["2. Distorsión de lente"]
    A --> S1["2.1 Por qué aparece la distorsión"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#2-1-por-que-aparece-la-distorsion" "Ir a 2.1 Por qué aparece la distorsión"
    A --> S2["2.2 Distorsión radial"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#2-2-distorsion-radial" "Ir a 2.2 Distorsión radial"
    A --> S3["2.3 Distorsión en coordenadas de píxel"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#2-3-distorsion-en-coordenadas-de-pixel" "Ir a 2.3 Distorsión en coordenadas de píxel"
    A --> S4["2.4 Distorsión de barril y de cojín"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#2-4-distorsion-de-barril-y-de-cojin" "Ir a 2.4 Distorsión de barril y de cojín"
    A --> S5["2.5 La distorsión no es una homografía"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#2-5-la-distorsion-no-es-una-homografia" "Ir a 2.5 La distorsión no es una homografía"
```


El modelo pinhole ideal supone que los rayos se proyectan perfectamente según la geometría perspectiva. Sin embargo, una cámara real tiene lentes, y las lentes deforman la imagen.

Por eso, además de estimar $`K`$`, `$`R`$` y `$`t`$, en calibración real también se estiman parámetros de distorsión.

Nos centraremos especialmente en la **distorsión radial**, que es una de las más importantes en visión por computador.

---


<a id="2-1-por-que-aparece-la-distorsion"></a>

## 2.1 Por qué aparece la distorsión




Toda óptica introduce cierto grado de distorsión. La distorsión suele ser más visible cuando:

- la distancia focal es pequeña,
- el campo de visión es grande,
- se usan lentes gran angular,
- los puntos están lejos del centro de la imagen.

Cuanto más abierto es el campo de visión, más se separa el comportamiento real de la lente del modelo pinhole ideal.

---


### 📝 Mini resumen

- Toda óptica introduce cierto grado de distorsión.

### ➡️ Siguiente lectura recomendada

Continúa con [2.2 Distorsión radial](#2-2-distorsion-radial).

<a id="2-2-distorsion-radial"></a>

## 2.2 Distorsión radial




La distorsión radial desplaza los puntos de la imagen según su distancia al centro.

Si un punto ideal del plano sensor es:

$$
(x,y)
$$

y su distancia radial al centro es:

$$
r = \sqrt{x^2 + y^2}
$$

entonces el modelo de distorsión radial utilizado es:

$$
x_d = (1 + k_1 r^2 + k_2 r^4)x
$$

$$
y_d = (1 + k_1 r^2 + k_2 r^4)y
$$

donde:

- $`(x,y)`$ son las coordenadas ideales sin distorsión.
- $`(x_d,y_d)`$ son las coordenadas distorsionadas.
- $`k_1`$` y `$`k_2`$ son los coeficientes de distorsión radial.
- $`r`$ mide la distancia del punto al centro de la imagen.

Esta misma idea se introduce en la sección [9. Distorsión radial](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes#9-distorsion-radial).

La distorsión radial se puede interpretar como un desplazamiento en la dirección radial:

$$
\delta_r = k_1r^2 + k_2r^4
$$

de forma que:

$$
x_d = x + x\delta_r
$$

$$
y_d = y + y\delta_r
$$

Es decir, el punto se desplaza en la dirección del vector $`(x,y)`$.

---


### 📝 Mini resumen

- La distorsión radial desplaza los puntos de la imagen según su distancia al centro.

### ➡️ Siguiente lectura recomendada

Continúa con [2.3 Distorsión en coordenadas de píxel](#2-3-distorsion-en-coordenadas-de-pixel).

<a id="2-3-distorsion-en-coordenadas-de-pixel"></a>

## 2.3 Distorsión en coordenadas de píxel




En la imagen digital no observamos directamente $`(x,y)`$, sino coordenadas de píxel.

Si el punto ideal en píxeles es:

$$
(u,v)
$$

y el punto distorsionado observado es:

$$
(u_d,v_d)
$$

entonces se expresa la distorsión radial en píxeles como:

$$
u_d = u + (u-u_0)\delta_r
$$

$$
v_d = v + (v-v_0)\delta_r
$$

con:

$$
\delta_r = k_1r^2 + k_2r^4
$$

Aquí:

- $`(u_0,v_0)`$ es el punto principal.
- $`(u,v)`$ es el píxel ideal sin distorsión.
- $`(u_d,v_d)`$ es el píxel realmente observado.
- $`\delta_r`$ controla cuánto se desplaza el punto.

Esta formulación es importante porque, en la práctica, lo único que observamos en una imagen real son los píxeles distorsionados $`(u_d,v_d)`$.

---

<img width="360" height="623" alt="image" src="https://github.com/user-attachments/assets/f7d789bc-af33-4a74-9703-7e6b69b48ad9" />

---


### 📝 Mini resumen

- En la imagen digital no observamos directamente $`(x,y)`$, sino coordenadas de píxel.

### ➡️ Siguiente lectura recomendada

Continúa con [2.4 Distorsión de barril y de cojín](#2-4-distorsion-de-barril-y-de-cojin).

<a id="2-4-distorsion-de-barril-y-de-cojin"></a>

## 2.4 Distorsión de barril y de cojín

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["2.4 Distorsión de barril y de cojín"]
    A --> I1["Distorsión de barril"]
    A --> I2["Distorsión de cojín"]
```


El signo de $`k_1`$ determina el tipo principal de distorsión.

### Distorsión de barril

Si:

$$
k_1 < 0
$$

aparece distorsión de barril.

En este caso, las líneas que no pasan por el centro tienden a curvarse hacia fuera.

Visualmente parece que la imagen se hincha desde el centro, como un barril.

### Distorsión de cojín

Si:

$$
k_1 > 0
$$

aparece distorsión de cojín.

En este caso, las líneas se curvan hacia dentro.

Visualmente parece que la imagen se comprime hacia el centro.

---

<img width="469" height="223" alt="image" src="https://github.com/user-attachments/assets/e5346803-11e9-4447-b238-0b3e8161926b" />

---


### 📝 Mini resumen

- El signo de $`k1`$ determina el tipo principal de distorsión.

### ➡️ Siguiente lectura recomendada

Continúa con [2.5 La distorsión no es una homografía](#2-5-la-distorsion-no-es-una-homografia).

<a id="2-5-la-distorsion-no-es-una-homografia"></a>

## 2.5 La distorsión no es una homografía




Una idea clave es que casi todas las transformaciones del modelo de cámara pueden expresarse mediante matrices homogéneas o transformaciones proyectivas, excepto la distorsión de lente.

La cadena ideal:

$$
M_W \longrightarrow M_C \longrightarrow m \longrightarrow m'
$$

puede describirse mediante transformaciones lineales en coordenadas homogéneas más una proyección perspectiva.

Sin embargo, la distorsión radial introduce términos como:

$$
r^2 = x^2 + y^2
$$

y:

$$
r^4 = (x^2+y^2)^2
$$

Por tanto, la transformación:

$$
(x,y) \longrightarrow (x_d,y_d)
$$

no es lineal ni proyectiva.

Por eso se dice que la distorsión radial **no es una homografía**.

Esta idea conecta directamente con la explicación de homografías en [6. Homografía 2D en visión por computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes#6-homografia-2d-en-vision-por-computador).

---


### 📝 Mini resumen

- Una idea clave es que casi todas las transformaciones del modelo de cámara pueden expresarse mediante matrices homogéneas o transformaciones proyectivas, excepto la distorsión de lente.


## 📝 Mini resumen del apartado 2

- **2.1 Por qué aparece la distorsión**
- **2.2 Distorsión radial**
- **2.3 Distorsión en coordenadas de píxel**
- **2.4 Distorsión de barril y de cojín**
- **2.5 La distorsión no es una homografía**

<a id="3-camara-calibrada-y-camara-no-calibrada"></a>

# 3. Cámara calibrada y cámara no calibrada

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    A["3. Cámara calibrada y cámara no calibrada"]
    A --> S1["3.1 Cámara calibrada"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#3-1-camara-calibrada" "Ir a 3.1 Cámara calibrada"
    A --> S2["3.2 Cámara no calibrada"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#3-2-camara-no-calibrada" "Ir a 3.2 Cámara no calibrada"
```


Hay que distinguir entre cámara calibrada y cámara no calibrada.

---


<a id="3-1-camara-calibrada"></a>

## 3.1 Cámara calibrada




Una cámara está calibrada si se conoce su matriz intrínseca $`K`$.

Si conocemos $`K`$, podemos pasar de píxeles a coordenadas normalizadas del sensor:

$$
\tilde{m} = K^{-1}\tilde{m}'
$$

Esto es muy importante porque permite trabajar con puntos expresados en el sistema geométrico de la cámara, eliminando el efecto de la conversión a píxeles.

En una cámara calibrada, un punto de imagen define un rayo 3D que sale del centro óptico de la cámara.

Si el punto normalizado es:

$$
m =
\begin{bmatrix}
x \\
y
\end{bmatrix}
$$

entonces el punto 3D correspondiente está sobre la recta:

$$
M =
Z
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix}
$$

donde $`Z`$ es la profundidad desconocida.

Es decir, un píxel no determina un punto 3D único, sino un rayo de posibles puntos 3D.

Esto conecta con la sección [5.5 Proyección 2D → 3D: el rayo de proyección](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes#5-5-proyeccion-2d-3d-el-rayo-de-proyeccion).

---


### 📝 Mini resumen

- Una cámara está calibrada si se conoce su matriz intrínseca $`K`$.

### ➡️ Siguiente lectura recomendada

Continúa con [3.2 Cámara no calibrada](#3-2-camara-no-calibrada).

<a id="3-2-camara-no-calibrada"></a>

## 3.2 Cámara no calibrada




Si $`K`$ no se conoce, entonces no podemos convertir directamente píxeles en coordenadas normalizadas del sensor.

En ese caso, todavía podemos relacionar puntos 3D y puntos 2D mediante la matriz de proyección completa:

$$
\lambda \tilde{m}' = P \tilde{M}
$$

pero no podemos separar fácilmente qué parte de esa transformación se debe a la geometría externa de la cámara y qué parte se debe a sus propiedades internas.

Por eso la calibración es tan importante: permite separar el modelo en componentes interpretables:

$$
P = K[R|t]
$$

---


### 📝 Mini resumen

- Si $`K`$ no se conoce, entonces no podemos convertir directamente píxeles en coordenadas normalizadas del sensor.


## 📝 Mini resumen del apartado 3

- **3.1 Cámara calibrada**
- **3.2 Cámara no calibrada**

<a id="4-procedimiento-general-de-calibracion"></a>

# 4. Procedimiento general de calibración

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    A["4. Procedimiento general de calibración"]
    A --> S1["4.1 Paso 1: proporcionar puntos 3D conocidos"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#4-1-paso-1-proporcionar-puntos-3d-conocidos" "Ir a 4.1 Paso 1: proporcionar puntos 3D co…"
    A --> S2["4.2 Paso 2: detectar las proyecciones en la imagen"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#4-2-paso-2-detectar-las-proyecciones-en-la-imagen" "Ir a 4.2 Paso 2: detectar las proyecciones…"
    A --> S3["4.3 Paso 3: aplicar el modelo de cámara"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#4-3-paso-3-aplicar-el-modelo-de-camara" "Ir a 4.3 Paso 3: aplicar el modelo de cáma…"
    A --> S4["4.4 Paso 4: aplicar el modelo de distorsión"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#4-4-paso-4-aplicar-el-modelo-de-distorsion" "Ir a 4.4 Paso 4: aplicar el modelo de dist…"
```


El procedimiento general de calibración se basa en obtener correspondencias entre puntos 3D conocidos y sus proyecciones 2D en la imagen.

Es decir, se necesitan pares:

$$
(M_i, m_i')
$$

donde:

- $`M_i`$ es un punto 3D conocido.
- $`m_i'`$ es su proyección observada en la imagen.

El objetivo es encontrar los parámetros del modelo de cámara que mejor explican esas correspondencias.

---

<img width="1268" height="367" alt="image" src="https://github.com/user-attachments/assets/b31e297e-43db-4e31-8168-7f991c19f155" />

---


<a id="4-1-paso-1-proporcionar-puntos-3d-conocidos"></a>

## 4.1 Paso 1: proporcionar puntos 3D conocidos




Primero se necesita un conjunto de puntos 3D conocidos:

$$
\{M_i\}
$$

En la práctica se suele usar un patrón de calibración, por ejemplo:

- un tablero de ajedrez,
- un patrón de círculos,
- una plantilla plana,
- un patrón 3D rígido.

El caso más habitual es un tablero de ajedrez porque sus esquinas son fáciles de detectar y sus coordenadas son conocidas si sabemos el tamaño real de cada cuadrado.

Por ejemplo, si el tablero es plano y cada cuadrado tiene lado $`s`$, podemos definir sus puntos como:

$$
M_{ij} =
\begin{bmatrix}
is \\
js \\
0
\end{bmatrix}
$$

Es decir, todos los puntos están sobre el plano:

$$
Z = 0
$$

En métodos generales como DLT 3D, los puntos no deben estar todos en un único plano. Sin embargo, el método de Zhang está diseñado precisamente para trabajar con patrones planos observados desde varias posiciones.

---

<img width="422" height="339" alt="image" src="https://github.com/user-attachments/assets/603e633d-b949-40a3-a1ad-8595c5404a6f" />

<img width="636" height="240" alt="image" src="https://github.com/user-attachments/assets/130f7a09-5270-4d1e-a165-e6c5b1a293b3" />

---


### 📝 Mini resumen

- Primero se necesita un conjunto de puntos 3D conocidos: $$ \{Mi\} $$ En la práctica se suele usar un patrón de calibración, por ejemplo: El caso más habitual es un tablero de ajedrez porque sus esquinas son fáciles de…

### ➡️ Siguiente lectura recomendada

Continúa con [4.2 Paso 2: detectar las proyecciones en la imagen](#4-2-paso-2-detectar-las-proyecciones-en-la-imagen).

<a id="4-2-paso-2-detectar-las-proyecciones-en-la-imagen"></a>

## 4.2 Paso 2: detectar las proyecciones en la imagen




Después se capturan imágenes del patrón y se detectan sus puntos característicos.

En el caso de un tablero de ajedrez, se detectan las esquinas internas de los cuadrados.

Para cada punto 3D conocido:

$$
M_i
$$

se obtiene su proyección en la imagen:

$$
m_i' =
\begin{bmatrix}
u_i \\
v_i
\end{bmatrix}
$$

Así se construye una lista de correspondencias:

$$
(M_i, m_i')
$$

En calibración es importante que los puntos detectados:

- sean precisos,
- cubran toda la imagen,
- aparezcan cerca del centro y también cerca de los bordes,
- se observen con distintas orientaciones del patrón.

La distribución uniforme de los puntos sobre la imagen es especialmente importante para estimar bien la distorsión de lente.

Si todos los puntos aparecen cerca del centro, la calibración no observará suficientemente el efecto de la distorsión radial, que suele ser más visible en los bordes.

---

<img width="362" height="384" alt="image" src="https://github.com/user-attachments/assets/0befb038-2df5-4d3c-b25b-38690bdd97c3" />

---


### 📝 Mini resumen

- Después se capturan imágenes del patrón y se detectan sus puntos característicos.

### ➡️ Siguiente lectura recomendada

Continúa con [4.3 Paso 3: aplicar el modelo de cámara](#4-3-paso-3-aplicar-el-modelo-de-camara).

<a id="4-3-paso-3-aplicar-el-modelo-de-camara"></a>

## 4.3 Paso 3: aplicar el modelo de cámara




Una vez obtenidas las correspondencias, se aplica el modelo de cámara:

$$
\lambda \tilde{m}_i' = P \tilde{M}_i
$$

con:

$$
P = KP_0D
$$

donde:

$$
P_0 =
\begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0
\end{bmatrix} =
[I|0]
$$

y:

$$
D =
\begin{bmatrix}
R & t \\
0_3^T & 1
\end{bmatrix}
$$

Como:

$$
P_0D = [R|t]
$$

entonces:

$$
P = K[R|t]
$$

Por tanto, la notación:

$$
P = KP_0D
$$

es equivalente a la notación usada en la página de formación de imágenes:

$$
P = K[R|t]
$$

---


### 📝 Mini resumen

- Una vez obtenidas las correspondencias, se aplica el modelo de cámara: $$ \lambda \tilde{m}i' = P \tilde{M}i $$ con: $$ P = KP0D $$ donde: $$ P0 = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{b…

### ➡️ Siguiente lectura recomendada

Continúa con [4.4 Paso 4: aplicar el modelo de distorsión](#4-4-paso-4-aplicar-el-modelo-de-distorsion).

<a id="4-4-paso-4-aplicar-el-modelo-de-distorsion"></a>

## 4.4 Paso 4: aplicar el modelo de distorsión




El modelo anterior supone una cámara ideal sin distorsión.

En una cámara real, el punto proyectado ideal $`(u,v)`$` no coincide exactamente con el punto observado `$`(u_d,v_d)`$.

Por eso se añade el modelo de distorsión radial:

$$
u_d = u + (u-u_0)\delta_r
$$

$$
v_d = v + (v-v_0)\delta_r
$$

con:

$$
\delta_r = k_1r^2 + k_2r^4
$$

El proceso de calibración debe encontrar los parámetros:

$$
K, R, t, k_1, k_2
$$

que mejor expliquen la diferencia entre las proyecciones esperadas y las observadas.

---


### 📝 Mini resumen

- El modelo anterior supone una cámara ideal sin distorsión.


## 📝 Mini resumen del apartado 4

- **4.1 Paso 1: proporcionar puntos 3D conocidos**
- **4.2 Paso 2: detectar las proyecciones en la imagen**
- **4.3 Paso 3: aplicar el modelo de cámara**
- **4.4 Paso 4: aplicar el modelo de distorsión**

<a id="5-error-de-reproyeccion"></a>

# 5. Error de reproyección

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    A["5. Error de reproyección"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


El criterio fundamental para evaluar una calibración es el **error de reproyección**.

Supongamos que tenemos un punto 3D real:

$$
M_i
$$

y que en la imagen hemos detectado su píxel real:

$$
m_i'
$$

Si usamos los parámetros estimados de la cámara, podemos proyectar $`M_i`$ y obtener una predicción:

$$
\hat{m}_i'
$$

El error de reproyección mide la distancia entre el punto observado y el punto predicho:

$$
e_i = \|m_i' - \hat{m}_i'\|
$$

El error cuadrático total para una imagen es:

$$
E = \sum_i \|m_i' - \hat{m}_i'\|^2
$$

Si hay varias imágenes del patrón, se suma sobre todas las imágenes y todos los puntos:

$$
E =
\sum_j
\sum_i
\|m_{ij}' - \hat{m}_{ij}'\|^2
$$

donde:

- $`i`$ recorre los puntos del patrón.
- $`j`$ recorre las imágenes.
- $`m_{ij}'`$ es el punto observado.
- $`\hat{m}_{ij}'`$ es el punto proyectado por el modelo estimado.

La calibración busca minimizar este error:

$$
\arg \min_{K,R_j,t_j,k_1,k_2}
\sum_j
\sum_i
\|m_{ij}' - \hat{m}_{ij}'\|^2
$$

Este ajuste final suele ser no lineal, porque la proyección perspectiva incluye divisiones por profundidad y la distorsión radial incluye términos cuadráticos y cuárticos.

La relación con las ecuaciones no lineales de la formación de imágenes se puede ver en [8.5 Ecuaciones no lineales resultantes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes#8-5-ecuaciones-no-lineales-resultantes).

---



## 📝 Mini resumen del apartado 5

- El apartado desarrolla **5. Error de reproyección** como bloque conceptual completo dentro de esta hoja.

<a id="6-metodo-dlt-para-calibracion"></a>

# 6. Método DLT para calibración

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    A["6. Método DLT para calibración"]
    A --> S1["6.1 Modelo usado por DLT"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#6-1-modelo-usado-por-dlt" "Ir a 6.1 Modelo usado por DLT"
    A --> S2["6.2 Ecuaciones lineales del DLT"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#6-2-ecuaciones-lineales-del-dlt" "Ir a 6.2 Ecuaciones lineales del DLT"
    A --> S3["6.3 Sistema homogéneo"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#6-3-sistema-homogeneo" "Ir a 6.3 Sistema homogéneo"
    A --> S4["6.4 Descomposición de P en K, R y t"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#6-4-descomposicion-de-p-en-k-r-y-t" "Ir a 6.4 Descomposición de P en K, R y t"
    A --> S5["6.5 Factorización de B"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#6-5-factorizacion-de-b" "Ir a 6.5 Factorización de B"
    A --> S6["6.6 Ambigüedad de signo"]
    click S6 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#6-6-ambiguedad-de-signo" "Ir a 6.6 Ambigüedad de signo"
    A --> S7["6.7 Limitaciones del método DLT"]
    click S7 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#6-7-limitaciones-del-metodo-dlt" "Ir a 6.7 Limitaciones del método DLT"
```


DLT significa **Direct Linear Transformation**.

Es un método lineal que permite estimar directamente la matriz de proyección:

$$
P
$$

a partir de correspondencias entre puntos 3D y puntos 2D.

El método DLT se usa para calcular:

$$
P
$$

asumiendo que la distorsión de lente es despreciable.

Después, a partir de $`P`$, se recuperan:

$$
K, R, t
$$

---


<a id="6-1-modelo-usado-por-dlt"></a>

## 6.1 Modelo usado por DLT




DLT parte de la ecuación:

$$
\lambda \tilde{m}' = P\tilde{M}_W
$$

donde:

$$
\tilde{m}' =
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix}
$$

y:

$$
\tilde{M}_W =
\begin{bmatrix}
X_W \\
Y_W \\
Z_W \\
1
\end{bmatrix}
$$

La matriz $`P`$ es:

$$
P =
\begin{bmatrix}
p_{11} & p_{12} & p_{13} & p_{14} \\
p_{21} & p_{22} & p_{23} & p_{24} \\
p_{31} & p_{32} & p_{33} & p_{34}
\end{bmatrix}
$$

Entonces:

$$
\lambda
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix} =
\begin{bmatrix}
p_{11} & p_{12} & p_{13} & p_{14} \\
p_{21} & p_{22} & p_{23} & p_{24} \\
p_{31} & p_{32} & p_{33} & p_{34}
\end{bmatrix}
\begin{bmatrix}
X_W \\
Y_W \\
Z_W \\
1
\end{bmatrix}
$$

Equivale a:

$$
\lambda u =
p_{11}X_W + p_{12}Y_W + p_{13}Z_W + p_{14}
$$

$$
\lambda v =
p_{21}X_W + p_{22}Y_W + p_{23}Z_W + p_{24}
$$

$$
\lambda =
p_{31}X_W + p_{32}Y_W + p_{33}Z_W + p_{34}
$$

Al dividir por la tercera ecuación aparecen las ecuaciones cartesianas:

$$
u =
\frac{
p_{11}X_W + p_{12}Y_W + p_{13}Z_W + p_{14}
}{
p_{31}X_W + p_{32}Y_W + p_{33}Z_W + p_{34}
}
$$

$$
v =
\frac{
p_{21}X_W + p_{22}Y_W + p_{23}Z_W + p_{24}
}{
p_{31}X_W + p_{32}Y_W + p_{33}Z_W + p_{34}
}
$$

Aunque estas ecuaciones son no lineales en coordenadas cartesianas, DLT evita trabajar directamente con las divisiones usando coordenadas homogéneas y reordenando los términos.

---


### 📝 Mini resumen

- DLT parte de la ecuación: $$ \lambda \tilde{m}' = P\tilde{M}W $$ donde: $$ \tilde{m}' = \begin{bmatrix} u \\ v \\ 1 \end{bmatrix} $$ y: $$ \tilde{M}W = \begin{bmatrix} XW \\ YW \\ ZW \\ 1 \end{bmatrix} $$ La matriz $P…

### ➡️ Siguiente lectura recomendada

Continúa con [6.2 Ecuaciones lineales del DLT](#6-2-ecuaciones-lineales-del-dlt).

<a id="6-2-ecuaciones-lineales-del-dlt"></a>

## 6.2 Ecuaciones lineales del DLT




Para cada correspondencia:

$$
M_i \leftrightarrow m_i'
$$

tenemos:

$$
u_i =
\frac{p_1^T \tilde{M}_i}{p_3^T \tilde{M}_i}
$$

$$
v_i =
\frac{p_2^T \tilde{M}_i}{p_3^T \tilde{M}_i}
$$

donde:

$$
p_1^T
$$

es la primera fila de $`P`$,

$$
p_2^T
$$

es la segunda fila de $`P`$,

y:

$$
p_3^T
$$

es la tercera fila de $`P`$.

Reordenando:

$$
p_1^T\tilde{M}_i - u_i p_3^T\tilde{M}_i = 0
$$

$$
p_2^T\tilde{M}_i - v_i p_3^T\tilde{M}_i = 0
$$

Cada punto genera dos ecuaciones lineales sobre los elementos de $`P`$.

Como $`P`$ tiene 12 elementos pero está definida salvo escala, tiene 11 grados de libertad.

Por tanto, se necesitan al menos 6 puntos 3D-2D para estimar $`P`$:

$$
6 \text{ puntos} \times 2 \text{ ecuaciones por punto} = 12 \text{ ecuaciones}
$$

En la práctica se usan más de 6 puntos y se resuelve un sistema sobredeterminado.

---


### 📝 Mini resumen

- Para cada correspondencia: $$ Mi \leftrightarrow mi' $$ tenemos: $$ ui = \frac{p1^T \tilde{M}i}{p3^T \tilde{M}i} $$ $$ vi = \frac{p2^T \tilde{M}i}{p3^T \tilde{M}i} $$ donde: $$ p1^T $$ es la primera fila de $P$, $$ p2…

### ➡️ Siguiente lectura recomendada

Continúa con [6.3 Sistema homogéneo](#6-3-sistema-homogeneo).

<a id="6-3-sistema-homogeneo"></a>

## 6.3 Sistema homogéneo




El DLT construye un sistema lineal de la forma:

$$
Ap = 0
$$

donde:

- $`A`$ contiene las ecuaciones generadas por las correspondencias.
- $`p`$` es el vector con los 12 elementos de `$`P`$.

Como la solución trivial $`p=0`$ no sirve, se impone una restricción de escala, normalmente resolviendo mediante SVD.

La solución se toma como el vector singular asociado al menor valor singular de $`A`$.

---


### 📝 Mini resumen

- El DLT construye un sistema lineal de la forma: $$ Ap = 0 $$ donde: Como la solución trivial $p=0$ no sirve, se impone una restricción de escala, normalmente resolviendo mediante SVD.

### ➡️ Siguiente lectura recomendada

Continúa con [6.4 Descomposición de P en K, R y t](#6-4-descomposicion-de-p-en-k-r-y-t).

<a id="6-4-descomposicion-de-p-en-k-r-y-t"></a>

## 6.4 Descomposición de P en K, R y t




Una vez estimada la matriz $`P`$, el siguiente paso es descomponerla en los parámetros de cámara.

Sabemos que:

$$
P = K[R|t]
$$

Se escribe esta descomposición como:

$$
P = [KR \quad Kt]
$$

Si definimos:

$$
B = KR
$$

y:

$$
b = Kt
$$

entonces:

$$
P = [B \quad b]
$$

La parte izquierda de $`P`$` es una matriz `$`3 \times 3`$:

$$
B = KR
$$

y la cuarta columna es:

$$
b = Kt
$$

El objetivo es recuperar $`K`$`, `$`R`$` y `$`t`$` a partir de `$`B`$` y `$`b`$.

---


### 📝 Mini resumen

- Una vez estimada la matriz $`P`$, el siguiente paso es descomponerla en los parámetros de cámara.

### ➡️ Siguiente lectura recomendada

Continúa con [6.5 Factorización de B](#6-5-factorizacion-de-b).

<a id="6-5-factorizacion-de-b"></a>

## 6.5 Factorización de B




A partir de:

$$
B = KR
$$

se tiene:

$$
B^{-1} = (KR)^{-1}
$$

Por propiedades de la inversa:

$$
B^{-1} = R^{-1}K^{-1}
$$

Como $`R`$ es una matriz de rotación:

$$
R^{-1} = R^T
$$

Dependiendo de la convención usada, se puede realizar una factorización tipo RQ, QR o QU para separar una matriz triangular superior y una matriz ortogonal.

Se propone hacer una factorización QU de:

$$
B^{-1}
$$

de manera que:

$$
B^{-1} = QU
$$

donde:

- $`Q`$ es una matriz ortogonal, asociada a la rotación.
- $`U`$` es triangular superior, asociada a `$`K^{-1}`$.

Como la inversa de una matriz triangular superior también es triangular superior, a partir de $`U`$` se puede recuperar `$`K`$.

Una vez obtenido $`K^{-1}`$, la traslación se obtiene de:

$$
b = Kt
$$

multiplicando por $`K^{-1}`$:

$$
t = K^{-1}b
$$

---


### 📝 Mini resumen

- A partir de: $$ B = KR $$ se tiene: $$ B^{-1} = (KR)^{-1} $$ Por propiedades de la inversa: $$ B^{-1} = R^{-1}K^{-1} $$ Como $R$ es una matriz de rotación: $$ R^{-1} = R^T $$ Dependiendo de la convención usada, se pue…

### ➡️ Siguiente lectura recomendada

Continúa con [6.6 Ambigüedad de signo](#6-6-ambiguedad-de-signo).

<a id="6-6-ambiguedad-de-signo"></a>

## 6.6 Ambigüedad de signo




La factorización no es completamente única.

Pueden aparecer distintas combinaciones de signos que producen la misma matriz $`P`$.

Para resolver esta ambigüedad, se fuerza a que los elementos diagonales de la matriz triangular asociada a $`K^{-1}`$ sean positivos.

Esto tiene sentido porque los parámetros focales de la cámara deben ser positivos:

$$
s_x > 0
$$

$$
s_y > 0
$$

---


### 📝 Mini resumen

- La factorización no es completamente única.

### ➡️ Siguiente lectura recomendada

Continúa con [6.7 Limitaciones del método DLT](#6-7-limitaciones-del-metodo-dlt).

<a id="6-7-limitaciones-del-metodo-dlt"></a>

## 6.7 Limitaciones del método DLT

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["6.7 Limitaciones del método DLT"]
    A --> I1["No modela distorsión de lente"]
    A --> I2["Requiere puntos 3D no degenerados"]
    A --> I3["Sensibilidad al ruido"]
    A --> I4["No impone perfectamente las restricciones de cámara"]
```


El método DLT es útil porque:

- es lineal,
- es sencillo,
- estima directamente la matriz $`P`$,
- puede servir como inicialización para métodos más complejos.

Sin embargo, tiene limitaciones importantes.

### No modela distorsión de lente

DLT asume que la distorsión es despreciable.

Por tanto, si la cámara tiene una distorsión radial significativa, la matriz $`P`$ estimada no explicará bien las observaciones.

### Requiere puntos 3D no degenerados

Para la calibración 3D general, los puntos usados no deben estar todos en un único plano.

Si todos los puntos son coplanares, la estimación de una matriz de cámara 3D general se vuelve degenerada.

### Sensibilidad al ruido

Como método lineal, DLT puede ser sensible al ruido en las correspondencias.

Por eso es habitual normalizar los puntos antes de resolver el sistema y después refinar la solución minimizando el error de reproyección.

### No impone perfectamente las restricciones de cámara

Una matriz $`P`$ estimada linealmente puede no descomponerse en una rotación perfectamente ortogonal y una matriz intrínseca físicamente válida.

Por eso, después de una solución lineal, suele hacerse una optimización no lineal.

---


### 📝 Mini resumen

- El método DLT es útil porque: Sin embargo, tiene limitaciones importantes.


## 📝 Mini resumen del apartado 6

- **6.1 Modelo usado por DLT**
- **6.2 Ecuaciones lineales del DLT**
- **6.3 Sistema homogéneo**
- **6.4 Descomposición de P en K, R y t**
- **6.5 Factorización de B**
- **6.6 Ambigüedad de signo**
- **6.7 Limitaciones del método DLT**

<a id="7-metodo-de-zhang"></a>

# 7. Método de Zhang

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    A["7. Método de Zhang"]
    A --> S1["7.1 Idea principal del método"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#7-1-idea-principal-del-metodo" "Ir a 7.1 Idea principal del método"
    A --> S2["7.2 Por qué se necesitan varias imágenes"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#7-2-por-que-se-necesitan-varias-imagenes" "Ir a 7.2 Por qué se necesitan varias imáge…"
```


El método de Zhang es uno de los métodos más usados en calibración práctica de cámaras.

Su principal ventaja es que no necesita un objeto 3D complejo. Basta con usar un patrón plano, normalmente un tablero de ajedrez, observado desde varias orientaciones.

Esto lo hace muy práctico:

- se puede imprimir un patrón,
- se fija sobre una superficie rígida plana,
- se toman varias imágenes desde distintas poses,
- se detectan las esquinas del patrón,
- se estima la cámara.

---


<a id="7-1-idea-principal-del-metodo"></a>

## 7.1 Idea principal del método




El método de Zhang se basa en que, si todos los puntos del patrón están sobre un plano, existe una homografía entre el plano del patrón y su imagen.

Si el patrón está en el plano:

$$
Z = 0
$$

entonces un punto del patrón puede escribirse como:

$$
\tilde{M} =
\begin{bmatrix}
X \\
Y \\
1
\end{bmatrix}
$$

La proyección de ese punto en la imagen se puede escribir como:

$$
\lambda \tilde{m}' =
K
\begin{bmatrix}
r_1 & r_2 & t
\end{bmatrix}
\begin{bmatrix}
X \\
Y \\
1
\end{bmatrix}
$$

donde:

- $`r_1`$` es la primera columna de `$`R`$.
- $`r_2`$` es la segunda columna de `$`R`$.
- $`t`$ es la traslación.

La matriz:

$$
H = K
\begin{bmatrix}
r_1 & r_2 & t
\end{bmatrix}
$$

es una homografía entre el plano del patrón y la imagen.

Por tanto:

$$
\lambda \tilde{m}' = H \tilde{M}
$$

Esta es la conexión fundamental entre calibración y homografías.

La idea se relaciona con la sección [6.1 Homografía como transformación entre planos](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes#6-1-homografia-como-transformacion-entre-planos).

---


### 📝 Mini resumen

- El método de Zhang se basa en que, si todos los puntos del patrón están sobre un plano, existe una homografía entre el plano del patrón y su imagen.

### ➡️ Siguiente lectura recomendada

Continúa con [7.2 Por qué se necesitan varias imágenes](#7-2-por-que-se-necesitan-varias-imagenes).

<a id="7-2-por-que-se-necesitan-varias-imagenes"></a>

## 7.2 Por qué se necesitan varias imágenes




Una única imagen de un patrón plano proporciona una homografía.

Pero una sola homografía no contiene suficiente información para estimar de forma robusta todos los parámetros intrínsecos.

Por eso el método de Zhang utiliza varias imágenes del mismo patrón plano, cada una tomada desde una orientación distinta.

Cada imagen genera una homografía diferente:

$$
H_1, H_2, \dots, H_N
$$

Todas esas homografías comparten la misma matriz intrínseca $`K`$, porque la cámara es la misma.

Lo que cambia de una imagen a otra son los parámetros extrínsecos:

$$
R_j, t_j
$$

Por tanto, el método usa varias homografías para recuperar una única matriz $`K`$ común y una pose distinta para cada imagen.

---


### 📝 Mini resumen

- Una única imagen de un patrón plano proporciona una homografía.


## 📝 Mini resumen del apartado 7

- **7.1 Idea principal del método**
- **7.2 Por qué se necesitan varias imágenes**

<a id="8-procedimiento-del-metodo-de-zhang"></a>

# 8. Procedimiento del método de Zhang

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    A["8. Procedimiento del método de Zhang"]
    A --> S1["8.1 Adquisición de datos"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#8-1-adquisicion-de-datos" "Ir a 8.1 Adquisición de datos"
    A --> S2["8.2 Paso 1: solución cerrada para K, R y t"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#8-2-paso-1-solucion-cerrada-para-k-r-y-t" "Ir a 8.2 Paso 1: solución cerrada para K,…"
    A --> S3["8.3 Restricciones geométricas usadas por Zhang"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#8-3-restricciones-geometricas-usadas-por-zhang" "Ir a 8.3 Restricciones geométricas usadas…"
    A --> S4["8.4 Cálculo de R y t a partir de H"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#8-4-calculo-de-r-y-t-a-partir-de-h" "Ir a 8.4 Cálculo de R y t a partir de H"
    A --> S5["8.5 Por qué la solución cerrada no es exacta"]
    click S5 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#8-5-por-que-la-solucion-cerrada-no-es-exacta" "Ir a 8.5 Por qué la solución cerrada no es…"
```


Se divide el método de Zhang en tres grandes pasos.

---


<a id="8-1-adquisicion-de-datos"></a>

## 8.1 Adquisición de datos




Primero se prepara el patrón de calibración.

El procedimiento típico es:

1. Imprimir una plantilla de calibración, normalmente un tablero de ajedrez.
2. Fijarla sobre una superficie plana y rígida.
3. Tomar varias imágenes del patrón desde distintas posiciones y orientaciones.
4. Detectar automáticamente las esquinas del tablero en cada imagen.
5. Asociar cada esquina detectada con su coordenada conocida en el patrón.

Es importante que las imágenes tengan variedad de poses.

No basta con mover el tablero paralelamente al plano de la imagen. Conviene inclinarlo, rotarlo y colocarlo en distintas zonas de la imagen para capturar mejor la geometría y la distorsión.

---


### 📝 Mini resumen

- Primero se prepara el patrón de calibración.

### ➡️ Siguiente lectura recomendada

Continúa con [8.2 Paso 1: solución cerrada para K, R y t](#8-2-paso-1-solucion-cerrada-para-k-r-y-t).

<a id="8-2-paso-1-solucion-cerrada-para-k-r-y-t"></a>

## 8.2 Paso 1: solución cerrada para K, R y t




El primer paso del método de Zhang es obtener una solución inicial en forma cerrada.

Este paso ignora inicialmente la distorsión radial.

Para cada imagen del patrón:

1. Se estima la homografía $`H_i`$ entre el plano del patrón y la imagen.
2. Se usan todas las homografías para estimar la matriz intrínseca $`K`$.
3. Se calcula $`R_i`$` y `$`t_i`$ para cada imagen.

Es una solución cerrada para los parámetros lineales:

$$
K, [R,t]
$$

Si hay $`N`$ imágenes, el número de incógnitas de este paso es:

$$
4 + 6N
$$

donde:

- 4 corresponden a los parámetros intrínsecos del modelo simplificado:

$$
s_x, s_y, u_0, v_0
$$

- $`6N`$ corresponden a los parámetros extrínsecos de cada imagen:

$$
R_j, t_j
$$

Cada pose tiene 6 grados de libertad: 3 de rotación y 3 de traslación.

---


### 📝 Mini resumen

- El primer paso del método de Zhang es obtener una solución inicial en forma cerrada.

### ➡️ Siguiente lectura recomendada

Continúa con [8.3 Restricciones geométricas usadas por Zhang](#8-3-restricciones-geometricas-usadas-por-zhang).

<a id="8-3-restricciones-geometricas-usadas-por-zhang"></a>

## 8.3 Restricciones geométricas usadas por Zhang




La homografía de cada vista puede escribirse como:

$$
H =
\begin{bmatrix}
h_1 & h_2 & h_3
\end{bmatrix} =
K
\begin{bmatrix}
r_1 & r_2 & t
\end{bmatrix}
$$

Por tanto:

$$
h_1 = \lambda K r_1
$$

$$
h_2 = \lambda K r_2
$$

$$
h_3 = \lambda K t
$$

De aquí:

$$
r_1 = \lambda K^{-1}h_1
$$

$$
r_2 = \lambda K^{-1}h_2
$$

$$
t = \lambda K^{-1}h_3
$$

La clave es que $`r_1`$` y `$`r_2`$ son columnas de una matriz de rotación.

Por tanto, deben cumplir:

$$
r_1^T r_2 = 0
$$

y:

$$
r_1^T r_1 = r_2^T r_2
$$

Es decir:

- $`r_1`$` y `$`r_2`$ son ortogonales.
- $`r_1`$` y `$`r_2`$ tienen la misma norma.

Estas restricciones permiten construir ecuaciones sobre $`K`$ a partir de cada homografía.

En la formulación clásica se define:

$$
B = K^{-T}K^{-1}
$$

y se resuelve un sistema lineal para obtener los elementos de $`B`$.

Después, a partir de $`B`$`, se recupera `$`K`$.

---


### 📝 Mini resumen

- La homografía de cada vista puede escribirse como: $$ H = \begin{bmatrix} h1 & h2 & h3 \end{bmatrix} = K \begin{bmatrix} r1 & r2 & t \end{bmatrix} $$ Por tanto: $$ h1 = \lambda K r1 $$ $$ h2 = \lambda K r2 $$ $$ h3 =…

### ➡️ Siguiente lectura recomendada

Continúa con [8.4 Cálculo de R y t a partir de H](#8-4-calculo-de-r-y-t-a-partir-de-h).

<a id="8-4-calculo-de-r-y-t-a-partir-de-h"></a>

## 8.4 Cálculo de R y t a partir de H




Una vez estimada $`K`$, se pueden recuperar los parámetros extrínsecos de cada imagen.

Dada una homografía:

$$
H =
\begin{bmatrix}
h_1 & h_2 & h_3
\end{bmatrix}
$$

se calcula un factor de escala:

$$
\lambda = \frac{1}{\|K^{-1}h_1\|}
$$

Entonces:

$$
r_1 = \lambda K^{-1}h_1
$$

$$
r_2 = \lambda K^{-1}h_2
$$

$$
r_3 = r_1 \times r_2
$$

$$
t = \lambda K^{-1}h_3
$$

Con esto se obtiene una estimación inicial de la pose del patrón respecto a la cámara para esa imagen.

Sin embargo, esta estimación no es perfecta.

---


### 📝 Mini resumen

- Una vez estimada $`K`$, se pueden recuperar los parámetros extrínsecos de cada imagen.

### ➡️ Siguiente lectura recomendada

Continúa con [8.5 Por qué la solución cerrada no es exacta](#8-5-por-que-la-solucion-cerrada-no-es-exacta).

<a id="8-5-por-que-la-solucion-cerrada-no-es-exacta"></a>

## 8.5 Por qué la solución cerrada no es exacta

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["8.5 Por qué la solución cerrada no es exacta"]
    A --> I1["La matriz R puede no ser perfectamente ortogonal"]
    A --> I2["Los puntos observados están distorsionados"]
```


Hay dos razones por las que la solución inicial de Zhang no es precisa.

### La matriz R puede no ser perfectamente ortogonal

Aunque teóricamente $`R`$ debe ser una matriz de rotación, los datos reales tienen ruido.

Por tanto, la matriz calculada puede no cumplir exactamente:

$$
R^TR = I
$$

ni:

$$
\det(R)=1
$$

### Los puntos observados están distorsionados

El método inicial usa homografías, pero una homografía solo modela transformaciones proyectivas entre planos.

Si los puntos de imagen están afectados por distorsión radial, entonces no existe una homografía exacta entre el patrón plano ideal y los puntos observados.

Por eso la solución cerrada solo se usa como inicialización.

Después se estima la distorsión y se refinan todos los parámetros.

---


### 📝 Mini resumen

- Hay dos razones por las que la solución inicial de Zhang no es precisa.


## 📝 Mini resumen del apartado 8

- **8.1 Adquisición de datos**
- **8.2 Paso 1: solución cerrada para K, R y t**
- **8.3 Restricciones geométricas usadas por Zhang**
- **8.4 Cálculo de R y t a partir de H**
- **8.5 Por qué la solución cerrada no es exacta**

<a id="9-estimacion-de-la-distorsion-en-zhang"></a>

# 9. Estimación de la distorsión en Zhang

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    A["9. Estimación de la distorsión en Zhang"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


El segundo paso del método de Zhang consiste en estimar los coeficientes de distorsión radial:

$$
k_1, k_2
$$

A partir de la solución inicial de $`K`$`, `$`R`$` y `$`t`$, podemos proyectar los puntos del patrón sin distorsión y obtener sus posiciones ideales:

$$
(u,v)
$$

También conocemos los puntos realmente observados en la imagen:

$$
(u_d,v_d)
$$

La diferencia entre ambos se explica mediante el modelo radial:

$$
u_d = u + (u-u_0)(k_1r^2 + k_2r^4)
$$

$$
v_d = v + (v-v_0)(k_1r^2 + k_2r^4)
$$

Restando:

$$
u_d - u = (u-u_0)(k_1r^2 + k_2r^4)
$$

$$
v_d - v = (v-v_0)(k_1r^2 + k_2r^4)
$$

Esto se puede escribir en forma matricial:

$$
\begin{bmatrix}
u_d-u \\
v_d-v
\end{bmatrix} =
\begin{bmatrix}
(u-u_0)r^2 & (u-u_0)r^4 \\
(v-v_0)r^2 & (v-v_0)r^4
\end{bmatrix}
\begin{bmatrix}
k_1 \\
k_2
\end{bmatrix}
$$

Para todos los puntos y todas las imágenes se construye un sistema lineal:

$$
d = Dk
$$

donde:

$$
k =
\begin{bmatrix}
k_1 \\
k_2
\end{bmatrix}
$$

La solución de mínimos cuadrados es:

$$
k = (D^TD)^{-1}D^Td
$$

Esta estimación proporciona una primera aproximación a la distorsión radial.

---



## 📝 Mini resumen del apartado 9

- El apartado desarrolla **9. Estimación de la distorsión en Zhang** como bloque conceptual completo dentro de esta hoja.

<a id="10-refinamiento-no-lineal"></a>

# 10. Refinamiento no lineal

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    A["10. Refinamiento no lineal"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


El tercer paso del método de Zhang consiste en refinar todos los parámetros resolviendo un problema de optimización no lineal.

La solución inicial viene de:

1. La estimación cerrada de $`K`$`, `$`R`$` y `$`t`$.
2. La estimación lineal de $`k_1`$` y `$`k_2`$.

A partir de esa inicialización se minimiza el error de reproyección:

$$
\arg \min_{K,R_j,t_j,k_1,k_2}
\sum_j
\sum_i
\|m_{ij}' - \hat{m}_{ij}'(M_{ij},K,R_j,t_j,k_1,k_2)\|^2
$$

donde:

- $`m_{ij}'`$ es el punto observado en la imagen.
- $`\hat{m}_{ij}'`$ es el punto proyectado por el modelo estimado.
- $`j`$ recorre las imágenes.
- $`i`$ recorre los puntos del patrón.

Este refinamiento ajusta simultáneamente:

- la matriz intrínseca $`K`$,
- los extrínsecos de cada imagen $`R_j,t_j`$,
- los coeficientes de distorsión $`k_1,k_2`$.

El objetivo es que los puntos proyectados por el modelo queden lo más cerca posible de los puntos detectados en las imágenes.

---

<img width="382" height="296" alt="image" src="https://github.com/user-attachments/assets/d29c8010-91fe-43bb-b7bc-839d2662640f" />

---



## 📝 Mini resumen del apartado 10

- El apartado desarrolla **10. Refinamiento no lineal** como bloque conceptual completo dentro de esta hoja.

<a id="11-numero-minimo-de-imagenes-en-zhang"></a>

# 11. Número mínimo de imágenes en Zhang

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 11

```mermaid
flowchart LR
    A["11. Número mínimo de imágenes en Zhang"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


Se analizan cuántas imágenes del patrón son necesarias.

Supongamos que tenemos:

- $`N`$ imágenes,
- $`M`$ esquinas detectadas por imagen.

Entonces tenemos:

$$
NM
$$

puntos observados.

Como cada punto proporciona dos coordenadas de imagen, hay:

$$
2NM
$$

ecuaciones.

Las incógnitas son:

$$
4 + 6N
$$

donde:

- 4 son los parámetros intrínsecos:

$$
s_x, s_y, u_0, v_0
$$

- $`6N`$` son los parámetros extrínsecos de las `$`N`$ imágenes.

Para que el sistema tenga suficientes restricciones:

$$
2NM \geq 4 + 6N
$$

Reordenando:

$$
2NM - 6N \geq 4
$$

$$
2N(M-3) \geq 4
$$

$$
N(M-3) \geq 2
$$

Por tanto:

$$
N \geq \frac{2}{M-3}
$$

con:

$$
M > 3
$$

El mínimo teórico es:

$$
N = 2
$$

imágenes con:

$$
M = 4
$$

puntos cada una.

Sin embargo, en la práctica se usan muchas más imágenes y muchos más puntos para obtener una calibración robusta.

Existe un caso particular:

$$
N = 1, \quad M = 6
$$

Pero una sola imagen de un patrón plano no es una solución válida para calibración completa, porque todos los puntos son coplanares y no aportan suficiente información tridimensional.

---



## 📝 Mini resumen del apartado 11

- El apartado desarrolla **11. Número mínimo de imágenes en Zhang** como bloque conceptual completo dentro de esta hoja.

<a id="12-comparacion-entre-dlt-y-zhang"></a>

# 12. Comparación entre DLT y Zhang

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 12

```mermaid
flowchart LR
    A["12. Comparación entre DLT y Zhang"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


| Aspecto | DLT | Zhang |
|---|---|---|
| Tipo de datos | Puntos 3D-2D | Puntos de un patrón plano en varias imágenes |
| Patrón necesario | Idealmente 3D, no coplanar | Plano, por ejemplo tablero de ajedrez |
| Distorsión | No se considera inicialmente | Se estima explícitamente |
| Modelo principal | Matriz de proyección $`P`$ | Homografías entre plano e imagen |
| Solución inicial | Lineal | Cerrada usando homografías |
| Refinamiento | Recomendable | Parte esencial del método |
| Uso práctico | Calibración simple o inicialización | Calibración real de cámaras |
| Limitación principal | Mala precisión si hay distorsión | Necesita varias imágenes bien distribuidas |

---



## 📝 Mini resumen del apartado 12

- El apartado desarrolla **12. Comparación entre DLT y Zhang** como bloque conceptual completo dentro de esta hoja.

<a id="13-interpretacion-conceptual"></a>

# 13. Interpretación conceptual

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 13

```mermaid
flowchart LR
    A["13. Interpretación conceptual"]
    A --> S1["13.1 Cómo es la cámara por dentro"]
    click S1 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#13-1-como-es-la-camara-por-dentro" "Ir a 13.1 Cómo es la cámara por dentro"
    A --> S2["13.2 Dónde estaba la cámara en cada imagen"]
    click S2 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#13-2-donde-estaba-la-camara-en-cada-imagen" "Ir a 13.2 Dónde estaba la cámara en cada i…"
    A --> S3["13.3 Cómo de deformada está la imagen"]
    click S3 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#13-3-como-de-deformada-esta-la-imagen" "Ir a 13.3 Cómo de deformada está la imagen"
    A --> S4["13.4 Qué tan buena es la calibración"]
    click S4 "https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Calibración-de-la-Cámara#13-4-que-tan-buena-es-la-calibracion" "Ir a 13.4 Qué tan buena es la calibración"
```


La calibración puede entenderse como una forma de responder a las siguientes preguntas.

---


<a id="13-1-como-es-la-camara-por-dentro"></a>

## 13.1 Cómo es la cámara por dentro




Esto lo describe la matriz intrínseca:

$$
K =
\begin{bmatrix}
s_x & 0 & u_0 \\
0 & s_y & v_0 \\
0 & 0 & 1
\end{bmatrix}
$$

Aquí se codifica:

- la distancia focal en píxeles,
- el centro principal,
- la conversión del plano sensor a la matriz imagen.

---


### 📝 Mini resumen

- Esto lo describe la matriz intrínseca: $$ K = \begin{bmatrix} sx & 0 & u0 \\ 0 & sy & v0 \\ 0 & 0 & 1 \end{bmatrix} $$ Aquí se codifica:

### ➡️ Siguiente lectura recomendada

Continúa con [13.2 Dónde estaba la cámara en cada imagen](#13-2-donde-estaba-la-camara-en-cada-imagen).

<a id="13-2-donde-estaba-la-camara-en-cada-imagen"></a>

## 13.2 Dónde estaba la cámara en cada imagen




Esto lo describen los parámetros extrínsecos:

$$
R_j, t_j
$$

Cada imagen del patrón tiene su propia pose.

Por eso, en calibración con varias imágenes, hay una única matriz $`K`$`, pero varios pares `$`(R_j,t_j)`$.

---


### 📝 Mini resumen

- Esto lo describen los parámetros extrínsecos: $$ Rj, tj $$ Cada imagen del patrón tiene su propia pose.

### ➡️ Siguiente lectura recomendada

Continúa con [13.3 Cómo de deformada está la imagen](#13-3-como-de-deformada-esta-la-imagen).

<a id="13-3-como-de-deformada-esta-la-imagen"></a>

## 13.3 Cómo de deformada está la imagen




Esto lo describen los parámetros de distorsión:

$$
k_1, k_2
$$

Estos parámetros indican cómo se alejan los píxeles observados de la proyección ideal del modelo pinhole.

---


### 📝 Mini resumen

- Esto lo describen los parámetros de distorsión: $$ k1, k2 $$ Estos parámetros indican cómo se alejan los píxeles observados de la proyección ideal del modelo pinhole.

### ➡️ Siguiente lectura recomendada

Continúa con [13.4 Qué tan buena es la calibración](#13-4-que-tan-buena-es-la-calibracion).

<a id="13-4-que-tan-buena-es-la-calibracion"></a>

## 13.4 Qué tan buena es la calibración




Esto se evalúa con el error de reproyección:

$$
\sum_j \sum_i
\|m_{ij}' - \hat{m}_{ij}'\|^2
$$

Una buena calibración debe producir un error de reproyección pequeño y una distribución de errores razonablemente uniforme en toda la imagen.

---


### 📝 Mini resumen

- Esto se evalúa con el error de reproyección: $$ \sumj \sumi \|m{ij}' - \hat{m}{ij}'\|^2 $$ Una buena calibración debe producir un error de reproyección pequeño y una distribución de errores razonablemente uniforme en…


## 📝 Mini resumen del apartado 13

- **13.1 Cómo es la cámara por dentro**
- **13.2 Dónde estaba la cámara en cada imagen**
- **13.3 Cómo de deformada está la imagen**
- **13.4 Qué tan buena es la calibración**

<a id="14-relacion-con-la-formacion-de-imagenes"></a>

# 14. Relación con la formación de imágenes

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 14

```mermaid
flowchart LR
    A["14. Relación con la formación de imágenes"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


La página de formación de imágenes construye el modelo directo:

$$
M_W \longrightarrow m'
$$

La calibración estudia cómo obtener los parámetros de ese modelo a partir de observaciones.

La relación entre ambos temas puede resumirse así:

| Formación de imágenes | Calibración de cámara |
|---|---|
| Parte de $`K,R,t`$` conocidos | Intenta estimar `$`K,R,t`$ |
| Proyecta puntos 3D a píxeles | Usa puntos 3D y píxeles para recuperar la cámara |
| Modelo directo | Problema inverso |
| Explica cómo se genera la imagen | Explica cómo se encuentra el modelo de la cámara |
| Puede incluir distorsión | Estima los parámetros de distorsión |

En formación de imágenes se escribe:

$$
\lambda \tilde{m}' = K[R|t]\tilde{M}_W
$$

En calibración se busca resolver:

$$
\{(M_i,m_i')\}
\quad \longrightarrow \quad
K,R,t,k_1,k_2
$$

---



## 📝 Mini resumen del apartado 14

- El apartado desarrolla **14. Relación con la formación de imágenes** como bloque conceptual completo dentro de esta hoja.

<a id="15-sintesis-de-la-calibracion-de-camara"></a>

# 15. Síntesis de la calibración de cámara

## 📚 Bibliografía y enlaces de interés
- [OpenCV — Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html) — Referencia oficial para modelo pinhole, calibración, geometría estéreo y reconstrucción.
- [Multiple View Geometry in Computer Vision — Hartley & Zisserman](https://www.robots.ox.ac.uk/~vgg/hzbook/) — Referencia clásica para geometría proyectiva, cámaras y visión multivista.
- [Computer Vision: Algorithms and Applications — Szeliski](https://szeliski.org/Book/) — Texto de referencia general para formación de imagen, estimación geométrica y visión multivista.


## 🧠 Mapa del apartado 15

```mermaid
flowchart LR
    A["15. Síntesis de la calibración de cámara"]
    A --> B["Fundamento e interpretación"]
    A --> C["Aplicación dentro de la visión"]
```


La calibración de cámara permite obtener los parámetros necesarios para usar una cámara en tareas de visión 3D.

El modelo ideal de cámara se basa en:

$$
\lambda \tilde{m}' = K[R|t]\tilde{M}_W
$$

donde:

- $`K`$ contiene los parámetros intrínsecos.
- $`R,t`$ contienen los parámetros extrínsecos.
- $`P = K[R|t]`$ es la matriz de proyección.

En una cámara real también hay que considerar la distorsión radial:

$$
x_d = (1+k_1r^2+k_2r^4)x
$$

$$
y_d = (1+k_1r^2+k_2r^4)y
$$

o, en píxeles:

$$
u_d = u + (u-u_0)\delta_r
$$

$$
v_d = v + (v-v_0)\delta_r
$$

con:

$$
\delta_r = k_1r^2+k_2r^4
$$

El procedimiento general de calibración consiste en:

1. Obtener puntos 3D conocidos del patrón.
2. Detectar sus proyecciones 2D en la imagen.
3. Estimar los parámetros del modelo de cámara.
4. Estimar la distorsión.
5. Refinar todos los parámetros minimizando el error de reproyección.

El método **DLT** estima directamente la matriz de proyección $`P`$ mediante un sistema lineal, pero no modela la distorsión de lente y necesita puntos 3D no degenerados.

El método **Zhang** utiliza varias imágenes de un patrón plano, estima homografías entre el patrón y cada imagen, obtiene una solución inicial para $`K,R,t`$, estima la distorsión radial y finalmente refina todos los parámetros mediante optimización no lineal.

Por eso, en la práctica, Zhang es uno de los métodos más utilizados para calibrar cámaras reales.


## 📝 Mini resumen del apartado 15

- El apartado desarrolla **15. Síntesis de la calibración de cámara** como bloque conceptual completo dentro de esta hoja.

---

## 🔗 Conexiones de la hoja

| Destino | Relación |
|---|---|
| [Formación de Imágenes](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Formación-de-Imágenes) | Continuación o concepto directamente relacionado con esta hoja. |
| [Reconstrucción 3D](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/Reconstrucción-3D) | Continuación o concepto directamente relacionado con esta hoja. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Fuente canónica para álgebra, transformaciones y herramientas matemáticas generales. |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fuente canónica para detalles generales de Python, C++ y organización de código. |

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver al inicio](#inicio)  
[🌐 Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
