# Toys vs Toys (título provisional)

| Ficha | |
|-------|---|
| Estado | lista para prototipo |
| Plataforma candidata | Godot (PC y Android) |
| Origen | Idea nueva: tower defense al estilo de *Plantas contra zombis* |
| Año | 2026 |

## Concepto

Un tower defense al estilo de *Plantas contra zombis*: defensas colocadas en un tablero (de carriles rectos o laberíntico, según el nivel) frente a oleadas de enemigos que avanzan. Juguetes contra juguetes: los de un niño defienden sus chuches de los juguetes de otro niño. Se basa en mecánicas de riesgo y recompensa.

## Cómo se organiza el diseño

La implementación se hará en el PC, así que antes hay que definirlo **todo**. El diseño se reparte en varios archivos y se cierra por bloques, en este orden (cada bloque depende de los anteriores):

| # | Bloque | Archivo | Estado |
|---|--------|---------|--------|
| 1 | Núcleo: recurso, tablero, victoria y derrota | [mecanicas.md](mecanicas.md) | **cerrado** (tamaño de cuadrícula, en prototipo) |
| 2 | Defensas y enemigos (se equilibran juntos) | [defensas.md](defensas.md), [enemigos.md](enemigos.md) | **cerrado para el prototipo** (el resto del juego, abierto) |
| 3 | Riesgo y recompensa: cebo y maduración | [mecanicas.md](mecanicas.md) | **cerrado para el prototipo** (cebo y demás, fuera; solo madura el caballero) |
| 4 | Niveles y oleadas | [niveles.md](niveles.md) | **cerrado para el prototipo** (el resto del juego, abierto) |
| 5 | Ambientación (puede adelantarse: casi no condiciona las reglas) | [ambientacion.md](ambientacion.md) | **cerrado para el prototipo** |
| 6 | Interfaz | [interfaz.md](interfaz.md) | **cerrado para el prototipo** |
| 6 | Técnico | [tecnico.md](tecnico.md) | **cerrado para el prototipo** |

### Juego completo (después del prototipo)

Con el prototipo definido, se sigue definiendo el resto del juego en este orden:

1. **El primer mundo** ([niveles.md](niveles.md)). El tamaño total de la campaña (cuántos mundos y niveles) se decide después; se descartó de momento una propuesta de 6 mundos de 5 niveles.
2. **Plantel completo**: unas 10 defensas, unos 20 enemigos, los 6 jefes con sus torres únicas y los tipos de pila ([defensas.md](defensas.md), [enemigos.md](enemigos.md)).
3. **Riesgo y recompensa**: el cebo, la maduración de los demás juguetes y el resto de ideas ([mecanicas.md](mecanicas.md)).
4. **Modos extra y guardado**: modo procedural, modo automático de oleadas y qué se guarda ([niveles.md](niveles.md)).
5. **Ambientación final**: los dos niños, dónde ocurre, título, arte y música ([ambientacion.md](ambientacion.md)).
6. **Interfaz y técnico completos**: selección de nivel, opciones, idiomas ([interfaz.md](interfaz.md), [tecnico.md](tecnico.md)).

Material de apoyo: [juguetes.md](juguetes.md), catálogo de juguetes clásicos de los 70, 80 y 90 para elegir temáticas y juguetes.

Reglas:

- Cada conversación trabaja un bloque. Se apunta en su archivo qué está **decidido** y qué es **propuesta**, y se hace commit y push.
- Un bloque está **cerrado** cuando no le queda nada «por decidir».
- Los números (vida, daño, costes…) se apuntan como **valor inicial**: se ajustarán al jugar.
- Cuando todos los bloques estén cerrados, la idea pasa a «lista para prototipo» y se copia al repo privado `Manzupas/tower-defense` para implementarla.

## Decidido (general)

- **Plataforma: Godot, para PC y Android** (detalle en [tecnico.md](tecnico.md)). El proyecto tiene su repo privado, [`Manzupas/tower-defense`](https://github.com/Manzupas/tower-defense), con la ficha de seguimiento del plan de desarrollo (`PLAN.md`: Plan A, fase 1 «Pregunta y límites» en curso). El diseño sigue aquí.
- El juego se basa en **mecánicas de riesgo y recompensa**, y el usuario quiere **mecánicas propias**.
- **Los niveles no son puzles**: no hay una solución concreta que encontrar.
