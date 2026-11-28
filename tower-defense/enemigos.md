# Tower defense: enemigos

Bloque 2, junto con [defensas.md](defensas.md). Ver el índice en [diseno.md](diseno.md).

Decidido:

- **Los enemigos son los juguetes de temática militar de otro niño**, más algunos **monstruos** (familia compartida con el jugador) (sustituyen a los bichos de la idea inicial); ver [ambientacion.md](ambientacion.md).

## Cuántos

Decidido:

- **Conjunto base: 3 enemigos y 1 jefe.** Es lo primero que se define e implementa.
- **Juego completo: unos 20 enemigos** (número aproximado), más variados. Se irán definiendo según lo que pida el juego.

## Conjunto base (prototipo)

Decidido:

- **Soldado de plástico** (militar).
- **Soldado con escudo** (militar): duro. Sustituye al camión de transporte, que queda para después del prototipo.
- **Blandiblú** (monstruo, familia compartida).
- **El jefe va a pilas** y aparece dos veces en el nivel del prototipo.
- **El jefe del prototipo es un tanque pequeño** (se descartó un tanque grande).
- Sustituye a la propuesta anterior (básico, ladrón rápido y golpeador).

Por decidir:

- Papeles (propuesta): el **soldado de plástico** es el enemigo básico; el **soldado con escudo** es muy resistente de frente (las flechas le hacen poco) y hay que pararlo cuerpo a cuerpo o atraparlo; el **blandiblú** se divide al golpearlo.
- Idea de diseño (propuesta): cada defensa del prototipo es la mejor contra un enemigo: arquero contra soldado, caballero contra soldado con escudo, momia contra blandiblú (lo atrapa sin golpearlo, así no se divide).
- **El jefe usa pilas AA** (decidido); las C y D quedan para jefes más grandes.

## Jefes a pilas

Decidido:

- **Los jefes van a pilas**, y hay **distintos tipos de pila**: los de pilas reales (AAA, AA, C, D, 9 V y de botón), unos **seis tipos**. Cada jefe usa uno, así que hay **unos seis jefes**.
- **Derrotar a un jefe desbloquea para siempre una torre única** que funciona con la pila de ese jefe.
- **El jefe suelta pilas de su tipo** al derrotarlo; así se alimenta su torre única. Un mismo jefe puede aparecer varias veces. (Sustituye a la idea anterior de que el jefe solo desbloqueaba la torre.)
- Los demás enemigos a pilas también sueltan su tipo, según su tamaño (los pequeños, AAA o de botón; los grandes, C o D).
- **El jefe del conjunto base ya va a pilas** y desbloquea su torre única.
- **El prototipo tiene un jefe que aparece dos veces** en su único nivel (ver [niveles.md](niveles.md)).

## Plantilla de ficha

Cada juguete enemigo tiene esta ficha. Los números son **valores iniciales**.

| Campo | Valor |
|-------|-------|
| Papel | |
| Vida | |
| Velocidad | |
| Daño a defensas | |
| Cuántas chuches se lleva | |
| Comportamiento | |
| Botín | |
| Aparece desde | |

## Por decidir

- Cuáles son los 3 enemigos y el jefe del conjunto base.
- Si hay enemigos especiales (voladores, que saltan defensas, que cambian de carril, jefes…).
- Cómo afecta el cebo a cada enemigo.
- Cuántas chuches coge cada uno.
- Cuánto más dañan con el camino cerrado y a qué atacan primero.
- Si algún enemigo especial puede modificar el recorrido (propuesta).
- Qué enemigos sueltan pilas y cuánto botín de canicas da cada uno.

## Fichas del prototipo (propuesta de valores iniciales)

| | Soldado de plástico | Soldado con escudo | Blandiblú | Tanque pequeño (jefe) |
|---|---|---|---|---|
| Bando | Militar | Militar | Monstruo | Militar |
| Vida | 10 | 30 | 16 (grande) | 150 |
| Velocidad | 0,5 | 0,35 | 0,4 | 0,25 |
| Daño a defensas | 2 | 3 | 1 | 10 |
| Cadencia | 1 | 1 | 1 | 0,5 |
| Chuches que roba | 1 | 1 | 1 por trozo | 5 |
| Botín | 1 canica, 1 de cada 4 veces | 1 canica | 1 canica (solo el grande) | 5 canicas y 3 pilas AA |
| Especial | — | De frente, el daño a distancia se reduce al 25 %; cuerpo a cuerpo, normal | Cada golpe lo divide en dos trozos con la vida repartida; tres tamaños (grande, mediano, pequeño) | Aparece dos veces en el nivel |
