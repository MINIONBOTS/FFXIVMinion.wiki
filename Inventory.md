# Inventory
 Inventory returns a lua table, that contains a table of [[Item]]s

## Accessing the Iventory
- The Inventory can be called with several **filters**, seperated by comma, which can be combined to get the entity(-ies) wanted. Make sure you use a combination of filters which can logically combined.
- Example:
```lua
local inv= Iventory("nearest,onmesh,gatherable,maxdistance=20")
if ( inv) then
   local i,item= next(inv)
   while (i~=nil and item~=nil) do
      -- the 'd' command is a global command for printing out information into the console
      d("itemid: ".. tostring(i).. " Entity : "..item.name)  
      local i,item= next(item,i)  
   end  
end
```

---

### Inventory Filters
<dl>
  <dt>type=INVENTORYTYPE</dt>
  <dd>Returns all items with the type <a href="Enumerations#inventorytype">INVENTORYTYPE</a>.</dd>

  <dt>itemid=number</dt>
  <dd>Returns items with the given id.</dd>

  <dt>category=ITEMCATEGORY</dt>
  <dd>Returns items of <a href="Enumerations#itemcategory">ITEMCATEGORY</a>.</dd>

</dl>


### Item Functions
<dl>
  <dt>:Get(itemid)</dt>
  <dd>Returns the [[Item]] from the Inventory which has the itemid "number". If that [[Item]] does not exist, an empty table will be returned.</dd>
</dl>