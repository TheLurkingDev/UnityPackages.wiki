* Add ManagerRepo to emtpy game object in scene (found within root of Assets directory - location should be refactored)
* Add DialogManager and EventManager to empty game objects bearing the same names and that are both children of the game object containing ManagerRepo
* Add Npc script to desired npc gameobject
* Rename game object to desired name for npc
* Set `PlayerInputField` to call `DialogManager.HandlePlayerResponse` On End Edit String
* * Select the DialogManager game object in the `On End Edit` event

