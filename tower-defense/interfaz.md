# Tower defense: interfaz

Bloque 6. Ver el índice en [diseno.md](diseno.md).

## Decidido

- Se juega **siempre en apaisado**.
- Controles obligatorios: **táctil** (Android) y **mando** (Steam Deck y Steam Machine); el ratón funciona igual que el táctil.
- **Idioma del prototipo: inglés**, con los textos preparados para traducir más adelante.

## Prototipo

### Pantallas

- **Título**: jugar y salir.
- **Partida**.
- **Pausa** (en ella se puede hacer todo: colocar, retirar, consultar fichas, encender o apagar la linterna).
- **Victoria o derrota**, con el resultado: chuches que quedan y oleadas superadas.
- Sin selección de nivel ni menú de opciones en el prototipo.

### HUD

- **Arriba**: chuches, canicas, pilas, oleada actual (por ejemplo, 3/8) y botón **«Lanzar oleada»**.
- **Abajo**: **barra de juguetes** con su coste.
- Las franjas extra según la proporción de pantalla (16:10, móvil alargado) se usan para el HUD o el fondo.

### Táctil y ratón

- Se toca un juguete de la barra y luego la casilla; **se resaltan las casillas válidas**.
- Al tocar una defensa colocada se abre un menú: **retirar**, **encender o apagar la linterna** y **ver ficha**.

### Mando

- Un **cursor salta de casilla en casilla** con la cruceta o el stick.
- **A**: colocar o seleccionar. **B**: cancelar. **LB y RB**: cambiar de juguete en la barra. **X**: retirar. **Y**: lanzar oleada. **Start**: pausa.

## Se decide en el prototipo

- Tamaño mínimo de casilla y botones para que se toquen bien con el dedo (va con el tamaño de la cuadrícula, ver [mecanicas.md](mecanicas.md)).

## Para después del prototipo

- Selección de nivel, opciones y créditos.
- Otros idiomas (castellano incluido).
