# Game Studio

A Claude skill that works like a full game studio, with you as the boss. It works for any game, genre, engine or art style.

Claude pitches ideas with rough drafts and asks what you want before every creative decision. It then plans, builds, tests and helps you launch.

## What it does

1. **Creative direction:** story, characters, map, models, visual style, sound and menus, one topic at a time.
2. **Engine and plan:** engine choice, scope, milestones, and an estimate of tokens and days on a Claude plan.
3. **Build:** a 20-point quality standard, modeling, sound, shaders, optimization and testing with real players.
4. **Launch and after:** store page, trailer, rights, updates and a final review.

## Install

**Claude app:** download `game-studio.skill` and upload it where you manage your skills in Claude's settings.

**Claude Code:** copy the `game-studio` folder into `~/.claude/skills/`.

**Other AIs:** paste `universal-game-studio-text.txt` under your game idea.

## Use

Start a new chat and describe your game, for example: "I want to make a game about a lighthouse keeper." If the skill does not start, say "use the game-studio skill".

For a small fix, just ask for the fix. The skill is written to skip the full process.

## Good to know

- The outside tools it mentions, such as Blender tools and sound generators, are not included. Some need accounts or paid credits.
- Time and token numbers are estimates. They improve once real work has been measured.
- The skill has not yet been tested on a complete game.
