# 2. Directorios y rutas

En Linux todos los ficheros cuelgan de un único **directorio raíz**, que se escribe `/`. No hay letras de unidad como `C:` en Windows: los discos y los USB se montan como directorios dentro de ese árbol.

## Directorios especiales

| Nombre | Qué es | Cómo se escribe |
| --- | --- | --- |
| Raíz | El directorio del que cuelga todo | `/` |
| Personal (home) | El directorio de cada usuario, donde guarda sus cosas | `/home/usuario` o `~` |
| Actual | El directorio donde estás trabajando | `.` |
| Padre | El directorio que contiene al actual | `..` |

## Rutas absolutas y relativas

Una **ruta** es el camino hasta un fichero o directorio, con los nombres separados por `/`.

- **Absoluta:** empieza por `/` y parte siempre de la raíz. Vale igual estés donde estés: `/home/alumno/Documentos/notas.txt`.
- **Relativa:** no empieza por `/` y parte del directorio actual. Si estás en `/home/alumno`, la misma ruta es `Documentos/notas.txt`.

Con `..` subes un nivel. Si estás en `/home/alumno/Documentos`, la ruta `../Descargas` lleva a `/home/alumno/Descargas`.

## Comandos

| Comando | Para qué sirve | Ejemplo |
| --- | --- | --- |
| `pwd` | Muestra el directorio actual | `pwd` |
| `cd ruta` | Cambia de directorio | `cd /etc` |
| `cd` o `cd ~` | Vuelve a tu directorio personal | `cd` |
| `cd ..` | Sube al directorio padre | `cd ../..` (sube dos) |
| `cd -` | Vuelve al directorio en el que estabas antes | `cd -` |
| `ls` | Lista el contenido de un directorio | `ls /var/log` |
| `mkdir` | Crea un directorio. Con `-p` crea también los intermedios que falten | `mkdir -p proyecto/docs/2026` |
| `rmdir` | Borra un directorio, solo si está vacío | `rmdir docs` |
| `tree` | Dibuja el árbol de directorios (hay que instalarlo: `sudo apt install tree`) | `tree proyecto` |

## Opciones de `ls` más usadas

| Opción | Qué hace |
| --- | --- |
| `-l` | Listado largo: tipo, permisos, enlaces, propietario, grupo, tamaño, fecha y nombre |
| `-a` | Muestra también los ficheros ocultos (los que empiezan por `.`) |
| `-h` | Con `-l`, muestra los tamaños en K, M, G |
| `-F` | Añade `/` a los directorios y `*` a los ejecutables |
| `-t` | Ordena por fecha de modificación, los más nuevos primero |
| `-r` | Invierte el orden |
| `-R` | Lista también el contenido de los subdirectorios |
| `-i` | Muestra el número de inodo de cada fichero |
| `-d` | Muestra el directorio en sí, no su contenido (`ls -ld /tmp`) |

## Actividades 2

Trabaja en tu directorio personal. Vas a crear este árbol:

```text
~/repaso
├── empresa
│   ├── ventas
│   │   ├── 2025
│   │   └── 2026
│   └── compras
│       └── proveedores
└── personal
    ├── fotos
    └── facturas
```

1. Crea el árbol directorio a directorio, sin usar `mkdir -p` y sin cambiar de directorio: todas las órdenes desde `~`. Alterna rutas absolutas y relativas.
2. Borra el árbol con `rm -r ~/repaso` y créalo de nuevo con un solo comando `mkdir -p` (pista: puedes darle varias rutas).
3. Comprueba el resultado con `tree ~/repaso` o, si no lo tienes, con `ls -R ~/repaso`.
4. Desde `~`, entra en `repaso/empresa/ventas/2026` con un solo `cd`. Desde ahí, ve a `repaso/personal/facturas` con un solo `cd` y una ruta **relativa**. Después vuelve con una ruta **absoluta**.
5. Desde `ventas/2026`, llega a `compras/proveedores` en tres comandos `cd`. Después vuelve a tu directorio personal de tres formas distintas.
6. Sin moverte de `~`, borra el directorio `repaso/personal/fotos` con una ruta absoluta. Intenta borrar `repaso/empresa` con `rmdir`. ¿Qué pasa y por qué?
7. Escribe cuatro formas distintas de ir de `repaso/empresa/ventas` a `repaso/personal/facturas` (con uno o dos comandos `cd`).
8. Lista con `ls -la` tu directorio personal. ¿Qué ficheros ocultos tienes? ¿Qué son `.` y `..`?
