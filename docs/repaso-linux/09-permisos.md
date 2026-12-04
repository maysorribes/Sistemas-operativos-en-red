# 9. Permisos

Cada fichero y directorio tiene un **propietario**, un **grupo** y tres juegos de permisos: para el propietario (`u`), para los usuarios del grupo (`g`) y para los demás (`o`). Cada juego dice si se puede leer (`r`), escribir (`w`) y ejecutar (`x`).

## Leer los permisos con `ls -l`

```text
-rw-r----- 1 maria contables 1520 dic  4 10:15 balance.ods
```

| Parte | Ejemplo | Significado |
| --- | --- | --- |
| Tipo | `-` | `-` fichero, `d` directorio, `l` enlace simbólico |
| Propietario | `rw-` | maria puede leer y escribir |
| Grupo | `r--` | Los usuarios de `contables` solo pueden leer |
| Otros | `---` | Los demás no pueden hacer nada |
| Propietario y grupo | `maria contables` | De quién es el fichero y a qué grupo pertenece |

## Qué significa cada permiso

| Permiso | En un fichero | En un directorio |
| --- | --- | --- |
| `r` | Ver el contenido | Ver qué ficheros hay dentro (`ls`) |
| `w` | Modificar el contenido | Crear y borrar ficheros dentro |
| `x` | Ejecutarlo (si es un programa o un script) | Entrar en él (`cd`) |

Para saber qué permisos tiene un usuario sobre un fichero, mira primero si es el propietario: si lo es, se aplica el primer juego. Si no, mira si está en el grupo del fichero: se aplica el segundo. Si no es ninguna de las dos cosas, se aplica el tercero.

## Cambiar permisos con `chmod` usando letras

`chmod [quién][+ - =][permisos] fichero`

- **Quién:** `u` propietario, `g` grupo, `o` otros, `a` todos.
- `+` añade, `-` quita, `=` deja exactamente esos permisos.

| Comando | Resultado partiendo de `rw-r--r--` |
| --- | --- |
| `chmod u+x script.sh` | `rwxr--r--` |
| `chmod go-r informe.txt` | `rw-------` |
| `chmod g+w notas.txt` | `rw-rw-r--` |
| `chmod a=r aviso.txt` | `r--r--r--` |

## Cambiar permisos con `chmod` usando números

Cada permiso vale un número: `r = 4`, `w = 2`, `x = 1`. Se suman los de cada juego y se escriben tres cifras: propietario, grupo y otros.

| Número | Permisos | Número | Permisos |
| --- | --- | --- | --- |
| 0 | `---` | 4 | `r--` |
| 5 | `r-x` | 6 | `rw-` |
| 7 | `rwx` | | |

| Comando | Permisos | Uso típico |
| --- | --- | --- |
| `chmod 644 f` | `rw-r--r--` | Documento que todos pueden leer |
| `chmod 600 f` | `rw-------` | Fichero privado |
| `chmod 755 f` | `rwxr-xr-x` | Script o directorio que todos pueden usar |
| `chmod 770 d` | `rwxrwx---` | Directorio para el propietario y su grupo |
| `chmod 700 d` | `rwx------` | Directorio privado |

`chmod -R` cambia un directorio y todo lo que tiene dentro.

## Cambiar propietario y grupo

| Comando | Qué hace |
| --- | --- |
| `sudo chown juan informe.txt` | Cambia el propietario a `juan` |
| `sudo chown juan:contables informe.txt` | Cambia el propietario y el grupo a la vez |
| `sudo chgrp contables informe.txt` | Cambia solo el grupo |
| `sudo chown -R juan:juan /home/juan` | Cambia un directorio y todo su contenido |

## Actividades 9

1. En `~/repaso`, crea `prueba.txt` y mira sus permisos con `ls -l`. Escríbelos con letras y con números.
2. Aplica estos cambios uno detrás de otro con letras y anota los permisos después de cada uno: quita todos los permisos a todos; da `rwx` al propietario; añade `x` al grupo; añade `r` a otros; deja solo lectura para todos.
3. Haz los mismos cambios con números sobre un fichero `prueba2.txt`.
4. Crea el script `hola.sh` con la línea `echo Hola desde un script`. Ejecútalo con `./hola.sh`. ¿Qué error da? Arréglalo con `chmod`.
5. Quítate el permiso de lectura de `prueba.txt` e intenta verlo con `cat`. Devuélvetelo.
6. Crea el directorio `secreto` con un fichero dentro. Quítale todos los permisos e intenta entrar con `cd` y listarlo con `ls`. Devuélvele los permisos.
7. Como `pepe`, crea en su directorio personal los ficheros `factura.txt` y `privado.txt`. Haz que `maria` pueda leer `factura.txt` pero no `privado.txt`. Compruébalo entrando como `maria` (pista: `maria` también necesita poder entrar en el directorio de `pepe`).
8. Crea con `sudo` el directorio `/srv/contables`. Cambia su grupo a `contables` y ponle permisos para que el propietario y los usuarios de `contables` puedan hacer de todo y los demás no puedan entrar. Pruébalo con `pepe` (de contables) y con `maria` (que no lo es).
9. Cambia el propietario de `/srv/contables` a `pepe` con `chown`. Comprueba el cambio con `ls -ld /srv/contables`.
