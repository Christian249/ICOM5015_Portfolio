# Chapter 2 - Agents

## Descripción del assignment

Este assignment trabajó los conceptos fundamentales de `Agents` en Artificial Intelligence. El objetivo principal fue entender cómo se describe un sistema inteligente desde la perspectiva de un `rational agent`, es decir, una entidad que percibe su `environment` mediante `sensors` y actúa sobre ese ambiente usando `actuators`.

En este capítulo, el enfoque no fue solamente programar una solución, sino aprender a representar formalmente un agente. Para eso se utilizaron conceptos como `PEAS descriptions`, `performance measure`, `environment`, `actuators`, `sensors`, `percepts`, `actions` and `agent function`.

Este assignment fue importante porque estableció la base para los capítulos posteriores. Antes de aplicar `Search`, `CSP`, `Adversarial Search` o `Logic Agents`, primero hay que entender qué es un agente, qué información recibe, qué acciones puede tomar y cómo se evalúa si su comportamiento es racional.

---

## AI concepts used

Los conceptos principales de Artificial Intelligence utilizados en este assignment fueron:

- `AI agent`
- `Rational agent`
- `PEAS descriptions`
- `Performance measure`
- `Environment`
- `Actuators`
- `Sensors`
- `Percepts`
- `Actions`
- `Agent function`
- `Agent program`
- `Task environment`
- `Fully observable` vs. `partially observable`
- `Deterministic` vs. `stochastic`
- `Episodic` vs. `sequential`
- `Static` vs. `dynamic`
- `Discrete` vs. `continuous`
- `Single-agent` vs. `multi-agent`

---

## Representación del problema

El problema se representó identificando los componentes principales de un agente inteligente. En vez de comenzar directamente con código, primero se analizó el sistema desde la perspectiva de `PEAS`.

La estructura usada fue:

| Componente | Descripción |
|---|---|
| `Performance measure` | Define cómo se evalúa el éxito del agente. |
| `Environment` | Describe el mundo o contexto donde opera el agente. |
| `Actuators` | Son los mecanismos que permiten al agente actuar. |
| `Sensors` | Son los mecanismos que permiten al agente percibir información. |

Esta representación ayuda a evitar una visión superficial de AI. Un agente no es simplemente un programa que responde inputs; es un sistema que toma decisiones dentro de un ambiente, con objetivos, limitaciones y mecanismos de percepción/acción.

---

## Approach / metodología

La metodología del assignment consistió en analizar uno o más agentes usando una descripción `PEAS` y clasificar su `task environment`.

El proceso general fue:

1. Identificar el agente que se iba a analizar.
2. Definir su `performance measure`.
3. Describir el `environment` donde opera.
4. Identificar sus `actuators`.
5. Identificar sus `sensors`.
6. Analizar el tipo de ambiente:
   - `Fully observable` o `partially observable`
   - `Deterministic` o `stochastic`
   - `Episodic` o `sequential`
   - `Static` o `dynamic`
   - `Discrete` o `continuous`
   - `Single-agent` o `multi-agent`
7. Explicar por qué esas clasificaciones aplican.
8. Conectar el análisis con la idea de `rational agents`.

Si el assignment incluyó programación, el código debe colocarse en la carpeta `code/`. Si incluyó reporte, tablas, capturas o presentación, esa evidencia debe colocarse en `evidence/`.

---

## Ejemplo de análisis PEAS

Un ejemplo trabajado durante el curso fue analizar agentes como robots, vehículos autónomos o sistemas inteligentes similares. Por ejemplo, para un robot multipropósito como `Spot: Boston Dynamics Multipurpose Robot`, se puede pensar en:

| PEAS | Ejemplo |
|---|---|
| `Performance measure` | Completar tareas de inspección, evitar obstáculos, operar de forma segura, minimizar errores y consumo de energía. |
| `Environment` | Espacios interiores/exteriores, terreno irregular, objetos, personas, escaleras, zonas industriales o de rescate. |
| `Actuators` | Piernas robóticas, motores, brazos o mecanismos adicionales, sistema de navegación. |
| `Sensors` | Cámaras, sensores de profundidad, IMU, sensores de proximidad, sistemas de localización. |

Este tipo de análisis muestra que un agente inteligente debe evaluarse considerando tanto su objetivo como las condiciones reales donde actúa.

---

## Evidencia incluida

La evidencia de este assignment debe colocarse en las carpetas correspondientes:

- `code/`: notebooks, scripts o archivos fuente, si el assignment incluyó implementación.
- `evidence/`: screenshots, outputs, tablas, reportes, imágenes o enlaces a video demo.

Evidencia sugerida:

- [ ] Reporte o documento del `Programming homework assignment Chapter 2 - Agents`.
- [ ] Video o enlace del `Programming homework assignment Chapter 2 - Agents - Video`.
- [ ] Tabla `PEAS` usada en el assignment.
- [ ] Screenshot de Moodle mostrando entrega completada.
- [ ] Explicación del agente analizado.
- [ ] Código, si aplica.

---

## Challenges

Uno de los retos principales de este assignment fue aprender a pensar en AI desde la perspectiva de agentes y no solamente como software tradicional. Al principio, puede parecer suficiente decir qué hace un programa, pero en AI hay que definir con más precisión qué percibe el agente, qué acciones puede tomar, qué objetivo intenta maximizar y en qué tipo de ambiente opera.

Otro reto fue clasificar correctamente el `task environment`. Algunas clasificaciones pueden parecer simples, pero requieren análisis. Por ejemplo, un ambiente puede ser `partially observable` si el agente no tiene acceso completo a toda la información relevante. También puede ser `stochastic` si las acciones no siempre producen el mismo resultado.

Este assignment ayudó a desarrollar una forma más formal de describir problemas de AI antes de intentar resolverlos.

---

## What I learned

Este assignment me ayudó a entender que un `AI agent` no se define solamente por el algoritmo que usa, sino por la relación entre percepción, acción, ambiente y medida de desempeño. La descripción `PEAS` me pareció útil porque obliga a pensar con claridad antes de programar o evaluar un sistema inteligente.

También aprendí que la racionalidad en AI no significa que el agente sea perfecto. Un `rational agent` toma la mejor decisión posible según la información disponible, sus objetivos y las limitaciones del ambiente. Esto es importante porque muchos sistemas reales no tienen información completa ni recursos computacionales ilimitados.

Además, este assignment me dio una base para entender los temas siguientes del curso. `Search`, `CSP`, `Adversarial Search` and `Logic Agents` pueden verse como herramientas que ayudan a un agente a decidir mejor en diferentes tipos de problemas.

---

## Mejoras futuras

Si tuviera más tiempo, mejoraría esta parte del assignment de las siguientes maneras:

- Añadir más ejemplos comparando diferentes tipos de `AI agents`.
- Incluir una tabla más detallada de clasificación del `task environment`.
- Explicar con más profundidad la diferencia entre `agent function` and `agent program`.
- Conectar el análisis `PEAS` con un caso real de AI, como vehículos autónomos, robots de inspección o asistentes inteligentes.
- Añadir diagramas visuales del flujo `percepts → agent → actions`.
- Incluir evidencia más clara del proceso de razonamiento usado para clasificar el ambiente.

Estas mejoras harían que la sección fuera más completa y más útil como evidencia profesional dentro del portfolio.