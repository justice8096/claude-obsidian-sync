# Claude-to-Obsidian Sync

## Purpose
Cowork plugin that provides bidirectional sync between Claude AI sessions and an Obsidian vault. Routes AI-generated content to correct vault folders by topic analysis, maintains indexes, and runs on a configurable schedule.

## Tools & Stack
- **Cowork plugin format** (.plugin)
- **Windows-MCP** for file operations
- **Scheduled tasks** for automatic sync

## Directory Structure
```
plugin.json              — Plugin manifest
skills/
  sync-engine/
    SKILL.md             — Sync skill definition
config/
  sync-config.json       — Folder mappings and sync rules
commands/
  sync-now.md            — Manual sync trigger
  sync-status.md         — Show last sync status
```

## Commands
- `/sync-now` — Run sync immediately
- `/sync-status` — Show last sync time, files synced, errors

## Topic Routing
Content is analyzed and routed by topic:
- Retirement research → country-specific folders
- Tech content → research folders
- Career content → resume folder
- Software practices → development notes

## Technical Notes
- Sync log tracking in vault metadata
- Index file auto-updating after each sync
- Conflict detection for files modified in both places
- Configurable sync interval (default: 4 hours)
