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
- 1 vCPU
- 2 GiB Memory

![image](https://user-images.githubusercontent.com/39963559/202840297-6ad89b12-e9b8-4a8c-82c4-5017e7b6209c.png)

Ahora creamos un Key Pair de tipo RSA llamado "fernando-lr" para acceder a nuestra instancia y con un tipo de formato ".ppk" para poderlo utilizar con PuTTY posteriormente.

![image](https://user-images.githubusercontent.com/39963559/202840604-fe88711e-f435-4e54-ae4e-f9c0c8b7948b.png)

Guardamos en un lugar seguro nuestra Key Pair generada.

![image](https://user-images.githubusercontent.com/39963559/202840762-c8b35fd2-730a-41d1-9051-be83d67cf4a4.png)

Configuramos la red



______

## 1.- Selección de servicios.

Comenzamos dirigiéndonos a la página oficial de Ionos donde observamos diferentes precios dependiendo la configuración que queramos tener.

A continuación dejo el link al sitio: [Servidores Ionos](https://www.ionos.mx/servidores/vps?nc=1668838680967)

![image](https://user-images.githubusercontent.com/39963559/202837956-05a85288-7e5e-40c2-9174-c10bce93467e.png)

Ahora elegimos un paquete. En este caso yo elegí un servidor con las siguientes características:

![image](https://user-images.githubusercontent.com/39963559/202838269-2f03cda9-79d2-4abc-b2a6-9f644ed5a584.png)

## 2.- Configuración.

Elegí el sistema operativo Linux con distribución Ubuntu 20.04 con su centro de datos ubicado en Estados Unidos porque es lo más cerca que tenemos de entre las opciones y en este caso no utilizaremos Backups en la nube.

![image](https://user-images.githubusercontent.com/39963559/202838947-476540a9-5095-4dae-ac17-a4ace3d94a31.png)

![image](https://user-images.githubusercontent.com/39963559/202839098-daa51ce8-52e6-4e3a-a136-ea9aa3786222.png)
