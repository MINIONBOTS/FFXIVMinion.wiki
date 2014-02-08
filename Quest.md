# Quest
- Functions needed for questing.

### Attributes
 - none

### Functions
<dl>
  <dt>Quest:GetQuestList()</dt>
  <dd>returns a lua table containing the players current quests. The table key is the questid. The questid is also part of the returned quest objects inside the table.</dd>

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

</dl>
