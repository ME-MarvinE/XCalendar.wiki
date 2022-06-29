# From UI
This is entirely dependent on the [Selection Options](#selection-options).
See the [sample app](Sample-App) for an example.

# From Code
Selection can be performed by changing or modifying the [`SelectedDates`](CalendarView#SelectedDates) collection.  
**Note:** This does not make use of the [Selection Options](#selection-options).    
  
Selection can also be performed by executing the [`ChangeDateSelectionCommand`](CalendarView#ChangeDateSelectionCommand) which calls the `ChangeDateSelection` method internally.  
  
Selection can also be performed by setting the [`RangeSelectionStart`](CalendarView#RangeSelectionStart) and [`RangeSelectionEnd`](CalendarView#RangeSelectionEnd) properties. If they are both not null, `CommitRangeSelection` will be called and they will be set back to null.


# Selection Options
How the user can choose a date to select is dependent on the [`SelectionType`](CalendarView#SelectionType) property.  

What happens when the user has chosen a date to select is dependent on the [`SelectionAction`](CalendarView#SelectionAction) property.  

Different combinations of the [`SelectionType`](CalendarView#SelectionType) and [`SelectionAction`](CalendarView#SelectionAction) properties can be used to define specific behaviours for selecting dates.  
For example:  
* `SelectionType.Single` + `SelectionAction.Replace` will achieve traditional single selection.
* `SelectionType.Single` + `SelectionAction.Modify` will achieve traditional multiple selection.
* `SelectionType.Range` + `SelectionAction.Replace` will achieve traditional range selection.


# Events
### DateSelectionChanged
This is raised when the [`SelectedDates`](CalendarView#SelectedDates) collection is changed or modified.
It uses the `DateSelectionChangedEventArgs` which allows you to access the `PreviousSelection` and `CurrentSelection`.