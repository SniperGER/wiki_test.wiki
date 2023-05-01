# Service Configuration

Each individual service included in the Paradise Web Services has its own configuration files with a specific purpose. These simple JSON files define which servers a player can connect to, which maps are available to play on, which items are available to buy in the shop and much more. Each file is located in `<path to Paradise.WebServices>\ServiceData\<ServiceName>` (or `<path to Paradise.WebServices>\ServiceData\Legacy\<ServiceName>` when using Paradise for legacy game versions).

If you change any of these files, both `ApplicationWebService` and `ShopWebService` will automatically reload them. Clients must restart the game to recognize those changes.

## ApplicationWebService
### `ApplicationConfiguration.json`

This file controls the amount of XP needed to reach a certain level, as well as the amount of points and XP rewarded at the end of each round.  
Usually, the maximum level a player can reach in vanilla UberStrike is 80. For the sake of science, we took the level calculation from GTA Online and increased the maximum level to 100.

If you are playing on official Paradise server(s), levels are just cosmetic, as items in the shop are not restricted to a minimum level.

| Key | Type | Default | Description |
|---|---|---|---|
| MaxLevel | `int` | `100` | Defines the maximum level a player can reach. Vanilla UberStrike is capped at level 80. |
| XpRequiredPerLevel | `Dictionary<string, int>` | _See table below_ | A dictionary of levels and the respective amount of XP to reach it. |
| PointsBaseLoser | `int` | `16` | Amount of received points when **loosing** a round. |
| PointsPerMinuteLoser | `int` | `32` | Amount of received points for every minute played when **loosing** a round. |
| PointsBaseWinner | `int` | `50` | Amount of received points when **winning** a round. |
| PointsPerMinuteWinner | `int` | `100` | Amount of received points for every minute played when **winning** a round. |
| PointsHeadshot | `int` | `15` | Points for every headshot. |
| PointsNutshot | `int` | `25` | Points for every nutshot. |
| PointsSmackdown | `int` | `20` | Points for every smackdown (melee kill). |
| PointsKill | `int` | `50` | Points for every regular kill. |
| XpBaseLoser | `int` | `16` | Amount of received XP when **loosing** a round. |
| XpPerMinuteLoser | `int` | `32` | Amount of received XP for every minute played when **loosing** a round. |
| XpBaseWinner | `int` | `50` | Amount of received XP when **winning** a round. |
| XpPerMinuteWinner | `int` | `100` | Amount of received XP for every minute played when **winning** a round. |
| XpHeadshot | `int` | `15` | XP for every headshot. |
| XpNutshot | `int` | `25` | XP for every nutshot. |
| XpSmackdown | `int` | `20` | XP for every smackdown (melee kill). |
| XpKill | `int` | `50` | XP for every regular kill. |

