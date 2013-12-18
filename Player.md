# Player
- The Player object is in its core a normal [[Entity]], but it has additional attributes as well as several functions you can call. This means all attributes an [[Entity]] has, the Player has also.

---
## Accessing the Player object attributes
- Example:
```lua
-- To print out the playername
d(Player.name)
-- print out the player position table
d(Player.pos)
```

### Additional Player Object Attributes 
<dl>
  <dt>hasaggro</dt>
  <dd>Returns if your Player is beeing aggroed by an Enemy (boolean).</dd>

  <dt>revivestate</dt>
  <dd>Returns the <a href="Enumerations#revivestate">REVIVESTATE</a>of the Player (number).</dd>

  <dt>localmapid</dt>
  <dd>Returns a <a href="Enumerations#revivestate">MAPID</a> of the local map you are in (number).</dd>

  <dt>experience</dt>
  <dd>Returns a lua table which holds experience values (table).</dd>
  
  <dt>role</dt>
  <dd>Returns the <a href="Enumerations#revivestate">ROLE</a> of the player for when you enqueue in anything in the DutyFinder.</dd>



```lua
-- the 'd' command is a global command for printing out information into the console
local experiencetable = Player.experience
d(experiencetable.current) -- current Experience
d(experiencetable.max) -- max Experience
d(experiencetable.percent) -- Experience percent
d(experiencetable.required) -- Required Experience to level
```

<dt>cp</dt>
  <dd>Returns a lua table which holds craftingpoint values (table).</dd>
```lua
-- the 'd' command is a global command for printing out information into the console
local cptable = Player.cp
d(cptable.current) -- current Crafting Points 
d(cptable.max) -- max Crafting Points
d(cptable.percent) -- Crafting Points percent
```

<dt>gp</dt>
  <dd>Returns a lua table which holds gatheringpoint values (table).</dd>
```lua
-- the 'd' command is a global command for printing out information into the console
local gptable = Player.gp
d(gptable.current) -- current Gathering Points 
d(gptable.max) -- max Gathering Points
d(gptable.percent) -- Gathering Points percent
```

  <dt>currency</dt>
  <dd>Returns a lua table which holds currency values (table).</dd>
```lua
-- the 'd' command is a global command for printing out information into the console
local currencytable = Player.currency
d(currencytable.gil) -- gil value
d(currencytable.gilstring) -- gil UI string
```
</dl>

---
## Player Object Functions
- Calling a function of the player object, example:
```lua
-- To get the current Target Entity and print out its name
local mytarget = Player:GetTarget()
if ( mytarget ) then d(mytarget.name) end

-- Using the build in navigation to move towards the mytarget we just got
if ( mytarget) then
   local pos = mytarget.pos
   Player:MoveTo(pos.x,pos.y,pos.z)
end
```

### Player Functions
<dl>
  <dt>Player:GetTarget()</dt>
  <dd>Returns an [[Entity]] of your target, returns 0 if you dont have one.</dd>

  <dt>Player:SetTarget(EntityID)</dt>
  <dd>Selects the Entity by its ID. Returns (boolean).</dd>

  <dt>Player:ClearTarget()</dt>
  <dd>Deselects the current Target. Returns (boolean).</dd>

  <dt>Player:Interact(EntityID)</dt>
  <dd>Interacts with the Entity. Returns (boolean).</dd>

  <dt>Player:SetFacing(X,Y,Z)</dt>
  <dd>Turns your Player towards the position X,Y,Z. Returns (boolean).</dd>

  <dt>Player:SetFacing(radians)</dt>
  <dd>Turns your Player by radian value. Returns (boolean).</dd>

  <dt>Player:MoveTo(X,Y,Z,stoppingdistance)</dt>
  <dd>Intelligently navigates the Player towards the position X,Y,Z and stops before reaching that position at **stoppingdistance**. This stoppingdistance argument is optional. This Function uses the navigation mesh to find its path towards the goal.</dd>

