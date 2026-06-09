# Exams

## Propósito de esta sección

Esta sección documenta mis reflexiones sobre el `Midterm Exam` y el `Final Exam` del curso ICOM5015/CIIC5015 Artificial Intelligence. El propósito no es solamente mencionar una calificación, sino analizar qué conceptos logré entender, qué temas me retaron más y cómo los exámenes cambiaron mi comprensión de Artificial Intelligence.

Los exámenes fueron importantes porque me obligaron a conectar conceptos que a veces se estudian por separado: `LLMs`, `Hybrid systems`, `rational agents`, `Search`, razonamiento formal, validación y limitaciones de los sistemas de AI.

---

## Midterm Exam

### Temas evaluados

El Midterm Exam evaluó mi comprensión conceptual y analítica de los temas trabajados durante la primera parte del curso. Aunque una parte importante del examen estuvo relacionada con Large Language Models (LLMs) and Hybrid systems, también se conectó con fundamentos clásicos de Artificial Intelligence.

Entre los temas más importantes estuvieron:

- Chapter 1 - Introduction
- Definiciones iniciales de Artificial Intelligence
- Enfoques para entender AI: pensar humanamente, actuar humanamente, pensar racionalmente y actuar racionalmente
- Rational agents
- PEAS: Performance, Environment, Actuators and Sensors
- Agent function and agent program
- Task environments
- Large Language Models (LLMs)
- Generative AI
- Hybrid systems
- Fundamentos de Search and reasoning
- Limitaciones de los sistemas basados únicamente en lenguaje
- Importancia de validación, estructura y razonamiento formal
- Uso responsable de herramientas de AI

### Resumen de desempeño

En el Midterm Exam, me sentí más cómodo con los temas relacionados con LLMs, Generative AI y el uso práctico de herramientas modernas de AI. Estos temas fueron más familiares porque se conectan con herramientas que se usan actualmente para estudiar, programar, redactar y resolver problemas.

También pude entender mejor los conceptos de rational agents y PEAS, especialmente porque estos temas ayudan a describir un sistema inteligente de forma organizada. Aprendí que un agente no se define solamente por lo que produce, sino por su relación con el environment, sus sensors, sus actuators y su performance measure.

El examen también me hizo notar que entender cómo usar una herramienta de AI no es lo mismo que entender cómo se diseña, se evalúa o se valida un sistema inteligente. La parte más retante fue conectar los LLMs con métodos más estructurados de AI, especialmente cuando el examen pedía analizar limitaciones, justificar decisiones o explicar por qué un Hybrid system puede ser más confiable que un modelo generativo usado de forma aislada.

### Reflexión

El Midterm Exam me ayudó a entender que Artificial Intelligence no debe evaluarse solamente por su capacidad de producir respuestas convincentes. Un sistema puede generar texto fluido y aun así cometer errores, inventar información o no seguir un razonamiento verificable. Esta diferencia fue importante porque me obligó a pensar en AI desde una perspectiva más crítica.

Uno de los aprendizajes principales fue reconocer que los LLMs son herramientas poderosas para lenguaje natural, explicación, asistencia y generación de ideas, pero tienen limitaciones cuando se necesita precisión formal, trazabilidad, validación o razonamiento paso a paso. Por eso, los Hybrid systems son importantes: combinan la flexibilidad de los LLMs con métodos estructurados como Search, reglas, verificación externa, lógica o validadores especializados.

El examen también reforzó la importancia de los fundamentos de AI clásica. En Chapter 1 - Introduction, aprendí que existen varias formas de definir AI, incluyendo sistemas que actúan como humanos, piensan como humanos, piensan racionalmente o actúan racionalmente. Esta distinción me ayudó a entender que no todo sistema que parece inteligente necesariamente razona de manera confiable.

En Chapter 2 - Agents, entendí que un sistema de AI puede analizarse como un agente que percibe y actúa dentro de un ambiente. La estructura PEAS fue útil porque obliga a definir con claridad qué se quiere optimizar, dónde opera el agente, cómo recibe información y cómo ejecuta acciones. Esto conecta directamente con la idea de diseñar sistemas responsables: si el performance measure está mal definido, el agente puede optimizar algo incorrecto.

