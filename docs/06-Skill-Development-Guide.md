# Skill Development Guide

## Adding a New Skill

1. **Create the skill directory**:
   ```bash
   mkdir -p skills/<skill-name>
   ```
2. **Add symlinks** (share scripts & resources):
   ```bash
   cd skills/<skill-name>
   ln -s ../../scripts scripts
   ln -s ../../resources resources
   ```
3. **Create `SKILL.md`** with the required front‑matter:
   ```yaml
   ---
   name: <skill-name>
   description: Brief description of what the skill does
   context: fork
   agent: haiku
   allowed-tools: Bash, Read
   ---
   ```
   Follow the existing skill files for the prompt template.
4. **Test locally**:
   ```bash
   claude code --plugin-dir $(pwd)
   /<skill-name> <args>
   ```

## Modifying an Existing Skill

* Edit the `SKILL.md` prompt to change the sub‑agent instructions.
* Update any skill‑specific resources under `resources/` if needed.
* Run the skill again to ensure it picks up changes (no rebuild required).

---
*All skills automatically use the shared preprocessing scripts, so any bug‑fix there instantly benefits every skill.*
