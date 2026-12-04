# Actividad final: la oficina de una empresa

Esta actividad junta todo el tema. Vas a preparar un equipo para una pequeña empresa con dos departamentos. Entrega una memoria con cada comando, una captura del resultado y la respuesta a las preguntas.

| Usuario | Departamento |
| --- | --- |
| `ana` | Ventas |
| `luis` | Ventas |
| `eva` | Administración |
| `raul` | Administración |

**Tareas:**

1. Crea los grupos `ventas` y `admin`.
2. Crea los cuatro usuarios con `adduser` y añade cada uno a su grupo.
3. Crea esta estructura con un solo comando `mkdir`:

    ```text
    /srv/empresa
    ├── ventas
    ├── admin
    └── publico
    ```

4. Pon a `ventas` el grupo `ventas` y a `admin` el grupo `admin`. Configura los permisos para que cada departamento pueda leer y crear ficheros en su directorio y los demás no puedan entrar.
5. Haz que en `publico` todos puedan entrar y leer, pero solo el administrador (con `sudo`) pueda crear ficheros.
6. Como `luis`, crea en `/srv/empresa/ventas` el fichero `clientes.txt` con cinco clientes y su ciudad, uno por línea (`nombre:ciudad`).
7. Con tuberías sobre `clientes.txt`: muestra los clientes en orden alfabético; muestra cuántos clientes hay; guarda en `ciudades.txt` solo las ciudades, sin repetir.
8. Copia `clientes.txt` a `/srv/empresa/publico` y crea en tu directorio personal un enlace simbólico a esa copia.
9. Comprueba los permisos: entra como `eva` e intenta entrar en `ventas`; entra como `ana` e intenta leer `clientes.txt`. Guarda los mensajes de error en un fichero con `2>`.
10. `raul` se va de la empresa: borra su usuario y su directorio personal.

**Preguntas:**

- ¿Qué permisos en números has puesto a cada directorio de `/srv/empresa`? ¿Por qué?
- ¿En qué fichero puedes ver a qué grupos pertenece cada usuario?
- ¿Qué diferencia hay entre `usermod -G` y `usermod -aG`?
