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

## Campaña

Decidido:

- **Se define primero el primer mundo**; el tamaño total de la campaña (cuántos mundos y cuántos niveles) se decide después, cuando se vea cómo funciona.
- Descartada de momento: una campaña de 6 mundos de 5 niveles, un mundo por jefe y tipo de pila.

## Mundo 1

Decidido:

- **El mundo 1 reparte el contenido del prototipo en varios niveles** y presenta los juguetes de uno en uno, como un tutorial que no lo parece. El nivel del prototipo es una versión condensada de este mundo.
- **En el mundo 1 el recorrido es siempre fijo** (los cambios de recorrido llegan más tarde).

| Nivel | Defensas disponibles | Enemigos | Qué se aprende |
|---|---|---|---|
| 1 | Arquero | Soldado | Colocar defensas y lanzar oleadas |
| 2 | + Caballero | + Soldado con escudo | Bloquear el camino; los rangos del caballero |
| 3 | + Momia | + Blandiblú | Que no todo se resuelve a golpes |
| 4 | Todas | Todos | Combinarlo todo, más difícil, sin novedades |
| 5 | Todas | Todos + **jefe** (tanque pequeño, pilas AA) | El jefe; al derrotarlo se consigue la **linterna** para el mundo 2 |

Por decidir:

- Recorrido de cada nivel.
- Oleadas de cada nivel.

## Por decidir

- Estructura: cuántos niveles, si hay mundos o zonas.
- Oleadas: cuántas por nivel, cómo se componen, cuánto dura cada una y qué pasa entre oleadas.
- Progresión: qué defensas y enemigos se desbloquean en cada nivel.
- Curva de dificultad.
- En cada nivel que cambia de recorrido: cómo y cuándo cambia.
- Cuánto da el goteo de canicas y con cuántas se empieza (valores iniciales).
- Modos de juego además del principal (procedural, sin fin, retos…).
- Si se guarda el progreso y qué se guarda.

## Economía del nivel del prototipo (valores iniciales aceptados)

- **Chuches al empezar**: 20.
- **Canicas al empezar**: 4.
- **Goteo**: 1 canica cada 10 s, solo durante las oleadas.
- **Retirar una defensa**: devuelve la mitad del coste redondeando hacia abajo (el arquero no devuelve nada).

## Nivel del prototipo (decidido; los números son valores iniciales)

### Recorrido

- **Recorrido fijo** (es el primer nivel; los cambios de recorrido llegan más tarde).
- **Tres carriles rectos** separados por **filas construibles**: de arriba abajo, fila construible, carril, fila construible, carril, fila construible, carril, fila construible (7 filas). Los enemigos entran por la derecha y las chuches están a la izquierda.
- El caballero se coloca **en un carril**; el arquero, la momia y la linterna, **en las filas construibles**. Con alcance 3, un arquero llega a los dos carriles que tiene al lado.

### Oleadas

Los enemigos salen de uno en uno cada 2 s, repartidos entre los tres carriles.

| Oleada | Enemigos |
|---|---|
| 1 | 6 soldados |
| 2 | 10 soldados |
| 3 | 8 soldados, 2 con escudo |
| 4 | 6 soldados, 2 con escudo y **el jefe** |
| 5 | 10 soldados, 2 blandiblús |
| 6 | 8 soldados, 4 con escudo, 2 blandiblús |
| 7 | 12 soldados, 3 con escudo, 3 blandiblús |
| 8 | 10 soldados, 4 con escudo, 2 blandiblús y **el jefe** |

- Al derrotar al jefe de la oleada 4 se desbloquea la **linterna** y se consiguen sus primeras pilas.
- **La linterna se enciende y apaga a mano** (también en pausa) para ahorrar pila.
