# Trased: a real cloud browser for AI agents

[![mcptry](https://mcptry.com/badge/dev.trased/browser)](https://mcptry.com/servers/dev.trased/browser)

Trased gives your agent its own Chrome in the cloud. Add one address to your MCP client
and the agent can open a page, read it as short text, click, type, stay signed in, and
bring back screenshots or markdown. There is nothing to install.

```
https://api.trased.dev/mcp
```

Works in Claude (web, desktop and phone), Claude Code, Cursor, VS Code, Codex, Windsurf,
Gemini CLI, Zed and any other MCP client.

- Website: https://trased.dev
- MCP guide: https://trased.dev/docs/mcp
- API reference: https://trased.dev/docs/api
- Pricing: https://trased.dev/pricing (free for 100 browser minutes a month)
- MCP Registry name: `dev.trased/browser`

## What the agent sees

A page comes back as text in reading order. Things on one row share a line, and every
control the agent can use has an id in brackets:

```
# Sign in
[3 textbox Email]
[4 textbox Password]
[6 button Sign in] [7 Forgot your password?]
```

A link has no role word. The agent passes an id to `click` or `type`, and an id stays with
its control until the page loads a new document. Clicks are real mouse clicks, and the agent
is told when something is covering its target.

## Connect

The first time a client connects, it opens a Trased page where you sign in with Google
or an email link and press Allow. A free account is made the first time you sign in.
To connect with a key from https://trased.dev/dashboard, choose "Use an API key instead"
on that page.

**Claude Code**

```bash
claude mcp add --transport http trased https://api.trased.dev/mcp
```

Or add [`examples/claude-code.mcp.json`](examples/claude-code.mcp.json) to your project as `.mcp.json`.

**Claude on the web, desktop or phone**

Settings → Connectors → add a custom connector with the address above.

**Cursor**

Add [`examples/cursor.mcp.json`](examples/cursor.mcp.json) to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "trased": { "url": "https://api.trased.dev/mcp" }
  }
}
```

**VS Code**

Add [`examples/vscode.mcp.json`](examples/vscode.mcp.json) to `.vscode/mcp.json`:

```json
{
  "servers": {
    "trased": { "type": "http", "url": "https://api.trased.dev/mcp" }
  }
}
```

**Other clients**

Add a remote MCP server over HTTP with the address above. For a client that only runs
local commands:

```bash
npx mcp-remote https://api.trased.dev/mcp
```

A client that can't open a sign-in page can send the key as a header:
`Authorization: Bearer YOUR_API_KEY`.

## Tools

| Tool | What it does |
| --- | --- |
| `open` | Start a browser on a URL. Returns the session id and the page as text. Takes an optional `profile` name to start signed in. |
| `look` | What is on screen now: headings, text, and the controls with their ids. |
| `read` | The whole page as markdown, below the fold included. |
| `scroll` | Most of a screen down or up. Returns what came into view. |
| `find` | The lines anywhere on the page with all of your words, marked if above or below the screen. |
| `click` | A real mouse click on a control, by id. Returns the page afterwards. |
| `hover` | Move the mouse over a control without clicking, to open a menu or show hidden actions. |
| `drag` | Drag a control and drop it on another, or on words shown where it should go. |
| `type` | Replace a field's contents. Set `submit` to press Enter afterwards. |
| `select` | Choose an option in a dropdown by the words it shows. |
| `upload` | Give a file field a file from an http or https address. |
| `press` | Enter, Tab or Escape. |
| `navigate` | Go to another URL in the same session, keeping its cookies and sign-in. |
| `tab` | List the session's tabs, such as a sign-in popup, or switch to one. |
| `screenshot` | A PNG of the screen. Set `full_page` for the whole page. |
| `login` | Fill a sign-in or sign-up form without seeing the password. `fill` types the login your vault holds for the site; `create` makes and saves a new one. |
| `handoff` | Hand the browser to you for a step only you can do, in the conversation or by link. What you type is never shown to the agent. |
| `handoff_wait` | Wait for you to finish. Returns the moment you press Done. |
| `close` | End the session. The browser is destroyed. |

## Staying signed in

Give `open` a `profile` name. The session starts with the cookies and site storage the
last session with that name ended with, and saves them again when it closes. Sign in
once, and later sessions with the same profile are already signed in.

## Signing in without seeing the password

Go to the sign-in or sign-up page and call `login`. Any session works, with or without a
profile. `create` makes a strong password, saves it to your vault and types it. `fill`
types the login your vault holds for that site. The agent and the app it runs in never
see the password: Trased types it into the page and removes it from everything the
session returns. A login is only typed on the site it was saved for, on an https page,
into a password field.

Logins live in your [vault](https://trased.dev/vault), where you choose which agents may
use each one. An agent is an API key. A login an agent creates is open to that agent; a
login you add yourself is open to the agents you tick. When an agent has no login it may
use on a site, `login` answers with a link: open it, add the login or allow the agent,
and tell the agent to try again.

## When your agent needs you

Some steps are yours alone: signing in to an account of your own, approving a two-factor
prompt, solving a CAPTCHA. For these the agent calls `handoff` and steps back until you
are done.

- **In the conversation.** In a chat app that shows MCP Apps, such as Claude, a card
  appears in the chat. Press **Open the browser** and the agent's browser fills the view.
  Tap, type and scroll as you would on the site, then press **Done**.
- **By link.** Every hand-off also comes with a link. It opens the same browser in a tab
  on any device, signed in to your Trased account. The link stays good for 10 minutes.

The bar at the top always shows the real site's address. What you type goes to the site
and the agent can't see it; a password you type stays hidden from everything the agent
reads afterwards. You have 15 minutes with the browser. Press **Done** and the agent
carries on from the page you left. With a profile, the sign-in is saved at that moment.

## What Trased handles for the agent

- Cookie banners are accepted as pages load.
- Typed passwords and one-time codes are removed from everything the agent reads.
- Steps only you can do come to you as a hand-off, and the agent waits.
- Alert and confirm boxes are accepted, and the agent is told.
- Private network addresses are refused.
- Each session is its own browser, destroyed when it closes.

## Things to try

> Open news.ycombinator.com and tell me the top five stories.

> Go to our staging site, sign in with the test account, and check that the export
> button on Reports downloads a CSV.

> Take a full-page screenshot of our pricing page and tell me if anything overlaps.

## Not only MCP

The same browser has a REST API. One call turns a URL into markdown or a screenshot:

```bash
curl https://api.trased.dev/v1/capture \
  -H "Authorization: Bearer $TRASED_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com", "markdown": true}'
```

See the [API reference](https://trased.dev/docs/api).

## About this repository

This repository holds the public description of Trased's hosted MCP server: this guide,
[`server.json`](server.json) as published to the MCP Registry, client configuration
examples, an [OpenClaw skill](skills/trased/SKILL.md), and a
[Cursor plugin](cursor-plugin/) that adds the server and a skill for using it. The
service itself runs at `api.trased.dev`. The files here are under the [MIT licence](LICENSE).

Questions and problems: founders@trased.dev, or open an issue here.

- [Privacy policy](https://trased.dev/privacy-policy)
- [Terms](https://trased.dev/terms)
