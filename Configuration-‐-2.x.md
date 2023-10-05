# Getting started

```java
public final class YourPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        ConfigFile configFile = new ConfigFile(this); //inits config to load YAML files

        GUIApi guiApi = new GUIApi(this); //inits GUIApi 

        guiApi.getActionRegistration()
           .register(new NoneClickAction(), new SendMessageAction(), new GiveItemsActionImpl()); //Register actions

        YAMLMenuManager menuManager = new MenuManager(guiApi.getActionRegistration(), configFile); //create new instance of menuManager 
        //You don't have to write this if you want to use InMemoryMenuManager because this menager is default

        guiApi.setMenuManager(menuManager); //sets menuManager

        guiApi.getModuleManager().registerModule(new ProcessesModule(this)); //register processes module, if you want to use this module 
        //More information in Processes section 

        guiApi.registerMenuListener(); //register inventory click listener form GUIApi

        menuManager.load(); //loads menus from file or files
    }
```
## Configuration in YAML file

GUI file
<br>
You can create one gui in one file or more than one gui in single file.

```yaml
guis: #every gui file must have guis section
  test: #gui name, must be unique 
    displayname: '&a&lYours chests' #display name of gui name
    size: 54 #size
    empty_slots: #set empty slot filling 
      material: BLACK_STAINED_GLASS_PANE #material name
    slots: #slots section
      22: #slot number
        material: RED_WOOL #material name
        displayname: '&cList is empty2' #item displayName
        click_action: #click actiom
          type: 'GIVE_ITEMS' #name of action
          args: #args
            - ''
          items: #items to give 
            DIAMOND: #material name 
              amount: 1 #amount
      21:
        material: DIAMOND
        displayname: '&cList is empty'
        click_action:
          type: 'SEND_MESSAGE'
          args:
            - '&aKOKOS' #message to send
```