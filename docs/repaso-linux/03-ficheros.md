# 3. Trabajar con ficheros

Con cinco comandos haces casi todo el trabajo diario con ficheros: `touch`, `cp`, `mv`, `rm` y `cat`.

## Crear, copiar, mover y borrar

| Comando | Para qué sirve | Ejemplo |
| --- | --- | --- |
| `touch fichero` | Crea un fichero vacío (si ya existe, actualiza su fecha) | `touch lista.txt` |
| `cp origen destino` | Copia. Después de copiar, los dos ficheros son independientes | `cp /etc/hosts copia_hosts` |
| `cp f1 f2 f3 dir/` | Copia varios ficheros dentro de un directorio | `cp *.txt backup/` |
| `cp -r dir1 dir2` | Copia un directorio con todo su contenido | `cp -r fotos fotos_bak` |
| `mv origen destino` | Mueve. En el mismo directorio sirve para renombrar | `mv lista.txt compra.txt` |
| `rm fichero` | Borra ficheros. No hay papelera: lo borrado no se recupera | `rm compra.txt` |
| `rm -r dir` | Borra un directorio y todo lo que contiene | `rm -r fotos_bak` |

Tres opciones útiles para `cp`, `mv` y `rm`: `-i` pregunta antes de sobrescribir o borrar, `-v` muestra lo que va haciendo y `-f` no pregunta nunca. Cuidado con `rm -rf`: borra sin avisar.

## Ver el contenido de un fichero

| Comando | Qué hace |
| --- | --- |
| `cat fichero` | Muestra el fichero entero. Con varios ficheros, los muestra seguidos |
| `less fichero` | Muestra el fichero página a página. Puedes ir adelante y atrás, buscar con `/` y salir con `q` |
| `more fichero` | Como `less`, pero solo avanza |
| `head fichero` | Muestra las 10 primeras líneas. `head -n 3` muestra las 3 primeras |
| `tail fichero` | Muestra las 10 últimas líneas. `tail -n 3` muestra las 3 últimas; `tail -n +3` muestra desde la línea 3 hasta el final |
| `tail -f fichero` | Sigue mostrando las líneas nuevas que se añaden. Muy útil con los logs. Se sale con ++ctrl+c++ |
| `wc fichero` | Cuenta líneas, palabras y caracteres. `wc -l` solo cuenta líneas |
| `file fichero` | Dice qué tipo de fichero es (texto, imagen, ejecutable…) |

## Nombres de ficheros

- Se distinguen mayúsculas y minúsculas.
- Usa letras, números, `_`, `-` y `.`. Evita espacios y los caracteres que el shell interpreta: `; < > | * ? $ & \ ' "`.
- Un nombre que empieza por `.` es un fichero **oculto**: `ls` no lo muestra si no añades `-a`.
- La extensión (`.txt`, `.sh`) es solo parte del nombre. Linux no la necesita para saber qué tipo de fichero es.

## Actividades 3

1. En `~/repaso/personal`, crea con `echo` y `>` un fichero `amigos.txt` con un nombre. Añade cuatro nombres más, uno por comando, con `>>`.
2. Crea con `cat > colores.txt` un fichero con cinco colores, uno por línea. Termina con ++ctrl+d++.
3. Con un solo comando, crea `todo.txt`, que tenga el contenido de `amigos.txt` seguido del de `colores.txt`. Comprueba con `wc -l` que tiene 10 líneas.
4. Copia con un solo comando los tres ficheros a `~/repaso/empresa/compras/proveedores`.
5. Mueve `todo.txt` a `~/repaso/empresa` y cámbiale el nombre a `resumen.txt` con un solo comando.
6. Copia el directorio `~/repaso/empresa` completo a `~/repaso/empresa_copia`. Ejecuta el comando desde `/` usando rutas absolutas. Comprueba con `ls -R` que se ha copiado todo.
7. Muestra las 3 primeras líneas de `/etc/passwd`, después las 2 últimas y después desde la línea 5 hasta el final.
8. Abre `/etc/services` con `less`. Busca la palabra `ssh`. ¿Qué puerto usa? Sal de `less`.
9. Borra `~/repaso/empresa_copia` y todo su contenido usando la opción que pide confirmación. Repítelo sin que te pregunte nada.
10. Crea un fichero llamado `informe final.txt` (con espacio). Después lístalo, cámbiale el nombre a `informe_final.txt` y explica por qué es mejor evitar los espacios.
