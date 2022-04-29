# ItemEdit wiki

### How to install:
1. Get the jar file from [spigot resource page](https://www.spigotmc.org/resources/itemtag-1-8-x-1-17-x.89634/)
2. Place the file on your plugins folder of your server
3. Restart your server

## Commands
 All the commands provide tab complete support and most of feedback messages are also clickable and hoverable
### /ItemEdit
 Command to edit the item in your hand<br>
 Aliases: /ie

### /ServerItem
 Command to keep a registry of items, saved items are accessible to any player with permission to use this command and also to console<br>
 Aliases: /si

### /ItemStorage
 Command to keep a **private** registry of items, saved items are accessible only to the owner<br>
 Aliases: /is

### /ItemEditReload
 Command to reload the configuration files withouth reloading the whole server

### /ItemEditImport
 Command to import items saved on other plugins, for migration purpose

## External Plugins support
### Vault
When Vault is installed with an economy provider `/serveritem` command allow to sell/buy registered items with `/si sell` and `/si buy`

### PlaceholderApi
Items given to players with `/si give` or `/si sell` commands also replace any placeholder inside item name or lore

### ShopGuiPlus
You can set ServerItem items on ShopGuiPlus shops, to do that you need to put `serveritem: <your serveritem id>` inside the configuration files
```
    1:
      type: item
      item:
        serveritem: my_serveritem_id
        quantity: 1
      buyPrice: 80
      sellPrice: 20
      slot: 34
```
### MythicMobs


### Hook into ItemEdit
As of 0.96.1.11 Towny can be accessed via the jitpack.io repo.

If you use Maven you may enter the text below into your pom.xml file:
```
  <repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
  </repositories>
  <dependencies>
	<dependency>
	    <groupId>com.github.emanondev</groupId>
	    <artifactId>ItemEdit</artifactId>
	    <version>2.17</version>
	    <scope>provided</scope>
	</dependency>
  </dependencies>  
```
Alternatively, if you are using Gradle, you may copy the text below into your gradle.build file:
```
repositories {
    maven { url = 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.emanondev:ItemEdit:2.17'
}
```