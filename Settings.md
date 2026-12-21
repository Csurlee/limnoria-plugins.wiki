# Settings

All settings live under `plugins.OperGuard.`. **Global** settings take one value for the whole
bot. **Channel** settings can be set per channel: `@config plugins.OperGuard.<name>.#chan <value>`.
Lists are space-separated unless noted.

## Networks and reporting

| Setting | Scope | Default | What it does |
|---|---|---|---|
| `networks` | global | empty | Networks where the bot is an IRC operator and OperGuard may act. Empty: nothing happens. |
| `operChannel` | global | empty | Where automatic actions are reported. Empty: no report. |
| `autoBan` | global | False | Turns a Shild or SpamGuard kick by this bot into a network-wide GZLINE. |
| `autoBanDuration` | global | `1h` | Length of automatic bans. |
| `autoBanReasons` | global | `SpamGuard:` `SHILD:` | Kick reason prefixes that count as a spam kick. |
| `exempt` | global | `127.0.0.0/8` | IPs or networks never banned, killed or shunned. |
| `historyKeepDays` | global | -1 | Delete ended history entries after this many days. -1 keeps them. |
| `botAccounts` | global | empty | `network/servicesaccount=account` pairs. Owner accounts are refused. |

## Invites and channel state

| Setting | Scope | Default | What it does |
|---|---|---|---|
| `acceptInvites` | global | False | Join any channel anyone invites the bot to, on listed networks. |
| `inviteRegisteredOnly` | global | False | Accept an invite only to a channel registered with services (mode +r). |
| `inviteMinUsers` | global | 0 | Fewest users a channel needs for an invite to be accepted. 0: no minimum. |
| `inviteDays` | global | 7 | A user who is not a bot admin may invite me once in this many days. 0: no limit. |
| `raidOnJoin` | global | True | In a channel I join by myself, switch SpamGuard and its raid detector on, and back off when I leave. See [[Invites-and-Attacks]]. |
| `raidOnPermit` | global | 7 | *Not active yet.* The raid permit to set in a channel I join by myself, if it was off. |
| `groupFloodOnPermit` | global | 7 | *Not active yet.* The group flood permit to set in a channel I join by myself, if it was off. |
| `selfOp` | channel | True | Give myself op on joining (SAMODE). Set False for invited channels. |
| `invited` | channel | False | Set by the bot on a channel it joined because it was invited. A kick there is final. |
| `greeted` | channel | False | Set by the bot once it has introduced itself in an invited channel. |
| `unwanted` | channel | False | Set by the bot when kicked. It does not rejoin on its own. An invite clears it. |

## Attacked channels and proxies

| Setting | Scope | Default | What it does |
|---|---|---|---|
| `attackJoin` | global | False | Join, uninvited, a channel that suddenly fills with users. Leave when quiet. |
| `attackUsers` | global | 15 | This many new users make an attack. |
| `attackSeconds` | global | 30 | ...when they arrive within this time. |
| `attackLeaveAfter` | global | 600 | Leave an attacked channel after this many quiet seconds. |
| `proxyCheck` | global | False | Port-scan the public IP of each new connection for open proxies. Reports only. |
| `proxyPorts` | global | 1080 3128 8080 8118 23 | TCP ports the proxy check tries. |

## Detector control

| Setting | Scope | Default | What it does |
|---|---|---|---|
| `watch` | channel | False | Run the spam detectors in this channel. |
| `clonePermit` | channel | -1 | Most users from one IP among those joining. -1: off. |
| `defencePermit` | channel | -1 | Incidents allowed within `defenceSeconds`; one more starts defence mode. -1: off. |
| `defenceSeconds` | channel | 120 | Window for `defencePermit`. |
| `defenceDuration` | channel | 600 | How long defence mode lasts. |
| `defenceReduction` | channel | 1 | How much every permit drops during defence mode. |
| `exemptRegistered` | channel | True | Never judge users logged in to services. |
| `exemptVoiced` | channel | True | Never judge voiced users. |

Each detector has a permit `<name>Permit` (-1 is off) and a window `<name>Seconds`. The detector names and
their default windows are in [[Detectors]].

## Detector tuning

| Setting | Scope | Default | What it does |
|---|---|---|---|
| `repeatSimilarity` | channel | 85 | Percent two lines must match to count as the same line. |
| `repeatMinLength` | channel | 6 | Shorter lines never count as repeats. |
| `joinSimilarity` | channel | 80 | Percent two nicks or real names must match to count as similar. |
| `capsPercent` | channel | 70 | Share of capital letters that makes a line a capitals line. |
| `capsMinLength` | channel | 10 | Fewest letters before capitals are judged. |
| `highlightNicks` | channel | 5 | Nicks named in one line that make it a highlight line. |
| `joinSayLeaveStay` | channel | 30 | Leaving within this many seconds of joining, after speaking, is one round. |
| `lethalPatterns` | channel | empty | Comma-separated texts (any case) counted by the `lethal` detector. |
| `repeatCharsRun` | channel | 10 | *Not active yet.* Run of one repeated character that makes a line count for `repeatChars`. |
| `mojibakeScore` | channel | 2 | *Not active yet.* Garbled-encoding score at which a line counts for `mojibake`. |

## Connection-based features

These read the server's connect notices and oper notices. See [[Connections-and-Audit]].

| Setting | Scope | Default | What it does |
|---|---|---|---|
| `connectKeepDays` | global | 14 | Keep the connect log this many days. -1: keep it for ever. Written only while a connect-based feature is on. |
| `evasionAction` | global | off | Ban evasion: `off`, `report` or `ban`. |
| `evasionDays` | global | 30 | How many days back a ban counts for evasion. |
| `evasionSimilarity` | global | 80 | Percent two nicks must match to be alike. |
| `subnetPermit` | global | -1 | Most different public IPs of one /24 (IPv6 /64) that may connect within `subnetSeconds`. -1: off. |
| `subnetSeconds` | global | 60 | Window for `subnetPermit`. |
| `subnetAction` | global | report | `report` or `ban`. |
| `subnetBanDuration` | global | `15m` | Length of a subnet ban. |
| `campaignPermit` | global | -1 | Most different hosts that may send a similar line within `campaignSeconds`. -1: off. |
| `campaignSeconds` | global | 120 | Window for `campaignPermit`. |
| `campaignChannels` | global | 2 | Fewest watched channels the lines must come from. |
| `spamfilterAction` | global | suggest | `off`, `suggest` or `add`. |
| `spamfilterMinLength` | global | 20 | Shorter campaign texts never become a spamfilter. |
| `audit` | global | False | Keep and report oper-ups, kills, server bans and spamfilters. |
| `auditOpers` | global | empty | Expected oper blocks. An oper-up of any other block is flagged. Empty: not checked. |

## Settings that exist but do nothing yet

The four detectors `raid`, `groupFlood`, `repeatChars` and `mojibake` have settings (`<name>Permit`,
`<name>Seconds`, `repeatCharsRun`, `mojibakeScore`, `raidOnPermit`, `groupFloodOnPermit`), but no detection
code reads them yet. Setting them has no effect. See [[Status]].
