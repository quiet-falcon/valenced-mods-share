# Changelog

Changes to Message Presets (`dariuss.message-presets`) since the public 1.0.0. Newest first. Dates are DD/MM/YYYY; "by" means the exact day wasn't recorded.

## 1.13.1 (26/12/2026)
- `/serverstats` gets its own 10 recent places in `/results`, so it can't push a scan out.

## 1.13.0 (26/12/2026)
- New: `/serverstats`, an X-ray of the current server.
- Private voice is built, but off until switched on in settings.

## 1.12.0 (15/12/2026)
- New: `/find`, a keyword search that covers embeds, forwarded messages, file names and people's names.
- **Search whole channel** button, plus an optional `regex:true` mode.

## 1.11.1 (15/12/2026)
- Fixed: some bot phrases weren't being read.
- Added: **Search a bot phrase here**, with a Deep check for each phrase.
- Added: a **Low** section, so people under 40% can be listed.

## 1.11.0 (15/12/2026)
- New: `/farmscan`, `/ledger`, and farm alerts in `/live`.
- Better farm rule in `/scanchannel`, with a pointer to `/farmscan`.
- Settings for where results are sent.

## 1.10.0 (14/12/2026)
- New: `/tldrsum`, as a summary or greentext, in six tones. Uses templates, or NVIDIA NIM when a key is set.

## 1.9.0 (by 14/12/2026)
- New: `/tldr`, an on-device summary of up to 1,000 messages.

## 1.8.0 (by 14/12/2026)
- Channel posts became readable, with tappable links.
- The CSV became an `.xlsx` formatted for a phone.

## 1.7.0 (by 14/12/2026)
- Added **Open in Sheets** and a Spreadsheet channel setting.

## 1.6.0 (by 14/12/2026)
- New: `/results`, **Keep** and **Delete**.
- Added `count:last` and `show:last` to reopen a command's last result.
- Copy as spreadsheet and Share on every scan.

## 1.4.0 (by 13/12/2026)
- New: `/scanmembers`, and `count:new` for `/scanchannel`.
- `/live` checks joins, and notices flagged posts being edited or deleted.
- Farm checks compare when the accounts were made.

## 1.3.0 (by 13/12/2026)
- New: `/scan`, `/scanchannel` and `/live`.

## 1.2.0 (by 13/12/2026)
- 12 profile fill-ins, including avatar, banner, bio, pronouns, roles and timeout.

## 1.1.0 (by 13/12/2026)
- New "Only show it to me" option for any command.
- 6 fill-ins about the person replied to, including account age. They power the `/whois` preset.

## 1.0.0 (public, by dariussbezy)
- The base: custom slash commands with saved messages, GIFs, photos and fill-ins.
