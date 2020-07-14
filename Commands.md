### Commands
This page gives you a description of all the plugin's commands, how to use them and their default aliases. All aliases can be configured through the configuration file.

## Overview
* [/lq](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lq)
  * menu
    * [portal](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lq-menu-portal)
    * [daily](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lq-menu-daily)
    * [weekly](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lq-menu-weekly)
    * [standard](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lq-menu-standard)
    * [rewards](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lq-menu-rewards)
    * [options](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lq-menu-options)
    * [info](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lq-info-menu-player)
* [/lqa](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lqa)
  * [reload](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lqa-reload)
  * [quest ids](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lqa-quest-ids-type)
  * [subquest ids](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lqa-subquest-ids-type-quest-id)
  * [reset](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lqa-reset-quest-player-type-quest-id)
  * [refresh](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lqa-refresh-dailyweekly)
  * [progress](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lqa-progress-quest-player-type-quest-id-sub-quest-id)

## Detailed Information

#### `/lq`<br/>
**Description:** Open the portal menu for the player.<br/>
**Default Aliases:** /bp<br/>

***

#### `/lq menu portal`<br/>
**Description:** Opens the portal menu for the player.<br/>

***

#### `/lq menu daily`<br/>
**Description:** Opens the daily quests menu for the player.<br/>

***

#### `/lq menu weekly`<br/>
**Description:** Opens the weekly quests menu for the player.<br/>

***

#### `/lq menu standard`<br/>
**Description:** Opens the standard quests menu for the player.<br/>

***

#### `/lq menu rewards`<br/>
**Description:** Opens the rewards menu for the player.<br/>

***

#### `/lq menu options`<br/>
**Description:** Opens the options menu for the player.<br/>

***

#### `/lq info <player>`<br/>
**Description:** Get information about another player.<br/>
**Variables:**<br/>
  * **player**: The player's information you want to view.<br/>

**Example Usage:** `/lq info Hyfe`<br/>

***

#### `/lqa`<br/>
**Description:** View all the admin commands.<br/>
**Aliases:** /luxuryquestsadmin, /luxuryquestsa, /questsa & /questsadmin<br/>

***

#### `/lqa reload`<br/>
**Description:** Reloads all the reloadable files.<br/>

***

#### `/lqa quest ids <type>`<br/>
**Description:** List all the quest ids of a certain type.<br/>
**Variables:**<br/>
  * **type**: The type of quest.<br/>

**Example Usage:** `/lqa quest ids standard`<br/>

***

#### `/lqa subquest ids <type> <quest id>`<br/>
**Description:** List all the subquest ids of a quest.<br/>
**Variables:**<br/>
  * **type**: The type of quest.<br/>
  * **quest id**: The parent quest id, you can find this using [this](https://github.com/titanlabs-mc/luxury-quests/wiki/Commands#lqa-quest-ids-type) command.<br/>

**Example Usage:** `/lqa subquest ids standard 1`<br/>

***

#### `/lqa reset quest <player> <type> <quest id>`<br/>
**Description:** Resets a specific quest for a player.<br/>
**Variables:**<br/>
  * **player**: The player that you are resetting a quest for.<br/>
  * **type**: The type of quest.<br/>
  * **quest id**: The quest id you want to reset.<br/>

**Example Usage:** `/lqa reset quest Hyfe standard 1`<br/>

***

#### `/lqa refresh <daily/weekly>`<br/>
**Description:** Refreshes all the daily or weekly quests.<br/>
**Variables:**<br/>
  * **daily/weeklyr**: The quest type you are refreshing.<br/>

**Example Usage:** `/lqa refresh daily`<br/>

***

#### `/lqa progress quest <player> <type> <quest id> <sub-quest id>`<br/>
**Description:** Process a specific quest for a player.<br/>
**Variables:**<br/>
  * **player**: The player you are progressing a quest for.<br/>
  * **type**: The type of quest.<br/>
  * **quest id**: The quest id for the sub quest parent.<br/>
  * **sub-quest id**: The sub quest id you want to progress.<br/>

**Example Usage:** `/lqa progress quest Hyfe standard 1 1`<br/>

***