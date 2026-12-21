# OperGuard

OperGuard is the IRC-operator plugin of **shild-py**, a Limnoria bot. It is built for an
UnrealIRCd 6.2.8 network where the bot holds IRC operator rights. It does nothing until
its network is listed in `plugins.OperGuard.networks`.

What it does, in short:

- **Network bans from operators.** `operban`, `opershun`, `operkill` and their undo
  commands act on the whole network (GZLINE, SHUN, KILL).
- **Automatic protection per channel.** Spam detectors (flood, repeats, caps, highlights,
  CTCP, notices, join abuse) judge users in channels where `watch` is on, and ban or report.
- **Invites and attacks.** It can accept channel invites and join channels that suddenly fill
  with users, then leave when they are quiet again.
- **Connection-based checks.** Ban evasion, subnet connect floods, campaigns across channels,
  spamfilter suggestions, open-proxy scans and an oper audit. These read the server's notices.
- **A searchable record.** Every ban, shun and action is kept in `runtime/data/OperGuard.db`,
  with notes and expiry.

## Pages

- [[Setup]]: what to set before the plugin does anything.
- [[Commands]]: every command, its syntax and who may use it.
- [[Settings]]: every setting, its default and what it does.
- [[Detectors]]: the per-channel spam detectors, their windows and how a permit works.
- [[Invites-and-Attacks]]: invites, self-ops, attacked channels and the bot's own raid switch.
- [[Connections-and-Audit]]: ban evasion, subnet floods, campaigns, spamfilters, proxy check, audit and `operwho`.
- [[Status]]: what is built, what is only a setting, and what has not been checked on a real server.

## Safe defaults

Almost every feature is off until you switch it on. The defaults that can act on users are:

| Feature | Default | Why it is safe |
|---|---|---|
| Network ban on a Shild/SpamGuard kick (`autoBan`) | off | Turning kicks into network bans is a deliberate choice |
| Any spam detector (`<name>Permit`) | -1 (off) | Each detector stays off until a channel sets a permit |
| Invites (`acceptInvites`) | off | The bot joins only where it is asked, or where you switch this on |
| Uninvited attack joins (`attackJoin`) | off | Joining on its own is opt-in |
| Proxy scan (`proxyCheck`) | off | It port-scans users, so it is opt-in. It never bans |
| Ban evasion (`evasionAction`) | off | Acting on returning banned users is opt-in |
| Subnet flood (`subnetPermit`) | -1 (off) | Set a permit to turn it on |
| Spamfilter (`spamfilterAction`) | suggest | A spamfilter is only proposed, never added |

Exempt addresses (`exempt`, loopback by default), IRC operators, services, the bot itself, channel
owners, admins, ops and halfops, and listed bot accounts are never judged.
