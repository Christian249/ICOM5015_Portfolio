# Chapter 3 - Search

## Propósito de esta sección

Esta sección documenta los quizzes y actividades relacionados con `Chapter 3 - Solving Problems by Search`. El propósito de estos quizzes fue reforzar cómo se formulan problemas de Artificial Intelligence como problemas de búsqueda y cómo se analizan distintos algoritmos según completitud, optimalidad, tiempo y memoria.

Este capítulo fue uno de los más importantes del curso porque presentó una idea central de AI: muchos problemas pueden resolverse si se representan como un `state space` donde un agente busca una secuencia de acciones desde un `initial state` hasta un `goal state`.

---

## Evidencia

La evidencia de esta sección puede incluir:

- [ ] Screenshot de `Basic concepts of search`.
- [ ] Screenshot o resumen de `Quiz Chapter 3 Video 2`.
- [ ] Screenshot o resumen de `Quiz about Chapter 3 Video 3`.
- [ ] Screenshot o resumen de `Uninformed search algorithms`.
- [ ] Screenshot o resumen de `Quiz Informed Search`, si aplica.
- [ ] Notas personales sobre `admissibility` and `consistency`.
- [ ] Correcciones de preguntas que fueron difíciles.

---

## Conceptos reforzados

Los quizzes y actividades de `Chapter 3 - Search` reforzaron los siguientes conceptos:

- `Problem formulation`
- `Initial state`
- `Actions`
- `Transition model`
- `Goal test`
- `Path cost`
- `State space`
- `Search tree`
- `Search graph`
- `Node`
- `Parent node`
- `Child node`
- `Frontier`
- `Explored set`
- `Node expansion`
- `Completeness`
- `Optimality`
- `Time complexity`
- `Space complexity`
- `Uninformed search`
- `Breadth-First Search (BFS)`
- `Depth-First Search (DFS)`
- `Uniform-Cost Search (UCS)`
- `Informed search`
- `Greedy Best-First Search`
- `A* Search`
- `Heuristic function`
- `Admissibility`
- `Consistency`

---

## Resumen de aprendizaje

`Chapter 3 - Search` me ayudó a entender que resolver un problema de Artificial Intelligence requiere primero formularlo correctamente. Antes de escoger un algoritmo, hay que identificar el `initial state`, las `actions`, el `transition model`, el `goal test`, el `path cost` y el `state space`.

Los quizzes me ayudaron a diferenciar entre `uninformed search` e `informed search`. Los algoritmos de `uninformed search`, como `BFS`, `DFS` and `UCS`, no usan información adicional sobre la cercanía a la meta. En cambio, los algoritmos de `informed search`, como `Greedy Best-First Search` and `A* Search`, usan una `heuristic function` para guiar la búsqueda.

También aprendí que no todos los algoritmos tienen las mismas garantías. Algunos pueden ser completos, otros óptimos bajo ciertas condiciones, y otros pueden ser más eficientes en memoria pero menos confiables para encontrar la mejor solución.

---

## Comparación de algoritmos

| Algoritmo | Idea principal | Ventaja | Limitación |
|---|---|---|---|
| `BFS` | Expande primero los nodos menos profundos. | Puede encontrar la solución más corta si los costos son iguales. | Consume mucha memoria. |
| `DFS` | Explora una rama profundamente antes de retroceder. | Usa menos memoria que BFS. | No garantiza optimalidad y puede perderse en ramas profundas. |
| `UCS` | Expande el nodo con menor `path cost`. | Es óptimo si los costos son positivos. | Puede expandir muchos nodos. |
| `Greedy Best-First Search` | Usa solo la `heuristic` para acercarse a la meta. | Puede ser rápido. | No garantiza optimalidad. |
| `A* Search` | Combina costo acumulado y heurística. | Puede ser óptimo con una buena `heuristic`. | Depende de que la `heuristic` sea adecuada. |

---

## A* Search and heuristics

Una de las partes más importantes del capítulo fue entender `A* Search`. Este algoritmo usa la función:

```text
f(n) = g(n) + h(n)