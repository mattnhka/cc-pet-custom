# cc-pet-custom

A Claude Code skill to customize your companion pet. Pick your species, rarity, eyes, hat, and shiny status — the skill searches for a matching `userID` and writes it to `~/.claude.json`.

## Install

Copy `cc-pet-custom.md` to your Claude Code commands folder:

```bash
cp cc-pet-custom.md ~/.claude/commands/cc-pet-custom.md
```

Or with `curl`:

```bash
curl -o ~/.claude/commands/cc-pet-custom.md \
  https://raw.githubusercontent.com/mattnhka/cc-pet-custom/main/cc-pet-custom.md
```

## Usage

In Claude Code, run:

```
/cc-pet-custom
```

The skill will walk you through:

1. **Species** — duck, goose, blob, cat, dragon, octopus, owl, penguin, turtle, snail, ghost, axolotl, capybara, cactus, robot, rabbit, mushroom, chonk
2. **Minimum rarity** — common / uncommon / rare / epic / legendary
3. **Eyes** — · ✦ × ◉ @ °
4. **Hat** — none, crown, tophat, propeller, halo, wizard, beanie, tinyduck
5. **Shiny** ✨ — yes / no / don't care

Once confirmed, it writes the matching `userID` to `~/.claude.json`. Restart Claude Code and run `/buddy` to meet your new pet.

## How it works

The skill uses the same hashing algorithm as Claude Code internally (`Bun.hash` + `mulberry32`) to simulate pet generation. It searches up to 50 million random UIDs to find one that matches your criteria, always returning the highest rarity match found.

## Requirements

- Claude Code with skill support
- Bun runtime (used internally by Claude Code)
