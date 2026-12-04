# 1. El terminal y los comandos

El terminal es una ventana donde escribes órdenes y lees sus respuestas. Dentro se ejecuta un **intérprete de comandos** (en Ubuntu, `bash`), que es el programa que lee lo que escribes y lo ejecuta. Linux es **multiusuario** (varios usuarios a la vez, cada uno con su login, su contraseña y su directorio) y **multitarea** (varios programas a la vez).

## El prompt

El prompt indica que bash espera una orden. Normalmente tiene la forma `usuario@máquina:directorio$`:

```text
alumno@smx-ubuntu:~/Documentos$
```

- `alumno` es el usuario conectado y `smx-ubuntu` el nombre del equipo.
- `~/Documentos` es el directorio donde estás (`~` significa tu directorio personal).
- `$` indica un usuario normal; `#` indica que eres `root`, el administrador.

Si no ves el prompt, el comando anterior aún no ha terminado o espera que escribas algo.

## Sintaxis de un comando

```text
comando [opciones] [argumentos]
```

- El **comando** y cada argumento se separan con espacios.
- Las **opciones** modifican lo que hace el comando. Suelen empezar por `-` (`ls -l`) o por `--` (`ls --all`). Varias opciones cortas se pueden juntar: `ls -la` equivale a `ls -l -a`.
- Los **argumentos** son aquello sobre lo que actúa el comando: ficheros, directorios, usuarios…
- Si un argumento tiene espacios, va entre comillas: `ls "notas finales.txt"`. Sin comillas, `ls` buscaría dos ficheros: `notas` y `finales.txt`.
- Linux distingue mayúsculas y minúsculas: `Informe.txt` e `informe.txt` son dos ficheros distintos.
- El `;` separa comandos en una misma línea: `date; whoami; pwd` ejecuta los tres, uno detrás de otro.

## Teclas que conviene conocer

| Tecla | Qué hace |
| --- | --- |
| ++ctrl+c++ | Interrumpe el comando que se está ejecutando |
| ++ctrl+d++ | Marca el final de los datos que escribes por teclado; en el prompt vacío, cierra la sesión |
| ++ctrl+z++ | Detiene (pausa) el comando, sin terminarlo |
| ++tab++ | Autocompleta nombres de comandos, ficheros y directorios. Dos pulsaciones muestran las opciones posibles |
| ++arrow-up++ / ++arrow-down++ | Recorren el historial de comandos ya escritos |
| ++ctrl+l++ | Limpia la pantalla (igual que `clear`) |

El comando `history` muestra la lista de comandos que has ejecutado.

## Mensajes de error

Si un comando funciona, muchas veces no muestra nada. Si algo falla, sí muestra un mensaje. Léelo siempre: suele decir exactamente qué ha pasado (`No existe el archivo o el directorio`, `Permiso denegado`, `orden no encontrada`…).

## La ayuda: `man` y `--help`

- `man comando` abre el manual del comando. Te mueves con las flechas o la barra espaciadora, buscas con `/palabra` y sales con `q`.
- `comando --help` muestra un resumen más corto de sus opciones.

En la línea SYNOPSIS del manual, lo que va entre corchetes `[ ]` es opcional, los puntos suspensivos `...` indican que se puede repetir y la barra `|` separa opciones que no se pueden usar a la vez. Por ejemplo, `ls [OPTION]... [FILE]...` significa que `ls` puede llevar cero o más opciones y cero o más ficheros.

## Actividades 1

1. Abre un terminal e identifica en el prompt tu usuario, el nombre del equipo y el directorio actual. Comprueba el usuario con `whoami` y el equipo con `hostname`.
2. Ejecuta `echo Hola, soy tu nombre` y después `echoHola`. Explica por qué el segundo da error.
3. Ejecuta `echo Hoy hay examen; mañana no`. ¿Qué error aparece y por qué? Escríbelo para que muestre la frase entera.
4. Ejecuta `cat` sin argumentos. Escribe tres líneas y termina primero con ++ctrl+d++. Repítelo terminando con ++ctrl+c++. ¿Qué diferencia hay?
5. Usa el tabulador para escribir `cd /usr/share/doc` pulsando el menor número de teclas posible. ¿Cuántas has necesitado?
6. Con `man ls`, averigua qué opciones necesitas para ver un listado largo, ordenado por fecha de modificación y con los más antiguos primero. Escribe el comando completo.
7. Busca en `man cp` qué hacen las opciones `-i` y `-v`.