<details>
    <summary>List of XP required to reach a certain level</summary>
    <table>
        <tr>
            <th>Level</th>
            <th>XP Required</th>
        </tr>
        <tr><td>1</td><td>0</td></tr>
        <tr><td>2</td><td>800</td></tr>
        <tr><td>3</td><td>2100</td></tr>
        <tr><td>4</td><td>3800</td></tr>
        <tr><td>5</td><td>6100</td></tr>
        <tr><td>6</td><td>9500</td></tr>
        <tr><td>7</td><td>12500</td></tr>
        <tr><td>8</td><td>16000</td></tr>
        <tr><td>9</td><td>19800</td></tr>
        <tr><td>10</td><td>24000</td></tr>
        <tr><td>11</td><td>28500</td></tr>
        <tr><td>12</td><td>33400</td></tr>
        <tr><td>13</td><td>38700</td></tr>
        <tr><td>14</td><td>44200</td></tr>
        <tr><td>15</td><td>50200</td></tr>
        <tr><td>16</td><td>56400</td></tr>
        <tr><td>17</td><td>63000</td></tr>
        <tr><td>18</td><td>69900</td></tr>
        <tr><td>19</td><td>77100</td></tr>
        <tr><td>20</td><td>84700</td></tr>
        <tr><td>21</td><td>92500</td></tr>
        <tr><td>22</td><td>100700</td></tr>
        <tr><td>23</td><td>109200</td></tr>
        <tr><td>24</td><td>118000</td></tr>
        <tr><td>25</td><td>127100</td></tr>
        <tr><td>26</td><td>136500</td></tr>
        <tr><td>27</td><td>146200</td></tr>
        <tr><td>28</td><td>156200</td></tr>
        <tr><td>29</td><td>166500</td></tr>
        <tr><td>30</td><td>177100</td></tr>
        <tr><td>31</td><td>188000</td></tr>
        <tr><td>32</td><td>199200</td></tr>
        <tr><td>33</td><td>210700</td></tr>
        <tr><td>34</td><td>222400</td></tr>
        <tr><td>35</td><td>234500</td></tr>
        <tr><td>36</td><td>246800</td></tr>
        <tr><td>37</td><td>259400</td></tr>
        <tr><td>38</td><td>272300</td></tr>
        <tr><td>39</td><td>285500</td></tr>
        <tr><td>40</td><td>299000</td></tr>
        <tr><td>41</td><td>312700</td></tr>
        <tr><td>42</td><td>326800</td></tr>
        <tr><td>43</td><td>341000</td></tr>
        <tr><td>44</td><td>355600</td></tr>
        <tr><td>45</td><td>370500</td></tr>
        <tr><td>46</td><td>385600</td></tr>
        <tr><td>47</td><td>401000</td></tr>
        <tr><td>48</td><td>416600</td></tr>
        <tr><td>49</td><td>432600</td></tr>
        <tr><td>50</td><td>448800</td></tr>
        <tr><td>51</td><td>465200</td></tr>
        <tr><td>52</td><td>482000</td></tr>
        <tr><td>53</td><td>499000</td></tr>
        <tr><td>54</td><td>516300</td></tr>
        <tr><td>55</td><td>533800</td></tr>
        <tr><td>56</td><td>551600</td></tr>
        <tr><td>57</td><td>569600</td></tr>
        <tr><td>58</td><td>588000</td></tr>
        <tr><td>59</td><td>606500</td></tr>
        <tr><td>60</td><td>625400</td></tr>
        <tr><td>61</td><td>644500</td></tr>
        <tr><td>62</td><td>663800</td></tr>
        <tr><td>63</td><td>683400</td></tr>
        <tr><td>64</td><td>703300</td></tr>
        <tr><td>65</td><td>723400</td></tr>
        <tr><td>66</td><td>743800</td></tr>
        <tr><td>67</td><td>764500</td></tr>
        <tr><td>68</td><td>785400</td></tr>
        <tr><td>69</td><td>806500</td></tr>
        <tr><td>70</td><td>827900</td></tr>
        <tr><td>71</td><td>849600</td></tr>
        <tr><td>72</td><td>871500</td></tr>
        <tr><td>73</td><td>893600</td></tr>
        <tr><td>74</td><td>916000</td></tr>
        <tr><td>75</td><td>938700</td></tr>
        <tr><td>76</td><td>961600</td></tr>
        <tr><td>77</td><td>984700</td></tr>
        <tr><td>78</td><td>1008100</td></tr>
        <tr><td>79</td><td>1031800</td></tr>
        <tr><td>80</td><td>1055700</td></tr>
        <tr><td>81</td><td>1079800</td></tr>
        <tr><td>82</td><td>1104200</td></tr>
        <tr><td>83</td><td>1128800</td></tr>
        <tr><td>84</td><td>1153700</td></tr>
        <tr><td>85</td><td>1178800</td></tr>
        <tr><td>86</td><td>1204200</td></tr>
        <tr><td>87</td><td>1229800</td></tr>
        <tr><td>88</td><td>1255600</td></tr>
        <tr><td>89</td><td>1281700</td></tr>
        <tr><td>90</td><td>1308100</td></tr>
        <tr><td>91</td><td>1334600</td></tr>
        <tr><td>92</td><td>1361400</td></tr>
        <tr><td>93</td><td>1388500</td></tr>
        <tr><td>94</td><td>1415800</td></tr>
        <tr><td>95</td><td>1443300</td></tr>
        <tr><td>96</td><td>1471100</td></tr>
        <tr><td>97</td><td>1499100</td></tr>
        <tr><td>98</td><td>1527300</td></tr>
        <tr><td>99</td><td>1555800</td></tr>
        <tr><td>100</td><td>1584350</td></tr>
    </table>
