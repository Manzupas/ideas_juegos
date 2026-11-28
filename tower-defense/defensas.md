# Tower defense: defensas

Bloque 2, junto con [enemigos.md](enemigos.md). Ver el índice en [diseno.md](diseno.md).

Los defensores son **juguetes de temática castillo** de un niño, más algunos **monstruos** (familia compartida con el rival); los enemigos, juguetes de otro (ver [ambientacion.md](ambientacion.md)).

## Cuántas

Decidido:

- **Conjunto base: 3 defensas.** Es lo primero que se define e implementa.
- **Juego completo: unas 10 defensas** (número aproximado), más variadas. Se irán definiendo según lo que pida el juego.

## Conjunto base (prototipo)

Decidido:

- **Caballero con rangos** (castillo): sube de rango por cada oleada que sobrevive y lo pierde si lo destruyen. Sustituye a los soldaditos, que ahora son del bando militar.
- **Arquero** (castillo).
- **Momia** (monstruo, familia compartida).
- **Torre única: una linterna**, a pilas AA (las del jefe). Ilumina una zona y **deslumbra** a los enemigos que pasan por ella: los enemigos deslumbrados **reciben más daño**. Es una defensa de apoyo.
- Sustituye a la propuesta anterior (juguete de cuerda, piezas de construcción y soldadito). Los de cuerda y las piezas de construcción quedan para después del prototipo; el cebo, también.

Por decidir:

- Papeles (propuesta): **caballero**, cuerpo a cuerpo y aguanta golpes; **arquero**, disparo de lejos y frágil; **momia**, atrapa o ralentiza con sus vendas.
- **De momento solo madura el caballero** en el prototipo (decidido).
- Cuánto daño extra reciben los deslumbrados (valor inicial). Descartado para la linterna: ralentizar (ya lo hace la momia). Descartados para la torre única: dragón a pilas (demasiado), ballesta motorizada y caballo mecánico.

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

## Fichas del prototipo (valores iniciales aceptados)

| | Caballero | Arquero | Momia | Linterna |
|---|---|---|---|---|
| Bando | Castillo | Castillo | Monstruo | Castillo (torre única) |
| Dónde | En el camino | Fuera | Fuera | Fuera |
| Coste | 2 | 1 | 3 | 2 (+ pilas) |
| Vida | 30 | 6 | 10 | 8 |
| Daño | 3 | 2 | 1 por segundo mientras atrapa | — |
| Alcance | 1 (cuerpo a cuerpo) | 3 | 2 | 3 casillas en línea |
| Cadencia | 1 | 1 | Atrapa 2 s, cada 4 s | Continua |
| Efecto | Bloquea el paso | — | Atrapa a un enemigo; su daño no cuenta como golpe (no divide al blandiblú) | Los iluminados reciben **+50 % de daño** |
| Consumo | — | — | — | 1 pila AA cada 20 s encendida; sin pila se apaga; se enciende y apaga a mano |
| Disponible | Desde el principio | Desde el principio | Desde el principio | Al derrotar al jefe |

La vida del arquero, la momia y la linterna solo importa si el camino se cierra del todo.

### Rangos del caballero (propuesta)

| Rango | Oleadas aguantadas | Vida y daño |
|---|---|---|
| Paje | 0 | Base |
| Escudero | 1 | +25 % |
| Caballero | 2 | +50 % |
| Campeón | 4 | +100 % |

Si lo destruyen, se pierde: el siguiente que se coloque empieza de paje.
