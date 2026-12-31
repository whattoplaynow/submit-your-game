# Submit your game free: What to Play Now

[What to Play Now](https://whattoplaynow.com) is a free game directory. List an iPhone, Android, browser, Steam or PC game, made by hand or with AI. No fee, no account, no API key.

You can use [the form](https://whattoplaynow.com/submit), or have Claude, Cursor, ChatGPT or your own agent submit the game over MCP or HTTP.

## Submit from Claude Code

```sh
claude mcp add --transport http whattoplaynow https://whattoplaynow.com/mcp
```

Start Claude Code and say:

```
Submit my game to What to Play Now: https://your-game-link
```

## Submit from Claude on the web, desktop or phone

Open Customize, then Connectors, choose "Add custom connector" and paste:

```
https://whattoplaynow.com/mcp
```

Then ask Claude to submit your game, with its link.

## Submit from Cursor and other editors

Add this to `.cursor/mcp.json`, or to the same setting of your editor:

```json
{ "mcpServers": { "whattoplaynow": { "url": "https://whattoplaynow.com/mcp" } } }
```

## Submit over the API

The same tools are plain HTTP, described in [openapi.json](https://whattoplaynow.com/api/v1/openapi.json). Send the link and your email:

```sh
curl -X POST https://whattoplaynow.com/api/v1/games/submit \
  -H 'content-type: application/json' \
  -d '{"url": "https://your-game-link", "email": "you@your-studio.com"}'
```

Then send the `submission` from the answer with the code we emailed you:

```sh
curl -X POST https://whattoplaynow.com/api/v1/games/confirm \
  -H 'content-type: application/json' \
  -d '{"submission": "...", "email": "you@your-studio.com", "code": "123456"}'
```

## What happens then

1. We check the game, which takes up to a minute, and email you a code. It lasts 10 minutes and works for that one game.
2. Once you send the code, we look at the game and email you when it is live.

Your game gets its own page and a place in the charts it fits, by country. Every link goes to your store or site.

## Free promotion, every week

Every Monday up to 20 games per country win a free week on our front page. Put our stamp on your website to enter, and post your game for more chances.

[How the draw works](https://whattoplaynow.com/games-of-the-week)

## Guides by platform

- [Submit an iPhone or iPad game](https://whattoplaynow.com/submit-ios-game)
- [Submit an Android game](https://whattoplaynow.com/submit-android-game)
- [Submit a browser or HTML5 game](https://whattoplaynow.com/submit-web-game)
- [Submit a Steam or PC game](https://whattoplaynow.com/submit-pc-game)
- [Submit a daily or word game](https://whattoplaynow.com/submit-daily-game)
- [Publish a vibe coded game](https://whattoplaynow.com/publish-a-vibe-coded-game)
- [15 places to submit a game, compared](https://whattoplaynow.com/where-to-submit-your-game)
- [Promote your game for free](https://whattoplaynow.com/promote-your-game)

## MCP tools

| Tool | What it does |
| --- | --- |
| `submit_game` | Checks a game and emails its maker a code |
| `confirm_game` | Sends the game for review with that code |
| `find_games` | Finds games by kind, subject, platform or free only |
| `get_game` | Everything public about one game |
| `whats_on` | What to play now in a country |
