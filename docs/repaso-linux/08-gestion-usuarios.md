# 8. Gestionar usuarios y grupos

Casi todos estos comandos cambian ficheros de `/etc`, así que se ejecutan con `sudo`.

## Crear usuarios: `adduser` y `useradd`

- `adduser nombre` (Debian/Ubuntu) es **interactivo**: crea el usuario, su grupo primario y su directorio personal, copia `/etc/skel` y pide la contraseña y los datos personales. Es el cómodo para crear personas.
- `useradd` es el comando de **bajo nivel** y se usa en scripts. En Ubuntu, sin opciones solo añade la línea a `passwd`, `shadow` y `group`: no crea el directorio personal, no pone contraseña y deja `/bin/sh` como shell.

| Opción de `useradd` | Qué hace |
| --- | --- |
| `-m` | Crea el directorio personal y copia `/etc/skel` |
| `-d ruta` | Directorio personal distinto de `/home/nombre` |
| `-s shell` | Shell del usuario (`-s /bin/bash`) |
| `-u UID` | UID concreto |
| `-g grupo` | Grupo primario |
| `-G g1,g2` | Grupos secundarios |
| `-c "texto"` | Comentario (nombre completo) |
| `-e AAAA-MM-DD` | Fecha de caducidad de la cuenta |
| `-D` | Muestra los valores por defecto (están en `/etc/default/useradd`) |

```bash
sudo useradd -m -s /bin/bash -c "Juan Pérez" -G contables juan
sudo passwd juan
```

## Contraseñas y caducidad: `passwd` y `chage`

| Comando | Qué hace |
| --- | --- |
| `passwd` | Cambia tu propia contraseña |
| `sudo passwd usuario` | Pone o cambia la contraseña de otro usuario |
| `sudo passwd -l usuario` | Bloquea la cuenta (pone `!` delante del hash en `shadow`) |
| `sudo passwd -u usuario` | Desbloquea la cuenta |
| `sudo passwd -e usuario` | Obliga a cambiar la contraseña en el próximo inicio de sesión |
| `sudo chage -l usuario` | Muestra la caducidad de la contraseña y de la cuenta |
| `sudo chage -M 90 usuario` | La contraseña vale como máximo 90 días |
| `sudo chage -m 1 usuario` | Hay que esperar al menos 1 día entre cambios |
| `sudo chage -W 7 usuario` | Avisa 7 días antes de que caduque |
| `sudo chage -E 2027-06-30 usuario` | La cuenta caduca ese día |

## Modificar y borrar usuarios: `usermod`, `userdel`, `deluser`

| Comando | Qué hace |
| --- | --- |
| `sudo usermod -s /bin/bash juan` | Cambia el shell |
| `sudo usermod -g ventas juan` | Cambia el grupo primario |
| `sudo usermod -aG ventas,disk juan` | **Añade** grupos secundarios. Sin `-a`, `-G` **sustituye** todos los grupos secundarios por los indicados |
| `sudo usermod -d /home/nuevo -m juan` | Cambia el directorio personal y mueve su contenido |
| `sudo usermod -l juanito juan` | Cambia el nombre de usuario |
| `sudo usermod -L juan` / `-U` | Bloquea / desbloquea la cuenta |
| `sudo userdel juan` | Borra el usuario, pero deja su directorio personal |
| `sudo userdel -r juan` | Borra el usuario y su directorio personal |
| `chfn` / `chsh` | Cambian los datos personales / el shell del propio usuario |

## Grupos: `groupadd`, `groupmod`, `groupdel`, `gpasswd`

| Comando | Qué hace |
| --- | --- |
| `sudo groupadd contables` | Crea un grupo. Con `-g 1500` le da un GID concreto |
| `sudo groupmod -n contabilidad contables` | Cambia el nombre del grupo. Con `-g` cambia el GID |
| `sudo groupdel contables` | Borra el grupo. No se puede si es el grupo primario de algún usuario |
| `sudo gpasswd -a juan contables` | Añade a juan al grupo (también `sudo adduser juan contables`) |
| `sudo gpasswd -d juan contables` | Quita a juan del grupo (también `sudo deluser juan contables`) |
| `sudo gpasswd -A pepe contables` | Hace a pepe administrador del grupo: podrá añadir y quitar miembros sin `sudo` |
| `sudo gpasswd contables` | Pone una contraseña al grupo |

