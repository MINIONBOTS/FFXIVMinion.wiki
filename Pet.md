# Player's Pet
- Pet is just an [Entity]. It can be directly accessed by :
```lua
local mypet = Player.pet
if ( TableSize(mypet) > 0) then
    d("Name: ".. mypet.name)
end
```