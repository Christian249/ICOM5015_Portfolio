# Chapter 4 - Beyond Classical Search

## Propósito de esta sección

Esta sección documenta los quizzes y actividades relacionados con `Chapter 4 - Beyond Classical Search`. El propósito de estos quizzes fue reforzar métodos de búsqueda que se usan cuando los algoritmos clásicos de `Search` no son prácticos por el tamaño del `state space`, el costo computacional o la dificultad de encontrar una solución óptima exacta.

Este capítulo fue importante porque mostró que en Artificial Intelligence muchas veces no se puede explorar todo el espacio de búsqueda. En esos casos, se usan métodos aproximados, heurísticos o inspirados en procesos naturales para encontrar soluciones suficientemente buenas dentro de un tiempo razonable.

---

## Evidencia

La evidencia de esta sección puede incluir:

- [ ] Screenshot de `Chapter 4 Beyond Classical Search`.
- [ ] Screenshot o resumen de `Hill climbing and heuristic functions`.
- [ ] Screenshot o resumen de `Simulated annealing quiz and local beam search`.
- [ ] Screenshot o resumen de `Genetic Algorithms`.
- [ ] Screenshot o resumen de `Chapter 4 Video 2 Quiz`.
- [ ] Screenshot o resumen de `Chapter 4 Video 3 Quiz`.
- [ ] Notas personales o correcciones de preguntas difíciles.

---

## Conceptos reforzados

Los quizzes y actividades de `Chapter 4 - Beyond Classical Search` reforzaron los siguientes conceptos:

- `Beyond classical search`
- `Local search`
- `Optimization problems`
- `State space`
- `Heuristic function`
- `Evaluation function`
- `Objective function`
- `Hill climbing`
- `Local maxima`
- `Global maximum`
- `Plateaus`
- `Ridges`
- `Random-restart hill climbing`
- `Simulated annealing`
- `Temperature`
- `Cooling schedule`
- `Local beam search`
- `Stochastic beam search`
- `Genetic algorithms`
- `Population`
- `Individual`
- `Fitness function`
- `Selection`
- `Crossover`
- `Mutation`
- `Generations`
- `Approximate solutions`

---

## Resumen de aprendizaje

`Chapter 4 - Beyond Classical Search` me ayudó a entender que no todos los problemas de Artificial Intelligence se pueden resolver con búsqueda clásica. En problemas grandes o complejos, puede ser imposible explorar todo el `search tree` o garantizar una solución óptima en un tiempo razonable.

Los quizzes reforzaron la idea de que `local search` trabaja de manera diferente a algoritmos como `BFS`, `DFS`, `UCS` o `A* Search`. En muchos métodos de `local search`, lo importante no es encontrar una ruta completa desde un `initial state` hasta un `goal state`, sino mejorar progresivamente un estado hasta obtener una solución suficientemente buena.

También aprendí que estos algoritmos dependen mucho de una buena `evaluation function` o `fitness function`. Si la función que mide la calidad de una solución está mal diseñada, el algoritmo puede moverse hacia soluciones pobres o quedarse atrapado en puntos que parecen buenos localmente, pero no son la mejor solución global.

---

## Comparación de métodos principales

| Método | Idea principal | Ventaja | Limitación |
|---|---|---|---|
| `Hill climbing` | Se mueve al vecino que mejora la solución actual. | Simple y rápido. | Puede quedarse atrapado en `local maxima`, `plateaus` o `ridges`. |
| `Random-restart hill climbing` | Ejecuta hill climbing desde varios estados iniciales. | Reduce riesgo de quedarse en un mal máximo local. | No garantiza optimalidad. |
| `Simulated annealing` | Acepta algunos movimientos peores para escapar de máximos locales. | Balancea exploración y explotación. | Depende del `cooling schedule`. |
| `Local beam search` | Mantiene varios estados candidatos al mismo tiempo. | Explora varias regiones del `state space`. | Puede perder diversidad si los estados se vuelven similares. |
| `Genetic algorithms` | Usa población, selección, crossover y mutation. | Útil en espacios grandes y problemas de optimización. | Depende mucho de la `fitness function` y parámetros del algoritmo. |

