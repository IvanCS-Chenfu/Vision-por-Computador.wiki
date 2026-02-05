# Índice

- [1. Adquisición de la Imágen](#1-Adquisición-de-la-Imágen)

- [2. Técnicas de Iluminación](#2-Técnicas-de-Iluminación)
   - [2.1. Explicación](#21-Explicación)
   - [2.2. Apertura y Velocidad de Obturación](#22-Apertura-y-Velocidad-de-Obturación)
   - [2.3. Tipos de Iluminación](#23-Tipos-de-Iluminación)
   - [2.4. Tipos de Fuentes](#24-Tipos-de-Fuentes)

- [3. Representación del Color](#3-Representación-del-Color)
   - [3.1. RGB](#31-RGB)
   - [3.2. CMY](#32-CMY)
   - [3.3. HSV](#33-HSV)
   - [3.4. LAB](#34-LAB)

- [4. Tipos de Cámaras](#4-Tipos-de-Cámaras)
   - [4.1. Explicación](#41-Explicación)
   - [4.2. De Tubo de Vacío](#42-De-Tubo-de-Vacío)
   - [4.3. De Estado Sólido](#43-De-Estado-Sólido)

- [5. Proceso de Digitalización](#5-Proceso-de-Digitalización)
   - [5.1. Muestreo](#51-Muestreo)
   - [5.2. Cuantificación](#52-Cuantificación)

- [6. Sistemas](#6-Sistemas)
   - [6.1. Transporte](#61-Transporte)
   - [6.2. Sistemas de Visión](#62-Sistemas-de-Visión)



# 1. Adquisición de la Imágen
<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/b82c756c-cbde-4495-9e77-d48ae07cacfa" />
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/83821f3d-f736-4497-85ee-5aea5464061b" />
</p>

# 2. Técnicas de Iluminación
## 2.1. Explicación
Las cámaras captan la luz reflejada de los objetos. Si controlamos la luz, controlamos la forma en la que la cámara va a ver ese objeto. Al ojo humano le es fácil ver un objeto de la misma forma teniendo distintas fuentes de luz, sin embargo, a una cámara le es mucho más difícil y costoso (muchos filtros de software).

## 2.2. Apertura y Velocidad de Obturación
Dependiendo de la cantidad de luz que entre en la cámara y de las fotos que pueda hacer por segundo, se verá mejor o peor la imagen.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/a3f4d282-a113-447e-b26e-0c35f5b51dcb" />
</p>

## 2.3. Tipos de Iluminación
- Iluminación Frontal: Es útil en superficies con pocos reflejos (papel, tela…)

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/4c6fe7a4-de85-4cd5-91ce-e413f0b667ed" />
</p>

- Iluminación Lateral: Útil para ciertos detalles de piezas que solo se ven orientando la luz de dicha forma (los pequeños objetos y las hendiduras aparecen en negro).

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/dc203630-de37-4f03-820b-aa60348afcdc" />
</p>

- Iluminación por Campo Oscuro: Útil para resaltar los defectos superficiales (grietas, surcos.)

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/aebdb879-96af-4027-8372-0c15bf6ed23b" />
</p>

- Iluminación por Contraste: Útil para reconocer la silueta del objeto y realizar mediciones muy precisas. Si el material es transparente o translucido, se pueden ver manchas, rayas y grietas.

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/f8f54e78-0a9b-4e70-9e9e-743855c0f9bd" />
</p>

- Iluminación Difusa sobre el Mismo eje (Iluminación Coaxial): Utilizada para iluminar objetos reflectantes. 

<p align="center">
   <img  height="350" alt="image" src="https://github.com/user-attachments/assets/d79935d4-468f-4bf5-87b9-7c8a5404971b" />
</p>

- Iluminación Difusa tipo Domo: Ofrece el máximo nivel de rendimiento en cuanto a iluminación difusa. Útil para objetos reflectantes complejos.

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/47b8413b-a5c9-4333-af72-e76e1dd48ec5" />
</p>

- Iluminación Difusa tipo Domo Plano: Es igual que el anterior, pero ocupa menos espacio. Tiene una lámina de material que difracta la luz perpendicularmente.

<p align="center">
   <img  height="300" alt="image" src="https://github.com/user-attachments/assets/fda48f69-1116-4c10-a715-788f25436994" />
</p>

- Iluminación Estructurada: Es utilizado para determinar la tercera dimensión de un objeto. Se utiliza una fuente de luz (generalmente un láser) en un ángulo conocido de forma que, viendo la distorsión con la luz, se puede medir la profundidad. 

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/4cff8513-e7e3-465e-88bb-d892fb59f8d3" />
</p>

## 2.4. Tipos de Fuentes
- LED: Debido a la polarización directa de un diodo, circula por él una corriente eléctrica que emite luz. La longitud de onda de esta luz depende del material semiconductor del diodo. Es eficiente energéticamente, barato y con larga vida, sin embargo, no tienen gran intensidad comparado con otros. El espectro es desde el ultravioleta hasta el infrarrojo.

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/b8c1a227-6415-4c3b-88d7-57ef7b099c2f" />
</p>

- Fibra Óptica: Por ahora proporciona la luz más intensa. Más que una fuente es una forma de enfocar y conducir una luz creada por otra fuente. Proporciona luz fría, así que es ideal para sistemas en los que el calor sea un inconveniente. 

<p align="center">
   <img height="175" alt="image" src="https://github.com/user-attachments/assets/a738d7b1-c9b5-4f22-b36f-0b897051c928" />
</p>

- Fluorescentes: Utilizan vapor de mercurio a baja presión para iluminar, produciendo que sean eficientes energéticamente. Es muy frágil y las lámparas creadas no pueden ser de todas las formas que queramos. Estas lámparas funcionan a una frecuencia determinada y, si esta es baja, este parpadeo se puede apreciar en las cámaras (en industria se necesita que funcionen a mínimo 25kHz).

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/61c437b5-6aad-41e3-b9bf-0fbfc549ec31" />
</p>

- Láser: Utilizadas para la iluminación estructurada.

<p align="center">
   <img  height="250" alt="image" src="https://github.com/user-attachments/assets/fa19edbf-a4a8-43ab-b76b-1483c3cef320" />
</p>

# 3. Representación del Color
## 3.1. RGB
Está basado en cómo nuestro ojo interpreta el color. Se pinta sobre un fondo negro (todo a 0).
- R: Nivel de Rojo del pixel.
- G: Nivel de Verde del pixel.
- B: Nivel de Azul del pixel.
- Intensidad: $0.3 ∗ R + 0.59 ∗ G + 0.11 ∗ B$

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/c8fe3d0c-d340-4d26-b7dd-d60f376f38ae" />
</p>

## 3.2. CMY
Es útil para impresoras ya que se pinta sobre un fondo blanco (todo a 0).
- C: Nivel de Cian del pixel.
- M: Nivel de Magenta del pixel.
- Y: Nivel de Amarillo del pixel. 

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/c03cc582-dabd-4344-9cee-e32fda22b8e0" />
</p>

$$
\begin{bmatrix}
C \\
Y \\
M
\end{bmatrix}
= 1-
\begin{bmatrix}
R \\
G \\
B
\end{bmatrix}
$$

## 3.3. HSV
Es lo más útil para procesar la imagen a color en un computador.
- H (Matiz): Clasifica los colores, es decir, la variación de esta característica hace que el pixel pase de un color a otro (pasa por todos los colores).
- S (Saturación): Cuanto menor sea el valor, más se acercará al gris (escala del negro al blanco) dicho pixel y menos se acercará al color dado por el parámetro "H".
- V (Valor): Cuanto mayor sea más claro será y menos oscuro, es decir, determina qué escala de gris es dicho color. 

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/7d13c554-f6a6-4540-a735-e46415752052" />
</p>

## 3.4. LAB
- L: Nivel de Gris del pixel.
- A: Moverse por el eje verde-rojo.
- B: Moverse por el eje amarillo-azul. 

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/88e61bc6-82a3-4cdb-903c-9cc86246b516" />
</p>


# 4. Tipos de Cámaras
## 4.1. Explicación
## 4.2. De Tubo de Vacío
## 4.3. De Estado Sólido
### 4.3.1. CCD (Charge Coupled Device)
### 4.3.2. CMOS (Complementary Metal Oxide Semiconductor)
### 4.3.3. Obtención del Color

# 5. Proceso de Digitalización
## 5.1. Muestreo
## 5.2. Cuantificación

# 6. Sistemas
## 6.1. Transporte
## 6.2. Sistemas de Visión

# [Bibliografía](https://github.com/user-attachments/files/25093907/Tema.2.pdf)