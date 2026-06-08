# Applications and Demonstrations

## Propósito de esta sección

Esta sección presenta evidencia visual o práctica de los sistemas de Artificial Intelligence diseñados, implementados o demostrados durante el curso ICOM5015/CIIC5015. Puede incluir screenshots, outputs, videos, notebooks ejecutados, capturas de demos, reportes, enlaces o explicaciones de aplicaciones.

El propósito de esta sección no es repetir los `programming assignments`, sino mostrar cómo los conceptos del curso se pudieron observar funcionando en ejemplos concretos. Aquí se evidencia que las ideas de AI no se quedaron en teoría, sino que fueron aplicadas mediante código, simulaciones, análisis, demostraciones o visualizaciones.

---

## Demonstrations incluidas

| Demonstration | AI technique used | Evidencia esperada | Aplicabilidad real |
|---|---|---|---|
| `Chapter 2 - Agents Demo` | `Rational agents`, `PEAS`, `task environment` | Screenshot, video, tabla PEAS o reporte | Diseño y evaluación de agentes inteligentes. |
| `Chapter 3 - Search Demo` | `Search`, `BFS`, `DFS`, `UCS`, `A*`, `heuristics` | Notebook output, camino encontrado, tabla comparativa | Navegación, planificación, rutas, solución de problemas. |
| `Chapter 4 - Beyond Classical Search Demo` | `Hill climbing`, `simulated annealing`, `genetic algorithms`, `evaluation function` | Output, gráfica, comparación de soluciones | Optimización, scheduling, diseño, búsqueda aproximada. |
| `Chapter 5 - Adversarial Search Demo` | `Minimax`, `alpha-beta pruning`, `utility function`, `game tree` | Árbol de juego, output de decisiones, video demo | Juegos, simulaciones, estrategia y toma de decisiones competitivas. |
| `Chapter 6 - CSP Demo` | `CSP`, `variables`, `domains`, `constraints`, `backtracking` | Solución validada, screenshot, output o reporte | Sudoku, scheduling, asignación de recursos, restricciones. |
| `Logic Agents Demo`, si aplica | `Knowledge base`, `inference`, `resolution`, `forward chaining`, `backward chaining` | Ejemplos de inferencia, reglas, conclusiones derivadas | Sistemas expertos, validación lógica, razonamiento automatizado. |
| `LLMs and Prompt Engineering Demo`, si aplica | `LLMs`, `prompt engineering`, `verification`, `Hybrid systems` | Prompt, respuesta generada, análisis o corrección | Tutoría, redacción, asistencia técnica, automatización. |

> Nota: Esta tabla debe ajustarse según la evidencia real disponible. Si una demo no fue realizada o no tengo evidencia, debo marcarla como pendiente o eliminarla antes de entregar.

---

## Demonstration 1: `Agents and PEAS`

### Problema

Esta demostración muestra cómo se puede analizar un sistema inteligente usando la estructura `PEAS`: `Performance`, `Environment`, `Actuators` and `Sensors`.

El problema principal fue describir un agente de forma formal, identificando qué objetivo persigue, en qué ambiente opera, cómo percibe información y cómo actúa.

### AI technique used

- `Rational agents`
- `PEAS descriptions`
- `Task environment`
- `Sensors`
- `Actuators`
- `Performance measure`

### Evidencia

- [ ] Tabla PEAS.
- [ ] Screenshot de la entrega.
- [ ] Reporte o documento.
- [ ] Video, si aplica.

### Aplicabilidad real

Este tipo de análisis se puede usar para diseñar sistemas inteligentes como robots, asistentes virtuales, vehículos autónomos, sistemas de recomendación o agentes de servicio al cliente. Antes de programar un agente, es necesario entender su ambiente, sus objetivos y sus mecanismos de percepción y acción.

---

## Demonstration 2: `Search Algorithms`

### Problema

Esta demostración muestra cómo un agente puede resolver un problema mediante `Search`. Para esto, el problema debe representarse usando `initial state`, `actions`, `transition model`, `goal test`, `path cost` and `state space`.

### AI technique used

- `Problem formulation`
- `Search`
- `Uninformed search`
- `Informed search`
- `Breadth-First Search (BFS)`
- `Depth-First Search (DFS)`
- `Uniform-Cost Search (UCS)`
- `A* Search`
- `Heuristic function`

### Evidencia

- [ ] Notebook o script ejecutado.
- [ ] Output mostrando solución.
- [ ] Camino encontrado desde el `initial state` hasta el `goal state`.
- [ ] Tabla comparativa de algoritmos.
- [ ] Screenshot o video demo.

### Aplicabilidad real

Los algoritmos de búsqueda se aplican en planificación, navegación, videojuegos, rutas, solución de rompecabezas, toma de decisiones y sistemas donde un agente debe explorar alternativas para alcanzar una meta.

---

## Demonstration 3: `Beyond Classical Search`

### Problema

Esta demostración muestra cómo se pueden resolver problemas cuando el `state space` es demasiado grande para búsqueda clásica. En vez de explorar todas las posibilidades, se usan métodos aproximados que buscan mejorar soluciones usando una `evaluation function`.

### AI technique used

- `Local search`
- `Hill climbing`
- `Simulated annealing`
- `Local beam search`
- `Genetic algorithms`
- `Evaluation function`
- `Fitness function`

### Evidencia

