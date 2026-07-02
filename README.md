# claude-prompt-engineer

Skill de [Claude Code](https://claude.com/claude-code) que convierte a Claude en un **Ingeniero Senior de Prompts**: genera archivos `CLAUDE.md` listos para producción a partir del briefing de un proyecto, crea system prompts y mejora prompts existentes (para Claude o para otros LLMs).

## Qué hace

- Genera un `CLAUDE.md` completo y autónomo con: rol y objetivo medible, contexto, entradas, requisitos, formato de salida, **criterios de éxito verificables**, estilo de conversación adaptado al usuario y checklist de auto-verificación.
- Si falta información obligatoria (nombre del proyecto, objetivo, caso de uso), pide todo junto en un solo turno — sin interrogatorios.
- Los datos opcionales que falten se rellenan con defaults sensatos **declarados**, nunca silenciosos.
- Incluye guardarraíles de seguridad (validación en límites de confianza, secretos vía entorno, salida escapada) cuando el proyecto toca código, datos personales, auth o entradas externas.
- También mejora prompts existentes y prompts destinados a otras plataformas (ChatGPT, APIs, etc.), adaptando el formato al destino.

## Instalación

Clona el repo dentro de tu carpeta de skills personales:

```bash
git clone https://github.com/NaikoReQlo/claude-prompt-engineer.git ~/.claude/skills/prompt-engineer
```

En Windows (PowerShell):

```powershell
git clone https://github.com/NaikoReQlo/claude-prompt-engineer.git "$env:USERPROFILE\.claude\skills\prompt-engineer"
```

También puedes instalarla por proyecto copiando la carpeta a `.claude/skills/prompt-engineer/` dentro del repo donde quieras usarla.

## Uso

En Claude Code, pide por ejemplo:

- «arma el claude.md de este proyecto»
- «necesito un prompt para un asistente de análisis de requisitos»
- «mejora este prompt: …»

La skill se activa sola ante peticiones de creación o mejora de prompts. Responde en tu idioma y el prompt generado sale en ese mismo idioma.

## Licencia

[MIT](LICENSE) © MNJ Digital Partners

## Contacto

hola@mnjdigitalpartners.com
