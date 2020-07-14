## General Methods

You can find an overview of the general methods [here](https://github.com/Hyfe-JavaDebug/luxury-quests-api/blob/master/src/main/java/io/github/luxuryquests/api/Api.java), with [this link](https://github.com/Hyfe-JavaDebug/luxury-quests-api/tree/master/src/main/java/io/github/luxuryquests) you can get an overview of the whole api.

To access the interfaces in the links above, do the following.

**Step 1:**
Add the following to your `plugin.yml`.
```java
depend: [LuxuryQuests]
```

**Step 2:**
```java
Api api = QuestsPlugin.getApi();
```

**Step 3:**
You can now use all the methods in the [interface](https://github.com/Hyfe-JavaDebug/luxury-quests-api/blob/master/src/main/java/io/github/luxuryquests/api/Api.java).
***

## Creating a Quest

When creating a quest, your class must extend the `QuestExecutor` class.<br/>
Thereafter you need an event or more to trigger the `QuestExecutor#execute` method.

Example: 
```java
public class BlockBreakQuest extends QuestExecutor {

    public BlockBreakQuest(QuestsPlugin plugin) {
        super(plugin);
    }

    @EventHandler(ignoreCancelled = true)
    public void onBlockBreak(BlockBreakEvent event) {
        Player player = event.getPlayer();
        Block block = event.getBlock();

        super.execute("block-break", player, result -> {
            return result.root(block);
        }, replacer -> replacer.set("block", block.getType()));
    }
}
```
***
You will now need to register the quest, as follows.<br/>

**Step 1:**
```java
QuestRegistry questRegistry = QuestsPlugin.getApi().getQuestRegistry();
```

**Step 2:**<br/>
If the event or events in your quest executor comes with spigot do this
```java
questRegistry.registerQuests(instance -> new BlockBreakQuest(instance));
```
If the event or events come from a third party plugin do this
```java
questRegistry.registerHook("pluginname", instance -> new BlockBreakQuest(instance));
```
If you are using a third party plugin, remember to add `depend: [pluginname]` to your `plugin.yml`.

**Step 3:**<br/>
All done! Enjoy your new quest and contact us through discord for further help.
***