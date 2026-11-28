# Tower defense: defensas

Bloque 2, junto con [enemigos.md](enemigos.md). Ver el índice en [diseno.md](diseno.md).

Los defensores son **juguetes de temática castillo** de un niño, más algunos **monstruos** (familia compartida con el rival); los enemigos, juguetes de otro (ver [ambientacion.md](ambientacion.md)).

## Cuántas

Decidido:

- **Conjunto base: 3 defensas.** Es lo primero que se define e implementa.
- **Juego completo: unas 10 defensas** (número aproximado), más variadas. Se irán definiendo según lo que pida el juego.

## Conjunto base (propuesta)

Las tres que maduran: **juguete de cuerda** (atacante frágil), **piezas de construcción** (muro) y **soldadito** (equilibrada), más **la torre única del jefe base** (decidido). El cebo entraría en la siguiente tanda.

## Torres únicas de jefe

Decidido:

- Cada jefe derrotado desbloquea **para siempre** una **torre única** que funciona con **la pila específica de ese jefe**. Unas seis en total, una por tipo de pila. Ver [enemigos.md](enemigos.md).
- **El conjunto base incluye una torre única**: la del jefe base.

## Plantilla de ficha

Cada defensa tiene esta ficha. Los números son **valores iniciales**.

| Campo | Valor |
|-------|-------|
| Papel | |
| Coste | |
| Vida | |
| Daño | |
| Alcance | |
| Cadencia | |
| Cómo madura | |
| Versión madura | |
| Se desbloquea en | |

## Tipos que maduran (propuestos; el usuario quiere los tres, falta concretarlos)

### Juguetes de cuerda

- **Papel: atacante frágil.**
- Acumulan cuerda mientras nadie los toca y atacan más fuerte; si un enemigo los golpea, pierden la cuerda y vuelven a empezar.
- Les conviene estar lejos de los enemigos, por eso se combinan con el cebo.

### Piezas de construcción

- **Papel: muro.**
- Por cada oleada que aguantan se les añade un bloque, hasta convertirse en una torre o un castillo.
- Basta con que aguanten la oleada, aunque reciban golpes.

### Soldaditos

- **Papel: torre equilibrada.**
- Suben de rango (cabo, sargento, general…) por cada oleada que sobreviven.
- Pueden recibir daño, pero si los destruyen pierden el rango.

## Por decidir

- Fichas completas de los tres tipos.
- Si hay más defensas además de estas tres (por ejemplo, una que genere el recurso, o defensas de un solo uso).
- Cuáles son las 3 defensas del conjunto base.
- Cuánta pila gasta cada juguete a pilas y cómo se recarga uno parado.
