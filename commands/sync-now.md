# Sync Now

Run sync immediately to capture recent Claude session content into your Obsidian vault.

## Usage

```bash
sync-now [--dry-run] [--since <date>] [--verbose] [--config <path>]
```

## Options

- `--dry-run` — Show what would sync without making changes (default: true)
- `--since <date>` — Only sync sessions after this date (ISO 8601: 2026-03-20)
- `--verbose` — Show detailed output for each session
- `--config <path>` — Custom config file (default: config/sync-config.json)

## Workflow

### Step 1: Preview Changes

```bash
sync-now
```

Shows:
- Sessions to be synced
- Detected topics
- Target folders
- Number of words extracted
- Potential wikilinks

### Step 2: Review

Check the preview:
- Are topics correct?
- Is content routed to right folders?
- Any unexpected inclusions?

### Step 3: Execute

If the preview looks good:

```bash
sync-now --dryRun false
```

Content is synced to vault.

## Examples

```bash
# Preview recent syncs
sync-now

# Show detailed analysis
sync-now --verbose

# Sync sessions from past week
sync-now --since 2026-03-15

# Execute sync
sync-now --dryRun false

# Sync to specific vault
sync-now --config my-config.json --dryRun false
```

## Output

When you run `sync-now`, output shows:

```
Syncing Claude sessions...

Found 3 sessions since 2026-03-20:

[1/3] session-abc123 (AI Research Discussion)
  Content: 850 words
  Topic: AI/ML
  Target: AI-Research/claude-sync-001.md
  Wikilinks: 3 potential links found
  Status: READY

[2/3] session-def456 (Web Development Tips)
  Content: 450 words
  Topic: Web Development
  Target: SoftwarePractices/Web/claude-sync-002.md
  Wikilinks: 1 potential link
  Status: READY

[3/3] session-ghi789 (Quick Question)
  Content: 25 words
  Topic: N/A
  Status: SKIPPED (below minimum 100 words)

---
Summary:
  Ready to sync: 2 files
  Skipped: 1 file
  Total words: 1,300
  Potential wikilinks: 4

Run: sync-now --dryRun false
```

## What Gets Synced

### Included

- Research and analysis (≥100 words)
- Code snippets with explanations
- Solutions to problems
- Reference material
- Decision rationales
- Technical documentation
- Learning notes

### Excluded

- Small talk and greetings
- Simple acknowledgments
- Navigation commands
- Repetitive content
- Content below minimum word count

## Configuration

Edit `config/sync-config.json`:

```json
{
  "vaultPath": "~/ObsidianVault",
  "routing": {
    "topics": {
      "AI/ML": "AI-Research",
      "Web Development": "SoftwarePractices/Web"
    }
  },
  "options": {
    "minWords": 100,
    "injectWikilinks": true,
    "dryRun": true
  }
}
```

## Sync Log

Track all syncs in `sync-log.json`:

```json
{
  "lastSync": "2026-03-22T10:30:00Z",
  "syncs": [
    {
      "timestamp": "2026-03-22T10:30:00Z",
      "sessionId": "abc123",
      "topic": "AI/ML",
      "file": "AI-Research/claude-sync-001.md",
      "wordsExtracted": 850,
      "status": "success"
    }
  ]
}
```

## Safety Features

- **Dry run by default** — Preview before syncing
- **Content filtering** — Skips small talk automatically
- **Topic routing** — Content goes to correct folders
- **Sync log** — Track all changes
- **No overwrites** — Skips if target exists

## See Also

- `configure-routing` — Edit routing rules
- Sync config in `config/sync-config.json`

