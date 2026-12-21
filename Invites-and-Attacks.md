# Invites and attacks

## Invites

With `acceptInvites` on, anyone can `/invite` the bot to a channel on a listed network. The bot:

1. Joins, and reports the join to `operChannel`.
2. Ops itself there, if `selfOp` is True. Set `selfOp` False for channels whose own ops should stay in charge.
3. Does not rejoin after a kick.
4. On its first join says which protections are on, who is exempt and how to lift a ban.

Limits:

- `inviteRegisteredOnly`: accept only channels registered with services (mode +r).
- `inviteMinUsers`: the fewest users a channel needs for an accepted invite. 0 means no minimum.
- `inviteDays` (7): a user who is not a bot admin may invite the bot once in this many days, counted by
  host and services account. 0 means no limit.

The bot never answers the inviter about a refusal. The reasons for a refused invite, and when a channel
was last invited, go to `operChannel`.

An op of a channel can `/msg <bot> unkline <nick>` to lift an automatic ban that was set from that
channel. See [[Commands]].

## Attacked channels

With `attackJoin` on, the bot reads the channel list every 10 seconds. A channel that gains
`attackUsers` (15) users within `attackSeconds` (30) is:

1. Joined uninvited.
2. Watched, and reported to `operChannel`.
3. Left after `attackLeaveAfter` (600) seconds with no new incident.

After a kick, the bot never comes back to that channel on its own. Only an invite brings it back.
Nothing is judged in the first 2 minutes after connecting.

## Raid switch: SpamGuard in channels the bot joins itself

In every channel the bot joins by itself (an invite or an attack), `raidOnJoin` (True by default)
switches on two things in SpamGuard for that channel:

- SpamGuard's own switch `enabled`, because the raid detector does nothing while it is off.
- SpamGuard's raid detector `raidEnabled`.

When the bot leaves the channel (it is quiet again) or is kicked from it, it switches off again only what
it switched on. A channel where SpamGuard was already on keeps it on. A kick from a channel the bot did not
join itself leaves SpamGuard as the owner set it.

Set `raidOnJoin` to False to stop this switching.

The bot's raid switch is on SpamGuard. OperGuard's own `raid` and `groupFlood` detectors, and the
`raidOnPermit` and `groupFloodOnPermit` values that would switch them on, are not built yet. See [[Status]].
