# Installation guide

Clone or download this repository first. The skill lives in `skills/prompt-generator`. Keep the whole folder together so its mode guidance remains available.

## Coding agents

Copy the folder into the target project's skill directory. For all projects, use the corresponding home directory path where supported.

| Assistant | Project directory | Personal directory |
|---|---|---|
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| GitHub Copilot CLI | `.github/skills/` | `~/.copilot/skills/` |
| Gemini CLI | `.gemini/skills/` | `~/.gemini/skills/` |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` |

Example for Codex, run from the downloaded repository in PowerShell, replacing the destination with your project path.

```powershell
$destination = "C:\\path\\to\\your-project\\.agents\\skills"
New-Item -ItemType Directory -Force $destination
Copy-Item -Recurse skills/prompt-generator $destination
```

On macOS or Linux

```bash
destination="/path/to/your-project/.agents/skills"
mkdir -p "$destination"
cp -R skills/prompt-generator "$destination/"
```

Check for an existing skill of the same name before copying. Restart the agent session if needed. Ask “Use prompt-generator to create a reusable prompt for a language tutor.” Codex also supports explicit invocation with `$prompt-generator`. Other hosts may offer slash commands or automatic selection.

## ChatGPT

For a reusable chat workspace, create a Project, open its settings and paste the contents of [MASTER-PROMPT.md](MASTER-PROMPT.md) into project instructions. Add [TEMPLATE.md](TEMPLATE.md) as a reference file if desired. Start a chat in that project and describe your goal. This uses project instructions and requires no skill installation.

## Gemini web app

Open Gemini, choose Gems, then New Gem. Name it Prompt Generator, paste [MASTER-PROMPT.md](MASTER-PROMPT.md) into instructions and save. Optionally add the template as knowledge. Open the Gem and describe your task.

## Claude web app and other chat assistants

For any assistant that accepts instructions, paste [MASTER-PROMPT.md](MASTER-PROMPT.md) into a new chat. If your Claude account offers custom skills, consult its skill upload interface and documentation for packaging and enabling the skill. Availability varies by account and workspace. For other assistants, use their supported persistent instructions feature if available.

## Troubleshooting

Verify that the installed folder contains `SKILL.md` directly and retains `references/modes.md`. Check the host's skill discovery settings and start a fresh session. The skill cannot enable tools or web access that the host does not provide.

## Documentation

- [Codex skills](https://developers.openai.com/codex/skills/)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Copilot CLI skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [Gemini CLI skills](https://geminicli.com/docs/cli/using-agent-skills/)
- [Cursor skill discovery discussion](https://forum.cursor.com/t/cursor-folders-in-multi-root-workspaces/158433)
- [ChatGPT Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)
- [Gemini Gems](https://support.google.com/gemini/answer/15146780)
