# Title
The title of your menu.

# Pages
The pages of your wiki you want to see in the menu, quoted and separated by one space.

Example:
```
'Install & run' 'Screenshots' 'FAQ'
```

You can also define some options **_by menu item_**:

Example:
```
'Install & run|_open_|' 'Screenshots' 'FAQ'
```
In this example, the menu item 'Install & run' will be opened by default.

Options are enclosed by "**|\_**" and "**\_|**".

Available options are:
- **open**
- **close**

> [!TIP]
> If you leave all options blank, sidebar will take all your wiki pages.
> 
> If you completed the **Pages** option once, your menu was saved, and you can leave "Pages" blank, until you want to change the order or the opened/closed option of one page.

# Footer
A footer for your menu.

# Opened
When true, all menus will be opened by default _(except those with the **close** option)_.

# Size
The size of your menu items.

Value: 1, 2, 3, 4, or 5.
