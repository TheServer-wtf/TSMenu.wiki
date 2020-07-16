# How-to work with this plugin

For a list of functions [Click here](https://github.com/TheServer-wtf/TSMenu/wiki/Functions)!

For a list of Materials [Click here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

```yaml
# The title of the menu
TITLE: '&6My &dFirst &eMenu'
# If this is set, the plugin will check if the player has the specified permission before opening the menu
PERMISSION: ''
# If this is set, the player can open the menu with this command
COMMAND: 'firstmenu'
# How many rows? This must be between 1 and 6, meaning 0 and 7 are invalid values
ROWS: 2
# List of items
ITEMS:
  # The key for this item, this can be anything, but it must follow the YAML format
  first:
    # The display name of the item
    name: '&cDisplay &ename'
    # The item material (For a list of materials, visit https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)
    material: ANVIL
    # The amount in the stack
    amount: 3
    # The lore of the item
    lore:
    - '&aThis &bis &ca lore'
    - '&fYou can set this to'
    - '&danything'
    # Position in the inventory (starts at 0, meaining if the number of rows are 1, 9 is an invalid position)
    position: 8
    # List of enchants
    # To get levels, include it after the enchant with a colon
    # Example: 'sharpness:3'
    enchants:
    - sharpness
  second:
    name: '&bSecond item'
    material: DIAMOND_SWORD
    amount: 1
    damage: 15
    lore:
    - '&aIf you click this'
    - '&9It will run a command'
    - '&das the player'
    position: 10
    enchants:
    - fortune:2
    # Function of the item
    function: command
    # Commands to execute
    # To execute the command as a console, prefix the command with 'CONSOLE$' (This is case-sensitive!!!)
    commands:
    - me Hello there
  anything:
    name: '&dI &chate &byou'
    material: GOLDEN_HOE
    amount: 1
    damage: 36
    lore:
    - '&6If you click this'
    - '&3It will run a command'
    - '&5as the console'
    position: 14
    enchants:
    - fortune:2
    function: command
    commands:
    - 'CONSOLE$me %player% clicked the item'
  menu:
    name: '&fMenu opener'
    material: ARROW
    amount: 1
    lore:
    - '&fThis item opens'
    - '&aa new menu!'
    position: 0
    # If you have a resource pack and you use a custom model, provide the CustomModelData NBT tag here
    custommodeldata: 123
    function: menu
    # Menu to open when clicked
    menu: second
  itemupdate:
    name: '&5Magic'
    material: CLAY_BALL
    amount: 7
    position: 1
    custommodeldata: 7
    function: cmdata
    # The name of the item in TSItem plugin
    tsitem: menu
    # The new custom model data
    newdata: 7
  updater:
    name: '&7&lUpdater'
    lore:
    - '&9Click this to update any item,'
    - '&aand do a function at the same time'
    material: BRICK
    amount: 2
    position: 13
    function: command
    commands:
    - say hello there
    # signal the plugin that you want to update an item
    update:
      select:
        # valid types: tsitem,inhand,offhand,slot
        type: tsitem
        # In case of tsitem type, name of the item in the config
        name: menu
        # In case of slot type, the number of slot
        # slot: 15
        # How many items do we need replacing. Leaving this at 0 or lower will completly disable this
        limit: 0
      lore:
      - '&cUpdated'
      name: '&eSomething else'
      custommodeldata: 2
      material: CLAY_BALL
```