Para hacer posible que podamos acceder a nuestro servidor, en la Raspberry pi, debemos abrir los puertos de nuestro módem. El puerto a abrir es el 80. También se puede abrir el puerto ssh en caso de que quieras acceder a la Raspberry por ssh desde Internet.

1. Para eso debemos acceder a nuestro módem. Esto lo hacemos a través del navegador, escribiendo `192.168.1.0` o `192.168.1.254`.

![image](https://user-images.githubusercontent.com/13241957/51444744-8e205a80-1cc9-11e9-879d-f319f1799b29.png)

Tendrás que iniciar sesión. En en este caso es un módem Technicolor TC8305C.

2. Luego accedemos al menú para abrir puertos (port forwarding).

![image](https://user-images.githubusercontent.com/13241957/51444803-8dd48f00-1cca-11e9-87d1-32bb53dc6f12.png)

Una vez ahí agregaremos un nievo servicio. Poniendo el nombre que quieras y cambiando las `xx` para que la ip coincida con la ip asignada a la Raspberry pi. (Si quieres agregar el servicio de ssh, solo tienes que agregar un nuevo servicio, pero esta vez en el puerto 22)

![image](https://user-images.githubusercontent.com/13241957/51444827-e572fa80-1cca-11e9-90db-5529f7003aa6.png)

3. Con esto ya tendríamos nuestro modem listo.