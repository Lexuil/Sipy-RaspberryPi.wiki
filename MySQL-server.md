1. En la terminal escribimos:

``sudo apt-get install mysql-server``

2. Luego saldrá esta pantalla en la que te pedirá ingresar una contraseña para el usuario root.

![mysql setup](https://cdn.pimylifeup.com/wp-content/uploads/2015/10/mysql-setup.jpg)

3. Si no te sale esta pantalla deberás ingresar el siguiente comando:

``sudo mysql_secure_installation``

4. Una vez hecho esto ya estará instalado.

5. Para ingresar a la terminal de comandos de MySQL, deberás ingresar:

``sudo mysql_secure_installation``

6. Para crear un usuario y darle privilegios:
``GRANT ALL PRIVILEGES ON mydb.table TO 'username'@'localhost' IDENTIFIED BY 'password';``

Para cambiar:
- mydb: Nombre de la base de datos(* para todas)
- table: Nombre de la tabla(* para todas)
- username: Nombre de usuario
- localhost: (% para todos)
- password: Contraseña