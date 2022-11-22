# Creando un Servidor Privado Virtual (VPS)


## 1.- Creamos una cuenta de Amazon Web Services.
![image](https://user-images.githubusercontent.com/39963559/202839475-4615fc3e-9048-497e-94cc-d398fb9eaa3d.png)

## 2.- Definimos a nuestro usuario raíz con todos los permisos.
![image](https://user-images.githubusercontent.com/39963559/202839510-f0911489-83d8-4da3-b129-35fb80c38f05.png)

## 3.- En el dashboard inicial de AWS seleccionamos la opción "Launch a virtual machine"
![image](https://user-images.githubusercontent.com/39963559/202839657-0be93017-8d17-4192-bca9-fc917bf8c47e.png)

## 4.- Comenzamos a configurar el servidor

Definimos el nombre "my-first-server".

![image](https://user-images.githubusercontent.com/39963559/202840285-ff379703-827c-4dbe-aed3-e1f778ba7583.png)

Seleccionamos:
- Sistema operativo Ubuntu 20.04
- SSD
- Arquitectura de 64 bits.
- 2 vCPU
- 4 GiB Memory

![image](https://user-images.githubusercontent.com/39963559/202840297-6ad89b12-e9b8-4a8c-82c4-5017e7b6209c.png)

Ahora creamos un Key Pair de tipo RSA llamado "fernando-lr" para acceder a nuestra instancia y con un tipo de formato ".ppk" para poderlo utilizar con PuTTY posteriormente.

![image](https://user-images.githubusercontent.com/39963559/202840604-fe88711e-f435-4e54-ae4e-f9c0c8b7948b.png)

Guardamos en un lugar seguro nuestra Key Pair generada.

![image](https://user-images.githubusercontent.com/39963559/202840762-c8b35fd2-730a-41d1-9051-be83d67cf4a4.png)

Configuramos la red en donde creamos un grupo de seguridad con la IP **187.189.33.68** el cual permite el tráfico
- SSH
- HTTP
- HTTPS

![image](https://user-images.githubusercontent.com/39963559/202841169-5e12a344-e80f-416b-ba2a-5d4af79e6971.png)

Configuramos nuestro almacenamiento con 10 GiB en el volumen raíz.

![image](https://user-images.githubusercontent.com/39963559/202841400-44df216f-af78-4b3e-9718-5edd28a50929.png)

Terminamos de crear la instancia y podremos ver el dashboard

![image](https://user-images.githubusercontent.com/39963559/202841438-312ef3be-597d-434a-9fc3-033f1255db08.png)
![image](https://user-images.githubusercontent.com/39963559/203127249-967172a2-4e88-4ba2-94d0-25863fa17223.png)


## 5.- Conectarnos al servidor

Intentaremos conectarnos a nuestra instancia con el nombre de usuario "ubuntu" que viene por default via PuTTY utilizando nuestra IP Pública: 18.188.57.216, en el puerto 22 (porque es SSH) y cargando nuestra Key Pair.

![image](https://user-images.githubusercontent.com/39963559/203127381-e39d22ce-df7a-42ea-98a9-a47fcf0aa8d2.png)

Instalamos las dependencias necesarias para correr archivos C (gcc). Para eso utilizaremos 2 comandos:
- `sudo apt update`
- `sudo apt install build-essential`

![image](https://user-images.githubusercontent.com/39963559/202843507-692a94e4-25e1-407d-9b91-d98e1ceb6b35.png)

En este punto estamos listos para probar nuestros códigos realizados en C a lo largo del semestre en la siguiente sección.

# Características de la máquina virtual y mi laptop.

Características | AWS VM | Mi Laptop
-- | -- | --
OS | Linux: Ubuntu 20.04 LTS | Windows 11 Home
Procesador | Intel(R) Xeon(R) CPU E5-2686 v4 @ 2.30GHz | AMD Ryzen 7 3700U with Radeon Vega Mobile Gfx 2.30 GHz
Núcleos | 2 | 4
Memoria RAM | 4.00 Gb | 8.00 Gb
Almacenamiento | 10 Gb | 512 Gb

# Clonar nuestro repositorio en VM.

- Primero verificamos que tenemos "git" instalado con `git --version` y observamos que tenemos la versión 2.25.1.
- Procedemos a clonar este repositorio.
- Nos movemos al repositorio que acabamos de clonar y simplemente hacemos `cat README.md` para leer el archivo principal de lectura del repositorio.

![image](https://user-images.githubusercontent.com/39963559/202843230-c304deb2-bbd6-4325-98bf-1561ae07233b.png)

# Actividades

## Actividad 1.3.

### Desarrollo

Para esta actividad realizamos el siguiente procedimiento para los diferentes números de threads que se van a ejecutar: 3, 6, 9, 12, 15  18.

**Paso 1.-** Modificar el archivo.

Utilizando el comando `nano FILE_NAME` podemos acceder al archivo y editarlo. En este caso solo modificaremos el número de threads definidos en la primera parte del código como se muestra en la siguiente imagen.

![image](https://user-images.githubusercontent.com/39963559/203119712-a1ce7d08-bc6f-4ad2-8805-e93b5720336e.png)

**Paso 2.-** Probar código.

Compilar y ejecutar el código utilizando el comando `gcc -fopenmp FILE_NAME`

![image](https://user-images.githubusercontent.com/39963559/203120004-82458d43-b84e-4cf8-b06b-de6a713eee99.png)

### Resultados

Se realizó este procedimiento por cada thread a probar y se obtuvieron los siguientes resultados mostrados en tabla seguido de sus gráficas.

**Tabla de las corridas por cada prueba con diferente número de threads**

Corrida | #3 | #6 | #9 | #12 | #15 | #18
-- | -- | -- | -- | -- | -- | --
1 | 0 | 1 | 1 | 2 | 1 | 1
2 | 2 | 2 | 3 | 11 | 2 | 0
3 | 1 | 0 | 4 | 1 | 5 | 5
4 | 2 | 3 | 6 | 3 | 7 | 7
5 | 1 | 4 | 2 | 4 | 9 | 9
6 | 0 | 5 | 7 | 6 | 0 | 11
7 | 0 | 1 | 5 | 8 | 11 | 13
8 | 2 | 0 | 8 | 10 | 12 | 15
9 | 1 | 2 | 0 | 7 | 3 | 2
10 | 0 | 4 | 1 | 5 | 4 | 4
11 | 2 | 3 | 0 | 9 | 6 | 8
12 | 1 | 5 | 2 | 0 | 8 | 12
13 | 0 | 1 | 5 | 1 | 10 | 16
14 | 1 | 0 | 6 | 2 | 13 | 6
15 | 2 | 2 | 7 | 4 | 14 | 14

**Gráficas de las corrridas de la máquina virtual en comparación con mi laptop.**

![image](https://user-images.githubusercontent.com/39963559/203132637-bbbd839c-25a2-4e04-b675-b6637e0db736.png)

### Conclusiones

Observamos en las gráficas que el comportamiento es muy aleatorio. Nunca sabremos cuál es el thread que nos va a tocar para atender nuestra operación ya que es la computadora la que nos asignará el thread disponible al momento.

## Actividad 1.4

### Desarrollo

**Paso 1.-** Modificar el archivo.

Utilizando el comando `nano FILE_NAME` podemos acceder al archivo y editarlo. En este caso solo modificaremos el número de threads definidos en la primera parte del código como se muestra en la siguiente imagen.

![image](https://user-images.githubusercontent.com/39963559/203135926-7bb35ced-bf67-498d-83f3-70b44b799c58.png)

**Paso 2.-** Probar código.

Compilar y ejecutar el código utilizando el comando `gcc -fopenmp FILE_NAME`

![image](https://user-images.githubusercontent.com/39963559/203135662-762c1c4a-a452-4d0b-abae-817fc1394a17.png)

Vamos a repetir este procedimiento 11 veces para obtener nuestra tabla de tiempos y posterior a eso obtener una gráfica comparando con los tiempos de mi laptop.

### Resultados

Obtuve los siguientes tiempos para mi laptop y la VM para las condiciones con los mismos threads y número de pasos de 2,500,000. En este caso observé que para ese número de pasos a la VM no le costó practicamente nada de tiempo hacerlo. De hecho es ridículamente superior en tiempos de ejecución contra el procesamiento de mi laptop.

Threads | Mi lap | VM
-- | -- | --
10 | 11.394 | 0.027572
20 | 8.564 | 0.014345
40 | 5.337 | 0.014749
60 | 4.379 | 0.015587
80 | 4.155 | 0.015235
100 | 4.014 | 0.016689
120 | 3.787 | 0.017324
140 | 3.944 | 0.017831
160 | 4.321 | 0.018966
180 | 4.004 | 0.020663
200 | 4.167 | 0.021044

![image](https://user-images.githubusercontent.com/39963559/203143982-c1038d9d-696d-4c19-a257-243728b695aa.png)

Por objetivos de demotración hice las ejecuciones con las mismas condiciones, pero decidí hacer más pruebas con la VM para observar cuánto puede soportar sin tardarse tanto.

Con **250 millones y 10 threads**, el cálculo del área bajo la curva lo realizó en _1.143881 segundos_.

![image](https://user-images.githubusercontent.com/39963559/203145192-31dd145d-4dea-44d0-9404-6b38ee9ca7d4.png)

Con **300 millones y 10 threads**, el cálculo del área bajo la curva lo realizó en _2.975720 segundos_.

![image](https://user-images.githubusercontent.com/39963559/203145469-688c19bf-05f5-4a6a-bbf7-5f7bd9d07638.png)

Con **400 millones y 20 threads**, el cálculo del área bajo la curva lo realizó en _2.418237 segundos_.

![image](https://user-images.githubusercontent.com/39963559/203145781-01b0072f-bcd7-4aa5-b9a3-22e7f0d78379.png)

Con **500 millones y 20 threads**, el cálculo del área bajo la curva lo realizó en _2.722204 segundos_.

![image](https://user-images.githubusercontent.com/39963559/203145917-5464264a-dd69-4f9d-ab00-ead0802ff9c1.png)

### Conclusiones
 Podemos observar que el sistema operativo de Linux tiene un mucho mejor rendimiento para la ejecución de los códigos utilizando threads incluso con menores capacidades que un sistema operativo con Windows. Los tiempos comparados son ridículamente grandes ya que en mi laptop costó más tiempo y recursos. Estas diferencias están relacionadas a la velocidad del procesador y memoria RAM, en este caso es más rápida la VM en comparación con mi laptop.

## Actividad 1.5

### Desarrollo
Se utilizaron los parámetros de **6 threads** y un número de pasos límite de **2, 500, 000** el cual se utilizó en las pruebas pasadas.

### Resultados

**Memoria Caché**

Objetivo | Mi lap | VM
-- | -- | --
Tiempo (s) caché | 0.02100 | 0.001123

**(1) Memoria RAM**

Velocidad de lecto-escritura de la memoria RAM de su equipo mediante threads en comparación con la caché.

Objetivo | Mi lap | VM
-- | -- | --
Tiempo (s) caché | 0.0342 | 0.007823

**(2) Disco Duro**

Velocidad de lecto-escritura del disco duro de su equipo mediante threads en comparación con la caché.

Objetivo | Mi lap | VM
-- | -- | --
Tiempo (s) caché | 0.5352 | 0.04224

**(3) Operaciones matemáticas**

Operación| Mi lap | VM
-- | -- | --
Suma | 0.0880 | 0.028900
Exponencial | 0.2560 | 0.056110
Potencia | 0.3270 | 0.029244
Seno | 0.2230 | 0.032533
Coseno | 0.1960 | 0.023351
SQRT | 0.1300 | 0.021237
Cosh| 0.7660 | 0.022164
Sinh | 0.8070 | 0.015394

![image](https://user-images.githubusercontent.com/39963559/203154142-111da94e-953c-4f4a-8108-52b4fee6a45b.png)

![image](https://user-images.githubusercontent.com/39963559/203154192-0292aa21-2ed0-4546-95e5-4151537d65ea.png)

### Conclusiones
Como podemos observar, en mi laptop la operación más complidada es la de SINH, pero para la VM fue la que menos le costó y el exponencial fue el que tomó más tiempo, aunque este no es significativo ya que ninguna operación supera los 0.0035 segundos. Una vez más la VM fue mucho más rápida para realizar las operaciones que mi laptop.

## Actividad 2.1

### Desarrollo

El objetivo de est actividad es utilizar una imagen en formato BMP y convertirla a escala de grises. La siguiente imagen es la imagen original de un gatito:

![image](https://user-images.githubusercontent.com/39963559/203199645-24277123-65de-4e38-8afa-b76e2e2c62ca.png)

### Resultados

Para esta actividad se compiló el mismo código utilizado en mi laptop y el mismo número de threads. En este caso no sé por qué con más de 1 thread me distorsiona toda la imagen, así que se lo dejé con 1 y funcionó normal; el resultao muestra al gatito en escala de grises con un poco de movimiento en la imagen.

![image](https://user-images.githubusercontent.com/39963559/203200783-af5b5f7e-6920-4c75-9960-942e4a5aff5f.png)

En la siguiente imagen se muestra la ejecución del código compilado en donde podemos observar que se hizo en 0.011473 segundos.

![image](https://user-images.githubusercontent.com/39963559/203200242-c0e507e5-bed5-4c61-9196-bb5bc7a0dc78.png)

### Conclusiones

La librería OpenMP nos ofrece muchas funcionalidades para poder realizar un mejor manejo de memoria, si se sabe lee bien la documentación podemos darnos cuenta que podemos optimizar nuestro código para realizar mejores ejecuciones de código. También, el saber utilizar los apuntadores es muy importante ya que si no se hace un buen uso de ellos, podemos realizar un mal manejo de memoria y hacer que a nuestra imagen le falten datos o estos se encuentren en desorden.

## Actividad 2.2

### Desarrollo

Para esta segunda actividad se compiló y ejecutó el mismo código utilizando `gcc -fopenmp FILE_NAME`. En la primera imagen observamos las ejecuciones de las imágenes que **NO** están invertidas.

![image](https://user-images.githubusercontent.com/39963559/203209562-b4bd10e7-48fc-4edf-8bdd-e28a5216abcf.png)

En la segunda imagen observamos el resto que **SÍ** se invierten, además se muestra cómo nos movemos a la carpeta de resultados llamada "img2" y las imágenes que se acaban de crear.

![image](https://user-images.githubusercontent.com/39963559/203209592-0b142e7b-797b-4db1-b6fc-907870368cfe.png)

Aquí muestro una tabla comparando tiempos de ejecución de mi laptop contra mi máquina virtual.

Imagen | Mi lap | VM
-- | -- | --
(1) | 0.183000 s | 0.055661 s
(2) | 0.182000 s| 0.055700 s
(3) | 0.198000 s | 0.055648 s
(4) | 0.192000 s | 0.055864 s
(5) | 0.177000 s | 0.055872 s
(6) | 0.187000 s | 0.057243 s
(7) | 0.212000 s | 0.055696 s
(8) | 0.211000 s | 0.055809 s
(9) | 0.223000 s | 0.055782 s
(10) | 0.177000 s | 0.055964 s
(11) | 0.188000 s | 0.055837 s
(12) | 0.186000 s | 0.055751 s
(13) | 0.185000 s | 0.055758 s
(14) | 0.151000 s | 0.055734 s
(15) | 0.151000 s | 0.056755 s
(16) | 0.127000 s | 0.055721 s
(17) | 0.124000 s | 0.055861 s
(18) | 0.112000 s | 0.055794 s
(19) | 0.110000 s | 0.055748 s
(20) | 0.101200 s | 0.055783 s

Como podemos observar, la máquina virtual una vez más sobrepasó a mi laptop con sus tiempos ridículamente rápidos. Realizó cada procesamiento de imagen en más del doble de velocidad de lo que lo hizo mi laptop. Siempre se mantuvo en el rango de 0.05 segundos

![image](https://user-images.githubusercontent.com/39963559/203214549-b03106ca-1dcd-4b47-8395-ea723c66a054.png)

### Resultados

![act_2_2_gif](https://user-images.githubusercontent.com/39963559/197284724-6300e99e-e2bd-4445-8589-7df1dcb661a2.gif)

### Conclusiones
Haciendo uso de la librería OpenMP podemos utilizar mucha de la utilería que nos ofrece para optimizar procesos con paralelismo y concurrencia. También, el saber utilizar los apuntadores es muy importante ya que si no se hace un buen uso de ellos, podemos realizar un mal manejo de memoria. La optimización, filtros y calidad de una imagen manipulada depende mucho del manejo que hagamos de los píxeles y sus respectivos valores R, G y B.