## Properties

| Property | Type | Description |
| ---------| -----| ----------- |
| <h4>NavigatedDate</h4> | `DateTime` | The date the Calendar is currently navigated to.  |
| <h4>TodayDate</h4> | `DateTime` | The date the Calendar will treat as 'Today'.  |
| <h4>NavigationLowerBound</h4> | `DateTime` | The inclusive lower bound of the range of dates the [`NavigatedDate`](Calendar-Properties#NavigatedDate) can be set to. |
| <h4>NavigationUpperBound</h4>| `DateTime` | The inclusive upper bound of the range of dates the [`NavigatedDate`](Calendar-Properties#NavigatedDate) can be set to. |
| <h4>NavigationLoopMode</h4> | `NavigationLoopMode` | The behaviour of the calendar when navigating outside the allowed range.<br/>`NavigationLoopMode.DontLoop` Don't loop.<br/>`NavigationLoopMode.LoopMinimum` Loop to the upper bound when navigating past the lower bound.<br/>`NavigationLoopMode.LoopMaximum` Loop to the lower bound when navigating past the upper bound.<br/>`NavigationLoopMode.LoopMiniumAndMaximum` Loop as defined in both `LoopMinimum` and `LoopMaximum`.<br/> |
| <h4>SelectionType</h4> | `SelectionType` | Defines how the user is able to select dates.<br/><br/>`SelectionType.None` Tapping on a date does nothing.<br/>`SelectionType.Single` The user can tap on a date to perform selection on.<br/> `SelectionType.Range` The user can specify a range of dates to perform selection on. The user can tap on a date to specify the start of the range (The user can tap on the start date again to remove it), then tap on another date to specify the end of the range which then triggers selection for all the dates in the range inclusive. |
| <h4>SelectionAction</h4> | `SelectionAction` | Defines what happens when a date is selected via the `ChangeDateSelection` or `CommitRangeSelection` methods.<br/><br/>`SelectionAction.Add` The dates will be added to the selection if not already present.<br/>`SelectionAction.Remove` The dates will be removed from the selection if present.<br/>`SelectionAction.Modify` Performs both `SelectionAction.Add` and `SelectionAction.Remove` on the selection.<br/>`SelectionAction.Replace` Will replace the current selection with the dates if they are not the same. |
| <h4>RangeSelectionStart</h4> | `DateTime?` | The start of the range of dates to perform selection on inclusive.<br/><br/>If `RangeSelectionStart` and [`RangeSelectionEnd`](Calendar-Properties#RangeSelectionEnd) are not null, `CommitRangeSelection` will be called and their values will be set back to null. |
| <h4>RangeSelectionEnd</h4> | `DateTime?` | The end of the range of dates to perform selection on inclusive.<br/><br/>If [`RangeSelectionStart`](Calendar-Properties#RangeSelectionStart) and `RangeSelectionEnd` are not null, `CommitRangeSelection` will be called and their values will be set back to null. |
| <h4>DateSelectionChanged</h4> | `Event<DateSelectionChangedEventArgs>` | The event raised when [`SelectedDates`](Calendar-Properties#SelectedDates) is changed or modified. The `DateSelectionChangedEventArgs` expose the `PreviousSelection` and `CurrentSelection` properties.<br/><br/>**Note:** `DateSelectionChanged` will still be called if the collection contains the same elements but in a different order. Having duplicates may also cause unexpected behaviour. |
| <h4>Rows</h4> | `int` | The number of rows to display. Each row represents one week.  |
| <h4>AutoRows</h4> | `bool` | Whether the calendar should automatically determine the minimum number of [`Rows`](Calendar-Properties#Rows)needed to display the month or not. |
| <h4>AutoRowsIsConsistent</h4> | `bool` | Determines if the [`AutoRows`](Calendar-Properties#AutoRows) property should display the same number of rows throughout each month in the year.  |
| <h4>StartOfWeek</h4> | `DayOfWeek` | The day of the week that will be considered as the start of the week. |
| <h4>DayNamesOrder</h4> | `ObservableRangeCollection<DayOfWeek>` | The order that the days of the week are currently displayed in. If [`CustomDayNamesOrder`](Calendar-Properties#CustomDayNamesOrder) is not null, this value is set to it. |
| CustomDayNamesOrder</h4> | `ObservableRangeCollection<DayOfWeek>` | When this value is not null, [`DayNamesOrder`](Calendar-Properties#DayNamesOrder) is set to this. |
| <h4>PageStartMode</h4> | `PageStartMode` | How the calendar will use the [`NavigatedDate`](Calendar-Properties#NavigatedDate) to generate the first date in the page (and therefore the subsequent sequence of dates).<br/><br/>`PageStartMode.FirstDayOfWeek` Use the first date in [`NavigatedDate`](Calendar-Properties#NavigatedDate)'s Week.<br/> `PageStartMode.FirstDayOfMonth` Use the first date in the first week of [`NavigatedDate`](Calendar-Properties#NavigatedDate)'s Month.<br/> `PageStartMode.FirstDayOfYear` Use the first date in the first week of [`NavigatedDate`](Calendar-Properties#NavigatedDate)'s Year.<br/>  |
| <h4>Days</h4> | `ObservableRangeCollection<T>` | The days currently being displayed by the calendar.<br/><br/>**Note:** Displayed days != displayed dates.<br/> For example if [`DayNamesOrder`](Calendar-Properties#DayNamesOrder) is "Monday, Monday, Monday Tuesday" and the row is displaying the week of 10th January 2022 - 16th January 2022, there would be 4 **days** displayed but only 2 **dates** displayed: 10th January 2022 and 11th January 2022. |
| <h4>Days</h4> | `ObservableRangeCollection<TEvent> where TEvent : IEvent`  | The events/appointments of the calendar.<br/><br/>The default class and interface for events have 4 properties: <br/>- `Title` (`string`)<br/>- `Description` (`string`)<br/>- `Start Date` (`DateTime`)<br/>- `EndDate`(`DateTime?`).<br/><br/>The event will be passed to any `ICalendarDay`'s `Events` property when their `DateTime` falls between the `StartDate` and `EndDate`. If `EndDate` is `null`, any day after the `StartDate` will have that event.  |

## Events

### DateSelectionChanged
This is raised when the [`SelectedDates`](CalendarView#SelectedDates) collection is changed or modified.
It uses `DateSelectionChangedEventArgs` which allows you to access the `PreviousSelection` and `CurrentSelection`.

### DaysUpdating
Raised at the start of the 'UpdateDays' method.

### DaysUpdated
Raised at the end of the 'UpdateDays' method.