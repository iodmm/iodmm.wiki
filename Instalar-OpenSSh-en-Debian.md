# **Instalación de servidor OpenSsh en un Debian 11**

## Tutorial de la instalación de un servidor ssh

[Consulta enlace](https://www.redeszone.net/tutoriales/servidores/servidor-openssh-linux-configuracion-maxima-seguridad/)

- Actualizar siempre el host

~~~
$sudo apt update && sudo apt upgrade
~~~

- Averiguar la ip del host

~~~
$ip address 
/*ofrece la información de las tarjetas de red*/
//Averiguar la ip de conexión en este caso 192.168.1.25
~~~

- Instalar servidor OpenSsh

~~~
$sudo apt install openssh-server
~~~

- Configurar OpenSsh server

~~~
$sudo vim /etc/ssh/sshd_config
~~~


