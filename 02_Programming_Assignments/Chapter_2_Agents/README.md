# Chapter 2 - Agents

## Entrega

Este programming assignment incluye el código final y la evidencia correspondiente al assignment de Chapter 2 - Agents. El trabajo se enfocó en implementar un simulador de ambiente con medición de desempeño para el vacuum-cleaner world, basado en los ejercicios 2.11 y 2.14.

- [Código del assignment](code/)
- [Evidencia del assignment](evidence/)

---

## Explicación breve

El assignment requería implementar un simulador modular para el vacuum-cleaner world. El simulador debía separar claramente el agent program, el estado y dinámica del environment, y el evaluador de desempeño.

El ambiente se representó usando PEAS:

| Componente PEAS | Descripción |
|---|---|
| Performance Measure | Evalúa al agente según su capacidad de limpiar y el costo de sus acciones. |
| Environment | Mundo de aspiradora con ubicaciones, suciedad, límites y posibles extensiones. |
| Actuators | Acciones disponibles como Left, Right, Up, Down, Suck y NoOp. |
| Sensors | Percepciones como la ubicación del agente y si la celda actual está sucia. |

La implementación comparó distintos programas de agente, incluyendo un simple reflex agent, un randomized agent y un reflex agent with state. El propósito fue observar cómo diferentes diseños de agentes se comportan bajo distintas condiciones del ambiente.

---

## Reflexión

Este assignment me ayudó a entender que un AI agent no es solamente un programa que produce respuestas o acciones. Un agente debe evaluarse según cómo percibe su environment, qué acciones puede tomar y cómo se mide su éxito mediante una performance measure. Uno de los retos principales fue separar el ambiente del agente. El agente no debía modificar directamente el estado del ambiente; debía recibir percepts y devolver actions. Esto me ayudó a entender por qué el diseño modular es importante en Artificial Intelligence. Otro reto fue comparar los agentes de forma justa. Un randomized agent puede explorar mejor que un agente reflexivo simple en algunos ambientes, pero también puede desperdiciar acciones y tener un desempeño bajo. Un reflex agent with state puede desempeñarse mejor porque recuerda información del ambiente y evita repetir ciertos errores. De este assignment aprendí que el comportamiento racional depende de la performance measure, de la información disponible y de la estructura del ambiente. También aprendí que PEAS es útil porque obliga a definir el problema claramente antes de implementar el agente.