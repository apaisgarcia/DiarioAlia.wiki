# PRACTICA

Creamos un nuevo repositorio en GitHub llamado DiarioAlia

![imagen](https://user-images.githubusercontent.com/71660964/96142818-ca1a3b00-0f02-11eb-8aca-ec2aa576c170.png)

Y una carpeta en mi ordenador donde guardaremos los archivos del proyecto 

![imagen](https://user-images.githubusercontent.com/71660964/96143118-182f3e80-0f03-11eb-9011-0a2aa6cb0c0b.png)

Creamos un archivo llamado index.html (mostramos archivo)

![imagen](https://user-images.githubusercontent.com/71660964/96143798-bfac7100-0f03-11eb-9cb7-500639c6f3e1.png)

ahora vamos a crear el primer commit, para ello tenemos que iniciar git,  hacerle seguimiento al archivo que queremos subir....

```sh
$ git init
$ git status
$ git add index.html
$ git commit -m "Esqueleto básico index.html"

```
### Aquí subimos a GitHub los commits que creamos
```sh
$ git remote add origin https://github.com/apaisgarcia/DiarioAlia.git
$ git push origin master
```
![imagen](https://user-images.githubusercontent.com/71660964/96145333-62192400-0f05-11eb-96ee-d6c1c2228e9d.png)

ahora vamos a subir otro commit con la cabecera

![imagen](https://user-images.githubusercontent.com/71660964/96146554-b40e7980-0f06-11eb-9677-9261a383a77f.png)

volvemos a realizar lo mismo que hicimos anteriormente

![imagen](https://user-images.githubusercontent.com/71660964/96146760-f0da7080-0f06-11eb-9e0d-ae44c350def2.png)
 Este sería el nuevo código del index.html

![imagen](https://user-images.githubusercontent.com/71660964/96147523-b2918100-0f07-11eb-8de9-b9ac506c8414.png)
Añadimos el nuevo archivo
![imagen](https://user-images.githubusercontent.com/71660964/96147951-1156fa80-0f08-11eb-8ee0-369abccff642.png)

Tambien se pueden subir todos los archivos a la rama utilizando este código

```sh
$ git push -o origin --all
$ git push -o origin --tags

```

Con esta instrucción vemos origin 

``` sh
$ git remote -v
```

![imagen](https://user-images.githubusercontent.com/71660964/96150599-d4403780-0f0a-11eb-80cb-1e5f5aca47d4.png)

Creamos varios artículos en el index.html

![imagen](https://user-images.githubusercontent.com/71660964/96150468-ae1a9780-0f0a-11eb-9947-e2c261549918.png)

ahora vamos a crear el commit , esta vez no lo subimos todavía al proyecto

![imagen](https://user-images.githubusercontent.com/71660964/96151024-444ebd80-0f0b-11eb-9356-34f2be1d7ee2.png)

Creamos una hoja de estilos.css llamada style.css

![imagen](https://user-images.githubusercontent.com/71660964/96151628-ed95b380-0f0b-11eb-8d26-a92ab81422bd.png)

y realizamos el seguimiento y un commit


``` sh
$ git add style.css
$ git commit -m "añadimos .css del html y body"
```
**_En alguna ocasión puedo utilizar_**
``` sh
$ git add .
```
**_Esto se utiliza cuando quiero subir varios archivos y así no los nombro uno por uno._**

![imagen](https://user-images.githubusercontent.com/71660964/96151839-29c91400-0f0c-11eb-849a-6f08036cca29.png)

Modificamos el archivo

![imagen](https://user-images.githubusercontent.com/71660964/96152851-487bda80-0f0d-11eb-845a-4a9936e9c135.png)

Creamos un commit con las nuevas modificaciones

![imagen](https://user-images.githubusercontent.com/71660964/96153098-92fd5700-0f0d-11eb-96aa-8624285a67c8.png)

Ponemos el logo en la barra izquierda, para ello creamos una carpeta llamada images
![imagen](https://user-images.githubusercontent.com/71660964/96241737-dfdf3d00-0fa2-11eb-8dde-c55186b7ab52.png)
![imagen](https://user-images.githubusercontent.com/71660964/96241877-0e5d1800-0fa3-11eb-8f34-168094082de5.png)

Añadimos el commit al proyecto -> 

![imagen](https://user-images.githubusercontent.com/71660964/96241990-3b112f80-0fa3-11eb-9b10-c45f19eb55ac.png)

Modificamos el css añadiendo datos al section
![imagen](https://user-images.githubusercontent.com/71660964/96242454-c38fd000-0fa3-11eb-9d59-ba6e4ba36ab7.png)

Y añadimos el commit

![imagen](https://user-images.githubusercontent.com/71660964/96242578-e621e900-0fa3-11eb-8771-21d69fe71b76.png)

Añadimos al css la parte del pie de página 

![imagen](https://user-images.githubusercontent.com/71660964/96242780-2719fd80-0fa4-11eb-9227-8eb93515aa8d.png)

Y añadimos un commit indicado los nuevos cambios

```sh
$ git add style.css
$ git commit -m " añadimos footer al css"
```

![imagen](https://user-images.githubusercontent.com/71660964/96242931-5af52300-0fa4-11eb-8950-b2f7f42537a9.png)

Realizamos cambios en el css 

![imagen](https://user-images.githubusercontent.com/71660964/96243403-fedece80-0fa4-11eb-81c4-771abbc272d9.png)

Hacemos un commit indicándolo

![imagen](https://user-images.githubusercontent.com/71660964/96243635-4c5b3b80-0fa5-11eb-8398-6eda884c933b.png)

**_Observamos que al utilizar git add . -> tambien añadimos la carpeta de imagenes_**

Actulalizamos en GitHub con todos nuestros cambios 

```sh
$ git push origin master

```
![imagen](https://user-images.githubusercontent.com/71660964/96243849-96dcb800-0fa5-11eb-873b-9748d86b2f7a.png)