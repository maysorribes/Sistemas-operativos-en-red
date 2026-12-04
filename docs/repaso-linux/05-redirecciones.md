# 5. Entrada, salida, redirecciones y tuberías

Todo comando tiene tres canales. Por defecto, los tres están conectados al terminal, pero se pueden **redirigir** a un fichero o a otro comando.

| Canal | Número | Qué lleva | Por defecto |
| --- | --- | --- | --- |
| Entrada estándar (stdin) | 0 | Los datos que lee el comando | El teclado |
| Salida estándar (stdout) | 1 | El resultado normal del comando | La pantalla |
| Salida de error (stderr) | 2 | Los mensajes de error | La pantalla |

Como la salida normal y los errores van por canales distintos, se pueden separar: por ejemplo, guardar el resultado en un fichero y seguir viendo los errores en pantalla.

## Redirecciones

| Símbolo | Qué hace | Ejemplo |
| --- | --- | --- |
| `>` | Envía la salida a un fichero. Si existe, **borra** su contenido antes | `ls -l > listado.txt` |
| `>>` | Añade la salida al final del fichero | `date >> registro.txt` |
| `2>` | Envía los errores a un fichero | `ls /noexiste 2> errores.txt` |
| `2>>` | Añade los errores al final del fichero | `find / -name '*.conf' 2>> errores.txt` |
| `&>` | Envía salida y errores al mismo fichero | `ls /etc /noexiste &> todo.txt` |
| `2> /dev/null` | Descarta los errores (`/dev/null` es un "agujero negro") | `find / -name passwd 2> /dev/null` |
| `<` | El comando lee de un fichero en vez de del teclado | `sort < nombres.txt` |
| `>&2` | Envía la salida normal al canal de errores | `echo "Falta un dato" >&2` |

**Cuidado:** el shell prepara la redirección antes de ejecutar el comando. Por eso `sort lista.txt > lista.txt` deja el fichero **vacío**: `>` lo vacía primero y `sort` ya no encuentra nada que ordenar. Guarda el resultado en otro fichero.

## Tuberías

La tubería `|` conecta la salida de un comando con la entrada del siguiente, sin ficheros intermedios. Se pueden encadenar tantos comandos como haga falta:

```bash
head -n 4 fichero.txt | tail -n 2          # líneas 3 y 4 del fichero
ls /etc | wc -l                            # cuántas entradas hay en /etc
cut -d: -f1 /etc/passwd | sort | head -n 5 # 5 primeros usuarios, en orden alfabético
```

## Filtros

Un filtro lee líneas, las transforma y las escribe. Son los comandos que más se usan con tuberías.

| Comando | Qué hace | Ejemplo |
| --- | --- | --- |
| `sort` | Ordena líneas. `-n` en orden numérico, `-r` al revés, `-u` sin repetidas | `sort -n notas.txt` |
| `uniq` | Quita líneas repetidas **seguidas** (por eso suele ir tras `sort`). `-c` cuenta las repeticiones | <code>sort ciudades.txt &#124; uniq -c</code> |
| `grep patrón` | Muestra las líneas que contienen el patrón | `grep bash /etc/passwd` |
| `cut` | Extrae campos (`-d` separador, `-f` campos) o caracteres (`-c`) | `cut -d: -f1,7 /etc/passwd` |
| `tr` | Cambia o borra caracteres | `tr a-z A-Z` |
| `wc` | Cuenta líneas (`-l`), palabras (`-w`) o caracteres (`-c`) | <code>who &#124; wc -l</code> |
| `paste` | Une línea a línea varios ficheros | `paste nombres.txt notas.txt` |
| `tee fichero` | Escribe en un fichero y deja pasar los datos a la pantalla | <code>ls &#124; tee lista.txt</code> |

Opciones útiles de `grep`: `-i` no distingue mayúsculas, `-v` muestra las líneas que **no** coinciden, `-c` cuenta las líneas, `-n` numera las líneas, `-r` busca dentro de un directorio y sus subdirectorios, `-l` muestra solo el nombre de los ficheros que coinciden.

## Actividades 5

1. Guarda en `~/repaso/listado.txt` el listado largo de `/etc`. Añade al final del mismo fichero el listado de `/home`. Comprueba con `tail` que están los dos.
2. Ejecuta `ls /etc /carpeta_inventada`. Repítelo enviando la salida normal a `bien.txt` y los errores a `mal.txt`. Después envía las dos cosas a `todo.txt`.
3. Busca todos los ficheros llamados `hosts` en el sistema con `find / -name hosts` sin que aparezcan los mensajes de "Permiso denegado".
4. Escribe por teclado cinco nombres y haz que salgan ordenados alfabéticamente. Después haz que salgan solo los tres primeros en orden alfabético inverso.
5. Escribe por teclado cinco números y muestra la mediana (el número que queda en medio al ordenarlos). Pista: `sort -n`, `head` y `tail`.
6. Crea `ciudades.txt` con 8 ciudades, alguna repetida y no seguida. Muestra la lista sin repetidas y después cuántas veces aparece cada ciudad.
7. Muestra la línea 3 de `/etc/passwd` con una tubería.
8. Con `/etc/passwd`: cuenta cuántos usuarios hay; muestra solo el nombre y el shell de cada uno; muestra solo los que usan `/bin/bash`.
9. Muestra en mayúsculas el contenido de `colores.txt`.
10. Crea `mifichero` con 6 líneas numeradas (`línea 1`, `línea 2`…). Guarda en `mitad.txt` la primera mitad. Guarda en `impares.txt` las líneas impares (pista: `grep` o `sed -n '1~2p'`).
11. Ejecuta `sort ciudades.txt > ciudades.txt`. ¿Qué contiene ahora el fichero? Explica por qué. Ordénalo correctamente.
