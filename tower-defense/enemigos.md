# Tower defense: enemigos

Bloque 2, junto con [defensas.md](defensas.md). Ver el índice en [diseno.md](diseno.md).

Decidido:

- **Los enemigos son los juguetes de otro niño** (sustituyen a los bichos de la idea inicial); ver [ambientacion.md](ambientacion.md).

## Cuántos

Decidido:

- **Conjunto base: 3 enemigos y 1 jefe.** Es lo primero que se define e implementa.
- **Juego completo: unos 20 enemigos** (número aproximado), más variados. Se irán definiendo según lo que pida el juego.

## Conjunto base (propuesta)

- **Básico**: vida y velocidad normales; la referencia para equilibrar.
- **Ladrón rápido**: poca vida, va directo a las chuches y huye deprisa. Pone a prueba el robo y la recuperación.
- **Golpeador**: lento y resistente, pega fuerte a las defensas. Pone a prueba la fragilidad de los de cuerda y el muro.
- **Jefe**: grande y lento, roba muchas chuches de golpe y pega fuerte. **Va a pilas** (ver abajo).

## Jefes a pilas (propuesta del usuario, sin decidir)

- **Los jefes van a pilas**, y hay **distintos tipos de pila** (cada jefe usa una).
- **Derrotar a un jefe desbloquea una torre única** que funciona con la pila específica de ese jefe.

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
