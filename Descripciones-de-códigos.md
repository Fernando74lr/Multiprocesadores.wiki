# Primer parcial.

### Crear simple archivo txt.
Este código es bastante simple, solo consiste en crear un archivo con formato 'txt' como prueba para las siguientes actividades.

![evidencia](https://user-images.githubusercontent.com/39963559/197284589-0f3f6846-7e32-4dd7-ba2e-acaa1194fe8e.png)


### Introducción a los threads.
En este código se tuvo la intención de tener una primera introducción a los 'hilos de ejecución', donde pudimos observar un ejemplo sencillo con puras impresiones en consola que mostraron un poco el comportamiento de los threads y cómo estos son llamados.


### Area bajo la curva con y sin threads.
Estos códigos consisten en calcular (con 1 método) el área bajo la curva, en la evidencia se muestra el resultado que es: Pi.

![evidencia](https://user-images.githubusercontent.com/39963559/197284511-7aa513d6-9311-471e-b332-17a29fd88096.png)
![evidencia](https://user-images.githubusercontent.com/39963559/197284533-9b091ea2-4c25-4831-82c1-ace7caf2d7c6.png)


### Cálculo de número de euler con y sin threads.
Estos códigos consisten en calcular (con 1 método) el número de Euler, lo que se busca es comparar los tiempos de ejecución cuando se utilizan los threads, porque se espera que optimizen el proceso al igual que el área de la curva.

# Segundo parcial.
A partir del último código del primer parcial se utiliza multithreading.

El multithreading es el resultado de una interacción entre el hardware y el software. Los
programas y procesos se dividen en hilos individuales y la CPU los procesa en estas
unidades más pequeñas. Se distingue entre el multithreading basado en hardware y el basado en software.

En este caso realizamos diferentes tipos de ejercicios con programación en paralelo
utilizando la librería OpenMP y usando nueva funcionalidades como for, schedule, collapse,
sections, etc.

### Imagen en gris.
En este primer código del segundo parcial se nos introdujo a la manipulación de imágenes, más en específico los 'pixeles'. En este caso convertimos una imagen a color a una en escala de grises utilizando uno de muchos métodos.

![image](https://user-images.githubusercontent.com/39963559/197284815-868cc1ba-2ecb-40b4-9ab7-53cf6ab4d241.png)


### Imagen en rojo, verde y azul.
En este segundo caso convertimos una imagen a color para convetirla a solo los colores primarios rojo, verde y azul (RGB) por separado.

![evidencia_juntos](https://user-images.githubusercontent.com/39963559/197285103-e1bd6f89-92a3-483b-97a7-c3ee1b66a026.jpg)


### Actividad 2.1.
En esta primera actividad del segundo parcial se manipuló una imagen para voltearla tanto horizontal como verticalmente, además de convertirlo a escala e grises.

- Pasar imagen a escala de grises.
- Implementar paralelización.
- Hacer uso de memoria dinámica con malloc.
- Girar horizontalmente la imagen.
- Girar verticalmente la imagen.

![image](https://user-images.githubusercontent.com/39963559/197285050-a5feb07f-7820-4ad6-acb0-38647168ff49.png)


### Actividad 2.2.
En esta segunda actividad del segundo parcial se realizaron las siguientes especificaciones:

- Pasar imagen a escala de grises.
- Implementar paralelización.
- Girar horizontalmente la imagen.
- Hacer uso de memoria dinámica con malloc.
- Tiempo de ejecución con respecto a la tarea realizada sin el uso de threads.
- Generar 2 archivos .gif

![act_2_2_gif](https://user-images.githubusercontent.com/39963559/197284724-6300e99e-e2bd-4445-8589-7df1dcb661a2.gif)


