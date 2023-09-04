The players HUD widget should be derived from the **UDPlayerHUDWidget** class. To define what happens when the player's health/energy changes, use the respective **Update Health/Update Energy** events.

The player controller will automatically create and add whatever widget the **Player HUD Widget Class** is set to. You can find the game's player controller in the player blueprint folder.

An example of the HUD Widget is in the UI folder. It should already be connected to the Player Controller and have its Update Health/Energy events implemented.

Finally, if you get a weird crash that opens Visual Studio, most likely the Player Controller's **Player HUD Widget Class** value got set to "None".