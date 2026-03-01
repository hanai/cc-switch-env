# cc-switch-env

A CLI tool to switch [Claude Code](https://docs.anthropic.com/en/docs/claude-code) environment configurations using profiles.

Maintain multiple environment settings profiles in `~/.claude/` and switch between them with a single command. Your original configuration is automatically backed up on first switch and can be restored at any time.

## Installation

Copy the script to a directory in your `$PATH`:

```bash
cp cc-switch-env /usr/local/bin/
```

Requires Node.js.

## Usage

```bash
# Switch to a profile
cc-switch-env <profile>

# Restore default env
cc-switch-env
```

## How It Works

1. **Create profile files** in `~/.claude/` named `settings.<profile>.json`. Each profile file only needs an `env` key with the variables you want to override:

   ```json
   {
     "env": {
       "ANTHROPIC_API_KEY": "sk-ant-...",
       "ANTHROPIC_BASE_URL": "https://custom-endpoint.example.com"
     }
   }
   ```

2. **Switch to a profile** with `cc-switch-env <profile>`:
   - On first switch, your current `settings.json` is backed up to `settings.json.bak`
   - The profile's `env` is merged on top of your default `env` (profile values win on conflict)
   - All non-env settings in `settings.json` are preserved

3. **Restore defaults** with `cc-switch-env` (no arguments):
   - Restores the original `env` from the backup
   - Removes the backup file

## Example

```bash
# Create a profile for a work account
cat > ~/.claude/settings.work.json << 'EOF'
{
  "env": {
    "ANTHROPIC_API_KEY": "sk-ant-work-key...",
    "CLAUDE_CODE_MAX_TURNS": "50"
  }
}
EOF

# Switch to work profile
cc-switch-env work
# → Backed up settings.json → settings.json.bak
# → Switched to profile 'work'.

# Switch to another profile
cc-switch-env personal
# → Switched to profile 'personal'.

# Restore original defaults
cc-switch-env
# → Restored default env configuration.
```

## Files

| File | Purpose |
|------|---------|
| `~/.claude/settings.json` | Active Claude Code configuration |
| `~/.claude/settings.json.bak` | Backup of original defaults (auto-created) |
| `~/.claude/settings.<profile>.json` | Profile-specific env overrides |

## License

MIT