</details>

### `Maps.json`

This file holds the definition for every map in the game, and the available options for each gamemode.

Also, huge thanks to [@jonaszadach](https://github.com/jonaszadach) for completing the missing map descriptions!

| Key | Type | Description |
|---|---|---|
| DisplayName | `string` | The map's display name, shown in "Explore Maps" or when selecting a map for a new match. |
| Description | `string` | The map's description, shown when selecting a map for a new match. You can put some map lore in here or just describe the map layout in general, it's up to you. |
| SceneName | `string` | The name of the scene to load when selecting this map. The scene name is the file name - not the name of a scene's root node - of a scene created using Unity. |
| MapId | `int` | A unique internal identifier used by UberStrike to link maps to their respective definition. |
| Settings | `Dictionary<string, int>` | A dictionary containing the gamemode-specific settings for a map, per gamemode (see [#gamemode-settings}) |

#### Gamemode Settings

Each gamemode has it's own settings for each map. If a map doesn't include settings for a specific gamemode, the game creation screen will not allow you to start a game with this gamemode.  
Gamemode can either be `1` (Deathmatch), `2` (Team Deathmatch) or `3` (Team Elimination, currently unavailable).

| Key | Type | Default | Description |
|---|---|---|---|
| KillsMin | `int` | `1` | The **minimum** number of kills for a player or team to win a round. |
| KillsMax | `int` | `200` | The **maximum** number of kills for a player or team to win a round. |
| KillsCurrent | `int` | `100` | The default amount of required kills to win a round. |
| PlayersMin | `int` | `2` | The **minimum** number of players allowed to join a game. |
| PlayersMax | `int` | `32` | The **maximum** number of player allowed to join a game. This value should not exceed the number of spawn points placed on a map. |
| PlayersCurrent | `int` | `32` | The default number of players allowed to join a game. |
| TimeMin | `int` | `60` (1 minute) | The **minimum** time (in seconds) a single round can last. |
| TimeMax | `int` | `600` (10 minutes) | The **maximum** time (in seconds) a single round can last. |
| TimeCurrent | `int` | `300` (5 minutes) | The default time (in seconds) a single round can last. |

#### Example

```json
[
	{
		"DisplayName": "Example Map",
		"Description": "This is an example map. It has a floor, 4 walls and no ceiling so you can see the sky.",
		"SceneName": "ParadiseExampleMap",
		"MapId": 128,
		"Settings": {
			"1": {
				"KillsMin": 1,
				"KillsMax": 200,
				"KillsCurrent": 100,
				"PlayersMin": 2,
				"PlayersMax": 16,
				"PlayersCurrent": 16,
				"TimeMin": 60,
				"TimeMax": 600,
				"TimeCurrent": 300
			},
			"2": {
				"KillsMin": 1,
				"KillsMax": 200,
				"KillsCurrent": 100,
				"PlayersMin": 2,
				"PlayersMax": 16,
				"PlayersCurrent": 16,
				"TimeMin": 60,
				"TimeMax": 600,
				"TimeCurrent": 300
			},
			"3": {
				"KillsMin": 1,
				"KillsMax": 200,
				"KillsCurrent": 100,
				"PlayersMin": 2,
				"PlayersMax": 16,
				"PlayersCurrent": 16,
				"TimeMin": 60,
				"TimeMax": 600,
				"TimeCurrent": 300
			}
		}
	}
]
```

### `CustomMaps.json`
Because the Steam version of UberStrike is missing a few maps, we somehow need to make the game aware of the "custom" maps shipped with Paradise. One way would be to hardcode each map in Paradise itself, but in the future, we want to make it possible for everyone to create their own maps.  
For now, because there is no map SDK available yet, we've settled on publishing custom map info via Web Services.

| Key | Type | Description |
|---|---|---|
| Name | `string` | The map's display name, shown when loading the map bundle (otherwise, the `DisplayName` defined in `Maps.json` is used). |
| FileName | `string` | The file name of the map bundle to load. |
| MapId | `int` | A unique internal identifier used by UberStrike to link maps to their respective definition. |
| SupportedGameModes | `int[]` | An array containing the ID of each supported gamemode for this map ((see [#gamemode-settings}). |

#### Example
```json
[
	{
		"Name": "Example Map",
		"FileName": "ParadiseExampleMap.unity3d",
		"MapId": 128,
		"SupportedGameModes": [1, 2, 3]
	}
]
```

### `PhotonServers.json`

With this file, you can control which servers a client can connect to.

| Key | Type | Default | Description |
|---|---|---|---|
| CommServer | `Dictionary<string, object>` | See [CommServer](#commserver) | Defines the server for realtime communication (chat and notifications about new mails). |
| GameServer | `Dictionary<string, object>[]` | See [GameServer](#gameserver) | Defines a list of game servers players can create matches on. |

#### CommServer
| Key | Type | Default | Description |
|---|---|---|---|
| IP | `string` | `localhost` | The IP of a Paradise CommServer used for realtime chat. FQDNs and IP addresses are supported. |
| Port | `int` | `5055` | The port to connect to. |
| UsageType | `int` | `6` | A server's usage type. Always `6` for CommServers.<br>`None = 0, All = 1, Mobile = 2, CommServer = 6` |


#### GameServer
| Key | Type | Default | Description |
|---|---|---|---|
| IP | `string` | `localhost` | The IP of a Paradise Game Server used playing actual games. FQDNs and IP addresses are supported. |
| Port | `int` | `5155` | The port to connect to. |
| Name | `string` | `Test` | The GameServer's name. Prepending a [ISO-3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) two-letter country code in brackets (like `[US]` or `[DE]`) allows you to set a server's country flag.<br>Supported flags can be found in `<path to Paradise.WebServices>\wwwroot\images\flags`. |
| PhotonId | `int` | `1` | A unique identifier used to differentiate multiple Photon servers. If you serve multiple game servers, every server **must** have a unique PhotonId! |
| MinLatency | `int` | `undefined` | The minimum latency a server has, used for sorting in the server browser. Allows only clients to connect with a latency less or equal than the specified value. |
| Region | `int` | `1` | The region of a Paradise Game Server. Probably unused by the game.<br>`UsEast = 0, EuWest = 1, AsiaPacific = 2, UsWest = 3, SouthKorea = 4, Japan = 5` |
| UsageType | `int` | `6` | A server's usage type. Always `1` for GameServers.<br>`None = 0, All = 1, Mobile = 2, CommServer = 6` |

#### Example

```json
{
	"CommServer": {
		"IP": "localhost",
		"Port": 5055,
		"Region": 1,
		"UsageType": 6
	},
	"GameServers": [
		{
            "IP": "localhost",
            "Port": 5155,
            "Name": "Test",
			"PhotonId": 1,
			"Region": 1,
			"UsageType": 1
		}
	]
}
```

## ShopWebService
### `Bundles.json`

This file let's you specify bundles containing credits, points or even items. Since every item is free on official Paradise server(s), there is no use for this file other than for demo purposes.  
Keep in mind that when you set a price for a bundle, there will be no actual purchase made. The client however thinks that the purchase has been completed, and thus adds the bundle's contents to your account.

| Key | Type | Description |
|---|---|---|
| Id | `int` | A bundle's unique identifier. |
| Name | `string` | A bundle's display name that is shown in the shop. |
| Description | `string` | The bundle's description text. |
| ImageUrl | `string` | A URL pointing to an image used for "lottery popups" (probably nonexistent in 4.7.1).<br>Recommended image size is 282x317. |
| IconUrl | `string` | A URL pointing to an image that is shown in the list of available bundles.<br>Recommended image size is 75x75. |
| USDPrice | `decimal` | A decimal number representing the bundle's price. This is just visual and no actual money will be transferred to anyone<br>For bundles to appear in the list of available bundles, you **must** set a price (even if it's just 0.00) |
| Credits | `int` | The amount of credits added to a player's wallet upon purchasing this bundle. |
| Points | `int` | The amount of points added to a player's wallet upon purchasing this bundle. |
| BundleItemViews | Array | _No documentation available, please check back later._ |
| Availability | `int[]` | A list of channels where this bundle will be available. As UberStrike 4.7.1 can only be played via Steam, the list must include `12` for the bundle to be visible.<br>`WebPortal = 0, WebFacebook = 1, WindowsStandalone = 4, MacAppStore = 5, OSXStandalone = 7, IPhone = 8, IPad = 9, Android = 10, Steam = 12` |

#### Example

```json
[
	{
		"Id": 1,
		"Name": "Example Bundle",
        "Description": "This is an example bundle",
		"ImageUrl": "https://via.placeholder.com/150",
		"IconUrl": "https://via.placeholder.com/32",
		"USDPrice": 0.00,
		"Credits": 1,
		"Points": 1,
		"Availability": [ 12 ]
	}
]
```

### `Shop.json`

This file specifies not only the items available in the ingame shop, but also stats for each and every item used in the game.  
There are four different item categories: `FunctionalItems` (such as Name Changes and Clan Licenses), `GearItems`, `QuickItems` and `WeaponItems`, each allowing you to set different properties for items in that category.

Every item is sorted into various item classes. The following table lists every item class used in UberStrike:  
| Item Class | Description |
|---|---|
| 1 | Melee Weapons |
| 2 | Handguns (Legacy only) |
| 3 | Machine Guns |
| 4 | Shotguns |
| 5 | Sniper Rifles |
| 6 | Cannons |
| 7 | Splatterguns |
| 8 | Launchers |
| 12 | Boots |
| 13 | Head Gear (Helmets etc.) |
| 14 | Face Gear (Masks) |
| 15 | Upper Body Gear (Jackets, Suits, etc.) |
| 16 | Lower Body Gear (Pants) |
| 17 | Gloves |
| 18 | General QuickUse Items |
| 19 | Grenades |
| 21 | General Functional Items |
| 23 | Holo Items |

Each item is also required to have at least one price of any currency to be listed in the ingame shop, even if the price is `0`. Otherwise, an item will not be marked as "for sale".

| Key | Type | Description |
|---|---|---|
| Price | `int` | The price a user is charged in the selected ingame currency. |
| Currency | `int` | The ingame currency a user is charged in. Can be `1` for Credits (the ex-premium currency players used to be able to buy for real world money) or `2` for Points. |
| Amount | `int` | The amount of items to be added to a player's inventory. |
| Duration | `int` | The duration that this item will remain usable in a player's inventory.<br>`OneDay = 1, SevenDays = 2, ThirtyDays = 3, NinetyDays = 4, Permanent = 5` |

#### Basic item structure
Every item, regardless of its category, needs to have at least the following information to be listed in the ingame shop.

| Key | Type | Description |
|---|---|---|
| ItemClass | `int` | The item class an item belongs to. See the table `Item Class` above for more details. |
| ID | `int` | An item's unique identifier. |
| Name | `string` | The display name of an item. |
| Description | `string` | A fancy description of this item. |
| Prices | `ItemPrice[]` | A list of prices to purchase this item. |
| ItemProperties | `Dictionary<ItemPropertyType, int>` | A list of extra item properties and their respective multipliers. Currently unused by Paradise.<br>`XpBoost = 1, PointsBoost = 2, CritDamageBonus = 4` |

```json
{
    "ItemClass": 21,
    "ID": 1294,
    "Name": "Name Change",
    "Description": "Use this item to change your name once. Item is consumed after use.",
    "Prices": [
        {
            "Price": 0,
            "Currency": 1,
            "Amount": 1,
            "Duration": 5
        },
        {
            "Price": 0,
            "Currency": 2,
            "Amount": 1,
            "Duration": 5
        }
    ],
    "ItemProperties": {}
}
```

#### Gear Items
In addition to the basic item structure, Gear Items have the following properties:

| Key | Type | Description |
|---|---|---|
| PrefabName | `string` | The name of the prefab to use (includes models, materials, animations, etc-.) |
| ArmorPoints | `int` | The amount of armor points to add to a players armor capacity (limited to 200 AP total) |

#### Quick Items
In addition to the basic item structure, Quick Items have the following properties:

| Key | Type | Description |
|---|---|---|
| PrefabName | `string` | The name of the prefab to use (includes models, materials, animations, etc-.) |
| CustomProperties | `Dictionary>CustomProperty, int>` | Custom properties to add to this item. Used for total available amount of Spring Grenades (`Amount`) and time required to recharge (`RechargeTime`) |

[[List of prefabs|Prefabs]

#### Weapons
In addition to the basic item structure, Weapon Items have the following properties:

| Key | Type | Description |
|---|---|---|
| AccuracySpread | `int` | Bullet/projectile spread per shot. |
| CombatRange | `int` | Maximum range per shot. (?) |
| CriticalStrikeBonus | `int` | Bonus damage per critical hit (Headshot/Nutshot). |
| DamageKnockback | `int` | Knockback applied to players hit by an explosive projectile. |
| DamagePerProjectile | `int` | Damage applied to players per hit. |
| DamagePerSecond | `float?` | |
| DefaultZoomMultiplier | `int` | Default zoom when switching to a weapons scope or ironsight. |
| HasAutomaticFire | `boolean` | Specifies if a weapon continues to shoot if a player is holding the primary fire key. |
| MaxAmmo | `int` | Maximum amount of ammo a weapon can hold. |
| MaxZoomMultiplier | `int` | Amount of zoom when fully zoomed in. |
| MinZoomMultiplier | `int` | Amount of zoom when fully zoomed out. |
| MissileBounciness | `int` | Bounciness of projectiles emitted by the weapon (eg. launchers). |
| MissileForceImpulse | `int` | |
| MissileTimeToDetonate | `int` | Time required for emitted projectiles to detonate. |
| ProjectileSpeed | `int` | Initial speed of projectiles emitted by the weapon. |
| ProjectilesPerShot | `int` | Projectiles emitted per shot (eg. shotguns). |
| RateOfFire | `int` | Rate of fire in milliseconds per shot. |
| RecoilKickback | `int` | Amount of kickback added to a player's camera when shot. (?) |
| RecoilMovement | `int` | Amount of kickback added to a player's camera when shot. (?) |
| SecondaryActionReticle | `int` | If `1`, shows a reticle when holding the secondary fire key (and `WeaponSecondaryAction` is `0`). |
| SplashRadius | `int` | Radius in which players experience an explosion (unknown units) |
| StartAmmo | `int` | Initial amount of ammo when a player (re-)spawns. |
| Tier | `int` | Unknown use, probably related to weapon stats. |
| WeaponSecondaryAction | `int` | Action to perform when a player uses secondary fire<br>`SniperRifle = 1, IronSight = 2, ExplosionTrigger = 3, Minigun = 4` |