# From UI
This is entirely dependent on the [Selection Options](#selection-options)

# From Code
Selection can be performed by changing or modifying the `SelectedDates` collection.  
**Note:** This does not make use of the [Selection Options](#selection-options).    
  
Selection can also be performed by executing the `ChangeDateSelectionCommand` which calls the `ChangeDateSelection` method internally.  
  
Selection can also be performed by setting the `RangeSelectionStart` and `RangeSelectionEnd` properties. If they are both not null, `CommitRangeSelection` will be called and they will be set back to null.


# Selection Options
How the user can choose a date to select is dependent on the `SelectionType` property.<br/>
What happens when the user has chosen a date to select is dependent on the `SelectionAction` property.<br/><br/>

Different combinations of the `SelectionType` and `SelectionAction` properties can be used to define specific behaviours for selecting dates.  
For example:  
* `SelectionType.Single` + `SelectionAction.Replace` will achieve traditional single selection.
* `SelectionType.Single` + `SelectionAction.Modify` will achieve traditional multiple selection.
* `SelectionType.Range` + `SelectionAction.Replace` will achieve traditional range selection.


# Events
### DateSelectionChanged
This is raised when the `SelectedDates` collection is changed or modified.
It uses the `DateSelectionChangedEventArgs` which allows you to access the `PreviousSelection` and `CurrentSelection`.