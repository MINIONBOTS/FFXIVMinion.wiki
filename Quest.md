# Quest
- Functions needed for questing.

### Attributes
 - none

### Functions
<dl>
  <dt>Quest:GetQuestList()</dt>
  <dd>returns a lua table containing the players current quests. The table key is the questid. The questid is also part of the returned quest objects inside the table.</dd>

  <dt>GameHacks:IsQuestCompleted( QuestId )</dt>
  <dd>Checks if the quest with the passed id is flagged as completed and can be turned in</dd>

  <dt>GameHacks:GetQuestCurrentStep( QuestId )</dt>
  <dd>Returns the current quest step (1-254). A quest step with the value 255 indicates the quest is completed</dd>

  <dt>GameHacks:HasQuest( QuestId )</dt>
  <dd>Checks if the quest with the passed id is currently in the journal of the player</dd>

  <dt>GameHacks:GetSelectedJournalQuest()</dt>
  <dd>Returns the quest currently selected in the quest journal. If the journal is closed or none is selected, nil is returned</dd>

</dl>
