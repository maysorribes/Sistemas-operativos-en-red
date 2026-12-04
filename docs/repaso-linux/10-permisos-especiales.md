# 10. Permisos especiales: SUID, SGID y sticky bit

Hay tres permisos más, que resuelven casos que `rwx` no cubre. Se ven en `ls -l` en el lugar de la `x`.

| Permiso | Dónde se ve | Valor octal | En un fichero ejecutable | En un directorio |
| --- | --- | --- | --- | --- |
| SUID | `s` en el propietario: `rwsr-xr-x` | 4000 | El programa se ejecuta con la identidad de su **propietario**, no de quien lo lanza | Sin efecto |
| SGID | `s` en el grupo: `rwxr-sr-x` | 2000 | El programa se ejecuta con el **grupo** del fichero | Los ficheros que se crean dentro heredan el grupo del directorio |
| Sticky bit | `t` en otros: `rwxrwxrwt` | 1000 | Sin efecto en Linux | En un directorio donde todos escriben, cada uno solo puede borrar sus propios ficheros |

Si aparece en mayúscula (`S` o `T`), el permiso especial está puesto pero falta la `x` que va debajo, así que normalmente no sirve de nada.

## Ejemplos del sistema

- **SUID — `passwd`:** cualquier usuario cambia su contraseña, y para eso hay que escribir en `/etc/shadow`, que solo puede modificar root. `ls -l /usr/bin/passwd` muestra `-rwsr-xr-x root root`: el programa se ejecuta como root, aunque lo lance un usuario normal.
- **Sticky bit — `/tmp`:** `ls -ld /tmp` muestra `drwxrwxrwt`. Todos pueden escribir en `/tmp`, pero nadie puede borrar los ficheros de otro.
- **SGID en un directorio compartido:** si `/srv/ventas` es del grupo `ventas` y tiene SGID, todo lo que se cree dentro será del grupo `ventas`, sea cual sea el grupo primario de quien lo crea.

## Cómo se ponen

```bash
chmod u+s programa       # SUID       (o chmod 4755 programa)
chmod g+s /srv/ventas    # SGID       (o chmod 2770 /srv/ventas)
chmod +t /srv/publico    # sticky bit (o chmod 1777 /srv/publico)
```

En octal, el permiso especial va como cuarta cifra delante de las otras tres: `4` SUID, `2` SGID, `1` sticky, y se suman (`6` = SUID + SGID). `chmod 3770` pone SGID y sticky bit a la vez.

El SUID es peligroso: un programa con SUID de root que tenga un fallo da a cualquiera poderes de root. Linux no aplica el SUID a los scripts por este motivo. Para buscar todos los ficheros con SUID del sistema: `find / -perm -4000 -type f 2> /dev/null`.

## Actividades 10

1. Ejecuta `ls -l /usr/bin/passwd /usr/bin/sudo` y `ls -ld /tmp`. Identifica los permisos especiales y explica para qué sirve cada uno.
2. Busca todos los ficheros con SUID del sistema. ¿Cuántos hay? Elige tres y explica por qué crees que lo necesitan.
3. Crea el directorio `/srv/publico` con permisos `777`. Como `pepe`, crea un fichero dentro. Como `maria`, bórralo. Ahora pon el sticky bit, repite la prueba y explica la diferencia.
4. Crea el directorio `/srv/contables` para el grupo `contables`: sus miembros pueden crear y borrar ficheros, los demás no pueden ni entrar, y todo lo que se cree dentro debe ser del grupo `contables` desde el principio, sin usar `chgrp` después. Pruébalo creando ficheros como `juan` y como `pepe`.
5. Añade el sticky bit a `/srv/contables`. Comprueba que `juan` ya no puede borrar los ficheros de `pepe`. Escribe el permiso final en octal.
6. Haz una copia del comando `cat` en `/usr/local/bin/micat` y ponle SUID de root (`sudo chown root micat` y `sudo chmod 4755 micat`). Como `maria`, lee `/etc/shadow` con `micat` y con `cat`. Explica qué ha pasado y por qué es peligroso. **Al terminar, borra `micat`.**
7. Pon a un fichero los permisos `4644`. ¿Qué muestra `ls -l` y qué significa la mayúscula?
