# Partymemberlist
- This list holds all partymembers. Since the data of your partymembers is not available when they are not in your local map or in range, you can use this Partymemberlist to still aquire limited data about your party.
- Alternative way to get all partymembers is by using the [[EntityList]] with the filter **"myparty"**.
- The Partymemberlist sits in the Index of the [[EntityList]] and can be directly accessed by:

```lua
local partymemberlist= EntityList.myparty
if ( partymemberlist) then
   local i,entity = next(partymemberlist)
   while (i~=nil and entity ~=nil) do
      -- the 'd' command is a global command for printing out information into the console
      d("EntityID : ".. tostring(i).. " Name : "..tostring(entity.name))  
      local i,entity  = next(partymemberlist,i)  
   end  
end
```

## Attributes of the Partymemberlist entries
<dl>
  <dt>id</dt>
  <dd>Returns EntityID "number".</dd>

  <dt>mapid</dt>
  <dd>Returns the [[MapID]] where this Entity currently is in "number".</dd>

  <dt>name</dt>
  <dd>Returns Entity name "string".</dd>

  <dt>isleader</dt>
  <dd>Returns if the Entity is the partyleader (boolean).</dd>

  <dt>pos</dt>
  <dd>Returns Entity position table. Beware, this data is returning wrong values when you are not in the same map! "number".</dd>

```lua
-- the 'd' command is a global command for printing out information into the console
local postable = Player.pos
d(postable.x) -- x position
d(postable.y) -- y position
d(postable.z) -- z position
```

</dl>