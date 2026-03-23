# Claude-to-Obsidian Sync

Automatic bidirectional sync between Claude sessions and your Obsidian vault. Intelligently extract substantive content from Claude conversations, classify by topic, and route to the correct vault folders.

## Features

- **Automatic Content Extraction** — Pulls research, code, and analysis from Claude sessions
- **Smart Topic Detection** — Classifies content by analyzing keywords, code types, and context
- **Intelligent Routing** — Routes content to appropriate vault folders based on topics
- **Wikilink Injection** — Automatically links Claude findings to existing vault notes
- **Sync Logging** — Maintains complete history of all syncs
- **Dry Run by Default** — Preview changes before syncing
- **Content Filtering** — Skips small talk, keeps substantive content

## Quick Start

### 1. Installation

Copy the plugin:

```bash
cp -r claude-obsidian-sync ~/.cowork/plugins/
```

### 2. Configure Your Setup

Edit `config/sync-config.json`:

```json
{
  "vaultPath": "~/MyObsidianVault",
  "routing": {
    "topics": {
      "AI/ML": "AI-Research",
      "Web Development": "SoftwarePractices/Web",
      "Data Science": "Analytics",
      "Writing": "Content"
    }
  }
}
```

### 3. Run First Sync

Preview what will sync:

```bash
sync-now
```

Then execute:

```bash
sync-now --dryRun false
```

### 4. Check Vault

New notes appear in vault with:
- YAML frontmatter (date, topic, session ID)
- Auto-generated wikilinks
- Organized in topic folders
- Complete sync history in `sync-log.json`

## How It Works

### 1. Read Session Transcripts

Reads from `.cowork/sessions/` or custom path:

```
~/.cowork/sessions/
├── session-abc123/
│   ├── transcript.md
│   └── metadata.json
├── session-def456/
│   ├── transcript.md
│   └── metadata.json
```

### 2. Extract Substantive Content

Filters for meaningful content:
- Research and analysis (≥100 words)
- Code snippets with explanations
- Problem solutions
- Reference material
- Technical documentation

Skips:
- Greetings and small talk
- Simple acknowledgments
- Formatting and navigation

### 3. Classify by Topic

Analyzes content for:
- Keywords ("machine learning", "api", "database")
- Code language tags (Python, JavaScript, SQL)
- Domain indicators (frameworks, libraries)
- Session context

Assigns topics like "AI/ML", "Web Development", "Data Science".

### 4. Route to Vault Folders

Matches topic to routing configuration:

```json
{
  "AI/ML": "AI-Research",
  "Web Development": "SoftwarePractices/Web"
}
```

Files land in correct folder automatically.

### 5. Add Frontmatter

Creates markdown with metadata:

```yaml
---
source: claude-session
sessionId: abc123def456
date: 2026-03-22
topic: AI/ML
tags: [ai, research, claude-generated]
---

# Content Title

Your content here...
```

### 6. Inject Wikilinks

Scans vault and adds `[[wikilinks]]` to related notes:

```markdown
Before: I found information about neural networks
After: I found information about [[neural networks]]
```

### 7. Update Sync Log

Maintains complete history:

```json
{
  "lastSync": "2026-03-22T10:30:00Z",
  "syncs": [
    {
      "timestamp": "2026-03-22T10:30:00Z",
      "sessionId": "abc123",
      "topic": "AI/ML",
      "file": "AI-Research/claude-sync-001.md",
      "wordsExtracted": 850
    }
  ]
}
```

## Commands

### sync-now

Run sync immediately:

```bash
sync-now                              # Preview
sync-now --dryRun false               # Execute
sync-now --since 2026-03-15           # Since date
sync-now --verbose                    # Detailed output
```

### configure-routing

Edit routing interactively:

```bash
configure-routing
```

Interactive menu to:
- View current routing rules
- Add new topics
- Edit existing rules
- Configure vault paths
- Adjust filtering

## Configuration

### `config/sync-config.json`

```json
{
  "vaultPath": "~/ObsidianVault",
  "sessionSourcePath": "~/.cowork/sessions",
  "routing": {
    "topics": {
      "AI/ML": "AI-Research",
      "Web Development": "SoftwarePractices/Web",
      "Data Science": "Analytics",
      "Writing": "Content",
      "Research": "Research"
    },
    "defaultFolder": "Claude-Output"
  },
  "syncLog": "sync-log.json",
  "options": {
    "minWords": 100,
    "injectWikilinks": true,
    "createIndexes": true,
    "dryRun": true
  }
}
```

### Key Settings

