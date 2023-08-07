# Getting started

```java
public final class YourPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        ConfigFile configFile = new ConfigFile(this); //inits config to load YAML files

        GUIApi guiApi = new GUIApi(this); //inits GUIApi 

        guiApi.getActionRegistration()
           .register(new NoneClickAction(), new SendMessageAction(), new GiveItemsActionImpl(), new ChooseUserGroupAction()); //Register actions

        YAMLMenuManager menuManager = new MenuManager(guiApi.getActionRegistration(), configFile); //create new instance of menuManager 
        //You don't have to write this if you want to use InMemoryMenuManager because this menager is default

        guiApi.setMenuManager(menuManager); //sets menuManager

        guiApi.getModuleManager().registerModule(new ProcessesModule(this)); //register processes module, if you want to use this module 
        //More information in Processes section 

        menuManager.load(); //loads menus from file or files
    }
```