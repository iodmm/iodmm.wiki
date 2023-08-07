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

*Instalar un servidor ssh en el equipo para conectarme externamente:
https://www.redeszone.net/tutoriales/servidores/servidor-openssh-linux-configuracion-maxima-seguridad/
Instalar:
$ip address /*ofrece la información de las tarjetas de red*/
Averiguar la ip de conexión en este caso 192.168.1.25
$sudo apt update && sudo apt upgrade
Actualizar el host
$sudo apt install openssh-server
Instala la aplicación en el host
Configurar:
$sudo vim /etc/ssh/sshd_config
Editar fichero sshd_config
$cd /home/usuario/.ssh/
Directorio donde encuentras los host conocidos por claves RSA/DSA
Funcionamiento:
Arrancar
sudo /etc/init.d/ssh start
Parar
sudo /etc/init.d/ssh stop
Reiniciar
sudo /etc/init.d/ssh restart*

**Trasladar este mini manual de Open SSH………………………………continue**
