# Braiv

More than 100,000 creators use Braiv to dub and translate video, add text-to-speech voiceover, and publish finished videos.

This repository is a thin plugin for Braiv's hosted Model Context Protocol server at `https://mcp.braiv.co/mcp`. Once connected, an agent can import a video, start dubs, cut shorts, generate thumbnails and titles, synthesize speech with a voice you have already cloned, and draft, schedule, or publish to YouTube, TikTok, Instagram, LinkedIn, and X. There is nothing to run on your machine, and no API key to paste. The assistant can show you a draft before it publishes.

You sign in with OAuth 2.1 (PKCE and dynamic client registration), using the same Braiv account you use in [Braiv Studio](https://app.braiv.co). Connect with your Braiv account on any plan. Usage comes from your normal Braiv credits. API keys for direct API access need a Pro plan or above.

Clients that should not run AI video or audio generation can use the limited endpoint at `https://mcp.braiv.co/claude`. Sign-in is the same. That endpoint leaves those generation tools out.

- Product: [braiv.co](https://www.braiv.co) · [braiv.co/mcp](https://www.braiv.co/mcp)
- Setup docs: [docs.braiv.co/public-api/guides/mcp](https://docs.braiv.co/public-api/guides/mcp/)

## Install in Cursor

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=braiv&config=eyJ1cmwiOiJodHRwczovL21jcC5icmFpdi5jby9tY3AifQ==)

The button uses Cursor's documented MCP install link. If the image does not open Cursor, paste this deeplink into a browser on a machine with Cursor installed:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=braiv&config=eyJ1cmwiOiJodHRwczovL21jcC5icmFpdi5jby9tY3AifQ==
```

### From the Cursor Marketplace

Once the plugin is listed, install **Braiv** from the Cursor Marketplace (Customize → MCP, or [cursor.com/marketplace](https://cursor.com/marketplace)). Enable it, then complete the Braiv sign-in when Cursor prompts you. If you belong to a team, pick Personal or a team workspace on the picker.

### Manual setup

If you prefer to add the server yourself, put this in `~/.cursor/mcp.json` or your project `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "braiv": {
      "url": "https://mcp.braiv.co/mcp"
    }
  }
}
```

Enable the server, then complete Braiv sign-in. Start a new chat if an older session still shows a cached tool list.

## Install in Claude Code

From the CLI (if your Claude Code build supports remote HTTP add):

```bash
claude mcp add --transport http braiv https://mcp.braiv.co/mcp
```

Or add this to a project or user `.mcp.json`. Use `type: "http"` (not `streamable-http`) — that is the documented Claude Code value for Streamable HTTP:

```json
{
  "mcpServers": {
    "braiv": {
      "type": "http",
      "url": "https://mcp.braiv.co/mcp"
    }
  }
}
```

For the limited endpoint that leaves out AI video and audio generation, use `https://mcp.braiv.co/claude` in place of `https://mcp.braiv.co/mcp`. Complete Braiv sign-in when the client opens it.

## Install in Cline

Cline connects to the hosted server. There is no local process and no API key. Use Streamable HTTP and sign in with OAuth. Leave the OAuth client id empty so Braiv can register the client dynamically.

### Remote Servers

1. In the Cline panel, open **MCP Servers**.
2. Open the **Remote Servers** tab.
3. Set **Server Name** to `braiv`.
4. Set **Server URL** to `https://mcp.braiv.co/mcp`.
5. Set **Transport Type** to **Streamable HTTP** (not legacy SSE).
6. Add the server and complete Braiv sign-in when the browser opens.

### Settings file

IDE extensions: MCP Servers → **Configure** → **Configure MCP Servers**.

Cline CLI: edit `~/.cline/data/settings/cline_mcp_settings.json`, or the file named by `CLINE_MCP_SETTINGS_PATH`.

```json
{
  "mcpServers": {
    "braiv": {
      "type": "streamableHttp",
      "url": "https://mcp.braiv.co/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

`type` must be `streamableHttp`. If it is missing, Cline uses legacy SSE and the connection fails.

### CLI

```bash
cline mcp install braiv --transport http https://mcp.braiv.co/mcp
```

Start a new task if an older session still shows a cached tool list.

## Install in VS Code

Requires a recent VS Code with Copilot Agent / MCP support. Use Command Palette → **MCP: Add Server**, choose HTTP, and enter `https://mcp.braiv.co/mcp`, or put this in workspace `.vscode/mcp.json` or the user MCP config (**MCP: Open User Configuration**). The root key is `servers`, not `mcpServers`:

```json
{
  "servers": {
    "braiv": {
      "type": "http",
      "url": "https://mcp.braiv.co/mcp"
    }
  }
}
```

On first use, VS Code opens a browser for OAuth. Use Agent mode in Copilot Chat so tools are available.

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/braiv/mcp
```

Then run `/mcp auth` and sign in with your Braiv account.

## What you can ask

Replace the placeholders and start with “Use Braiv to”:

- Use Braiv to import [YouTube URL] and dub it into Spanish and Portuguese. Tell me the credit cost before you start.
- Use Braiv to make shorts from [video title] and summarize what each clip covers.
- Use Braiv to generate a thumbnail for [video title] using my saved character and Brand Voice.
- Use Braiv to write a title and description and generate a thumbnail for [video title] in one go.
- Use Braiv to list my voice clones, then read this script aloud in my voice: [script].
- Use Braiv to draft posts for [video title] on YouTube, TikTok, Instagram, LinkedIn, and X. Show me the drafts before you publish.

Long-running work (imports, dubs, shorts, thumbnails) runs as jobs. The agent can quote the credit cost first, then poll until the job is ready. Finished files land in your Braiv library.

## What it does not do

The server does not edit a timeline frame by frame. For that, use [Braiv Studio](https://app.braiv.co).

## Plans and credits

Connect with your Braiv account on any plan. Usage comes from your normal Braiv credits. API keys for direct API access need a Pro plan or above. See [braiv.co/pricing](https://www.braiv.co/pricing).

## Plugin layout

- `plugin.json` — Agent Plugins manifest (portable)
- `.cursor-plugin/plugin.json` — Cursor marketplace manifest, including the logo path
- `mcp.json` — remote Streamable HTTP server at `https://mcp.braiv.co/mcp`
- `gemini-extension.json` — Gemini CLI extensions gallery manifest
- `assets/logo-512-light.png` — icon used by marketplace manifests (512×512, light background). `assets/logo.png` is the official play-drop mark (1024×1024, transparent); `assets/logo-512.png`, `assets/logo-400-light.png`, and `assets/logo.svg` are also included
- `LICENSE` — MIT, Braiv Tech Pty Ltd

The plugin is licensed MIT. That covers these files only, not the hosted Braiv service.

## Listings

Braiv is listed on the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=co.braiv) as `co.braiv/mcp`, and on [Glama](https://glama.ai/mcp/connectors/co.braiv/mcp):

[![Braiv MCP connector](https://glama.ai/mcp/connectors/co.braiv/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/co.braiv/mcp)

## Support

Questions: [ben@braiv.co](mailto:ben@braiv.co) · [braiv.co](https://www.braiv.co)

Privacy: [braiv.co/privacy-policy](https://www.braiv.co/privacy-policy)

Terms: [braiv.co/terms-of-use](https://www.braiv.co/terms-of-use)
