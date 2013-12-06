# EntityList
- The EntityList is a lua metatable.
- The EntityList returns a lua table, where the index of each entry represents the **EntityID** and the value at this index is an objects of type <a href="Entity">ENTITY</a>.
- At the Index of this table you can find the [[AGGROLIST]] and the [[PARTYMEMBERLIST]] as well as functions to call.

---
## Accessing the EntityList
- The EntityList can be called with several **filters**, seperated by comma, which can be combined to get the entity(-ies) wanted. Make sure you use a combination of filters which can logically combined, meaning, using "nearest,lowesthealth" wont work, since each of it excludes the usage of the other.
- Example:
```lua
local el = EntityList("nearest,onmesh,gatherable,maxdistance=20")
if ( el ) then
   local i,e = next(el)
   while (i~=nil and e~=nil) do
      -- the 'd' command is a global command for printing out information into the console
      d("EntityID: ".. tostring(i).. " Entity : "..tostring(e))  
      local i,e = next(el,i)  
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

  <dt>aggressive</dt>
  <dd>Returns aggressive Entities</dd>

  <dt>friendly</dt>
  <dd>Returns friendly Entities</dd>

  <dt>incombat</dt>
  <dd>Returns Entities which are incombat</dd>

  <dt>notincombat</dt>
  <dd>Returns Entities which are not in combat</dd>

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
  <dd>Returns Entities with the enum <a href="Enumerations#entitytype">ENTITYTYPE</a> "number"</dd>

  <dt>chartype=number</dt>
  <dd>Returns Entities with the enum <a href="Enumerations#charactertype">CHARACTERTYPE</a>"number"</dd>

  <dt>contentid=number</dt>
  <dd>Returns Entities which have the given contentID, this can be used to search for specific NPCs/Enemies/Targets. Has been changed to also accept a list of content id's separated by a semicolon.
</dd>

  <dt>exclude_contentid=number</dt>
  <dd>Returns Entities which do not have the given contentID, this can be used to exclude specific NPCs/Enemies/Targets. Also accept a list of content id's separated by a semicolon.
</dd>

  <dt>exclude=number</dt>
  <dd>Returns Entities without the one with the entityID "number". Has been changed to also accept a list of entity id's separated by a semicolon.</dd>

  <dt>aggro</dt>
  <dd>Returns Entities which are having aggro towards the player.</dd>

  <dt>attackable</dt>
  <dd>Returns Entities which you can attack.</dd>

  <dt>ownerid=number</dt>
  <dd>Returns the Entity which has an owner with the ID "number". This can be used to get for ex. the Pet from the Player</dd>

  <dt>fateid=number</dt>
  <dd>Returns Entities which belong to the fate with the ID "number".</dd>

  <dt>distanceto=number</dt>
  <dd>Calculates every distance-filter towards the entityID passed as "number" instead of the player.</dd>
  
  <dt>clustered=number</dt>
  <dd>Returns the enemy who has the most enemies around him up to a distance of "number", use this to get the best AOE target.</dd>
  
  <dt>myparty</dt>
  <dd>Returns Entities which belong to your party. Works only when they are close enough and on the same map!.</dd>

</dl>


### EntityList Functions
- The EntityList has Functions that can be used, in this example we are accessing a specific Entity by doing a lookup in the EntityList by EntityID.
```lua
local entity = EntityList:Get(EntityID)
if ( entity ) then   
   d("EntityID: ".. tostring(entity.id).. " EntityName : "..tostring(entity.name))  
end
```

<dl>
  <dt>:Get(number)</dt>
  <dd>Returns Entity from the EntityList which has the EntityID "number". If that Entity does not exist, an empty table will be returned.</dd>
</dl>