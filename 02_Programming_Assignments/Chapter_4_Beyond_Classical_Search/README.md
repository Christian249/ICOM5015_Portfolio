# Chapter 4 - Beyond Classical Search

## Entrega

Este programming assignment incluye el código final y la evidencia correspondiente al assignment de Chapter 4 - Beyond Classical Search. El trabajo se enfocó en Exercise 4.4, donde se generaron múltiples instancias de 8-puzzle y 8-queens para resolverlas usando distintos métodos de búsqueda local.

- [Código del assignment](code/)
- [Evidencia del assignment](evidence/)

---

## Explicación breve

El assignment consistió en generar una cantidad grande de instancias de 8-puzzle y 8-queens, y resolverlas, cuando fuera posible, usando algoritmos de local search.

Los métodos principales trabajados fueron:

- Hill climbing
- Steepest-ascent hill climbing
- First-choice hill climbing
- Hill climbing with random restart
- Simulated annealing

A diferencia de los algoritmos de Search clásicos, estos métodos no necesariamente exploran un árbol completo de búsqueda. En cambio, trabajan con estados completos e intentan mejorar una solución actual usando una función de evaluación o heuristic function. En el caso de 8-queens, el objetivo fue encontrar una configuración donde ninguna reina atacara a otra. Para esto, la función de evaluación podía medir la cantidad de conflictos entre reinas. En el caso de 8-puzzle, el objetivo fue analizar el desempeño de los algoritmos al intentar llegar al estado meta, midiendo costo de búsqueda y porcentaje de problemas resueltos. El assignment también requería medir resultados, comparar algoritmos y comentar el desempeño observado. Esto incluía analizar el costo de búsqueda, el porcentaje de soluciones encontradas y la relación entre los resultados y el costo óptimo de solución.

---

## Reflexión

Este assignment me ayudó a entender que no todos los problemas de AI se resuelven explorando sistemáticamente todo el espacio de estados. En problemas grandes, puede ser más práctico usar métodos de local search que buscan mejorar una solución actual en vez de construir un camino completo desde un estado inicial hasta una meta. Uno de los retos principales fue entender las limitaciones de hill climbing. Aunque puede ser eficiente, también puede quedarse atrapado en local maxima, local minima, plateaus o ridges. Esto explicó por qué random restart puede mejorar los resultados: al comenzar desde varios estados iniciales, aumenta la probabilidad de encontrar una mejor solución. Otro reto fue comparar los algoritmos de forma justa. No basta con mirar si un algoritmo encontró una solución; también hay que medir el costo de búsqueda, cuántos intentos necesitó y qué porcentaje de problemas resolvió. Esto me ayudó a ver la importancia de usar tablas, gráficas y análisis de resultados. También aprendí que simulated annealing puede aceptar movimientos peores al inicio para escapar de soluciones locales pobres. Esta idea me pareció importante porque muestra que, en algunos problemas, aceptar temporalmente una peor solución puede ayudar a encontrar una mejor solución global. De este assignment aprendí que Beyond Classical Search es útil cuando el espacio de búsqueda es muy grande o cuando una solución suficientemente buena puede ser más práctica que buscar una solución óptima con métodos tradicionales.