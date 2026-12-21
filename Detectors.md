# Detectors

Detectors run in channels where `watch` is True. Each one has a **permit** and a **window**:

- `<name>Permit`: the most incidents allowed within `<name>Seconds`. One more is banned.
- `-1` (the default for every permit) turns the detector off.
- `<name>Seconds`: the window, in seconds.

Example: `floodPermit 5` with `floodSeconds 10` lets a user send 5 lines in 10 seconds. The 6th line
is judged.

## Detectors that are built

| Detector | Default window | Counts |
|---|---|---|
| `flood` | 10 s | lines by one user |
| `slowFlood` | 120 s | lines by one user over a long window |
| `repeat` | 60 s | similar lines by one user |
| `slowRepeat` | 600 s | similar lines by one user over a long window |
| `massRepeat` | 60 s | different users sending a similar line |
| `spread` | 60 s | channels one user sends a similar line to |
| `caps` | 30 s | mostly-capitals lines by one user |
| `highlight` | 30 s | lines by one user that name many nicks |
| `ctcp` | 30 s | channel CTCPs by one user |
| `notice` | 30 s | channel notices by one user |
| `cycle` | 60 s | joins by one user@host |
| `nickChange` | 60 s | nick changes by one user@host |
| `joinSayLeave` | 300 s | quick join, speak and leave rounds by one user@host |
| `similarNick` | 30 s | joining users with similar nicks |
| `similarHost` | 30 s | joining users with the same host |
| `similarName` | 30 s | joining users with similar real names |
| `lethal` | 60 s | lines by one user that match `lethalPatterns` (0: one line) |

`clonePermit` is separate. It counts users from one IP among those joining.

## Defence mode

`defencePermit` counts incidents in a channel within `defenceSeconds`. When the count goes over the
permit, the channel enters defence mode for `defenceDuration` seconds. In defence mode, every permit
drops by `defenceReduction`. Use it to tighten a channel during an attack.

## Who is never judged

- IRC operators, services, the bot itself, exempt addresses, channel owners, admins, ops and halfops.
- Listed bot accounts (`botAccounts`).
- Registered users, unless `exemptRegistered` is False.
- Voiced users, unless `exemptVoiced` is False.

## Action on a detection

A detection bans the user through the normal ban path (a network GZLINE for the IP), and writes the
incident to the record and to `operChannel`. When the ban is skipped only because the address is
exempt, `operChannel` and `chanlog` say so, once per channel and address in 10 minutes.

A user who has already quit cannot be banned, because the server no longer gives an address. So
`joinSayLeave` only bans rounds that end with a PART.

## Lethal patterns

`lethalPatterns` is a comma-separated list of texts, matched in any case. A line that contains one of
them counts for the `lethal` detector. Empty (the default) means the detector judges nothing.

## Setting a detector up

```
@config plugins.OperGuard.watch.#chan True
@config plugins.OperGuard.floodPermit.#chan 5
@config plugins.OperGuard.floodSeconds.#chan 10
```

Test on one channel first. Watch `chanlog #chan` for a few days before you add more permits.

## Not built yet

`raid`, `groupFlood`, `repeatChars` and `mojibake` have settings but no detection code. See [[Status]].
