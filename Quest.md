# Quest
- Functions needed for questing.

### Attributes
 - none

### Functions
<dl>
  <dt>Quest:GetQuestList()</dt>
  <dd>returns a lua table containing the players current quests. The table key is the questid. The questid is also part of the returned quest objects inside the table.</dd>

  <dt>Quest:IsLoading()</dt>
  <dd>returns true while the game is on the loading screen</dd>

  <dt>Quest:IsQuestCompleted( QuestId )</dt>
  <dd>Checks if the quest with the passed id is flagged as completed and can be turned in</dd>

  <dt>Quest:GetQuestCurrentStep( QuestId )</dt>
  <dd>Returns the current quest step (1-254). A quest step with the value 255 indicates the quest is completed</dd>

  <dt>Quest:HasQuest( QuestId )</dt>
  <dd>Checks if the quest with the passed id is currently in the journal of the player</dd>

  <dt>Quest:AcceptQuest()</dt>
  <dd>Accepts the quest currently open in the quest accept dialog. Returns true if the dialog was open, false else</dd>

  <dt>Quest:DeclineQuest()</dt>
  <dd>Declines the quest currently open in the quest accept dialog. Returns true if the dialog was open, false else</dd>

  <dt>Quest:IsQuestAcceptDialogOpen( questid )</dt>
  <dd>Checks if the quest accept dialog is open. if a questid is passed it also checks that the quest id of the dialog matches it. Returns true if so, false else</dd>

  <dt>Quest:GetSelectedJournalQuest()</dt>
  <dd>Returns the quest currently selected in the quest journal. If the journal is closed or none is selected, nil is returned</dd>

  <dt>Quest:IsRequestDialogOpen()</dt>
  <dd>Checks if the item turn in request dialog is currently open. This dialog pops up when you have to deliver items to a npc. You can use the items HandOver() function to deliver them. You still need to call RequestHandOver() to close the dialog after you  handed over the item</dd>

  <dt>Quest:RequestHandOver()</dt>
  <dd>Closes the request dialog by pressing the "Hand over" button</dd>

  <dt>Quest:RequestCancel()</dt>
  <dd>Closes the request dialog by pressing the "Cancel" button</dd>

  <dt>Quest:IsQuestRewardDialogOpen()</dt>
  <dd>Checks if the reward dialog is currently open. returns true/false</dd>

  <dt>Quest:CompleteQuestReward( {itemindex} )</dt>
  <dd>Completes the currently open reward dialog. if the dialog contains reward items to choose from, an item index must be passed. the leftmost item starts with index 0. If the quest has no items to choose from, just call the function without any parameters.
</dd>

  <dt>Quest:DeclineQuestReward()</dt>
  <dd>Closes the reward dialog by pressing the "Decline" button</dd>
</dl>

### A Note On Quest Items
Quest/Event items are stored in the bag-type 2004. You can request the list of item by using the Inventory object ( d(Intentory("type=2004")) ). Every event item has a HandOver() function that can be used to turn that item in at any npc when the request dialog is open. Some quest may require you to turn in multiple items, just call the HandOver() function on each of them.
The Dev-Tools module can display the event items too, if you select the right bag-type.

