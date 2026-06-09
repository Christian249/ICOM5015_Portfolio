# Sistema de Autobuses Autónomos en el Colegio

## Evidencia

Esta sección documenta mi participación en el foro Sistema de Autobuses Autónomos en el Colegio.

- [Evidencia del foro](evidence/)

---

## Resumen de la contribución

En este foro propuse una posible aplicación de Artificial Intelligence dentro del Recinto Universitario de Mayagüez: un sistema de autobuses autónomos para transportar estudiantes y personal por el campus. La idea principal fue que los autobuses pudieran desplazarse automáticamente por el Colegio mientras un sistema de AI monitorea su ubicación, actualiza rutas y ofrece información en tiempo real mediante una aplicación móvil. Esto permitiría que los usuarios conozcan mejor cuándo llegará el autobús y cuál ruta les conviene más.

También analicé el sistema usando conceptos de Agents y PEAS. Desde esa perspectiva, el sistema tendría:

| Componente | Aplicación en el sistema |
|---|---|
| Performance measure | Maximizar seguridad, eficiencia, puntualidad, comodidad y confiabilidad del transporte. |
| Environment | Carreteras del RUM, paradas, peatones, bicicletas, carros, clima, construcción y eventos especiales. |
| Actuators | Dirección, aceleración, freno, puertas y sistemas de comunicación. |
| Sensors | Cámaras, LiDAR, radar, GPS, sensores de proximidad y sensores de velocidad. |

Además, expliqué que el ambiente sería partially observable, porque el autobús no siempre podría detectar perfectamente todos los objetos o situaciones. También sería dynamic, porque las condiciones del campus cambian constantemente, y sequential, porque cada decisión afecta estados futuros como tiempos de llegada, rutas y seguridad.

---

## Reflexión

Este foro profundizó mi comprensión de AI porque me obligó a aplicar conceptos de rational agents a un problema real del campus. No se trató solo de imaginar una tecnología moderna, sino de analizar cómo un agente inteligente percibe, decide y actúa dentro de un ambiente complejo. La actividad me ayudó a entender mejor la importancia de PEAS. Al definir la performance measure, el environment, los actuators y los sensors, pude ver que diseñar un sistema de AI requiere mucha precisión. Si la medida de desempeño está mal definida, el sistema podría optimizar velocidad pero sacrificar seguridad o comodidad. También aprendí que los ambientes reales rara vez son simples. Un sistema de autobuses autónomos tendría que operar bajo incertidumbre, con información incompleta, cambios constantes y múltiples actores como peatones, carros y estudiantes. Esto conecta con temas del curso como partially observable environments, dynamic environments, toma de decisiones, planificación y validación.

---

## Aprendizaje relacionado con AI

Esta actividad reforzó que Artificial Intelligence puede aplicarse a problemas reales de movilidad, pero también mostró que la autonomía requiere responsabilidad. Un agente físico como un autobús autónomo necesita sensores confiables, decisiones seguras, supervisión humana y evaluación continua.También me ayudó a conectar AI agents con sistemas híbridos, donde pueden existir agentes físicos en los autobuses y agentes de software en el backend de la aplicación para optimizar rutas, actualizar tiempos estimados y mejorar el servicio.