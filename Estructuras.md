[tamagochi.pdf](https://github.com/user-attachments/files/32473470/tamagochi.pdf)

[Practica_Arena_Batalla.pdf](https://github.com/user-attachments/files/32861104/Practica_Arena_Batalla.pdf)

[PSP_1_Estimacion_Arena_Batalla_Etapas_1-3.docx](https://github.com/user-attachments/files/32872796/PSP_1_Estimacion_Arena_Batalla_Etapas_1-3.docx)

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arena de batalla: historias de usuario y backlog</h1>
<p><strong>Usuario:</strong> el jugador. Todas las historias describen lo que el jugador ve y hace en el videojuego: un equipo de tres héroes pelea contra oleadas de monstruos cada vez más fuertes.</p>
<hr>
<h2>Etapa 1. Mi héroe</h2>
<h3>HU-01 Tener un héroe</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> contar con un héroe con nombre, vida, ataque y defensa, <strong>para</strong> poder entrar a la arena.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Mi héroe tiene un nombre (por ejemplo, Aria).</li>
<li>Empieza con la vida llena (100 de 100), ataque 18 y defensa 5.</li>
</ul>
<h3>HU-02 Ver las estadísticas de un personaje</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> ver en pantalla los datos de un personaje, <strong>para</strong> saber cómo está antes de pelear.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Se muestran el nombre, la vida actual y la vida máxima (por ejemplo, 100/100), el ataque y la defensa.</li>
<li>Puedo ver los datos de cualquier personaje, sea héroe o monstruo.</li>
<li>Ver los datos no cambia nada del personaje.</li>
</ul>
<hr>
<h2>Etapa 2. La vida del personaje</h2>
<h3>HU-03 Perder vida al recibir un golpe</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que mi personaje pierda vida cuando lo golpean, <strong>para</strong> que el combate tenga consecuencias.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Si recibe 30 de daño con 100 de vida, le quedan 70.</li>
<li>La vida nunca baja de 0, por más golpes que reciba.</li>
<li>El cambio se nota de inmediato en el personaje.</li>
</ul>
<h3>HU-04 Recuperar vida</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> curar a mi personaje, <strong>para</strong> poder seguir peleando.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Al curar, su vida sube la cantidad indicada.</li>
<li>La vida nunca supera su vida máxima, por más curaciones que reciba.</li>
</ul>
<h3>HU-05 Saber si sigo vivo</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que el juego sepa si un personaje sigue vivo, <strong>para</strong> que la pelea termine cuando alguien muere.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Un personaje con más de 0 de vida está vivo.</li>
<li>Un personaje con 0 de vida está muerto.</li>
</ul>
<hr>
<h2>Etapa 3. Combate uno contra uno</h2>
<h3>HU-06 Golpear a un enemigo</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que mi personaje ataque a un enemigo, <strong>para</strong> reducirle la vida.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>El daño es el ataque del atacante menos la defensa del enemigo.</li>
<li>Siempre se hace al menos 1 de daño, aunque la defensa sea muy alta.</li>
<li>El juego muestra un mensaje como "Aria golpea a Orco por 15 de daño".</li>
<li>La vida del enemigo baja de verdad.</li>
</ul>
<h3>HU-07 Que el juego no falle con ataques imposibles</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que el juego no se detenga si intento un ataque que no tiene sentido, <strong>para</strong> no perder mi partida.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Si un personaje intenta atacarse a sí mismo, no pasa nada y no se hace daño.</li>
<li>Si intento atacar a nadie (no hay enemigo), no pasa nada y el juego sigue funcionando.</li>
</ul>
<h3>HU-08 Pelear por turnos hasta que haya un ganador</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> un combate por turnos entre mi héroe y un monstruo, <strong>para</strong> ver quién gana.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Los dos se turnan para atacar: primero uno, luego el otro.</li>
<li>El combate termina cuando alguno muere.</li>
<li>Al final queda exactamente un ganador vivo y su nombre aparece en pantalla.</li>
</ul>
<hr>
<h2>Etapa 4. Armas</h2>
<h3>HU-09 Tener una armería</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que haya varias armas disponibles, <strong>para</strong> elegir con cuál pelear.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Hay tres armas: una espada, un hacha y una daga.</li>
<li>Cada arma tiene nombre, bonus de ataque y durabilidad (cuántos golpes aguanta).</li>
<li>Al empezar, ningún personaje tiene arma.</li>
</ul>
<h3>HU-10 Equiparme y quitarme un arma</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> equipar un arma a mi personaje o quitársela, <strong>para</strong> decidir cómo pelear.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Puedo equipar cualquiera de las armas de la armería.</li>
<li>Puedo quitar el arma y mi personaje sigue peleando sin ella.</li>
<li>Dos personajes pueden usar la misma arma al mismo tiempo.</li>
</ul>
<h3>HU-11 Pegar más fuerte con un arma</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que el arma me dé más ataque, <strong>para</strong> que valga la pena equiparla.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Con arma, mi ataque es mi ataque base más el bonus del arma.</li>
<li>Sin arma, peleo con mi ataque base y todo funciona igual.</li>
</ul>
<h3>HU-12 Que las armas se desgasten y se rompan</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que las armas se gasten con el uso, <strong>para</strong> que el combate sea más estratégico.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Cada golpe que doy con el arma le quita 1 de durabilidad.</li>
<li>Cuando llega a 0, el juego avisa que el arma se rompió.</li>
<li>Un arma rota ya no da bonus.</li>
<li>Si dos personajes comparten un arma y se rompe, ninguno de los dos recibe el bonus.</li>
</ul>
<hr>
<h2>Etapa 5. Equipos</h2>
<h3>HU-13 Ver a todo mi equipo y al enemigo</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> ver a los tres héroes y a los tres monstruos, <strong>para</strong> conocer el estado de toda la batalla.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Se muestran los datos de cada integrante de un equipo, uno por uno.</li>
<li>Hay un equipo de tres héroes y uno de tres monstruos.</li>
</ul>
<h3>HU-14 Saber cuántos siguen vivos</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> saber cuántos integrantes de un equipo siguen vivos, <strong>para</strong> saber si estoy ganando.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>El juego indica la cantidad correcta de vivos, incluso si es 0.</li>
</ul>
<h3>HU-15 Atacar al enemigo más débil</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> que el juego me señale al enemigo vivo con menos vida, <strong>para</strong> eliminarlo primero.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>El objetivo es el monstruo vivo con menos vida.</li>
<li>Al atacarlo, su vida baja de verdad en la batalla.</li>
<li>Si todos los monstruos murieron, el juego lo detecta y no intenta atacar a nadie.</li>
</ul>
<h3>HU-16 Curar a todo mi equipo</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> curar a todo mi equipo a la vez, <strong>para</strong> recuperarlo entre combates.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Todos los héroes recuperan vida al mismo tiempo.</li>
<li>Ninguno pasa de su vida máxima.</li>
</ul>
<h3>HU-17 (Opcional) Oleadas de monstruos</h3>
<p><strong>Como</strong> jugador, <strong>quiero</strong> enfrentar oleadas de monstruos cada vez más fuertes, <strong>para</strong> tener un reto que crece.</p>
<p><strong>Criterios de aceptación</strong></p>
<ul>
<li>Al vencer una oleada aparece otra más fuerte.</li>
<li>El juego termina cuando mueren todos mis héroes.</li>
</ul>
<hr>
<h1>Backlog (resumen)</h1>

ID | Historia | Etapa | Prioridad
-- | -- | -- | --
HU-01 | Tener un héroe | 1 | Alta
HU-02 | Ver las estadísticas de un personaje | 1 | Alta
HU-03 | Perder vida al recibir un golpe | 2 | Alta
HU-04 | Recuperar vida | 2 | Alta
HU-05 | Saber si sigo vivo | 2 | Alta
HU-06 | Golpear a un enemigo | 3 | Alta
HU-07 | Que el juego no falle con ataques imposibles | 3 | Alta
HU-08 | Pelear por turnos hasta que haya un ganador | 3 | Alta
HU-09 | Tener una armería | 4 | Media
HU-10 | Equiparme y quitarme un arma | 4 | Media
HU-11 | Pegar más fuerte con un arma | 4 | Media
HU-12 | Que las armas se desgasten y se rompan | 4 | Media
HU-13 | Ver a todo mi equipo y al enemigo | 5 | Media
HU-14 | Saber cuántos siguen vivos | 5 | Media
HU-15 | Atacar al enemigo más débil | 5 | Media
HU-16 | Curar a todo mi equipo | 5 | Baja
HU-17 | Oleadas de monstruos (opcional) | Extra | Baja

</body></html><!--EndFragment-->
</body>
</html>