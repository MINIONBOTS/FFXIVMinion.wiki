# Inventory
 Inventory returns a lua table, that contains a table of [[Item]]s

## Accessing the Inventory
- The Inventory can be called with several **filters**, seperated by comma, which can be combined to get the [[Item]]s wanted. Make sure you use a combination of filters which can be logically combined.
- NOTE: The index value of items in a returned result-table is just a random counter and is unlike the EntityList NOT representing the itemID!
- Example:
```lua
-- this will return all currently equipped items
local inv= Inventory("type=FFXIV.INVENTORYTYPE.INV_EQUIPPED")
if ( inv ) then
   local i,item= next(inv)
   while (i~=nil and item~=nil) do
      -- the 'd' command is a global command for printing out information into the console
      d("itemid: ".. tostring(item.id).. " ItemName: "..item.name)  
      local i,item= next(inv,i)  
   end  
end
```

---

### Inventory Filters
<dl>
  <dt>type=INVENTORYTYPE</dt>
  <dd>Returns all items with the type <a href="Enumerations#inventorytype">INVENTORYTYPE</a>.</br>
Can do multiple types by separating them with a ";".</dd>
  <dd>Inventory("type=1;2;45678;banana") <a href="http://www.mmominion.com/Thread-Inventory-API-Question">forum post</a></dd>

  <dt>itemid=number</dt>
  <dd>Returns items with the given id.</dd>

  <dt>category=ITEMCATEGORY</dt>
  <dd>Returns items of <a href="Enumerations#itemcategory">ITEMCATEGORY</a>.</dd>

</dl>


### Inventory Functions
<dl>
  <dt>:Get(itemid)</dt>
  <dd>Returns the [[Item]] from the Inventory which has the !itemid". If that [[Item]] does not exist, an empty table will be returned.</dd>
</dl>

<dl>
  <dt>:MaxSlots()</dt>
  <dd>Returns the maximum slots of your main inventory</dd>
</dl>

<dl>
  <dt>:FreeSlots()</dt>
  <dd>Returns the amount of free slots in your main inventory</dd>
</dl>

<dl>
  <dt>:UsedSlots</dt>
  <dd>Returns the amount of used slots in your main inventory.</dd>
</dl>