También relacioné el examen con la actividad Python fast or slow?, porque me hizo pensar que la eficiencia de un sistema de AI no depende solamente de la herramienta o lenguaje usado. Depende de la formulación del problema, la estructura del algoritmo, los datos, las librerías y la validación. Esta idea se conecta con Search, porque un mal diseño puede hacer que un problema sea mucho más costoso de resolver.

Después del examen, entendí mejor que un buen sistema de AI no solo debe producir una respuesta, sino también justificarla, validarla y operar dentro de límites claros. Esta idea cambió mi forma de ver AI porque me movió de una visión centrada en herramientas modernas hacia una visión más completa basada en agentes, razonamiento, estructura, eficiencia, pensamiento crítico y responsabilidad.

---

## Final Exam

### Temas cubiertos

El `Final Exam` cubre `Chapters 1–7` y las lecciones sobre `LLMs`. Esto incluye los temas principales del semestre:

- `Chapter 1 - Introduction`
- `Chapter 2 - Agents`
- `Introduction to Large Language Models (LLMs)`
- `Chapter 3 - Solving Problems by Search`
- `Chapter 4 - Beyond Classical Search`
- `Chapter 5 - Adversarial Search`
- `Chapter 6 - Constraint Satisfaction Problems (CSP)`
- `Chapter 7 - Logic Agents`
- Ethical and responsible use of AI tools


### Reflexión

Después de tomar el Final Exam, entendí mejor cómo se conectan los temas principales del curso. El examen no se trató solo de memorizar definiciones, sino de aplicar conceptos como rational agents, PEAS, Search, heurísticas, CSP, Adversarial Search, Logic Agents, LLMs and Hybrid systems. Uno de los aprendizajes más importantes fue reconocer que un agente inteligente debe analizarse según su environment, sensors, actuators and performance measure. También reforcé la importancia de formular bien los problemas antes de resolverlos, especialmente en Search, donde hay que definir initial state, actions, goal test, path cost and state space. El examen también me ayudó a repasar la diferencia entre Tree Search and Graph Search, y a entender mejor algoritmos como BFS, DFS, Uniform Cost Search and A*. En particular, reforcé que en A* Search se usa f(n)=g(n)+h(n), y que una heurística debe analizarse en términos de admissibility and consistency. Otra parte importante fue CSP, donde los problemas se representan con variables, domains and constraints. Conceptos como MRV, Degree Heuristic, Least-Constraining Value, Forward Checking and Backtracking me ayudaron a ver cómo se pueden resolver problemas bajo restricciones de forma más eficiente.

También conecté temas clásicos con aplicaciones modernas de LLMs. Aprendí que una respuesta paso a paso de un modelo no significa necesariamente que esté usando BFS, A* o inferencia lógica. Además, conceptos como hallucination, lack of grounding and verification me recordaron que los LLMs necesitan validación. En general, el Final Exam me ayudó a ver Artificial Intelligence como una disciplina que combina representación, búsqueda, razonamiento, restricciones, estrategia y responsabilidad. Mis áreas más fuertes son LLMs, PEAS, fundamentos de Search and CSP. Las áreas que todavía debo reforzar son Logic Agents, resolution, admissibility and consistency.
---

## Reflexión general sobre los exámenes

Los exámenes de este curso me ayudaron a medir mi comprensión más allá de memorizar definiciones. En Artificial Intelligence, muchos conceptos requieren análisis: no basta con saber qué es un algoritmo, también hay que saber cuándo aplica, qué supuestos tiene, qué limitaciones presenta y cómo se valida su resultado.

El `Midterm Exam` fue especialmente importante porque conectó los temas actuales de `LLMs` con preguntas más profundas sobre razonamiento, inteligencia y confiabilidad. El `Final Exam`, por su parte, representa una oportunidad para integrar todos los temas del curso: agentes, búsqueda, heurísticas, juegos, restricciones, lógica, LLMs y ética.

En conjunto, ambos exámenes me ayudaron a ver AI como una disciplina que combina implementación, razonamiento formal, evaluación crítica y responsabilidad profesional.