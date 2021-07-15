# Commands

* [Characters](https://github.com/mackaroo/dbd-bot/wiki/Commands#characters)
* [Add-ons](https://github.com/mackaroo/dbd-bot/wiki/Commands#add-ons)
* [Emblems](https://github.com/mackaroo/dbd-bot/wiki/Commands#emblems)
* [Perks](https://github.com/mackaroo/dbd-bot/wiki/Commands#perks)
* [Status Effects](https://github.com/mackaroo/dbd-bot/wiki/Commands#status-effects)
* [Misc.](https://github.com/mackaroo/dbd-bot/wiki/Commands#misc)

| Command  | Category |
|----------|----------|
| `.achievements` | Achievements |
| `.addons {killer}` | Add-ons |
| `.addons {item}` | Add-ons |
| `.killer {killer}` | Character Info |
| `.killers` | Character Info |
| `.power {killer}` | Character Info |
| `.survivor {survivor}` | Character Info | 
| `.survivors` | Character Info |
| `.emblem {emblem}` | Emblems |
| `.emblems` | Emblems |
| `.items` | Unlockables |
| `.offerings` | Unlockables |
| `.perks {character}` | Perks (or Unlockables) |
| `.hex` | Perks (or Unlockables) |
| `.perk {perk name}` | Perks (or Unlockables) |
| `.allperks` | Perks (or Unlockables) |
| `.categories` | Score Events |
| `.deviousness {killer}` | Score Events |
| `.category {score event category}` | Score Events |
| `.{status-effect}` | Status Effects |
| `.status-effects` | Status Effects |





## Characters

| Command  | Description                  | Example  |
|----------|------------------------------|----------|
| `.killers` | List of all playable **Killers** | `.killers` |
| `.survivors` | List of all playable **Survivors** | `.survivors` |
| `.killer {killer-name}` | Gives information about the **Killer** | `.killer trapper` |

## Add-ons

| Command  | Description                  | Example  |
|----------|------------------------------|----------|
| `.addons {item}` | Lists the Item's available **Add-ons** | `.addons toolbox` |
| `addons {killer}` | Lists the **Killer's Add-ons** | `.addons nurse` |

## Emblems

| Command | Description | Example |
|---------|-------------|---------|
| `.emblems` | Lists every **Survivor & Killer Emblem** | `.emblems` |
| `.emblem {emblem name}`| Gives the description and in-depth explanation on the specified **Emblem** | `.emblem lightbringer` |

## Perks

| Command | Description | Example |
|---------|-------------|---------|
| `.perks` | Lists every **Survivor & Killer Perk** | `.perks` |
| `.perk {perk name}` | Gives description of the specified **Perk** | `.perk iron-will` |
| `.perks {character name}` | Lists and describes the specified character's **base Perks** | `.perks dwight` `.perks legion` |
| `.hex` | Lists and describes each **Hex Perk** | `.hex` |
| `.random {s}/{k}` | Returns a random **4 Perk combo build** for Survivor (s) or Killer (k) | `.random s` `.random k` |

## Status Effects

| Command | Description | Example |
|---------|-------------|---------|
| `.status-effects` | Lists and explains all **Status Effects** seen on the in-game HUD | `.status-effects` |
| `.{status-effect}` | Describes the specified **Status Effect** in detail | `.exposed` |

## Misc.

| Command | Description | Example |
|---------|-------------|---------|
| `.hatch` | Explains when the **Hatch** will spawn during a Trial | `.hatch` |
| `.items` | Lists and describes all unlockable **Survivor Items** | `.items` |
| `.props` | Lists the in-game **Interactables (aka, Props)** | `.props` |
| `.prop {prop-name}` | Gives in-depth description of the specified **Prop** | `.prop generator` |