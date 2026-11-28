# Tower defense: mecánicas

Bloques 1 (núcleo) y 3 (riesgo y recompensa). Ver el índice en [diseno.md](diseno.md).

## Bloque 1: núcleo (cerrado)

### Tablero

Decidido:

- Se juega **siempre en apaisado** (horizontal), en cualquier dispositivo. Al principio se planteó que el tablero fuese vertical u horizontal según el dispositivo, pero se descartó.
- **El tablero es fijo**: cabe entero en la pantalla y no se hace scroll.
- **La forma del recorrido es mixta y cambia según el nivel**: unos niveles tienen carriles rectos, otros son laberínticos y alguno puede modificarse durante la partida.
- **Por dónde entran los enemigos y dónde están las chuches depende de cada nivel.**
- **Una sola defensa por casilla.**
- **Casillas especiales**: hay casillas donde no se puede construir y obstáculos fijos. Algunos obstáculos se pueden destruir; **solo los destruyen los enemigos**.
- **La cuadrícula tiene el mismo tamaño en todo el juego**: cada nivel usa todas sus casillas o solo una parte. Así el arte y la interfaz no cambian entre niveles.

Se decide en el prototipo:

- **Tamaño de la cuadrícula** (filas y columnas). Se probarán varias opciones hasta dar con una que funcione a la vez en teléfono y en PC o consola. Candidatas: 8×14 (propuesta inicial), 7×12 y 6×10. En un teléfono apaisado caben pocas filas de casillas que se puedan tocar con el dedo, así que el móvil es lo que más limita.

### Ataque de los enemigos

Decidido:

- **Los enemigos solo atacan a lo que les corta el paso.** Algunas defensas (como el caballero) se colocan **en el camino** y lo bloquean: los enemigos tienen que pelear con ellas para pasar. Las que están **fuera del camino** (como el arquero, la momia o la linterna) están a salvo.
- **Un enemigo bloqueado se queda parado peleando** hasta destruir la defensa que le corta el paso; no la rodea.
- Si el camino se cierra del todo, atacan a todo con fuerza (ver «Cambios de recorrido»).
- Se descartaron: que ataquen siempre a lo que tengan al lado y que solo ataquen cuando estén encerrados.

Por decidir:

- Qué defensas se pueden colocar en el camino y cuáles fuera (en el prototipo: caballero en el camino; arquero, momia y linterna fuera).

### Cambios de recorrido

Decidido:

- **Se introducen poco a poco**: al principio el recorrido no cambia; más adelante lo cambia el propio nivel en momentos marcados, y más adelante aún el jugador también puede cambiarlo.
- **El jugador cambia el recorrido con las piezas de construcción**, colocándolas para bloquear el paso. Es un segundo uso de esa defensa que aparece cuando se desbloquea la mecánica.
- **Se puede cerrar el camino del todo**, pero entonces los enemigos **empiezan a dañar mucho** tanto a las torres como a los obstáculos. (Sustituye a la propuesta anterior de dejar siempre una salida.)

Pasa a otros bloques:

- Cómo cambia exactamente el recorrido en cada nivel que lo cambia: se define al diseñar ese nivel ([niveles.md](niveles.md)).
- Cuánto más dañan los enemigos con el camino cerrado y a qué atacan primero: bloque 2 ([enemigos.md](enemigos.md)).
- Si algún enemigo especial también puede modificar el recorrido: bloque 2 ([enemigos.md](enemigos.md)).

### Recursos

Decidido:

