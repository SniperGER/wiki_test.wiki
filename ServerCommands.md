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

> :information source: Credits are the ex-premium currency that players could only earn by spending real money (or, in earlier versions of UberStrike, watching ads)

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
credits add <cmid> <amount>
```

`amount` credits will be added to the wallet of the player with the CMID `cmid`.

---

```
credits remove <cmid> <amount>
```

`amount` credits will be removed from the wallet of the player with the CMID `cmid`.

## `database`
Controls the LiteDB database instance.

<table>
    <tr>
        <td>Aliases</td>
        <td><code>db</code></td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Admin</code></td>
    </tr>
</table>

### Usage

```
database close
```

Saves the database and closes the instance. The database can only be closed if it's already open. If you need to access the database using LiteDB Studio, you need to close the database first. Otherwise you will get an error that the database is currently in use. 

---

```
database open
```

Opens a new database instance. The database can only be opened if it's not currently opened. If you connected to the database using LiteDB Studio, you need to disconnect from it first. Otherwise you will get an error that the database is currently in use.

---

```
database reload
```

Reloads the current database instance.

## `deop`
Resets a user's permission level.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Admin</code></td>
    </tr>
</table>

### Usage

```
deop <cmid>
```

If a player's current permission level is any other than `Default`, it will be reset to `Default` again. While the player might still see ingame functionality that came with the previous permission level, these features will no longer work for the player. The next time this player launches the game, all visual hints of this extended functionality will be gone.

## `inventory`
## `op`
Sets a user's permission level.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Admin</code></td>
    </tr>
</table>

<details>
    <summary>Valid permission levels</summary>
    <table>
        <tr>
            <td><code>Default</code></td>
            <td><code>0</code></td>
        </tr>
        <tr>
            <td><code>QA</code></td>
            <td><code>3</code></td>
        </tr>
        <tr>
            <td><code>Moderator</code></td>
            <td><code>4</code></td>
        </tr>
        <tr>
            <td><code>SeniorQA</code></td>
            <td><code>6</code></td>
        </tr>
        <tr>
            <td><code>SeniorModerator</code></td>
            <td><code>7</code></td>
        </tr>
        <tr>
            <td><code>Admin</code></td>
            <td><code>10</code></td>
        </tr>
    </table>
</details>

### Usage

```
op <cmid> <level>
```

Sets a player's current permission level to a higher or lower level. To reset their permissions to default, use the `deop` command instead. Players will need to relaunch their game to get access to extended ingame functionality (such as the "Moderate" menu).

## `players`
## `points`
Adds or removes points from a player's wallet.

> :information_source: Points are the common ingame currency players can receive by playing.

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
points add <cmid> <amount>
```

`amount` points will be added to the wallet of the player with the CMID `cmid`.

---

```
points remove <cmid> <amount>
```

`amount` points will be removed from the wallet of the player with the CMID `cmid`.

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