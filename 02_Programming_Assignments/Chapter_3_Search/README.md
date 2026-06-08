# Chapter 3 - Search

## Descripción del assignment

Este assignment trabajó el tema de `Solving Problems by Search`, uno de los fundamentos más importantes de Artificial Intelligence. El objetivo principal fue entender cómo un problema puede representarse formalmente como un espacio de estados y cómo un agente puede buscar una secuencia de acciones que lo lleve desde un `initial state` hasta un `goal state`.

En este capítulo, aprendí que antes de aplicar un algoritmo de búsqueda hay que definir correctamente el problema. Esto incluye identificar el `initial state`, las `actions`, el `transition model`, el `goal test`, el `path cost` y el `state space`. Sin esta formulación, no se puede evaluar correctamente si una solución es válida, óptima o eficiente.

El assignment también permitió comparar diferentes estrategias de `Search`, incluyendo métodos de `uninformed search` e `informed search`. La diferencia principal es que los métodos informados usan una `heuristic` para guiar la búsqueda hacia soluciones prometedoras.

---

## AI concepts used

Los conceptos principales de Artificial Intelligence utilizados en este assignment fueron:

- `Problem formulation`
- `Initial state`
- `Actions`
- `Transition model`
- `Goal test`
- `Path cost`
- `State space`
- `Search tree`
- `Search graph`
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

## Representación del problema

El problema se representó como una búsqueda en un `state space`. Cada estado representa una configuración posible del problema, y cada acción mueve al agente de un estado a otro.

La formulación general fue:

| Elemento | Descripción |
|---|---|
| `Initial state` | Estado donde comienza el problema. |
| `Actions` | Conjunto de movimientos u operaciones posibles desde un estado. |
| `Transition model` | Define el resultado de aplicar una acción a un estado. |
| `Goal test` | Verifica si un estado cumple la condición de meta. |
| `Path cost` | Costo acumulado de llegar a un estado. |
| `State space` | Conjunto de todos los estados alcanzables. |

Esta representación fue importante porque los algoritmos de `Search` no resuelven problemas directamente en lenguaje natural. Primero necesitan que el problema esté formalizado de manera precisa.

---

## Approach / metodología

La metodología del assignment consistió en definir el problema como un `Search problem` y luego aplicar uno o más algoritmos de búsqueda para encontrar una solución.

El proceso general fue:

1. Definir el `initial state`.
2. Definir las `actions` disponibles.
3. Crear o describir el `transition model`.
4. Definir el `goal test`.
5. Establecer el `path cost`.
6. Implementar o analizar algoritmos de `Search`.
7. Comparar resultados según:
   - cantidad de nodos expandidos,
   - costo de la solución,
   - tiempo de ejecución,
   - memoria utilizada,
   - optimalidad de la solución.
8. Validar que el camino encontrado realmente llegue al `goal state`.

Si se usó `A* Search`, también fue necesario definir una `heuristic function` y analizar si era `admissible` y/o `consistent`.

---

## Uninformed Search

Los algoritmos de `uninformed search` no tienen información adicional sobre qué tan cerca está un estado de la meta. Solo usan la estructura del problema.

Ejemplos trabajados o relacionados:

- `Breadth-First Search (BFS)`: explora primero los nodos menos profundos.
- `Depth-First Search (DFS)`: explora profundamente antes de retroceder.
- `Uniform-Cost Search (UCS)`: expande el nodo con menor `path cost`.

Estos algoritmos son útiles para entender la base de la búsqueda, pero pueden ser ineficientes si el `state space` es grande.

---

## Informed Search and heuristics

Los algoritmos de `informed search` usan una `heuristic function` para estimar qué tan cerca está un estado de la meta.

Ejemplos importantes:

- `Greedy Best-First Search`: selecciona el nodo que parece estar más cerca de la meta según la `heuristic`.
- `A* Search`: combina el costo acumulado con la estimación heurística.

La idea central de A* puede resumirse como:

```text
f(n) = g(n) + h(n)