- Las torres **no se pagan con las chuches** que se defienden.
- El recurso principal se consigue de **dos fuentes**: un **goteo** pequeño y constante con el tiempo, más el **botín** que sueltan los enemigos al derrotarlos.
- **Se empieza cada nivel con algo de recurso** para colocar las primeras defensas.
- **Se puede retirar una defensa** y se recupera **la mitad** de lo que costó. Si estaba madurando, pierde lo acumulado.
- **Pilas** (aceptado «de momento»):
  - Son un segundo recurso, solo para algunos juguetes.
  - **Consumo**: los juguetes a pilas son potentes, pero gastan pila mientras funcionan; si se quedan sin pila, se paran. Contrastan con los de cuerda, que no gastan nada.
  - **Las usan los dos bandos**: hay juguetes a pilas entre los defensores y entre los enemigos.
  - **No gotean**: solo las sueltan algunos enemigos concretos (encaja con juguetes enemigos a pilas).
  - **Hay unos seis tipos de pila**, ligados a los jefes y a sus torres únicas; cada enemigo a pilas suelta su tipo (ver [enemigos.md](enemigos.md)).
  - Descartadas por ahora: pila como potenciador temporal y pila como coste de construcción.

- **Canicas** como recurso principal: ruedan desde un bote volcado (goteo) y los enemigos las sueltan al derrotarlos (botín). Se eligieron frente a migas, pilas y botones.

Pasa al bloque 2 (valores iniciales):

- Cuánto da el goteo, cuánto el botín de cada enemigo y con cuánto se empieza (valores iniciales).
- Pilas: cuánta gasta cada juguete, cómo se recarga un juguete parado y qué enemigos las sueltan.

### Unidades

Decidido:

- **Vida y daño**: en puntos. Referencia: el soldado de plástico tiene 10 de vida.
- **Velocidad**: en casillas por segundo. Referencia: el soldado de plástico va a 0,5.
- **Alcance**: en casillas.
- **Cadencia**: en ataques por segundo.
- **Costes**: en canicas; **lo más barato cuesta 1**.

### Ciclo de juego

Decidido:

- **Se puede pausar en cualquier momento**, y en pausa se puede hacer **todo**: colocar, retirar y consultar fichas.
- **Las oleadas se llaman a mano**: la siguiente oleada no empieza hasta que el jugador la lanza.
- **El goteo de recurso solo corre durante las oleadas**: esperar sin lanzar la siguiente oleada no da recurso.

Para más adelante:

- Un **modo automático** de oleadas.

### Victoria y derrota

Decidido:

- **Se defienden chuches** (antes azúcar).
- **Los enemigos roban chuches y se pueden recuperar**: un enemigo que llega a las chuches coge una parte y huye; si se le derrota durante la huida, las chuches se recuperan.
- **Se gana** al superar la última oleada del nivel.
- **Se pierde** si se quedan sin chuches.
- **Un solo montón de chuches por nivel**, que se ve encoger a medida que roban.
- **El que roba huye por donde vino**, pasando otra vez entre las defensas; si llega a la entrada, esas chuches se pierden.
- **No hay estrellas** (demasiado de juego de móvil). De momento **se guardan los resultados** de cada nivel: las **chuches que quedan** y las **oleadas superadas**.

Pasa al bloque 2:

- Cuántas chuches coge cada enemigo.

## Bloque 3: riesgo y recompensa

### Mecánicas propias (propuestas, falta concretarlas)

- **El cebo**: se coloca un cebo que atrae a los enemigos de los carriles vecinos hacia uno solo. Así se concentra el botín en ese carril, pero también el peligro.
  - Por decidir: alcance (cuántos carriles), duración, coste, si se gasta, si los enemigos lo destruyen, cómo funciona en los niveles laberínticos.
- **Defensas que maduran**: una defensa que aguanta varias oleadas sin recibir daño evoluciona en una versión mucho mejor. Mientras madura es un punto débil que hay que proteger.
  - Cada tipo de torre madura a su manera; ver [defensas.md](defensas.md).

### Otras ideas de riesgo y recompensa (válidas como punto de partida, sin decidir)

- Dejar pasar enemigos: cuanto más se acercan a las chuches, más botín sueltan.
- Defensas que se sobrecargan: disparan más, pero pueden romperse.
- Descartada por ahora: llamar a la siguiente oleada antes de tiempo a cambio de más recursos (las oleadas se llaman a mano).

Por decidir: cuáles de estas entran en el juego.
