# Chapter 4 - Beyond Classical Search

## Descripción del assignment

Este assignment trabajó el tema de `Beyond Classical Search`, enfocado en algoritmos que se utilizan cuando los métodos tradicionales de `Search` no son prácticos debido al tamaño del `state space`, la complejidad del problema o las limitaciones computacionales.

A diferencia de algoritmos como `BFS`, `DFS`, `UCS` o `A* Search`, los métodos de `Beyond Classical Search` no siempre buscan construir un camino completo desde un `initial state` hasta un `goal state`. En muchos casos, estos algoritmos trabajan directamente con estados completos e intentan mejorarlos progresivamente usando una `heuristic function` o una función de evaluación.

El objetivo principal del assignment fue entender cómo se pueden resolver problemas de optimización o búsqueda aproximada usando técnicas como `hill climbing`, `simulated annealing`, `local beam search` and `genetic algorithms`.

---

## AI concepts used

Los conceptos principales de Artificial Intelligence utilizados en este assignment fueron:

- `Beyond classical search`
- `Local search`
- `Optimization problems`
- `State space`
- `Heuristic function`
- `Evaluation function`
- `Objective function`
- `Hill climbing`
- `Local maxima`
- `Plateaus`
- `Ridges`
- `Random-restart hill climbing`
- `Simulated annealing`
- `Temperature schedule`
- `Local beam search`
- `Genetic algorithms`
- `Population`
- `Fitness function`
- `Selection`
- `Crossover`
- `Mutation`
- `Search efficiency`
- `Approximate solutions`

---

## Representación del problema

En este tipo de búsqueda, el problema se representa usualmente como un conjunto de estados posibles donde cada estado tiene una calidad o puntuación asociada. Esa puntuación se calcula usando una `evaluation function`, `objective function` o `fitness function`, dependiendo del algoritmo.

La diferencia principal con la búsqueda clásica es que en `local search` muchas veces no interesa el camino completo que llevó a la solución. Lo importante es encontrar un estado final suficientemente bueno.

| Elemento | Descripción |
|---|---|
| `State` | Una configuración posible del problema. |
| `Neighbor` | Estado cercano obtenido mediante un pequeño cambio. |
| `Evaluation function` | Mide qué tan bueno es un estado. |
| `Objective function` | Función que se intenta maximizar o minimizar. |
| `Fitness function` | Función usada en `genetic algorithms` para evaluar individuos. |
| `Search strategy` | Método usado para moverse entre estados o generar nuevas soluciones. |

Esta representación es útil para problemas donde el espacio de búsqueda es muy grande y una búsqueda exhaustiva sería demasiado costosa.

---

## Approach / metodología

La metodología del assignment consistió en analizar o implementar algoritmos de `Beyond Classical Search` para resolver un problema donde la búsqueda clásica podía ser ineficiente.

El proceso general fue:

1. Representar cada solución posible como un `state`.
2. Definir cómo generar estados vecinos o nuevas soluciones.
3. Crear una `evaluation function` o `fitness function`.
4. Aplicar un algoritmo de búsqueda local o aproximada.
5. Comparar la calidad de las soluciones obtenidas.
6. Analizar limitaciones como `local maxima`, `plateaus` o falta de garantía de optimalidad.
7. Evaluar si el algoritmo produjo una solución aceptable bajo las restricciones del problema.

---

## Hill climbing

`Hill climbing` es un algoritmo de `local search` que comienza en un estado inicial y se mueve hacia estados vecinos que mejoran la función de evaluación.

La idea básica es:

1. Empezar con un estado.
2. Evaluar sus vecinos.
3. Moverse al vecino con mejor valor.
4. Repetir hasta que no haya una mejora disponible.

La ventaja de `hill climbing` es que puede ser simple y rápido. Sin embargo, su mayor limitación es que puede quedarse atrapado en:

- `Local maxima`
- `Plateaus`
- `Ridges`

Por eso, una mejora común es `random-restart hill climbing`, donde el algoritmo se reinicia desde diferentes estados iniciales para aumentar la probabilidad de encontrar una mejor solución.

---

## Simulated annealing

`Simulated annealing` es una técnica inspirada en procesos físicos de enfriamiento. A diferencia de `hill climbing`, este algoritmo puede aceptar temporalmente movimientos que empeoran la solución para escapar de `local maxima`.

La idea principal es que al inicio el algoritmo tiene mayor libertad para explorar, pero con el tiempo se vuelve más conservador según baja la `temperature`.

Conceptos importantes:

- `Temperature`: controla la probabilidad de aceptar peores movimientos.
- `Cooling schedule`: define cómo disminuye la temperatura.
- Exploración inicial: permite salir de soluciones locales pobres.
- Explotación final: se concentra en mejorar la solución encontrada.

