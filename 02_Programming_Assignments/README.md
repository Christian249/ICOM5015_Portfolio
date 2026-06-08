# Programming Assignments

## Propósito de esta sección

Esta sección presenta los `programming assignments` desarrollados durante el curso ICOM5015/CIIC5015 Artificial Intelligence. El propósito no es solamente guardar el código final, sino documentar cómo cada assignment ayudó a convertir conceptos teóricos de AI en sistemas ejecutables, analizables y verificables.

Cada assignment incluye una explicación del problema, los conceptos de Artificial Intelligence utilizados, la metodología aplicada, la evidencia de ejecución y una reflexión sobre los retos enfrentados. Esta estructura permite demostrar no solo que el código funcionó, sino también que entendí cómo formular, implementar y validar soluciones de AI.

---

## Assignments incluidos

1. [Chapter 2 - Agents](Chapter_2_Agents/)
2. [Chapter 3 - Search](Chapter_3_Search/)
3. [Chapter 4 - Beyond Classical Search](Chapter_4_Beyond_Classical_Search/)
4. [Chapter 5 - Adversarial Search](Chapter_5_Adversarial_Search/)
5. [Chapter 6 - CSP](Chapter_6_CSP/)
6. [Bonus - CSP Sudoku Solver](Bonus_CSP_Sudoku_Solver/)

---

## Estructura recomendada para cada assignment

Cada folder de assignment debe incluir:

- `README.md`: explicación del assignment, conceptos utilizados, metodología, retos, aprendizaje y mejoras futuras.
- `code/`: notebooks, scripts o archivos fuente.
- `evidence/`: screenshots, outputs, tablas, imágenes, reportes, evidencia de Moodle o enlaces a video demo.

La estructura general de reflexión para cada assignment es:

| Parte | Qué debe explicar |
|---|---|
| Descripción del problema | Qué se resolvió y cuál era el objetivo principal. |
| `AI concepts used` | Conceptos de AI aplicados en el assignment. |
| `Approach / metodología` | Cómo se representó el problema y qué algoritmo o estrategia se usó. |
| Evidencia incluida | Código, screenshots, outputs, reportes o videos. |
| `Challenges` | Qué fue difícil y por qué. |
| `What I learned` | Qué aprendizaje concreto dejó el assignment. |
| Mejoras futuras | Cómo se podría mejorar el código, la eficiencia, la documentación o la validación. |

---

## Resumen de assignments y conceptos

| Assignment | Conceptos principales | Evidencia esperada |
|---|---|---|
| `Chapter 2 - Agents` | `rational agents`, `PEAS`, `environment`, `sensors`, `actuators`, `task environment` | Tabla PEAS, reporte, video, screenshot o código si aplica. |
| `Chapter 3 - Search` | `initial state`, `actions`, `goal test`, `path cost`, `BFS`, `DFS`, `UCS`, `A* Search`, `heuristics` | Código, output de solución, tabla comparativa, análisis de `admissibility` and `consistency`. |
| `Chapter 4 - Beyond Classical Search` | `hill climbing`, `simulated annealing`, `local beam search`, `genetic algorithms`, `evaluation function` | Código, gráficas, outputs, comparación de calidad de soluciones. |
| `Chapter 5 - Adversarial Search` | `minimax`, `alpha-beta pruning`, `utility function`, `game tree`, `expectiminimax` | Código, árbol de juego, output de decisiones, demo o video. |
| `Chapter 6 - CSP` | `Constraint Satisfaction Problems`, `variables`, `domains`, `constraints`, `consistency`, `backtracking` | Código, modelo CSP, outputs, validación de solución. |
| `Bonus - CSP Sudoku Solver` | `CSP`, Sudoku, `backtracking search`, `constraint propagation`, validación | Notebook/script, tablero inicial, tablero resuelto y verificación. |

---

## Cómo validar cada assignment

Para que cada assignment sea sólido dentro del portfolio, debe poder contestar estas preguntas:

1. ¿Qué problema se resolvió?
2. ¿Cómo se representó el problema?
3. ¿Qué conceptos de Artificial Intelligence se usaron?
4. ¿Qué algoritmo o metodología se aplicó?
5. ¿Cómo se sabe que el resultado es correcto?
6. ¿Qué limitaciones tuvo la solución?
7. ¿Qué se aprendió del proceso?
8. ¿Qué se mejoraría en una próxima versión?

Estas preguntas evitan que el portfolio sea solo una colección de archivos. La meta es demostrar comprensión, implementación y reflexión crítica.

---

## Reflexión general

Los `programming assignments` fueron una parte central del curso porque convirtieron conceptos abstractos de Artificial Intelligence en soluciones ejecutables. Al implementar agentes, algoritmos de `Search`, métodos de `Beyond Classical Search`, `Adversarial Search` and `CSP`, pude ver que una solución de AI requiere más que obtener una respuesta: requiere formular bien el problema, escoger una representación adecuada, manejar complejidad y validar resultados.

Una lección importante fue que cada tipo de problema necesita una forma distinta de pensar. En `Agents`, lo esencial fue entender percepción, acción y desempeño. En `Search`, la clave fue formular estados, acciones y metas. En `Beyond Classical Search`, aprendí que a veces se buscan soluciones suficientemente buenas en espacios enormes. En `Adversarial Search`, el reto fue razonar considerando oponentes. En `CSP`, el enfoque cambió hacia variables, domains y constraints.

En conjunto, estos assignments fortalecieron mi comprensión de AI como una disciplina práctica y formal, donde programar es solo una parte del proceso. También hay que analizar, justificar, probar y mejorar las soluciones.