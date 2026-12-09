# Contributing

## Layout

| Path | What it holds |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest |
| `skills/sync-to-vault/SKILL.md` | The skill: rules and steps |
| `skills/sync-to-vault/references/` | Example rules file |
| `commands/` | `/sync-now` and `/configure-routing` |
| `directory/include.txt` | The files that go into the Anthropic directory edition |
| `.github/scripts/build-directory.sh` | Builds and checks the directory edition |

The plugin is instructions only. Keep programs, package files and hooks out of the paths listed in `directory/include.txt`.

## Check your change

```
bash .github/scripts/build-directory.sh
```

This builds `dist/directory` and runs the gate. The same check runs on every pull request.

## Release

1. Raise `version` in `.claude-plugin/plugin.json`.
2. Add an entry to `CHANGELOG.md`.
3. Merge to `master`.
4. Push a tag, for example `v0.2.0`. A workflow then writes the edition to the `directory` branch.

## Writing rules

- Short sentences. One instruction per line.
- Quote each front matter `description` in double quotes, on one line.
- Commands may pre-approve only `Read`, `Grep`, `Glob` and `LS`.
- Plain ASCII in the manifest.
