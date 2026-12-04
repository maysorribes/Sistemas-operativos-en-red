# 7. Usuarios y grupos

Linux identifica a cada usuario por un número, el **UID**, y le pide su login y su contraseña antes de dejarle entrar. Cada fichero y cada programa en marcha pertenece a un usuario: el que lo creó o lo lanzó. Los **grupos** reúnen usuarios para darles permisos a todos a la vez; cada grupo tiene su número, el **GID**.

## Tipos de usuario

| Tipo | UID (Ubuntu) | Para qué sirve | Ejemplos |
| --- | --- | --- | --- |
| Administrador | 0 | Puede hacer cualquier cosa en el sistema | `root` |
| De sistema | 1 a 999 | Los usan los servicios del sistema. No son personas y no inician sesión | `daemon`, `www-data` |
| Normales | 1000 en adelante | Personas que usan el equipo | `alumno`, `maria` |

En Ubuntu no se entra como `root`: el usuario creado en la instalación administra el sistema poniendo `sudo` delante de los comandos.

## Grupo principal y grupos secundarios

- Cada usuario tiene un **grupo principal** (o primario). Los ficheros que crea son de ese grupo. En Ubuntu, al crear un usuario se crea también un grupo con su mismo nombre.
- Además, puede estar en otros **grupos secundarios** y tiene los permisos de todos ellos.

## Dónde se guardan

| Fichero | Qué contiene |
| --- | --- |
| `/etc/passwd` | Los usuarios y sus datos (sin las contraseñas). Lo puede leer todo el mundo |
| `/etc/shadow` | Las contraseñas cifradas. Solo lo puede leer `root` |
| `/etc/group` | Los grupos y sus miembros |
| `/etc/skel` | Directorio con los ficheros que se copian al directorio personal de cada usuario nuevo |

Cada línea de `/etc/passwd` es un usuario, con 7 campos separados por `:`:

```text
maria:x:1001:1001:María López:/home/maria:/bin/bash
```

| Campo | Ejemplo | Significado |
| --- | --- | --- |
| 1 | `maria` | Nombre de usuario (login) |
| 2 | `x` | La contraseña está guardada en `/etc/shadow` |
| 3 | `1001` | UID |
| 4 | `1001` | GID del grupo principal |
| 5 | `María López` | Comentario, normalmente el nombre completo |
| 6 | `/home/maria` | Directorio personal |
| 7 | `/bin/bash` | Shell. Si pone `/usr/sbin/nologin`, el usuario no puede abrir un terminal |

Cada línea de `/etc/group` es un grupo: nombre, `x`, GID y la lista de miembros separados por comas.

```text
contables:x:1005:pepe,juan
```

## Actividades 7

1. Muestra el contenido de `/etc/passwd` y de `/etc/group`. ¿Cuántos usuarios y cuántos grupos hay? (usa `wc -l`).
2. En `/etc/passwd`, localiza a `root`, a tu usuario y a dos usuarios de sistema. ¿En qué se diferencian su UID, su directorio personal y su shell?
3. Muestra solo el nombre y el shell de cada usuario con `cut`.
4. Intenta ver `/etc/shadow` sin `sudo` y después con `sudo`. ¿Por qué no se puede leer sin `sudo`?
5. Busca en `/etc/group` en qué grupos está tu usuario. Compruébalo con el comando `groups`.
6. Mira con `ls -la /etc/skel` qué ficheros recibirá cada usuario nuevo.
