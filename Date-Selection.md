# Selection
Selection can be performed by calling the `ChangeDateSelection` method. 

Selection can also be performed by changing or modifying the [`SelectedDates`](Calendar-Properties#SelectedDates) collection.  
**Note:** This does not make use of the [Selection Options](#selection-options).    
  
Selection can also be performed by setting the [`RangeSelectionStart`](Calendar-Properties#RangeSelectionStart) and [`RangeSelectionEnd`](Calendar-Properties#RangeSelectionEnd) properties. If they are both not null, `CommitRangeSelection` will be called and they will be set back to null.

## Selection Options
How the user can choose a date to select is dependent on the [`SelectionType`](Calendar-Properties#SelectionType) property.  

What happens when the user has chosen a date to select is dependent on the [`SelectionAction`](Calendar-Properties#SelectionAction) property.  

Different combinations of the [`SelectionType`](Calendar-Properties#SelectionType) and [`SelectionAction`](Calendar-Properties#SelectionAction) properties can be used to define specific behaviours for selecting dates.  
For example:  
* `SelectionType.Single` + `SelectionAction.Replace` will achieve traditional single selection.
* `SelectionType.Single` + `SelectionAction.Modify` will achieve traditional multiple selection.
* `SelectionType.Range` + `SelectionAction.Replace` will achieve traditional range selection.