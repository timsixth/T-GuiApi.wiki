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