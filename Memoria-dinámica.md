# Manejo de memoria dinámica en ANSI C

malloc, calloc, realloc y free: de un entero a arreglos y estructuras dinámicas

Material de apoyo para el curso de programación en C. Cada sección agrega una sola idea a la anterior, de modo que se puede leer de corrido o retomar en el punto donde algo dejó de quedar claro.

## Contenido

1. [Dónde viven los datos](#1-dónde-viven-los-datos)
2. [Tres herramientas previas](#2-tres-herramientas-previas)
3. [malloc: pedir un bloque](#3-malloc-pedir-un-bloque)
4. [Lo que malloc entrega: memoria sin inicializar](#4-lo-que-malloc-entrega-memoria-sin-inicializar)
5. [calloc: memoria en ceros](#5-calloc-memoria-en-ceros)
6. [free y los tres errores clásicos](#6-free-y-los-tres-errores-clásicos)
7. [Arreglos dinámicos](#7-arreglos-dinámicos)
8. [realloc: cambiar el tamaño de un bloque](#8-realloc-cambiar-el-tamaño-de-un-bloque)
9. [Estructuras dinámicas](#9-estructuras-dinámicas)
10. [Estructuras que poseen memoria propia](#10-estructuras-que-poseen-memoria-propia)
11. [Colecciones de estructuras](#11-colecciones-de-estructuras)
12. [Matrices dinámicas](#12-matrices-dinámicas)
13. [Proyecto integrador: un vector que crece](#13-proyecto-integrador-un-vector-que-crece)
14. [Cómo encontrar errores de memoria](#14-cómo-encontrar-errores-de-memoria)
15. [Ejercicios](#15-ejercicios)
16. [Referencia rápida](#16-referencia-rápida)

## Cómo trabajar con este documento

Los listados son programas completos o funciones que se pueden compilar tal cual. Conviene escribirlos a mano al menos una vez en lugar de copiarlos: los errores de memoria se entienden mejor cuando se provocan a propósito en un programa pequeño y controlado.

Todo el código respeta ANSI C (C89/C90). En la práctica eso significa:

- Los comentarios se escriben con `/* ... */`; no se usa `//`.
- Las variables se declaran al inicio de cada bloque, antes de cualquier instrucción.
- No existe el tipo `bool` ni `%zu` en `printf`. Para imprimir un `size_t` se convierte a `unsigned long` y se usa `%lu`.
- Los textos que imprimen los programas no llevan acentos, para evitar problemas de codificación en la consola.

Para compilar y detectar de entrada los usos que ANSI C no permite:

```sh
gcc -ansi -pedantic -Wall -Wextra -g programa.c -o programa
```

Los recuadros de cita tienen siempre el mismo propósito: «Idea central» resume una idea que conviene retener, «Cuidado» avisa de un error frecuente y «Prueba esto» propone un experimento breve que se puede hacer en cinco minutos.

## 1. Dónde viven los datos

Cada variable local que se declara dentro de una función ocupa un espacio que el compilador reserva por ti. Ese espacio está en la **pila** (stack): aparece cuando la función empieza y desaparece cuando termina. Funciona muy bien, pero tiene dos límites:

- El tamaño debe conocerse al compilar. Un arreglo `int a[100]` tiene 100 elementos aunque el usuario solo necesite 7, o necesite 5000.
- El dato muere con la función. Si una función crea un valor y quieres que siga existiendo después de que regrese, la pila no sirve.

La alternativa es el **montón** (heap). Ahí se pide un bloque durante la ejecución, con el tamaño exacto que se necesite, y ese bloque existe hasta que el programa decide devolverlo. A cambio, la responsabilidad pasa a ser del programador: nadie libera el bloque automáticamente.

```text
   PILA (automática)                  MONTON (manual)
  +------------------+              +--------------------------+
  | int x = 7        |              | bloques que tu pides con |
  | int a[3]         |              | malloc / calloc /        |
  | puntero p -------+------------->| realloc y devuelves con  |
  +------------------+              | free                     |
   se libera sola al                +--------------------------+
   salir de la funcion               vive hasta que llames free
```

| Aspecto | Pila | Montón |
|---|---|---|
| Quién la administra | El compilador, de forma automática | El programador, con `malloc` y `free` |
| Cuándo existe | Mientras dura la función | Desde `malloc` hasta `free` |
| Tamaño | Fijo, conocido al compilar | Se decide al ejecutar |
| Cómo se obtiene | Declarando la variable | Llamando a `malloc`, `calloc` o `realloc` |
| Errores típicos | Devolver la dirección de una variable local | Fugas, doble liberación, uso después de liberar |

> **Idea central.** Todo bloque que se pide con `malloc`, `calloc` o `realloc` debe terminar en exactamente un `free`. Casi todo lo que sigue es una variante de esta regla.

## 2. Tres herramientas previas

Antes de pedir memoria conviene tener claros cuatro elementos del lenguaje que aparecen en cada llamada. Todas las funciones de este documento están declaradas en `<stdlib.h>`.

### sizeof

Es un operador, no una función, y entrega el número de bytes que ocupa un tipo o una expresión. No se debe suponer que un `int` mide 4 bytes: depende de la plataforma, y por eso se escribe `sizeof(int)`.

### size_t

Es el tipo sin signo con el que C expresa tamaños y cantidades de bytes. `sizeof` lo devuelve y `malloc` lo recibe. Como `%zu` no existe en C89, para imprimirlo se convierte: `printf("%lu", (unsigned long)n);`.

### void *

Es el puntero genérico: apunta a «algo» sin decir a qué. `malloc` devuelve un `void *` y C lo convierte solo al tipo de puntero que recibe la asignación. Por eso **no se escribe el cast** `(int *)malloc(...)`. Hay una razón práctica: si se olvida `#include <stdlib.h>`, un compilador C89 supone que `malloc` devuelve `int`, y el cast taparía ese error en lugar de avisarlo.

### NULL

Es el puntero que no apunta a ningún lado. Las funciones de memoria lo devuelven cuando no pudieron cumplir la petición, así que cada llamada debe ir seguida de una comparación contra `NULL`.

**Listado 2.1** Tamaños de algunos tipos en la máquina actual

```c
#include <stdio.h>

int main(void)
{
    printf("char:   %lu\n", (unsigned long)sizeof(char));
    printf("int:    %lu\n", (unsigned long)sizeof(int));
    printf("double: %lu\n", (unsigned long)sizeof(double));
    printf("char *: %lu\n", (unsigned long)sizeof(char *));
    return 0;
}
```

> **Prueba esto.** Compila y ejecuta el listado en dos equipos distintos (por ejemplo, uno de 32 y otro de 64 bits) y compara el resultado de `char *`.

## 3. malloc: pedir un bloque

```c
void *malloc(size_t tamano);
```

`malloc` recibe cuántos bytes se necesitan y devuelve la dirección del primer byte del bloque reservado, o `NULL` si no hay memoria suficiente. El contenido del bloque queda sin inicializar.

El uso correcto siempre sigue cuatro pasos: **pedir, verificar, usar, liberar**.

**Listado 3.1** Reservar, usar y liberar un entero

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *p;

    p = malloc(sizeof(int));        /* 1. pedir    */
    if (p == NULL) {                /* 2. verificar */
        printf("No hay memoria disponible\n");
        return 1;
    }

    *p = 42;                        /* 3. usar     */
    printf("Valor: %d\n", *p);

    free(p);                        /* 4. liberar  */
    p = NULL;
    return 0;
}
```

```text
  Pila                    Montón
 +-----------+          +--------+
 | p  ------>|--------->|   42   |   (4 bytes, sizeof(int))
 +-----------+          +--------+
```

La variable `p` vive en la pila y es un puntero común. El bloque de 4 bytes al que apunta vive en el montón. `free(p)` devuelve el bloque; la variable `p` sigue existiendo, pero ya no apunta a algo válido. Por eso se le asigna `NULL` justo después.

> **Cuidado.** `malloc(0)` tiene un comportamiento que cada implementación define a su manera: puede devolver `NULL` o un puntero que no se debe usar. Si el tamaño viene de una variable, conviene validar que sea mayor que cero antes de llamar.

## 4. Lo que malloc entrega: memoria sin inicializar

Un bloque recién reservado no está limpio. Puede contener restos de otros datos que usó antes el programa o el sistema. Leerlo antes de escribirlo produce un valor impredecible.

**Listado 4.1** Leer antes de escribir (comportamiento indefinido)

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *v;
    int i;

    v = malloc(5 * sizeof(int));
    if (v == NULL) return 1;

    for (i = 0; i < 5; i++) {
        printf("v[%d] = %d\n", i, v[i]);   /* nunca se escribio v[i] */
    }

    free(v);
    return 0;
}
```

Es posible que en una primera corrida el programa imprima ceros. Eso no lo vuelve correcto: en otra máquina, con otro compilador o después de que el programa haya hecho más reservas, aparecerán números sin relación alguna.

> **Idea central.** Todo lo que entrega `malloc` debe escribirse antes de leerse. Si se necesitan ceros, existe una función pensada para eso.

## 5. calloc: memoria en ceros

```c
void *calloc(size_t cantidad, size_t tamano);
```

`calloc` reserva espacio para `cantidad` elementos de `tamano` bytes cada uno y deja todos los bytes en cero. Para enteros y caracteres eso significa que cada elemento vale 0.

**Listado 5.1** Un arreglo de cinco enteros inicializado en cero

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *v;
    int i;

    v = calloc(5, sizeof(int));
    if (v == NULL) return 1;

    for (i = 0; i < 5; i++) {
        printf("v[%d] = %d\n", i, v[i]);   /* siempre imprime 0 */
    }

    free(v);
    return 0;
}
```

|   | malloc | calloc |
|---|---|---|
| Argumentos | Un solo valor: el total de bytes | Dos valores: cantidad y tamaño de cada elemento |
| Contenido inicial | Sin inicializar | Todos los bytes en cero |
| Cálculo del total | Lo haces tú: `n * sizeof(T)` | Lo hace la función, y detecta si la multiplicación se desborda |
| Cuándo usarla | Cuando vas a escribir todo el bloque enseguida | Contadores, banderas, tablas que parten vacías |

> **Cuidado.** El estándar solo garantiza que «todos los bytes en cero» equivale al valor 0 en los tipos enteros. En punteros y números de punto flotante, la representación del cero no está garantizada por ANSI C, aunque en las plataformas comunes sí coincide. Si el programa depende de que un puntero sea `NULL`, asígnalo de forma explícita.

## 6. free y los tres errores clásicos

```c
void free(void *puntero);
```

`free` devuelve un bloque al sistema. Las reglas son pocas, pero no admiten excepciones:

- Solo se libera lo que vino de `malloc`, `calloc` o `realloc`, y con la misma dirección que se recibió.
- Cada bloque se libera una sola vez.
- Después de liberarlo no se lee ni se escribe.
- `free(NULL)` está permitido y no hace nada.

Romper cada una de estas reglas da lugar a un error con nombre propio.

### Error 1: la fuga de memoria

El bloque se pierde porque se pierde la única dirección que lo identificaba. El programa sigue funcionando, pero consume memoria que ya no puede recuperar.

**Listado 6.1** Fuga por olvidar free

```c
void fuga(void)
{
    int *p;

    p = malloc(100 * sizeof(int));
    if (p == NULL) return;

    p[0] = 1;
    /* la funcion termina sin free(p): los 400 bytes quedan perdidos */
}
```

Una fuga también ocurre al sobrescribir el puntero: si `p` ya apunta a un bloque y se hace `p = malloc(...)` otra vez, la dirección del primer bloque desaparece.

### Error 2: usar un bloque después de liberarlo

**Listado 6.2** Uso después de free (puntero colgante)

```c
int *p;

p = malloc(sizeof(int));
if (p == NULL) return 1;

*p = 10;
free(p);
*p = 20;        /* INCORRECTO: el bloque ya no es tuyo */
```

A este tipo de puntero se le llama **colgante**: conserva la dirección, pero lo que había ahí ya no pertenece al programa. Escribir en él puede dañar otros datos sin que haya ningún aviso inmediato.

### Error 3: liberar dos veces

**Listado 6.3** Doble liberación

```c
free(p);
/* ... mas codigo ... */
free(p);        /* INCORRECTO: puede abortar el programa o corromper el montón */
```

### Un hábito que previene los dos últimos

**Listado 6.4** Asignar NULL después de liberar

```c
free(p);
p = NULL;

free(p);        /* ahora es inofensivo: free(NULL) no hace nada */
*p = 20;        /* falla de inmediato y de forma reproducible */
```

Con `p = NULL` el segundo `free` deja de ser un problema y el acceso indebido se convierte en un fallo inmediato, fácil de rastrear, en lugar de un daño silencioso que aparece mucho después en otra parte del programa.

> **Prueba esto.** Quita el `free` del Listado 3.1 y ejecuta el programa con `valgrind --leak-check=full ./programa`. Busca en el reporte la línea que dice `definitely lost` y relaciona los bytes con lo que reservaste.

## 7. Arreglos dinámicos

Un arreglo dinámico es un bloque de `n * sizeof(tipo)` bytes. El puntero que lo identifica se indexa igual que un arreglo común: `datos[i]` es lo mismo que `*(datos + i)`. La diferencia está en que `n` se decide mientras el programa corre.

**Listado 7.1** Un arreglo cuyo tamaño escribe el usuario

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *datos;
    int n;
    int i;
    long suma;

    printf("Cuantos numeros? ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Cantidad invalida\n");
        return 1;
    }

    datos = malloc(n * sizeof(int));
    if (datos == NULL) {
        printf("Sin memoria\n");
        return 1;
    }

    suma = 0;
    for (i = 0; i < n; i++) {
        datos[i] = (i + 1) * 10;
        suma += datos[i];
    }
    printf("Suma: %ld\n", suma);

    free(datos);
    datos = NULL;
    return 0;
}
```

```text
  datos            Monton (n = 4)
 +------+         +----+----+----+----+
 |  ----+-------->| 10 | 20 | 30 | 40 |
 +------+         +----+----+----+----+
                  [0]  [1]  [2]  [3]
```

> **Cuidado.** `sizeof(datos)` entrega el tamaño del **puntero** (4 u 8 bytes), no el del bloque. Un arreglo dinámico no sabe cuántos elementos tiene: ese número, `n`, debe viajar junto con el puntero cada vez que se pasa a una función. Tampoco hay revisión de límites: escribir en `datos[n]` ya es salirse del bloque.

### Devolver un arreglo desde una función

Esta es la gran ventaja del montón frente a la pila: una función puede crear un arreglo y entregarlo a quien la llamó. Al hacerlo, la responsabilidad de liberarlo pasa al que lo recibe. Conviene dejarlo escrito en un comentario.

**Listado 7.2** Función que crea un arreglo y lo entrega

```c
#include <stdio.h>
#include <stdlib.h>

/* Devuelve un arreglo de n enteros con los cuadrados 0, 1, 4, 9...
   Devuelve NULL si no hay memoria.
   Quien lo reciba debe liberarlo con free. */
int *crear_cuadrados(size_t n)
{
    int *v;
    size_t i;

    v = malloc(n * sizeof(int));
    if (v == NULL) return NULL;

    for (i = 0; i < n; i++) {
        v[i] = (int)(i * i);
    }
    return v;
}

int main(void)
{
    int *serie;
    size_t i;

    serie = crear_cuadrados(6);
    if (serie == NULL) {
        printf("Sin memoria\n");
        return 1;
    }

    for (i = 0; i < 6; i++) {
        printf("%d ", serie[i]);
    }
    printf("\n");                    /* 0 1 4 9 16 25 */

    free(serie);
    return 0;
}
```

## 8. realloc: cambiar el tamaño de un bloque

```c
void *realloc(void *puntero, size_t nuevo_tamano);
```

A veces no se sabe de antemano cuántos datos llegarán. `realloc` permite agrandar (o reducir) un bloque que ya existe. Lo que hace por dentro tiene dos posibilidades:

- Si hay espacio libre a continuación del bloque, lo extiende en su lugar y devuelve la misma dirección.
- Si no lo hay, reserva un bloque nuevo, copia el contenido, libera el anterior y devuelve la dirección nueva.

```text
Antes:    +----+----+----+----+
 v ------>| 10 | 20 | 30 | 40 |   4 elementos
          +----+----+----+----+

Despues de realloc(v, 8 * sizeof(int)), si tuvo que mover el bloque:

          +----+----+----+----+----+----+----+----+
 v' ----->| 10 | 20 | 30 | 40 | ?? | ?? | ?? | ?? |
          +----+----+----+----+----+----+----+----+
          conservado                 sin inicializar
 (la direccion antigua ya no es valida)
```

De aquí salen las reglas de uso:

- El contenido original se conserva; la parte nueva llega sin inicializar.
- La dirección puede cambiar, así que **hay que usar siempre el puntero que devuelve**, nunca el anterior.
- Si falla, devuelve `NULL` y el bloque original **sigue siendo válido**. Hay que liberarlo o seguir usándolo.
- `realloc(NULL, n)` equivale a `malloc(n)`. Esto permite empezar con un puntero en `NULL`.
- No se usa `realloc(p, 0)`: su resultado depende de la implementación. Para liberar se usa `free`.

### El patrón que pierde memoria

**Listado 8.1** Patrón incorrecto

```c
datos = realloc(datos, nueva * sizeof(int));   /* INCORRECTO */
if (datos == NULL) {
    /* si fallo, la unica copia de la direccion original ya se sobrescribio:
       el bloque anterior quedo perdido */
}
```

### El patrón seguro

Se guarda el resultado en un puntero temporal y solo se pasa al puntero definitivo cuando se comprueba que no fue `NULL`.

**Listado 8.2** Patrón correcto con puntero temporal

```c
tmp = realloc(datos, nueva * sizeof(int));
if (tmp == NULL) {
    free(datos);           /* o manejar el error conservando datos */
    return 1;
}
datos = tmp;
```

### Un arreglo que crece mientras se llena

El programa siguiente lee enteros hasta que se escribe 0, sin saber cuántos serán. Empieza vacío y duplica su capacidad cada vez que se llena.

**Listado 8.3** Lectura de cantidad desconocida de enteros

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *datos = NULL;
    int *tmp;
    size_t cantidad = 0;
    size_t capacidad = 0;
    size_t i;
    int valor;

    printf("Escribe enteros (0 para terminar):\n");
    while (scanf("%d", &valor) == 1 && valor != 0) {

        if (cantidad == capacidad) {
            size_t nueva = (capacidad == 0) ? 4 : capacidad * 2;

            tmp = realloc(datos, nueva * sizeof(int));
            if (tmp == NULL) {
                printf("Sin memoria\n");
                free(datos);
                return 1;
            }
            datos = tmp;
            capacidad = nueva;
        }

        datos[cantidad] = valor;
        cantidad++;
    }

    printf("Leidos %lu valores (capacidad %lu)\n",
           (unsigned long)cantidad, (unsigned long)capacidad);
    for (i = 0; i < cantidad; i++) {
        printf("%d ", datos[i]);
    }
    printf("\n");

    free(datos);
    return 0;
}
```

¿Por qué duplicar y no sumar uno? Si el bloque creciera un elemento por inserción, casi cada inserción podría obligar a copiar todo el contenido. Al duplicar, las copias grandes son cada vez más espaciadas y el costo promedio por elemento agregado se mantiene bajo.

> **Prueba esto.** Cambia `capacidad * 2` por `capacidad + 1` y agrega un `printf` dentro del bloque del `realloc`. Escribe 20 números y cuenta cuántas veces se llama a `realloc` en cada versión.

## 9. Estructuras dinámicas

Una estructura se reserva igual que cualquier otro tipo: el tamaño es `sizeof(Estructura)`. Lo que cambia es la forma de acceder a sus campos. Con un puntero a estructura se usa el operador `->`, que es una abreviatura de desreferenciar y luego usar el punto:

```text
a->edad    equivale a    (*a).edad
```

Una función constructora es el caso típico donde la memoria dinámica es necesaria: crea el objeto, lo llena y lo entrega.

**Listado 9.1** Crear, mostrar y destruir una estructura

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char nombre[30];
    int edad;
    float promedio;
} Alumno;

Alumno *crear_alumno(const char *nombre, int edad, float promedio)
{
    Alumno *a;

    a = malloc(sizeof(Alumno));
    if (a == NULL) return NULL;

    strncpy(a->nombre, nombre, sizeof(a->nombre) - 1);
    a->nombre[sizeof(a->nombre) - 1] = '\0';
    a->edad = edad;
    a->promedio = promedio;
    return a;
}

void imprimir_alumno(const Alumno *a)
{
    printf("%s, %d anios, promedio %.1f\n", a->nombre, a->edad, a->promedio);
}

void destruir_alumno(Alumno *a)
{
    free(a);
}

int main(void)
{
    Alumno *a;

    a = crear_alumno("Rosa", 19, 9.2f);
    if (a == NULL) {
        printf("Sin memoria\n");
        return 1;
    }

    imprimir_alumno(a);
    destruir_alumno(a);
    return 0;
}
```

### Por qué no basta una variable local

Un error muy común al empezar es construir la estructura en la pila y devolver su dirección:

**Listado 9.2** Devolver la dirección de una variable local

```c
Alumno *crear_mal(void)
{
    Alumno a;                  /* vive en la pila de crear_mal */
    a.edad = 19;
    return &a;                 /* INCORRECTO: a desaparece al salir */
}
```

Al terminar `crear_mal`, su espacio en la pila se reutiliza y el puntero devuelto apunta a datos que ya no existen. Con `malloc`, el bloque sobrevive a la función que lo creó.

> **Idea central.** Se crea con `malloc`, se usa con `->` y se destruye con `free`. Conviene agrupar esos tres momentos en funciones con nombres paralelos (`crear_x`, `destruir_x`) para que no se olvide ninguno.

## 10. Estructuras que poseen memoria propia

En la estructura anterior el nombre era un arreglo de 30 caracteres fijos: sobra espacio para nombres cortos y no alcanza para largos. Una estructura mejor reserva solo lo que cada nombre necesita. Para eso el campo pasa a ser un puntero, y la estructura queda con **dos bloques**: uno para ella y otro para la cadena.

```text
  Persona (monton)             cadena (monton)
 +-----------------+         +---+---+---+---+------+
 | nombre  --------+-------->| R | o | s | a | '\0' |
 | edad = 19       |         +---+---+---+---+------+
 +-----------------+
```

Con dos bloques aparecen dos obligaciones. Al crear, si el segundo bloque falla hay que devolver el primero antes de salir. Al destruir, se libera **primero lo de adentro y después el contenedor**: si se liberara `p` antes, ya no habría forma legal de llegar a `p->nombre`.

**Listado 10.1** Persona con nombre de longitud variable

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char *nombre;
    int edad;
} Persona;

/* Copia una cadena en memoria nueva. strdup no es ANSI C,
   asi que se escribe a mano. Hay que liberar el resultado. */
static char *copiar_cadena(const char *s)
{
    char *copia;

    copia = malloc(strlen(s) + 1);      /* +1 para el '\0' final */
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
        free(p);                        /* deshacer lo ya reservado */
        return NULL;
    }
    p->edad = edad;
    return p;
}

void persona_destruir(Persona *p)
{
    if (p == NULL) return;
    free(p->nombre);                    /* primero lo de adentro */
    free(p);                            /* despues el contenedor */
}

int main(void)
{
    Persona *p;

    p = persona_crear("Rosa Elena", 19);
    if (p == NULL) {
        printf("Sin memoria\n");
        return 1;
    }
    printf("%s tiene %d anios\n", p->nombre, p->edad);
    persona_destruir(p);
    return 0;
}
```

> **Cuidado.** El `+ 1` en `strlen(s) + 1` es el error más repetido con cadenas. `strlen` no cuenta el carácter nulo, pero `strcpy` sí lo copia. Sin el `+ 1`, se escribe un byte fuera del bloque y el fallo puede aparecer mucho tiempo después.

## 11. Colecciones de estructuras

Para manejar varias estructuras hay dos organizaciones posibles, y se distinguen por lo que contiene el arreglo.

### Opción A: un arreglo de estructuras

Un solo bloque contiene las estructuras una después de otra. Cada `grupo[i]` **es** una estructura, por eso se accede a sus campos con punto.

**Listado 11.1** Arreglo contiguo de Alumno (usa la definición del Listado 9.1)

```c
int main(void)
{
    Alumno *grupo;
    size_t n = 3;
    size_t i;

    grupo = calloc(n, sizeof(Alumno));
    if (grupo == NULL) return 1;

    for (i = 0; i < n; i++) {
        strcpy(grupo[i].nombre, "Sin nombre");
        grupo[i].edad = 18 + (int)i;
        grupo[i].promedio = 8.0f;
    }

    for (i = 0; i < n; i++) {
        imprimir_alumno(&grupo[i]);
    }

    free(grupo);                 /* un solo free para todo */
    return 0;
}
```

### Opción B: un arreglo de punteros a estructuras

El arreglo guarda únicamente direcciones, y cada estructura se reserva por separado. Cada `grupo[i]` **apunta** a una estructura, así que se usa `->`.

```text
  grupo (monton)           cada Persona en su propio bloque
 +--------+
 |   -----+-------------> [ Persona 0 ]
 +--------+
 |   -----+-------------> [ Persona 1 ]
 +--------+
 |   -----+-------------> [ Persona 2 ]
 +--------+
```

**Listado 11.2** Crear y destruir un grupo de Persona (usa el Listado 10.1)

```c
Persona **crear_grupo(size_t n)
{
    Persona **g;
    size_t i;
    size_t j;

    g = malloc(n * sizeof(Persona *));
    if (g == NULL) return NULL;

    for (i = 0; i < n; i++) {
        g[i] = persona_crear("Anonimo", 18 + (int)i);
        if (g[i] == NULL) {
            for (j = 0; j < i; j++) {      /* deshacer lo ya creado */
                persona_destruir(g[j]);
            }
            free(g);
            return NULL;
        }
    }
    return g;
}

void destruir_grupo(Persona **g, size_t n)
{
    size_t i;

    if (g == NULL) return;
    for (i = 0; i < n; i++) {
        persona_destruir(g[i]);            /* cada elemento */
    }
    free(g);                               /* y por ultimo el arreglo */
}
```

|   | Arreglo de estructuras | Arreglo de punteros |
|---|---|---|
| Bloques en el montón | 1 | n + 1 (más los internos de cada elemento) |
| Acceso a un campo | `grupo[i].edad` | `grupo[i]->edad` |
| Liberación | Un `free` | Un ciclo de `free` y luego uno más |
| Ordenar elementos | Se copian estructuras completas | Solo se intercambian punteros |
| Elementos opcionales | Difícil de representar | Un `NULL` marca un lugar vacío |

Ambas se pueden agrandar con `realloc`. En la opción B solo se mueven las direcciones; las estructuras no cambian de lugar, así que los punteros que otras partes del programa tengan hacia ellas siguen siendo válidos.

## 12. Matrices dinámicas

Una matriz es un arreglo de arreglos, y en memoria dinámica admite dos construcciones.

### Con un arreglo de punteros a filas

Primero se reserva el arreglo de filas y luego cada fila por separado. Se accede con la notación `m[f][c]`, pero hay `filas + 1` bloques que liberar.

**Listado 12.1** Matriz de enteros por filas

```c
int **crear_matriz(size_t filas, size_t cols)
{
    int **m;
    size_t i;
    size_t j;

    m = malloc(filas * sizeof(int *));
    if (m == NULL) return NULL;

    for (i = 0; i < filas; i++) {
        m[i] = calloc(cols, sizeof(int));
        if (m[i] == NULL) {
            for (j = 0; j < i; j++) {
                free(m[j]);
            }
            free(m);
            return NULL;
        }
    }
    return m;
}

void destruir_matriz(int **m, size_t filas)
{
    size_t i;

    if (m == NULL) return;
    for (i = 0; i < filas; i++) {
        free(m[i]);
    }
    free(m);
}
```

### Con un único bloque

Se reservan `filas * cols` elementos seguidos y el índice de la fila `f` y la columna `c` se calcula a mano. Hay una sola reserva y un solo `free`; a cambio, se pierde la notación de doble corchete.

**Listado 12.2** Matriz en un solo bloque

```c
size_t filas = 3;
size_t cols = 4;
int *m;

m = calloc(filas * cols, sizeof(int));
if (m == NULL) return 1;

m[2 * cols + 1] = 7;          /* equivale a la fila 2, columna 1 */

free(m);
```

El bloque único es más sencillo de crear y de liberar, y los datos quedan contiguos en memoria. La versión por filas permite que cada fila tenga un tamaño distinto y se parece más a lo que se escribe con arreglos estáticos.

## 13. Proyecto integrador: un vector que crece

Este programa reúne casi todo lo anterior: una estructura reservada con `malloc`, un arreglo interno que crece con `realloc`, comprobaciones de `NULL` en cada paso y una función de destrucción que libera en el orden correcto.

La estructura guarda tres datos: el puntero al arreglo, cuántos elementos hay (`tamano`) y cuántos caben (`capacidad`). Así, el arreglo ya no tiene que andar acompañado por un `n` suelto.

**Listado 13.1** Vector dinámico de enteros

```c
#include <stdio.h>
#include <stdlib.h>

#define CAPACIDAD_INICIAL 4

typedef struct {
    int *datos;
    size_t tamano;        /* elementos en uso   */
    size_t capacidad;     /* elementos que caben */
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

/* Devuelve 1 si agrego el valor, 0 si no hubo memoria. */
int vector_agregar(Vector *v, int valor)
{
    int *tmp;
    size_t nueva;

    if (v->tamano == v->capacidad) {
        nueva = v->capacidad * 2;
        tmp = realloc(v->datos, nueva * sizeof(int));
        if (tmp == NULL) return 0;       /* v->datos sigue intacto */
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
    free(v->datos);                      /* primero lo de adentro */
    free(v);
}

int main(void)
{
    Vector *v;
    size_t i;
    int k;

    v = vector_crear();
    if (v == NULL) {
        printf("Sin memoria\n");
        return 1;
    }

    for (k = 1; k <= 10; k++) {
        if (!vector_agregar(v, k * k)) {
            printf("Sin memoria\n");
            vector_destruir(v);
            return 1;
        }
    }

    printf("tamano=%lu capacidad=%lu\n",
           (unsigned long)v->tamano, (unsigned long)v->capacidad);
    for (i = 0; i < v->tamano; i++) {
        printf("%d ", v->datos[i]);
    }
    printf("\n");

    vector_destruir(v);
    return 0;
}
```

**Salida esperada**

```text
tamano=10 capacidad=16
1 4 9 16 25 36 49 64 81 100
```

La capacidad final es 16 porque el vector empezó en 4 y se duplicó dos veces (4, 8, 16) al llegar al quinto y al noveno elemento.

> **Prueba esto.** Compila con `-g`, ejecuta con `valgrind --leak-check=full` y confirma que el reporte dice `All heap blocks were freed`. Luego comenta la línea `free(v->datos);` en `vector_destruir` y vuelve a ejecutar para ver cómo se reporta una fuga.

## 14. Cómo encontrar errores de memoria

Los errores de memoria rara vez se muestran donde ocurren. Un `free` de más puede reventar el programa tres funciones después, y una escritura fuera de límites puede pasar desapercibida durante semanas. Por eso se apoyan en herramientas, no solo en la lectura del código.

### Herramientas

- **Advertencias del compilador:** `-Wall -Wextra -ansi -pedantic` detectan variables sin inicializar, falta de `#include` y construcciones que no son ANSI.
- **Valgrind** (Linux y macOS con soporte): `valgrind --leak-check=full ./programa`. Informa fugas, lecturas de memoria no inicializada, accesos fuera del bloque y liberaciones dobles, con la línea del código si se compiló con `-g`.
- **AddressSanitizer:** se activa al compilar con `-fsanitize=address -g` en gcc o clang, y funciona también en muchos entornos Windows con MinGW. Detiene el programa en el momento exacto de un acceso inválido.

### Síntomas frecuentes

| Síntoma | Causa probable | Remedio |
|---|---|---|
| Segmentation fault al leer o escribir | Puntero `NULL` sin verificar, puntero ya liberado o índice fuera de rango | Comprobar `NULL` tras cada reserva; asignar `NULL` después de `free`; revisar las condiciones de los ciclos |
| El consumo de memoria crece sin parar | Fuga: falta algún `free`, o se sobrescribió un puntero | Valgrind con `--leak-check=full`; buscar cada `malloc` y su `free` correspondiente |
| Aborto con `double free detected` | El mismo bloque se liberó dos veces | Definir una sola función dueña de cada bloque; poner `NULL` tras liberar |
| Valores sin sentido en los datos | Lectura sin inicializar, o escritura de más allá del último elemento | Usar `calloc` o inicializar siempre; revisar `n` frente a los índices |
| Datos que desaparecen tras agrandar | Se siguió usando el puntero anterior a `realloc` | Trabajar siempre con el puntero devuelto |
| Cadena con basura al final | Se reservó `strlen(s)` en vez de `strlen(s) + 1` | Agregar el byte del `'\0'` |

### Lista de verificación antes de entregar un programa

1. ¿Cada `malloc`, `calloc` y `realloc` va seguido de una comparación con `NULL`?
2. ¿Cada bloque tiene un `free` y se puede decir, para cada uno, qué función es responsable de liberarlo?
3. ¿Se asigna `NULL` al puntero después de cada `free`?
4. ¿El resultado de `realloc` se guarda primero en un puntero temporal?
5. ¿Los bloques internos de una estructura se liberan antes que la estructura?
6. ¿El programa se ejecutó con Valgrind o con AddressSanitizer sin errores?

## 15. Ejercicios

Están ordenados por dificultad, de modo que cada nivel supone dominado el anterior. En todos, el criterio de éxito es el mismo: el programa produce el resultado correcto y Valgrind no reporta ni errores ni fugas.

### Nivel 1. malloc y free

1. Reserva un `double` con `malloc`, guarda 3.14159 en él, imprímelo y libéralo.
2. Escribe un programa que reserve un `int`, lo libere y a continuación intente leerlo. Ejecútalo con AddressSanitizer y describe qué mensaje aparece.

### Nivel 2. Arreglos dinámicos

1. Pide al usuario `n`, reserva `n` enteros con `calloc`, léelos y calcula el promedio y el máximo.
2. Escribe `int *copiar_arreglo(const int *origen, size_t n)`, que devuelva una copia independiente. Documenta en un comentario quién debe liberarla.
3. Escribe una función que reciba un arreglo dinámico y su tamaño, y lo invierta sin reservar memoria adicional.

### Nivel 3. realloc

1. Lee enteros hasta fin de archivo (`EOF`) con un arreglo que crece. Al terminar, usa `realloc` para ajustar el bloque exactamente al número de elementos leídos.
2. Al vector del Listado 13.1 agrégale `vector_quitar_ultimo` y haz que la capacidad se reduzca a la mitad cuando `tamano` baje de un cuarto de la capacidad. Explica por qué se espera a un cuarto y no a la mitad.
3. Agrega `vector_insertar(v, posicion, valor)`, que desplace los elementos siguientes una posición hacia adelante.

### Nivel 4. Estructuras y colecciones

1. Define `Libro` con título (cadena dinámica), año y número de páginas, junto con `libro_crear` y `libro_destruir`.
2. Crea un arreglo dinámico de punteros a `Libro` y ordénalo por año con `qsort`. Verifica que las estructuras no cambian de dirección durante el ordenamiento.
3. Escribe una función que multiplique dos matrices dinámicas y devuelva una tercera. Define con claridad qué ocurre si las dimensiones no son compatibles.

### Nivel 5. Proyecto

1. Una agenda de contactos con nombre, teléfono y correo, todos de longitud variable. Debe permitir agregar, buscar por nombre y eliminar un contacto, y crecer sin límite fijo. Entrega el programa con el reporte de Valgrind sin fugas.

## 16. Referencia rápida

| Función | Firma | Qué hace | Si falla |
|---|---|---|---|
| `malloc` | `void *malloc(size_t n)` | Reserva `n` bytes sin inicializar | Devuelve `NULL` |
| `calloc` | `void *calloc(size_t c, size_t t)` | Reserva `c` elementos de `t` bytes, en ceros | Devuelve `NULL` |
| `realloc` | `void *realloc(void *p, size_t n)` | Cambia el tamaño del bloque `p` a `n` bytes | Devuelve `NULL`; `p` sigue válido |
| `free` | `void free(void *p)` | Devuelve el bloque `p` al sistema | No aplica; `free(NULL)` no hace nada |

### Plantillas

**Listado 16.1** Reservar un arreglo de n elementos

```c
T *v;

v = malloc(n * sizeof(T));
if (v == NULL) { /* manejar el error */ }
/* ... usar v[0] ... v[n-1] ... */
free(v);
v = NULL;
```

**Listado 16.2** Agrandar un arreglo

```c
T *tmp;

tmp = realloc(v, nuevo_n * sizeof(T));
if (tmp == NULL) { /* v sigue valido: liberar o conservar */ }
else v = tmp;
```

**Listado 16.3** Estructura con un campo dinámico

```c
E *e;

e = malloc(sizeof(E));
if (e == NULL) return NULL;
e->campo = malloc(tam);
if (e->campo == NULL) { free(e); return NULL; }
/* ... usar ... */
free(e->campo);
free(e);
```

---

Siguiente: [Archivos de texto en ANSI C](Archivos-de-texto-en-ANSI-C)
