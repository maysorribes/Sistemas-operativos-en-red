# 7. Usuarios y grupos

Linux identifica a cada usuario por un número, el **UID**, y comprueba quién es antes de dejarle entrar (con su login y su contraseña). Después, cada fichero y cada proceso queda asociado a un usuario: el que lo creó o lo lanzó. Los **grupos** reúnen usuarios para darles permisos a todos a la vez; cada grupo tiene su número, el **GID**.

## Tipos de usuario

| Tipo | UID (Ubuntu) | Para qué sirve | Ejemplos |
| --- | --- | --- | --- |
| Administrador | 0 | Puede hacer cualquier cosa en el sistema | `root` |
| De sistema | 1 a 999 | Ejecutan servicios. No son personas y normalmente no pueden iniciar sesión | `daemon`, `www-data`, `mail` |
| Normales | 1000 en adelante | Personas que usan el equipo, con privilegios limitados | `alumno`, `maria` |

En Ubuntu la cuenta `root` está bloqueada. El usuario creado en la instalación administra el sistema con `sudo` (apartado 8).

## Grupo primario y grupos secundarios

- Cada usuario tiene un **grupo primario**. Es el grupo que reciben los ficheros que crea. En Ubuntu, al crear un usuario se crea también un grupo con su mismo nombre.
- Además, puede estar en varios **grupos secundarios** y tiene los permisos de todos ellos.

## Los ficheros donde se guarda todo

| Fichero | Qué contiene | Quién puede leerlo |
| --- | --- | --- |
| `/etc/passwd` | Los usuarios y sus datos, sin contraseñas | Todos |
| `/etc/shadow` | Las contraseñas cifradas y su caducidad | Solo `root` |
| `/etc/group` | Los grupos y sus miembros secundarios | Todos |
| `/etc/gshadow` | Las contraseñas y los administradores de los grupos | Solo `root` |
| `/etc/skel` | Directorio con los ficheros que se copian al home de cada usuario nuevo (`.bashrc`, `.profile`…) | Todos |

Las contraseñas no se guardan tal cual, sino cifradas con una función de un solo sentido (un *hash*). Al iniciar sesión, el sistema cifra lo que escribes y compara el resultado con lo guardado. Conocer el hash no permite escribirlo como contraseña: se volvería a cifrar y no coincidiría. Aun así, `shadow` solo lo lee root para que nadie pueda probar contraseñas contra los hashes.

## `/etc/passwd`

Una línea por usuario, con 7 campos separados por `:`.

```text
maria:x:1001:1001:María López,Aula 2:/home/maria:/bin/bash
```

| Campo | Ejemplo | Significado |
| --- | --- | --- |
| 1 | `maria` | Nombre de usuario (login) |
| 2 | `x` | La contraseña está en `/etc/shadow` |
| 3 | `1001` | UID |
| 4 | `1001` | GID del grupo primario |
| 5 | `María López,Aula 2` | Comentario: nombre completo y otros datos (campo GECOS) |
| 6 | `/home/maria` | Directorio personal |
| 7 | `/bin/bash` | Shell. Con `/usr/sbin/nologin` o `/bin/false` el usuario no puede abrir un terminal |

## `/etc/shadow`

Una línea por usuario, con 9 campos separados por `:`.

```text
maria:$y$j9T$Kd3...$Wq7...:20425:0:99999:7:::
```

| Campo | Significado |
| --- | --- |
| 1 | Nombre de usuario |
| 2 | Contraseña cifrada. `!` o `*` delante: cuenta bloqueada o sin contraseña válida |
| 3 | Fecha del último cambio de contraseña, en días desde el 1 de enero de 1970 |
| 4 | Días mínimos entre dos cambios de contraseña |
| 5 | Días máximos de validez de la contraseña |
| 6 | Días de aviso antes de que caduque |
| 7 | Días de gracia tras caducar antes de desactivar la cuenta |
| 8 | Fecha de caducidad de la cuenta, en días desde 1970 |
| 9 | Reservado |

## `/etc/group`

Una línea por grupo, con 4 campos:

```text
contables:x:1005:pepe,juan
```

Nombre del grupo, contraseña (`x` = en `gshadow`), GID y lista de **miembros secundarios** separados por comas. Los usuarios que tienen ese grupo como primario no aparecen en la lista.

## Actividades 7

1. Muestra la lista de usuarios con `getent passwd` y la de grupos con `getent group`. ¿Cuántos hay de cada? (usa `wc -l`).
2. En `/etc/passwd`, localiza a `root`, a tu usuario y a dos usuarios de sistema. Explica en qué se diferencian sus UID, su directorio personal y su shell.
3. Muestra solo el nombre y el UID de los usuarios normales (UID 1000 o mayor). Pista: `awk -F: '$3>=1000' /etc/passwd`, o `grep` y `cut`.
4. Ejecuta `ls -l /etc/passwd /etc/shadow /etc/group /etc/gshadow`. ¿Quién puede leer cada uno? Intenta leer `/etc/shadow` sin `sudo` y después con `sudo`.
5. Localiza tu línea en `/etc/shadow`. ¿Qué fecha es la del campo 3? Calcúlala con `date -d "1970-01-01 +N days"` (cambiando N por el número).
6. Busca en `/etc/group` los grupos secundarios de tu usuario. Compruébalo con el comando `groups`.
7. Lista con `ls -la /etc/skel` qué ficheros recibirá cada usuario nuevo.
8. Busca un proceso que pertenezca a un usuario de sistema con `ps aux` y anota su usuario y su nombre. Comprueba con `ls -l` quién es el propietario de `/etc/hostname` y de tu directorio personal.
