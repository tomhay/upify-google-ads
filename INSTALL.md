# Installing upify-google-ads skills

## Option A — Clone into your Claude Code skills directory (recommended)

```bash
# Find your Claude Code skills directory
claude skills dir

# Clone this repo into it
cd <your-claude-skills-dir>
git clone https://github.com/tomhay/upify-google-ads
```

Then restart Claude Code. Skills will appear in your `/skills` list.

## Option B — Copy skills manually

Copy any `.md` file from the `skills/` folder into your Claude Code skills directory. Each file is a self-contained skill.

## Option C — Paste directly

Each skill file contains a prompt block. If you just want the prompts without installing, open the relevant `.md` file and copy the prompt block directly into Claude Code.

## Verify install

In Claude Code, type:

> /skills list

You should see `audit-this-week`, `kill-losers`, `scale-winners`, `search-terms-review`, `creative-refresh`, `tracking-integrity`, and `set-your-targets` in the list.

## Updating

```bash
cd <your-claude-skills-dir>/upify-google-ads
git pull
```

Skills update automatically on next Claude Code session.
