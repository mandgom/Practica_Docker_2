# Practica Docker II

## Ejercicio 1: imagen propia con Apache

Imagen `smr_apache` creada con un Dockerfile basado en `php:8.0-apache`, copia el `index.html` e instala Nano, el contenedor se ejecuta con el puerto 8087 mapeado al 80.

La web se ve en el navegador en el puerto 8087:

![Hello World](capturas/ej1_hello_world.png)

Despues de editar el `index.html` con Nano dentro del contenedor, la web muestra el texto nuevo:

![Editado con Nano](capturas/ej1_editado_nano.png)

---

## Ejercicio 2: MySQL y phpMyAdmin en una red

Imagenes `smr_mysql` y `smr_phpmyadmin`, y contenedores `mysql_server` y `phpmyadmin` conectados a la red `smr_red`. phpMyAdmin usa el puerto 22322.

Login en phpMyAdmin usando como servidor el nombre del contenedor de MySQL:

![Login phpMyAdmin](capturas/ej2_login_phpmyadmin.png)

Sesion iniciada correctamente:

![Dentro de phpMyAdmin](capturas/ej2_dentro_phpmyadmin.png)

`docker network inspect smr_red` muestra los dos contenedores en la misma red:

![Inspect de la red](capturas/ej2_network_inspect.png)

---

## Ejercicio 3: Docker Compose con volumen

El ejercicio 2 hecho con Docker Compose, con un volumen para guardar los datos de MySQL:

![docker-compose.yml](capturas/ej3_docker_compose_yml.png)

Base de datos `prueba` creada:

![BD prueba creada](capturas/ej3_bd_prueba_creada.png)

Contenedores borrados y creados otra vez. El volumen `smr_mysql_datos` sigue existiendo:

![Down, up y volumen](capturas/ej3_down_up_volumen.png)

La base de datos `prueba` sigue ahi, asi que el volumen guarda los datos:

![BD prueba persiste](capturas/ej3_bd_prueba_persiste.png)