- [ ] Código o notebook ejecutado.
- [ ] Output de solución.
- [ ] Gráfica de mejora, si aplica.
- [ ] Comparación entre métodos.
- [ ] Screenshot o video demo.

### Aplicabilidad real

Estos métodos se usan en optimización, scheduling, diseño, asignación de recursos, problemas con espacios grandes y situaciones donde una solución suficientemente buena es más práctica que buscar una solución perfecta.

---

## Demonstration 4: `Adversarial Search`

### Problema

Esta demostración muestra cómo un agente toma decisiones en un ambiente competitivo donde existe un oponente. El sistema debe analizar posibles movimientos y seleccionar una acción considerando que el oponente también actúa estratégicamente.

### AI technique used

- `Adversarial Search`
- `Game tree`
- `MAX player`
- `MIN player`
- `Utility function`
- `Minimax`
- `Alpha-beta pruning`
- `Evaluation function`
- `Expectiminimax`, si aplica

### Evidencia

- [ ] Código o notebook ejecutado.
- [ ] Output mostrando decisión del agente.
- [ ] Representación del `game tree`.
- [ ] Comparación entre `minimax` and `alpha-beta pruning`.
- [ ] Video demo.
- [ ] Screenshot de ejecución.

### Aplicabilidad real

`Adversarial Search` se aplica en juegos, simulaciones, estrategias competitivas, ciberseguridad, negociación automatizada y escenarios donde varios agentes tienen objetivos opuestos o parcialmente conflictivos.

---

## Demonstration 5: `CSP Solver`

### Problema

Esta demostración muestra cómo resolver un problema mediante `Constraint Satisfaction Problems (CSP)`. La meta es encontrar una asignación completa y consistente de valores para un conjunto de variables.

### AI technique used

- `Constraint Satisfaction Problems (CSP)`
- `Variables`
- `Domains`
- `Constraints`
- `Backtracking search`
- `Forward checking`, si aplica
- `Arc consistency`, si aplica
- `MRV`, si aplica
- `LCV`, si aplica

### Evidencia

- [ ] Código o notebook ejecutado.
- [ ] Definición de variables, domains y constraints.
- [ ] Output mostrando solución.
- [ ] Validación de consistencia.
- [ ] Screenshot o video demo.
- [ ] Sudoku resuelto, si aplica.

### Aplicabilidad real

Los `CSP` se aplican en Sudoku, scheduling, asignación de recursos, planificación de turnos, asignación de salones, configuración de sistemas, logística y problemas donde múltiples restricciones deben cumplirse al mismo tiempo.

---

## Demonstration 6: `LLMs and Prompt Engineering`

### Problema

Esta demostración muestra cómo un `Large Language Model (LLM)` puede ayudar a explicar conceptos, generar ideas o apoyar el aprendizaje, pero también cómo sus respuestas necesitan verificación.

### AI technique used

- `Large Language Models (LLMs)`
- `Prompt engineering`
- `Generative AI`
- `Verification`
- `Hallucination detection`
- `Hybrid systems`
- `Responsible use of AI tools`

### Evidencia

- [ ] Prompt usado.
- [ ] Respuesta generada.
- [ ] Corrección o análisis de la respuesta.
- [ ] Comparación con material del curso.
- [ ] Reflexión sobre limitaciones.
- [ ] Screenshot o texto de ejemplo.

### Aplicabilidad real

Los `LLMs` pueden usarse como asistentes de estudio, apoyo en programación, redacción, tutoría, análisis de ideas y automatización. Sin embargo, en aplicaciones reales deben combinarse con verificación, supervisión humana y herramientas externas cuando se requiere precisión.

---

## Reflexión general

Las demonstrations ayudan a mostrar que los conceptos de AI no se quedan en teoría. Cuando se implementa un agente, un algoritmo de `Search`, un `game-playing agent` o un `CSP solver`, se puede observar directamente cómo la representación del problema afecta la eficiencia, la explicación y la calidad de la solución.

Una lección importante fue que una demo no solo debe mostrar que “algo corrió”. También debe mostrar qué problema se resolvió, qué técnica de AI se usó, qué evidencia prueba que funcionó y qué limitaciones tiene. En AI, la validación es parte esencial de la demostración.

También aprendí que las aplicaciones reales muchas veces requieren combinar técnicas. Por ejemplo, un `LLM` puede ayudar a explicar un problema, pero un módulo de `Search`, `CSP` o lógica puede ser necesario para validar decisiones. Esta idea conecta con los `Hybrid systems`.

---

## Cómo validar esta sección

Para que una demonstration sea sólida, debe responder:

1. ¿Qué problema resolvía?
2. ¿Qué técnica de AI usaba?
3. ¿Qué input recibió?
4. ¿Qué output produjo?
5. ¿Cómo se validó el resultado?
6. ¿Qué evidencia visual o práctica se incluyó?
7. ¿Qué limitaciones tuvo?
8. ¿Dónde podría aplicarse fuera del curso?

---

## Evidencia pendiente

- [ ] Añadir screenshots de notebooks ejecutados.
- [ ] Añadir videos de demos.
- [ ] Añadir outputs de código.
- [ ] Añadir tablas comparativas.
- [ ] Añadir capturas de Moodle.
- [ ] Añadir links a repositorios, notebooks o presentaciones.
- [ ] Eliminar demonstrations sin evidencia antes de entregar.