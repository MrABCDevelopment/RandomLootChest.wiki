<p align="center">
  <img src="https://i.imgur.com/uKamVGf.png"/>
</p>

<p align="center">Since Version 1.6.0 there are tremendously changes in RandomLootChest API. A lot has changed since first events, objects, etc.</p>
<p><b>This feature is in beta and it may contains some bugs or something, just keep in mind! Thanks and have fun!</b></p>
<br>
<p align="center">
  <img src="https://imgur.com/YHskcNR.png"/>
</p>

<p align="center">There are few events in RandomLootChest, some of them are more useful than others, but sometimes they can help a lot.</p>
<ul><li><b>ChestAddEvent</b>: This event fires when someone adds chest anywhere on the map using Chests Wand.</li>
<li><b>ChestRemoveEvent</b>: This event fires when someone removes chest anywhere on the map using Chests Wand.</li>
<li><b>CombatEndPlayerEvent</b>: This event fires when combat has ended for player</li>
<li><b>CombatStartPlayerEvent</b>: This event fires when combat has started for player</li>
<li><b>CooldownExpiredEvent</b>: This event fires when cooldown on specific chest has expired for player</li>
<li><b>CooldownSetEvent</b>: This event fires when cooldown on chest has been set</li>
<li><b>ExtensionDisableEvent</b>: This event fires when any extension has been disabled</li>
<li><b>ExtensionEnableEvent</b>: This event fires when any extension has been enabled</li></ul>
<br>
<p align="center">
  <img src="https://i.imgur.com/NPWKgjz.png"/>
</p>

<p align="center">This is new way of adding features to RandomLootChest. All of the things that are not supposed to be in RandomLootChest, will be published as an addon/extension! Of course, the community also can create new features by creating extensions to this plugin!</p>

<h1 align="center">How to create an Extension?</h1>
<p>It's useful for those, who wants more than plugin offers itself. If you want to create for yourself or for RandomLootChest community, it's pretty simple! But first you need is that to add RandomLootChest dependency.</p>

```<repositories>
<repositories>
  <repository>
    <id>rlc-repo</id>
    <url>https://jitpack.io/</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>com.github.MrABCDevelopment</groupId>
    <artifactId>RandomLootChest</artifactId>
    <version>1.6.0-BETA</version>
    <scope>provided</scope>
  </dependency>
</dependencies>