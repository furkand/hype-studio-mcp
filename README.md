# Hype Studio MCP server

[![Hype Studio MCP connector](https://glama.ai/mcp/connectors/ai.hypestudio/video-studio/badges/score.svg)](https://glama.ai/mcp/connectors/ai.hypestudio/video-studio)

The official remote [Model Context Protocol](https://modelcontextprotocol.io) server for [Hype Studio](https://hypestudio.ai/en). Hype Studio is an AI studio that makes faceless short-video series for YouTube Shorts, TikTok and Instagram Reels. It writes the script, adds the voice-over, visuals and captions, and does the edit.

Once you connect it, you can run your studio from ChatGPT, Claude, Cursor, VS Code or any other MCP client, just by chatting. You can:
- make one video or a whole series;
- cut vertical clips from a YouTube video;
- make carousel posts;
- edit captions;
- plan the posting calendar;
- read your analytics.

| | |
|---|---|
| **Endpoint** | `https://hypestudio.ai/api/video-studio/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | OAuth 2.1 with dynamic client registration (sign in with your Hype Studio account) |
| **Registry** | [`ai.hypestudio/video-studio`](https://registry.modelcontextprotocol.io/v0.1/servers?search=ai.hypestudio) in the official MCP Registry |
| **Docs** | [hypestudio.ai/en/ai-social-media-manager](https://hypestudio.ai/en/ai-social-media-manager) |

This repository holds the server's public description and connection examples. The server itself is hosted by Hype Studio; there is nothing to install or run.

## Connect

The first time you connect, your client opens Hype Studio's sign-in page. You approve access there, and the client stores the token.

### Claude (claude.ai and Claude Desktop)

Add it as a custom connector under **Customize → Connectors** and paste:

```
https://hypestudio.ai/api/video-studio/mcp
```

If your Claude Desktop version only reads `claude_desktop_config.json`, use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) instead: see [examples/claude-desktop-mcp-remote.json](examples/claude-desktop-mcp-remote.json).

### Claude Code

```bash
claude mcp add --transport http hype-studio https://hypestudio.ai/api/video-studio/mcp
```

### ChatGPT

In ChatGPT on the web, add a custom MCP connector with the endpoint above. Custom connectors aren't available on every ChatGPT plan; see OpenAI's help page.

### Cursor

Add to `.cursor/mcp.json` (see [examples/cursor-mcp.json](examples/cursor-mcp.json)):

```json
{
  "mcpServers": {
    "hype-studio": { "url": "https://hypestudio.ai/api/video-studio/mcp" }
  }
}
```

### VS Code

Add to `.vscode/mcp.json` (see [examples/vscode-mcp.json](examples/vscode-mcp.json)):

```json
{
  "servers": {
    "hype-studio": { "type": "http", "url": "https://hypestudio.ai/api/video-studio/mcp" }
  }
}
```

## Tools

**Make**
- `list_formats`: the formats a video or series can be made in, each with the measured views of a real public video in that format.
- `list_voices`: the voices for a language.
- `create_video`: makes one video in a format, or on your own idea.
- `create_series`: a series that makes a video on its own every day, every other day or on set weekdays.
- `regenerate_video`: makes a finished video again.
- `create_carousel`: a carousel post with each page's text and picture.
- `clip_youtube`, `start_clips`, `get_footage_edit`: vertical clips from a YouTube video you own or may use.
- `edit_video`: changes a finished video the way the site's editor does (title, caption style, captions, a misspelled word…).
- `set_comment_mode`: in a comment-driven series, viewers' comments pick the next episode.

**Plan and post**
- `get_calendar`, `schedule_post`, `move_post`, `cancel_post`.
- `set_post_caption`, `set_series_caption`, `set_episode_caption`, `set_episode_idea`.
- `list_accounts`, `set_series_accounts`, `get_connect_link`.
- `pause_series`, `resume_series`, `update_series`.

**Read**
- `get_account`, `list_series`, `get_series`, `list_videos`, `get_video`, `list_carousels`, `get_carousel`, `list_footage_edits`.
- `get_analytics`: this week against last week, the best post, and each account.
- `get_plans`, `get_checkout_link`: plans and credit packs. You pay on the site's own page; nothing is charged through the server.

**Delete**
- `delete_series`, `delete_carousel`, `delete_footage_edit`.

Some tools spend credits, and the description of each such tool says so. The server asks the assistant to get your yes first for three kinds of action:
- anything that spends credits;
- posting right away;
- deleting.

Times without an offset are Europe/Istanbul.

## Good to know

- **Plans:** Making videos needs an active Hype Studio plan; there is no free plan. Plans and prices are on [hypestudio.ai/en](https://hypestudio.ai/en).
- **Automatic posting:** only on the Hype plan, which connects TikTok, Instagram, YouTube, LinkedIn, X, Bluesky and more. On the other plans you download the videos and post them yourself.
- **Languages:** the videos can be in Turkish or English. The tools answer in the language you write in.
- **Privacy:** the server only reads and changes your own account. Social accounts are connected on the site, never through the server.

## Example prompts

- "Make a series of AI-narrated history shorts, one every weekday at 18:00, in English."
- "Cut three vertical clips from this YouTube video I own: …"
- "Make a 7-page Instagram carousel: 5 mistakes new gym-goers make."
- "Which of my posts did best this week, and why?"

## Links

- Website: <https://hypestudio.ai/en>
- MCP docs page: <https://hypestudio.ai/en/ai-social-media-manager>
- Support: hello@hypestudio.ai

## License

The examples and docs in this repository are MIT licensed. The Hype Studio service is covered by its own [terms](https://hypestudio.ai/video-studio/kosullar).
