# **Compilación en C**

## Compilación de ficheros

**La traducción a la que nos referimos está hecha por un programa informático especializado llamado compilador. El proceso de traducir de un lenguaje de alto nivel a un lenguaje de máquina se llama compilación.**

Ahora volvamos a temas más interesantes relacionados con el proceso de creación de un nuevo programa. Ya sabemos que la tarea principal es escribir un programa de acuerdo con las reglas del lenguaje de programación elegido. **Tal programa (que de hecho es solo texto) se llama código fuente, o simplemente fuente, mientras que el archivo que contiene la fuente se llama archivo fuente.**

Para escribir el código fuente, **necesita un editor de texto** que le permita manipular el texto sin ninguna información de formato (por esta razón, Microsoft Word no es una buena opción, en contraste con el Bloc de notas). Este código se coloca en un archivo y el nombre del archivo debería dar alguna pista sobre su contenido. Por ejemplo, es común que un archivo que contiene el código fuente en lenguaje “C“ termine en su nombre con el **sufijo “.c”**, por lo que si escribiste un programa de computadora y decidiste llamarlo “proggie” sería un buena idea poner el código fuente en un archivo llamado “proggie.c”.

A continuación, su código fuente debe compilarse. Para hacer esto, ejecuta un compilador, indicando dónde almacenó el código fuente que desea traducir a lenguaje de máquina. El compilador lee su código, realiza un análisis complejo y su primer objetivo es determinar si cometió algún error durante la codificación. Estos análisis son muy esclarecedores, pero recuerda que están hechos por una máquina, no por un humano, y no debes esperar demasiado de ellos. Bien, si tu error fue que intentaste sumar dos números usando "#" en lugar de "+", el compilador amablemente te informará de tu error.

Sin embargo, si escribió un "-" en lugar de un "+", el compilador ya no podrá adivinar que su intención era sumar dos números, en lugar de restarlos. No espere que el compilador piense por usted. Pero no hay razón para estar triste por eso, gracias a eso, todavía se necesitan desarrolladores.

Si el compilador no nota ningún error en su código fuente, el resultado de su trabajo será un archivo que contendrá su programa traducido a lenguaje de máquina. **Ese archivo se denomina comúnmente archivo ejecutable.** El nombre del archivo depende del compilador que utilice y del sistema operativo con el que esté trabajando. Por ejemplo, la mayoría de los compiladores diseñados para el sistema **Unix/Linux** crean un archivo de salida llamado **"a.out"** de forma predeterminada. Los compiladores diseñados para su uso en **MS Windows®** pueden dar a este archivo el mismo nombre que el archivo fuente, solo cambiando el sufijo de “.c” a **“.exe”**.

Debemos admitir que todo el proceso es en realidad un poco más complicado. Su código fuente puede ser completo y estar dividido entre varios o incluso docenas de archivos fuente. También puede suceder que el programa no haya sido escrito por usted solo, sino por un equipo, en cuyo caso la división de las fuentes en varios archivos es simplemente imprescindible. En tales casos, **la compilación se divide en dos fases: una compilación de su fuente, para traducirla a lenguaje de máquina, y una unión (o pegado) de su código ejecutable con el código ejecutable derivado de otros desarrolladores en un único y unificado**. producto. **La fase de “pegado” de los diferentes códigos ejecutables se conoce comúnmente como enlazado mientras que el programa que realiza el proceso se denomina enlazador.**

## Programación en C. Compilar ficheros.

Cómo compilar un programa en C usando el compilador GNU (GCC)

En este wikiHow, aprenderás a compilar un programa C a partir del código fuente usando el compilador GNU (GCC) para Linux y Minimalist Gnu (MiniGW) para Windows.

### Método 1. Usar GCC para Linux

Abre una ventana de terminal en tu sistema Linux. El ícono suele ser una pantalla negra con algunos caracteres blancos. Por lo general, puedes encontrarla en el menú "Aplicaciones".

Instala GCC. En caso de que no tengas instalado GCC, puedes usar los siguientes comandos de Terminal para instalar GCC para Ubuntu y Debian.[1] En el caso de todas las demás versiones de Linux, consulta la documentación de tu distribución de Linux para enterarte de cómo obtener el paquete correcto:

~~~
- Escribe *sudo apt update* y presiona "Entrar" para actualizar la lista del paquete.
- Escribe *sudo apt install build-essential* y presiona "Entrar" para instalar los paquetes esenciales, entre ellos GCC, G++ y Make.
- Escribe *sudo apt-get install manpages-dev* y presiona "Entrar" para instalar las páginas del manual.
~~~
~~~
Escribe *gcc --version* y presiona Entrar. Con esto, se verificará que GCC se haya instalado adecuadamente y obtendrás el número de la versión. En caso de que no se encuentre el comando, es probable que GCC no esté instalado.[2]
~~~
En caso de que vayas a compilar un programa C++, utiliza "g++" y no "gcc".

Dirígete al directorio en donde esté guardado el código fuente. Utiliza el comando cd para navegar a través de los directorios en el Terminal. Por ejemplo, en caso de que el código fuente se encuentre en tu carpeta "Documentos", escribirías cd /home/[username]/Documentos (en Ubuntu). Asimismo, puedes dirigirte al directorio "Documentos" si escribes cd ~/Documentos en el Terminal.

Escribe *gcc [program_name].c –o [executable_name]* y presiona Entrar. Reemplaza "[program_name].c" por el nombre del archivo del código fuente y "[executable_name]" por el nombre de tu programa terminado. 