```lua
-- Returned Values:
Positive Values:
0 to 9999999: Successfully created a navigation path on the Navmesh towards the goal.
The number returned represents the remaining points along the path.

Negative Values:
-1 to -10: Different errorcodes, a path could not be created towards the goal.
-7: Distance to Goal is smaller than the passed stoppingdistance
-8: No Navmesh loaded / Navmesh is beeing build or not ready yet 
-10: The passed MoveTo coordinates are invalid
```
  <dt>Player:MoveToStraight(X,Y,Z,stoppingdistance)</dt>
  <dd>Moves the Player to the position X,Y,Z and stops before reaching that position at **stoppingdistance**. This stoppingdistance argument is optional. This function does NOT use any mesh navigation. Returns (boolean).</dd>

  <dt>Player:Move(MOVEMENTSTATE)</dt>
  <dd>Moves the Player into the direction of <a href="Enumerations#movementstate">MOVEMENTSTATE</a>. This function does NOT use any mesh navigation. Returns (boolean).</dd>

  <dt>Player:FollowTarget(EntityID)</dt>
  <dd>Uses the ingame "/follow " command on the passed EntityID. Returns (boolean).</dd>

  <dt>Player:Stop()</dt>
  <dd>Stops the Player from any active movement or navigation. Returns (boolean).</dd>

  <dt>Player:IsMoving()</dt>
  <dd>If the Player is currently moving in any direction. Returns (boolean).</dd>

  <dt>Player:IsMoving(MOVEMENTSTATE)</dt>
  <dd>If the Player is currently moving in the <a href="Enumerations#movementstate">MOVEMENTSTATE</a> direction. Returns (boolean).</dd>

  <dt>Player:GetSpeed(MOVEMENTSTATE)</dt>
  <dd>Returns the current Playerspeed into the <a href="Enumerations#movementstate">MOVEMENTSTATE</a> direction (number)..</dd>

  <dt>Player:SetSpeed(MOVEMENTSTATE,number)</dt>
  <dd>Sets the current maximum Playerspeed into the <a href="Enumerations#movementstate">MOVEMENTSTATE</a> direction to **number**..</dd>

  <dt>Player:GetAetheryteList()</dt>
  <dd>Returns a lua table containing a whole list of all <a href="Enumerations#revivestate">Aetheryte</a>s. </dd>

  <dt>Player:Teleport(AetheryteID)</dt>
  <dd>Teleports the Player to the <a href="Aetheryte">Aetheryte</a> with the AetheryteID.</dd>

  <dt>Player:Respawn()</dt>
  <dd>Respawns your Player when you are dead, check the  <a href="Enumerations#revivestate">REVIVESTATE</a> before doing that.</dd>

  <dt>Player:GetFishingState()</dt>
  <dd>Returns the current <a href="Enumerations#fishingstate">FISHINGSTATE</a> of the Player.</dd>

  <dt>Player:GetBait()</dt>
  <dd>Returns the <a href="Item">Item</a>ID of the currently selected Bait.</dd>

  <dt>Player:SetBait(itemID)</dt>
  <dd>Sets the currently selected Bait to the <a href="Item">item</a>ID. Returns (boolean)</dd>

  <dt>Player:Gather(EntityID)</dt>
  <dd>Gathers the passed Entity. Returns (boolean)</dd>

  <dt>Player:GetGatherableSlotList()</dt>
  <dd>Returns a lua table which contains a list of all  <a href="GatherableList">Gatherable Items</a>  you can select from (The usual 8 Items you can select from). Returns (boolean)</dd>

  <dt>Player:GetSyncLevel()</dt>
  <dd>Returns the currently synced playerlevel for fates, if not synced, returns 0. (number)</dd>

  <dt>Player:SyncLevel()</dt>
  <dd>Syncs the Playerlevel to the current Fatelevel.</dd>
</dl>