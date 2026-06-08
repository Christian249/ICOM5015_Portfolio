# Chapter 2 - Agents

## Propósito de esta sección

Esta sección documenta los quizzes y actividades relacionados con `Chapter 2 - Agents`. El propósito fue reforzar la comprensión de los `AI agents`, especialmente cómo perciben su `environment`, cómo toman decisiones y cómo actúan mediante `actuators`.

Este capítulo fue importante porque estableció una base formal para el resto del curso. Antes de estudiar `Search`, `CSP`, `Adversarial Search` or `Logic Agents`, era necesario entender qué es un agente, cómo se evalúa su desempeño y cómo se describe su ambiente de trabajo.

---

## Evidencia

La evidencia de esta sección puede incluir:

- [ ] Screenshot del `Quiz about chapter 2 video 1`.
- [ ] Screenshot o resumen de `Concepts about agents - environments (chapter 2)`.
- [ ] Screenshot o resumen de `Concepts about agents (Summative assessment chapter 2)`.
- [ ] Screenshot o resumen de `PEAS for Agents`, si aplica.
- [ ] Screenshot o resumen de `PEAS of Spot: Boston Dynamics Multipurpose Robot`, si aplica.
- [ ] Notas personales o respuestas corregidas.

---

## Conceptos reforzados

Los quizzes y actividades de `Chapter 2 - Agents` reforzaron los siguientes conceptos:

- `AI agent`
- `Rational agent`
- `Agent function`
- `Agent program`
- `Percept`
- `Percept sequence`
- `Action`
- `Environment`
- `Sensors`
- `Actuators`
- `Performance measure`
- `PEAS descriptions`
- `Task environment`
- `Fully observable` vs. `partially observable`
- `Single-agent` vs. `multi-agent`
- `Deterministic` vs. `stochastic`
- `Episodic` vs. `sequential`
- `Static` vs. `dynamic`
- `Discrete` vs. `continuous`
- `Known` vs. `unknown`

---

## Resumen de aprendizaje

`Chapter 2 - Agents` me ayudó a entender que en Artificial Intelligence no se habla simplemente de programas, sino de agentes que perciben y actúan dentro de un ambiente. Un `AI agent` recibe información mediante `sensors`, procesa esa información y produce `actions` mediante `actuators`.

Uno de los conceptos más importantes fue la idea de `rational agent`. Un agente racional no necesariamente es perfecto ni omnisciente. Lo importante es que seleccione la acción que maximice su `performance measure` esperado según la información disponible. Esto significa que la racionalidad depende del ambiente, de los percepts, de las acciones disponibles y de los objetivos definidos.

También aprendí que la descripción `PEAS` es una herramienta útil para analizar agentes. Al identificar `Performance`, `Environment`, `Actuators` and `Sensors`, se puede entender mejor qué problema realmente está resolviendo el agente y bajo qué condiciones opera.

---

## Ejemplo de análisis PEAS

Un ejemplo útil para aplicar estos conceptos es analizar un robot o sistema autónomo usando `PEAS`.

| PEAS | Ejemplo general |
|---|---|
| `Performance` | Completar tareas correctamente, minimizar errores, ahorrar energía, operar de forma segura. |
| `Environment` | Espacios físicos, personas, obstáculos, objetos, terreno o condiciones cambiantes. |
| `Actuators` | Motores, ruedas, brazos robóticos, mecanismos de movimiento o salida. |
| `Sensors` | Cámaras, micrófonos, sensores de proximidad, GPS, sensores de profundidad. |

Este tipo de análisis me ayudó a ver que el diseño de un agente requiere entender tanto el sistema como el ambiente donde opera.

---

## Reflexión

Este quiz me ayudó a verificar mi comprensión de `Chapter 2 - Agents`. La parte más importante fue entender que un agente se define por la relación entre percepción, acción y desempeño. No basta con decir que un sistema “usa AI”; hay que explicar qué percibe, qué puede hacer, cómo se evalúa y qué tan racional es su comportamiento bajo ciertas condiciones.

También me ayudó a distinguir entre `agent function` and `agent program`. La `agent function` describe de forma abstracta la relación entre una secuencia de percepciones y una acción. El `agent program` es la implementación concreta de esa función en un sistema computacional.

Otra lección importante fue que clasificar el `task environment` no siempre es trivial. Por ejemplo, un ambiente puede ser `partially observable` si el agente no tiene toda la información necesaria, o `stochastic` si las acciones no siempre producen resultados predecibles. Estas clasificaciones afectan qué tipo de agente o algoritmo conviene usar.

---

## Conexión con capítulos posteriores

Los conceptos de `Chapter 2 - Agents` se conectan directamente con los demás temas del curso:

| Tema posterior | Conexión con Chapter 2 |
|---|---|
| `Chapter 3 - Search` | Un agente usa `Search` para decidir secuencias de acciones que lo lleven a una meta. |
| `Chapter 4 - Beyond Classical Search` | Un agente puede usar métodos aproximados cuando el ambiente o el problema son demasiado grandes. |
| `Chapter 5 - Adversarial Search` | Un agente debe considerar las acciones de otros agentes en ambientes competitivos. |
| `Chapter 6 - CSP` | Un agente puede resolver problemas definidos por variables, domains y constraints. |
| `Chapter 7 - Logic Agents` | Un agente puede usar conocimiento lógico para razonar e inferir acciones. |
| `LLMs and Prompt Engineering` | Permite comparar agentes clásicos con sistemas modernos que procesan lenguaje natural. |

---

## Qué debo repasar

Después de este quiz, los temas que debo mantener claros son:

- Qué es un `AI agent`.
- Qué significa que un agente sea racional.
- Cómo se usa una descripción `PEAS`.
- La diferencia entre `agent function` and `agent program`.
- Cómo se clasifica un `task environment`.
- Por qué la observabilidad, incertidumbre y número de agentes afectan el diseño de un sistema de AI.