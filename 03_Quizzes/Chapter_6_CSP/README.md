# Chapter 6 - CSP

## Propósito de esta sección

Esta sección documenta los quizzes y actividades relacionados con `Chapter 6 - Constraint Satisfaction Problems (CSP)`. El propósito de estos quizzes fue reforzar cómo se modelan problemas de Artificial Intelligence usando `variables`, `domains` and `constraints`.

Este capítulo fue importante porque presentó una forma distinta de resolver problemas. En vez de enfocarse solamente en encontrar una ruta desde un `initial state` hasta un `goal state`, los `CSP` buscan una asignación de valores que satisfaga todas las restricciones del problema.

---

## Evidencia

La evidencia de esta sección puede incluir:

- [ ] Screenshot de `Basic CSP Concepts`.
- [ ] Screenshot o resumen de `Consistency in CSP`.
- [ ] Screenshot o resumen de actividades de `Constraint Satisfaction Problems Video 1`.
- [ ] Screenshot o resumen de actividades de `Constraint Satisfaction Problems Video 2`.
- [ ] Screenshot o resumen de actividades de `Constraint Satisfaction Problems Video 3`.
- [ ] Screenshot o resumen de actividades de `Constraint Satisfaction Problems Video 4`.
- [ ] Screenshot de quiz, score o preguntas corregidas.
- [ ] Notas personales sobre `variables`, `domains`, `constraints` and `consistency`.

---

## Conceptos reforzados

Los quizzes y actividades de `Chapter 6 - CSP` reforzaron los siguientes conceptos:

- `Constraint Satisfaction Problems (CSP)`
- `Variables`
- `Domains`
- `Constraints`
- `Assignments`
- `Complete assignment`
- `Consistent assignment`
- `Partial assignment`
- `Solution`
- `Constraint graph`
- `Unary constraints`
- `Binary constraints`
- `Higher-order constraints`
- `Backtracking search`
- `Inference in CSP`
- `Forward checking`
- `Constraint propagation`
- `Node consistency`
- `Arc consistency`
- `AC-3`
- `Minimum Remaining Values (MRV)`
- `Degree heuristic`
- `Least Constraining Value (LCV)`
- `Sudoku as CSP`
- `Map coloring`
- Scheduling and assignment problems

---

## Resumen de aprendizaje

`Chapter 6 - CSP` me ayudó a entender que algunos problemas de Artificial Intelligence se representan mejor como problemas de restricciones. En un `CSP`, la meta no es necesariamente encontrar una ruta, sino encontrar una asignación de valores para un conjunto de variables de forma que todas las restricciones se cumplan.

Los quizzes reforzaron que un `CSP` se define principalmente por tres elementos:

| Elemento | Descripción |
|---|---|
| `Variables` | Elementos que necesitan recibir un valor. |
| `Domains` | Conjunto de valores posibles para cada variable. |
| `Constraints` | Reglas que limitan qué combinaciones de valores son válidas. |

Esta estructura permite modelar problemas como Sudoku, asignación de horarios, coloreo de mapas, asignación de recursos y otros problemas donde varias condiciones deben cumplirse al mismo tiempo.

---

## Assignments and consistency

Una idea importante del capítulo fue distinguir entre diferentes tipos de asignaciones:

- `Partial assignment`: asignación incompleta donde solo algunas variables tienen valor.
- `Complete assignment`: asignación donde todas las variables tienen valor.
- `Consistent assignment`: asignación que no viola ninguna restricción.
- `Solution`: asignación completa y consistente.

Esta distinción fue útil porque en `CSP` no basta con asignar valores a todas las variables. La asignación también debe cumplir todas las restricciones.

---

## Backtracking search

`Backtracking search` es una estrategia básica para resolver `CSP`. El algoritmo asigna valores a variables paso a paso. Si una asignación viola alguna restricción, el algoritmo retrocede y prueba otra opción.

La idea general es:

1. Escoger una variable sin asignar.
2. Probar un valor de su `domain`.
3. Verificar si la asignación es consistente.
4. Continuar con la próxima variable.
5. Si hay conflicto, hacer backtrack.
6. Terminar cuando se obtiene una asignación completa y consistente.

