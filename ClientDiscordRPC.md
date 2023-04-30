# Discord Rich Presence
Paradise includes Discord Rich Presence integration for UberStrike. Rich Presence shows your current ingame activity in your Discord profile.  
Discord Rich Presence is fully optional and is only enabled if each of the following requirements are met:
* Discord is currently running
* `Paradise.Client.DiscordRPC.exe` is located in `<path to UberStrike>\UberStrike_Data\Plugins`
* `EnableDiscordRichPresence` is set to `true` in `Paradise.Settings.Client.xml`

## Possible Activities
Location                             | Displayed Text/Example                                   | Shows Time Elapsed | Shows Time Remaining
---                                  | ---                                                      | ---                | ---
Loading Screen<br>(Before Main Menu) | <code>Playing UberStrike</code>                          | No                 | No
Main Menu                            | <code>Main Menu<br>Home Screen</code>                    | No                 | No
Server Browser                       | <code>Main Menu<br>Browsing Servers</code>               | No                 | No
Player Statistics                    | <code>Main Menu<br>Looking at Statistics</code>          | No                 | No
Shop                                 | <code>Main Menu<br>Buying Gear</code>                    | No                 | No
Inbox                                | <code>Main Menu<br>Reading Inbox Messages</code>         | No                 | No
Clan                                 | <code>Main Menu<br>Messaging Clan Members</code>         | No                 | No
Explore Maps                         | <code>Main Menu<br>Exploring Maps</code>                 | No                 | No
Lobby Chat                           | <code>Main Menu<br>Chatting with Players</code>          | No                 | No
Training                             | <code>Training<br>Gideon's Tower<br>00:34 elapsed</code> | Yes                | No

While playing a match, there are different activities depending on the current match state:

Game State          | Displayed Text/Example                                                                     | Shows Time Elapsed | Shows Time Remaining
---                 | ---                                                                                        | ---                | ---
Pregame Loadout     | <code>Deathmatch - The Warehouse<br>Selecting loadout</code>                               | No                 | No
Waiting for Players | <code>Team Elimination - Apex Twin<br>Waiting for players</code>                           | No                 | No
Match Countdown     | <code>Team Deathmatch - Spaceport Alpha<br>Waiting for round to start</code>               | No                 | No
Match Running       | <code>Deathmatch - Temple of the Raven<br>Playing - 8 kill(s) remaining</code><sup>1</sup> | No                 | Yes
Match Ended         | <code>Team Elimination - Aqualab Research Hub<br>Round ended</code>                        | No                 | No
Round Statistics    | <code>Team Deathmatch - SuperPRISM Reactor<br>Viewing round statistics</code>              | No                 | No

<sup>[1]</sup> A button to join the game is displayed below the current activity.