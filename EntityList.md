# EntityList
- The EntityList is a lua metatable.

---
## Accessing the EntityList
- The EntityList can be called with several **filters**, seperated by comma, which can be combined to get the object(s) wanted. Make sure you use a combination of filters which can logically combined, meaning, using "nearest,lowesthealth" wont work, since each of it excludes the usage of the other.
- Example:
```lua
local el = EntityList("nearest,onmesh,gatherable,maxdistance=20")
if ( el ) then
   local i,e = next(el)
   while (i~=nil and e~=nil) do
      -- the 'd' command is a global command for printing out information into the console
      d("EntityIndex: ".. tostring(i).. " EntityTableWithAllData : "..tostring(e))  
      local i,e = next(el)  
   end  
end
```

---

### EntityList Filters
<dl>
  <dt>maxdistance=number</dt>
  <dd>Returns Entities within a distance of "number".</dd>

  <dt>mindistance=number</dt>
  <dd>Returns Entities beyond a distance of "number".</dd>

  <dt>nearest</dt>
  <dd>Returns the closest Entity.</dd>

  <dt>targetingme</dt>
  <dd>Returns Entities which are targeting the player.</dd>

  <dt>targeting=number</dt>
  <dd>Returns Entities which target the entity with the ID "number".</dd>

  <dt>los</dt>
  <dd>Returns Entities within line of sight to the player.</dd>

  <dt>alive</dt>
  <dd>Returns Entities with health > 0.</dd>

  <dt>dead</dt>
  <dd>Returns Entities with health == 0.</dd>

  <dt>onmesh</dt>
  <dd>Returns Entities which are on the navigation mesh.</dd>

  <dt>gatherable</dt>
  <dd>Returns Entities which you can gather or harvest.</dd>

  <dt>minlevel=number</dt>
  <dd>Returns Entities with a level higher than "number".</dd>

  <dt>maxlevel=number</dt>
  <dd>Returns Entities with a level lower than "number".</dd>

  <dt>lowesthealth</dt>
  <dd>Returns the Entity with the lowest health.</dd>

  <dt>shortestpath</dt>
  <dd>Returns the Entity with the shortest path (navigation path, not direct distance!).</dd>

  <dt>type=number</dt>
  <dd>Returns Entities with the enum <a href="https://github.com/MMOMinion/FFXIVMinion/wiki/Enumerations#entitytype">entitytype</a> "number"</dd>

  <dt>chartype=number</dt>
  <dd>Returns Entities with the enum chartype "number"</dd>

  <dt>exclude=number</dt>
  <dd>Returns Entities without the one with the entityID "number"</dd>

  <dt>aggro</dt>
  <dd>Returns Entities which are having aggro towards the player.</dd>

  <dt>attackable</dt>
  <dd>Returns Entities which you can attack.</dd>

  <dt>fateid=number</dt>
  <dd>Returns Entities which belong to the fate with the ID "number".</dd>

  <dt>distanceto=number</dt>
  <dd>Calculates every distance-filter towards the entityID passed as "number" instead of the player.</dd>
</dl>