Ahora, el programa se compilará.

En caso de que observes errores y quieras ver mayor información al respecto, usa *gcc -Wall -o errorlog file1.c*. Luego, visualiza el archivo "errorlog" en el directorio actual usando cat errorlog.

Si quieres compilar un programa a partir de varios archivos del código fuente, utiliza *gcc -o outputfile file1.c file2.c file3.c.*

Si quieres compilar varios programas a la vez con varios archivos del código fuente, utiliza *gcc -c file1.c file2.c file3.c.*

Ejecuta el programa que acabes de compilar. Escribe *./[executable_name]*, reemplazando "[executable_name]" por el nombre del programa.

### Método 2. Usar MinGW para Windows

Descarga Minimalist GNU para Windows (MinGW). Esta es una versión fácil de instalar de GCC para Windows. Sigue estos pasos para descargar MinGW:[3]

- Dirígete aquí en un navegador web.
- Haz clic en el botón verde que diga Descargar.
- Espera a que el instalador se descargue de manera automática.

Instala MinGW. Sigue estos pasos para instalar MinGW:

- Haz doble clic en mingw-get-setup.exe en la carpeta "Descargas" o el navegador web.
- Haz clic en Instalar.
- Haz clic en Continuar.

MinGW recomienda el uso de la carpeta de instalación por defecto (C:\MinGW). En caso de que debas cambiar la carpeta, evita usar una carpeta cuyo nombre tenga espacios (por ejemplo, "Archivos de programa").

Selecciona los compiladores que quieras instalar. Debes elegir por lo menos la Configuración básica en el panel izquierdo y luego marcar los recuadros junto a todos los compiladores que figuren en el panel principal derecho. Los usuarios más avanzados pueden elegir Todos los paquetes y seleccionar compiladores adicionales.

Haz clic derecho en cada paquete y haz clic en Marcar para instalación. En la configuración básica, figuran alrededor de 7 paquetes en el recuadro en la parte superior. Haz clic derecho en cada uno (o tan solo en los que quieras) y haz clic en Marcar para instalación. Con esto se añade un ícono con una flecha junto a cada uno y lo marca para instalarlo.

Instala los paquetes seleccionados. Es posible que a tu computadora le tome varios minutos instalar todos los paquetes. Sigue estos pasos para instalar los paquetes que hayas marcado para instalar:

- Haz clic en el menú Instalación en la esquina superior izquierda.
- Haz clic en Aplicar cambios.
- Haz clic en Aplicar.
- Haz clic en Cerrar cuando termine la instalación.

Añade la ruta a MinGW a las variables de entorno del sistema. Sigue estos pasos para añadir la ruta a MinGW a las variables de entorno del sistema:

- Escribe entorno en la barra de búsqueda junto al menú de inicio.
- Haz clic en Editar las variables de entorno del sistema en los resultados de la búsqueda.
- Haz clic en Variables de entorno.
- Selecciona la variable PATH.
- Haz clic en Editar debajo del recuadro superior (debajo de "Variables de usuario")
- Haz clic en Nuevo.
- Escribe *C:\MinGW\bin* en el espacio nuevo. Ten en cuenta que, en caso de que hayas instalado MinGW en un directorio distinto, escribe *C:\ruta-a-ese-directorio\bin.*
- Haz clic en Aceptar y luego nuevamente en Aceptar. Haz clic en el botón Aceptar restante para cerrar la ventana.

Abre la consola de comandos como administrador. Debes haber iniciado sesión a una cuenta de Windows con privilegios administrativos para poder abrir la consola de comandos como administrador. Sigue estos pasos para abrir la consola de comandos como administrador:

- Escribe *cmd* en la barra de búsqueda junto al menú de inicio.
- Haz clic derecho en Command Prompt en los resultados de la búsqueda y luego selecciona Ejecutar como administrador.
- Haz clic en Sí para permitir los cambios.

Dirígete a la carpeta en donde esté guardado el código fuente. Por ejemplo, en caso de que el archivo del código fuente llamado "helloworld.c" esté ubicado en "C:\Source\Programas", escribe *cd C:\Fuente\Programas*

Escribe *gcc c –o [program_name].exe [program_name].c* y presiona Entrar. Reemplaza "[program_name]" por el nombre del código fuente y aplicación. Después de que se haya compilado el programa, regresarás a la consola de comandos sin errores.[4]

Los errores de codificación que surjan deben corregirse antes de que se compile el programa.

Escribe el nombre del programa para ejecutarlo. Si su nombre es "hello_world.exe", escríbelo en la consola de comandos para iniciar el programa.

En caso de que obtengas un mensaje de error de "Acceso denegado" o "Permiso denegado" al compilar un programa o abrir el archivo de salida ejecutable, revisa los permisos de la carpeta y asegúrate de tener acceso completo para leer y escribir a la carpeta que contenga el código fuente. En caso de que esto no funcione, prueba con desactivar temporalmente tu software de virus.[5]

Consejos

Si desarrollas el código con una marca "-g", esto producirá información de depuración que el programa depurador correspondiente, GDB, puede usar para que la depuración funcione mejor.
**Puedes crear Makefiles para facilitarte más la compilación de programas grandes.**
En caso de que uses mucho las optimizaciones, debes tener en cuenta que, para optimizar la velocidad, podrías tener que sacrificar el tamaño y a veces la precisión, y viceversa.
Al compilar un programa C++, utiliza G++ igual como usarías GCC. No olvides que los archivos C++ tienen la extensión .cpp y no .c.
