# Microsprite for Cursor

Pixel art and sprite animation, inside Cursor. Ask the agent for a sprite and it lands in your Microsprite account, ready to open in the editor, export as a GIF or PNG sprite sheet, and drop into your game.

Ask the agent:

> Draw a 16×16 gold coin that spins

> Make a 32×32 slime that bounces, four frames

> Show me the sprites in my Microsprite account

> Give my knight sprite a red cape

Sprites are private until you ask to share them. Shared sprites get a link anyone can open and remix, an embed for your site, and a spot on your profile.

## Setup

Install the plugin, then open Cursor Settings → MCP, turn on `microsprite` and choose Login. A browser window opens so you can sign in to Microsprite with email or Google. That's it: no API key to paste.

Free accounts hold 20 sprites; sprite packs add more.

## What's in here

- `mcp.json`: the Microsprite MCP server at `https://microsprite.com/mcp` (OAuth sign-in).
- `skills/microsprite/SKILL.md`: tells the agent when to reach for Microsprite and how to draw good sprites with it (sizes, palettes, frames, sharing).
- `.cursor-plugin/plugin.json`: the plugin manifest.

Not on Cursor? See [Microsprite/agent-plugin](https://github.com/Microsprite/agent-plugin) for Claude, ChatGPT, Codex and others. Any MCP client can also connect straight to the server: https://microsprite.com/docs#agents

## Try it locally

```sh
git clone https://github.com/Microsprite/cursor-plugin ~/.cursor/plugins/local/microsprite
```

Restart Cursor.

## Data

The plugin only sends Microsprite the sprites you ask it to make or change, and they stay private unless you share them. Privacy policy: https://microsprite.com/privacy

Support: support@microsprite.com
