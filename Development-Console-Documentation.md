# Player player
  
`player.Location()`  
Prints current location of player.  
Example: player.Location()  
Returns: x,y   
  
`player.Teleport(int x, int y)`  
Teleports player to coordinates x, y  
Example: player.Teleport(0,0)  
Returns: Null  
  

***
  
# World world  
  
`world.ChangeTile(Player.Location, int index)`  
Changes tile on current location to index  
Example: world.ChangeTile(player.Location(), 0)  
Returns: Null  
  
***  
  
# this  
  
`this.Clear()`  
Clears the console interface  
Example: this.Clear()  
Returns: Null  
  
`this.Quit()`  
Exits the game  
Example: this.Quit()  
Returns: Null  
  
***  
  
# player.Inventory  
  
`inventory.Clear()`  
Clears the inventory  
Example: inventory.Clear()  
Returns: Null  
  
`inventory.AddItem(Item item)`  
Adds item to inventory  
Example:   
`  
item = new Item(Constructor)  
inventory.AddItem(item)  
`  
Returns: Null  
  
`inventory.BuildDatabase()`  
Rebuilds the inventory database  
Example: inventory.BuildDatabase()  
Returns: Null  
  