# Chapter 5 - Adversarial Search

## Propósito de esta sección

Esta sección documenta los quizzes y actividades relacionados con `Chapter 5 - Adversarial Search`. El propósito de estos quizzes fue reforzar cómo un agente toma decisiones cuando existe un oponente o varios agentes que también actúan estratégicamente.

Este capítulo fue importante porque extendió la idea de `Search` a ambientes competitivos. En un problema de búsqueda tradicional, el agente intenta encontrar una solución en un ambiente que no necesariamente se opone. En `Adversarial Search`, el agente debe tomar decisiones considerando que otro jugador puede intentar reducir su utilidad o impedir que logre su objetivo.

---

## Evidencia

La evidencia de esta sección puede incluir:

- [ ] Screenshot de `Adversarial Search 1`.
- [ ] Screenshot o resumen de `Alpha-Beta and Multiplayer`.
- [ ] Screenshot o resumen de `Supplementary reading Chapter 5 - Adversarial Search`.
- [ ] Screenshot de quiz, score o preguntas corregidas.
- [ ] Notas personales sobre `minimax`, `alpha-beta pruning` or `expectiminimax`.
- [ ] Evidencia de repaso para `Programming Assignment Chapter 5`.

---

## Conceptos reforzados

Los quizzes y actividades de `Chapter 5 - Adversarial Search` reforzaron los siguientes conceptos:

- `Adversarial Search`
- `Game tree`
- `Initial state`
- `Players`
- `Actions`
- `Result / transition model`
- `Terminal test`
- `Utility function`
- `MAX player`
- `MIN player`
- `Minimax`
- `Alpha-beta pruning`
- `Alpha`
- `Beta`
- `Cutoff test`
- `Depth-limited search`
- `Evaluation function`
- `Heuristic evaluation`
- `Multiplayer games`
- `Stochastic games`
- `Chance nodes`
- `Expectiminimax`
- `Branching factor`
- `Time complexity`
- `Strategic decision-making`

---

## Resumen de aprendizaje

`Chapter 5 - Adversarial Search` me ayudó a entender cómo se modelan problemas donde las decisiones de un agente dependen también de las decisiones de otros agentes. Esto es diferente a la búsqueda tradicional porque el ambiente no es pasivo: hay oponentes que pueden actuar estratégicamente.

Los quizzes reforzaron que para modelar un juego se deben definir elementos como `initial state`, `players`, `actions`, `terminal test` and `utility function`. Sin una `utility function`, el agente no puede saber qué resultados son buenos o malos.

También aprendí que `minimax` se basa en una suposición importante: ambos jugadores actúan racionalmente. El jugador `MAX` intenta maximizar la utilidad, mientras que el jugador `MIN` intenta minimizarla. Por eso, la mejor jugada no siempre es la que parece mejor de inmediato, sino la que sigue siendo buena aun considerando la mejor respuesta del oponente.

---

## Minimax

`Minimax` permite tomar decisiones en juegos de dos jugadores, turnos alternos y suma cero. La idea principal es construir o analizar un `game tree` donde:

- `MAX` selecciona el movimiento con mayor valor.
- `MIN` selecciona el movimiento con menor valor.
- Los estados terminales se evalúan usando una `utility function`.

Este algoritmo ayudó a entender cómo un agente puede razonar estratégicamente, anticipando las posibles respuestas del oponente.

---

## Alpha-beta pruning

`Alpha-beta pruning` fue otro concepto clave del capítulo. Este método mejora `minimax` al evitar explorar ramas que no pueden cambiar la decisión final.

Los valores principales son:

- `Alpha`: el mejor valor encontrado hasta el momento para `MAX`.
- `Beta`: el mejor valor encontrado hasta el momento para `MIN`.

Si una rama no puede producir una mejor decisión que las opciones ya encontradas, se puede podar. Esto no cambia el resultado final de `minimax`, pero reduce la cantidad de nodos explorados.

Esta idea fue importante porque mostró que en AI no solo importa obtener una respuesta correcta, sino también hacerlo de manera eficiente.

---

## Evaluation function and cutoff test

En juegos complejos, no siempre se puede explorar todo el `game tree` hasta estados terminales. Por eso se usa un `cutoff test` para detener la búsqueda a cierta profundidad y una `evaluation function` para estimar qué tan bueno es un estado no terminal.

Esto conecta `Adversarial Search` con el uso de `heuristics`, porque el agente debe estimar la calidad de un estado sin conocer el resultado final exacto.

---

## Expectiminimax and stochastic games

En algunos juegos hay elementos de azar. En esos casos, `minimax` no es suficiente porque no todos los resultados dependen de decisiones de `MAX` o `MIN`.

`Expectiminimax` añade `chance nodes`, donde se calcula un valor esperado según las probabilidades de los posibles resultados. Esto permite modelar juegos o situaciones donde existe incertidumbre.

La diferencia principal es:

- `MAX` escoge el valor mayor.
- `MIN` escoge el valor menor.
- `Chance nodes` calculan valores esperados.

---

## Reflexión

Este quiz me ayudó a verificar mi comprensión de `Chapter 5 - Adversarial Search`. La parte más importante fue entender que en ambientes competitivos no se puede razonar solo desde la perspectiva de un agente. Hay que considerar cómo el oponente puede responder y cómo esas respuestas afectan la utilidad final.

También aprendí que `alpha-beta pruning` es una mejora muy poderosa porque mantiene la misma decisión que `minimax`, pero reduce el trabajo computacional. Esto me ayudó a ver que la eficiencia es un criterio fundamental en AI, especialmente cuando el `branching factor` es alto.

Además, este capítulo me ayudó a conectar AI con juegos y decisiones estratégicas reales. La idea de usar una `utility function` y una `evaluation function` muestra que un agente necesita criterios claros para decidir qué resultados prefiere y cómo estimar estados intermedios.

---

## Conexión con capítulos posteriores

Los conceptos de `Chapter 5 - Adversarial Search` se conectan con otros temas del curso:

| Tema posterior | Conexión con Chapter 5 |
|---|---|
| `Chapter 6 - CSP` | Ambos requieren representar formalmente el problema antes de resolverlo. |
| `Chapter 7 - Logic Agents` | La toma de decisiones puede combinarse con reglas e inferencia lógica. |
| `LLMs and Hybrid systems` | Sistemas modernos pueden usar LLMs para lenguaje, pero necesitan razonamiento estructurado para decisiones estratégicas. |
| `Applications and Demonstrations` | Juegos y simulaciones son ejemplos claros de agentes tomando decisiones bajo competencia. |

---

## Qué debo repasar

Después de este quiz, los temas que debo mantener claros son:

- Cómo modelar un juego usando `initial state`, `players`, `actions`, `terminal test` and `utility function`.
- Diferencia entre `MAX` and `MIN`.
- Cómo funciona `minimax`.
- Qué hace `alpha-beta pruning`.
- Por qué `alpha-beta pruning` no cambia la decisión final si se aplica correctamente.
- Cuándo se usa `evaluation function`.
- Qué son `chance nodes`.
- Cómo funciona `expectiminimax`.