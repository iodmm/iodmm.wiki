## **UAMx ProgC01**

**Introducción a la programación en C: Tipos de datos y estructuras

### Entorno de programación

El código de los programas que desarrollemos en el lenguaje de programación C se puede escribir utilizando cualquier editor de texto (como el Bloc de notas), pero existen muchos entornos de programación más amigables que nos facilitan esta tarea.

En nuestro programa Introducción a la programación en C vamos a usar un entorno de programación online, para que no tengas que preocuparte de hacer ninguna instalación. El que verás en nuestros vídeos y con el que te recomendamos que hagas los ejercicios es este:

- Online GDB

Pero también tienes otros disponibles, por ejemplo:

- Repl.it
- Tutorials point
- Ideone
- CodeChef

Si prefieres instalar un entorno de programación en tu ordenador para usarlo de forma offline, puedes utilizar Netbeans, que es libre, gratuito y multiplataforma. Consulta cómo instalar Netbeans en la propia página de instalación de NetBeans (Web, en inglés). Si tienes alguna duda, consulta o escribe en el foro más abajo.

### Tutorial de Online C Compiler

En el siguiente vídeo encontrarás una breve explicación sobre cómo utilizar el entorno de programación Online C Compiler, de Online GDB, que vamos a utilizar en este curso.

Inicio de la transcripción. Saltar al final.
El entorno de programación que vamos a utilizar durante este curso en un compilador online
conocido como Online GDB, para el lenguaje C.
En este vídeo vamos a ver cómo ejecutar en este entorno un programa que escriba por pantalla: "¡Hola, mundo!".
Para ello, lo primero que tenemos que hacer es entrar en la página web correspondiente
y asegurarnos de que el lenguaje seleccionado es C.
Tras ello, escribimos nuestro programa que, como hemos dicho antes, va a mostrar un saludo
en la pantalla del ordenador.
Para poner en marcha el programa tendremos que pulsar el botón Run, que llevará a cabo
internamente tres pasos: compilará el proyecto para crear los ficheros objeto, los enlazará
para crear el ejecutable. que ejecutará a continuación.
Si alguno de estos pasos falla, nos aparecerá un mensaje.
En este caso ha encontrado un error de compilación: se nos ha olvidado un punto y coma.
Modificamos el programa y volvemos a pulsar run.
Ahora, efectivamente, se escribe el mensaje: "¡Hola, mundo!" en la pantalla de salida.
Esta página web te permite registrarte y guardar en sus servidores tus proyectos, pero
no es necesario que lo hagas.
También puedes ir guardando en tu ordenador el código que escribas descargándote el
archivo desde este botón.
Asimismo, puedes trabajar con varios programas a la vez añadiendo nuevos ficheros con este botón.
Fin de la transcripción. Saltar al inicio

Compilar programa

¡Ahora te toca a ti! Sigue los pasos del vídeo anterior para compilar el programa que hemos utilizado como ejemplo:

~~~
#incluede <stdio.h>

int main()
{
    printf("¡Hola, mundo!");
    return 0;
}

Resultado : ¡Hola, mundo!
~~~

