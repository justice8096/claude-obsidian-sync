# Changelog

## 0.2.0

Brought the plugin in line with the Anthropic plugin directory rules.

- The plugin is now named `obsidian-conversation-sync`. The plugin directory reserves names that start with `claude-`. The repository keeps its name.
- The manifest moved to `.claude-plugin/plugin.json` and gained author, licence and repository fields.
- The skill and both commands are rewritten as steps Claude follows. The old text described a sync program and a schedule that were never part of this repository.
- The plugin now reads only the current conversation, or a transcript file the user names. It no longer points at a sessions folder on the computer.
- The description no longer says "bidirectional". The plugin works from Claude into the vault.
- Commands have front matter and pre-approve reading tools only.
- The rules file now lives in the vault as `claude-sync.json`. The plugin ships an example under the skill.
- The README states what Claude reads and writes, lists related open source tools, and names the licence as CC0-1.0.
- `CLAUDE.md` became `CONTRIBUTING.md`. The root `SKILL.md` stub is removed.
- New: an icon, a build and gate for the directory edition, a check on every pull request, and a publish workflow for a `directory` branch.
- Line endings are set to LF.