---

## Hill climbing and limitations

`Hill climbing` fue uno de los conceptos principales del capítulo. La idea es comenzar con un estado y moverse a un vecino que mejore la función de evaluación.

El problema es que este método puede fallar si encuentra:

- `Local maxima`: estados mejores que sus vecinos, pero no mejores que todos los estados posibles.
- `Plateaus`: regiones donde muchos estados tienen el mismo valor.
- `Ridges`: regiones donde la dirección de mejora no es directa o requiere movimientos más complejos.

Esto me ayudó a entender por qué un algoritmo puede parecer que “mejoró” la solución, pero aun así no encontrar la mejor solución global.

---

## Simulated annealing

`Simulated annealing` me pareció importante porque introduce una idea contraintuitiva: a veces aceptar una solución temporalmente peor puede ayudar a encontrar una mejor solución a largo plazo.

Al inicio, cuando la `temperature` es alta, el algoritmo permite más exploración. Luego, mientras baja la temperatura según el `cooling schedule`, el algoritmo se vuelve más selectivo. Esto permite escapar de algunos `local maxima` y luego concentrarse en mejorar la solución encontrada.

---

## Genetic algorithms

Los `genetic algorithms` reforzaron la idea de buscar soluciones usando una población de candidatos. Cada `individual` representa una solución posible y se evalúa usando una `fitness function`.

El proceso usa:

- `Selection`: escoger mejores individuos.
- `Crossover`: combinar partes de soluciones.
- `Mutation`: introducir variación aleatoria.
- `Generations`: repetir el proceso para mejorar la población.

Este enfoque fue útil para entender cómo algunos algoritmos de AI usan ideas inspiradas en la naturaleza para explorar espacios de búsqueda complejos.

---

## Reflexión

Este quiz me ayudó a verificar mi comprensión de `Chapter 4 - Beyond Classical Search`. La lección principal fue que en AI muchas veces se trabaja con problemas donde la solución perfecta no es práctica o no se puede encontrar fácilmente. En esos casos, los algoritmos aproximados son valiosos porque permiten encontrar soluciones buenas con recursos limitados.

También aprendí que estos algoritmos requieren cuidado. No basta con correr `hill climbing` o un `genetic algorithm`; hay que definir correctamente la representación del estado, la función de evaluación, los vecinos, la población o los parámetros del algoritmo. Una mala representación puede producir resultados pobres aunque el algoritmo esté bien implementado.

Este capítulo también me ayudó a ver que AI no siempre se trata de garantizar la respuesta óptima, sino de tomar buenas decisiones bajo limitaciones de tiempo, memoria e información.

---

## Conexión con capítulos posteriores

Los conceptos de `Chapter 4 - Beyond Classical Search` se conectan con otros temas del curso:

| Tema posterior | Conexión con Chapter 4 |
|---|---|
| `Chapter 5 - Adversarial Search` | En juegos complejos, a veces se usan evaluaciones heurísticas por límite de profundidad. |
| `Chapter 6 - CSP` | Algunos CSP pueden beneficiarse de heurísticas para reducir el espacio de búsqueda. |
| `LLMs and Hybrid systems` | Los sistemas modernos también pueden necesitar mecanismos de búsqueda, optimización o validación externa. |
| `Applications and Demonstrations` | Muchas aplicaciones reales usan soluciones aproximadas cuando el problema es muy grande. |

---

## Qué debo repasar

Después de este quiz, los temas que debo mantener claros son:

- Diferencia entre `classical search` and `local search`.
- Qué es una `evaluation function`.
- Cómo funciona `hill climbing`.
- Por qué existen `local maxima`, `plateaus` and `ridges`.
- Cómo `simulated annealing` usa `temperature` and `cooling schedule`.
- Cómo funciona `local beam search`.
- Cómo funcionan `genetic algorithms`.
- Qué significa buscar una solución aproximada y no necesariamente óptima.