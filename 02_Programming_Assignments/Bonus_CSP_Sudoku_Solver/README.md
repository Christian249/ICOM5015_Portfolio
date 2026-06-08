# Bonus - CSP Sudoku Solver

## Descripción del assignment

Este assignment consistió en implementar un `Sudoku Solver` usando el enfoque de `Constraint Satisfaction Problems (CSP)`. El objetivo principal fue representar un tablero de Sudoku como un problema de restricciones, donde cada celda del tablero es una variable, cada variable tiene un conjunto posible de valores y la solución debe cumplir todas las reglas del juego.

En Sudoku, el problema no se resuelve simplemente probando números al azar. Se debe garantizar que cada fila, cada columna y cada subcuadro de 3x3 contenga los valores del 1 al 9 sin repeticiones. Por eso, Sudoku es un buen ejemplo de `CSP`, porque se puede modelar formalmente usando `variables`, `domains` and `constraints`.

---

## AI concepts used

Los conceptos principales de Artificial Intelligence utilizados en este assignment fueron:

- `Constraint Satisfaction Problems (CSP)`
- `Variables`
- `Domains`
- `Constraints`
- `Backtracking search`
- `Constraint propagation`
- `Consistency`
- `Arc consistency`, si fue implementado o discutido
- `Minimum Remaining Values (MRV)`, si fue implementado
- `Forward checking`, si fue implementado
- Validación de soluciones

---

## Representación del problema

El tablero de Sudoku se representó como un conjunto de 81 celdas. Cada celda corresponde a una `variable`.

- Si una celda ya tenía un número inicial, su `domain` quedaba restringido a ese único valor.
- Si una celda estaba vacía, su `domain` inicial era `{1, 2, 3, 4, 5, 6, 7, 8, 9}`.
- Las `constraints` se definieron a partir de las reglas del Sudoku:
  - No repetir valores en una misma fila.
  - No repetir valores en una misma columna.
  - No repetir valores en un mismo bloque de 3x3.

Esta representación permitió tratar el Sudoku como un problema de búsqueda con restricciones, en vez de verlo solamente como un juego.

---

## Approach / metodología

La metodología usada fue modelar el Sudoku como un `CSP` y aplicar una estrategia de búsqueda para asignar valores válidos a las celdas vacías.

El proceso general fue:

1. Leer o definir el tablero inicial.
2. Identificar las celdas vacías.
3. Asignar un `domain` a cada celda.
4. Verificar las `constraints` de filas, columnas y bloques de 3x3.
5. Usar `backtracking search` para probar asignaciones posibles.
6. Rechazar asignaciones que violen restricciones.
7. Continuar hasta completar el tablero o determinar que no hay solución válida.
8. Validar la solución final.

La idea central fue reducir el espacio de búsqueda usando restricciones. En vez de explorar todas las combinaciones posibles, el algoritmo descarta temprano las asignaciones inválidas.

---

## Evidencia incluida

La evidencia de este assignment debe colocarse en las carpetas correspondientes:

- `code/`: notebooks, scripts o archivos fuente del `Sudoku Solver`.
- `evidence/`: screenshots, outputs, tablas, imágenes del tablero resuelto o enlaces a video demo.

Evidencia sugerida:

- [ ] Código final del solver.
- [ ] Screenshot del tablero inicial.
- [ ] Screenshot del tablero resuelto.
- [ ] Output mostrando que la solución es válida.
- [ ] Breve explicación o demo del algoritmo funcionando.
- [ ] Validación de filas, columnas y bloques de 3x3.

---

## Challenges

Uno de los retos principales de este assignment fue entender que el Sudoku no debe resolverse únicamente como fuerza bruta. Aunque `backtracking search` puede encontrar una solución, sin buenas restricciones o validaciones puede volverse ineficiente.

Otro reto importante fue representar correctamente las reglas del Sudoku. Un error pequeño en la validación de filas, columnas o bloques de 3x3 puede causar que el algoritmo acepte una solución incorrecta o rechace una solución válida.

También fue importante manejar bien el estado del tablero durante la búsqueda. Cada vez que se prueba un valor, el algoritmo debe poder avanzar si la asignación es válida o retroceder correctamente si lleva a un conflicto.

---

## What I learned

Este assignment me ayudó a entender mejor cómo los `Constraint Satisfaction Problems (CSP)` permiten representar problemas donde la dificultad principal no es solo encontrar un valor, sino encontrar una combinación de valores que cumpla múltiples restricciones al mismo tiempo.

Aprendí que en AI es muy importante escoger una buena representación del problema. En Sudoku, representar cada celda como una variable y cada regla como una restricción permite resolver el problema de forma más organizada y verificable.

También entendí que los algoritmos de búsqueda pueden mejorar mucho cuando se combinan con restricciones, heurísticas o propagación de información. Esto conecta directamente con la idea de que un sistema de Artificial Intelligence no solo debe probar opciones, sino usar conocimiento del problema para reducir posibilidades y tomar mejores decisiones.

---

## Mejoras futuras

Si tuviera más tiempo, mejoraría el `Sudoku Solver` añadiendo técnicas más eficientes de `CSP`, como:

- `Minimum Remaining Values (MRV)` para escoger primero la celda con menos valores posibles.
- `Forward checking` para reducir domains después de cada asignación.
- `Arc consistency` para detectar conflictos antes de hacer más búsqueda.
- Mejor visualización del tablero antes y después de resolverlo.
- Mensajes de validación más claros.
- Pruebas con Sudokus de diferentes niveles de dificultad.
- Comparación de tiempo de ejecución entre `backtracking` simple y versiones con heurísticas.

Estas mejoras harían que el solver fuera más eficiente, más fácil de verificar y más profesional como evidencia dentro del portfolio.