Este método es correcto, pero puede ser ineficiente si no se combina con heurísticas o propagación de restricciones.

---

## Consistency and inference

Los quizzes también reforzaron la importancia de la consistencia en `CSP`. La consistencia permite reducir el espacio de búsqueda eliminando valores que no pueden formar parte de una solución válida.

Conceptos importantes:

- `Node consistency`: una variable cumple sus restricciones unarias.
- `Arc consistency`: para cada valor de una variable, existe algún valor compatible en la variable conectada.
- `Constraint propagation`: proceso de usar restricciones para reducir domains.
- `Forward checking`: después de asignar un valor, se eliminan valores incompatibles de variables vecinas.
- `AC-3`: algoritmo usado para imponer `arc consistency`.

Estas técnicas ayudan a detectar conflictos antes de explorar ramas innecesarias.

---

## Heuristics in CSP

Las heurísticas ayudan a mejorar la eficiencia de `backtracking search`.

Algunas heurísticas importantes son:

| Heuristic | Idea |
|---|---|
| `Minimum Remaining Values (MRV)` | Escoger la variable con menos valores legales disponibles. |
| `Degree heuristic` | Escoger la variable que participa en más constraints con variables no asignadas. |
| `Least Constraining Value (LCV)` | Escoger el valor que deja más opciones disponibles para las demás variables. |

Estas heurísticas no cambian las reglas del problema, pero pueden reducir significativamente el número de intentos necesarios para encontrar una solución.

---

## Ejemplo: Sudoku as CSP

Sudoku es un ejemplo claro de `Constraint Satisfaction Problem`.

| Componente CSP | Sudoku |
|---|---|
| `Variables` | Las 81 celdas del tablero. |
| `Domains` | Valores posibles del 1 al 9. |
| `Constraints` | No repetir números en filas, columnas ni bloques de 3x3. |
| `Solution` | Tablero completo donde todas las restricciones se cumplen. |

Este ejemplo me ayudó a ver cómo un juego puede transformarse en un problema formal de Artificial Intelligence.

---

## Reflexión

Este quiz me ayudó a verificar mi comprensión de `Chapter 6 - CSP`. La parte más importante fue entender que un `CSP` se enfoca en encontrar una combinación válida de valores, no simplemente en recorrer estados.

También aprendí que la representación del problema es fundamental. Si se definen mal las `variables`, los `domains` o las `constraints`, el algoritmo puede fallar o aceptar soluciones incorrectas. Esto se vio claramente con ejemplos como Sudoku, donde las restricciones de filas, columnas y bloques deben estar correctamente definidas.

Otra lección importante fue que `backtracking search` puede resolver muchos `CSP`, pero puede ser lento si se usa sin estrategias adicionales. Técnicas como `forward checking`, `arc consistency`, `MRV` and `LCV` ayudan a reducir el espacio de búsqueda y hacer el proceso más eficiente.

---

## Conexión con capítulos posteriores

Los conceptos de `Chapter 6 - CSP` se conectan con otros temas del curso:

| Tema | Conexión con CSP |
|---|---|
| `Chapter 3 - Search` | `Backtracking search` usa ideas de búsqueda para explorar asignaciones posibles. |
| `Chapter 4 - Beyond Classical Search` | Las heurísticas ayudan a reducir espacios de búsqueda grandes. |
| `Chapter 5 - Adversarial Search` | Ambos requieren representación formal del problema antes de decidir. |
| `Chapter 7 - Logic Agents` | Las restricciones se relacionan con reglas, consistencia e inferencia. |
| `Applications and Demonstrations` | Problemas reales de scheduling, asignación y recursos se modelan como `CSP`. |

---

## Qué debo repasar

Después de este quiz, los temas que debo mantener claros son:

- Qué es un `Constraint Satisfaction Problem`.
- Cómo identificar `variables`, `domains` and `constraints`.
- Diferencia entre `partial assignment`, `complete assignment`, `consistent assignment` and `solution`.
- Cómo funciona `backtracking search`.
- Qué hace `forward checking`.
- Qué significa `arc consistency`.
- Para qué sirve `AC-3`.
- Cómo ayudan `MRV`, `Degree heuristic` and `LCV`.
- Cómo modelar Sudoku como `CSP`.