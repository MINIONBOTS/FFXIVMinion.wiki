# Entity
- The Entity is the central game-object. Entities are returned by the EntityList or by some functions like Player:GetTarget().
- The Entity object is a lua table itself and has several entries itself.

---
## Accessing an Entity
- Here we are calling the [[EntityList]] to give us the nearest object on the mesh within a maxdistance of 20 which we can attack. The 'd' - debug print into the console the ID of that Entity as well as the whole table with all attributes. 
- Example:
```lua
local el = EntityList("nearest,onmesh,attackable,maxdistance=20")
if ( el ) then
   local i,e = next(el)
   if (i~=nil and e~=nil) then
      -- the 'd' command is a global command for printing out information into the console
      d("EntityID: ".. tostring(i).. " Entity : "..tostring(e))
   end  
end
```
- The returned Entity **e** is a lua table and the **i** is the EntityID.
- The Entity attributes can be accessed like this:
```lua
-- the 'd' command is a global command for printing out information into the console
d(e.hp.percent)
-- returns the health percentage value of this entity 'e'
d(e.targetid)
-- returns the targetID of this 'e'
d(e.distance)
-- returns the distance to this entity 'e'
```

---

### Entity Attributes
<dl>
  <dt>name</dt>
  <dd>Returns Entity Name (string).</dd>

  <dt>id</dt>
  <dd>Returns Entity ID (number).</dd>

  <dt>type</dt>
  <dd>Returns Entity <a href="Enumerations#entitytype">ENTITYTYPE</a>(number).</dd>

  <dt>chartype</dt>
  <dd>Returns Entity <a href="Enumerations#charactertype">CHARACTERTYPE</a>(number).</dd>

  <dt>contentid</dt>
  <dd>Returns an unique ID for that type of Entity (number).</dd>

  <dt>hp</dt>
  <dd>Returns a lua table which holds health values (table).</dd>
```lua
-- the 'd' command is a global command for printing out information into the console
local hptable = Player.hp
d(hptable.current) -- current Health 
d(hptable.max) -- max Health 
d(hptable.percent) -- Health percent
```

  <dt>mp</dt>
  <dd>Returns a lua table which holds MP / TP values (table).</dd>
```lua
-- the 'd' command is a global command for printing out information into the console
local mptable = Player.mp
d(mptable.current) -- current MP/TP
d(mptable.max) -- max MP/TP
d(mptable.percent) -- MP/TP percent
```

  <dt>tp</dt>
  <dd>Returns TP of that Entity (number).</dd>

  <dt>pos</dt>
  <dd>Returns a lua table which holds the position of that Entity (table).</dd>

```lua
-- the 'd' command is a global command for printing out information into the console
local postable = Player.pos
d(postable.x) -- x position
d(postable.y) -- y position
d(postable.z) -- z position
d(postable.h) -- current heading in radians
```
  <dt>distance</dt>
  <dd>Returns (3D) distance to that Entity (number).</dd>

  <dt>distance2d</dt>
  <dd>Returns (2D) distance to that Entity (ignores the "up-axis") (number).</dd>

  <dt>pathdistance</dt>
  <dd>Returns path distance measured with the navigationsystem towards that Entity (number).</dd>

  <dt>job</dt>
  <dd>Returns Entity <a href="Enumerations#job">JOB</a>(number).</dd>

  <dt>level</dt>
  <dd>Returns Entity level (number).</dd>

  <dt>aggro</dt>
  <dd>Returns if Entity is aggro towards the player. (boolean).</dd>

  <dt>aggropercentage</dt>
  <dd>Returns a numeric value 0-100 which represents the amount of aggro the Entity has towards the player. (number).</dd>

  <dt>attackable</dt>
  <dd>Returns if the player can attack this Entity (includes a targetable check already) (boolean).</dd>

  <dt>targetable</dt>
  <dd>Returns if the player can target this Entity (boolean).</dd>

  <dt>alive</dt>
  <dd>Returns if the health of that Entity is larger 0 (boolean).</dd>

  <dt>aggressive</dt>
  <dd>Returns if the Entity is aggressive (boolean).</dd>

  <dt>friendly</dt>
  <dd>Returns if the Entity is friendly(boolean).</dd>

  <dt>incombat</dt>
  <dd>Returns if the Entity is incombat(boolean).</dd>

  <dt>los</dt>
  <dd>Returns if that Entity is in line of sight to the player (boolean).</dd>

  <dt>cangather</dt>
  <dd>Returns if the player can gather/harvest this Entity (boolean).</dd>
  
  <dt>gatherattemptsmax</dt>
  <dd>Returns the maximum number of gatherattempts of this Entity (number).</dd>
 
  <dt>gatherattempts</dt>
  <dd>Returns the remaining number of gatherattempts of this Entity (number).</dd>

  <dt>ownerid</dt>
  <dd>Returns the EntityID this entity belongs to (number) (usable for a Pet).</dd>

  <dt>fateid</dt>
  <dd>Returns the fateID this entity belongs to (number).</dd>

  <dt>action</dt>
  <dd>Returns an identifier of the action this Entity is currently doing (number).</dd>

  <dt>lastaction</dt>
  <dd>Returns an identifier of the last action this Entity was doing (number).</dd>

  <dt>onmesh</dt>
  <dd>Returns if this Entity is on the currently loaded navmesh (boolean).</dd>

  <dt>hitradius</dt>
  <dd>Returns a value that represents the "size" of this Entity, aka how FAT it is ;) (number).</dd>

  <dt>buffs</dt>
  <dd>Returns a lua table with all <a href="Buffs">BUFFS & DEBUFFS</a> of that Entity (number).</dd>

  <dt>castinginfo<dt>
  <dd>Returns a lua table containing the currently channeled or cast action. The channeling info contains the casttime, channeltime,actionid and the targetid the action is channeled on. The casting info is only valid for a short time when a action is cast that has no channel time or when the channeling is done and the actual action effect is taking place.</dd>

</dl>

### Casting Info Attributes
<dl>
  <dt>channelingid</dt>
  <dd>The id of the action that is being channeled (integer).</dd>

  <dt>channeltime</dt>
  <dd>The number of seconds since the channeling started (float).</dd>

  <dt>casttime</dt>
  <dd>The cast time of the action that is being channeled (float).</dd>

  <dt>channeltargetid</dt>
  <dd>The id of the entity that the channeled action is targeting (integer).</dd>

  <dt>castingid</dt>
  <dd>The id of the action that is being cast ( only valid for around 1 seconds, then it is reset ) (integer).</dd>

  <dt>castingtargetcount</dt>
  <dd>The number of entries in the castingtargets table (integer).</dd>

  <dt>castingtargets</dt>
  <dd>A table containing the targets of the action being cast (integers).</dd>

</dl>
