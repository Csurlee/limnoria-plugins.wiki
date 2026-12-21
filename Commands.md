# Commands

All commands are for **IRC operators** unless noted. Replies that show an IP go to `operChannel`
when asked there, otherwise privately.

Durations look like `30m`, `2h`, `7d`.

## Network bans

| Command | Syntax | Does |
|---|---|---|
| `operban` | `operban <nick> [duration] [reason]` | GZLINE on the nick's IP, network-wide. |
| `opershun` | `opershun <nick> [duration] [reason]` | SHUN the nick's IP network-wide. |
| `operkill` | `operkill <nick> [reason]` | KILL: disconnect the user from the network. No ban. |
| `unoperban` | `unoperban <ip or nick>` | Remove a GZLINE, by IP or by the nick I set it for. |
| `operunban` | `operunban <nick or ip>` | The same as `unoperban`. |
| `unopershun` | `unopershun <ip>` | Remove a SHUN. |

## Channel help

| Command | Syntax | Who | Does |
|---|---|---|---|
| `unkline` | `unkline <nick>` | Channel op (ask in private) | Lifts an automatic ban the bot set for a user of a channel you are op in. |
| `chanlog` | `chanlog <#channel> [lines]` | IRC operators | What I did in a channel: invites, joins, kicks, bans. 10 lines by default, 30 at most. |

## The record

| Command | Syntax | Does |
|---|---|---|
| `operlist` | `operlist` | Active bans and shuns, newest first. |
| `opersearch` | `opersearch <text>` | All entries whose nick, mask or reason match. |
| `opershow` | `opershow <id>` | One entry and its notes. |
| `opernote` | `opernote <id> <text>` | Add a note to an entry. |
| `operexpire` | `operexpire <id> <duration>` | Let an active ban or shun run that long from now. |
| `operlift` | `operlift <id>` | Remove an active ban or shun. |

## Oper audit and who-is

| Command | Syntax | Does |
|---|---|---|
| `operaudit` | `operaudit [lines]` | What other operators did, from server notices. Needs `audit` on. 10 lines by default, 30 at most. |
| `operwho` | `operwho <nick or ip>` | Other nicks, idents and services accounts seen from the same IP or its /24 (IPv6 /64), and the bans on those IPs. Private reply. |

## Example

```
operban spammer1 7d advertising in several channels
opershow 42
opernote 42 same host as spammer2, confirmed by ops
operexpire 42 1d
operlift 42
```

## Notes

- The caller must be an IRC operator at the time of the command. Anyone else gets "only IRC operators can use this."
- `operban` and `opershun` refuse an exempt address and say so ("... is on the exempt list"). Nothing is sent.
- `operlift` and `unoperban` send the server removal and note it in the record. Check `operlist` afterwards to confirm.
- `operexpire` and `operlift` refuse entries that are already lifted, and `operexpire` refuses KILL entries, since a KILL has no ban to extend.
- The notice texts for kills, server bans and spamfilters are matched by keyword. See [[Status]].
