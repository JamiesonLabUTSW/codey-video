# Release & Marketplace Guide

This document explains how to package, release, and distribute the **codey-video** plugin via the Claude Code marketplace.

## Publishing a Release

1. **Tag a new version**
   ```bash
   git tag -a vX.Y.Z -m "Release vX.Y.Z"
   git push origin vX.Y.Z
   ```
2. **Update the changelog** in `CHANGELOG.md` with the new version notes.
3. **Create a GitHub release** (or your preferred VCS platform) and attach the source archive.

## Local Marketplace Installation

A local marketplace can be set up for development or internal use.

```bash
# Create a marketplace directory (once)
mkdir -p ~/.claude/marketplaces

# Add a JSON definition for the marketplace (example: dev.json)
cat > ~/.claude/marketplaces/dev.json <<EOF
{
  "name": "dev-plugins",
  "version": "1.0.0",
  "owner": {"name": "Developer"},
  "plugins": [{"name": "codey-video", "source": "$(pwd)"}]
}
EOF
```

Install the plugin from this marketplace:

```bash
claude plugin install codey-video@dev-plugins
# Run post‑install script to fetch Whisper models
~/.claude/cache/plugins/codey-video/scripts/post-install.sh
```

## Updating the Plugin

When you push new commits:

```bash
# Pull latest changes
git pull origin main
# Re‑install to pick up updates
claude plugin install codey-video@dev-plugins --force
```

## Removing the Plugin

```bash
claude plugin uninstall codey-video
# Optionally delete cached models and node_modules
rm -rf ~/.claude/cache/plugins/codey-video
```

---
*The plugin works entirely locally; no data is sent to external services.*
