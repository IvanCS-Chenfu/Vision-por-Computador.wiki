# Cámara
## Utilizar Cámara [(1_Abrir_Camara.py)](https://github.com/IvanCS-Chenfu/OpenCV/blob/main/Tutorial/1_Abrir_Camara.py)
`cap = cv2.VideoCapture(0)`: Abre la cámara.

`ret, frame = cap.read()`: Obtiene el frame de la cámara y un booleano `ret` que indica si se ha conseguido leer el frame.

`cap.release()`: Necesario para liberar la cámara.

## Guardar Video [(2_Guardar_Video.py)](https://github.com/IvanCS-Chenfu/OpenCV/blob/main/Tutorial/2_Guardar_Video.py)
`Video = "Nombre.mp4"`: Asignar un nombre al video.

`fourcc = cv2.VideoWriter_fourcc(*"mp4v")`: Asignar formato `mp4` al video.

`fps = 30`: Asignar velocidad de fps al video.

`frame_width = int(cap.get(3))`: Asignar anchura al video.

`frame_height = int(cap.get(4))`: Asignar altura al video.

`out = cv2.VideoWriter(Video, fourcc, fps, (frame_width, frame_height))`: Crear el objeto del video.

`out.write(frame)`: Guardar cada fotograma en el objeto del video.

`out.release()`: Parar la grabación.

## Condición
`cap.isOpened()`: Devuelve "true" cuando la cámara esta abierta.

# Imágenes
## Actuar

# Comunes

`cv2.imshow("Nombre", im)`: Se habre una ventana llamada `Nombre` en la cual se muestra la imagen `im`

`cv2.destroyAllWindows()`: Cierra todas las ventanas.

`cv2.waitKey(n)`: espera `n` milisegundos a que el usuario presione una tecla. Si la presiona, devuelve el código ASCII de la misma y si no la prisiona, sigue el programa. Si `n` es 0, el tiempo de espera es infinito.
