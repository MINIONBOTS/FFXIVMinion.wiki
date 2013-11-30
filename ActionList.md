# ActionList
- The ActionList is a lua metatable and holds all the Spell/Skill/Action/Itemusage/Trait data there is.
- The ActionList returns a lua table, where the index of each entry represents the **ActionID** (aka. SpellID or SkillID) and the value is an object of type <a href="Action">ACTION</a>.
- IMPORTANT: Some Actions have the same ActionID, therefore you NEED to use the **type** filter when accessing the ActionList, else you may get weird results.

---
## Accessing the ActionList
- The ActionList can be called with several **filters**, seperated by comma, which can be combined to get the [[Action]]s wanted. Make sure you use a combination of filters which can logically combined, meaning, using "type=1,type=9" wont work, since each of it excludes the usage of the other.
- Example:
```lua
local al = ActionList("type=1,job=26")
if ( al ) then
   local i,action = next(al)
   while (i~=nil and action ~=nil) do
      -- the 'd' command is a global command for printing out information into the console
      d("ActionID: ".. tostring(i).. " ActionName: "..tostring(action.name))  
      local i,e = next(al,i)  
   end  
end
```

---

### ActionList Filters
<dl>
  <dt>actionid=number</dt>
  <dd>Returns the [[Action]] with the ID of "number".</dd>

  <dt>type=number</dt>
  <dd>Returns all [[Action]]s of <a href="Enumerations#actiontype">ACTIONTYPE</a> "number".</dd>

  <dt>job=number</dt>
  <dd>Returns all [[Action]]s that belong to the <a href="Enumerations#job">JOB</a> of "number". NOTE: This excludes all crossclass actions as well as general actions incl limitbreakers!</dd>

  <dt>minlevel=number</dt>
  <dd>Returns all [[Aciton]]s with a level larger than "number".</dd>

  <dt>manlevel=number</dt>
  <dd>Returns all [[Aciton]]s with a level below "number".</dd>

</dl>


### ActionList Functions
- The ActionList has several functions that can be used to make your life easier ;).
- Example usage:
```lua
local action = ActionList:Get(ActionID)
if ( action ) then   
   d("ActionID: ".. tostring(action.id).. " ActionName : "..tostring(action.name))  
end
```

<dl>
  <dt>:Get(number,actiontype)</dt>
  <dd>Returns Action from the ActionList which has the unique ActionID "number". If that Action does not exist, an empty table will be returned. The argument <a href="Enumerations#actiontype">ActionType</a> is optional, if not used, the default ActionType "ACTION" is beeing used (which are basicly all your attack and healing skills).</dd>

  <dt>:Cast(actionID,TargetID,ActionType)  -- please avoid the use of this, each action has its own functions refer to [[Aciton]]</dt>
  <dd>Casts the Action which has the actionID onto the Entity with the TargetID. For TargetID a 0 can be used, then the action will be cast onto the Player. The argument <a href="Enumerations#actiontype">ActionType</a> is optional, if not used, the default ActionType "ACTION" is beeing used (which are basicly all your attack and healing skills).
</dd>

  <dt>:IsCasting()</dt>
  <dd>Returns if the Player is currently casting or is on global cooldown (boolean).</dd>

  <dt>:CanCast(ActionID,TargetID,ActionType)</dt>
  <dd>Checks if the Action with the ActionID can be Cast onto the Entity with TargetID. It basicly checks if that action is suitable for the target (you cant heal an enemy ;) ) and also if the target is in actionrange, if you are facing the target and if you have line of sight towards it.  The argument <a href="Enumerations#actiontype">ActionType</a> is optional, if not used, the default ActionType "ACTION" is beeing used (which are basicly all your attack and healing skills). </dd>
</dl>