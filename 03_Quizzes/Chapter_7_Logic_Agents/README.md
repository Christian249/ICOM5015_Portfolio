# Chapter 7 - Logic Agents

## Propósito de esta sección

Esta sección documenta los quizzes y actividades relacionados con `Chapter 7 - Logic Agents`. El propósito de estos quizzes fue reforzar cómo un agente puede representar conocimiento y usar inferencia lógica para tomar decisiones.

Este capítulo fue importante porque mostró que Artificial Intelligence no se limita a búsqueda o predicción. También incluye sistemas capaces de razonar a partir de conocimiento explícito. Los `Logic Agents` usan una `knowledge base` para almacenar hechos y reglas, y luego aplican mecanismos de `inference` para derivar nuevas conclusiones.

---

## Evidencia

La evidencia de esta sección puede incluir:

- [ ] Screenshot de `Syntax and Semantics questions`.
- [ ] Screenshot o resumen de `Resolution, FC and BC`.
- [ ] Screenshot de quiz, score o preguntas corregidas.
- [ ] Notas personales sobre `propositional logic`.
- [ ] Notas personales sobre `entailment`, `inference`, `soundness` and `completeness`.
- [ ] Ejemplos corregidos de `forward chaining` o `backward chaining`.

---

## Conceptos reforzados

Los quizzes y actividades de `Chapter 7 - Logic Agents` reforzaron los siguientes conceptos:

- `Logic Agents`
- `Knowledge base`
- `Knowledge representation`
- `Propositional logic`
- `Sentence`
- `Atomic proposition`
- `Literal`
- `Model`
- `Truth value`
- `Syntax`
- `Semantics`
- `Entailment`
- `Inference`
- `Inference algorithm`
- `Soundness`
- `Completeness`
- `Conjunctive Normal Form (CNF)`
- `Resolution`
- `Horn clauses`
- `Definite clauses`
- `Forward chaining`
- `Backward chaining`
- `Proof`
- `Theorem proving`
- `Model checking`

---

## Resumen de aprendizaje

`Chapter 7 - Logic Agents` me ayudó a entender cómo un agente puede usar conocimiento formal para razonar. En vez de depender solamente de búsqueda o heurísticas, un `Logic Agent` puede almacenar información en una `knowledge base` y usar reglas de inferencia para derivar nuevas conclusiones.

Los quizzes reforzaron la diferencia entre `syntax` and `semantics`. La `syntax` indica cómo se escriben correctamente las oraciones lógicas. La `semantics` indica qué significan esas oraciones y bajo qué modelos son verdaderas o falsas.

También aprendí que `entailment` e `inference` no son exactamente lo mismo. `Entailment` es una relación semántica: una conclusión se sigue necesariamente de una base de conocimiento si es verdadera en todos los modelos donde la base de conocimiento es verdadera. `Inference` es el proceso mecánico o algorítmico que intenta derivar esa conclusión.

---

## Knowledge base and inference

Un `Logic Agent` usa una `knowledge base (KB)` para almacenar hechos y reglas sobre el mundo. Luego puede hacer inferencias a partir de esa información.

La idea general es:

1. El agente recibe `percepts`.
2. Actualiza su `knowledge base`.
3. Usa `inference` para derivar nueva información.
4. Decide qué acción tomar según lo que sabe.

Esta estructura permite que el agente tome decisiones basadas en conocimiento explícito, no solamente en patrones o respuestas generadas.

---

## Syntax vs. semantics

Una de las distinciones más importantes del capítulo fue:

| Concepto | Significado |
|---|---|
| `Syntax` | Reglas para construir oraciones válidas en lógica. |
| `Semantics` | Significado de las oraciones y condiciones bajo las cuales son verdaderas. |

Esta diferencia es importante porque una oración puede estar bien escrita sintácticamente, pero aun así hay que analizar qué significa y si es verdadera en un modelo determinado.

---

## Entailment and inference

Otra parte central fue distinguir entre `entailment` and `inference`.

| Concepto | Descripción |
|---|---|
| `Entailment` | Relación lógica donde una conclusión se sigue necesariamente de una `knowledge base`. |
| `Inference` | Procedimiento usado para derivar conclusiones desde una `knowledge base`. |

