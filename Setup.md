# Setup

OperGuard does nothing until you tell it where it may act. Set these with `@config` from the bot,
or in `runtime/shildpy.conf` while the bot is stopped. Settings under `plugins.OperGuard.*`.

## 1. Load the plugin

Loading needs `supybot.plugins.OperGuard: True`. The plugin list alone loads nothing.

## 2. Name the networks

```
@config plugins.OperGuard.networks <network> [<network> ...]
```

Empty (the default) means OperGuard does nothing on any network. Each network must be one where the
bot is an IRC operator.

## 3. Name the report channel

```
@config plugins.OperGuard.operChannel #opers
```

Automatic actions, invites, proxy hits and campaign reports go here. Empty means no report. When
the bot joins this channel it asks the server for the snomasks it needs: `c` for connect notices,
and `bkOsS` when `audit` is on.

## 4. Name your own bot accounts (optional)

```
@config plugins.OperGuard.botAccounts libera/shildbot=shildbot
```

Format: `network/servicesaccount=account`. A user logged in to that services account is treated as
that bot account. Owner accounts are refused.

## 5. Decide on exempt addresses

`exempt` defaults to `127.0.0.0/8`. Add your own addresses and networks here. They are never banned,
killed or shunned, and the bot says so when it skips a ban for that reason.

## 6. Switch on what you want

Nothing is judged until you switch it on. The usual order:

1. Turn on `watch` in one channel (`@config plugins.OperGuard.watch.#chan True`).
2. Set one permit (`<name>Permit`), for example `floodPermit 5`. Check `operlist` and `chanlog`.
3. Add more permits once the first one behaves.

Per-channel settings take a channel name: `@config plugins.OperGuard.floodPermit.#chan 5`.

## Keeping the record

- `historyKeepDays` (-1 keeps everything) deletes ended entries after this many days.
- `connectKeepDays` (14) keeps the connect log, which is written only while a connect-based feature is on.
- The database is `runtime/data/OperGuard.db`.

## Rebuilding the config

`scripts/bootstrap_runtime.py` rebuilds `shildpy.conf` from `runtime/install.json`. It keeps the
OperGuard lines (the test `tests/test_bootstrap_operguard.py` checks this), but changes made with
`@config` to other plugins can be lost. Check `install.json` before a rebuild.
