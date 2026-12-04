# 8. Gestionar usuarios y grupos

Estos comandos cambian ficheros de `/etc`, así que se ejecutan con `sudo`.

## Usuarios

| Comando | Qué hace |
| --- | --- |
| `sudo adduser juan` | Crea el usuario `juan`, su grupo y su directorio personal, y pide la contraseña y sus datos |
| `sudo useradd -m -s /bin/bash juan` | También crea usuarios, pero no pregunta nada: hay que indicarlo todo con opciones (`-m` crea el directorio personal, `-s` indica el shell). Se usa en scripts |
| `sudo passwd juan` | Pone o cambia la contraseña de `juan`. Sin nombre, cambias la tuya |
| `sudo passwd -l juan` | Bloquea la cuenta. Con `-u` la desbloquea |
| `sudo usermod -aG ventas juan` | Añade a `juan` al grupo `ventas` como grupo secundario |
| `sudo usermod -s /bin/bash juan` | Cambia el shell de `juan` |
| `sudo userdel -r juan` | Borra el usuario y su directorio personal. Sin `-r`, el directorio se queda |

Cuidado con `usermod -G` sin la `a`: en vez de añadir el grupo, **sustituye** todos los grupos secundarios del usuario por los que indiques.

## Grupos

| Comando | Qué hace |
| --- | --- |
| `sudo groupadd ventas` | Crea el grupo `ventas` |
| `sudo groupdel ventas` | Borra el grupo |
| `sudo adduser juan ventas` | Añade a `juan` al grupo `ventas` (igual que `usermod -aG`) |
| `sudo deluser juan ventas` | Quita a `juan` del grupo `ventas` |

Un usuario al que añades a un grupo tiene que cerrar la sesión y volver a entrar para que el cambio le afecte.

## Consultar y cambiar de usuario

| Comando | Qué hace |
| --- | --- |
| `whoami` | Muestra con qué usuario estás trabajando |
| `id [usuario]` | Muestra el UID, el grupo principal y los grupos secundarios |
| `groups [usuario]` | Muestra los grupos del usuario |
| `who` | Muestra quién tiene una sesión abierta |
| `su - usuario` | Abre una sesión como otro usuario (pide **su** contraseña). Se sale con `exit` |
| `sudo comando` | Ejecuta un comando como administrador. Pide **tu** contraseña y solo funciona si estás en el grupo `sudo` |

## Actividades 8

1. Crea los usuarios `pepe` y `maria` con `adduser`, y el usuario `juan` con `useradd -m -s /bin/bash`. Ponle contraseña a `juan` con `passwd`.
2. Busca las líneas de los tres en `/etc/passwd` y comprueba que tienen su directorio en `/home`. ¿Qué UID tiene cada uno?
3. Crea `juan2` con `useradd` sin opciones. Compáralo con `juan`: ¿tiene directorio personal? ¿Qué shell tiene? Bórralo después.
4. Entra como cada usuario con `su - nombre` y comprueba con `whoami`, `pwd` e `id` que todo es correcto.
5. Crea el grupo `contables` y añade a `juan` y a `pepe`. Compruébalo en `/etc/group` y con `id`.
6. Ejecuta `sudo usermod -G sudo pepe` (sin la `a`) y después `id pepe`. ¿Sigue `pepe` en `contables`? ¿Qué ha pasado? Vuelve a dejarlo bien.
7. Bloquea la cuenta de `juan` e intenta entrar con `su - juan`. Desbloquéala y vuelve a probar.
8. Entra como `maria` e intenta ejecutar `sudo apt update`. ¿Qué ocurre? ¿Por qué tu usuario sí puede?
9. Borra a `juan` sin la opción `-r`. Mira con `ls -l /home` de quién son ahora sus ficheros. ¿Por qué aparece un número en lugar del nombre?
