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
`world.ChangeTile(int x, int y, int index)`   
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
  
`this.NewItem(string type, int id, string name, int weight, string[] args)`  
Creates new Item of type. args = additional parameters as need per item type.   
Example: item = this.NewItem("tool", 0, "axe", 0, "0")  
Returns: Item item  
  
`this.Testing()`  
Enables/Disables testing mode   
Example: this.Testing()  
Returns: null  
  
***  
  
# player.Inventory  
  
`inventory.Clear()`  
Clears the inventory  
Example: inventory.Clear()  
Returns: Null  
  
`inventory.AddItem(Item item)`  
Adds item to inventory  
Example: tool = this.NewItem("tool", 0, "axe", 0, 1); inventory.AddItem(tool)  
Returns: Null  
  
`inventory.BuildDatabase()`  
Rebuilds the inventory database  
Example: inventory.BuildDatabase()  
Returns: Null  
  
`inventory.ListInventory()`  
Lists current inventory  
Example: inventory.ListInventory()  
Returns: s(n)  