# 6. Comodines y llaves

Los comodines permiten nombrar muchos ficheros a la vez por un patrón. Los sustituye **el shell** antes de ejecutar el comando: si escribes `rm *.tmp`, `rm` recibe ya la lista de ficheros que acaban en `.tmp`.

| Comodín | Significa | Ejemplo | Coincide con |
| --- | --- | --- | --- |
| `*` | Cualquier cadena, también vacía | `ls inf*` | `inf`, `informe.txt`, `infantil` |
| `?` | Un carácter cualquiera, exactamente uno | `ls tema?.pdf` | `tema1.pdf`, `temaA.pdf` |
| `[abc]` | Un carácter de los indicados | `ls aula[12]` | `aula1`, `aula2` |
| `[a-z]` | Un carácter del rango | `ls [0-9]*` | ficheros que empiezan por número |
| `[!abc]` | Un carácter que no sea de los indicados | `ls *[!0-9]` | ficheros que no acaban en número |

Los comodines no coinciden con los ficheros ocultos (los que empiezan por `.`) salvo que el patrón empiece por punto: `ls .b*`.

## Evitar que el shell interprete los símbolos

- Entre comillas simples `'...'` no se interpreta nada: `echo '*'` muestra un asterisco.
- Entre comillas dobles `"..."` no se interpretan los comodines, pero sí las variables: `echo "Soy $USER"`.
- La barra invertida `\` anula el símbolo siguiente: `echo \*`. Al final de línea sirve para seguir escribiendo el comando en la línea siguiente.

## Llaves

Las llaves `{}` generan varias palabras a partir de una parte fija y una lista. A diferencia de los comodines, no necesitan que los ficheros existan, así que sirven para crearlos:

```bash
echo factura{enero,febrero,marzo}     # facturaenero facturafebrero facturamarzo
mkdir -p cursos/{1SMX,2SMX}/{A,B}     # crea 4 directorios de una vez
touch tema{1..5}.md                    # tema1.md ... tema5.md
```

## Actividades 6

Crea un directorio `~/repaso/comodines`, entra en él y crea estos ficheros con un solo `touch` y llaves donde puedas: `a1 a2 a3 b1 b2 c10 c3 casa coche datos.txt datos.csv .oculto foto1.png foto2.png foto10.png`.

1. Lista los ficheros que empiezan por `c`.
2. Lista los que tienen exactamente dos caracteres.
3. Lista `a1` y `a3`, pero no `a2`, con un solo patrón.
4. Lista las fotos de un solo dígito.
5. Lista los ficheros que se llaman `datos` con cualquier extensión.
6. Lista los que **no** empiezan por `a` ni por `b`.
7. Ejecuta `echo *` y `ls *`. ¿Aparece `.oculto`? ¿Cómo lo listarías con un patrón?
8. Ejecuta `echo '*'`, `echo "*"`, `echo \*` y `echo *`. Explica cada resultado.
9. Con un solo comando, crea los directorios `clientes/{madrid,valencia,sevilla}/{2025,2026}`. Compruébalo con `tree` o `ls -R`.
10. Mueve con un solo comando todas las fotos a un directorio nuevo llamado `imagenes`.
