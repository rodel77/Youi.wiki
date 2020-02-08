# What is Youi?
Youi its an API that allow plugins to create configurable UIs, providing an editor to allow owners to customize them. Therefore, plugins will have to add support for Youi to work with them.

# What is not Youi?
Youi is not a generic UI creator that executes commands.

# Hands on!

## How to edit menus
You can use `/youi list templates` to list the available templates.

Once you have a plugin that does support Youi, you can create menus using:

`/youi create <template> <name>`
* template: A plugin-defined menu name that will be replaced by our new customized UI, this name has a nomenclature like this: `<PLUGIN_NAME>:<TEMPLATE_NAME>`
* name: This is the name you want to assign to an UI, this will be used in latter commands

For example my premium resource [MarketPlace](https://www.spigotmc.org/resources/48526/) which supports Youi, have a template called `marketplace:search_menu` so you can use `/youi create marketplace:search_menu my_search_menu`, this will open the new menu based on the template, ready to edit.

You can now list all created menus with `/youi list menus`, this should show your newly created menu.

To resume the menu just use `/youi resume` or in case you were not editing a previous menu, or you can to open a new one, `/youi resume <menu_name>` will open a specific one.

From now on, you can move the items, add new ones and it will save each time you close the inventory, but **be careful**, changing the position of interactive buttons or similars would not work as expected, that's why Youi have "placeholders"

## Placeholders

When having an active session (previously used the resume command or created a menu), you can use `/youi placeholder` to open the placeholder menu. This menu may show all slots that contains a placeholder, like interactive items, dynamic or similars. You can remove all placeholders of a slot by shift-clicking on it, or add a new placeholder by clicking on it and typing `/youi placeholder <name-of-placeholder>`.