Los cambios de grupo no afectan a las sesiones ya abiertas: el usuario tiene que cerrar sesión y volver a entrar (o usar `newgrp`).

## Consultar y cambiar de identidad

| Comando | Qué hace |
| --- | --- |
| `whoami` | Muestra con qué usuario estás trabajando |
| `id [usuario]` | Muestra UID, grupo primario y grupos secundarios |
| `groups [usuario]` | Muestra los grupos del usuario |
| `who` / `w` | Muestra quién tiene una sesión abierta (`w` también qué está haciendo) |
| `last` | Muestra los últimos inicios de sesión |
| `su usuario` | Abre una sesión como otro usuario (pide **su** contraseña) sin cambiar de directorio ni cargar su entorno |
| `su - usuario` | Igual, pero como un inicio de sesión completo: va a su directorio personal y carga su entorno |
| `sudo comando` | Ejecuta el comando como root. Pide **tu** contraseña. Solo pueden usarlo los usuarios del grupo `sudo` (se configura en `/etc/sudoers`, que se edita con `visudo`) |
| `sudo -i` | Abre una sesión de root |
| `newgrp grupo` | Abre un shell en el que tu grupo primario es otro. Si no eres miembro, pide la contraseña del grupo. Se sale con `exit` |

## Actividades 8

1. Crea los usuarios `pepe` y `maria` con `adduser`. Crea a `juan` con `useradd` sin opciones.
2. Compara las líneas de los tres en `/etc/passwd` y `/etc/shadow`, y mira si tienen directorio en `/home`. ¿Qué le falta a `juan`?
3. Completa la cuenta de `juan` con `usermod` y `passwd`: shell `/bin/bash`, directorio personal `/home/juan` con el contenido de `/etc/skel` (créalo y cópialo tú) y contraseña. Pon como propietario del directorio a juan con `chown -R juan:juan /home/juan`.
4. Inicia sesión como cada usuario con `su - nombre` y comprueba con `pwd`, `whoami` e `id` que todo es correcto.
5. Crea el grupo `contables`. Añade a `juan` y a `pepe` como miembros secundarios. Comprueba los cambios en `/etc/group` y con `id`.
6. Haz a `pepe` administrador del grupo `contables`. Entra como `pepe` y añade a `maria` sin usar `sudo`. Después quítala. ¿Dónde se guarda que `pepe` es el administrador?
7. Ejecuta `sudo usermod -G contables maria` y después `id maria`. Repite con `sudo usermod -G sudo maria` (sin `-a`). ¿Sigue `maria` en `contables`? ¿Qué ha pasado?
8. Pon una contraseña al grupo `contables`. Entra como `maria` (que no es del grupo), crea un fichero y mira su grupo con `ls -l`. Ejecuta `newgrp contables`, crea otro fichero y compáralos. Usa `id` antes y después de `newgrp`.
9. Configura que la contraseña de `maria` caduque cada 60 días, con 5 días de aviso, y que su cuenta caduque el 30 de junio de 2027. Comprueba con `chage -l maria`.
10. Bloquea la cuenta de `juan` y comprueba en `/etc/shadow` el cambio. Intenta entrar con `su - juan`. Desbloquéala.
11. Entra como `pepe` e intenta ejecutar `sudo apt update`. ¿Qué pasa? Añádelo al grupo `sudo` con tu usuario y vuelve a probar (recuerda volver a iniciar sesión como `pepe`).
12. Borra a `juan` conservando su directorio personal. Mira con `ls -l /home` de quién son ahora sus ficheros. ¿Por qué aparece un número?
