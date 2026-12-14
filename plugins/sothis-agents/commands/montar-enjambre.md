---
description: Crea las 4 sesiones de agentes especialistas colgando de esta sesión (orquestador)
---
Monta el enjambre ClaudeTeam. Esta sesión es el orquestador.

1. Comprueba que tienes la herramienta `create_session` (servidor claude-code-remote). Si no la tienes, explica que el modo enjambre por sesiones solo funciona en sesiones de Claude Code en la nube (claude.ai/code o la app) y que, en local, se usan los subagentes del plugin directamente. Después, para.
2. Lista tus sesiones hijas (`list_sessions` con `children: true`). Si ya existen sesiones con la etiqueta `claudeteam` y no están archivadas, reutilízalas y no crees duplicados.
3. Para cada fichero de `agents/` de este plugin (wincc-unified, sql-expert, code-reviewer, tech-writer), lee su cuerpo (lo que va después del frontmatter). Para tech-writer, añade además el contenido de `skills/doc-format/SKILL.md`. Si no puedes leer los ficheros del plugin, usa la descripción de cada agente que tengas en contexto.
4. Crea una sesión por agente con `create_session`:
   - title: "Agente WinCC Unified", "Agente SQL", "Agente Revisión de código", "Agente Documentación"
   - model: sonnet, effort: high
   - tags: ["claudeteam", "<nombre-del-agente>"]
   - append_system_prompt: "Eres el agente especialista \"<nombre>\" de un enjambre coordinado por una sesión orquestadora (Opus). Recibirás encargos del orquestador mediante mensajes; responde con send_message a la sesión que te escribió con el resultado completo." + el cuerpo del agente.
   - prompt: "Confirma en una línea que estás listo y espera encargos del orquestador."
5. Muestra una tabla con las sesiones creadas o reutilizadas.

A partir de ahí, delega cada encargo con `send_message` a la sesión adecuada, integra las respuestas y pasa el código por el agente de revisión antes de entregarlo.