En términos simples, `entailment` habla de verdad lógica, mientras que `inference` habla del proceso usado para llegar a una conclusión.

---

## Soundness and completeness

Los quizzes también reforzaron dos propiedades importantes de los algoritmos de inferencia:

- `Soundness`: si el algoritmo deriva una conclusión, entonces esa conclusión realmente está implicada por la `knowledge base`.
- `Completeness`: si una conclusión está implicada por la `knowledge base`, entonces el algoritmo puede derivarla.

Estas propiedades son importantes porque permiten evaluar si un sistema de razonamiento lógico es confiable.

---

## Resolution

`Resolution` es una regla de inferencia usada para probar conclusiones en lógica proposicional. Normalmente trabaja con oraciones convertidas a `Conjunctive Normal Form (CNF)`.

La idea general es demostrar que una conclusión se sigue de la `knowledge base` buscando una contradicción cuando se añade la negación de la conclusión.

Este método es importante porque conecta lógica con prueba automática de teoremas.

---

## Forward chaining

`Forward chaining` es un método de inferencia que comienza con hechos conocidos y aplica reglas para derivar nuevos hechos.

La idea general es:

1. Empezar con hechos en la `knowledge base`.
2. Buscar reglas cuyas premisas estén satisfechas.
3. Añadir la conclusión de esas reglas a la `knowledge base`.
4. Repetir hasta derivar la meta o hasta no poder derivar nada nuevo.

Este método trabaja bien con `Horn clauses` o `definite clauses`.

---

## Backward chaining

`Backward chaining` trabaja en dirección contraria. Comienza con una meta y trata de probarla reduciéndola a sub-metas.

La idea general es:

1. Empezar con la conclusión que se quiere probar.
2. Buscar reglas que puedan producir esa conclusión.
3. Convertir las premisas de esas reglas en sub-metas.
4. Probar recursivamente las sub-metas.
5. La meta queda probada si todas las sub-metas necesarias se prueban.

Este método es útil cuando se tiene una pregunta específica y no se quiere derivar todo lo posible desde la `knowledge base`.

---

## Reflexión

Este quiz me ayudó a verificar mi comprensión de `Chapter 7 - Logic Agents`. La parte más importante fue entender que la lógica permite representar conocimiento de manera explícita y razonar con reglas claras. Esto contrasta con enfoques más estadísticos o generativos, donde el sistema puede producir respuestas sin una garantía directa de validez lógica.

También aprendí que un sistema de AI confiable necesita distinguir entre generar una respuesta y justificarla. Los `Logic Agents` ayudan en esa dirección porque trabajan con una `knowledge base`, reglas formales e inferencia verificable.

Una dificultad importante fue distinguir entre conceptos parecidos, como `entailment` and `inference`, o `soundness` and `completeness`. Sin embargo, los quizzes ayudaron a reforzar que estas diferencias son esenciales para evaluar la confiabilidad de un sistema lógico.

---

## Conexión con otros temas del curso

Los conceptos de `Chapter 7 - Logic Agents` se conectan con otros temas del curso:

| Tema | Conexión con Logic Agents |
|---|---|
| `Chapter 2 - Agents` | Un agente puede usar lógica para actualizar su conocimiento y decidir acciones. |
| `Chapter 3 - Search` | La inferencia puede verse como búsqueda dentro de un espacio de pruebas o conclusiones. |
| `Chapter 6 - CSP` | Ambos trabajan con restricciones, consistencia y representación formal. |
| `LLMs and Hybrid systems` | Los LLMs pueden generar lenguaje, pero la lógica aporta validación, estructura y trazabilidad. |
| `Ethical Impact Analysis` | Sistemas con inferencia explícita pueden ser más explicables y auditables. |

---

## Qué debo repasar

Después de este quiz, los temas que debo mantener claros son:

- Qué es un `Logic Agent`.
- Qué es una `knowledge base`.
- Diferencia entre `syntax` and `semantics`.
- Diferencia entre `entailment` and `inference`.
- Qué significan `soundness` and `completeness`.
- Cómo funciona `resolution`.
- Para qué se usa `Conjunctive Normal Form (CNF)`.
- Qué son `Horn clauses` and `definite clauses`.
- Cómo funciona `forward chaining`.
- Cómo funciona `backward chaining`.