- **vaultPath** — Path to Obsidian vault
- **sessionSourcePath** — Where to read Claude sessions
- **topics** — Topic → folder mappings
- **minWords** — Minimum content length (words)
- **injectWikilinks** — Auto-create internal links
- **createIndexes** — Auto-create INDEX.md files
- **dryRun** — Preview before syncing

## Workflow

### Capture Research from Claude

1. Have a Claude session about a topic
2. Claude provides analysis, code, or research
3. Session is saved automatically

### Run Sync

```bash
sync-now                  # Preview changes
```

Output shows:
- Sessions detected
- Topics identified
- Target folders
- Word count
- Potential wikilinks

### Review and Execute

If preview looks good:

```bash
sync-now --dryRun false
```

Content is synced to vault.

### Review in Vault

New notes appear with:
- Proper folder organization
- Rich metadata frontmatter
- Related wikilinks
- Easy reference back to session

## Topic Detection Examples

The syncer automatically detects topics:

```
"I built a React component for..."
→ Topic: Web Development

"This neural network architecture..."
→ Topic: AI/ML

"Here's a Python script for data analysis..."
→ Topic: Data Science

"I wrote a detailed guide about..."
→ Topic: Writing
```

## Frontmatter Format

Generated frontmatter includes:

```yaml
---
source: claude-session           # Content source type
sessionId: abc123def456         # Session ID for reference
date: 2026-03-22                # Sync date
topic: AI/ML                    # Detected topic
tags:
  - ai                          # Topic-based tags
  - research
  - claude-generated
---
```

## Wikilink Injection

Automatic linking between notes:

- Detects existing note titles in vault
- Finds mentions in new Claude content
- Converts to `[[wikilinks]]`
- Avoids duplicates

Example:

```markdown
Before:
I found research about BERT and transformers.

After:
I found research about [[BERT]] and [[transformers]].
```

## Sync Log

Every sync is logged in `sync-log.json`:

```json
{
  "lastSync": "2026-03-22T10:30:00Z",
  "syncs": [
    {
      "timestamp": "2026-03-22T10:30:00Z",
      "sessionId": "session-abc123",
      "source": "~/.cowork/sessions/session-abc123",
      "file": "AI-Research/claude-sync-001.md",
      "topic": "AI/ML",
      "wordsExtracted": 850,
      "codeBlocksExtracted": 2,
      "linksInjected": 3,
      "status": "success"
    }
  ],
  "totalSessions": 12,
  "totalFiles": 28
}
```

## Safety Features

- **Dry run by default** — Preview all changes first
- **Content filtering** — Automatically skips small talk
- **Topic-based routing** — Content goes to right places
- **Comprehensive logging** — Track every sync
- **No overwrites** — Skips if file exists

## Advanced

### Custom Topic Keywords

Add keywords for topic detection in `sync-config.json`:

```json
{
  "customTopics": {
    "Finance": {
      "keywords": ["stock", "trading", "portfolio"],
      "folder": "Finance"
    }
  }
}
```

### Exclude Sessions

Skip specific sessions or date ranges:

```json
{
  "exclude": {
    "sessionIds": ["skip-this-123"],
    "beforeDate": "2026-01-01"
  }
}
```

### Auto-Indexes

Generate `INDEX.md` in each folder:

```markdown
# AI-Research

Synced Claude content:

- [[claude-sync-001]] — Transformers explained
- [[claude-sync-002]] — BERT fine-tuning guide
```

Enable: `"createIndexes": true`

## Troubleshooting

**Sessions not appearing?**
- Check `sessionSourcePath` is correct
- Verify sessions are saved
- Check minimum word count

**Wrong topics detected?**
- Run with `--verbose` to see analysis
- Add custom keywords for your topics
- Review session content

**Wikilinks not created?**
- Enable: `"injectWikilinks": true`
- Verify target notes exist in vault
- Check exact title matching

**Sync log errors?**
- Check write permissions on config directory
- Verify vault path is correct
- Check disk space

## Integration

Works well with:

- **Obsidian Dataview** — Query synced content by tag or topic
- **Templater** — Create templates for Claude-generated notes
- **Calendar** — Organize syncs by date
- **Task plugins** — Extract action items from Claude sessions

## Architecture

- **Plugin-based** — Packaged as Cowork plugin
- **Topic-driven routing** — Smart content classification
- **Session-aware** — Tracks source sessions
- **Fully logged** — Complete audit trail
- **Safe by default** — Dry run prevents accidents

## License

MIT License. Copyright (c) 2026 Justice.

## See Also

- [Obsidian Documentation](https://help.obsidian.md/)
- [Claude Code Documentation](https://claude.com/docs)
- [Cowork Plugins](https://cowork.com/plugins)

