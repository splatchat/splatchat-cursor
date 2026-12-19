---
name: splatchat-connect
description: Connect Cursor to Splatchat. Use when installing the plugin, signing in, checking the connection or choosing scopes.
---

# Connect to Splatchat

Splatchat's MCP server is Streamable HTTP at `https://mcp.splatchat.com/mcp`. Don't use any other URL.

## Install and sign in

1. Install **Splatchat** from the Cursor Marketplace, or use the Add to Cursor button at [splatchat.com/docs/mcp](https://splatchat.com/docs/mcp#cursor).
2. The first time a Splatchat tool runs, Cursor opens splatchat.com. Sign in, check the access it asks for and choose Allow.
3. To disconnect, open [Workspace](https://splatchat.com/workspace?tab=keys) and choose Disconnect next to Cursor under Connected apps.

A sign-in gives the `characters`, `sessions` and `memory` scopes (the user's characters, chat and memory) unless the app asks for more. Other tools, such as knowledge bases and meetings, need their own scopes: the app can ask for them at sign-in, or the user can use an API key. The user creates one in [Workspace](https://splatchat.com/workspace?tab=keys) with the scopes the job needs, and Cursor sends it as `Authorization: Bearer pk_…` in the `splatchat` server's `headers`.

## Check the connection

Call `list_characters`. It lists public characters, so any reply means the connection works.

A 401 means the sign-in expired or the app was disconnected: sign in again. A 403 means the sign-in or key lacks the scope the tool needs: use a key with that scope.

## Scopes

A default sign-in covers the first three rows. The rest need that scope, asked for at sign-in or on an API key.

| Scope | For | Tools |
| --- | --- | --- |
| `characters` | Create and inspect characters | `list_characters`, `get_character`, `create_character`, `start_avatar_training`, `get_avatar_status` |
| `sessions` | Text chat | `chat`, `list_sessions` |
| `memory` | What a character remembers | `read_memories`, `write_memory`, `delete_memories` |
| `kb` | Knowledge bases | `list_kb_documents`, `get_kb_document`, `add_kb_document`, `upload_kb_document`, `delete_kb_document`, `search_kb` |
| `bots` | Meetings | `join_meeting`, `leave_meeting`, `get_meeting_bot`, `list_meeting_bots`, `get_bot_recording`, `get_bot_deliverables` |
| `broadcasts` | Live streams | `start_broadcast`, `stop_broadcast`, `get_broadcast`, `list_broadcasts`, `send_broadcast_chat` |
| `clips` | Talking clips | `create_clip`, `get_clip`, `list_clips` |
| `embeds` | Website widgets | `list_embed_tokens`, `create_embed_token`, `update_embed_token`, `delete_embed_token` |
| `x` | A character's X account | `x_status`, `x_post`, `x_reply`, `x_quote`, `x_read_mentions`, `x_search`, `x_send_dm`, `x_like`, `x_follow`, `x_observe` |

## Rules

- Ask the user before meetings, broadcasts, clips and X posts: they spend credits or reach other people.
- Characters say they are an AI in meetings, broadcasts and posts. Don't try to hide that.
- For meetings, use `splatchat-meeting-bot`.
