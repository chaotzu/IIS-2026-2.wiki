# Archivos de texto en ANSI C

fopen, fprintf, fscanf, fgets y fclose: guardar y recuperar arreglos y estructuras dinámicas

Material de apoyo, continuación del documento «[Manejo de memoria dinámica en ANSI C](Manejo-de-memoria-dinamica-en-ANSI-C)». Allí los datos vivían en el montón y desaparecían al terminar el programa; aquí aprenderás a guardarlos en un archivo de texto y a recuperarlos en la siguiente ejecución, reconstruyendo las estructuras dinámicas tal como estaban. 

## Contenido

1. [De la memoria al disco](#1-de-la-memoria-al-disco)
2. [Herramientas previas: FILE \*, fopen y fclose](#2-herramientas-previas-file--fopen-y-fclose)
3. [Escribir texto: fprintf, fputs y fputc](#3-escribir-texto-fprintf-fputs-y-fputc)
4. [Leer texto: fscanf, fgets y fgetc](#4-leer-texto-fscanf-fgets-y-fgetc)
5. [El ciclo de vida de un archivo](#5-el-ciclo-de-vida-de-un-archivo)
6. [Guardar un arreglo dinámico](#6-guardar-un-arreglo-dinámico)
7. [Cargar un arreglo dinámico](#7-cargar-un-arreglo-dinámico)
8. [Cantidad desconocida: leer hasta el final](#8-cantidad-desconocida-leer-hasta-el-final)
9. [Líneas de cualquier longitud](#9-líneas-de-cualquier-longitud)
10. [Una estructura por línea](#10-una-estructura-por-línea)
11. [Colecciones: guardar y cargar una agenda](#11-colecciones-guardar-y-cargar-una-agenda)
12. [Guardar sin perder datos](#12-guardar-sin-perder-datos)
13. [Proyecto integrador: una agenda que recuerda](#13-proyecto-integrador-una-agenda-que-recuerda)
14. [Cómo encontrar errores con archivos](#14-cómo-encontrar-errores-con-archivos)
15. [Ejercicios](#15-ejercicios)
16. [Referencia rápida](#16-referencia-rápida)

## Cómo trabajar con este documento

Se da por sabido el contenido del documento anterior: `malloc`, `calloc`, `realloc`, `free`, punteros y estructuras dinámicas. Los listados son programas completos o funciones que se pueden compilar tal cual; cuando un listado depende de otros, su título lo dice. Todos se compilaron con las opciones de abajo y se ejecutaron con AddressSanitizer sin errores ni fugas, salvo los que están marcados como incorrectos a propósito.

Conviene escribirlos a mano al menos una vez. Los errores con archivos, igual que los de memoria, se entienden mejor cuando se provocan en un programa pequeño y controlado.

Todo el código respeta ANSI C (C89/C90). Además de lo que ya se vio en el documento anterior:

- Los comentarios se escriben con `/* ... */`; no se usa `//`, y las variables se declaran al inicio de cada bloque.
- No se usan `getline`, `fopen_s` ni `strdup`: no son ANSI C. Para leer líneas de cualquier longitud se escribe una función propia (sección 9).
- Para imprimir un `size_t` se convierte a `unsigned long` y se usa `%lu`, porque `%zu` no existe en C89.
- Ni los textos de los programas ni el contenido de los archivos llevan acentos. La codificación de un archivo de texto depende del sistema y es una fuente de errores aparte.

Para compilar y detectar de entrada los usos que ANSI C no permite:

```sh
gcc -ansi -pedantic -Wall -Wextra -g programa.c -o programa
```

Los recuadros de cita tienen siempre el mismo propósito: «Idea central» resume una idea que conviene retener, «Cuidado» avisa de un error frecuente y «Prueba esto» propone un experimento breve que se puede hacer en cinco minutos.

Los archivos que crean los programas aparecen en el **directorio de trabajo**, es decir, la carpeta desde la que se ejecuta el programa, que no siempre es la carpeta donde está el código fuente.

## 1. De la memoria al disco

Todo lo que se reserva con `malloc` existe solo mientras el programa corre. Al terminar, el sistema recupera ese espacio y los datos se pierden. Para que la información sobreviva entre una ejecución y otra tiene que salir de la memoria hacia un medio permanente: un **archivo**.

Un programa que «recuerda» sigue siempre el mismo ciclo, y todo este documento es una variación de él:

```text
  EJECUCION 1                                EJECUCION 2

  +-----------+   guardar    +-----------+   cargar    +-----------+
  |  MONTON   | -----------> | datos.txt | ----------> |  MONTON   |
  |   (RAM)   |              |  (disco)  |             |   (RAM)   |
  +-----------+              +-----------+             +-----------+
   se pierde al               permanece                 se reconstruye
   terminar                                             igual que antes
```

1. **Cargar** al empezar: abrir el archivo, leerlo, reservar memoria y reconstruir las estructuras.
2. **Trabajar** con los datos en memoria, que es rápido y no toca el archivo.
3. **Guardar** al terminar: recorrer las estructuras y escribirlas de nuevo en el archivo.

| Aspecto | Memoria dinámica | Archivo de texto |
|---|---|---|
| Cuándo existe | Desde `malloc` hasta `free` o el fin del programa | Hasta que alguien lo borra |
| Cómo se recorre | Por dirección, en cualquier orden | En este documento, de principio a fin |
| Cómo se ve un entero | Cuatro bytes en binario | Caracteres legibles: el 42 son dos caracteres |
| Errores típicos | Fugas, doble liberación, uso después de liberar | No cerrar, no verificar la apertura, mal formato |

> **Idea central.** Un archivo de texto no guarda estructuras: guarda **texto**. Guardar es convertir cada estructura en líneas de caracteres; cargar es leer esas líneas y volver a construir las estructuras con `malloc`. El formato que se elige es el contrato entre las dos operaciones.

## 2. Herramientas previas: FILE *, fopen y fclose

Las funciones de archivos están declaradas en `<stdio.h>`, la misma cabecera de `printf` y `scanf`. De hecho, `printf(...)` equivale a `fprintf(stdout, ...)`: todo lo que ya sabes de entrada y salida sirve, con un argumento más.

### FILE *

Es el tipo con que C representa un archivo abierto. Nunca se declara una variable `FILE` ni se reserva con `malloc`: `fopen` la crea y devuelve un puntero, y `fclose` la libera. Un `FILE *` se trata como cualquier otro recurso con dueño: se pide, se verifica, se usa y se devuelve.

### fopen y los modos de apertura

```c
FILE *fopen(const char *ruta, const char *modo);
```

`fopen` devuelve `NULL` si no pudo abrir el archivo, así que cada llamada va seguida de la comparación, igual que `malloc`. El segundo argumento indica para qué se abre:

| Modo | Qué permite | Si el archivo no existe | Si ya existe |
|---|---|---|---|
| `"r"` | Solo leer | Falla: devuelve `NULL` | Se lee desde el principio |
| `"w"` | Solo escribir | Lo crea | **Borra todo su contenido** |
| `"a"` | Escribir al final | Lo crea | Conserva lo que hay y agrega |

Existen también `"r+"`, `"w+"` y `"a+"` (leer y escribir) y la letra `b` para archivos binarios; este documento usa solo los tres de la tabla.

> **Cuidado.** El modo `"w"` destruye el archivo en el instante de abrirlo, antes de escribir nada. Si un programa abre con `"w"` para guardar y falla a la mitad, los datos anteriores ya no existen. La sección 12 muestra cómo evitarlo.

### fclose

```c
int fclose(FILE *f);
```

Cierra el archivo y devuelve 0 si salió bien. Antes de cerrar, vuelca al disco los datos que todavía estuvieran en memoria (el \*buffer\*, sección 5). Se cierra una sola vez y solo lo que `fopen` abrió.

### EOF, feof y ferror

`EOF` es una constante negativa (normalmente −1) que las funciones de lectura devuelven cuando ya no hay más datos. Dos funciones permiten consultar el estado del archivo:

- `feof(f)` es verdadera solo **después** de que una lectura intentó pasar del final. Por eso no sirve para decidir si seguir leyendo (sección 4).
- `ferror(f)` es verdadera si ocurrió un error de lectura o de escritura, como un disco lleno.

**Listado 2.1** Crear un archivo, escribir una línea y volver a leerla

```c
#include <stdio.h>

int main(void)
{
    FILE *f;
    char linea[100];

    f = fopen("saludo.txt", "w");           /* 1. abrir para escribir */
    if (f == NULL) {                        /* 2. verificar */
        printf("No se pudo crear el archivo\n");
        return 1;
    }
    fprintf(f, "Hola archivo\n");           /* 3. usar */
    fclose(f);                              /* 4. cerrar */
    f = NULL;

    f = fopen("saludo.txt", "r");           /* ahora para leer */
    if (f == NULL) {
        printf("No se pudo abrir el archivo\n");
        return 1;
    }
    if (fgets(linea, sizeof(linea), f) != NULL) {
        printf("Leido: %s", linea);
    }
    fclose(f);
    f = NULL;

    return 0;
}
```

**Salida esperada**

```text
Leido: Hola archivo
```

Además, queda en el directorio de trabajo un archivo `saludo.txt` cuyo contenido es la línea `Hola archivo`.

> **Prueba esto.** Borra `saludo.txt`, cambia el modo de la primera `fopen` de `"w"` a `"r"` y ejecuta de nuevo. ¿Qué mensaje aparece y por qué el programa no se cae?

## 3. Escribir texto: fprintf, fputs y fputc

Tres funciones cubren casi toda la escritura en archivos de texto:

| Función | Qué escribe | Ejemplo |
|---|---|---|
| `fprintf(f, formato, ...)` | Texto con formato, igual que `printf` | `fprintf(f, "%d;%s\n", edad, nombre);` |
| `fputs(cadena, f)` | Una cadena. **No** agrega salto de línea (a diferencia de `puts`) | `fputs("hola\n", f);` |
| `fputc(c, f)` | Un solo carácter | `fputc('\n', f);` |

Las conversiones de `fprintf` son las de `printf`: `%d` para `int`, `%ld` para `long`, `%lu` para `unsigned long` (por eso se convierte un `size_t` con un \*cast\*), `%f` o `%.2f` para `double`, `%c` para un carácter y `%s` para una cadena.

**Listado 3.1** Escribir una tabla de números en un archivo

```c
#include <stdio.h>

int main(void)
{
    FILE *f;
    int i;
    double mitad;

    f = fopen("tabla.txt", "w");
    if (f == NULL) return 1;

    fputs("n cuadrado mitad\n", f);        /* una cadena; el salto va en el texto */
    for (i = 1; i <= 5; i++) {
        mitad = i / 2.0;
        fprintf(f, "%d %d %.2f\n", i, i * i, mitad);
    }
    fputc('#', f);                          /* un solo caracter: marca de fin */
    fputc('\n', f);

    fclose(f);
    return 0;
}
```

**Contenido de tabla.txt**

```text
n cuadrado mitad
1 1 0.50
2 4 1.00
3 9 1.50
4 16 2.00
5 25 2.50
#
```

El contenido se puede comprobar abriendo el archivo con cualquier editor de texto, o desde la consola con `cat tabla.txt` (`type tabla.txt` en Windows).

> **Cuidado.** Pasar `NULL` a un `%s` hace que el programa se caiga, y también lo hace pasar un `FILE *` que vale `NULL` porque no se comprobó `fopen`. En ambos casos el error aparece en la línea del `fprintf`, lejos de la causa real.

> **Idea central.** Escribir en un archivo es igual que escribir en pantalla, con un argumento más: el `FILE *`. Los datos no viajan directo al disco: se acumulan en un buffer y se envían al cerrar el archivo.

## 4. Leer texto: fscanf, fgets y fgetc

| Función | Qué lee | Qué devuelve |
|---|---|---|
| `fscanf(f, formato, ...)` | Valores con formato, igual que `scanf` | Cuántos valores asignó, o `EOF` |
| `fgets(buf, n, f)` | Una línea, de hasta `n - 1` caracteres, incluido el `'\n'` | `buf`, o `NULL` al llegar al final |
| `fgetc(f)` | Un carácter | El carácter como `int`, o `EOF` |

### fscanf y su valor de retorno

`fscanf` devuelve cuántos valores logró asignar. Ese número es la única forma de saber si la lectura funcionó, y se compara siempre con la cantidad de conversiones que se esperaban. Con el formato `"%d %d"` hay tres resultados posibles:

| Devuelve | Significa |
|---|---|
| 2 | Se leyeron los dos enteros: todo bien |
| 0 o 1 | Se encontró algo que no encaja con el formato (texto donde se esperaba un número) |
| `EOF` | El archivo terminó antes de poder leer nada |

Hay una diferencia que sorprende: en `printf` un `double` se escribe con `%f`, pero en `fscanf` se lee con `%lf`. Con `%f` se estaría leyendo un `float`.

**Listado 4.1** Leer la tabla del Listado 3.1

```c
#include <stdio.h>

int main(void)
{
    FILE *f;
    int n;
    int cuad;
    double mitad;
    char encabezado[100];

    f = fopen("tabla.txt", "r");
    if (f == NULL) {
        printf("No existe tabla.txt\n");
        return 1;
    }

    fgets(encabezado, sizeof(encabezado), f);   /* saltar la primera linea */

    while (fscanf(f, "%d %d %lf", &n, &cuad, &mitad) == 3) {
        printf("n=%d cuadrado=%d mitad=%.2f\n", n, cuad, mitad);
    }

    fclose(f);
    return 0;
}
```

**Salida esperada**

```text
n=1 cuadrado=1 mitad=0.50
n=2 cuadrado=4 mitad=1.00
n=3 cuadrado=9 mitad=1.50
n=4 cuadrado=16 mitad=2.00
n=5 cuadrado=25 mitad=2.50
```

El ciclo termina solo cuando `fscanf` deja de devolver 3. Al llegar a la línea con el carácter `#` no puede convertirlo a número, devuelve 0 y la lectura se detiene sin consumir nada más.

> **Cuidado.** `fscanf(f, "%s", buf)` copia en `buf` todo lo que encuentre hasta el siguiente espacio, sin revisar el tamaño de `buf`. Es el mismo desborde de buffer del documento anterior. Si hay que leer una cadena con `fscanf`, se limita el ancho (`"%99s"` para un buffer de 100); para texto con espacios se usa `fgets`.

### fgets: una línea a la vez

`fgets` lee hasta el fin de línea o hasta `n - 1` caracteres, y siempre termina la cadena con `'\0'`. Si el salto de línea cupo en el buffer, **queda dentro de la cadena**, y casi siempre hay que quitarlo.

**Listado 4.2** Leer un archivo línea por línea con fgets

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    FILE *f;
    char linea[80];
    size_t largo;

    f = fopen("saludo.txt", "r");
    if (f == NULL) return 1;

    while (fgets(linea, sizeof(linea), f) != NULL) {
        largo = strlen(linea);
        if (largo > 0 && linea[largo - 1] == '\n') {
            linea[largo - 1] = '\0';            /* quitar el salto de linea */
        }
        printf("[%s]\n", linea);
    }

    fclose(f);
    return 0;
}
```

**Salida esperada**

```text
[Hola archivo]
```

Si una línea es más larga que el buffer, `fgets` la entrega partida en varias lecturas. La sección 9 resuelve ese caso con memoria dinámica.

### El error de while (!feof(f))

Parece natural leer «mientras no se llegue al final», pero `feof` solo se vuelve verdadera después de que una lectura ya falló por falta de datos:

**Listado 4.3** Patrón incorrecto (con el archivo nums.txt: 10, 20 y 30)

```c
while (!feof(f)) {                          /* INCORRECTO */
    fscanf(f, "%d", &valor);
    printf("%d\n", valor);                  /* la ultima linea sale dos veces */
}
```

Tras leer el 30, `feof` todavía es falsa porque nadie ha intentado leer más. El ciclo entra una vez más, `fscanf` falla y no modifica `valor`, y el programa imprime el 30 por segunda vez. El patrón correcto usa como condición el resultado de la propia lectura:

```c
while (fscanf(f, "%d", &valor) == 1) { ... }
while (fgets(linea, sizeof(linea), f) != NULL) { ... }
```

> **Idea central.** La condición de un ciclo de lectura es el resultado de la lectura misma, nunca `feof`. Después del ciclo, `feof` y `ferror` sirven para averiguar **por qué** terminó.

> **Prueba esto.** Crea `nums.txt` con los valores 10, 20 y 30, uno por línea. Ejecuta el Listado 4.3 y confirma que el 30 sale dos veces. Luego corrígelo con el patrón de arriba.

## 5. El ciclo de vida de un archivo

Un `FILE *` es un recurso con dueño, igual que un bloque del montón, y sigue las mismas cuatro etapas que ya conoces:

| Etapa | Memoria dinámica | Archivo |
|---|---|---|
| Pedir | `malloc`, `calloc` | `fopen` |
| Verificar | Comparar con `NULL` | Comparar con `NULL` |
| Usar | `p[i]`, `*p`, `p->campo` | `fprintf`, `fscanf`, `fgets`... |
| Devolver | `free` | `fclose` |

> **Idea central.** Todo `fopen` exitoso debe terminar en exactamente un `fclose`, en **todos** los caminos de la función, incluidos los de error. Cada `return` anticipado que deja un archivo abierto es una fuga.

Los tres errores clásicos de la memoria dinámica tienen su equivalente:

- **No cerrar** (fuga). El sistema limita cuántos archivos puede tener abiertos un programa a la vez; un programa de larga duración que olvida `fclose` acaba sin poder abrir ninguno.
- **No verificar fopen.** Escribir o leer con un `FILE *` nulo hace que el programa se caiga.
- **Usar o cerrar dos veces.** Después de `fclose(f)` el puntero ya no es válido, y cerrar el mismo archivo dos veces es un error.

> **Cuidado.** A diferencia de `free(NULL)`, que no hace nada, `fclose(NULL)` **no está permitido** en ANSI C. Asignar `f = NULL` después de cerrar ayuda a que un uso posterior falle de forma inmediata, pero hay que comprobar `f != NULL` antes de cada `fclose`.

### Dónde se pierden los datos: el buffer

Escribir en el disco es lento, así que la biblioteca acumula lo que se escribe en un bloque de memoria y lo envía de una vez. Ese bloque se vacía cuando se llena, cuando se llama a `fclose` o a `fflush(f)`, o cuando el programa termina con normalidad. Si el programa muere antes, lo que seguía en el buffer no llega nunca al archivo.

**Listado 5.1** Datos que se pierden por no llegar a fclose

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    FILE *f;

    f = fopen("datos.txt", "w");
    if (f == NULL) return 1;

    fprintf(f, "estos datos estan en el buffer\n");
    abort();                    /* el programa muere sin llegar a fclose */

    fclose(f);
    return 0;
}
```

> **Prueba esto.** Compila y ejecuta el Listado 5.1 (el programa termina con un aborto). Revisa `datos.txt` con `cat` o con un editor: está vacío. Mueve el `fclose(f)` antes del `abort()` y repite.

Lo mismo pasa con un programa que se cae por un error de memoria a mitad de un guardado. Por eso el guardado debe ser corto, y por eso la sección 12 escribe primero en un archivo provisional.

### Un fclose que también puede fallar

Como `fclose` es quien vuelca el último buffer, es el momento en que aparece un disco lleno. Al guardar datos, el resultado de `fclose` se comprueba igual que el de `fopen`. Al solo leer no hay nada que perder, y no suele comprobarse.

**Listado 5.2** Fuga de archivos abiertos (no se cierra ninguno)

```c
#include <stdio.h>

int main(void)
{
    FILE *f;
    int i;

    for (i = 1; i <= 100000; i++) {
        f = fopen("saludo.txt", "r");       /* nunca se cierra */
        if (f == NULL) {
            printf("fopen fallo en el intento %d\n", i);
            return 1;
        }
    }
    printf("Se abrieron 100000 archivos sin problema\n");
    return 0;
}
```

> **Prueba esto.** Ejecuta el Listado 5.2 después de haber creado `saludo.txt` con el Listado 2.1. Observa en qué intento falla `fopen`: cada sistema tiene un límite de archivos abiertos por programa. En Linux se consulta con `ulimit -n`.

## 6. Guardar un arreglo dinámico

En memoria, un arreglo dinámico son dos cosas: un bloque en el montón y un número `n` que dice cuántos elementos tiene. En el archivo hay que guardar las dos. La cantidad va **primero**, para que al cargar se sepa cuánto reservar antes de leer el primer dato:

```text
5          <- cantidad de elementos
100
200
300
400
500
```

La primera línea es `n` y cada línea siguiente es un elemento. Es un formato simple, legible a simple vista y fácil de editar para hacer pruebas.

**Listado 6.1** Guardar un arreglo de enteros

```c
/* Escribe un arreglo de n enteros: primero la cantidad y luego un
   valor por linea. Devuelve 1 si todo salio bien, 0 si hubo error. */
int guardar_arreglo(const char *ruta, const int *datos, size_t n)
{
    FILE *f;
    size_t i;

    f = fopen(ruta, "w");
    if (f == NULL) return 0;

    fprintf(f, "%lu\n", (unsigned long)n);
    for (i = 0; i < n; i++) {
        fprintf(f, "%d\n", datos[i]);
    }

    if (ferror(f)) {                /* alguna escritura fallo (disco lleno...) */
        fclose(f);
        return 0;
    }
    if (fclose(f) != 0) return 0;   /* fclose tambien puede fallar */
    return 1;
}
```

La función sigue los cuatro pasos de siempre: abrir, verificar, usar, cerrar. Devuelve 1 o 0 en lugar de imprimir mensajes, para que quien la llame decida qué hacer con el error. Antes de cerrar consulta `ferror`, y el propio `fclose` se verifica porque es quien vuelca el buffer.

> **Idea central.** Quien guarda decide el formato; quien carga debe respetarlo exactamente. Conviene escribir el formato en un comentario junto a las dos funciones, para que un cambio en una no deje desactualizada a la otra.

## 7. Cargar un arreglo dinámico

Cargar es más delicado que guardar. Al guardar, el programa controla lo que escribe; al cargar recibe lo que haya en el archivo, que pudo editarse a mano, quedar cortado por un fallo o venir de otro programa. Un cargador sólido **no confía en el archivo** y verifica cada lectura.

Además, hay tres situaciones muy distintas que no conviene mezclar en un simple «falló»:

| Resultado | Cuándo ocurre | Qué debe hacer el programa |
|---|---|---|
| `ARCH_OK` | El archivo existe y se leyó completo | Trabajar con los datos cargados |
| `ARCH_NO_EXISTE` | No se pudo abrir: es la primera ejecución | Empezar con datos vacíos; es lo normal |
| `ARCH_ERROR` | El archivo existe pero está dañado, o falta memoria | Avisar y **no sobrescribirlo** |

Distinguir los dos últimos importa: si un archivo dañado se tratara como «no existe», el programa empezaría vacío y, al guardar, destruiría datos que quizá se podían rescatar.

**Listado 7.1** Cargar un arreglo guardado con el Listado 6.1

```c
#define ARCH_OK 0
#define ARCH_NO_EXISTE 1
#define ARCH_ERROR 2

/* Lee un arreglo guardado con guardar_arreglo.
   Si todo sale bien, deja en *datos un bloque nuevo (hay que liberarlo
   con free) y en *n la cantidad de elementos, y devuelve ARCH_OK.
   Si algo falla, *datos queda en NULL y *n en 0. */
int cargar_arreglo(const char *ruta, int **datos, size_t *n)
{
    FILE *f;
    unsigned long cantidad;
    int *v;
    size_t i;

    *datos = NULL;
    *n = 0;

    f = fopen(ruta, "r");
    if (f == NULL) return ARCH_NO_EXISTE;

    if (fscanf(f, "%lu", &cantidad) != 1) {     /* cabecera ilegible */
        fclose(f);
        return ARCH_ERROR;
    }
    if (cantidad == 0) {                        /* arreglo vacio: es valido */
        fclose(f);
        return ARCH_OK;
    }

    v = calloc(cantidad, sizeof(int));          /* calloc detecta desbordes */
    if (v == NULL) {
        fclose(f);
        return ARCH_ERROR;
    }

    for (i = 0; i < cantidad; i++) {
        if (fscanf(f, "%d", &v[i]) != 1) {      /* faltan datos o hay basura */
            free(v);
            fclose(f);
            return ARCH_ERROR;
        }
    }

    fclose(f);
    *datos = v;
    *n = cantidad;
    return ARCH_OK;
}
```

### Los argumentos de salida: int **datos

La función tiene que entregar tres cosas: el bloque, la cantidad y el estado. Como `return` solo lleva una, el estado va en el `return` y las otras dos salen por punteros. `int **datos` es la dirección de un `int *` de quien llamó; al escribir `*datos = v` se modifica ese puntero, y quien llamó recibe el bloque.

```text
        main                         cargar_arreglo
  +-------------+                   +--------------+
  | int *datos  | <-----------------| int **datos  |
  +-------------+                   +--------------+
        |
        +----> +-----+-----+-----+
               | 100 | 200 | 300 |   bloque en el monton
               +-----+-----+-----+
```

Lo primero que hace la función es dejar `*datos` en `NULL` y `*n` en 0. Así, cualquiera que sea el camino de salida, quien llamó recibe valores coherentes y no un puntero con basura.

### Qué verifica el cargador

- Que la cabecera exista y sea un número (`fscanf` devuelve 1).
- Que una cantidad 0 se trate como un arreglo vacío válido, sin llamar a `calloc(0, ...)`.
- Que la reserva se haga con `calloc(cantidad, sizeof(int))`, que detecta si la multiplicación se desborda y devuelve `NULL`, como se vio en el documento anterior.
- Que cada `fscanf` de un dato devuelva 1. Si faltan datos o hay texto, se libera el bloque (`free(v)`), se cierra el archivo y se devuelve el error: nunca se entrega un arreglo a medias.

> **Cuidado.** El cargador confía en la cantidad de la cabecera para reservar. Un archivo con una cantidad enorme pero pocos datos haría reservar mucha memoria antes de descubrir que el archivo está incompleto. En un programa real conviene fijar un máximo razonable y rechazar cantidades mayores.

**Listado 7.2** Programa que guarda y recupera, y agrega un valor en cada ejecución (usa los Listados 6.1 y 7.1)

```c
#include <stdio.h>
#include <stdlib.h>

/* ... aqui van los listados 6.1 y 7.1 ... */

int main(void)
{
    int *datos;
    size_t n;
    size_t i;
    int *tmp;
    int estado;

    estado = cargar_arreglo("numeros.txt", &datos, &n);

    if (estado == ARCH_ERROR) {
        printf("El archivo numeros.txt esta danado\n");
        return 1;
    }

    if (estado == ARCH_NO_EXISTE) {
        printf("Primera ejecucion: se crean los datos\n");
        n = 5;
        datos = malloc(n * sizeof(int));
        if (datos == NULL) return 1;
        for (i = 0; i < n; i++) {
            datos[i] = (int)((i + 1) * 100);
        }
    } else {
        printf("Se recuperaron %lu valores:", (unsigned long)n);
        for (i = 0; i < n; i++) {
            printf(" %d", datos[i]);
        }
        printf("\n");
    }

    /* en cada ejecucion se agrega un valor mas al final */
    tmp = realloc(datos, (n + 1) * sizeof(int));
    if (tmp == NULL) {
        free(datos);
        return 1;
    }
    datos = tmp;
    datos[n] = (int)(n + 1) * 100;
    n++;

    if (!guardar_arreglo("numeros.txt", datos, n)) {
        printf("No se pudo guardar\n");
        free(datos);
        return 1;
    }

    printf("Guardados %lu valores\n", (unsigned long)n);
    free(datos);
    return 0;
}
```

**Salida esperada (tres ejecuciones seguidas)**

```text
Primera ejecucion: se crean los datos
Guardados 6 valores

Se recuperaron 6 valores: 100 200 300 400 500 600
Guardados 7 valores

Se recuperaron 7 valores: 100 200 300 400 500 600 700
Guardados 8 valores
```

Este es el ciclo completo de la sección 1: cada ejecución carga lo que dejó la anterior, lo modifica en memoria con `realloc` y lo vuelve a guardar.

> **Prueba esto.** Ejecuta el programa tres veces. Luego edita `numeros.txt`: cambia la primera línea por una cantidad mayor que el número de valores que hay y ejecuta otra vez. El programa debe avisar que el archivo está dañado y no tocarlo. Repite borrando el archivo: debe volver a la primera ejecución.

## 8. Cantidad desconocida: leer hasta el final

Hay otra forma de organizar el archivo: sin cabecera, un valor por línea, y leer hasta que se acaben. Es la versión en archivo de lo que hacía el vector del documento anterior, que crece con `realloc` a medida que llegan datos.

|   | Con cantidad al principio | Hasta el final del archivo |
|---|---|---|
| Primera línea | La cantidad `n` | No hay: solo datos |
| Al cargar | Una reserva exacta con `calloc` | El arreglo crece con `realloc` |
| Editar a mano | Agregar o quitar una línea obliga a corregir `n` | Basta con agregar o quitar líneas |
| Archivo cortado | Se detecta: faltan datos | No se detecta: parece válido |
| Conviene para | Datos donde importa la integridad | Listas simples y archivos que se editan a mano |

El Listado 8.1 repite el vector del documento anterior para que sea compilable por sí solo, y agrega dos funciones nuevas: `vector_cargar` y `vector_guardar`.

**Listado 8.1** Vector con carga y guardado en archivo

```c
#include <stdio.h>
#include <stdlib.h>

#define CAPACIDAD_INICIAL 4
#define ARCH_OK 0
#define ARCH_NO_EXISTE 1
#define ARCH_ERROR 2

typedef struct {
    int *datos;
    size_t tamano;
    size_t capacidad;
} Vector;

Vector *vector_crear(void)
{
    Vector *v;

    v = malloc(sizeof(Vector));
    if (v == NULL) return NULL;
    v->datos = malloc(CAPACIDAD_INICIAL * sizeof(int));
    if (v->datos == NULL) {
        free(v);
        return NULL;
    }
    v->tamano = 0;
    v->capacidad = CAPACIDAD_INICIAL;
    return v;
}

int vector_agregar(Vector *v, int valor)
{
    int *tmp;
    size_t nueva;

    if (v->tamano == v->capacidad) {
        nueva = v->capacidad * 2;
        tmp = realloc(v->datos, nueva * sizeof(int));
        if (tmp == NULL) return 0;
        v->datos = tmp;
        v->capacidad = nueva;
    }
    v->datos[v->tamano] = valor;
    v->tamano++;
    return 1;
}

void vector_destruir(Vector *v)
{
    if (v == NULL) return;
    free(v->datos);
    free(v);
}

/* Lee enteros hasta el fin del archivo. Si todo sale bien, deja un
   Vector nuevo en *resultado (liberarlo con vector_destruir) y devuelve
   ARCH_OK. Devuelve ARCH_NO_EXISTE si no se pudo abrir el archivo, y
   ARCH_ERROR si hay algo que no es un entero o falta memoria. */
int vector_cargar(const char *ruta, Vector **resultado)
{
    FILE *f;
    Vector *v;
    int valor;
    int leidos;

    *resultado = NULL;

    f = fopen(ruta, "r");
    if (f == NULL) return ARCH_NO_EXISTE;

    v = vector_crear();
    if (v == NULL) {
        fclose(f);
        return ARCH_ERROR;
    }

    while ((leidos = fscanf(f, "%d", &valor)) == 1) {
        if (!vector_agregar(v, valor)) {
            vector_destruir(v);
            fclose(f);
            return ARCH_ERROR;
        }
    }
    fclose(f);

    if (leidos != EOF) {            /* se detuvo ante basura, no al final */
        vector_destruir(v);
        return ARCH_ERROR;
    }
    *resultado = v;
    return ARCH_OK;
}

/* Escribe un valor por linea. Devuelve 1 si salio bien, 0 si no. */
int vector_guardar(const Vector *v, const char *ruta)
{
    FILE *f;
    size_t i;

    f = fopen(ruta, "w");
    if (f == NULL) return 0;
    for (i = 0; i < v->tamano; i++) {
        fprintf(f, "%d\n", v->datos[i]);
    }
    if (ferror(f)) {
        fclose(f);
        return 0;
    }
    return fclose(f) == 0;
}
```

El ciclo de lectura termina por dos motivos muy distintos: se acabó el archivo (`fscanf` devolvió `EOF`) o se encontró algo que no es un entero (`fscanf` devolvió 0). Solo se distinguen mirando el valor de la última lectura, que por eso se guarda en la variable `leidos`. Si no fuera `EOF`, el archivo tiene basura y se rechaza completo.

> **Cuidado.** Si `vector_agregar` falla a mitad de la carga, el vector se destruye antes de devolver el error. Quien llama nunca recibe un vector a medias, y tampoco queda memoria reservada sin dueño.

**Listado 8.2** Programa que acumula tres valores en cada ejecución (usa el Listado 8.1)

```c
int main(void)
{
    Vector *v;
    size_t i;
    int estado;

    estado = vector_cargar("serie.txt", &v);

    if (estado == ARCH_ERROR) {
        printf("serie.txt esta danado: no se modifica\n");
        return 1;
    }
    if (estado == ARCH_NO_EXISTE) {
        printf("Primera ejecucion: vector vacio\n");
        v = vector_crear();
        if (v == NULL) return 1;
    }

    printf("Antes: %lu valores\n", (unsigned long)v->tamano);

    for (i = 0; i < 3; i++) {                   /* 3 valores nuevos por corrida */
        if (!vector_agregar(v, (int)(v->tamano * v->tamano))) {
            vector_destruir(v);
            return 1;
        }
    }

    if (!vector_guardar(v, "serie.txt")) {
        printf("No se pudo guardar\n");
        vector_destruir(v);
        return 1;
    }

    printf("Despues: %lu valores\n", (unsigned long)v->tamano);
    vector_destruir(v);
    return 0;
}
```

**Salida esperada (tres ejecuciones seguidas)**

```text
Primera ejecucion: vector vacio
Antes: 0 valores
Despues: 3 valores

Antes: 3 valores
Despues: 6 valores

Antes: 6 valores
Despues: 9 valores
```

**Contenido de serie.txt al final**

```text
0
1
4
9
16
25
36
49
64
```

> **Prueba esto.** Después de las tres ejecuciones, abre `serie.txt` y agrega una `x` al final de cualquier línea. Ejecuta de nuevo: el programa debe rechazar el archivo sin modificarlo. Luego vacía el archivo por completo y ejecuta otra vez. ¿Qué pasa y por qué es el comportamiento esperado de este formato?

## 9. Líneas de cualquier longitud

Para arreglos de números basta con `fscanf`. Para texto con espacios, como un nombre o una dirección, hay que leer líneas, y `fgets` con un buffer fijo reintroduce el límite que la memoria dinámica quería eliminar: con `char linea[100]`, una línea de 300 caracteres llega partida en tres lecturas.

La solución es la misma de la sección 8 del documento anterior: un bloque que crece con `realloc`. La función `leer_linea` lee carácter por carácter con `fgetc` y duplica la capacidad cuando se llena.

**Listado 9.1** Leer una línea completa en memoria dinámica (necesita stdio.h y stdlib.h)

```c
/* Lee una linea completa, de cualquier longitud. Devuelve una cadena en
   memoria dinamica, sin el salto de linea, o NULL si ya no hay mas
   lineas (o si no hay memoria). Quien la reciba debe liberarla. */
char *leer_linea(FILE *f)
{
    char *linea = NULL;
    char *tmp;
    size_t largo = 0;
    size_t capacidad = 0;
    size_t nueva;
    int c;                          /* int, no char: EOF no cabe en un char */

    while ((c = fgetc(f)) != EOF && c != '\n') {
        if (largo + 1 >= capacidad) {       /* falta lugar para c y el '\0' */
            nueva = (capacidad == 0) ? 16 : capacidad * 2;
            tmp = realloc(linea, nueva);
            if (tmp == NULL) {
                free(linea);
                return NULL;
            }
            linea = tmp;
            capacidad = nueva;
        }
        linea[largo] = (char)c;
        largo++;
    }

    if (linea == NULL) {
        if (c == EOF) return NULL;          /* no habia nada que leer */
        linea = malloc(1);                  /* linea vacia: cadena vacia */
        if (linea == NULL) return NULL;
    }

    if (largo > 0 && linea[largo - 1] == '\r') {
        largo--;                            /* archivos creados en Windows */
    }
    linea[largo] = '\0';
    return linea;
}
```

### Cómo funciona

- La variable `c` es un `int`, no un `char`: `EOF` es un valor negativo que no cabe en un `char` sin confundirse con un carácter válido.
- La condición `largo + 1 >= capacidad` reserva lugar para el carácter nuevo **y** para el `'\0'` final. Es el mismo `+ 1` de `strlen(s) + 1`.
- Una línea vacía devuelve una cadena vacía (`""`), no `NULL`. Hay que liberarla igual.
- Si la línea termina en `'\r'`, se descarta. Los archivos creados en Windows terminan sus líneas con `\r\n`, y sin esta línea el `\r` quedaría pegado al final de cada dato.
- Una última línea sin salto de línea se devuelve normalmente.

### Las tres salidas de leer_linea

| Devuelve | Significa |
|---|---|
| Una cadena con texto | Se leyó una línea |
| Una cadena vacía | Se leyó una línea en blanco (también se libera) |
| `NULL` | Se acabó el archivo, **o** falló la memoria |

> **Cuidado.** `NULL` significa dos cosas distintas. Después del ciclo de lectura hay que consultar `feof(f)`: si es verdadera, fue el fin del archivo; si no, falló la memoria o la lectura. Si se ignora, una falta de memoria a mitad de la carga parece «el archivo terminó», la colección queda incompleta y, al guardar de nuevo, los datos que faltaban se pierden para siempre.

> **Idea central.** `leer_linea` es a `fgets` lo que `malloc` es al arreglo de tamaño fijo: la longitud la decide el dato, no el programador. Como recibe un `FILE *`, también sirve para leer del teclado con `leer_linea(stdin)`.

> **Prueba esto.** Escribe un programa que use `leer_linea` para mostrar cada línea de un archivo precedida de su longitud. Pruébalo con un archivo que tenga una línea vacía, otra de 500 caracteres y una última que no termine en salto de línea.

## 10. Una estructura por línea

Para guardar estructuras hay que diseñar un formato. Estas reglas evitan casi todos los problemas:

- **Un registro por línea.** `leer_linea` lo recupera completo y cada línea se valida por separado.
- **Un separador** entre campos que no aparezca en los datos. Aquí se usa el punto y coma.
- **El campo de longitud variable, al final.** Así puede contener cualquier carácter menos el salto de línea, incluso el propio separador.
- **Validar al leer.** Un archivo es una entrada externa: cada línea se comprueba antes de convertirse en una estructura.

Con la estructura `Persona` del documento anterior (un nombre dinámico y una edad), cada persona ocupa una línea:

```text
   Persona en el monton                Linea en el archivo

   +--------------------+   guardar
   | edad   = 19        | ------------>   19;Rosa Elena
   | nombre ---+        |
   +-----------|--------+   cargar
               v          <------------
         "Rosa Elena"
```

| Formato | Qué pasa con el nombre «Lopez; Ana» |
|---|---|
| `nombre;edad` | Ambiguo: hay dos puntos y coma y no se sabe cuál separa la edad |
| `edad;nombre` | Correcto: el primer `;` siempre es el separador y el resto es el nombre |

**Listado 10.1** Persona con nombre dinámico (del documento anterior; necesita string.h)

```c
typedef struct {
    char *nombre;
    int edad;
} Persona;

/* Copia una cadena en memoria nueva (strdup no es ANSI C). */
static char *copiar_cadena(const char *s)
{
    char *copia;

    copia = malloc(strlen(s) + 1);
    if (copia == NULL) return NULL;
    strcpy(copia, s);
    return copia;
}

Persona *persona_crear(const char *nombre, int edad)
{
    Persona *p;

    p = malloc(sizeof(Persona));
    if (p == NULL) return NULL;
    p->nombre = copiar_cadena(nombre);
    if (p->nombre == NULL) {
        free(p);
        return NULL;
    }
    p->edad = edad;
    return p;
}

void persona_destruir(Persona *p)
{
    if (p == NULL) return;
    free(p->nombre);
    free(p);
}
```

**Listado 10.2** Escribir una persona y reconstruirla desde una línea (usa el Listado 10.1)

```c
/* Escribe una persona como una linea "edad;nombre".
   Devuelve 1 si se escribio bien y 0 si no. */
int persona_escribir(const Persona *p, FILE *f)
{
    return fprintf(f, "%d;%s\n", p->edad, p->nombre) > 0;
}

/* Construye una persona a partir de una linea "edad;nombre".
   Devuelve NULL si la linea no tiene ese formato o no hay memoria. */
Persona *persona_desde_linea(const char *linea)
{
    char *fin;
    long edad;

    edad = strtol(linea, &fin, 10);
    if (fin == linea || *fin != ';') return NULL;   /* sin numero o sin ';' */
    if (edad < 0 || edad > 150) return NULL;        /* valor absurdo */
    if (fin[1] == '\0') return NULL;                /* nombre vacio */
    return persona_crear(fin + 1, (int)edad);
}
```

### strtol en lugar de atoi

`atoi` devuelve 0 tanto para el texto `"0"` como para `"abc"`: no permite detectar un error. `strtol` recibe un segundo argumento, `fin`, donde deja la dirección del primer carácter que no pudo convertir. Con eso se comprueba el formato sin esfuerzo:

```text
   linea --> 1  9  ;  R  o  s  a     E  l  e  n  a  \0
             ^     ^
             |     fin  (queda apuntando al ";")
             linea
```

- Si `fin == linea`, no se convirtió ningún dígito: la línea no empieza con un número.
- Si `*fin` no es `';'`, después del número viene algo inesperado.
- Si todo está bien, `fin + 1` es el inicio del nombre, y `persona_crear` hace su propia copia.

Además, `persona_desde_linea` rechaza edades fuera de rango y nombres vacíos. Un número tan grande que no cabe en un `long` produce un valor enorme que ese mismo rango descarta.

> **Cuidado.** El nombre no puede contener un salto de línea, porque rompería el formato de una línea por registro. En la agenda de la sección 13 no puede ocurrir, ya que los nombres llegan de `leer_linea`. Si vinieran de otra fuente, habría que validarlos antes de guardar.

## 11. Colecciones: guardar y cargar una agenda

Con una línea por persona, guardar una colección es un ciclo que recorre y escribe, y cargarla es un ciclo que lee líneas y agrega. La colección es la **agenda**: un arreglo dinámico de punteros a `Persona` (la opción B del documento anterior) que crece con `realloc`.

Empieza con `items = NULL` y capacidad 0. Como `realloc(NULL, n)` equivale a `malloc(n)`, no hace falta una reserva inicial aparte: la primera inserción crea el bloque.

```text
  Agenda              items (arreglo de punteros)        Personas
  +--------------+    +--------------+
  | items -------+--->| [0] ---------+--------------->  19 | "Rosa Elena"
  | cantidad = 2 |    | [1] ---------+--------------->  33 | "Luis Perez"
  | capacidad = 4|    | [2]  (libre) |
  +--------------+    | [3]  (libre) |
                      +--------------+
```

**Listado 11.1** Agenda: un arreglo de punteros que crece (usa el Listado 10.1)

```c
typedef struct {
    Persona **items;        /* arreglo dinamico de punteros a Persona */
    size_t cantidad;
    size_t capacidad;
} Agenda;

Agenda *agenda_crear(void)
{
    Agenda *a;

    a = malloc(sizeof(Agenda));
    if (a == NULL) return NULL;
    a->items = NULL;        /* todavia sin bloque: realloc(NULL, n) lo crea */
    a->cantidad = 0;
    a->capacidad = 0;
    return a;
}

/* Agrega p al final. Si devuelve 1, la agenda es la duena de p.
   Si devuelve 0 (no hubo memoria), p sigue siendo de quien llamo. */
int agenda_agregar(Agenda *a, Persona *p)
{
    Persona **tmp;
    size_t nueva;

    if (a->cantidad == a->capacidad) {
        nueva = (a->capacidad == 0) ? 4 : a->capacidad * 2;
        tmp = realloc(a->items, nueva * sizeof(Persona *));
        if (tmp == NULL) return 0;
        a->items = tmp;
        a->capacidad = nueva;
    }
    a->items[a->cantidad] = p;
    a->cantidad++;
    return 1;
}

/* Destruye la persona en la posicion i y cierra el hueco. */
void agenda_quitar(Agenda *a, size_t i)
{
    persona_destruir(a->items[i]);
    while (i + 1 < a->cantidad) {
        a->items[i] = a->items[i + 1];
        i++;
    }
    a->cantidad--;
}

void agenda_destruir(Agenda *a)
{
    size_t i;

    if (a == NULL) return;
    for (i = 0; i < a->cantidad; i++) {
        persona_destruir(a->items[i]);
    }
    free(a->items);
    free(a);
}
```

La agenda destruye de adentro hacia afuera: primero cada `Persona` (que libera su nombre y luego a sí misma), después el arreglo `items` y por último la propia `Agenda`. Son cuatro niveles de bloques y cada uno se libera después de los que contiene.

> **Idea central.** `agenda_agregar` deja claro quién es dueño de qué: si devuelve 1, la agenda se hizo cargo de la persona; si devuelve 0, la persona sigue siendo de quien la creó y es quien debe destruirla. Esa regla va escrita en el comentario de la función.

**Listado 11.2** Escribir y cargar la agenda (usa los Listados 9.1, 10.2 y 11.1, y las constantes ARCH\_\* del 7.1)

```c
/* Escribe todos los contactos, uno por linea. Devuelve 1 si salio bien. */
int agenda_escribir(const Agenda *a, FILE *f)
{
    size_t i;

    for (i = 0; i < a->cantidad; i++) {
        if (!persona_escribir(a->items[i], f)) return 0;
    }
    return !ferror(f);
}

/* Lee una agenda guardada. Si todo sale bien, deja la agenda nueva en
   *resultado y devuelve ARCH_OK. Si el archivo no existe devuelve
   ARCH_NO_EXISTE. Ante cualquier otro problema devuelve ARCH_ERROR y no
   deja nada reservado. */
int agenda_cargar(const char *ruta, Agenda **resultado)
{
    FILE *f;
    Agenda *a;
    Persona *p;
    char *linea;
    unsigned long numero = 0;
    int ok = 1;

    *resultado = NULL;

    f = fopen(ruta, "r");
    if (f == NULL) return ARCH_NO_EXISTE;

    a = agenda_crear();
    if (a == NULL) {
        fclose(f);
        return ARCH_ERROR;
    }

    while (ok && (linea = leer_linea(f)) != NULL) {
        numero++;
        if (linea[0] != '\0') {                 /* se ignoran lineas vacias */
            p = persona_desde_linea(linea);
            if (p == NULL) {
                fprintf(stderr, "Linea %lu invalida: %s\n", numero, linea);
                ok = 0;
            } else if (!agenda_agregar(a, p)) {
                persona_destruir(p);            /* la agenda no lo recibio */
                ok = 0;
            }
        }
        free(linea);                            /* la persona tiene su copia */
    }

    if (ok && !feof(f)) ok = 0;     /* leer_linea fallo antes del final */
    fclose(f);

    if (!ok) {
        agenda_destruir(a);
        return ARCH_ERROR;
    }
    *resultado = a;
    return ARCH_OK;
}
```

### Todo o nada

`agenda_cargar` construye la agenda a medida que lee. Si una línea es inválida, o falta memoria en cualquier punto, destruye lo que ya había construido y devuelve `ARCH_ERROR`. Quien llama recibe una agenda completa o nada, nunca algo a medias. La línea inválida se informa por `stderr`, con su número, para poder corregirla en el archivo.

- `free(linea)` se ejecuta en cada vuelta del ciclo: `leer_linea` reserva un bloque por línea, y `persona_desde_linea` ya copió lo que necesitaba.
- Si `agenda_agregar` falla, se llama a `persona_destruir(p)`, porque la agenda no recibió esa persona.
- Las líneas en blanco se ignoran, pero se cuentan, para que los números de línea de los avisos coincidan con los del editor.
- La comprobación `!feof(f)` detecta que `leer_linea` devolvió `NULL` por falta de memoria y no por haber llegado al final (sección 9).

> **Cuidado.** Olvidar el `free(linea)` produce una fuga proporcional al tamaño del archivo: con diez mil contactos, diez mil bloques perdidos. AddressSanitizer o Valgrind lo muestran de inmediato.

> **Prueba esto.** Cambia `agenda_cargar` para que, en lugar de abortar ante una línea inválida, la ignore y cuente cuántas descartó. Piensa qué ventajas y qué riesgos tiene. ¿Qué pasaría con las líneas descartadas la próxima vez que se guarde?

## 12. Guardar sin perder datos

Una versión ingenua de guardar abriría `agenda.txt` con `"w"` y escribiría directamente. Pero `"w"` borra el archivo en el momento de abrirlo. Si el programa se cae, o se va la luz, entre el `fopen` y el `fclose`, el archivo queda vacío o incompleto y la versión buena ya no existe.

La solución es escribir primero en un archivo provisional y reemplazar el original solo cuando el provisional se escribió completo y sin errores:

```text
  1. escribir   agenda.txt.tmp     (el original sigue intacto)
  2. fclose     y comprobar que no hubo error
  3. remove     agenda.txt
  4. rename     agenda.txt.tmp  ->  agenda.txt
```

**Listado 12.1** Guardar con archivo provisional (usa agenda_escribir del Listado 11.2; necesita string.h)

```c
/* Guarda la agenda sin arriesgar la version anterior: escribe primero
   en "<ruta>.tmp" y solo si todo salio bien lo pone en lugar del original. */
int agenda_guardar(const Agenda *a, const char *ruta)
{
    char *ruta_tmp;
    FILE *f;

    ruta_tmp = malloc(strlen(ruta) + 5);            /* ".tmp" y el '\0' */
    if (ruta_tmp == NULL) return 0;
    strcpy(ruta_tmp, ruta);
    strcat(ruta_tmp, ".tmp");

    f = fopen(ruta_tmp, "w");
    if (f == NULL) {
        free(ruta_tmp);
        return 0;
    }

    if (!agenda_escribir(a, f)) {
        fclose(f);
        remove(ruta_tmp);                           /* descartar el borrador */
        free(ruta_tmp);
        return 0;
    }
    if (fclose(f) != 0) {
        remove(ruta_tmp);
        free(ruta_tmp);
        return 0;
    }

    remove(ruta);                   /* ANSI C no garantiza que rename pise */
    if (rename(ruta_tmp, ruta) != 0) {
        free(ruta_tmp);             /* el borrador queda como respaldo */
        return 0;
    }

    free(ruta_tmp);
    return 1;
}
```

El tamaño `strlen(ruta) + 5` reserva lugar para la ruta, los cuatro caracteres de `".tmp"` y el `'\0'`. Cada camino de error devuelve lo que ya se había pedido hasta ese punto: el archivo abierto, el borrador en disco y la memoria de `ruta_tmp`. Es la misma disciplina de deshacer lo ya reservado que en `crear_grupo`.

| Si el programa se interrumpe... | Resultado |
|---|---|
| Durante los pasos 1 o 2 | El original está intacto; solo sobra un `.tmp` incompleto |
| Entre los pasos 3 y 4 | El original ya no está, pero el `.tmp` está completo y se puede renombrar a mano |
| Después del paso 4 | El guardado terminó |

> **Cuidado.** En ANSI C, `rename` sobre un nombre que ya existe tiene un resultado definido por cada implementación: en Windows falla, en Linux y macOS reemplaza el archivo. Por eso se llama a `remove` antes, y por eso queda una ventana mínima entre los pasos 3 y 4. En un programa solo para sistemas POSIX, `rename` sin `remove` es atómico y esa ventana desaparece.

> **Idea central.** Se guarda primero en un lugar provisional y solo cuando está completo se reemplaza el original: los datos buenos nunca se borran antes de tener los nuevos.

## 13. Proyecto integrador: una agenda que recuerda

Este programa reúne casi todo lo anterior. Al iniciar carga `agenda.txt`; durante la sesión trabaja con la agenda en memoria; al salir la guarda. Usa `leer_linea` tanto para el archivo como para el teclado, una agenda que crece con `realloc`, nombres de longitud variable y el guardado con archivo provisional.

El programa se arma uniendo los listados anteriores en un solo archivo, en este orden:

| Orden | Contenido | Listado |
|---|---|---|
| 1 | Cabecera: `#include`, `ARCHIVO` y las constantes `ARCH_*` | 13.1 |
| 2 | `leer_linea` | 9.1 |
| 3 | `Persona`, `persona_crear` y `persona_destruir` | 10.1 |
| 4 | `persona_escribir` y `persona_desde_linea` | 10.2 |
| 5 | `Agenda` y sus funciones | 11.1 |
| 6 | `agenda_escribir` y `agenda_cargar` | 11.2 |
| 7 | `agenda_guardar` | 12.1 |
| 8 | Las acciones del menú y `main` | 13.2 |

Para no depender de ese ensamblado, el programa completo y ya probado se entrega aparte en el archivo `agenda.c`.

**Listado 13.1** Cabecera del programa

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define ARCHIVO "agenda.txt"
#define ARCH_OK 0
#define ARCH_NO_EXISTE 1
#define ARCH_ERROR 2
```

**Listado 13.2** Acciones del menú y función main (al final del archivo, después del Listado 12.1)

```c
/* Pide un entero escribiendo un mensaje. Devuelve 1 si el usuario
   escribio un numero valido y 0 si no. */
static int leer_numero(const char *mensaje, long *valor)
{
    char *linea;
    char *fin;

    printf("%s", mensaje);
    fflush(stdout);
    linea = leer_linea(stdin);
    if (linea == NULL) return 0;
    *valor = strtol(linea, &fin, 10);
    if (fin == linea || *fin != '\0') {
        free(linea);
        return 0;
    }
    free(linea);
    return 1;
}

static void accion_listar(const Agenda *a)
{
    size_t i;

    if (a->cantidad == 0) {
        printf("La agenda esta vacia\n");
        return;
    }
    for (i = 0; i < a->cantidad; i++) {
        printf("%lu. %s (%d anios)\n", (unsigned long)(i + 1),
               a->items[i]->nombre, a->items[i]->edad);
    }
}

static void accion_agregar(Agenda *a)
{
    char *nombre;
    long edad;
    Persona *p;

    printf("Nombre: ");
    fflush(stdout);
    nombre = leer_linea(stdin);
    if (nombre == NULL || nombre[0] == '\0') {
        printf("Nombre invalido\n");
        free(nombre);
        return;
    }
    if (!leer_numero("Edad: ", &edad) || edad < 0 || edad > 150) {
        printf("Edad invalida\n");
        free(nombre);
        return;
    }

    p = persona_crear(nombre, (int)edad);
    free(nombre);                       /* persona_crear hizo su propia copia */
    if (p == NULL || !agenda_agregar(a, p)) {
        printf("Sin memoria\n");
        persona_destruir(p);            /* si p es NULL no hace nada */
        return;
    }
    printf("Contacto agregado\n");
}

static void accion_buscar(const Agenda *a)
{
    char *texto;
    size_t i;
    int hallados = 0;

    printf("Buscar: ");
    fflush(stdout);
    texto = leer_linea(stdin);
    if (texto == NULL || texto[0] == '\0') {
        free(texto);
        return;
    }
    for (i = 0; i < a->cantidad; i++) {
        if (strstr(a->items[i]->nombre, texto) != NULL) {
            printf("%lu. %s (%d anios)\n", (unsigned long)(i + 1),
                   a->items[i]->nombre, a->items[i]->edad);
            hallados++;
        }
    }
    if (hallados == 0) printf("Sin coincidencias\n");
    free(texto);
}

static void accion_eliminar(Agenda *a)
{
    long pos;

    accion_listar(a);
    if (a->cantidad == 0) return;
    if (!leer_numero("Numero a eliminar: ", &pos) || pos < 1
        || (unsigned long)pos > (unsigned long)a->cantidad) {
        printf("Numero invalido\n");
        return;
    }
    agenda_quitar(a, (size_t)(pos - 1));
    printf("Contacto eliminado\n");
}

int main(void)
{
    Agenda *agenda;
    char *opcion;
    int estado;
    int salir = 0;

    estado = agenda_cargar(ARCHIVO, &agenda);
    if (estado == ARCH_ERROR) {
        printf("No se pudo leer %s. El archivo no se modifica.\n", ARCHIVO);
        return 1;
    }
    if (estado == ARCH_NO_EXISTE) {
        agenda = agenda_crear();
        if (agenda == NULL) {
            printf("Sin memoria\n");
            return 1;
        }
        printf("Agenda nueva\n");
    } else {
        printf("Se cargaron %lu contactos\n", (unsigned long)agenda->cantidad);
    }

    while (!salir) {
        printf("\n1) Listar  2) Agregar  3) Buscar  4) Eliminar\n"
               "0) Guardar y salir\n> ");
        fflush(stdout);
        opcion = leer_linea(stdin);
        if (opcion == NULL) {
            salir = 1;                  /* fin de la entrada: se guarda igual */
        } else {
            switch (opcion[0]) {
            case '1': accion_listar(agenda); break;
            case '2': accion_agregar(agenda); break;
            case '3': accion_buscar(agenda); break;
            case '4': accion_eliminar(agenda); break;
            case '0': salir = 1; break;
            default: printf("Opcion no valida\n");
            }
            free(opcion);
        }
    }

    if (!agenda_guardar(agenda, ARCHIVO)) {
        printf("ERROR: no se pudo guardar. Los cambios se perdieron.\n");
        agenda_destruir(agenda);
        return 1;
    }
    printf("Guardados %lu contactos en %s\n",
           (unsigned long)agenda->cantidad, ARCHIVO);
    agenda_destruir(agenda);
    return 0;
}
```

El flujo de `main` es el de la sección 1, con los tres resultados de la carga:

```text
  inicio --> agenda_cargar --+-- ARCH_ERROR -----> avisar y terminar
                             |                     (el archivo no se toca)
                             +-- ARCH_NO_EXISTE -> agenda vacia
                             +-- ARCH_OK --------> agenda con los datos
                                       |
                       menu: listar / agregar / buscar / eliminar
                                       |
                       opcion 0, o fin de la entrada de datos
                                       |
                  agenda_guardar --> agenda_destruir --> fin
```

Un detalle: si el teclado se cierra (Ctrl+D en Linux y macOS, Ctrl+Z y Enter en Windows), `leer_linea(stdin)` devuelve `NULL` y el programa sale guardando, en lugar de quedar en un ciclo infinito.

**Contenido de agenda.txt tras una sesión en la que se agregaron dos contactos**

```text
19;Rosa Elena
33;Luis Perez
```

**Primera línea al abrir el programa la vez siguiente**

```text
Se cargaron 2 contactos
```

> **Prueba esto.** Ejecuta el programa, agrega dos contactos y sal con la opción 0. Vuelve a ejecutarlo y lista: deben estar los dos. Después haz estas pruebas: (1) borra `agenda.txt` y comprueba que aparece «Agenda nueva»; (2) agrega al archivo la línea `xx;Mal` y comprueba que el programa avisa el número de línea y **no modifica el archivo**; (3) compila con `-fsanitize=address` y repite todo sin ningún reporte de error ni de fuga.

## 14. Cómo encontrar errores con archivos

Los errores con archivos tienen una ventaja sobre los de memoria: dejan evidencia visible. El archivo es el registro de lo que el programa realmente escribió, y abrirlo con un editor es la primera herramienta de diagnóstico.

### Herramientas

- **Ver el archivo:** `cat archivo.txt` (`type` en Windows) o un editor. `wc -l archivo.txt` cuenta las líneas, y un editor que muestre los caracteres invisibles revela espacios y retornos de carro que no se ven.
- **perror:** cuando `fopen` falla, imprime el motivo real. El texto exacto depende del sistema.
- **AddressSanitizer y Valgrind**, como en el documento anterior. `valgrind --track-fds=yes` además informa de los archivos que quedaron abiertos al terminar.

```c
f = fopen(ruta, "r");
if (f == NULL) {
    perror(ruta);        /* agenda.txt: No such file or directory */
    return 1;
}
```

### Archivos de prueba para cualquier cargador

Un cargador no está probado hasta que se ejecutó con archivos que no son el caso feliz. Estos ocho casos se preparan en minutos con un editor y descubren casi todos los errores:

1. Un archivo que no existe.
2. Un archivo vacío.
3. Un archivo con solo líneas en blanco.
4. Una última línea sin salto de línea.
5. Líneas terminadas en `\r\n` (formato de Windows).
6. Una línea muy larga, de miles de caracteres.
7. Una línea con un campo faltante, con texto donde va un número, o con un número fuera de rango.
8. Un archivo cortado a la mitad.

### Síntomas frecuentes

| Síntoma | Causa probable | Remedio |
|---|---|---|
| Se cae al leer o escribir | `fopen` devolvió `NULL` y no se comprobó | Comprobar `NULL` tras cada `fopen` y usar `perror` |
| El archivo queda vacío | El programa murió antes de `fclose`, o se abrió con `"w"` y no se escribió nada | Cerrar siempre; guardar con archivo provisional |
| Los datos de la sesión anterior desaparecen | Se abrió con `"w"` antes de cargar, o nunca se carga al iniciar | Cargar primero y guardar al final |
| La última línea se procesa dos veces | `while (!feof(f))` | Usar como condición el resultado de la lectura |
| Falta el último registro | La última línea no termina en `\n` y se leyó con algo que lo exige | Aceptar una última línea sin salto, como hace `leer_linea` |
| Texto extraño al final de cada dato | Archivo con `\r\n` leído como si fuera de Linux | Descartar el `\r` en `leer_linea` |
| Un nombre se corta en el primer espacio | Se leyó con `fscanf("%s")` | Leer la línea completa |
| Datos con valores sin sentido tras cargar | Guardar y cargar no usan el mismo orden de campos | Escribir el formato junto a ambas funciones y probar guardar y cargar seguidos |
| El programa no encuentra el archivo | La ruta relativa se busca en otro directorio de trabajo | Imprimir la ruta o probar con una ruta absoluta |

### Lista de verificación antes de entregar un programa con archivos

1. ¿Cada `fopen` se compara con `NULL`?
2. ¿Cada archivo abierto tiene su `fclose` en todos los caminos, incluidos los de error?
3. ¿Se comprueba `ferror` y el resultado de `fclose` cuando se guarda?
4. ¿Los ciclos de lectura usan el resultado de la lectura y no `feof`?
5. ¿Cada `fscanf` se compara con el número exacto de conversiones esperadas?
6. ¿Cada línea obtenida con `leer_linea` se libera?
7. ¿El programa carga antes de guardar y se niega a sobrescribir un archivo que no pudo leer?
8. ¿Se probó con un archivo inexistente, uno vacío y uno dañado, y con AddressSanitizer o Valgrind sin errores?

## 15. Ejercicios

Están ordenados por dificultad, de modo que cada nivel supone dominado el anterior. En todos, el criterio de éxito es el mismo: el programa produce el resultado correcto, no reporta errores ni fugas con AddressSanitizer o Valgrind, y **no destruye un archivo que no pudo leer**.

### Nivel 1. Escribir y leer

1. Escribe un programa que guarde tres líneas de texto en `notas.txt` y luego las lea y las muestre con `fgets`, sin dejar líneas dobles en pantalla.
2. Abre un archivo que no existe con `"r"` y muestra el motivo con `perror`. Luego ábrelo con `"w"` y comprueba que se crea.
3. Cuenta cuántos caracteres y cuántas líneas tiene un archivo de texto usando `fgetc`. Recuerda declarar `c` como `int`.

### Nivel 2. Arreglos dinámicos

1. Crea un arreglo de `n` enteros con el cuadrado de cada índice, guárdalo con `guardar_arreglo`, cárgalo en otro arreglo con `cargar_arreglo` y compara ambos con un ciclo.
2. Modifica `cargar_arreglo` para que rechace una cantidad mayor que 1 000 000 antes de reservar memoria.
3. Escribe `guardar_matriz` y `cargar_matriz` para una matriz dinámica de enteros. La primera línea guarda `filas columnas` y cada línea siguiente contiene una fila.

### Nivel 3. Vectores y líneas

1. Agrega a `vector_guardar` una variante que abra con `"a"` y solo escriba los elementos nuevos. Explica en qué casos conviene cada una.
2. Escribe `char **leer_lineas(const char *ruta, size_t *n)`, que devuelva todas las líneas de un archivo en un arreglo dinámico de cadenas, y su función de liberación. Úsalas para imprimir el archivo en orden inverso.
3. Escribe un programa que lea un archivo de texto y lo copie a otro dejando solo las líneas que no estén en blanco.

### Nivel 4. Estructuras y colecciones

1. Define `Alumno` con nombre dinámico, edad y promedio (`double`). Diseña el formato `edad;promedio;nombre` y escribe `alumno_escribir` y `alumno_desde_linea` con `strtol` y `strtod`.
2. Guarda y carga un grupo de `Alumno` en un arreglo dinámico de punteros. Antes de guardar, ordénalo por promedio con `qsort`.
3. Agrega un campo `telefono` (cadena dinámica) a `Persona`. Hay ahora dos campos de texto: diseña el formato, decide cuál va al final y justifica tu elección. Actualiza guardar y cargar.

### Nivel 5. Proyecto

1. Una agenda de contactos con nombre, teléfono y correo, todos de longitud variable, que permita agregar, buscar por nombre y eliminar, y que **recuerde** los datos entre ejecuciones. El archivo debe comenzar con una línea de versión (por ejemplo `AGENDA 1`) que el cargador valide; el guardado debe usar un archivo provisional. Entrega el programa con el reporte de AddressSanitizer o Valgrind sin errores, junto con los ocho archivos de prueba de la sección 14.

## 16. Referencia rápida

| Función | Firma | Qué hace | Si falla |
|---|---|---|---|
| `fopen` | `FILE *fopen(const char *ruta, const char *modo)` | Abre un archivo | Devuelve `NULL` |
| `fclose` | `int fclose(FILE *f)` | Cierra y vuelca el buffer | Devuelve distinto de 0 |
| `fprintf` | `int fprintf(FILE *f, const char *fmt, ...)` | Escribe con formato | Devuelve un valor negativo |
| `fputs` | `int fputs(const char *s, FILE *f)` | Escribe una cadena | Devuelve `EOF` |
| `fscanf` | `int fscanf(FILE *f, const char *fmt, ...)` | Lee con formato | Menos conversiones de las esperadas, o `EOF` |
| `fgets` | `char *fgets(char *buf, int n, FILE *f)` | Lee una línea | Devuelve `NULL` |
| `fgetc` | `int fgetc(FILE *f)` | Lee un carácter | Devuelve `EOF` |
| `feof`, `ferror` | `int feof(FILE *f)` | Consultan el estado del archivo | No aplica |
| `remove` | `int remove(const char *ruta)` | Borra un archivo | Devuelve distinto de 0 |
| `rename` | `int rename(const char *a, const char *b)` | Cambia el nombre de un archivo | Devuelve distinto de 0 |
| `perror` | `void perror(const char *msg)` | Imprime `msg` y el motivo del último error | No aplica |

### Conversiones al escribir y al leer

| Tipo | Escribir (printf, fprintf) | Leer (scanf, fscanf) |
|---|---|---|
| `int` | `%d` | `%d` |
| `long` | `%ld` | `%ld` |
| `unsigned long` | `%lu` | `%lu` |
| `double` | `%f` o `%.2f` | `%lf` |
| `char` | `%c` | `%c` |
| Cadena | `%s` | `%s`, siempre con ancho máximo |

### Plantillas

**Listado 16.1** Guardar datos en un archivo

```c
FILE *f;

f = fopen(ruta, "w");
if (f == NULL) { /* manejar el error */ }

/* ... fprintf(f, ...) ... */

if (ferror(f)) { /* alguna escritura fallo */ }
if (fclose(f) != 0) { /* no se pudo cerrar bien */ }
```

**Listado 16.2** Cargar un arreglo con cantidad al principio

```c
FILE *f;
T *v;
unsigned long n;

f = fopen(ruta, "r");
if (f == NULL) return ARCH_NO_EXISTE;
if (fscanf(f, "%lu", &n) != 1) { fclose(f); return ARCH_ERROR; }

v = calloc(n, sizeof(T));
if (v == NULL) { fclose(f); return ARCH_ERROR; }

/* ... leer n elementos; si uno falla: free(v); fclose(f); ... */

fclose(f);
```

**Listado 16.3** Ciclo de lectura de líneas

```c
while ((linea = leer_linea(f)) != NULL) {
    /* ... validar y procesar la linea ... */
    free(linea);
}
if (!feof(f)) {
    /* el ciclo termino antes del final: error o falta de memoria */
}
```

---

Anterior: [Manejo de memoria dinámica en ANSI C](Manejo-de-memoria-dinamica-en-ANSI-C)
