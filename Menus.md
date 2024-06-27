# Getting started 
You can create menus to two different way.<br>
The first, you can create menu by Builder and save it in memory.<br>
The second, you can create menu in YAML file.

## How to create menus and menu items by Builder ?

```java
//This method must be called in onEnabled method in your main class.
private void createInMemoryGUI(AbstractMenuManager menuManager) {

        SendMessageAction sendMessageAction = new SendMessageAction(); //create instance of action
        sendMessageAction.setArgs(Collections.singletonList("&cTest")); //set arguments

        Set<MenuItem> items2 = new HashSet<>(); //create HashSet to add new item
        items2.add(MenuItem.builder() //use Builder to create MenuItem
                .displayName("&a&l123") //set display name
                .slot(1) //set slot
                .action(sendMessageAction) //set action (optional)
                .material(Material.DIAMOND) //set material
                .lore(Arrays.asList(...)) //set lore (optional)
                .enchantments(Map.of(Enchantment => Level)) //set enchants (optional)
                .price(120) //set price, thanks to you can create shop in YAML (optional) 
                .itemFlags(Arrays.asList(ItemFlag.HIDE_ENCHANTS)) //sets item flags (optional)
                .textures("your_texture") //sets textures, the material must be PLAYER_HEAD, you can get textures from: https://freshcoal.com/maincollection
                .build()); //and build

        Menu inMemory2 = Menu.builder() //use Builder to create Menu
                .displayName("&a&l2Gui") //set display name
                .name("in_memory2") //set name, must be uniqe 
                .size(27) //set size
                .items(items2) //set list of items
                .emptySlotFilling(new EmptySlotFilling(Material.BLACK_STAINED_GLASS)) //set empty slot filling (optional)
                .build(); //and build

        menuManager.getMenus().add(inMemory2); //add new menu to list 
    }
```
## How to create menu and menu items in YAML?

GUI file
<br>
You can create one gui in one file or more than one gui in single file.

```yaml
guis: #every gui file must have guis section
  test: #gui name, must be uniqe
    displayname: '&a&lYours chests' #display name of gui name
    size: 54 #size
    empty_slots: #set empty slot filling 
      material: BLACK_STAINED_GLASS_PANE #material name
    slots: #slots section
      22: #slot number
        material: RED_WOOL #material name
        displayname: '&aGive diamond' #item displayName
        click_action: #click action
          type: 'GIVE_ITEMS' #name of action
          args: #args
            - ''
          items: #items to give 
            DIAMOND: #material name 
              amount: 1 #amount
      21:
        material: DIAMOND
        displayname: '&cSend message'
        itemFlags:
          - HIDE_ENCHANTS
        click_action:
          type: 'SEND_MESSAGE'
          args:
            - '&aKOKOS' #message to send
      22:
        material: PLAYER_HEAD
        displayname: '&ccustom head'
        textures: 'your_texture'
        itemFlags:
          - HIDE_ENCHANTS
        click_action:
          type: 'SEND_MESSAGE'
          args:
            - '&aKOKOS' #message to send
```
## How to get the menu by name?

```java
Optional<Menu> testMenuOptional = menuManager.getMenuByName("test");

if (!testMenuOptional.ifPresent()) return;

Menu testMenu = testMenuOptional.get();
```
## How to open menu?

```java
Inventory inventory = menuManager.createMenu(testMenu); //without placeholders

Map<String, String> placeholders = new HashMap<>();
placeholders.put("{username}", "test");

Inventory inventory = menuManager.createMenu(testMenu, placeholders); //with placeholders

player.openInventory(inventory);
```
## How to create a paginated menu?

```java
PaginatedMenu paginatedMenu = new PaginatedMenu(27, "paginatedMenu", "pages"); 

//users - get your users list from DB or something else 

paginatedMenu.setData(users); //set your list of data
paginatedMenu.setItemsPerPage(10); //set items per page
paginatedMenu.useDefaultStaticItems(); // you can use default static items (There are two arrows, the first one sets the next page, the second the previous page)

menuManager.getPaginatedMenus().add(paginatedMenu); //register paginated menu in paginated menus list
```

## How to add custom static items?
```java
paginatedMenu.getStaticItems().add(new MenuItem(...));
```

## Which one model can be added to paginated menu data?
Every model must implement Generable interface
```java
@Data
public class User implements Generable {

    private final String name;
    private final String surname;
    private final int age;
    private final Group group;

    @Override
    public MenuItem getGeneratedItem(int slot) { //sets item's way to display
        return new MenuItem(slot, Material.PLAYER_HEAD, name + " " + surname, Arrays.asList("Age: " + age, "Group: " + group.getColor() + group));
    }
}
```
## How to open a paginated menu?
```java
Optional<Inventory> inventoryOptional = menuManager.createPaginatedMenu(paginatedMenu); //opens menu with the same data for everyone

Optional<Inventory> inventoryOptional1 = menuManager.createPaginatedMenu(player, paginatedMenu); //opens menu with data for only one player

if (!inventoryOptional.isPresent(()) return;

player.openInventory(inventoryOptional.get());

```