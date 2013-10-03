# ActionList
- The ActionList is a lua metatable and holds all the Spell/Skill/Action/Itemusage/Trait data there is.
- The ActionList returns a lua table, where the index of each entry represents the **ActionID** (aka. SpellID or SkillID) and the value is an object of type <a href="Action">ACTION</a>.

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

  <dt>level=number</dt>
  <dd>Returns Entities which are targeting the player.</dd>

  <dt>minlevel=number</dt>
  <dd>Returns all [[Aciton]]s with a level larger than "number".</dd>

  <dt>manlevel=number</dt>
  <dd>Returns all [[Aciton]]s with a level below "number".</dd>

</dl>