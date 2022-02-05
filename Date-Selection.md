## Performing Selection

### From UI
This is entirely dependent on the [Selection Options](#selection-options)

### From Code
Selection can be performed by changing or modifying the `SelectedDates` collection.  
**Note:** This does not make use of the [Selection Options](#selection-options).    
  
Selection can also be performed by executing the `ChangeDateSelectionCommand`.  
  
Selection can also be performed by calling the `ChangeDateSelection` method. 
  
Selection can also be performed by setting the `RangeSelectionStart` and `RangeSelectionEnd` properties. If they are both not null, `CommitRangeSelection` will be called and they will be set back to null.


## Selection Options
How the user can choose a date to select is dependent on the `SelectionType` property.<br/>
What happens when the user has chosen a date to select is dependent on the `SelectionMode` property.<br/><br/>

Different combinations of the `SelectionType` and `SelectionMode` properties can be used to define specific behaviours for selecting dates.  
For example:  
* `SelectionType.Single` + `SelectionMode.Replace` will acheive traditional single selection.
* `SelectionType.Single` + `SelectionMode.Modify` will acheive traditional multiple selection.
* `SelectionType.Range` + `SelectionMode.Replace` will acheive traditional range selection.


## Events
### DateSelectionChanged
This is raised when the `SelectedDates` collection is changed or modified.
It uses the `DateSelectionChangedEventArgs` which allows you to access the `PreviousSelection` and `CurrentSelection`.

## Properties
| Property | Type | Description |
| ----------- | -----| ------------|
| ChangeDateSelectionCommand | `ICommand`<br/>*(Readonly Property)* | Calls the `ChangeDateSelection` method internally. Takes a parameter of type `DateTime` specifying what date should be used to perform selection. |
| SelectionType | `SelectionType` | Defines how the user is able to select dates.<br/><br/>`SelectionType.None` Tapping on a date does nothing.<br/>`SelectionType.Single` The user can tap on a date to perform selection on.<br/> `SelectionType.Range` The user can specify a range of dates to perform selection on. The user can tap on a date to specify the start of the range (The user can tap on the start date again to remove it), then tap on another date to specify the end of the range which then triggers selection for all the dates in the range inclusive. |
| SelectionMode | `SelectionMode` | Defines what happens when a date is selected via the `ChangeDateSelection` or `CommitRangeSelection` methods.<br/><br/>`SelectionMode.Add` The dates will be added to the selection if not already present.<br/>`SelectionMode.Remove` The dates will be removed from the selection if present.<br/>`SelectionMode.Modify` Performs both `SelectionMode.Add` and `SelectionMode.Remove` on the selection.<br/>`SelectionMode.Replace` Will replace the current selection with the dates if they are not the same. |
| RangeSelectionStart | `DateTime?` | The start of the range of dates to perform selection on inclusive.<br/>If `RangeSelectionStart` and `RangeSelectionEnd` are not null, `CommitRangeSelection` will be called and their values will be set back to null. |
| RangeSelectionEnd | `DateTime?` | The end of the range of dates to perform selection on inclusive.<br/>If `RangeSelectionStart` and `RangeSelectionEnd` are not null, `CommitRangeSelection` will be called and their values will be set back to null. |
| DateSelectionChanged | `Event<DateSelectionChangedEventArgs>` | The event raised when `SelectedDates` is changed or modified. The `DateSelectionChangedEventArgs` expose the `PreviousSelection` and `CurrentSelection` properties.<br/><br/>**Note** `DateSelectionChanged` will still be called if the collection contains the same elements but in a different order. Having duplicates may also cause unexpected behaviour. |