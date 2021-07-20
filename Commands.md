# Commands

* [Characters](https://github.com/mackaroo/dbd-bot/wiki/Commands#characters)
* [Add-ons](https://github.com/mackaroo/dbd-bot/wiki/Commands#add-ons)
* [Emblems](https://github.com/mackaroo/dbd-bot/wiki/Commands#emblems)
* [Perks](https://github.com/mackaroo/dbd-bot/wiki/Commands#perks)
* [Status Effects](https://github.com/mackaroo/dbd-bot/wiki/Commands#status-effects)
* [Misc.](https://github.com/mackaroo/dbd-bot/wiki/Commands#misc)

- [ ] DOCTOR ADD-ONS DO NOT WORK. Character length is too long.
- [ ] Emotes for The Nightmare's Add-ons
  - [ ] Cat Block (Add to Haemorrhage command)
  - [ ] "Z" Block (Add to Haemorrhage command)

- Add icon emotes for Killer Powers:
  - Trapper (Bear Trap):
    - [ ] Reset Bear Trap
    - [ ] Survivor caught in Bear Trap
  - Wraith (Wailing Bell):
    - [ ] Cloak icon


| Command                                | Category               | Notes                                                                                          |
| -------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------- |
| `.achievements`                        | Achievements           | • Not completed                                                                                |
| `.addons {killer}`                     | Add-ons                | • Change color of add-on embed                                                                 |
| `.addons {item}`                       | Add-ons                | • Change color of add-on embed                                                                 |
| `.killer {killer}`                     | Character Info         | • Check all Killers and see if there's anything to add/change                                  |
| `.killers`                             | Character Info         |                                                                                                |
| `.power {killer}`                      | Character Info         | • Not completed (only have Nemesis done)                                                       |
| `.survivor {survivor}`                 | Character Info         | • Not completed (don't think there's a working command for it)                                 |
| `.survivors`                           | Character Info         |                                                                                                |
| `.emblem {emblem}`                     | Emblems                | • Try to come up with new command name?                                                        |
| `.emblems`                             | Emblems                |                                                                                                |
| `.items`                               | Unlockables            | • Seperate each item into their own command                                                    |
| `.offerings`                           | Unlockables            | • Not completed                                                                                |
| `.perks {character}`                   | Perks (or Unlockables) | • Check all character's command                                                                |
| `.hex`                                 | Perks (or Unlockables) | • Check command to see if there's anything to add/change                                       |
| `.perk {perk name}`                    | Perks (or Unlockables) |                                                                                                |
| `.allperks`                            | Perks (or Unlockables) | • Might need to add new perks to the list                                                      |
| `.categories`                          | Score Events           | • Check command to see if there's anything to add/change                                       |
| `.deviousness {killer}`                | Score Events           | • Check all killer's command to see if there's anything to add/change                          |
| `.category {score event category}`     | Score Events           | • Try to come up with new command name                                                         |
| `.{status-effect}`                     | Status Effects         | • Check all commands to see if there's anything to add/change</br>• Need to add Nemesis things |
| `.status-effects`                      | Status Effects         | • Check command to see if there's anything to add/change</br>• Need to add Nemesis things      |
| Interactables command / Props command? | Interactables          | • Check command to see if there's anything to add/change                                       |
| Trivia command                         | Trivia                 |                                                                                                |
| `.power {killer}`                      | Character Info         | • Not completed                                                                                |





## Characters

| Command                 | Description                            | Example           |
| ----------------------- | -------------------------------------- | ----------------- |
| `.killers`              | List of all playable **Killers**       | `.killers`        |
| `.survivors`            | List of all playable **Survivors**     | `.survivors`      |
| `.killer {killer-name}` | Gives information about the **Killer** | `.killer trapper` |

## Add-ons

| Command           | Description                            | Example           |
| ----------------- | -------------------------------------- | ----------------- |
| `.addons {item}`  | Lists the Item's available **Add-ons** | `.addons toolbox` |
| `addons {killer}` | Lists the **Killer's Add-ons**         | `.addons nurse`   |

## Emblems

| Command                 | Description                                                                | Example                |
| ----------------------- | -------------------------------------------------------------------------- | ---------------------- |
| `.emblems`              | Lists every **Survivor & Killer Emblem**                                   | `.emblems`             |
| `.emblem {emblem name}` | Gives the description and in-depth explanation on the specified **Emblem** | `.emblem lightbringer` |

## Perks

| Command                   | Description                                                            | Example                         |
| ------------------------- | ---------------------------------------------------------------------- | ------------------------------- |
| `.perks`                  | Lists every **Survivor & Killer Perk**                                 | `.perks`                        |
| `.perk {perk name}`       | Gives description of the specified **Perk**                            | `.perk iron-will`               |
| `.perks {character name}` | Lists and describes the specified character's **base Perks**           | `.perks dwight` `.perks legion` |
| `.hex`                    | Lists and describes each **Hex Perk**                                  | `.hex`                          |
| `.random {s}/{k}`         | Returns a random **4 Perk combo build** for Survivor (s) or Killer (k) | `.random s` `.random k`         |

## Status Effects

| Command            | Description                                                       | Example           |
| ------------------ | ----------------------------------------------------------------- | ----------------- |
| `.status-effects`  | Lists and explains all **Status Effects** seen on the in-game HUD | `.status-effects` |
| `.{status-effect}` | Describes the specified **Status Effect** in detail               | `.exposed`        |

## Misc.

| Command             | Description                                           | Example           |
| ------------------- | ----------------------------------------------------- | ----------------- |
| `.hatch`            | Explains when the **Hatch** will spawn during a Trial | `.hatch`          |
| `.items`            | Lists and describes all unlockable **Survivor Items** | `.items`          |
| `.props`            | Lists the in-game **Interactables (aka, Props)**      | `.props`          |
| `.prop {prop-name}` | Gives in-depth description of the specified **Prop**  | `.prop generator` |