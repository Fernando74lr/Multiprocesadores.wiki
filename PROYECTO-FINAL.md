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

Configuramos la red en donde creamos un grupo de seguridad con la IP **187.189.33.68** el cual permite el tráfico
- SSH
- HTTP
- HTTPS

![image](https://user-images.githubusercontent.com/39963559/202841169-5e12a344-e80f-416b-ba2a-5d4af79e6971.png)

Configuramos nuestro almacenamiento con 10 GiB en el volumen raíz.

![image](https://user-images.githubusercontent.com/39963559/202841400-44df216f-af78-4b3e-9718-5edd28a50929.png)

Terminamos de crear la instancia y podremos ver el dashboard

![image](https://user-images.githubusercontent.com/39963559/202841438-312ef3be-597d-434a-9fc3-033f1255db08.png)
![image](https://user-images.githubusercontent.com/39963559/202842694-04b638a8-39a7-4c91-baed-1b56e51a285e.png)


## 5.- Conectarnos al servidor

Intentaremos conectarnos a nuestra instancia con el nombre de usuario "ubuntu" que viene por default via PuTTY utilizando nuestra IP Pública: 3.129.204.103, en el puerto 22 (porque es SSH) y cargando nuestra Key Pair.

![image](https://user-images.githubusercontent.com/39963559/202842828-538ef1ef-7c1c-4fb9-bc2b-ad4caff6990a.png)

Instalamos las dependencias necesarias para correr archivos C (gcc). Para eso utilizaremos 2 comandos:
- `sudo apt update`
- `sudo apt install build-essensial`

![image](https://user-images.githubusercontent.com/39963559/202843507-692a94e4-25e1-407d-9b91-d98e1ceb6b35.png)

En este punto estamos listos para probar nuestros códigos realizados en C a lo largo del semestre en la siguiente sección.


# Probando actividades del semestre en máquina virtual.

## Clonar nuestro repositorio.

- Primero verificamos que tenemos "git" instalado con `git --version` y observamos que tenemos la versión 2.25.1.
- Procedemos a clonar este repositorio.
- Nos movemos al repositorio que acabamos de clonar y simplemente hacemos `cat README.md` para leer el archivo principal de lectura del repositorio.

![image](https://user-images.githubusercontent.com/39963559/202843230-c304deb2-bbd6-4325-98bf-1561ae07233b.png)

### Actividad 1.1.

![image](https://user-images.githubusercontent.com/39963559/202843651-11db7bc5-9d0f-4e67-8cac-85f868e19e41.png)

