# Connections, evasion, floods, campaigns and audit

These features read the server's own notices. The bot asks for the snomasks they need when it joins
`operChannel`: `c` for connects, and `bkOsS` for the audit. All are off or report-only by default. The
connect log (`connectKeepDays`, 14) is only written while one of these features is on.

## Ban evasion

`evasionAction` (`off`, `report`, `ban`), `evasionDays` (30), `evasionSimilarity` (80).

A new connection from the /24 (IPv6 /64) of a GZLINE that no operator lifted, with the same non-generic
ident or a nick like the banned one, is evasion. The subnet alone, a generic ident alone or a like nick
alone never match.

- `report` tells `operChannel`.
- `ban` also bans the new IP only, through the same guards as every other automatic ban.

## Subnet connect flood

`subnetPermit` (-1, off), `subnetSeconds` (60), `subnetAction` (`report`), `subnetBanDuration` (`15m`).

More than `subnetPermit` different public IPs of one /24 (/64) within the window is a flood. Exempt
addresses, private addresses and clients logged in to services are not counted. `report` tells the oper
channel. `ban` bans the whole subnet for `subnetBanDuration`, as one entry, never wider than /24 (/64).
No subnet ban is sent when the subnet holds an exempt address.

## Campaign across channels

`campaignPermit` (-1, off), `campaignSeconds` (120), `campaignChannels` (2).

A similar line from more than `campaignPermit` hosts, in at least `campaignChannels` watched channels, is
a campaign. Every host goes through the normal ban path. One host in many channels is the `spread`
detector instead. See [[Detectors]].

## Spamfilter from a campaign

`spamfilterAction` (`off`, `suggest`, `add`; default `suggest`), `spamfilterMinLength` (20).

- `suggest` tells `operChannel` the exact line to add, for example `SPAMFILTER add -simple cpnN block - - <text>`.
- `add` sends that line to the server, once per text per hour. Remove it with `SPAMFILTER del` and the same arguments.

Text that is shorter than `spamfilterMinLength`, over 200 characters, holds `*` or `?`, or holds a control
character is never used.

## Open-proxy check

`proxyCheck` (False), `proxyPorts` (1080 3128 8080 8118 23).

The bot tries each port on each new public IP, once an hour at most. A hit is reported to `operChannel`.
An open port is not proof of a proxy, so nothing is banned. Private and `exempt` addresses are never scanned.

## Oper audit

`audit` (False), `auditOpers` (empty).

Oper-ups, kills, server bans and spamfilter notices are kept and reported. The bot's own actions are kept
only. With `auditOpers` set, an oper-up of any other oper block is flagged as unknown. Use `operaudit [lines]`
to list the recent entries. See [[Commands]].

## operwho

`operwho <nick|ip>` (see [[Commands]]) shows other nicks, idents and services accounts seen from the same
IP and its /24 (IPv6 /64) in the connect log, and the bans on those IPs. The reply is private.
