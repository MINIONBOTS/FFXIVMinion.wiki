# Action
- An Action is the central word we use for any kind of action your player can do, this includes skills/spells, usage of mounts, items, minions as well as interaction, some movement (jump etc) and all kinds of things you can see in your ingame Action and Traits menu. Actions are returned by the ActionList or by some functions like ActionList:Get(actionID) for directly accessing it.
- The Action object is a lua metatable itself, meaning it has attributes as well as functions.

---
## Accessing an Action
- Here we are calling the [[ActionList]] to give us all [[Action]]s of the summoner. The 'd' - debug prints into the console the ID of the Actions as well as the Name. 
- Example:
```lua
local al = ActionList("type=1,job=26")
if ( al ) then
   local i,action = next(al)
   while (i~=nil and action ~=nil) do
      -- the 'd' command is a global command for printing out information into the console
      d("ActionID: ".. tostring(i).. " ActionName: "..tostring(action.name))
      i,action = next (al,i)
   end  
end
```
- The returned **action** is a lua table.
- The Action attributes can be accessed like this:
```lua
-- the 'd' command is a global command for printing out information into the console
d(action.id)
-- returns the unique ID of that action
d(action.casttime)
-- returns the casttime of that action
d(action.cd)
-- returns the cooldown of that action
d(action.range)
-- returns the range of that action
```

---

### Action Attributes
<dl>
  <dt>name</dt>
  <dd>Returns Action Name (string).</dd>

  <dt>description</dt>
  <dd>Returns Action Description (string).</dd>

  <dt>id</dt>
  <dd>Returns Action ID (number).</dd>

  <dt>type</dt>
  <dd>Returns the <a href="Enumerations#actiontype">ACTIONTYPE</a>(number).</dd>
 
  <dt>cost</dt>
  <dd>Returns Action cost (MP/TP) (number).</dd>

  <dt>casttime</dt>
  <dd>Returns Action cast time (number).</dd>

  <dt>recasttime</dt>
  <dd>Returns Action recast time (number).</dd>

  <dt>cd</dt>
  <dd>Returns Action cooldown time (number).</dd>

  <dt>cdmax</dt>
  <dd>Returns Action maximum cooldown time (number).</dd>

  <dt>isoncd</dt>
  <dd>Returns if the Action is on cooldown (boolean).</dd>

  <dt>level</dt>
  <dd>Returns Action level (number).</dd>

  <dt>range</dt>
  <dd>Returns Action range (number).</dd>

  <dt>radius</dt>
  <dd>Returns Action radius (number).</dd>

  <dt>job</dt>
  <dd>Returns the <a href="Enumerations#actiontype">JOB</a> limitation of that Action (number).</dd>

  <dt>iscasting</dt>
  <dd>Returns if that Action is currently be cast (boolean).</dd>

  <dt>isready</dt>
  <dd>Returns if that Action is ready to be cast (boolean).</dd>
</dl>

### Action Functions
- Each Action has functions that can be used directly. In this example we are getting the action with the unique ID "190", which is the summoner's physick spell, and we are just casting it on the EntityID given to the castspell.
```lua
local mytarget = Player:GetTarget()
local myspell = ActionList:Get("actionid=190")
if ( mytarget and  myspell.isready ) then
   myspell:Cast(mytarget.id)
end
```
<dl>
  <dt>:Cast()</dt>
  <dd>Casts this Action onto the currently selected target or on yourself if it is not an attack action. /dd>

  <dt>:Cast(EntityID)</dt>
  <dd>Casts this Action onto the EntityID or on yourself if the EntityID is not valid for this action./dd>
/dd>

</dl>