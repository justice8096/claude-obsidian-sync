---
description: "Create or change the topic-to-folder rules that decide where saved Claude notes go in an Obsidian vault."
argument-hint: "[vault folder]"
allowed-tools: [Read, Grep, Glob, LS]
---

# /configure-routing

Arguments received: `$ARGUMENTS`

Help the user set up `claude-sync.json` at the top of their vault. The format is in the `sync-to-vault` skill.

## What to do

1. Ask for the vault folder if it is missing.
2. Read the rules file if there is one. List the folders at the top of the vault.
3. Show the current rules as a table: topic, folder.
4. Ask what to change. Offer these choices:
   - add a topic and its folder
   - change the folder for a topic
   - add a custom topic with its own keywords
   - change the default folder
   - turn wikilinks or indexes on or off
5. Show the new file in full.
6. Wait for a clear yes. Then write the file.

## Checks before you write

- Every folder name is a path inside the vault. Refuse a path that starts with `/`, a drive letter or `..`.
- The file is valid JSON.
- If a folder does not exist yet, say so. Create it only when the first note is saved there.
