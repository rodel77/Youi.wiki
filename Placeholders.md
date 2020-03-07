# Placeholders

Placeholders are the way to create interactive (buttons) and dynamic (changing) items.

They are "tags" applied to items, for example, say you have an UI with basic navigation, therefore you'll have placeholders: `back`, `next` and `close`. Then users can assign those placeholders to items in order to make them usable.

## For Users

While you are [editing](wiki/Editing) an UI you can use `/youi placeholder list` to see the list of available placeholders.

If you want to add a placeholder to an item just put it in your hand and use `/youi placeholder add <placeholder-name>`, you item will look something like this:

![Item with placeholder](https://i.imgur.com/MyLP1WT.png)

You can now add this item to the editing menu and it should do thing expected.

In addition to that you can use `/youi placeholder remove <placeholder-name>` to remove a placeholder and `/youi placeholder clear` to remove all placeholders from an item.

@TODO: Placeholder data

## For Developers

Then you create a new `Template` you can add new placeholders using the method `new Template(...).registerPlaceholder(new Placeholder(<placeholder_name>).setDescription(<placeholder_description>))`.

You can also add default placeholders (these will be added by default with users create a new inventory based on your template)