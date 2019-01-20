Para acceder a nuestro servidor desde cualquier lado con Internet, tendremos que poner nuestra ip publica en nuestro navegador. Pero esta puede cambiar cada cierto tiempo, según nuestro operador de Internet. Para eso utilizaremos un servicio gratuito de DNS dinámico. Con este podremos acceder a nuestro servidor con un domino y no tendremos que preocuparnos de cuando cambie nuestra ip publica.

1. El servicio de DNS que podemos usar es [no-ip](www.noip.com). Esta pagina ofrece un servicio gratuito de DNS dinámico. Para usarla solo debemos registrarnos. Una vez registrados podremos agregar un dominio para nuestro servidor.

![image](https://user-images.githubusercontent.com/13241957/51444926-6a124880-1ccc-11e9-97a0-47d86ae288f9.png)

Al agregarlo, automáticamente registrará tu ip publica y lo asociará al dominio que agregaste. De esta forma, si ya montaste el servidor apache, podrás ver la pagina por defecto del servidor.

![image](https://user-images.githubusercontent.com/13241957/51444997-63380580-1ccd-11e9-9e28-a867211d7641.png)

2. Pero si se da el caso de que tu ip publica cambia, esto dejará de funcionar. Para esto haremos que la Raspberry pi informe a la pagina cuando nuestra ip publica cambie.

Primero instalaremos el paquete de no-ip:
```
mkdir /home/pi/noip
cd /home/pi/noip
wget http://www.no-ip.com/client/linux/noip-duc-linux.tar.gz
tar vzxf noip-duc-linux.tar.gz
cd noip-2.1.9-1
sudo make
sudo make install
```

Aquí te pedirá el correo y contraseña con la que estés registrado en no-ip y un intervalo de tiempo de actualización (en minutos). Por ultimo, para verificar su funcionamiento ejecutamos:

```
sudo /usr/local/bin/noip2
sudo noip2 ­-S
```

¡Listo!