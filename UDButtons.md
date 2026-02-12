Most buttons in the game's UI use the **WBP_DefaultButton** user widget, found in Ursadeath\UI\Core; Specifically, all buttons with text in them. If the general style of the game's buttons needs to be altered, they can all be altered at once by editing WBP_DefaultButton widget blueprint. The blueprint also includes a set of variable for customizing each individual instance of the button.

Binding the DefaultButton's "Onclick" event can be used to set the button's behavior just like you would for a normal button.

The WBP_DefaultButton, as well the UDButton class that the widget is derived from, is made such that it can be edited with little fear of encountering strange or confusing errors, or otherwise breaking the build. However, make sure not to delete or change the names of the "Widget Size", "Font Size", or "Text" variables, as this is liable to break the format of all of the game's buttons.

# Why Doesn't Editing the Size Box/Text/etc. Work?

I've linked certain properties of the WBP_DefaultButton to variables so that they can be in other Widgets containing this button. For instance, the text displayed by the button is controlled by the Text variable, as opposed to changing it in the widget blueprint's Text Block like you normally would. You might notice that trying to change the Text Block's text directly will cause it to revert to whatever the custom made "Text" value is. 

If for some reason you need to change any of this behavior, you can find where this is coded in the blueprint's Pre Construct event. As long as you only edit the blueprint nodes, and don't delete the variables themselves, your changes shouldn't cause anything irreversible to happen.

# Do I Need to Do Anything When Placing the Button in Another Blueprint?

Nope! Once you bind the "OnClick" event, the button should work just like a typical Unreal Engine button. In fact, it will even work when using a controller!

# Custom UDButtons

If you want multiple preset button formats, don't be afraid to make child widget blueprints with the WBP_DefaultButton widget as the parent.

You can also, of course, make your own UDButton derived widget blueprints if you want different buttons with drastically different styles/formats. All you need to do this is to create a widget blueprint with "UDButton" class as its parent class (this is the C++ class the DefaultButton is derived from). Once the blueprint is created, you'll need to place a button named "Button" and a textblock named "ButtonText" for the blueprint to work! If these are not present in the widget blueprint when attempting to compile, Unreal Engine should helpfully remind you what components need to be placed and what they should be named. Also, to make your custom button work with controllers, you'll need to place a **WBP_ControllerButtonLink" anywhere in the widget blueprint and set the COntrollerButtonLink's "Linked Button" variable to be the button you placed earlier.