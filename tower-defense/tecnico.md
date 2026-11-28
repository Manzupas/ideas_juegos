# Tower defense: técnico

Bloque 6. Ver el índice en [diseno.md](diseno.md).

Decidido:

- **Motor: Godot.** La implementación se hace en el PC del usuario.
- **Versión: la estable más moderna.** A 29 de noviembre de 2026 es la **4.7.2**; la 4.8 está en release candidate (RC 1, 27 de noviembre de 2026). Se pasa a la 4.8 cuando salga estable. Ojo: la 4.8 cambia el comportamiento del mando en proyectos nuevos.
- **Lenguaje: GDScript.**
- Repo de desarrollo: `Manzupas/tower-defense` (privado).
- **Plataformas objetivo: PC y Android.** En PC, específicamente **Steam Deck** y **Steam Machine** (SteamOS). Las consolas quedan fuera.
- Consecuencias: hay que soportar **mando** (Steam Deck y Steam Machine) y **táctil** (Android), y pantallas de proporciones distintas (16:10 en Steam Deck, 16:9 en tele, más alargadas en móvil).

## Por decidir

- Resolución base y cómo se escala.
- Concretar si además se exporta a Windows (para Steam en general), web (itch.io) o iOS.
- Estructura de escenas.
- Cómo se guardan los datos de defensas, enemigos y oleadas (recursos de Godot, JSON…).
