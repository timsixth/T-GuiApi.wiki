# Getting started

You don't have to configure manager if you use InMemoryMenuManager (default).<br>
If do you want to use YAMLMenuManger you must extend by this class.

## Configure MenuManager

ConfigFile: https://github.com/timsixth/T-GuiApi/blob/main/example-plugin/src/main/java/pl/timsixth/guilibrary/example/config/ConfigFile.java

```java
public class MenuManager extends YAMLMenuManager {

    private final ConfigFile configFile; //inject ConfigFile or other class where you have initialized files.
    //You can use config.yml, to do that inject your main class, but I don't recommend to use config.yml.    

    public MenuManager(ActionRegistration actionRegistration, ConfigFile configFile) {
        super(actionRegistration);
        this.configFile = configFile; //init your config class in constructor
    }

    @Override
    public void load() { 
        load(configFile.getYmlGuis()); //load your file. The method expects YamlConfiguration.
    }
}

```