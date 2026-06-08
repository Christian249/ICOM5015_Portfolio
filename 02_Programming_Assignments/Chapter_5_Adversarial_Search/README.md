# Chapter 5 - Adversarial Search

## Descripción del assignment

Este assignment trabajó el tema de `Adversarial Search`, que estudia cómo un agente debe tomar decisiones cuando existe uno o más oponentes que también actúan estratégicamente. A diferencia de los problemas de `Search` tradicionales, aquí el resultado no depende solamente de las acciones del agente, sino también de las decisiones de otros agentes.

El objetivo principal fue entender cómo modelar juegos y ambientes competitivos usando árboles de decisión, funciones de utilidad y algoritmos como `minimax`, `alpha-beta pruning` and `expectiminimax`.

Este capítulo fue importante porque mostró que un `rational agent` no siempre actúa en un ambiente pasivo. En muchos problemas reales, el agente debe anticipar las posibles acciones de otros agentes y seleccionar la mejor decisión considerando oposición, incertidumbre o competencia.

---

## AI concepts used

Los conceptos principales de Artificial Intelligence utilizados en este assignment fueron:

- `Adversarial Search`
- `Game tree`
- `Initial state`
- `Actions`
- `Terminal test`
- `Utility function`
- `MAX player`
- `MIN player`
- `Minimax`
- `Alpha-beta pruning`
- `Evaluation function`
- `Cutoff test`
- `Depth-limited search`
- `Multiplayer games`
- `Stochastic games`
- `Chance nodes`
- `Expectiminimax`
- `Heuristic evaluation`
- `Branching factor`
- `Time complexity`
- `Decision-making under competition`

---

## Representación del problema

El problema se representó como un juego entre agentes. En este tipo de problema, cada estado representa una configuración posible del juego, y cada acción corresponde a un movimiento disponible para el jugador actual.

La estructura general de un problema de `Adversarial Search` incluye:

| Elemento | Descripción |
|---|---|
| `Initial state` | Estado inicial del juego. |
| `Player(s)` | Agente o agentes que toman decisiones. |
| `Actions` | Movimientos legales disponibles desde un estado. |
| `Result / transition model` | Estado resultante después de aplicar una acción. |
| `Terminal test` | Verifica si el juego terminó. |
| `Utility function` | Asigna valor a estados terminales según el resultado del juego. |
| `Evaluation function` | Estima el valor de estados no terminales cuando no se puede explorar todo el árbol. |

En juegos de dos jugadores, usualmente se modela un jugador como `MAX`, que intenta maximizar la utilidad, y el otro como `MIN`, que intenta minimizarla.

---

## Approach / metodología

La metodología del assignment consistió en modelar un juego o escenario competitivo usando un árbol de búsqueda y aplicar algoritmos de decisión adversarial.

El proceso general fue:

1. Definir el `initial state` del juego.
2. Identificar los jugadores, usualmente `MAX` and `MIN`.
3. Definir las `actions` legales en cada turno.
4. Crear el `transition model` para generar nuevos estados.
5. Definir el `terminal test`.
6. Definir la `utility function`.
7. Aplicar `minimax` para seleccionar la mejor jugada.
8. Usar `alpha-beta pruning` para reducir nodos innecesarios.
9. Si el juego tenía azar, considerar `chance nodes` and `expectiminimax`.
10. Validar que las decisiones del agente fueran consistentes con la función de utilidad.

---

## Minimax

`Minimax` es un algoritmo para juegos de dos jugadores, turnos alternos y suma cero. La idea es que el jugador `MAX` intenta escoger la acción que maximiza su utilidad, mientras que el jugador `MIN` intenta escoger la acción que minimiza la utilidad de `MAX`.

La lógica general es:

- Si el estado es terminal, se devuelve su utilidad.
- Si le toca a `MAX`, se escoge el sucesor con mayor valor.
- Si le toca a `MIN`, se escoge el sucesor con menor valor.

Este algoritmo asume que ambos jugadores actúan racionalmente. Por eso, `MAX` no solo piensa en su mejor jugada inmediata, sino también en cómo responderá `MIN`.

---

## Alpha-beta pruning

`Alpha-beta pruning` mejora `minimax` eliminando ramas del árbol que no pueden afectar la decisión final. Esto permite obtener la misma decisión que `minimax`, pero expandiendo menos nodos.

Los dos valores principales son:

- `alpha`: el mejor valor encontrado hasta ahora para `MAX`.
- `beta`: el mejor valor encontrado hasta ahora para `MIN`.

Cuando se detecta que una rama no puede mejorar la decisión actual, se poda y no se explora más.

