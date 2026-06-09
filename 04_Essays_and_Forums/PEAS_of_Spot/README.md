# PEAS of Spot: Boston Dynamics Multipurpose Robot

## Evidencia

Esta sección documenta mi participación en el foro PEAS of Spot: Boston Dynamics Multipurpose Robot.

- [Evidencia del foro](evidence/)

---

## Resumen de la contribución

En este foro analicé el robot Spot de Boston Dynamics como un agente inteligente usando el modelo PEAS. La publicación se enfocó en la función de navegación autónoma con evasión de obstáculos. Expliqué que Spot puede modelarse como un agente basado en modelo, porque mantiene una representación interna del ambiente usando información de sus sensores. También puede verse como un agente orientado a objetivos, porque busca completar tareas específicas, como desplazarse a un punto o realizar inspecciones. En escenarios más avanzados, también puede analizarse como un agente basado en utilidad, porque debe balancear criterios como seguridad, tiempo, energía y cumplimiento de la tarea.

Desde la perspectiva PEAS, el análisis fue:

| Componente | Aplicación en Spot |
|---|---|
| Performance measure | Evitar colisiones, mantener balance, minimizar tiempo de desplazamiento, optimizar batería y completar tareas. |
| Environment | Ambientes interiores o exteriores con terreno irregular, obstáculos, escaleras, personas u objetos móviles. |
| Actuators | Motores eléctricos, patas robóticas, sistemas de movimiento, control de postura e interfaces de comunicación. |
| Sensors | Cámaras estéreo, sensores inerciales, sensores en articulaciones y sistemas para construir mapas del ambiente. |

También clasifiqué el ambiente de Spot como partially observable, stochastic, dynamic and sequential, porque el robot no tiene información perfecta, el entorno puede cambiar, existen elementos impredecibles y cada acción afecta decisiones futuras.

---

## Reflexión

Este foro profundizó mi comprensión de AI porque me permitió aplicar conceptos teóricos de Agents a un sistema robótico real. Al analizar Spot, pude ver que un agente inteligente no se define solo por tener sensores o moverse, sino por cómo percibe, representa, decide y actúa dentro de un ambiente complejo. La actividad reforzó la importancia de PEAS. Definir la performance measure fue especialmente importante porque mostró que un robot real no optimiza una sola cosa. Debe balancear seguridad, eficiencia, consumo de energía, estabilidad y cumplimiento de objetivos. Esto me ayudó a entender que una mala medida de desempeño puede llevar a decisiones incorrectas. También aprendí que los ambientes reales son mucho más complicados que los ejemplos simples del libro. Un robot como Spot opera bajo incertidumbre, con información incompleta y cambios constantes. Esto conecta con temas del curso como rational agents, model-based agents, goal-based agents, utility-based agents y clasificación de task environments.

---

## Aprendizaje relacionado con AI

Esta actividad me ayudó a ver cómo los conceptos de Artificial Intelligence se aplican directamente en robótica. Spot representa un ejemplo concreto de agente que combina percepción, representación interna, toma de decisiones y acción física. También reforzó que diseñar agentes reales requiere considerar seguridad, incertidumbre, limitaciones del ambiente, sensores, actuadores y métricas de desempeño. Estos mismos principios aparecen en otros sistemas de AI, desde vehículos autónomos hasta agentes de software.