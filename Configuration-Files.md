<p align="center">
  <img src="https://i.imgur.com/bwVTZvM.png"/>
</p>

<h2 align="center">Main configuration file - config.yml</h2>
<p align="center">All general options are in config.yml file, like databases, plugin features, etc.</p>
<p><b>update-checker:</b> this option allows to on/off update information every several minutes. The value is set <b>true</b> by default <br><br>
<b>random-chests:</b> this option allows to on/off randomize chests. If player opens a chest while this option is set to true, then random chest will open to the player. <br><br>
<b>holograms-on-chests:</b> currently this option works only with HolographicDisplays - it sends hologram with information about the cooldown <br><br>
<b>combat.enable:</b> this one is pretty obvious - if it is enabled, then combat functions will work <br><br>
<b>combat.time:</b> this is time, which players cannot open any chest (combat functions)<br><br>
<b>chest-add-sound:</b> here you put any minecraft sound from api docs<br><br>
<b>database.use:</b> decide if you want to use database<br><br>
<b>database.type:</b> decide which type of database you want to use (YAML, MySQL, SQLite)<br><br>
<b>database.auto-save-time:</b> here is time in seconds. Every these seconds, minutes all data will save into database.<br><br>
<b>database.host:</b> here is host to your database<br><br>
<b>database.user:</b> here is user to your database<br><br>
<b>database.password:</b> here you put password to your database<br><br>
<b>database.database:</b> set the database name<br><br>
<b>database.port:</b> database port, default <b>3306</b><br><br>
</p>

<h2 align="center">Messages configuration - messages.yml</h2>

```
messages:
  loaded-messages: '&aLoaded {MESSAGES} messages!'
  not-player: '&cConsole cannot perform this command!'
  chest-command-correct-usage: '&cCorrect usage /randomlootchest <subcommand>'
  chest-command-reload: '&aReloaded all configuration files!'
  locations-saved: '&aSaved all chests locations!'
  add-chest: '&aAdded new chest: {CHEST}&a at location: {LOCATION}!'
  remove-chest: '&cRemoved chest!'
  gamechest-cooldown: 'Please wait {TIME} to open this chest!'
  found-money: 'You found: {MONEY}$'
  lost-money: 'You lost: {MONEY}$'
  hologram-on-chest: '&cTime to open chest: {TIME}'
  combat-cooldown: '&cYou cannot open any chest when you are in combat!'
```

<h2 align="center">Items configuration - items.yml</h2>

```
Items:
  example:
    Material: STONE
    Amount: 64
    DisplayName: '&6Example Stone'
    Chance: 0.9
```

<h2 align="center">Starter items configuration - starter.yml</h2>

```
lore-id-text: '&6Starter Item'

use-starter-items: true

starter-items:
  - IRON_HELMET:1
  - IRON_CHESTPLATE:1
  - IRON_LEGGINGS:1
  - IRON_BOOTS:1
  - IRON_SWORD:1:&b&This sword:&7Is the best;&8in the world!
```