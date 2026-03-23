---
name: Claude-to-Obsidian Sync
description: >-
  Automatic sync of Claude session content to Obsidian vault with intelligent
  topic routing. Analyzes Claude conversations, extracts substantive content
  (research, code, analysis), classifies by topic, and routes to correct vault
  folders based on configuration. Adds frontmatter, injects wikilinks, and
  maintains a sync log.
version: 0.1.0
---

# Claude-to-Obsidian Sync

Automatically capture and organize Claude session output into your Obsidian vault.

## When to Use

- Capturing research and analysis from Claude sessions
- Organizing code snippets and examples
- Building a knowledge base from AI-generated content
- Maintaining a log of Claude interactions
- Automatically linking Claude findings to existing vault notes

## How It Works

### 1. Read Session Transcripts

The syncer reads Claude session files from:
- `.cowork/sessions/` — Local session transcripts
- Custom session directory (configurable)

Each session contains:
- User prompts
- Claude responses
- System context and metadata

### 2. Extract Substantive Content

Filters out small talk and formatting, keeping:
- Research findings and analysis
- Code snippets and technical explanations
- Solutions to problems
- Reference material
- Decision rationales

Skips:
- Greetings and acknowledgments
- "I'll help you" type responses
- Short clarifications (< 2 sentences)
- Navigation commands

### 3. Classify by Topic

Analyzes content using:
- Explicit mentions and keywords
- Session title and context
- Extracted code language tags
- Reference domains

Assigns topics like:
- "AI/ML" — Machine learning research
- "Web Development" — Frontend/backend code
- "Data Science" — Analytics, visualization
- "Writing" — Content, documentation
- "Research" — Academic, general knowledge

### 4. Route to Vault Folders

Matches topics against routing configuration:

```json
{
  "topics": {
    "AI/ML": "AI-Research",
    "Web Development": "SoftwarePractices/Web",
    "Data Science": "Analytics",
    "Writing": "Content",
    "Research": "Research"
  },
  "defaultFolder": "Claude-Output"
}
```

Files route to matching folder based on detected topic.

### 5. Add Frontmatter

Creates markdown with YAML frontmatter:

```yaml
---
source: claude-session
sessionId: abc123def456
date: 2026-03-22
topic: AI/ML
tags:
  - ai
  - research
  - claude-generated
---
```

### 6. Inject Wikilinks

Scans the vault and injects `[[wikilinks]]` to related existing notes:

- Finds mentions of existing note titles
- Converts to `[[wikilinks]]`
- Avoids duplicates and existing links
- Preserves manual annotations

### 7. Update Sync Log

Maintains `sync-log.json`:

```json
{
  "lastSync": "2026-03-22T10:30:00Z",
  "syncs": [
    {
      "timestamp": "2026-03-22T10:30:00Z",
      "sessionId": "abc123def456",
      "file": "Claude-Output/ai-research-note.md",
      "topic": "AI/ML",
      "wordsExtracted": 850,
      "linksInjected": 3
    }
  ],
  "totalSessions": 12,
  "totalFiles": 28
}
```

## Commands

- **`sync-now`** — Run sync immediately
- **`configure-routing`** — Edit routing rules interactively

## Configuration

Edit `config/sync-config.json`:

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
    "dryRun": false
  }
}
```

## Content Extraction

The syncer looks for:

### Research & Analysis

```
Claude: Here's what I found about X:
- Key finding 1
- Key finding 2
- Implications
```

### Code Examples

```javascript
// Code blocks are extracted with language tags
function example() {
  console.log('This will be synced');
}
```

### Solutions & Explanations

```
Q: How do I solve problem X?
A: The solution involves these steps:
1. First step
2. Second step
```

## Filtering

Content is included if:
- **Word count** ≥ 100 words (configurable)
- **Not small talk** — Not simple acknowledgments
- **Substantive** — Contains code, analysis, research, or detailed explanations
- **Not repetitive** — Not repeating information from earlier in session

## Topic Detection

Topics are identified by:

1. **Keywords** — "machine learning", "api", "database", etc.
2. **Code language** — Detects Python, JavaScript, SQL, etc.
3. **Domain** — URLs, library names, frameworks
4. **Context** — Session title, conversation focus

Examples:

- Session title "React Performance" + code → "Web Development"
- Keywords "AI", "model" + code → "AI/ML"
- Charts, dataframes, statistics → "Data Science"

## Frontmatter Fields

Generated frontmatter includes:

```yaml
---
source: claude-session          # Content source
sessionId: abc123def456        # Session ID for reference
date: 2026-03-22               # Sync date
topic: AI/ML                   # Detected topic
tags:
  - ai                         # Topic-based tags
  - research
  - claude-generated
created: 2026-03-22            # Note creation date
---
```

## Wikilink Injection

After syncing, the tool:

1. Scans vault for existing note titles
2. Finds mentions in newly synced content
3. Converts titles to `[[wikilinks]]`
4. Avoids duplicates
5. Preserves manual links

Example:

```markdown
Before:
I found information about neural networks from my AI research.

After:
I found information about [[neural networks]] from my AI research.
```

## Sync Log

Track all syncs in `sync-log.json`:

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
  ]
}
```

## Safety & Control

- **Content-based filtering** — Only substantive content synced
- **Topic routing** — Content goes to appropriate folders
- **Sync log** — Track all syncs with timestamps
- **Manual review** — Review before auto-syncing
- **Dryrun mode** — Preview all changes first

## Advanced

### Custom Topic Detection

Add custom keywords to `config/sync-config.json`:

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

Skip sessions by ID or date:

```json
{
  "exclude": {
    "sessionIds": ["skip-this-123"],
    "beforeDate": "2026-01-01"
  }
}
```

### Index Generation

Auto-create `INDEX.md` in each target folder:

```markdown
# AI-Research

Synced content from Claude:

- [[claude-sync-001]] — Research on transformers
- [[claude-sync-002]] — LLM fine-tuning guide
```

Enable: `"createIndexes": true`

## Troubleshooting

**Sessions not syncing?**
- Check sessionSourcePath is correct
- Verify session files are readable
- Check min word count: `"minWords": 100`

**Wrong topic detected?**
- Check topic keywords in routing config
- Add custom topics for your use case
- Review session content

**Wikilinks not injecting?**
- Verify target notes exist in vault
- Check exact title matching
- Enable: `"injectWikilinks": true`

## See Also

- `sync-now` command — Run sync immediately
- `configure-routing` command — Interactive routing editor
- Sync config in `config/sync-config.json`

