# Audit of `/serverstats`

Three separate audits checked an early build on 26/12/2026: one for correct data, one for the code and one for whether it did its job. None was run on a phone.

| Audit | Major | Minor | Notes |
|---|:---:|:---:|:---:|
| Data | 5 | 16 | 7 |
| Code | 4 | 14 | 2 |
| Goal | 2 | 13 | 5 |

All 11 major findings were fixed. The main ones:

- Missing details could show as 0. They now say "Not available" or "Not loaded yet".
- Some channels were wrongly described as open to administrators only.
- Last-message dates could be out of date.
- Keeping a result rewrote the whole settings file. Kept results now have their own file.
- Sending a very large result froze the app. It's now built in small pieces.
- Long text was cut off with no way to see the rest.

Three smaller findings are only partly fixed. They're covered under [known limits](STATUS.md#known-limits).
