---
name: "message-presets-commands"
description: "Write paste-ready Message Presets commands (dariuss.message-presets) for Add commands from the clipboard. Use whenever the user wants a new slash command, preset, canned reply, rule citation or fill-in message for Discord."
---

# Message Presets commands

The Valenced plugin **Message Presets** (`dariuss.message-presets`) turns saved messages into slash commands. The fastest way to add commands is one JSON line that the user copies and pastes in via **Message Presets → Add commands from the clipboard**. Give that line, not a list of fields to type by hand.

If a request needs something the plugin can't do (calculations, data the fill-ins don't give, new buttons), say so in one line. Never pretend settings alone can do it.

## The import format

One line, no line breaks outside the strings:

```
{"plugin":"message-presets","version":1,"presets":[ PRESET, PRESET ]}
```

Each preset has every field below. Missing fields fall back to defaults, but giving them all avoids surprises:

| Field | Value |
|---|---|
| `key` | Stable id, use the name (`"whois"`) |
| `name` | Command name: lowercase letters, numbers, `-` and `_`, up to 32 characters. A preset with the same name replaces the existing one |
| `description` | Plain text shown in the slash list. No markdown: `**` shows as stars |
| `group` | Sorts the settings list, e.g. `"Server Rules"`, `"Mod tools"` |
| `messages` | Array of strings, each up to 2,000 characters. Use `\n` for new lines and `\"` for quotes |
| `mode` | `"random"` (one message at random) or `"all"` (every message in order) |
| `action` | `"private"` (sheet only the user sees, the default since 1.1.0), `"chatbar"` (put in chat bar to edit), `"send"` (send straight away) |
| `reply` | `true` answers the message the user tapped Reply on |
| `enabled` | `true` |
| `silent` | `true` sends like `@silent` |
| `inputName` | Name of a plain `{input}` box, usually `"text"` |
| `required` | Option names that must be filled, e.g. `["reason"]` |
| `places` | Server IDs (or `"dms"`) where it shows; `[]` = everywhere |
| `media` | GIFs: `[{"kind":"gif","url":"…","preview":"…"}]`. Photos can't go in an import |
| `mediaMode` | `"all"` or `"random"` |

## Fill-ins

Put these inside messages. `\{` keeps a literal brace.

- Boxes the command asks for: `{input}`, `{input:reason}`, `{user}`, `{user:target}`
- You: `{me}` (mention), `{username}`
- Place and time: `{channel}`, `{date}`, `{time}`, `{timestamp}` or `{timestamp:R}` (shows in everyone's own time zone)
- Random: `{random:hi|hello|hey}`
- The replied message: `{replyto}` (mention), `{replyname}`, `{replytext}`
- About who the user replied to (1.1.0+): `{replyid}`, `{replycreated}` (DD/MM/YYYY), `{replyage}` ("3 days"), `{replyjoined}`, `{replynew}` (⚠ under 7 days), `{replylink}`
- Profile (1.2.0+): `{replyusername}`, `{replydisplay}`, `{replynick}`, `{replybot}`, `{replyavatar}`, `{replyserveravatar}`, `{replybanner}`, `{replybio}`, `{replypronouns}`, `{replyroles}`, `{replytimeout}`, `{replyposted}`

When a message uses any of the account or profile fill-ins (the 1.1.0+ and 1.2.0+ groups) and the user hasn't tapped Reply, the plugin says "Tap Reply…" instead of running, so set `reply` to `false` for look-up commands like `/whois`.

## Choosing settings

- Look-ups and notes for the user only: `"action":"private"`, `"reply":false`
- Rule citations and warnings to a person: `"action":"chatbar"`, `"reply":true`, so the user sees it before it goes out
- Fun or GIF commands the user is happy to post straight away: `"action":"send"`
- One server only: `"places":["YOUR_SERVER_ID"]`

Rule wording for citations is `**R<n>** (short reason)`, using your own server's rule numbers. Use `-# ` for small text.

## Reserved names

The 11 built-in command names, such as `scan`, `find` and `tldr`, are taken. A preset with one of these names hides the built-in command, so pick another name unless the user asks for that.

## Before handing it over

1. Check the JSON parses (run it through `JSON.parse` or `python3 -c 'import json,sys;json.loads(sys.stdin.read())'`).
2. Check every message is under 2,000 characters after typical fill-ins.
3. Give the line in one code block, then three steps: copy → Message Presets → Add commands from the clipboard.
4. Say in one line how to use it, e.g. "tap Reply on their post, type `/whois`".

Keep the reply phone-sized and never rely on colour alone.

## Example

Example request: "make a /warn11 that cites rule 11 to who I reply to"

```
{"plugin":"message-presets","version":1,"presets":[{"key":"warn11","name":"warn11","description":"R11: no Telegram/Zangi in bio","group":"Server Rules","messages":["{replyto} **R11** (no Telegram or Zangi links or numbers in your bio). Please remove it."],"mode":"random","action":"chatbar","reply":true,"enabled":true,"silent":false,"inputName":"text","required":[],"places":[],"media":[],"mediaMode":"all"}]}
```