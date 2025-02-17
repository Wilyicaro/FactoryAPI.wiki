These are `.json` files loaded into the directory and subdirectories of `<namespace>:ui_definitions/`, that can change all the game interfaces.

To make it easier to understand, they will be divided into 3 topics, the `Target UI`, `Apply Conditions` and the `Elements`.

`--> (*explanation) = JSON Entry Note`

## Target UI
It's a way for UI Definition to be applied to interfaces.

### Example
```
"targetUI": "title_screen",
"targetType": "id" (default)
"targetRange": "instance" (default)
```
### Description
- `targetUI` -> the identifier, class name or screen title [component](https://minecraft.wiki/w/Raw_JSON_text_format), respectively depending on the `targetType`
- `targetType` -> `id` | `class` | `screenTitle`
- `targetRange` -> `instance`(any instance of the selected interface class) | `class` (only the selected interface class)


Identifiers are generally used for vanilla UI classes, since they can basically be named differently depending on the mod loader, but mod UIs don't need them.  
The ones added by default can be found [here](https://github.com/Wilyicaro/FactoryAPI/wiki/Default-UI-Class-Identifiers)

## Apply Conditions
It's a field in the UI Definition or in one of its elements that supports boolean expressions, which controls whether it will be applied or not.  
Once it has not been applied, it can only be applied again when the screen is reloaded (when it is resized, for example).

### Example
```
"applyCondition": "${windowHeight}>=720"
```
### Description
- `applyCondition` -> accepts boolean values or boolean expressions