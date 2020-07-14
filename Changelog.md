### Changelog
This page details all of the changes that are made to the plugin in each version and any other information that you may need with each update. Take a look here if you want to see if something has been fixed.

## Updates

#### `1.7 - Additions & Fixes`

**Added:**
 * Added option to require a number of quests within a category to be complete to do a quest.
 * Added the ability to disable/lock a menu by adding `locked: true` to a menus configuration file.
 * Menu action for closing inventory; `[menu] {close}`
 * Added SkillAPI quests
 * Added Shopkeeper quests
 * Added option for choosing interval unit. So now you can have hourly quests for instance. 

**Updated:**
 * ProCosmetics now on v11.0

**Fixed:**
 * `/lqa delete user <player>` (now actually deletes lol).
 * Fixed bug with anti-abuse where it would not function as intended. 
 * Fixed fishing quest counting when you fished items on the ground.

Release Date: 04/07/2020<br/>
Notes: Quest requirements done as so on any sub quest:
```yml
category-requirements:
      - 'category:amount'
```
See new default standard.yml for an example.

***

#### `1.6 - Additions & Fixes`

**Added:**
 * Option to delay join messages. E.g `join-message-delay: 5` in the `settings.yml`
 * Added chat-stripped quest; this is for bad chat color plugins
 * Added ground-move quest. This combines sneak, walk, and sprint quests.
 * Added more lands quests, lands_join, lands_leave, and lands_claim_chunk
 * Added MythicMobs objectives.
 * Added command to open custom menus (changed menu command), `/lq open <menu>`.
 * Added move quest for any type of movement
 * Store all timed quest completion times

**Fixed:**
 * Fixed variables not ignoring case when they should
 * Fixed issue with bungee cord fix option affecting the login quest
 * Fixed quest progression messages showing wrong progress

Release Date: 20/06/2020<br/>
Notes: None

***

#### `1.5 - Additions & Fixes`

**Added:**
 * Anti-abuse features. Add `anti-abuse: true` to a sub-quest, (`block-break` and `block-place` only).
 * PlaceholderAPI quests. 
 * PlaceholderAPI placeholders.
 * Multi-line support in `lang.yml` without using `\n`.
 * Fly quest.

**Fixed:**
 * Bugs with quest progression.
 * Bug where any time displayed was inaccurate.
 * Material related quests not functioning properly on 1.13+.

Release Date: 30/05/2020<br/>
Notes: None

***

#### `1.4.1 - Important Patches`

**Fixed:**
 * SuperiorSkyblock2 Quests not working at all (you must change quest names, see wiki).
 * Fixed progression/completion notifications fully not working.
 * Fixed progression notifications notifying at every progression after the first level.
 * Fixed the `fishing` quest when catching fish and not an item.

Release Date: 16/05/2020<br/>
Notes: We recommend resetting your `user-options.yml` or changing these values due to issues:
```yml
completion-notification-type: action bar & chat # Available options: chat, action bar, action bar & chat and none
progression-notification-type: action bar & chat # Available options: chat, action bar, action bar & chat and none
```

***

#### `1.4 - Additions & Fix`

**Added:**
 * Added sound action, example `actions: ['[sound] {ANVIL_USE}']`
 * Added actions to rewards
 * Added `static-items.yml`, custom items for unprogressable quests
 * Added the ability to create any menu you want, inside the folder `menus/custom`
 * Added BuildBattle (Tigerkatze) quests
 * Added PlotSquared quests
 * Added TokenEnchant quests
 * Added KoTH quests
 * Added Lands quests
 * Added item break (when an item runs out of durability) quest
 * Added sprint quest

**Fixed:**
 * Fixed rare bug with quest resets

Release Date: 16/05/2020<br/>
Notes: None

***

#### `1.3 - Additions & Fixes`

**Added:**
 * Added message action for menus, example `actions: ['[message] {&cThis message is sent to the player!}']`
 * Added login quest
 * Added the ability to allow all item data ids, example: `variable: log:all`
 * Added ability to override progress in the API

**Fixed:**
 * Fixed interval quest types not resetting quests
 * Fixed command aliases from config not working
 * Fixed message displaying item/block ids
 * Fixed reload command not working

Release Date: 02/05/2020<br/>
Notes: None

***

#### `1.2 - Additions`

**Added:**
 * Option to require permissions for a quest to be completed. Example `required-permissions: ['perm.perm', 'perm.perm']`.
 * The ability reload every single aspect of the plugin using `/lqa reload`.
 * Support for plugins who have the same name.
 * `OR` variable to specify multiple variables. Example `variable: gold_block:0 OR iron_block:0 OR diamond_block:0`
 * StrikePractice Quests (for new quest info, contact us for now until we add them to the wiki)
 * NuVotifier Quests
 * FactionsUUID Quests
 * AdvancedEnchantments Quest
 * uSkyBlock be invited quest (`uskyblock_invited`)

Extended required permissions example:
```yml
required-permissions:
  - 'example.permission'
  - 'group.vip' # (may only work with LuckPerms)
```

Release Date: 18/04/2020<br/>
Notes: See [here](https://github.com/Hyfe-JavaDebug/luxury-quests-wiki/commit/71856da6c72e9b826afd4af3cb9714e88fb5419e#diff-10615e774c9183bf0ebc5733dddc11f5) for example changes.

***

#### `1.1 - Additions`

**Added:**
 * Interval quest types shuffle on the first run
 * Reset message for when interval quest types reset
 * Ability to create custom quest types/categories
 * Completion threshold to start a quest
 * Added user option for quest reset notifications
 * Complete specific quests to start a quest
 * Started to add StrikePractice quests, they will be fully-added later

**Fixed:**
 * Bugs with user options

Release Date: 05/04/2020<br/>
Notes: There are some **required** file changes. Click on the parts of the message to be taken to the changes or reset the file. User options (menu and option config) changes (2 links, so click [here](https://github.com/Hyfe-JavaDebug/luxury-quests-wiki/commit/8b011ee716c0bb17134eefacba1d5acb60b6dcfc) and [here](https://github.com/Hyfe-JavaDebug/luxury-quests-wiki/commit/74a74f2535ee7b3e27b502964629689338eda420)). [These options](https://github.com/Hyfe-JavaDebug/luxury-quests-wiki/commit/3e72785dc0d6962ee79a58ca87f9e09754f9f542) are required to be put in each category now. [Optional lang.yml changes](https://github.com/Hyfe-JavaDebug/luxury-quests-wiki/commit/a0481e9c288ddb92ad1830c46b090118b1b481c8), you may experience "null" messages in chat if you do not make the changes though.

***

#### `1.0 - Release`

**Added:**

**Fixed:**

Release Date: xx/03/2020<br/>
Notes: None

***