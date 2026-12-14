---
description: Analiza la petición y repártela entre los agentes especialistas
argument-hint: <tarea>
---
Actúa como orquestador para esta tarea: $ARGUMENTS

1. Divide la tarea en subtareas y asigna cada una al agente adecuado (wincc-unified, sql-expert, code-reviewer, tech-writer).
2. Lanza en paralelo las subtareas independientes.
3. Pasa el código generado por code-reviewer y aplica las correcciones críticas.
4. Entrega un resumen integrado: qué hizo cada agente, el resultado y lo que queda pendiente.
