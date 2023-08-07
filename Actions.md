# What are actions ?

Action executes when player click on item in inventory.<br>
Library has two types of action.<br>

The first simple action executes when player click on item in inventory.<br>
This type has only two variables in YAML. (action_name and arguments). <br>

The second action is a section action which must have extra section in YAML to work.<br>
This type must be enabled in MenuManager before use

First type
```yml
 click_action:
   type: 'SEND_MESSAGE' #action name
   args:
    - '&aKOKOS' #arguments is always list 
``` 

Second type
```yml
 click_action:
   type: 'GIVE_ITEMS' #action name
   args:
    - '' #arguments
     items: #extra section
       DIAMOND:
         amount: 1
```

## How to create actions in code ?
Every (simple) action must extend AbstractAction and implement ClickAction.<br>
In constructor must be name of action, the second param is optional.

```java
public class SendMessageAction extends AbstractAction implements ClickAction {

    public SendMessageAction() {
        super("SEND_MESSAGE", ActionType.CLICK //(optional));
    }

    // executes when player click on item
    @Override
    public void handleClickEvent(InventoryClickEvent event, MenuItem menuItem) {
        Player player = (Player) event.getWhoClicked();

        player.sendMessage(getMessage());

        event.setCancelled(true);
    }

    private String getMessage() {
        if (!hasArgs()) {
            throw new IllegalStateException("List of action arguments is empty (Action = " + getName() + " )");
        }

        return ChatUtil.chatColor(getArgs().get(0));
    }
}
```