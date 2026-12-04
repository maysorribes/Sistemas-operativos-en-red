# 4. Enlaces duros y simbólicos

Un enlace es otro nombre para llegar a un fichero. Cada fichero tiene un número que lo identifica en el disco, el **inodo**, que se puede ver con `ls -i`. Hay dos tipos de enlace.

## Enlace duro

Es otro nombre para el mismo inodo. Se crea con `ln fichero_existente nombre_nuevo`.

- Los dos nombres son el mismo fichero: lo que escribas por uno se ve por el otro.
- Ninguno es "el original": los dos valen lo mismo.
- `ls -l` muestra en la segunda columna cuántos nombres tiene el fichero (el **contador de enlaces**).
- `rm` borra un nombre. El fichero desaparece del disco cuando el contador llega a 0.
- No se puede hacer a un directorio.

## Enlace simbólico

Es un fichero pequeño que contiene la **ruta** de otro fichero, como un acceso directo de Windows. Se crea con `ln -s destino nombre_enlace`.

- Tiene su propio inodo. En `ls -l` empieza por `l` y muestra hacia dónde apunta: `web -> /var/www/html`.
- Puede apuntar también a directorios.
- Si se borra el fichero al que apunta, el enlace queda **roto**: sigue existiendo, pero no lleva a ningún sitio.

|  | Enlace duro | Enlace simbólico |
| --- | --- | --- |
| Comando | `ln origen enlace` | `ln -s origen enlace` |
| Inodo | El mismo que el fichero | Uno propio |
| A directorios | No | Sí |
| Si se borra el original | El fichero sigue accesible por el enlace | El enlace queda roto |

## Actividades 4

1. En `~/repaso/personal`, crea `nombre.txt` con el contenido `Me llamo` seguido de tu nombre.
2. Sin moverte de ese directorio, crea en `~/repaso/empresa` un enlace duro a `nombre.txt` llamado `nombre_enlace.txt`. Usa una ruta relativa.
3. Añade una línea al fichero escribiendo en el enlace: `echo "Estudio SMX" >> ../empresa/nombre_enlace.txt`. Muestra el contenido de `nombre.txt`. ¿Qué ves?
4. Demuestra con `ls -li` que los dos nombres son el mismo fichero. ¿Qué número aparece en el contador de enlaces?
5. Crea en `~/repaso/personal` un enlace simbólico `acceso.txt` a `nombre.txt`. Muestra el contenido a través del enlace y añade una línea por él.
6. Compara con `ls -li` los inodos de `nombre.txt` y `acceso.txt`. ¿Son iguales? ¿Qué tamaño tiene `acceso.txt` y por qué?
7. Borra `nombre.txt`. ¿Puedes leer el contenido por `nombre_enlace.txt`? ¿Y por `acceso.txt`? Explica por qué.
8. Crea un enlace simbólico `roto` a un fichero que no existe (`fantasma.txt`) y ejecuta `echo hola > roto`. ¿Qué ha pasado? Compruébalo con `ls -l`.
