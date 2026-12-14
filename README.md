# ClaudeTeam: enjambre de agentes

Marketplace de plugins de Claude Code con agentes especialistas (Sonnet, effort high) orquestados desde una sesión Opus.

## Instalación (cada miembro, una vez)
```
/plugin marketplace add euroelettragit/ClaudeTeam
/plugin install sothis-agents@claudeteam
```
Después, abre Claude Code con `/model opus` y pide la tarea normalmente, o usa `/delegar <tarea>`.

Copia `CLAUDE.md` en tus proyectos (o en `~/.claude/CLAUDE.md`) para que Opus siga las reglas de orquestación.

## Modo enjambre por sesiones (nube)
En una sesión de Claude Code en la nube con Opus, ejecuta `/montar-enjambre`: se crean 4 sesiones (Sonnet, effort high), una por agente, colgando de tu sesión orquestadora.

## Estructura
- `plugins/sothis-agents/agents/`: un .md por agente.
- `plugins/sothis-agents/skills/doc-format/`: plantilla de documentación.
- `plugins/sothis-agents/commands/delegar.md`: comando `/delegar`.

## Actualizar
Edita los ficheros, sube `version` en `plugin.json` y haz push. Cada miembro ejecuta `/plugin marketplace update claudeteam`.
