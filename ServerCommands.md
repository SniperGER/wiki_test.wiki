# Commands

The following is a list of commands you can execute in the Web Services console, the ingame lobby chat, or (if enabled) the Discord channel linked for chat integration.

> :information_source: The minimum required rank of each command is only used if the command is executed from outside the Web Services console.

## `ban`
Bans a player for a specified duration.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Moderator</code></td>
    </tr>
</table>

### Usage
```
ban <cmid> <duration> <reason>
```

The player with the CMID `cmid` will be banned for `duration` minutes. If `duration` is 0, the player will be permanently banned. If `reason` is specified, it will be shown on the player's screen, alongside when the ban will expire. The player will also be disconnected from any Realtime server immediately.

## `credits`
Adds or removes credits from a player's wallet.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Moderator</code></td>
    </tr>
</table>

### Usage

```
add <cmid> <amount>
```

`amount` credits will be added to the wallet of the player with the CMID `cmid`.

---

```
remove <cmid> <amount>
```

`amount` credits will be removed from the wallet of the player with the CMID `cmid`.

## `database`
## `deop`
## `inventory`
## `op`
## `players`
## `points`
## `rooms`
## `server`
## `service`
## `unban`
Unbans a player.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Moderator</code></td>
    </tr>
</table>

### Usage

```
unban <cmid>
```

If a player with the CMID `cmid` is currently banned (that is, the ban expiry time is still in the future), the ban will be removed from the database and the player can connect to the server again.

## `xp`