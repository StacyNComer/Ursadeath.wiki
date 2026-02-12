Most buttons in the game's UI use the **WBP_UDButton** user widget, found in Ursadeath\UI\Core; Specifically, all buttons with text in them. If the general style of the game's buttons needs to be altered, they can all be altered at once by editing WBP_UDButton widget blueprint. The blueprint also includes a set of variable for customizing each individual instance of the button.

The WBP_UDButton, as well the UDButton class that the widget is derived from, is such that it can be edited with little fear of encountering strange or confusing errors, or otherwise breaking the build. However, make sure not to delete or change the names of the "Widget Size" or "Font Size" variables, as this is liable to break the format of all of the game's buttons.

# Adding New Parameters

You should be able to add new parameters to the WBP_UDButton