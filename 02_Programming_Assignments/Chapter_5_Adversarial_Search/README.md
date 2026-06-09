# Chapter 5 - Adversarial Search

## Entrega

Este programming assignment incluye el código final y la evidencia correspondiente al assignment de Chapter 5 - Adversarial Search. El trabajo se enfocó en implementar y demostrar un agente de AI para un juego adversarial, siguiendo la idea de que varios agentes compiten entre sí bajo reglas, información limitada y objetivos estratégicos.

- [Código del assignment](code/)
- [Evidencia del assignment](evidence/)

---

## Explicación breve

El assignment consistió en desarrollar una implementación relacionada con AI adversarial en juegos. El equipo debía escoger un juego como Briscas o Domino, y aplicar una estrategia de AI para tomar decisiones dentro del juego. El objetivo no era solamente construir un juego funcional, sino analizar cómo un agente puede tomar decisiones estratégicas cuando existen oponentes, incertidumbre, información parcial o resultados variables.

Entre los enfoques permitidos estaban:

- Stochastic games
- Partially observable games
- Monte Carlo simulation
- Averaging over clairvoyance
- Deep Neural Networks (DNNs), si se justificaba

En nuestro caso, el trabajo se enfocó en demostrar cómo un agente podía evaluar posibles jugadas y tomar decisiones dentro de un ambiente competitivo. El assignment también requería comparar desempeño, probar contra agentes básicos o heurísticos, analizar resultados y justificar decisiones de diseño.

Los conceptos principales trabajados fueron:

| Concepto | Aplicación en el assignment |
|---|---|
| Adversarial Search | Modelar decisiones donde otros jugadores también toman acciones estratégicas. |
| Utility function | Evaluar qué tan favorable es una jugada o estado del juego. |
| Heuristic agent | Tomar decisiones usando reglas o criterios aproximados. |
| Monte Carlo simulation | Simular posibles futuros para estimar mejores jugadas, si aplica. |
| Partial observability | Reconocer que el agente no siempre conoce toda la información del juego. |
| Testing and evaluation | Medir desempeño contra distintos tipos de agentes o escenarios. |

---

## Reflexión

Este assignment fue uno de los más retantes del curso porque trabajar con juegos adversariales es más complejo que resolver un problema de búsqueda tradicional. En un problema normal de Search, el agente busca llegar a una meta. En un juego, el resultado depende también de las decisiones de otros jugadores. Uno de los retos principales fue manejar la lógica del juego y conectar esa lógica con decisiones de AI. No basta con que el código represente las reglas; también debe permitir que el agente evalúe estados, compare acciones y tome decisiones razonables. También tuvimos errores en el código durante el proceso. Esto fue una parte importante del aprendizaje, porque nos obligó a revisar la arquitectura, depurar la implementación y analizar comportamientos inesperados. Aunque la implementación no fue perfecta desde el inicio, el proceso de debugging ayudó a entender mejor cómo interactúan las reglas del juego, los agentes y la evaluación de desempeño. Otro reto fue la evaluación. Una implementación que corre no necesariamente demuestra que el agente es bueno. Por eso, el assignment enfatizaba probar contra agentes aleatorios, agentes heurísticos o jugadores humanos, además de reportar métricas como win rate, diferencias de puntuación y robustez bajo distintas condiciones. De este assignment aprendí que en Adversarial Search es importante justificar la estrategia usada. Un agente fuerte no se define solo por ganar una partida, sino por desempeñarse consistentemente en diferentes escenarios. También aprendí que los errores del código pueden ser útiles si se analizan correctamente, porque revelan limitaciones del diseño y oportunidades de mejora.

---

## Demo

Durante la demostración, el equipo explicó la arquitectura general, la lógica del código, las decisiones de diseño, los errores encontrados y cómo se analizaron los comportamientos inesperados. La evaluación del demo reconoció que el equipo pudo explicar la arquitectura, colaborar activamente, demostrar debugging/testing compartido y conectar conceptos de AI con decisiones de implementación. Aunque hubo errores en el código, la demo sirvió para demostrar comprensión de los conceptos principales del assignment: juegos adversariales, agentes estratégicos, evaluación de desempeño, análisis de fallos y mejora del diseño.