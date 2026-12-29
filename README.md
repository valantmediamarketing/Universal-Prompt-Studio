# Universal Prompt Studio

**[Install in Codex, Claude, ChatGPT, Gemini, Copilot or Cursor](INSTALLATION.md)** · Includes chat-based setup for other assistants.

An installable agent skill for creating, improving and testing AI prompts. The skill runs inside a compatible agent using its available tools. It has no independent server or API key.

## Install in Codex

Clone this repository, then copy the entire `skills/prompt-generator` folder into your project's `.agents/skills/` directory or your personal `~/.agents/skills/` directory. Start a new Codex session if it does not appear immediately.

For example, from the cloned repository in PowerShell, to install in the current project directory:

```powershell
New-Item -ItemType Directory -Force .agents/skills
Copy-Item -Recurse skills/prompt-generator .agents/skills/
```

For another project, replace the destination with that project's skills directory. Check for an existing skill before copying.

## Use

Ask “Use $prompt-generator to create a reusable prompt for a bakery's monthly content plan.” Natural requests to create, improve or test prompts can also activate the skill.

Choose quick, detailed, reusable, improve or test mode. Detailed is the default. Supply your audience, target tool, constraints and source material when relevant.

## Other assistants

For an assistant without skill support, copy [MASTER-PROMPT.md](MASTER-PROMPT.md) into a chat and describe your goal. Other agent products may support skill folders with their own installation paths. Consult their documentation.

## Files

- [Skill entrypoint](skills/prompt-generator/SKILL.md)
- [Mode guidance](skills/prompt-generator/references/modes.md)
- [Portable master prompt](MASTER-PROMPT.md)
- [Editable template](TEMPLATE.md)
- [Examples](examples/)
- [Manual acceptance tests](EVALUATION.md)

## Limits

Research and file access depend on the host agent. Testing in the evaluation guide is manual. Review generated prompts and any assumptions before using them.
