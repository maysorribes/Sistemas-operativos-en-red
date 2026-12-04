# Actividad final: la oficina de una empresa

Esta actividad junta todo el tema. Prepara un servidor para una pequeña empresa con dos departamentos. Entrega una memoria con cada comando, una captura del resultado y la respuesta a las preguntas.

**Situación:**

| Usuario | Departamento | Observaciones |
| --- | --- | --- |
| `ana` | Ventas | Jefa de ventas: administra el grupo `ventas` |
| `luis` | Ventas |  |
| `eva` | Administración |  |
| `raul` | Administración | Contrato temporal hasta el 30/06/2027 |
| `invitado` | Ninguno | Solo consulta documentos públicos. No puede abrir un terminal |

**Tareas:**

1. Crea los grupos `ventas` y `admin`.
2. Crea los cinco usuarios con su directorio personal, shell `/bin/bash` (salvo `invitado`), su nombre completo en el comentario y una contraseña. Haz que tengan que cambiarla la primera vez que entren.
3. Añade cada usuario a su grupo como grupo secundario. Haz a `ana` administradora de `ventas`.
4. Configura la cuenta de `raul` para que caduque el 30 de junio de 2027 y su contraseña cada 90 días.
5. Crea esta estructura con un solo comando `mkdir`:

   ```text
   /srv/empresa
   ├── ventas
   ├── admin
   └── publico
   ```
6. Configura los permisos:
   1. `ventas`: los de ventas leen, crean y modifican; nadie más entra. Los ficheros nuevos deben ser del grupo `ventas`, y nadie puede borrar los ficheros de un compañero.
   2. `admin`: igual, para el grupo `admin`.
   3. `publico`: todos los usuarios pueden leer; solo `ana` y `eva` pueden crear ficheros (pista: están en grupos distintos, así que necesitarás un grupo nuevo).
7. Como `luis`, crea `/srv/empresa/ventas/clientes.txt` con cinco clientes y sus ciudades (`nombre:ciudad`). Comprueba su grupo.
8. Con tuberías sobre `clientes.txt`: muestra los clientes ordenados alfabéticamente; muestra cuántos hay de cada ciudad; guarda solo las ciudades, sin repetir, en `ciudades.txt`.
9. En `publico`, crea un enlace simbólico `clientes_ventas` a `clientes.txt`. Como `invitado`, intenta leerlo. ¿Puede? ¿Por qué?
10. Prueba cada permiso del punto 6 con al menos un usuario que deba poder y otro que no. Guarda los mensajes de error en `/srv/empresa/pruebas_errores.txt` con `2>>`.
11. Muestra con un solo comando los usuarios con UID mayor o igual que 1000 y su shell.
12. `raul` se va de la empresa: borra su cuenta pero conserva sus ficheros, y haz que pasen a ser de `eva`.

**Preguntas:**

- ¿Por qué `invitado` no puede abrir un terminal? ¿Dónde se ve?
- ¿Qué permiso octal has puesto a cada directorio de `/srv/empresa`? Justifícalo.
- ¿Qué habría pasado en el punto 7 sin el SGID en el directorio `ventas`?
