# 9. Permisos

Cada fichero y directorio tiene un **propietario**, un **grupo** y tres juegos de permisos: para el propietario (`u`), para los miembros del grupo (`g`) y para los demás (`o`). Cada juego dice si se puede leer (`r`), escribir (`w`) y ejecutar o atravesar (`x`).

## Leer los permisos con `ls -l`

```text
-rw-r----- 1 maria contables 1520 dic  4 10:15 balance.ods
```

| Parte | Ejemplo | Significado |
| --- | --- | --- |
| Tipo | `-` | `-` fichero, `d` directorio, `l` enlace simbólico |
| Propietario | `rw-` | maria puede leer y escribir |
| Grupo | `r--` | Los de `contables` solo pueden leer |
| Otros | `---` | Los demás no pueden hacer nada |
| Enlaces | `1` | Número de nombres (enlaces duros) del fichero |
| Usuario y grupo | `maria contables` | Propietario y grupo del fichero |
| Tamaño, fecha, nombre | `1520 dic 4 10:15 balance.ods` | Bytes, última modificación y nombre |

## Qué significa cada permiso

| Permiso | En un fichero | En un directorio |
| --- | --- | --- |
| `r` | Leer el contenido | Listar los nombres que contiene (`ls`) |
| `w` | Modificar el contenido | Crear, borrar y renombrar ficheros dentro (aunque no sean tuyos) |
| `x` | Ejecutarlo como programa o script | Entrar (`cd`) y atravesarlo para llegar a lo que hay dentro |

Tres consecuencias que suelen confundir:

- Para borrar un fichero no hace falta permiso sobre el fichero, sino `w` (y `x`) sobre el **directorio** que lo contiene.
- Con `x` pero sin `r` en un directorio, puedes abrir un fichero si conoces su nombre, pero no puedes listar el directorio.
- Para llegar a un fichero necesitas `x` en **todos** los directorios de la ruta.

## Cómo decide el sistema

Los permisos se comprueban cuando un **proceso** intenta leer, escribir o ejecutar algo. Un proceso trabaja con la identidad del usuario que lo lanzó. El sistema mira, por este orden, y aplica **solo un** juego:

1. Si el usuario es `root`, puede hacerlo (salvo ejecutar un fichero que no tenga ninguna `x`).
2. Si es el propietario del fichero, aplica los permisos del propietario.
3. Si no, y pertenece al grupo del fichero, aplica los del grupo.
4. Si no, aplica los de otros.

Por ejemplo, si un fichero tiene `---r--r--`, su propietario no puede leerlo aunque los demás sí: al ser el propietario, solo cuenta el primer juego.

## Cambiar permisos con `chmod`: modo simbólico

`chmod [quien][acción][permisos] fichero`

- **Quién:** `u` propietario, `g` grupo, `o` otros, `a` todos.
- **Acción:** `+` añade, `-` quita, `=` deja exactamente esos.
- Varias órdenes se separan con comas, sin espacios.

| Comando | Resultado partiendo de `rw-r--r--` |
| --- | --- |
| `chmod u+x script.sh` | `rwxr--r--` |
| `chmod go-r informe.txt` | `rw-------` |
| `chmod g+w,o= notas.txt` | `rw-rw----` |
| `chmod a=r aviso.txt` | `r--r--r--` |

## Cambiar permisos con `chmod`: modo octal

Cada permiso vale un número: `r = 4`, `w = 2`, `x = 1`. Se suman para cada juego y se escriben tres cifras: propietario, grupo y otros.

| Cifra | Permisos | Cifra | Permisos |
| --- | --- | --- | --- |
| 0 | `---` | 4 | `r--` |
| 1 | `--x` | 5 | `r-x` |
| 2 | `-w-` | 6 | `rw-` |
| 3 | `-wx` | 7 | `rwx` |

| Comando | Permisos | Uso típico |
| --- | --- | --- |
| `chmod 644 f` | `rw-r--r--` | Documento que todos pueden leer |
| `chmod 600 f` | `rw-------` | Fichero privado |
| `chmod 755 f` | `rwxr-xr-x` | Script o directorio público |
| `chmod 750 d` | `rwxr-x---` | Directorio para el propietario y su grupo |
| `chmod 700 d` | `rwx------` | Directorio privado |

`chmod -R` aplica el cambio a un directorio y a todo su contenido.

## Cambiar propietario y grupo: `chown` y `chgrp`

| Comando | Qué hace |
| --- | --- |
| `sudo chown juan informe.txt` | Cambia el propietario. Solo puede hacerlo root |
| `sudo chown juan:contables informe.txt` | Cambia propietario y grupo a la vez |
| `chgrp contables informe.txt` | Cambia el grupo. Puede hacerlo el propietario si pertenece a ese grupo |
| `sudo chown -R juan:juan /home/juan` | Cambia todo un directorio y su contenido |

## La máscara: `umask`

Los ficheros nuevos no se crean con todos los permisos: se les quitan los que indica la **máscara**. Con la `umask` habitual `0002`, los ficheros se crean con `664` (`rw-rw-r--`) y los directorios con `775`. Con `umask 0077` se crean privados (`600` y `700`). `umask` muestra la máscara actual y `umask 0027` la cambia hasta que cierres la sesión.

## Actividades 9

1. En `~/repaso`, crea `prueba.txt`. Escribe sus permisos en simbólico y en octal. Explícalos a partir de tu `umask`.
2. Partiendo de `prueba.txt`, aplica estos cambios uno tras otro en modo simbólico y anota los permisos tras cada paso: quita todos los permisos a todos; da `rwx` al propietario; añade `x` al grupo; añade `r` a otros; quita `rw` al propietario; deja solo lectura para todos.
3. Repite la actividad anterior en modo octal con un fichero `prueba2.txt`.
4. Quita a `prueba.txt` el permiso de lectura del propietario, pero deja lectura al grupo y a otros. Intenta leerlo con `cat`. ¿Por qué no puedes, si "otros" sí pueden?
5. Crea el script `hola.sh` con el contenido `echo Hola desde un script`. Ejecútalo con `./hola.sh`. ¿Qué error da? Arréglalo con `chmod`.
6. Crea el directorio `secreto` con un fichero dentro. Quítale el permiso `r` (deja `x`) e intenta listarlo y leer el fichero. Después quítale `x` (deja `r`) y repite. Explica los resultados.
7. Como `pepe`, crea en `/home/pepe` los ficheros `factura.txt` y `albaran.txt` con algo de texto. Haz que `maria` y `juan` puedan leer `factura.txt` pero no puedan ver que existe `albaran.txt`. Comprueba como `maria`.
8. Como `pepe`, crea el directorio `/home/pepe/docs_contables` y asígnalo al grupo `contables` con `chgrp`. Ponle permisos para que los de `contables` puedan crear y borrar ficheros dentro y los demás no puedan ni entrar. Pruébalo con `juan` (de contables) y con `maria` (que no lo es).
9. Como root, cambia el propietario de `/home/pepe/factura.txt` a `maria`. Después intenta, como `maria`, devolvérselo a `pepe` con `chown`. ¿Puede? ¿Por qué?
10. Cambia tu `umask` para que los ficheros nuevos solo los pueda leer y escribir el propietario. Crea un fichero y un directorio y comprueba sus permisos.
