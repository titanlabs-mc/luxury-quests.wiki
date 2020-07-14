## Menu Configuration Guide
For this menu configuration guide, we will be using [this](https://github.com/Hyfe-JavaDebug/luxury-quests-wiki/blob/master/files/menus/weekly-quests.yml) configuration as an example.

#### `menu-title`<br/>
This is the title of the menu.

Example:
```yml 
menu-title: 'Weekly Quests' 
```
***
#### `menu-rows`<br/>
This is the amount of rows in the menu. Each row consists of 9 slots.

Example:
```yml
menu-rows: 5
```
***
#### `x-slots`<br/>
This is an option that is available in all pageable menus. `x` changes from config to config. 

For further explanation about the `slots` option below, click [here](https://github.com/Hyfe-JavaDebug/luxury-quests-wiki/wiki/Config-Guide#how-to-use-the-slots-option).

Example:
```yml
quest-slots: 
  slots: '11...15, 20...24'
```
***
#### `menu`<br/>
This is where all your item configurations will go.


***
### How to use the `slots` option.
`Slots` is a new feature that has been carefully constructed to save you time.

```yml
  slots: ''
```
There are multiple possibilities for inputs, they are listed below. These can be inserted into the `''`.
  * `a` -> This is just one simple slot.
  * `a...b` -> This would return all the slots between a and b. (inclusive)
  * `a...end` -> This would return all the slots between a and the last slot. (inclusive)
  * `start...a` -> This would return all the slots between the first slot and a. (inclusive)
  * `start...end` -> This would return all the slots between the first slot and the last slot. (inclusive).
  * `fill` -> This will return all the slots that are currently not filled.
  * `a, b, c, d, e, f, g` -> This can combine all of the options listed above.
***
### How to use the `actions` option.
**Actions should be defined in a list as shown in the example below and formatted as such:<br/><br/>**
`[ACTION](condition) {variable}` where ACTION is defining the base action, e.g change menu, the condition is used to perform differently based on circumstances and variable is the fine detail of the base action. The use of a condition is optional and can be left out.
<br/><br/>
**Available Actions -> Available Conditions -> Variable Use:**
  * `menu` -> page -> The name of the page (or `previous-page`/`next-page`) to open.

```yml
actions:
      - '[menu](page = 1) {portal}' # If the user is on the first page, it will open the portal menu.
      - '[menu](page ! 1) {previous-page}' # If the user is not on the first page, it will take them to the previous page.
```

To explain this example, it is using the action of `menu`, meaning it will open the GUI in the variable. This is the back button, so it checks if the user is on the first page. If they are, it takes them back to the previous GUI (the portal) and if not, it takes them to the previous page of that same menu.

***