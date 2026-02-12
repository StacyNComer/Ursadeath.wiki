Most buttons in the game's UI use the **WBP_DefaultButton** user widget, found in Ursadeath\UI\Core; Specifically, all buttons with text in them. If the general style of the game's buttons needs to be altered, they can all be altered at once by editing WBP_DefaultButton widget blueprint. The blueprint also includes a set of variable for customizing each individual instance of the button.

The WBP_DefaultButton, as well the UDButton class that the widget is derived from, is such that it can be edited with little fear of encountering strange or confusing errors, or otherwise breaking the build. However, make sure not to delete or change the names of the "Widget Size", "Font Size", or "Text" variables, as this is liable to break the format of all of the game's buttons.

# Why Doesn't Editing the Size Box/Text/etc. Work?

I've linked certain properties of the WBP_DefaultButton to variables so that they can be in other Widgets containing this button. For instance, the text displayed by the button is controlled by the Text variable, as opposed to changing it in the widget blueprint's Text Block like you normally would. You might notice that trying to change the Text Block's text directly will cause it to revert to whatever the custom made "Text" value is. 

If for some reason you need to change any of this behavior, you can find where this is coded in the blueprint's Pre Construct event. As long as you only edit the blueprint nodes, and don't delete the variables themselves, your changes shouldn't cause anything irreversible to happen.

# Custom UDButtons

You can also, of course, make your own UDButton derived widget blueprints. You just need to create a widget blueprint with "UDButton" class as its parent class (this is the C++ class the DefaultButton is derived from). All you need to do afterwards is place a button named "Button" and a textblock named "ButtonText" for the blueprint to work! If these are not present in the widget blueprint when attempting to compile, Unreal Engine should helpfully remind you what components need to be placed and what they should be named.