Este algoritmo muestra que a veces aceptar una peor decisión a corto plazo puede ayudar a encontrar una mejor solución global.

---

## Local beam search

`Local beam search` mantiene varios estados a la vez en lugar de trabajar con un solo estado. En cada iteración, genera sucesores para esos estados y conserva los mejores.

La ventaja es que puede explorar varias regiones del `state space` simultáneamente. Sin embargo, si todos los estados se vuelven muy similares, el algoritmo puede perder diversidad y comportarse como una versión menos efectiva de `hill climbing`.

---

## Genetic algorithms

`Genetic algorithms` están inspirados en ideas de evolución natural. En este enfoque, se trabaja con una `population` de soluciones candidatas, donde cada individuo representa una posible solución.

El proceso general incluye:

1. Crear una población inicial.
2. Evaluar cada individuo usando una `fitness function`.
3. Seleccionar individuos con mejor desempeño.
4. Combinar soluciones mediante `crossover`.
5. Introducir cambios aleatorios mediante `mutation`.
6. Repetir el proceso por varias generaciones.

Este tipo de algoritmo es útil en problemas donde no es fácil diseñar una solución directa, pero sí es posible evaluar qué tan buena es una solución candidata.

---

## Evidencia incluida

La evidencia de este assignment debe colocarse en las carpetas correspondientes:

- `code/`: notebooks, scripts o archivos fuente del assignment de `Beyond Classical Search`.
- `evidence/`: screenshots, outputs, tablas comparativas, imágenes, reportes o enlaces a video demo.

Evidencia sugerida:

- [ ] Código final del `Programming assignment Chapter 4`.
- [ ] Video o enlace del `Programming assignment Chapter 4 - Video`.
- [ ] Screenshot de Moodle mostrando entrega completada.
- [ ] Output mostrando solución obtenida.
- [ ] Tabla comparando resultados de distintos algoritmos.
- [ ] Gráfica o explicación de evolución de la función de evaluación.
- [ ] Reflexión sobre limitaciones del algoritmo usado.

---

## Challenges

Uno de los retos principales de este assignment fue entender que estos algoritmos no siempre garantizan una solución óptima. A diferencia de algunos métodos clásicos de `Search`, los algoritmos de `Beyond Classical Search` muchas veces buscan soluciones suficientemente buenas dentro de un tiempo razonable.

También fue retante entender la diferencia entre explorar el `state space` y explotar soluciones prometedoras. Por ejemplo, `hill climbing` explota mejoras locales, pero puede quedarse atrapado. `Simulated annealing` permite más exploración al inicio. `Genetic algorithms` exploran usando una población completa, pero dependen mucho de la calidad de la `fitness function`, la selección, el `crossover` y la `mutation`.

Otro reto fue reconocer que la representación de la solución afecta directamente el desempeño del algoritmo. Si el estado, los vecinos o la función de evaluación están mal definidos, el algoritmo puede producir resultados pobres aunque esté implementado correctamente.

---

## What I learned

Este assignment me ayudó a entender que en Artificial Intelligence no todos los problemas se pueden resolver con búsqueda exhaustiva o métodos que garanticen optimalidad. Muchos problemas reales tienen espacios de búsqueda enormes, por lo que se necesitan estrategias aproximadas, heurísticas o inspiradas en procesos naturales.

Aprendí que `local search` cambia la forma de pensar el problema: en vez de enfocarse en el camino completo, se enfoca en mejorar estados. También aprendí que una buena `evaluation function` es fundamental, porque guía el proceso de búsqueda y determina qué soluciones se consideran mejores.

Además, entendí que algoritmos como `simulated annealing` y `genetic algorithms` muestran una idea importante de AI: a veces es mejor encontrar una solución suficientemente buena de forma eficiente que intentar encontrar la solución perfecta con un costo computacional demasiado alto.

---

## Mejoras futuras

Si tuviera más tiempo, mejoraría este assignment de las siguientes maneras:

- Comparar formalmente `hill climbing`, `simulated annealing`, `local beam search` and `genetic algorithms`.
- Medir tiempo de ejecución, número de iteraciones y calidad de la solución.
- Probar diferentes `heuristic functions` o `fitness functions`.
- Añadir gráficas para mostrar cómo mejora la solución con el tiempo.
- Implementar `random-restart hill climbing`.
- Ajustar el `temperature schedule` en `simulated annealing`.
- Probar diferentes tasas de `mutation` and `crossover` en `genetic algorithms`.
- Añadir casos de prueba con problemas de distinta dificultad.

Estas mejoras harían que el assignment fuera más sólido, más analítico y más útil como evidencia de aprendizaje en el portfolio.