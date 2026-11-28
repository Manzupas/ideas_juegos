# Tower defense: técnico

Bloque 6. Ver el índice en [diseno.md](diseno.md).

Decidido:

- **Motor: Godot.** La implementación se hace en el PC del usuario.
- **Versión: la estable más moderna.** A 29 de noviembre de 2026 es la **4.7.2**; la 4.8 está en release candidate (RC 1, 27 de noviembre de 2026). Se pasa a la 4.8 cuando salga estable. Ojo: la 4.8 cambia el comportamiento del mando en proyectos nuevos.
- **Lenguaje: GDScript.**
- Repo de desarrollo: `Manzupas/tower-defense` (privado).
- **Plataformas objetivo: PC y Android.** En PC, específicamente **Steam Deck** y **Steam Machine** (SteamOS). Las consolas quedan fuera.
- Consecuencias: hay que soportar **mando** (Steam Deck y Steam Machine) y **táctil** (Android), y pantallas de proporciones distintas (16:10 en Steam Deck, 16:9 en tele, más alargadas en móvil).
- **Exportación**: Linux (SteamOS, para Steam Deck y Steam Machine), Android, Windows y web (para enseñar el prototipo en itch.io).
- **Resolución base: 1280×720**, ampliando a lo ancho o a lo alto según la pantalla (modo de estiramiento `canvas_items` con aspecto `expand`). Las franjas extra de la Steam Deck (16:10) y del móvil se rellenan con fondo o HUD, sin deformar.
- **Datos**: defensas, enemigos y oleadas se guardan como **Resources de Godot** (`.tres`), editables desde el inspector; los números se ajustan sin tocar código.
- **Escenas**: una por juguete (defensa o enemigo), una por nivel con su cuadrícula, y una principal que carga el nivel y el HUD.

## Por decidir

- Nada para el prototipo. iOS queda fuera por ahora.
