## Internal Quest Types (32)
 * **[block-break](#block-break)** - Break blocks
 * **[block-place](#block-place)** - Place blocks
 * **[chat](#chat)** - Say something in chat
 * **[right-click](#right-click)** - Right click anything
 * **[left-click](#left-click)** - Left click anything
 * **[right-click-block](#right-click-block)** - Right click a block
 * **[left-click-block](#left-click-block)** - Left click a block
 * **[consume](#consume)** - Consume a consumable
 * **[craft](#craft)** - Craft items
 * **[damage-player](#damage-player)** - Deal damage to players
 * **[enchant](#enchant)** - Enchant an item
 * **[execute-command](#execute-command)** - Execute a command in chat
 * **[fish](#fish)** - Fishing
 * **[gain-experience](#gain-experience)** - Gain experience
 * **[item-break](#item-break)** - Have an item break e.g pickaxe, sword (Since v1.4)
 * **[fly](#fly)** - Fly
 * **[glide](#glide)** - Glide
 * **[sneak](#sneak)** - Sneaking (Shifting)
 * **[walk](#walk)** - Walking
 * **[sprint](#sprint)** - Sprinting (Since v1.4)
 * **[swim](#swim)** - Swimming
 * **[move](#move)** - Whenever you move a block regardless of how (since v1.6)
 * **[kill-mob](#kill-mob)** - Kill mobs
 * **[kill-player](#kill-player)** - Kill players
 * **[login](#login)** - Login
 * **[milk](#milk)** - Milk a cow
 * ~~**[playtime]()** - Time played measured in seconds (Not Yet Implemented).~~
 * **[regenerate](#regenerate)** - Regenerate health
 * **[ride-mob](#ride-mob)** - Ride a mob
 * **[shear](#shear)** - Shear a sheep
 * **[smelt](#smelt)** - Smelt an item in a furnace
 * **[tame](#tame)** - Tame a pet (Ocelot/Wolf)

## External Quest Type (76)
 * **AdvancedEnchantments**
   * **[advancedenchantments_enchant]()** - Adding a custom enchant to an item.
 * **ASkyBlock**
   * **[askyblock_create_island]()** - Creating an island.
   * **[askyblock_warp]()** - When a player creates a warp.
 * **AuctionHouse by Kludge**
   * **[auctionhouse_kludge_list]()** - Listing an item on the auction house.
   * **[auctionhouse_kludge_sell]()** - Successfully selling an item on the auction house.
   * **[auctionhouse_kludge_buy]()** - Buying an item from the auction house.
   * **[auctionhouse_kludge_profit]()** - Making x money from selling.
   * **[auctionhouse_kludge_spend]()** - Spending x money on the auction house.
 * **AutoSell** - Since v1.8
   * **[autosell_break]()** - Alternative to block_break when autosell is applied (autosell breaks the normal quest).
 * **BedWars1058**
   * **[bedwars1058_break_beds]()** - Breaking the beds of other teams.
   * **[bedwars1058_kill_players]()** - Killing opponents.
   * **[bedwars1058_play_games]()** - Playing BedWars games.
   * **[bedwars1058_buy_items]()** - Buying items from the shop.
   * **[bedwars1058_buy_upgrades]()** - Buying team upgrades from the shop.
 * **[BuildBattle by Tigerpanzer](https://www.spigotmc.org/resources/44703/)**
   * **[buildbattle_join]()** - Join a game.
   * **[buildbattle_play]()** - Triggered for every player when a game starts.
   * **[buildbattle_finish]()** - Triggered for every player when a game finishes.
 * **ChatReaction**
   * **[chatreaction_win]()** - Winning chat reaction games (repeat/unscramble).
 * **ChestShop**
   * **[chestshop_buy]()** - Buying items from a player's chest shop.
   * **[chestshop_sell]()** - Selling items to another player via a chest shop.
   * **[chestshop_spend]()** - Spending money at a chest shop.
   * **[chestshop_profit]()** - Making money from a chest shop.
   * **[chestshop_create]()** - Placing/creating a chest shop.
   * **[chestshop_destroy]()** - Destroying a chest shop.
 * **Citizens**
   * **[citizens_click]()** - Clicking a citizens NPC.
 * **Clans**
   * **[clans_create]()** - Creating a clan.
   * **[clans_join]()** - Joining a clan.
 * **CrateReloaded**
   * **[cratereloaded_open]()** - Opening a crate.
 * **CratesPlus**
   * **[cratesplus_open]()** - Opening a crate.
 * **CrazyCrates**
   * **[crazycrates_open]()** - Opening a crate.
 * **CrazyEnvoy**
   * **[crazyenvoy_use_flare]()** - Using a flare to start an envoy.
   * **[crazyenvoy_open_envoy]()** - Opening an envoy crate/drop.
 * **DiscordMinecraft**
   * **[discordminecraft_link]()** - Linking your Discord account with Minecraft.
 * **FactionsUUID**
   * **[~~factionsuuid_kill_enemy~~]()** - **Disabled due to name issues**
 * **Jobs**
   * **[jobs_join]()** - Joining a job.
   * **[jobs_gain_exp]()** - Gaining experience from working.
   * **[jobs_level_up]()** - Leveling up.
 * **KoTH (King of The Hill)** (since v1.4)
   * **[koth_win_cap]()** - Win a KoTH and be the capping player.
   * **[koth_capture]()** - Capture a KoTH for X seconds (increments on time).
 * **MoneyHunters**
   * **[moneyhunters_level_up]()** - Leveling up.
   * **[moneyhunters_gain_exp]()** - Gaining experience from working.
 * **MythicMobs**
   * **[mythicmobs_kill_mob]()** - Killing a MythicMobs mob.
 * **NuVotifier**
   * **[votifier_vote]()** - Voting.
 * **PlaceholderAPI**
   * **[placeholderapi_match_{placeholder}]()** - The variable must match what is resolved from the placeholder.
   * **[placeholderapi_integer_{placeholder}]()** - The number resolved from the placeholder will be set to the progress.
 * **PlotSquared** (since v1.4)
   * **[plotsquared_claim]()** - Claim a PlotSquared plot.
   * **[plotsquared_visit]()** - Visit a player's plot.
   * **[plotsquared_trust_player]()** - Trust another player.
   * **[plotsquared_become_trusted]()** - Become a trusted player (must be online).
   * **[plotsquared_rate]()** - Rate a player's plot.
   * **[plotsquared_teleport]()** - Teleport to a player's plot.
 * **ProCosmetics**
   * **[procosmetics_buy_cosmetic]()** - Buying cosmetics from ProCosmetics.
   * **[procosmetics_buy_treasure]()** - Buying treasures from ProCosmetics.
   * **[procosmetics_open_treasure]()** - Opening treasures from ProCosmetics.
 * **Shopkeepers** (Since v1.7)
   * **[skopkeepers_trade]()** - Trade an item with a shopkeeper.
   * **[skopkeepers_open]()** - Open a shopkeeper's GUI.
 * **[SkillAPI](https://www.spigotmc.org/resources/skillapi.4824/)** (Since v1.7)
   * **[skillapi_damage]()** - Damage someone with a skill.
   * **[skillapi_combo]()** - Get an x hit combo (combo length is progress).
   * **[skillapi_upgrade]()** - Upgrade a skill.
   * **[skillapi_unlock]()** - Unlock a skill.
   * **[skillapi_loose_mana]()** - When you loose mana for any reason.
   * **[skillapi_reach_level]()** - When you reach x level (level is the progress).
   * **[skillapi_change_class]()** - When you change your class.
 * **StrikePractice**
   * **[strikepractice_host_events]()** - Hosting an event for others to play.
   * **[strikepractice_play_games]()** - Playing matches.
   * **[strikepractice_play_bot_games]()** - Playing matches against the bot.
   * **[strikepractice_win_games]()** - Winning matches.
   * **[strikepractice_win_bot_games]()** - Winning matches against the bot.
   * **[strikepractice_lose_games]()** - Losing matches.
 * **SuperiorSkyblock2**
   * **[superiorskyblock2_create]()** - Creating an island.
   * **[superiorskyblock2_join]()** - Joining a player's island.
   * **[superiorskyblock2_upgrade]()** - Purchasing an island upgrade.
 * **TokenEnchant** (since v1.4)
   * **[tokenenchant_gain]()** - Gain tokens.
   * **[tokenenchant_enchant]()** - Enchant an item.
 * **uSkyBlock**
   * **[uskyblock_invite]()** - Inviting someone to your island.
   * **[uskyblock_invited]()** - Being invited to an island.
   * **[uskyblock_join]()** - Joining an island.
   * **[uskyblock_island_chat]()** - Talking in the island chat.

***

#### `block-break`
**Triggered:** When a player breaks a block.<br/><br/>
**Variables:**
 * `root`: The block's material.

***

#### `block-place`
**Triggered:** When a player places a block.<br/><br/>
**Variables:**
 * `root`: The block's material.
***

#### `chat`
**Triggered:** When a player sends a message in chat.<br/><br/>
**Variables:**
 * `root`: The message sent (including case)
 * `messageLower`: The message sent (in lower case so you can therefore ignore capitalization)
***

#### `right-click`
**Triggered:** Whenever a player right clicks.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `left-click`
**Triggered:** Whenever a player left clicks.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `right-click-block`
**Triggered:** Whenever a player right clicks a block.<br/><br/>
**Variables:**
 * `root`: The block's material.
***

#### `left-click-block`
**Triggered:** Whenever a player left clicks a block.<br/><br/>
**Variables:**
 * `root`: The block's material.
***

#### `consume`
**Triggered:** Whenever a player consumes (eats) something.<br/><br/>
**Variables:**
 * `root`: The item's material.
***

#### `craft`
**Triggered:** Whenever a player crafts an item.<br/><br/>
**Variables:**
 * `root`: The crafted item's material.
***

#### `damage-player`
**Triggered:** When a player deals damage to another player.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `enchant`
**Triggered:** When a player enchants an item using an enchantment table.<br/><br/>
**Variables:**
 * `root`: The item enchanted.
 * `cost`: The XP level cost of enchanting.
***

#### `execute-command`
**Triggered:** When a player issues a server command (cannot be bungee).<br/><br/>
**Variables:**
 * `root`: The command executed (case sensitive).
 * `commandLower`: The command executed (in lower case so you can make it case insensitive).
***

#### `fish`
**Triggered:** When a player catches an item from fishing.<br/><br/>
**Variables:**
 * `root`: The item caught from fishing.
***

#### `gain-experience`
**Triggered:** When a player gains exp.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `item-break`
**Triggered:** When the item a player is using breaks.<br/><br/>
**Variables:**
 * `root`: The item's material.
***

#### `fly`
**Triggered:** When a player flies.<br/>
**Extra Info:** Progression is measured in blocks flown.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `glide`
**Triggered:** When a player glides.<br/>
**Extra Info:** Progression is measured in blocks glided.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `sneak`
**Triggered:** When a player moves a block sneaking.<br/>
**Extra Info:** Progression is measured in blocks snuck.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `walk`
**Triggered:** When a player walks a block.<br/>
**Extra Info:** Progression is measured in blocks walked.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `sprint`
**Triggered:** When a player sprints a block.<br/>
**Extra Info:** Progression is measured in blocks walked.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `swim`
**Triggered:** When a player swims a block.<br/>
**Extra Info:** Progression is measured in blocks walked.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `move`
**Triggered:** When a player moves (basically just counting every other movement quest in one).<br/>
**Extra Info:** Progression is measured in blocks walked.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `kill-mob`
**Triggered:** When a player kills a mob.<br/><br/>
**Variables:**
 * `root`: The type of mob.
***

#### `kill-player`
**Triggered:** When a player kills another player.<br/><br/>
**Variables:**
 * `root`: The name of the killed player.
***

#### `login`
**Triggered:** When a player logs into the server.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `milk`
**Triggered:** When a player milks a cow.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `regenerate`
**Triggered:** When a player regenerates health.<br/><br/>
**Variables:**
 * `root`: The reason for regaining health (see [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityRegainHealthEvent.RegainReason.html)).
***

#### `ride-mob`
**Triggered:** When a player rides a mob.<br/><br/>
**Variables:**
 * `root`: The type of entity.
 * `name`: The name of the mob.
***

#### `shear`
**Triggered:** When a player shears a sheep.<br/><br/>
**Variables:**
 * `root`: none.
***

#### `smelt`
**Triggered:** When a player smelts an item in a furnace.<br/><br/>
**Variables:**
 * `root`: The material of the item received from smelting (e.g, iron_ingot).
***

#### `tame`
**Triggered:** When a player tames a mob.<br/><br/>
**Variables:**
 * `root`: The type of entity tamed.
***

# External Quests

#### Advanced Enchants -> `advancedenchantments_enchant`
**Triggered:** When a player enchants an item.<br/><br/>
**Variables:**
 * `root`: The level of the enchant (I can't add the type due to their limited public API, I tried).
***

#### ASkyBlock -> `askyblock_create_island`
**Triggered:** When a player creates an island.<br/><br/>
**Variables:**
 * `root`: The level of the enchant (I can't add the type due to their limited public API, I tried).
***

#### ASkyBlock -> `askyblock_warp`
**Triggered:** When a player creates a warp.<br/><br/>
**Variables:**
 * `root`: none.
***

#### AuctionHouse by Kludgemonkey -> `auctionhouse_kludge_list`
**Triggered:** When a player lists an item on the action house.<br/><br/>
**Variables:**
 * `root`: The material of the item.
 * `price`: The price of the item.
***

#### AuctionHouse by Kludgemonkey -> `auctionhouse_kludge_sell`
**Triggered:** When a player successfully sells an item on the auction house.<br/><br/>
**Variables:**
 * `root`: The material of the item.
 * `buyer`: The name of the buyer.
***

#### AuctionHouse by Kludgemonkey -> `auctionhouse_kludge_profit`
**Triggered:** When a player profits an amount from the auction house (progressed by that amount).<br/><br/>
**Variables:**
 * `root`: The material of the item.
 * `buyer`: The name of the buyer.
***

#### AuctionHouse by Kludgemonkey -> `auctionhouse_kludge_spend`
**Triggered:** When a player Spends an amount on the auction house (progressed by that amount).<br/><br/>
**Variables:**
 * `root`: The seller of the item.
***

#### bedwars1058 -> `bedwars1058_break_beds`
**Triggered:** When a player breaks an enemy team's bed.<br/><br/>
**Variables:**
 * `root`: The name of the victim team.
 * `arena-name`: The name of the arena they are playing in.
***

#### bedwars1058 -> `bedwars1058_kill_players`
**Triggered:** When a player kills another player.<br/><br/>
**Variables:**
 * `root`: The cause of death (ask their developer for the PlayerKillCauses).
 * `arena-name`: The name of the arena they are playing in.
 * `player`: The name of the player they killed.
***

#### bedwars1058 -> `bedwars1058_play_games`
**Triggered:** When a player plays a game of bedwars.<br/><br/>
**Variables:**
 * `root`: The name of the arena they are playing in.
 * `team`: The name of the team they are on.
***

#### bedwars1058 -> `bedwars1058 _buy_items`
**Triggered:** When a player buys items from the shop.<br/><br/>
**Variables:**
 * `root`: none.
***

#### bedwars1058  -> `bedwars1058_buy_upgrades`
**Triggered:** When a player buys a team upgrade.<br/><br/>
**Variables:**
 * `root`: none.
***

#### BuildBattle by Tigerkatze -> `buildbattle_join`
**Triggered:** When a player joins a game.<br/><br/>
**Variables:**
 * `root`: The name of the map.
***

#### BuildBattle by Tigerkatze -> `buildbattle_play`
**Triggered:** When a player starts to play a game..<br/><br/>
**Variables:**
 * `root`: The name of the map.
***

#### BuildBattle by Tigerkatze -> `buildbattle_finishes`
**Triggered:** When a player finishes a match (must be in the game at the end).<br/><br/>
**Variables:**
 * `root`: The name of the map.
***

#### ChatReaction -> `chatreaction_win`
**Triggered:** When a player wins a chat reaction game.<br/><br/>
**Variables:**
 * `root`: none.
***

#### ChestShop by Phoenix616 -> `chestshop_create`
**Triggered:** When a player creates a chest shop.<br/><br/>
**Variables:**
 * `root`: none.
***

#### ChestShop by Phoenix616 -> `chestshop_buy`
**Triggered:** When a player buys from a player's chest shop.<br/><br/>
**Variables:**
 * `root`: The seller's name.
***

#### ChestShop by Phoenix616 -> `chestshop_sell`
**Triggered:** When a player sells to a player from their chest shop.<br/><br/>
**Variables:**
 * `root`: The buyer's name.
***

#### ChestShop by Phoenix616 -> `chestshop_spend`
**Triggered:** When a player spends x money at chest shops (spent amount is progress).<br/><br/>
**Variables:**
 * `root`: The name of the seller.
***

#### ChestShop by Phoenix616 -> `chestshop_profit`
**Triggered:** When a player profits x money from their chest shops (amount made is progress.).<br/><br/>
**Variables:**
 * `root`: The buyer's name.
***

#### ChestShop by Phoenix616 -> `chestshop_destroy`
**Triggered:** When a player destroys a chest shop.<br/><br/>
**Variables:**
 * `root`: none.
***

#### Citizens -> `citizens_click`
**Triggered:** When a player clicks an NPC.<br/><br/>
**Variables:**
 * `root`: The name of the NPC.
***

#### Clans -> `clans_create`
**Triggered:** When a player creates a clan.<br/><br/>
**Variables:**
 * `root`: none.
***

#### Clans -> `clans_join`
**Triggered:** When a player joins a clan.<br/><br/>
**Variables:**
 * `root`: none.
***

#### CrateReloaded -> `cratereloaded_open`
**Triggered:** When a player opens a crate.<br/><br/>
**Variables:**
 * `root`: The name of the crate.
***

#### CratesPlus -> `cratesplus_open`
**Triggered:** When a player opens a crate.<br/><br/>
**Variables:**
 * `root`: The name of the crate.
 * `x`: The X coordinate of the crate (e.g 55).
 * `y`: The Y coordinate of the crate.
 * `z`: The Z coordinate of the crate.
***

#### CrazyCrates -> `crazycrates_open`
**Triggered:** When a player opens a crate.<br/><br/>
**Variables:**
 * `root`: The name of the crate.
***

#### CrazyEnvoy -> `crazyenvoy_open_envoy`
**Triggered:** When a player opens a crate from an envoy.<br/><br/>
**Variables:**
 * `root`: The name of the tier (should be the same as the file name).
***

#### CrazyEnvoy -> `crazyenvoy_use_flare`
**Triggered:** When a player uses an envoy flare to start an envoy.<br/><br/>
**Variables:**
 * `root`: none.
***

#### DiscordMinecraft -> `discordminecraft_link`
**Triggered:** When a player links their Minecraft.<br/><br/>
**Variables:**
 * `root`: none.
***

#### Jobs -> `jobs_join`
**Triggered:** When a player joins a job.<br/><br/>
**Variables:**
 * `root`: The name of the job.
***

#### Jobs -> `jobs_gain_exp`
**Triggered:** When a player gains experience from their job.<br/><br/>
**Variables:**
 * `root`: The name of the job they gained exp from.
***

#### Jobs -> `jobs_level_up`
**Triggered:** When a player levels up at their job (progress amount is their level).<br/><br/>
**Variables:**
 * `root`: The name of the job they levelled up from.
***

####  -> ``
**Triggered:** When a player .<br/><br/>
**Variables:**
 * `root`: none.
***