# Getting Start
This guide will show you how you can start with our Framework. Start with the IDE Integration guide and then continue forward.

# IDE Integration
To integration our Framework into your Plugin please follow one of the following integration guides. Select depending on your IDE.

## Ecplise
1. Download the latest build from releases (https://github.com/chitter99/ContainerGUI/releases)
2. Add downloaded JAR to your projects build path (Right Click Project Name -> Build Path -> Add External Archives...)
![Navigation path for ecplise](https://github.com/chitter99/ContainerGUI/blob/master/screenshots/getting_started_ecplise1.png?raw=true)
3. You are done! 

## Intellij
Comming soon!

# Concept
ContainerGUI works with so-called Containers. Each Container represents the Inventory on one Players Screen. Every Container decides on it's, on how it's content should look like. Each Container holds ContainerItems which represent an ItemStack inside the Inventory. The ContainerItem defines how it should react to Player Interaction, for example when the Player presses on the ItemStack. With those two components, you will craft your Screens.

# Hello World
Together we will now create our First Container. You will need the "default" Spigot Plugin configuration, with a Main class, Spigot in Build Path and a plugin.yml. Where you have all that done, we start with creating a new class which extends the Container class. Add a new class with the following content.

```java
class HelloWorldContainer extends Container {
  public HelloWorldContainer(JavaPlugin plugin, Player player) {
    super(plugin, player);
  }
  
  @Override
  public void onLoad() {
    title = "Hello World";
  }
}
```

Great job! As you can read from the code we define the name/title of the Inventory in the onLoad method. The onLoad method is called once and is responsible for loading ContainerItems and setting metadata like title and size of the Inventory. **Never** set metadata in the constructor, this will cause your Container to malfunction.

Now all is left to do is to call our container. We do this simply by instantiate our created class. For test purposes, we will do this in the onCommand method of our test Plugin. Add the following method to your Main class (if you already created an onCommand method, adapt accordingly).

```java
@Override
public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
  new HelloWorldContainer(this, (Player) sender).show();
  return true;
}
```

Please now also make sure you defined a command in your plugin.yml.

When all that's done, build your Plugin and put both your Plugin and the ContainerGUI binary into the Plugin folder of your test server.

When you now enter the defined command you will be greeted by the following!

![HelloWorld Inventory](https://github.com/chitter99/ContainerGUI/blob/master/screenshots/getting_started_helloworld1.png?raw=true)

# onClose Event

# Predefined ContainerItems
ContainerGUI provides you with already made ContainerItems.

## CloseContainerItem
This item closes the current container when pressed. You can customize the appearance, name, lore and amount with the CustomerItem builder.
```java
last(new CloseContainerItem().type(Material.BARRIER).name("Close Menu").lore("Close the current Container"));
```
Sample code will add the close item at the end of the Inventory.

## NavigateContainerItem
When the user presses the item, he/her will be navigated to another Container. Use this as follows.
```java
put(new NavigationContainerItem(HelloWorldContainer.class).type(Material.CHEST).name("Hello World"));
```
As you can see, you need to specify a target class in the constructor of the item. The item then will create a new instance of this class when the user presses on the item. In the example, he will navigate to the HelloWorldContainer.

# Custom ContainerItem
A detailed guide to this code will follow shortly!
```java
class ClickMeContainerItem extends ContainerItem {
  @Override
  public void onLoad() {
    // Set displayName of ItemStack, for the personalized message we get the name of the Player via the Container reference
    displayName = "Hello " + container.getPlayer().getDisplayName();
    // This ContainerItem should look like a Chest
    material = Material.CHEST;
    // Lore is the text below the item name. You can add more than one lines
    lore.add("Just click me!");
  }
  @Override
  public void onClick(ContainerItemClickEvent event) {
    // onClick will be called when the player clicks on the ItemStack 
    // Get Player again via the Container reference and add a item to his/her inventory
    container.getPlayer().getInventory().addItem(new ItemStack(Material.BAKED_POTATO));
    // And send a message to the player
    container.getPlayer().sendMessage("Here you go!");
    // To prevent that the player is able to move the ItemStack to his inventory, we need to cancell the event
    // ContainerGUI does this for this but for the sake of this sample we will do this on ower own again
    event.setCancelled(true);
  }
}
```


