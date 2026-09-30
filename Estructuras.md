[tamagochi.pdf](https://github.com/user-attachments/files/32473470/tamagochi.pdf)

[Practica_Arena_Batalla.pdf](https://github.com/user-attachments/files/32861104/Practica_Arena_Batalla.pdf)

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arena de batalla: historias de usuario y backlog</h1>
<p><strong>Proyecto:</strong> Arena de batalla (apuntadores a structs en C)
<strong>Roles:</strong> <em>Jugador</em> (quien usa el programa) y <em>Estudiante-desarrollador</em> (quien lo programa y debe cumplir las reglas de la práctica).
<strong>Sprints:</strong> un sprint por etapa de la práctica. Las historias de las etapas 1 a 3 están detalladas para desarrollo inmediato; las etapas 4 y 5 quedan en el backlog.</p>
<hr>
<h2>Épica 1. Personajes (Etapa 1)</h2>
<h3>HU-01 Crear un personaje</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> tener un héroe con nombre, vida, vida máxima, ataque y defensa, <strong>para</strong> poder usarlo en la arena.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Existe el tipo <code>Personaje</code> con <code>nombre[30]</code>, <code>vida</code>, <code>vida_max</code>, <code>ataque</code> y <code>defensa</code>.</li>
<li>En <code>main</code> se crea un héroe inicializado (por ejemplo <code>{"Aria", 100, 100, 18, 5}</code>).</li>
<li>El programa compila con <code>gcc -Wall -Wextra -o arena arena.c</code> sin advertencias.</li>
</ul>
<h3>HU-02 Acceder a los datos con un apuntador</h3>
<p><strong>Como</strong> estudiante-desarrollador, <strong>quiero</strong> apuntar a un personaje y leer sus campos de varias formas, <strong>para</strong> entender <code>&amp;</code>, <code>*</code> y <code>-&gt;</code>.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Existe un <code>Personaje *p</code> que guarda <code>&amp;heroe</code>.</li>
<li>La vida se imprime con <code>heroe.vida</code>, <code>(*p).vida</code> y <code>p-&gt;vida</code>, y las tres salidas son iguales.</li>
<li>Las dos direcciones impresas con <code>%p</code> (convertidas a <code>void *</code>) son iguales.</li>
</ul>
<h3>HU-03 Mostrar un personaje</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> ver los datos de un personaje en pantalla, <strong>para</strong> conocer su estado.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Existe <code>void mostrar(const Personaje *p)</code> y se llama con <code>&amp;heroe</code>.</li>
<li>Imprime nombre, vida/vida_max, ataque y defensa.</li>
<li>El parámetro es <code>const</code> porque la función solo lee.</li>
<li>Si <code>p</code> es <code>NULL</code>, no falla.</li>
</ul>
<hr>
<h2>Épica 2. Vida del personaje (Etapa 2)</h2>
<h3>HU-04 Limitar un valor a un rango</h3>
<p><strong>Como</strong> estudiante-desarrollador, <strong>quiero</strong> una función <code>limitar</code>, <strong>para</strong> que la vida nunca salga de sus límites.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>limitar(valor, minimo, maximo)</code> devuelve <code>minimo</code> si <code>valor &lt; minimo</code>, <code>maximo</code> si <code>valor &gt; maximo</code> y <code>valor</code> en otro caso.</li>
<li>Se reutiliza en <code>recibir_dano</code> y <code>curar</code>.</li>
</ul>
<h3>HU-05 Recibir daño</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que un personaje pierda vida al ser golpeado, <strong>para</strong> que el combate tenga consecuencias.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>void recibir_dano(Personaje *p, int dano)</code> modifica el struct original; no hay que reasignar.</li>
<li>Llamarla 20 veces seguidas nunca deja la vida por debajo de 0.</li>
<li>Con <code>p == NULL</code> la función no hace nada.</li>
</ul>
<h3>HU-06 Curar</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> recuperar vida, <strong>para</strong> seguir peleando.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>void curar(Personaje *p, int cantidad)</code> modifica el struct original.</li>
<li>Llamarla 20 veces seguidas nunca pasa de <code>vida_max</code>.</li>
<li>Con <code>p == NULL</code> la función no hace nada.</li>
</ul>
<h3>HU-07 Saber si un personaje sigue vivo</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> saber si un personaje puede seguir peleando, <strong>para</strong> decidir cuándo termina el combate.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>int esta_vivo(const Personaje *p)</code> devuelve 1 si <code>vida &gt; 0</code> y 0 en caso contrario.</li>
<li>Con <code>p == NULL</code> devuelve 0.</li>
<li>El parámetro es <code>const</code>.</li>
</ul>
<hr>
<h2>Épica 3. Combate (Etapa 3)</h2>
<h3>HU-08 Atacar a otro personaje</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que un personaje golpee a otro, <strong>para</strong> reducir su vida.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>int atacar(Personaje *atacante, Personaje *defensor)</code> calcula <code>ataque - defensa</code>, con mínimo 1.</li>
<li>Aplica el daño con <code>recibir_dano</code>, imprime el golpe y devuelve el daño.</li>
<li>Cambia el struct original del defensor.</li>
</ul>
<h3>HU-09 Protegerse de ataques inválidos</h3>
<p><strong>Como</strong> estudiante-desarrollador, <strong>quiero</strong> que <code>atacar</code> rechace entradas inválidas, <strong>para</strong> que el programa no se caiga.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>atacar(NULL, &amp;orco)</code> y <code>atacar(&amp;aria, NULL)</code> devuelven 0 y el programa sigue funcionando.</li>
<li><code>atacar(&amp;aria, &amp;aria)</code> no hace nada y devuelve 0.</li>
<li>La verificación de <code>NULL</code> ocurre antes de usar <code>-&gt;</code>.</li>
</ul>
<h3>HU-10 Combate uno contra uno por turnos</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> ver un combate por turnos entre dos personajes, <strong>para</strong> saber quién gana.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Existen dos personajes (por ejemplo Aria y Orco) y dos apuntadores, <code>turno</code> y <code>otro</code>.</li>
<li>Después de cada golpe se intercambian los apuntadores (no los structs).</li>
<li>El ciclo termina cuando alguno muere.</li>
<li>Al terminar hay exactamente un ganador vivo y su nombre se anuncia en pantalla.</li>
</ul>
<hr>
<h2>Épica 4. Armas (Etapa 4)</h2>
<h3>HU-11 Crear la armería</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> tener varias armas disponibles, <strong>para</strong> elegir con cuál pelear.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Existe el tipo <code>Arma</code> con <code>nombre[20]</code>, <code>ataque</code> (bonus) y <code>durabilidad</code>.</li>
<li><code>Personaje</code> tiene el campo <code>Arma *arma;</code> al final, y todos los inicializadores lo dejan en <code>NULL</code>.</li>
<li>En <code>main</code> hay un <code>Arma armeria[3]</code> con una espada, un hacha y una daga.</li>
</ul>
<h3>HU-12 Equipar y desequipar</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> equipar un arma a un personaje, <strong>para</strong> aumentar su ataque.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>void equipar(Personaje *p, Arma *a)</code> guarda en <code>p-&gt;arma</code> la dirección del arma.</li>
<li><code>equipar(&amp;p, NULL)</code> desequipa el arma.</li>
<li>Dos personajes pueden apuntar a la misma arma.</li>
</ul>
<h3>HU-13 Calcular el ataque total</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que el arma sume bonus al ataque, <strong>para</strong> que equiparla valga la pena.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>int ataque_total(const Personaje *p)</code> suma el bonus del arma solo si hay arma y su durabilidad es mayor que 0.</li>
<li>Un personaje sin arma (<code>NULL</code>) pelea sin errores.</li>
<li><code>atacar</code> usa <code>ataque_total</code>.</li>
</ul>
<h3>HU-14 Desgaste y rotura del arma</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que las armas se desgasten, <strong>para</strong> que el combate sea más estratégico.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Cada golpe baja 1 la durabilidad del arma del atacante.</li>
<li>Al llegar a 0 se imprime que el arma se rompió.</li>
<li>Un arma rota deja de dar bonus a <strong>todos</strong> los que la comparten.</li>
</ul>
<hr>
<h2>Épica 5. Equipos (Etapa 5)</h2>
<h3>HU-15 Crear y mostrar equipos</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> un equipo de tres héroes y otro de tres monstruos, <strong>para</strong> pelear en grupo.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>En <code>main</code> existen <code>Personaje heroes[3]</code> y <code>Personaje monstruos[3]</code>.</li>
<li><code>mostrar_equipo(const Personaje *equipo, int n)</code> recorre con apuntador y sin usar <code>[]</code>.</li>
</ul>
<h3>HU-16 Contar vivos</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> saber cuántos integrantes siguen vivos, <strong>para</strong> saber si mi equipo sigue en pie.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>int contar_vivos(const Personaje *equipo, int n)</code> devuelve el número correcto, incluido 0.</li>
</ul>
<h3>HU-17 Elegir al objetivo más débil</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que el programa encuentre al enemigo vivo con menos vida, <strong>para</strong> atacarlo primero.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>Personaje *mas_debil(Personaje *equipo, int n)</code> devuelve la dirección del vivo con menos vida.</li>
<li>Devuelve <code>NULL</code> si todos murieron, y <code>main</code> lo verifica antes de atacar.</li>
<li>Atacar al objetivo devuelto cambia el arreglo original de <code>main</code>.</li>
<li>Al recorrer de atrás hacia adelante el programa sigue funcionando.</li>
</ul>
<h3>HU-18 Curar a todo el equipo</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> curar a todo el equipo a la vez, <strong>para</strong> recuperarlo entre combates.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>void curar_equipo(Personaje *equipo, int n, int cantidad)</code> usa <code>curar</code> con cada integrante.</li>
<li>Nadie supera su <code>vida_max</code>.</li>
</ul>
<hr>
<h2>Historias transversales (aplican a todas las etapas)</h2>
<h3>HU-19 Compilación limpia</h3>
<p><strong>Como</strong> estudiante-desarrollador, <strong>quiero</strong> compilar sin advertencias, <strong>para</strong> cumplir la regla de la práctica.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li><code>gcc -Wall -Wextra -o arena arena.c</code> no muestra ninguna advertencia.</li>
</ul>
<h3>HU-20 Cumplir las reglas de apuntadores</h3>
<p><strong>Como</strong> estudiante-desarrollador, <strong>quiero</strong> respetar las reglas de la práctica, <strong>para</strong> que mi código sea correcto y aprobable.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>No hay variables globales.</li>
<li>Toda función que modifica un personaje o un arma recibe un apuntador; ninguna devuelve el struct para "actualizarlo".</li>
<li>Toda función que solo lee lleva <code>const</code>.</li>
<li>Se pasa la lista "Comprueba que" de una etapa antes de empezar la siguiente.</li>
</ul>
<h3>HU-21 (Opcional) Oleadas de monstruos</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> enfrentar oleadas de monstruos cada vez más fuertes, <strong>para</strong> tener un reto progresivo.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Al vencer una oleada aparece otra con monstruos de mayor ataque y vida.</li>
<li>El equipo se cura con <code>curar_equipo</code> entre oleadas.</li>
<li>El juego termina cuando mueren todos los héroes.</li>
</ul>
<hr>
<h1>Product Backlog</h1>
<p>Puntos de historia en escala Fibonacci, estimados para un alumno con poca experiencia en apuntadores.</p>

Orden | ID | Historia | Etapa / Sprint | Prioridad | Puntos | Estado
-- | -- | -- | -- | -- | -- | --
1 | HU-19 | Compilación limpia | Todos | Must | 1 | Continuo
2 | HU-20 | Cumplir las reglas de apuntadores | Todos | Must | 2 | Continuo
3 | HU-01 | Crear un personaje | 1 / Sprint 1 | Must | 2 | Hecho (código entregado)
4 | HU-02 | Acceder a los datos con un apuntador | 1 / Sprint 1 | Must | 3 | Hecho (código entregado)
5 | HU-03 | Mostrar un personaje | 1 / Sprint 1 | Must | 2 | Hecho (código entregado)
6 | HU-04 | Limitar un valor a un rango | 2 / Sprint 2 | Must | 2 | Hecho (código entregado)
7 | HU-05 | Recibir daño | 2 / Sprint 2 | Must | 3 | Hecho (código entregado)
8 | HU-06 | Curar | 2 / Sprint 2 | Must | 2 | Hecho (código entregado)
9 | HU-07 | Saber si sigue vivo | 2 / Sprint 2 | Must | 2 | Hecho (código entregado)
10 | HU-08 | Atacar a otro personaje | 3 / Sprint 3 | Must | 5 | Hecho (código entregado)
11 | HU-09 | Protegerse de ataques inválidos | 3 / Sprint 3 | Must | 3 | Hecho (código entregado)
12 | HU-10 | Combate uno contra uno por turnos | 3 / Sprint 3 | Must | 5 | Hecho (código entregado)
13 | HU-11 | Crear la armería | 4 / Sprint 4 | Must | 3 | Pendiente
14 | HU-12 | Equipar y desequipar | 4 / Sprint 4 | Must | 3 | Pendiente
15 | HU-13 | Calcular el ataque total | 4 / Sprint 4 | Must | 3 | Pendiente
16 | HU-14 | Desgaste y rotura del arma | 4 / Sprint 4 | Must | 5 | Pendiente
17 | HU-15 | Crear y mostrar equipos | 5 / Sprint 5 | Must | 3 | Pendiente
18 | HU-16 | Contar vivos | 5 / Sprint 5 | Must | 2 | Pendiente
19 | HU-17 | Elegir al objetivo más débil | 5 / Sprint 5 | Must | 5 | Pendiente
20 | HU-18 | Curar a todo el equipo | 5 / Sprint 5 | Should | 2 | Pendiente
21 | HU-21 | Oleadas de monstruos (opcional) | Después del Sprint 5 | Could | 8 | Pendiente


<p><strong>Total de puntos (HU-01 a HU-18):</strong> 55 (Sprints 1 a 3: 29; Sprints 4 y 5: 26).</p>
<h2>Definición de "Hecho" (DoD)</h2>
<ol>
<li>Compila con <code>gcc -Wall -Wextra</code> sin advertencias.</li>
<li>No usa variables globales.</li>
<li>Los parámetros de solo lectura llevan <code>const</code>.</li>
<li>Los apuntadores que pueden ser <code>NULL</code> se verifican antes de usar <code>-&gt;</code>.</li>
<li>Se cumplen todos los criterios de aceptación de la historia y la lista "Comprueba que" de la etapa.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>