La ventaja principal de `alpha-beta pruning` es que reduce el costo computacional sin cambiar el resultado final de `minimax`, siempre que se aplique correctamente.

---

## Depth-limited search and heuristic evaluation

En juegos complejos, no siempre es posible explorar el árbol completo hasta estados terminales. Por eso se usa `depth-limited search`, donde el algoritmo busca solo hasta cierta profundidad.

Cuando se llega al límite de profundidad, se usa una `evaluation function` para estimar qué tan favorable es ese estado.

Esto es importante en juegos reales porque el número de posibles movimientos crece rápidamente. La `evaluation function` permite tomar decisiones razonables sin explorar todo el árbol.

---

## Stochastic games and expectiminimax

En algunos juegos, el resultado no depende solamente de las decisiones de los jugadores, sino también de eventos aleatorios. Para estos casos se usa `expectiminimax`.

`Expectiminimax` extiende la idea de `minimax` añadiendo `chance nodes`, que representan eventos con probabilidades.

La diferencia principal es que:

- `MAX` escoge el mayor valor.
- `MIN` escoge el menor valor.
- `Chance nodes` calculan un valor esperado según las probabilidades de los resultados posibles.

Esto permite modelar juegos donde hay incertidumbre o azar.

---

## Evidencia incluida

La evidencia de este assignment debe colocarse en las carpetas correspondientes:

- `code/`: notebooks, scripts o archivos fuente del assignment de `Adversarial Search`.
- `evidence/`: screenshots, outputs, tablas, imágenes, reportes o enlaces a video demo.

Evidencia sugerida:

- [ ] Código final del `Programming Assignment Chapter 5`.
- [ ] Video o enlace del `Programming Assignment Chapter 5 - Video`.
- [ ] Screenshot de Moodle mostrando entrega completada.
- [ ] Output mostrando decisiones del agente.
- [ ] Árbol de juego o representación de estados.
- [ ] Explicación de `MAX`, `MIN`, `terminal test` and `utility function`.
- [ ] Comparación entre `minimax` and `alpha-beta pruning`.
- [ ] Evidencia de demo práctica, si aplica.

---

## Challenges

Uno de los retos principales de este assignment fue pensar desde la perspectiva de varios agentes. En `Search` tradicional, el agente busca una solución en un ambiente que no necesariamente se opone. En `Adversarial Search`, cada decisión debe considerar que el oponente también está tomando decisiones para afectar el resultado.

Otro reto fue entender que `minimax` no selecciona simplemente la jugada que parece mejor de inmediato. En realidad, selecciona la jugada que maximiza el resultado suponiendo que el oponente responderá de la mejor manera posible para sí mismo.

También fue retante entender `alpha-beta pruning`, porque el algoritmo no cambia la respuesta final, pero sí cambia la cantidad de nodos explorados. Esto obliga a tener claro qué ramas se pueden ignorar sin perder correctitud.

Si el assignment incluyó un juego con azar, otro reto fue diferenciar entre decisiones de jugadores y `chance nodes`, porque los nodos de azar no maximizan ni minimizan, sino que calculan valores esperados.

---

## What I learned

Este assignment me ayudó a entender que la inteligencia artificial también debe manejar competencia. No todos los problemas se resuelven en ambientes controlados; muchos requieren anticipar las acciones de otros agentes.

Aprendí que `minimax` formaliza una forma de razonamiento estratégico: tomar decisiones considerando la mejor respuesta posible del oponente. También aprendí que `alpha-beta pruning` demuestra cómo se puede mejorar la eficiencia de un algoritmo sin cambiar su resultado.

Además, este capítulo me ayudó a conectar AI con juegos, simulaciones y toma de decisiones estratégicas. Conceptos como `utility function`, `evaluation function` and `depth-limited search` son importantes porque permiten que un agente actúe racionalmente incluso cuando no puede analizar todas las posibilidades.

---

## Mejoras futuras

Si tuviera más tiempo, mejoraría este assignment de las siguientes maneras:

- Comparar la cantidad de nodos expandidos por `minimax` and `alpha-beta pruning`.
- Añadir visualizaciones del `game tree`.
- Implementar diferentes niveles de profundidad usando `depth-limited search`.
- Diseñar una mejor `evaluation function`.
- Probar el agente contra estrategias distintas.
- Medir tiempo de ejecución por movimiento.
- Documentar claramente casos donde ocurre pruning.
- Si aplica, extender el análisis a `expectiminimax` para juegos con azar.
- Añadir pruebas para validar estados terminales, acciones legales y utilidad.

Estas mejoras harían que el assignment fuera más verificable, más eficiente y más útil como evidencia dentro del portfolio.