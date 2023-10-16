# Setup

The players HUD widget should be derived from the **UDPlayerHUDWidget** class. The **Player Controller** will automatically create and add whatever widget the **Player HUD Widget Class** is set to. You can find the game's player controller in the player blueprint folder.

An example of the HUD Widget is in the UI folder. It should already be connected to the Player Controller and have its Update Health/Energy events implemented.

Finally, if you get a weird crash that opens Visual Studio, most likely the Player Controller's **Player HUD Widget Class** value got set to "None".

# Health and Energy

To define what happens when the player's health/energy changes, use the respective **Update Health/Update Energy** events. These events output the new value of health/energy that the player has.

These events are called automatically whenever the player's health/energy are changed. You do not need to call these events anywhere and only need to script out what they do.

# Spawn Indicators

The **Enemy Spawn Indicator** widget for showing an enemy's spawn count can be found in the UI folder. When gameplay begins, the **PlayerHUDWidget** is populated with one Spawn Indicator for each enemy type in the game, with the exception of Squire type enemies (the smaller ones) which all share a single indicator. 

The Spawn Indicators are always set as children of the PlayerHUDWidget's **Spawn Indicator Container** value. This should be set in the widget's **OnInitialized** event, and can be set to be set to be any Panel Widget added to the HUD Widget. Panel Widgets include Horizontal/Vertical Boxes, Grids, etc. and have their own section in the "Designer" screen when placing widget components.

You can control the **subclass of Enemy Spawn Indicator** created by the HUD Widget by setting the HUD Widget's **Enemy Spawn Indicator Class** value.

Finally, the **Spawn Icons** for all non-Squire enemies can be found in the **DT_KnightSpawningData** data table in the "Enemies/Core" folder. The icon for Squire Type enemies can be edited in the **BP_UrsadeathGameInstance** blueprint. This blueprint is in the "Core" folder. You can also change which data table non-Squire enemies get their icons from in this blueprint if you need to do this for some reason (It should already be set to "DT_KnightSpawningData").


