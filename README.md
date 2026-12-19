# Splatchat for Cursor

The Cursor plugin for [Splatchat](https://splatchat.com). Splatchat characters are AI characters with a face, a voice and a personality. Signed in, Cursor's agent can find your characters, chat with them and manage what they remember. With more scopes, or a Splatchat API key, it can also manage knowledge bases, send characters into video meetings, and run their broadcasts, clips, website widgets and X accounts.

## Install

1. Install **Splatchat** from the Cursor Marketplace, or add this repository as a plugin.
2. The first time a Splatchat tool runs, Cursor opens splatchat.com. Sign in, check the access it asks for and choose Allow.

To disconnect, open [Workspace](https://splatchat.com/workspace?tab=keys) and choose Disconnect next to Cursor under Connected apps.

## Connection

| | |
| --- | --- |
| MCP URL | `https://mcp.splatchat.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with your Splatchat account |
| Docs | [splatchat.com/docs/mcp](https://splatchat.com/docs/mcp) |

```json
{
  "mcpServers": {
    "splatchat": {
      "url": "https://mcp.splatchat.com/mcp"
    }
  }
}
```

A sign-in gives the `characters`, `sessions` and `memory` scopes unless the app asks for more. For the other tools, create an API key in [Workspace](https://splatchat.com/workspace?tab=keys) with the scopes you need and send it as `Authorization: Bearer pk_…` in the server's `headers`.

## Skills

- `splatchat-connect`: install, sign in, check the connection and pick scopes.
- `splatchat-meeting-bot`: send an `avatar_ready` character into a video meeting and collect the notes (needs an API key with `bots`).

## Safety

- Anyone who can use this connection can send characters into meetings and post from a character's X account. Ask the user before those actions.
- Characters join meetings as `Name (AI)` and say they are an AI.

## License

MIT
