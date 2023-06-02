<p align="center">
  <img src="https://i.imgur.com/xJ7ONEY.png"/>
</p>

<h1 align="center">Getting Started with RandomLootChest</h1>

<p align="center">This tutorial will show you how to configure, operate and move in RandomLootChest! Do I need something to start server without getting any error? No! RandomLootChest is independent plugin, you only need this plugin, put this in your plugins directory and start your server! Let's start with tutorial!</p>

<h3 align="center">Preparing and installing RandomLootChest</h3>
<p align="center">To install and run RandomLootChest properly, we need <b>Spigot</b> server <b>at least</b>. Let's install RandomLootChest plugin on server!</p>

<p align="center">
  <img src="https://i.imgur.com/3I8KHGy.png"/>
</p>

<p align="center">There we go! All configuration files have loaded properly! Let's check RandomLootChest directory...</p>

<p align="center">
  <img src="https://i.imgur.com/TJdUZjv.png"/>
</p>

<p align="center">We should have 2 directories and 4 yml files in our RandomLootChest directory and they're here!</p>

<h3 align="center">Configuration files</h3>
<p align="center">All information about settings you'll find on Wiki section <a href="https://github.com/MrABCDevelopment/RandomLootChest/wiki/Configuration-Files">Configuration Files</a>. But if we change something in configuration files and we don't have time to restart server, etc., we can just do pretty simple thing from console:</p>
<p align="center">
  <img src="https://i.imgur.com/F3T6VjO.png"/>
</p>

<h3 align="center">Adding, configuring chests!</h3>
<p align="center">There we go, It's time to add and configure chests! Let's find what we have by default. One chest that is an example for you, but let's create new one.</p>

<p align="center">
  <img src="https://i.imgur.com/gUSmRLN.png"/>
</p>

<p align="center">I created and configured new chest which has 4 items - one from items.yml and other 3 from Contents section. Now, we have to check if it is working. If we want to check how many chests we have on server, just use command <b>/randomlootchest chests</b>.</p>

<p align="center">
  <img src="https://i.imgur.com/3NWBtqB.png"/p>
</p>

<p align="center">Okay, so now if we know that there are now 2 chests, let's place one chest. We need to place chest block anywhere, use <b>/randomlootchest wand</b>, left click on placed chest and select chest. After that, you should get this message:</p>

<p align="center">
  <img src="https://i.imgur.com/yssROKI.png"/>
</p>

<p align="center">If you want remove chest, just right click on placed chest with Chest Wand and that's all!</p>

<p align="center">
  <img src="https://i.imgur.com/yssROKI.png"/> 
</p>

<h3 align="center">MMOItems in chests</h3>

<p align="center">There is no much to say, because if you want to put items from MMOItems to chests, follow below example:</p>

```
Contents-MMOItems:
# PATTERN: TYPE:ITEM_ID:CHANCE
- AXE:SILVER_AXE:0.4
```

<p align="center">That's all you should know starting with RandomLootChest!</p>