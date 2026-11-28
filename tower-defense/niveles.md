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

- **El prototipo tiene un solo nivel, con dos jefes.**

Por decidir:

- Si el primer jefe aparece a mitad del nivel y su torre única se puede usar en lo que queda de nivel, hasta el segundo jefe.
- Si los dos jefes son distintos (con distinto tipo de pila) o el mismo.

## Por decidir

- Estructura: cuántos niveles, si hay mundos o zonas.
- Oleadas: cuántas por nivel, cómo se componen, cuánto dura cada una y qué pasa entre oleadas.
- Progresión: qué defensas y enemigos se desbloquean en cada nivel.
- Curva de dificultad.
- En cada nivel que cambia de recorrido: cómo y cuándo cambia.
- Cuánto da el goteo de canicas y con cuántas se empieza (valores iniciales).
- Modos de juego además del principal (procedural, sin fin, retos…).
- Si se guarda el progreso y qué se guarda.
