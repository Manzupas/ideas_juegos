# Tower defense: niveles y oleadas

Bloque 4. Ver el índice en [diseno.md](diseno.md).

Decidido:

- **Los niveles no son puzles**: no hay una solución concreta que encontrar.
- **Los niveles se diseñan a mano.**
- **Progresión del recorrido**: primeros niveles con recorrido fijo, después niveles en los que el recorrido cambia solo, y más adelante niveles en los que el jugador puede cambiarlo (ver [mecanicas.md](mecanicas.md)).

Propuesta:

- Un **modo de juego con mapas procedurales**, aparte de los niveles.

## Prototipo

Decidido:

- **El prototipo tiene un solo nivel, con dos apariciones de jefe.**
- **Es el mismo jefe las dos veces** (un jefe puede aparecer varias veces).
- Flujo propuesto: el jefe aparece a mitad del nivel; al derrotarlo se desbloquea su torre única, que se usa en lo que queda de nivel; el jefe vuelve a aparecer al final.

## Por decidir

- Estructura: cuántos niveles, si hay mundos o zonas.
- Oleadas: cuántas por nivel, cómo se componen, cuánto dura cada una y qué pasa entre oleadas.
- Progresión: qué defensas y enemigos se desbloquean en cada nivel.
- Curva de dificultad.
- En cada nivel que cambia de recorrido: cómo y cuándo cambia.
- Cuánto da el goteo de canicas y con cuántas se empieza (valores iniciales).
- Modos de juego además del principal (procedural, sin fin, retos…).
- Si se guarda el progreso y qué se guarda.

## Economía del nivel del prototipo (propuesta de valores iniciales)

- **Chuches al empezar**: 20.
- **Canicas al empezar**: 4.
- **Goteo**: 1 canica cada 10 s, solo durante las oleadas.
- **Retirar una defensa**: devuelve la mitad del coste redondeando hacia abajo (el arquero no devuelve nada).
