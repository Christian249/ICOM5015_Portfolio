# Chapter 3 - Search

## Entrega

Este programming assignment incluye el código final y la evidencia correspondiente al assignment de Chapter 3 - Search. El trabajo se enfocó en resolver dos problemas relacionados con formulación de espacios de estado y algoritmos de búsqueda:

1. Problem 3.9: búsqueda de camino más corto en un plano con obstáculos poligonales.
2. Problem 3.11: problema de Missionaries and Cannibals.

- [Código del assignment](code/)
- [Evidencia del assignment](evidence/)

---

## Explicación breve

El assignment trabajó la idea central de Search en Artificial Intelligence: formular un problema como un espacio de estados y luego aplicar un algoritmo para encontrar una solución. En el primer problema, se analizó una escena con obstáculos poligonales, un estado inicial S y un estado meta G. La solución consistió en reducir el espacio continuo del plano a un conjunto finito de puntos relevantes, principalmente los vértices visibles de los polígonos. Luego se construyó un grafo de visibilidad y se aplicó A* Search usando distancia euclidiana como heuristic function.

Los componentes principales fueron:

| Elemento | Descripción |
|---|---|
| Initial state | Punto inicial S. |
| Goal test | Llegar al punto meta G. |
| Actions | Moverse a un vértice visible o al objetivo si no hay obstáculo. |
| Transition model | Cambiar de un punto visible a otro. |
| Path cost | Distancia euclidiana acumulada del camino. |
| Heuristic | Distancia en línea recta hasta la meta. |

En el segundo problema, se modeló Missionaries and Cannibals como un problema de búsqueda discreta. Cada estado se representó como una terna (m, c, b), donde m es la cantidad de misioneros en la orilla izquierda, c es la cantidad de caníbales en la orilla izquierda y b indica la posición del bote. Se utilizó BFS para encontrar una solución óptima porque todas las acciones tenían el mismo costo.

---

## Reflexión

Este assignment me ayudó a entender que resolver un problema de AI empieza antes de programar. Primero hay que definir correctamente el initial state, las actions, el transition model, el goal test y el path cost. Si esa formulación está mal, el algoritmo puede correr, pero no necesariamente resolver el problema correcto. Uno de los retos principales fue entender cómo convertir un problema continuo, como el plano con obstáculos poligonales, en un problema discreto que pudiera resolverse con búsqueda. La idea de usar vértices visibles fue importante porque redujo un espacio infinito de posibles posiciones a un grafo finito y manejable. Otro reto fue distinguir cuándo usar A* Search y cuándo usar BFS. En el problema de obstáculos, A* fue útil porque la distancia euclidiana servía como una heurística informativa. En Missionaries and Cannibals, BFS fue suficiente porque el espacio de estados era pequeño y todas las acciones tenían el mismo costo. También aprendí la importancia de evitar estados repetidos. En problemas como Missionaries and Cannibals, si no se usa un conjunto de estados visitados, la búsqueda puede entrar en ciclos, moviendo personas de un lado al otro sin progresar. De este assignment aprendí que los algoritmos de búsqueda no son solamente fórmulas. Su efectividad depende de cómo se representa el problema, cómo se definen los estados y cómo se controla la exploración del espacio de búsqueda.