# What are processes ?

Process system (You can open GUI, next open another GUI, your data haven't gone , you can transfer them to next GUI. This system can be used in plugin which you need configuration in GUI for user friendly)

AnvilGUI: https://github.com/WesJD/AnvilGUI

Library has to types of process.

Every sub process is one GUI to player.

Main process and sub process.

* Main process has list of sub process, one player can use one main process. Sub-processes runs one by one to the latest sub process.

* Sub process has methods to transfer data between other sub processes. 

## Add dependency
```xml
<dependency>
   <groupId>com.github.timsixth.T-GuiApi</groupId>
   <artifactId>processes</artifactId>
   <version>{VERSION}</version>
 </dependency>
<!-- Add this library is so important, without this library you don't have interactive anvils-->
<dependency>
   <groupId>net.wesjd</groupId>
   <artifactId>anvilgui</artifactId>
   <version>1.7.0-SNAPSHOT</version>
</dependency>
``` 
## Shading
```xml
<!-- Add this do relocations section in pom.xml-->
<relocation>
   <pattern>pl.timsixth.guilibrary.processes</pattern>
   <shadedPattern>{YOUR_PACKAGE}.processes</shadedPattern>
</relocation>

<relocation>
   <pattern>net.wesjd.anvilgui</pattern>
   <shadedPattern>{YOUR_PACKAGE}.anvilgui</shadedPattern>
</relocation>

<!-- Add this do filters section in pom.xml-->
<filter>
   <artifact>pl.timsixth:processes</artifact>
   <excludeDefaults>false</excludeDefaults>
   <includes>
      <include>{YOUR_PACKAGE}.processes</include>
   </includes>
</filter>

<filter>
   <artifact>net.wesjd.anvilgui:anvilgui</artifact>
   <excludeDefaults>false</excludeDefaults>
   <includes>
        <include>{YOUR_PACKAGE}.anvilgui</include>
   </includes>
</filter>
```

## Process methods
```java
String getName(); //Gets process name
boolean isCanceled(); //Checks that process is canceled
boolean isEnded(); //Checks that process is ended
boolean isStarted(); //Checks that process is started
void setCanceled(boolean canceled); //Sets new value of canceled
void setEnded(boolean ended); //Sets new value of ended
void setStarted(boolean started); //Sets new value of started
```
## How to create main process ?
Every main process must extend AbstractMainGuiProcess 

```java
public class CreateUserProcess extends AbstractMainGuiProcess {

    //use dependency injection to inject main class and other classes
    public CreateUserProcess(AbstractMenuManager menuManager, GuiApiPlugin guiApiPlugin) {
        super("CREATE_USER_PROCESS"); //process name, must be uniqe
        //register sub processes, order is so important
        //the first sub process is GiveNameSubProcess, the latest ChooseUserGroupSubProcess
        getGuiProcesses().add(new GiveNameSubProcess(guiApiPlugin));
        getGuiProcesses().add(new GiveSurnameSubProcess(guiApiPlugin));
        getGuiProcesses().add(new GiveAgeSubProcess(guiApiPlugin));
        getGuiProcesses().add(new ChooseUserGroupSubProcess(menuManager));
    }
}
```
## Main process methods
```java
runProcess(player, mainGuiProcess) //runs new main process
runSubProcess(player, subGuiProcess) //runs new sub process
endProcess(player, mainGuiProcess) //ends main process
MainGuiProcess getCurrentUserProcess(player) // Gets current player process
```
## How to create sub process ?

Every main process must extend AbstractSubGuiProcess. 

If you want to use anvil input, your class must implement WriteableInput. 

```java
public class GiveNameSubProcess extends AbstractSubGuiProcess implements WriteableInput {

    private final GuiApiPlugin guiApiPlugin;
    private final String GUI_NAME = "&a&lType user name"; //gui name, it's so important to declare this without ChatColor 

    public GiveNameSubProcess(GuiApiPlugin guiApiPlugin) {
        super("GIVE_NAME"); //sub process name, must be unique within main process
    }

    @Override
    public AnvilGUI.Builder getAnvilInput() { //create anvil input
        return new AnvilGUI.Builder()
                .itemLeft(new ItemStack(Material.PAPER))
                .itemOutput(new ItemStack(Material.PAPER))
                .title(ChatUtil.chatColor(GUI_NAME))
                .onClick((slot, stateSnapshot) -> {
                    if (slot != AnvilGUI.Slot.OUTPUT) {
                        return Collections.emptyList();
                    } else {
                        return Arrays.asList(
                                AnvilGUI.ResponseAction.close(),
                                AnvilGUI.ResponseAction.run(() -> this.transformData("name", stateSnapshot.getText())), //transfer data to next process 
                                AnvilGUI.ResponseAction.run(() -> this.setEnded(true)), //end this process, please don't forget this
                                AnvilGUI.ResponseAction.run(() -> ProcessRunner.runSubProcess(stateSnapshot.getPlayer(), this.nextProcess()))
                                //run next sub process, please don't forget this
                        );
                    }
                })
                .preventClose()
                .plugin(guiApiPlugin);
    }

    @Override
    public String getInventoryDisplayName() {
        return GUI_NAME;
    }
}
```

Without WriteableInput.
```java
public class ChooseUserGroupSubProcess extends AbstractSubGuiProcess {

    private final AbstractMenuManager menuManager; //inject menuManager

    private final Menu menu;

    public ChooseUserGroupSubProcess(AbstractMenuManager menuManager) {
        super("CHOOSE_USER_GROUP");  //sub process name, must be unique within main process
        this.menuManager = menuManager;
        this.menu = menuManager.getMenuByName("chooseUserGroup").orElse(null) //init menu 
    }

    @Override
    public String getInventoryDisplayName() {
        return menu.getDisplayName();
    }

    @Override
    public Inventory getInventory() {
        return menuManager.createMenu(menu); //create inventory
    }
}
```
## Sub process methods
```java
SubGuiProcess nextProcess(); //gets next process
SubGuiProcess previousProcess(); //gets previous process
Map<String, Object> transformedData(); //Gets transformed data from previous process
Object getDatum(String key); //Gets datum by key
void transformData(String key, Object value); //Transforms datum to next process
Inventory getInventory(); //Gets inventory to open.
void setPreviousProcess(SubGuiProcess nextProcess); //Sets next process
void setNextProcess(SubGuiProcess previousProcess); //Sets previousprocess
String getInventoryDisplayName(); //Gets inventory display name
```