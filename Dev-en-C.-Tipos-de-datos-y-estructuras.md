# **UAMx ProgC01**

Introducción a la programación en C: Tipos de datos y estructuras

# Información inicial

# Lectura y escritura de información

## Introducción

Transcripción de video
Inicio de la transcripción. Saltar al final.
¿Estás listo para empezar a programar?
Lo primero que vasmos a hacer es escribir un programa que muestra un mensaje en la pantalla del ordenador.
Este es el primer paso que casi todos los programadores dan cuando se enfrentan a un nuevo lenguaje de programación.
Aunque parece una tarea sencilla, supone un gran paso en el proceso de aprendizaje.
Para mostrar el mensaje en la pantalla solo necesitas la función printf() de C.
También verás cómo solicitar datos al usuario mediante la función scanf().
¡Empezamos!
Fin de la transcripción. Saltar al inicio.
Descargas y transcripciones
Transcripciones

### ¡Hola, mundo!

[Este es el código en C](https://github.com/iodmm/iodmm/blob/main/LibEdx.c) de ese habitual mensaje:
~~~
#include <studio.h>

int main() {
    printf("¡Hola, mundo!");
    return 0;
}
~~~
En Wikipedia puedes ver cómo se escribe este "¡Hola, mundo!" en otros lenguajes de programación o puedes reirte un poco con los que ha recopilado Xataka.

- Ejemplos de implementación del «Hola mundo». (s.f.). En Wikipedia.
- Siles, F. (16 Junio 2015). Diez lenguajes de programación para partirse la caja pero que funcionan (más o menos). Xataka. Actualizado 5 julio 2017.

### Foro

Si durante **este tema** te surge cualquier duda, no te queda algo claro sobre lo explicado o no entiendes algún ejercicio, ¡coméntalo en este foro! Y si no tienes ninguna, estate atento para ayudar a tus compañeros.

Recuerda: mira los comentarios que ya se han hecho en el foro antes de crear un nuevo hilo, pues ¡es posible que tu duda ya se haya resuelto!

## Escritura de información

### Video escritura de información

Transcripción de video
Inicio de la transcripción. Saltar al final.
Vamos a analizar paso a paso nuestro primer programa, que escribe un saludo en la pantalla del ordenador.
El programa está formado por una instrucción de preprocesamiento, que comienza por almohadilla (#),
y por la función main(), que es el resto del programa.
Más adelante estudiaremos en detalle el significado de la instrucción #include.
De momento debes saber que es necesaria si queremos utilizar funciones como printf(),
que escribe información en el monitor.
Lo que sí debe quedar claro es que todo programa en C debe tener una función llamada main.
Esta es la función principal del programa, pues todo programa empieza a ejecutarse por su primera instrucción.
Conviene distinguir dos partes en el código de main: la cabecera y el cuerpo.
La cabecera, int main(), declara información relevante.
En primer lugar, el tipo de valor que devuelve la función: int, es decir, un número entero.
En segundo lugar, el nombre de la función: main.
Y finalmente, entre paréntesis, la lista de argumentos de la función; en este caso
la lista está vacía, es decir, la función no necesita argumentos para ejecutarse.
El cuerpo de la función son las instrucciones que contiene entre la llave abierta y la llave cerrada.
En este caso, main contiene dos instrucciones: printf(“Hola, mundo!) y return 0.
La primera escribe el texto “hola, mundo” en pantalla.
La segunda devuelve el valor 0, que es el número entero devuelto por la función.
Recuerda que la cabecera especificaba que esta función debe devolver un int.
Vamos a ejecutar el programa para comprobar que efectivamente escribe el saludo.
Ahora usamos el icono “Run”, en verde, y como ves, se escribe el mensaje.
Aunque este programa es muy sencillo, contiene elementos que vamos a reutilizar en los programas
que veremos a partir de ahora, los cuales se irán volviendo más complejos a medida
que vayamos aprendiendo más sobre C.
Fin de la transcripción. Saltar al inicio

### error: this is not what I expected

#### error: this is not what I expected

Este es el código con el que hemos trabajado en el vídeo anterior:
~~~
#include <stdio.h>

int main() {
    printf("¡Hola, mundo!");
    return 0;
}
~~~

Escríbelo desde cero y prueba a cambiar el contenido del printf() y a modificar los siguientes elementos para ver los posibles errores que puedes encontrarte cuando programas:

- Quita el punto y coma del final del printf().
- Quita la palabra include.
- Quita el corchete del final.
- Cambia el return 0 por return 1.
- Pon "Printf", con la P mayúscula.

#### Analizando errores
0.0/5.0 puntos (no calificado)

Warning!AVISO: Los mensajes pueden variar dependiendo del compilador que se utilice.

1. ¿Qué error aparece al quitar un punto y coma (;)?
- error: expected identifier or '(' before '<' token
- **error: expected ';' before 'return'**
- error: expected declaration or statement at end of input
- warning: implicit declaration of function ‘Printf’; did you mean ‘printf’? [-Wimplicit-function-declaration]
- RUN FAILED o Program finished with exit code 1

2. ¿Y al quitar la palabra #include?

- **error: expected identifier or '(' before '<' token**
- error: expected ';' before 'return'
- error: expected declaration or statement at end of input
- warning: implicit declaration of function ‘Printf’; did you mean ‘printf’? [-Wimplicit-function-declaration]
- RUN FAILED o Program finished with exit code 1

3. ¿Y si no cierras la función con llave (})?

- error: expected identifier or '(' before '<' token
- error: expected ';' before 'return'
- **error: expected declaration or statement at end of input**
warning: implicit declaration of function ‘Printf’; did you mean ‘printf’? [-Wimplicit-function-declaration]
RUN FAILED o Program finished with exit code 1

4. ¿Y si pones return 1; en vez de return 0;?

- error: expected identifier or '(' before '<' token
- error: expected ';' before 'return'
- error: expected declaration or statement at end of input
- warning: implicit declaration of function ‘Printf’; did you mean ‘printf’? [-Wimplicit-function-declaration]
- **RUN FAILED o Program finished with exit code 1**

5. ¿Y si pones "Printf", con P mayúscula?

- error: expected identifier or '(' before '<' token
- error: expected ';' before 'return'
- error: expected declaration or statement at end of input
- **warning: implicit declaration of function ‘Printf’; did you mean ‘printf’? [-Wimplicit-function-declaration]**
- RUN FAILED o Program finished with exit code 1

### Analizando printf()

Vamos a pararnos a introducir muy brevemente las funciones, que veremos en la tercera parte del programa. En concreto, vamos a conocer **printf()**, la primera con la que hemos trabajado.

En el vídeo anterior hemos hablado de la función **main()**, en la cual estamos escribiendo un código que hará que aparezca algo por pantalla. printf() también es una función, y en su caso ya ha sido definida para que la utilicemos, pues... ¡no tendría sentido programar desde cero absolutamente todas las funciones que podamos necesitar!

**La función printf()** está definida en la biblioteca **stdio.h**, por eso es necesario incluirla en nuestro programa a través de la instrucción **#include**. A lo largo del curso iremos viendo otras bibliotecas útiles que nos facilitarán la creación de programas.

**printf() permite escribir en pantalla**, y para utilizarla únicamente necesitamos saber de momento que el texto que queremos que aparezca se pone entrecomillado ("").

#### Profundiza en C

Warning!¡ATENCIÓN! No te asustes si no entiendes algo de lo que mencionamos en este cuadro, está orientado a quienes están un poco acostumbrados a trabajar con lenguajes de programación.

La sintaxis de printf() es la siguiente:

~~~
int printf(const char *format, ...)
~~~

- **int** nos indica que el tipo de dato que devuelve la función es un número entero, que en este caso contiene el número de caracteres que se imprimen en pantalla +1.
- En el **primer argumento** de la función, de tipo const char, se indica el texto a escribir.
- El **segundo y restantes argumentos** los veremos más adelante, no queremos adelantarnos.

Prueba a modificar la función **printf()** de este programa para ver los posibles errores que puedes encontrarte:

- No poner las comillas.
- Poner comillas simples.
- Poner algo fuera de las comillas.

Recuerda, este es el código con el que hemos trabajado:

~~~
#include <stdio.h>

int main() {
    printf("¡Hola, mundo!");
    return 0;
}
~~~

#### Analizando errores

1. ¿Qué ocurre si se nos olvidan las comillas: printf(¡Hola, mundo!);?

- **error: 'Hola' undeclared (first use in this function)**
- error: expected ')' before 'mundo'
- Segmentation fault (core dumped)

2. ¿Y si ponemos comillas simples printf('¡Hola, mundo!'); en vez de dobles comillas?

- error: 'Hola' undeclared (first use in this function)
- error: expected ')' before 'mundo'
- **Segmentation fault (core dumped)**

3. ¿Y si ponemos algo fuera de las comillas, como printf("¡Hola," mundo!);?

- error: 'Hola' undeclared (first use in this function)
- **error: expected ')' before 'mundo'**
- Segmentation fault (core dumped)

### error: esto no es lo que esperaba

#### error: this is not what I expected

Como puedes imaginar, podemos ir más allá del clásico "¡Hola, mundo!" y mostrar otras cosas por pantalla con la función printf(). Por ejemplo, podríamos convertirnos en todos unos artistas y utilizar cinco printf() para dibujar una porción de pizza:

Prueba este código:

~~~
#include <stdio.h>

int main() {
    printf(" // ºº--.._");
    printf("||  (_)  _ º-._");
    printf("||    _ (_)    º-..");
    printf("||   (_)   __..-º");
    printf(" \\__..--ºº");
    return 0;
}
~~~

### Trasteando con printf()

#### Caracteres reservados

En nuestros printf() podemos utilizar cualquier carácter gráfico —letras, números, símbolos, etc.—, pero en algunos casos podrás encontrarte que no funcionan como esperabas aun cuando todo parece estar bien en tu código, como en el programa anterior.

El motivo puede ser que hayas incluido **carácteres reservados**, los cuales es necesario especificar a través de una denominada *secuencia de escape*:

- Para utilizar comillas dobles es necesario escribir una barra invertida delante: \"; así el compilador entiende correctamente que forma parte del texto y no que se termina ahí el contenido a imprimir del printf().
- Para la comilla simple también utilizamos dicha barra invertida: \'.
- Y si queremos incluir la barra invertida que estamos utilizando para estos caracteres especiales, ponemos doble barra: \\
- Asimismo, para poder separar el texto en líneas diferentes es necesario utilizar \n entre ellas, que actúa como intro. ¡Esto es lo que nos ha faltado para dibujar la pizza!
- Si queremos incluir un tabulador en el texto, utilizamos \t.

#### Haz la prueba

1. ¿Cuántas líneas escribe este printf(): printf("¡\nHola,\n mundo!");?

- **3**

2. ¿Qué instrucción tenemos que utilizar para poder escribir el siguiente texto?
George R. R. Martin es el autor de:    "Juego de tronos"

- printf("George R. R. Martin es el autor de: "Juego de tronos"");
- printf("George R. R. Martin es el autor de:\t"Juego de tronos"");
- **printf("George R. R. Martin es el autor de:\t\"Juego de tronos\"");**

#### Formato

Puesto que imprimir un texto por pantalla no parece nada del otro mundo y pronto nos vamos a aburrir de repetir la instrucción printf(), vamos a ver un par de propiedades que podemos añadir al texto que imprimimos para darle formato.

Si queremos que el texto se imprima de un **color** diferente al que aparece por defecto (depende del entorno, en OnlineGDB es blanco), hay que añadir el siguiente código antes del texto:

- Negro: \033[30m
- Rojo: \033[31m
- Verde: \033[32m
- Amarillo: \033[33m
- Azul: \033[34m
- Morado: \033[35m
- Turquesa: \033[36m
- Blanco: \033[37m

En cuanto al **estilo**, encontramos:

- Negrita: \033[1m
- Cursiva: \033[3m
- Subrayado: \033[4m
- Tachado: \033[9m

Es posible combinar color y estilo añadiendo ambos códigos al texto. Para volver al formato básico, escribimos **\033[0m** tras el último carácter.

Warning!¡ATENCIÓN! Ten en cuenta que, dependiendo del compilador, algunos de estos formatos pueden no funcionar.

#### Haz la prueba

3. ¿En qué colores se escribe el texto de este printf(): printf("\033[31m!Hola, 
\033[34mmundo!");?

- Verde y azul
- **Rojo y azul**
- Verde y rojo

