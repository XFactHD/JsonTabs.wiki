# JsonTabs

This is the documentation of the directory and file structure used by the JsonTabs to add custom data-driven creative mode tabs.

## Directory structure

When the game is first started with the JsonTabs mod, the `jsontabs` directory will be created in the game directory (i.e. next to configs, saves, etc.).
This directory contains the creative tab definition files as well as a `resources` directory which acts as a resource pack and is intended for the translation file containing the tab title translations and custom background and tab textures if those features are used by any of the configured tabs.

## Creative tab definition

The full structure of a creative tab definition file including all optional options is as follows:

```json
{
    "name": "minecraft:tools",
    "after": [ "minecraft:foodstuffs" ],
    "before": [ "minecraft:combat" ],
    "icon": "minecraft:iron_axe",
    "use_vanilla": false,
    "no_title": false,
    "no_scrollbar": false,
    "background": "minecraft:textures/gui/container/creative_inventory/tab_items.png",
    "label_color": "0x404040",
    "slot_color": "0x80FFFFFF",
    "search_bar": false,
    "search_bar_width": 89,
    "tab_image": "minecraft:textures/gui/container/creative_inventory/tabs.png"
    "contents": [
        "minecraft:shears",
        {
            "name": "minecraft:enchanted_book",
            "data": "{StoredEnchantments:[{id:\"minecraft:efficiency\",lvl:5s}]}"
        }
    ]
}
```

### Required options

- `name`: The internal name of the tab, must be unique across all loaded tab definitions
- `after`: A list of tab names this tab should be ordered after. Can be left empty
- `before`: A list of tab names this tab should be ordered before. Can be left empty
- `icon`: An [item declaration](https://github.com/XFactHD/JsonTabs/wiki/JsonTabs#item-declaration) to use for the tab's icon
- `contents`: A list of [item declarations](https://github.com/XFactHD/JsonTabs/wiki/JsonTabs#item-declaration) making up the tab's contents

### Optional options

- `use_vanilla`: If present and true, the [vanilla creative tab](https://github.com/XFactHD/JsonTabs/wiki/JsonTabs#vanilla-tabs) with the name specified in the `name` field will be reinstated. This leads to all fields except `name`, `before` and `after` being ignored. If this is true but the specified tab name is not a vanilla tab, an error will be logged and the tab definition is ignored
- `no_title`: If present and true, the tab's title is hidden
- `no_scrollbar`: If present and true, the tab's scrollbar is hidden
- `background`: If present, the specified resource location will be used as the background texture of the tab
- `label_color`: If present, the specified RGB [color value](https://github.com/XFactHD/JsonTabs/wiki/JsonTabs#color-values) is used for the tab title
- `slot_color`: If present, the specified ARGB [color value](https://github.com/XFactHD/JsonTabs/wiki/JsonTabs#color-values) is used for the slot hover overlay
- `search_bar`: If present and true, a search bar will be added to the tab
- `search_bar_width`: If present and `search_bar` is present and true, the specified value will be used as the width in pixels of the search bar
- `tab_image`: If present, the specified resource location will be used as the texture of the top and bottom tab buttons and the scrollbar slider

### Item declaration

For simple items, the item declaration consists of a single string representing the item's registry name (i.e. `"minecraft:iron_axe"`).

For items requiring additional data, such as potions or enchanted books, the item declaration is an object consisting of the item's registry name and stringified representation of the NBT data to be added to the stack:
```json
{
    "name": "minecraft:enchanted_book",
    "data": "{StoredEnchantments:[{id:\"minecraft:efficiency\",lvl:5s}]}"
}
```
The syntaxt of the NBT data is equivalent to the syntax used in commands.

### Color values

Color values can be represented as an integer literal (`255`) or a stringified decimal (`"255"`), hexadecimal (`"0xFF"`) or octal (`"0377"`) integer.

### Vanilla tabs

The names of the vanilla tabs can be found here: https://github.com/XFactHD/JsonTabs/blob/1.19.3/src/main/java/xfacthd/jsontabs/tabs/VanillaTabs.java#L11-L20