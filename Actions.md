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