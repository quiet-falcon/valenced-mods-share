# Commands

Every command in Message Presets 1.13.1-share and its options.

## Rules for every command

1. **Results are private.** They open in a sheet only you can see. Posting always takes a tap.
2. **Same buttons.** Keep on top, then Copy and Export.
3. **Requests are kept low.** The plugin uses Discord's own request module, spaces requests out, and stops at the first "slow down". It never handles the account token.
4. **No automatic actions on people.**
5. **Only data your account can legitimately see.**
6. **Colour never carries meaning by itself.** Labels and words do.

## Commands

| Command | Options | Notes |
|---|---|---|
| `/scan` | `user:` · `show:last` | Or tap Reply on a message first |
| `/scanchannel` | `count:` 200 (default), 500, 1000, `loaded`, `new`, `last` | Older messages load 100 at a time, one request a second |
| `/scanmembers` | `show:last` | Only members already loaded, so no requests |
| `/live` | `do:show` · `do:off` | On its own, switches on or off for this server |
| `/results` | none | Newest 10 until Discord restarts. Keep saves one on the phone |
| `/tldr` | `count:` `1h`, `3h`, 200, 500, 1000, `loaded`, `new`, `last` · `from:` | Default is unread, otherwise the last 200. Up to 1,000 messages. On the phone only |
| `/tldrsum` | `style:` summary, greentext · tone · length · `count:` · `from:` | Tones: nonchalant (default), roast, unhinged, wholesome, hype, anchor |
| `/farmscan` | `count:` as `/scanchannel` · `min:` lowest % listed, default 40 | Shows the reasons for each score |
| `/ledger` | none | Verdicts are only ever set by you |
| `/find` | `keywords:` · `from:` · `since:` · `has:` · `names:off` · `regex:true` | Whole words, any keyword. Loaded messages first, then a button for the whole channel |
| `/serverstats` | `view:` · `role:` · `show:last` | Opens with 0 requests. Each button shows its cost |

## `/serverstats` views

Overview, Roles, Who has each role, Permissions, Channels, Voice, People, Extras, My access, Moderator data.

- The first screen shows Overview facts, then a row for each view.
- Long lists show 25 rows, then **Show more**.
- Moderator data only appears when your account has the permission.
- Private voice is off until it's switched on in settings.
- `/serverstats` has its own 10 recent places in `/results`.

## AI recaps

`/tldrsum` works without a key. For AI-written recaps, add your own NVIDIA key in the plugin's settings. The messages being summed up are then sent to NVIDIA. Never share your key.

## Sending results

Export → Send posts straight away, so pick a private channel in settings first.
