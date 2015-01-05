# GameHacks
- Here you will be able to find any hacks that are included in the API.

### Attributes
<dl>
  <dt>permasprint</dt>
  <dd>Returns the status of permasprint (boolean).</dd>
</dl>

### Functions
<dl>
  <dt>GameHacks:TeleportToXYZ(X,Y,Z)</dt>
  <dd>Teleports you towards the position X,Y,Z.</dd>

  <dt>GameHacks:TeleportToCursorPosition()</dt>
  <dd>Teleports you to the "world-position" where your mouse is hovering above.</dd>

  <dt>GameHacks:SetPermaSprint(boolean)</dt>
  <dd>Toggles permasprint.</dd>

  <dt>GameHacks:PlaySound(xxx)</dt>
  <dd>Plays an ingame sound. xxx can be any number from 0 to 71 for different sounds</dd>

  <dt>GameHacks:SkipCutscene(bool)</dt>
  <dd>Toggles the playing of cutscenes on and off</dd>

  <dt>GameHacks:SetPermaBuff(buffID,true/false,duration)</dt>
  <dd>Toggles the buff with buffID on/off, in case of turning it on, you need to pass the wanted duration</dd>
</dl>

### Events
<dl>
  <dt>Radar.ObjectLeftClick</dt>
  <dd>Event that gets triggered when someone performs a left-mouse click on a object shown on the 2D radar.</dd>

  <dt>Radar.ObjectRightClick</dt>
  <dd>Event that gets triggered when someone performs a right-mouse click on a object shown on the 2D radar.</dd>
</dl>

```lua
function wt_radar.ObjectLeftClick(event, id)
	d("Clicked on " .. id)
end
RegisterEventHandler("Radar.ObjectLeftClick",wt_radar.ObjectLeftClick)
```