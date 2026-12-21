# Status: what is built, and what is not verified

## Built and tested

- All 16 operator commands in [[Commands]].
- The per-channel detectors listed in [[Detectors]], with permits, windows and defence mode.
- Invites, `selfOp`, `inviteDays` and the attacked-channel join in [[Invites-and-Attacks]].
- The raid switch on SpamGuard for channels the bot joins itself (`raidOnJoin`).
- Ban evasion, subnet floods, campaigns, spamfilter suggestions, the proxy check and the oper audit in
  [[Connections-and-Audit]].
- The history database and `opershow`, `opernote`, `operexpire` and `operlift`.

Test count at the last full run: `supybot-test plugins/OperGuard` 159 OK, from the change that added the
raid switch.

## Settings only, no behaviour yet

The four detectors `raid`, `groupFlood`, `repeatChars` and `mojibake` have settings in the registry. No
detection code reads them. These are not built:

- `raid`: different users joining in one channel within `raidSeconds` (15). The bot would ban the joiners.
- `groupFlood`: different users talking in one channel within `groupFloodSeconds` (15).
- `repeatChars`: a line with a run of `repeatCharsRun` (10) or more of one repeated character.
- `mojibake`: a line whose garbled-encoding score reaches `mojibakeScore` (2).
- `raidOnPermit` and `groupFloodOnPermit` (both 7): the values that would switch `raid` and `groupFlood` on in
  a channel the bot joins itself, where the permit was off, and off again when it leaves.

The settings are classified in the install catalog, so the installer knows about them. They do nothing until
the detector code is written.

## Not verified on a real server

- The notice texts for oper-ups, kills, server bans and spamfilters. Only the connect and oper-up lines were
  read from a real server log. The rest are matched by keyword.
- The `SPAMFILTER add` line. It was taken from the server's own help text.
- The snomask letters.
- The numeric reply for an offline nick (401 and 402 are both handled).
- The WHOIS rank prefixes.
- GZLINE and SHUN removal and re-adding.

The tests use stand-ins for the server. Nothing has run on a live UnrealIRCd 6.2.8 server. Test on one
channel of a test network first.
