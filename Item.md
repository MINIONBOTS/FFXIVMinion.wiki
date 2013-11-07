#Item

- An Item is the central word we use for objects the Inventory. Items are returned by the [[Inventory]]("") or by Inventory:Get(itemid) for directly accessing it.
- The Item object is a lua metatable itself, meaning it has attributes as well as functions.

---
## Accessing an Item
- Here we are calling the [[Inventory]] to give us all [[Item]]s of a type 1000 ( all equiped items). The 'd' - debug prints into the console the ID of the Item as well as the Name. 

Available filters are type, and category
- Example:
```lua
-- type 1000 is your equiped inventory, refer to the InventoryBag enum
local item = Inventory("type=1000")
if ( item) then
   local i,item= next(item)
   while (i~=nil and item ~=nil) do
      -- the 'd' command is a global command for printing out information into the console
      d("item: ".. tostring(item.id).. " ItemName: "..item.name)
      i,action = next (item,i)
   end  
end
```
- The returned **item** is a lua table.
- The Action attributes can be accessed like this:
```lua
-- the 'd' command is a global command for printing out information into the console
d(item.id)
-- returns the ID of that item
d(item.isready)
-- returns true/false if the item is useable
d(item.category)
-- returns the ItemCategory of the item
d(item.bagid)
-- returns the bag id that the item resides in
```

---

### Item Attributes
<dl>
  <dt>name</dt>
  <dd>Returns Name (string).</dd>

  <dt>id</dt>
  <dd>Returns ID (number).</dd>

  <dt>category</dt>
  <dd>Returns the <a href="Enumerations#itemcategory">ITEMCATEGORY</a>(number).</dd>
 
  <dt>slot</dt>
  <dd>Returns the slot-index of the bag where the item is in(number).</dd>

  <dt>type</dt>
  <dd>Returns the <a href="Enumerations#inventorytype">INVENTORYTYPE</a> the item is in.</dd>

  <dt>condition</dt>
  <dd>Returns the condition of the item </dd>

  <dt>count</dt>
  <dd>Returns the stack count of the item.</dd>

  <dt>max</dt>
  <dd>Returns maximum stack count</dd>

  <dt>isready</dt>
  <dd>Returns if the item can be used(boolean).</dd>


</dl>

### Item Functions
- Each Item has functions that can be used directly. In this example we are getting the item with the unique ID "4551", which is generic potion, and we are just use it.
```lua

local item= Inventory:Get(4551)
if ( item and item.isready ) then
   item:Use()
end
```
<dl>
  <dt>:Use()</dt>
  <dd>Use the item on yourself</dd>

  <dt>:Use(EntityID)</dt>
  <dd>Attempts to use the item on the specified entity id</dd>

  <dt>:Repair()</dt>
  <dd>Repairs the item</dd>

</dl>