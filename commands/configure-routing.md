# Configure Routing

Interactively edit topic routing rules and sync configuration.

## Usage

```bash
configure-routing [--config <path>]
```

## Options

- `--config <path>` — Custom config file (default: config/sync-config.json)

## Workflow

### Step 1: Start Configuration

```bash
configure-routing
```

Launches interactive menu:

```
Claude-to-Obsidian Sync Configuration

1. View current routing rules
2. Add new topic routing
3. Edit existing routing
4. Remove routing rule
5. Set vault path
6. Set session source path
7. Configure filtering options
8. View current configuration
9. Save and exit
```

### Step 2: Make Changes

Use menu to:
- Add topics and target folders
- Edit existing rules
- Adjust filtering settings
- Verify configuration

### Step 3: Save

Select "Save and exit" to update `config/sync-config.json`.

## Interactive Menu

### View Current Rules

```
Current Topic Routing:

1. AI/ML → AI-Research
2. Web Development → SoftwarePractices/Web
3. Data Science → Analytics
4. Writing → Content
5. Research → Research

Default folder: Claude-Output
```

### Add New Topic

```
Enter topic name: Finance
Enter target folder: Finance
Enter keywords (comma-separated): stock, trading, portfolio
Confirm? (y/n) y

Added: Finance → Finance
```

### Edit Existing

```
Select topic to edit:
1. AI/ML
2. Web Development
3. Data Science

Choose (1-3): 1

Current: AI/ML → AI-Research
New target folder: AI-Research-Papers
New keywords: ai, machine learning, neural, transformer
Confirm? (y/n) y

Updated: AI/ML → AI-Research-Papers
```

### Configure Filtering

```
Minimum word count (currently 100): 150
Inject wikilinks? (y/n) y
Create folder indexes? (y/n) y
Dry run by default? (y/n) y
```

### Paths

```
Vault path (currently ~/ObsidianVault): /Volumes/Data/MyVault
Session source path (currently ~/.cowork/sessions): ~/claude-sessions

Confirm changes? (y/n) y
```

## Configuration File Format

```json
{
  "vaultPath": "~/ObsidianVault",
  "sessionSourcePath": "~/.cowork/sessions",
  "routing": {
    "topics": {
      "AI/ML": "AI-Research",
      "Web Development": "SoftwarePractices/Web"
    },
    "defaultFolder": "Claude-Output"
  },
  "options": {
    "minWords": 100,
    "injectWikilinks": true,
    "createIndexes": true,
    "dryRun": true
  }
}
```

## Examples

### Add Finance Topic

```bash
configure-routing
# Select: 2 (Add new topic)
# Topic: Finance
# Folder: Finance
# Keywords: stock, trading, portfolio
```

### Change Vault Path

```bash
configure-routing
# Select: 5 (Set vault path)
# New path: /Volumes/Data/MyVault
```

### Increase Min Words

```bash
configure-routing
# Select: 7 (Configure filtering)
# Min words: 200
```

## Default Topics

The tool comes with these routing rules:

- **AI/ML** → AI-Research
- **Web Development** → SoftwarePractices/Web
- **Data Science** → Analytics
- **Writing** → Content
- **Research** → Research

Add more to match your vault structure.

## Custom Topics

Create custom topics matching your needs:

- **Finance** — Stock research, investing
- **Health** — Medical research, wellness
- **Career** — Job search, professional development
- **Personal** — Life planning, goals
- **Project X** — Project-specific notes

## Save Configuration

Changes are saved automatically when you select "Save and exit".

Config location: `config/sync-config.json`

## Troubleshooting

**Can't find interactive menu?**
- Ensure you're running `configure-routing` directly
- Check that Node.js is installed

**Settings not saving?**
- Verify write permissions in `config/` directory
- Check disk space

**Routing not working?**
- Run `sync-now --verbose` to see detected topics
- Verify keywords match your content
- Check vault path is correct

## See Also

- `sync-now` — Run sync with current configuration
- Sync config documentation in `config/sync-config.json`

