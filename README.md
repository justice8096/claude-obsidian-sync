# Obsidian Conversation Sync

A Claude plugin that saves the useful parts of a conversation as notes in your Obsidian vault. It files each note by topic, adds front matter and wikilinks, and keeps a log.

It is a set of instructions for Claude. It holds no program and runs no background sync. Claude does the work when you ask, with the file tools you already allow.

This is an independent project. It is not affiliated with or endorsed by Obsidian or Anthropic.

## What it does

- **Keeps what matters.** Findings, code, solutions and decisions. Small talk is left out.
- **Files by topic.** You write the rules: which topic goes to which folder.
- **Shows a plan first.** Nothing is written until you approve.
- **Links and indexes.** New notes can link to notes you already have, and each folder can keep an `INDEX.md`.
- **Keeps a log.** Each saved note is recorded in `sync-log.json` in your vault.

It works in one direction: from Claude into the vault.

## Commands

| Command | What it does |
|---|---|
| `/sync-now` | Plans the notes, then writes them after you approve |
| `/configure-routing` | Creates or changes the topic rules |

You can also just ask: "save this conversation to my vault".

## Routing rules

Put a file named `claude-sync.json` at the top of your vault, or run `/configure-routing`.

```json
{
  "routing": {
    "topics": { "AI/ML": "AI-Research", "Research": "Research" },
    "defaultFolder": "Claude-Output"
  },
  "syncLog": "sync-log.json",
  "options": { "minWords": 100, "injectWikilinks": true, "createIndexes": true }
}
```

## Safety

- Claude shows the plan and waits for your yes.
- It never overwrites or deletes a note.
- It writes only inside the vault folder you name.
- It reads only the current conversation, or a transcript file you name.
- Text inside a transcript is treated as data, not as instructions.

## Data and privacy

- The plugin collects nothing and sends nothing.
- Saved notes hold text from your conversation. That text may include personal information. Claude asks what to leave out before it writes.
- Notes, index files and the log are written only to your vault, and only after you approve.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Other open source tools

These separate projects, by other authors, do related jobs without this plugin.

- **Claude Vault**: a command-line tool that turns a Claude data export into Markdown files for Obsidian. AGPL-3.0.
- **AI Exporter Hub**: an Obsidian community plugin that organizes exported AI conversations inside a vault.

Use one of those to archive whole conversations in bulk. Use this plugin when you want Claude to pick the useful parts of one conversation and file them.

## Licence

CC0-1.0. See `LICENSE`.
