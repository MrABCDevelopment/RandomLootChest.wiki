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
<li><b>ExtensionEnableEvent</b>: This event fires when any extension has been enabled</li>
<li><b>PlayerInteractChestEvent</b>: This event fires when player interacts with chest from this plugin</li></ul>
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
    <version>v1.8.4.1</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
```

<p>Let's get into it! There are few requirements if you want your extension to work:
<ul><li>Main class of your Extension project</li>
<li>extension.yml have 5 attributes (3 of them are required to work)</li></ul>

So, first we need to know is how to fill extension.yml file. Let's start with all things that we can put into this file:
<ul><li><b>name</b> - it's an Extension name</li>
<li><b>main</b> - this is really important one, here you put path to your class, like: me.dreamdevs.github.randomlootchest.RandomLootChestMain</li>
<li><b>version</b> - it's version of your project</li>
<li><b>author</b> - it's an optional one, but you can put your name here</li>
<li><b>icon</b> - it's an optional one; here you put material that will show in extension menu
<br>
Let's start with some coding...

```
package example.ExampleMain;

public class ExampleMain extends Extension {

    @Override
    public void onExtensionEnable() {
        // Do something on extension enable
    }

    @Override
    public void onExtensionDisable() {
        // Do something on extension disable
    }

}
```

<h1 align="center">Is there any published API?</h1>
<p align="center">Unfortunately, there's not yet published API on any website, but you can find classes to use in your project right here: <a href="https://github.com/MrABCDevelopment/RandomLootChest/tree/main/chest-api/src/main/java/me/dreamdevs/randomlootchest/api">api package</a></p>

<h1 align="center">Will I get any support, if I publish my extension project?</h1>
<p align="center">Of course you will get any support, even if you don't publish your extension project.</p>