## Properties
The `CalendarDayView` inherits from [[FramedLabel]].

| Property | Type | Description |
| ---------| -----| ----------- |
| DateTime | `DateTime`| The date the view represents. |
| Command | `ICommand`| The command to execute when tapped. |
| CommandParameter | `object`| The command parameter of the command used when tapped. |
| IsCurrentMonth | `bool`| The value used to determine if the CalendarDayView can be in the DayState.CurrentMonth or `DayState.OtherMonth` [DayState](#DayState). |
| IsToday | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Today` [DayState](#DayState). |
| IsSelected | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Selected` [DayState](#DayState). |
| IsInvalid | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Invalid` [DayState](#DayState). |  
| DayState | `DayState `| The exclusive state the CalendarDayView is in. |
| IsDayStateCurrentMonth | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.CurrentMonth`. |
| IsDayStateOtherMonth | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.OtherMonth`. |
| IsDayStateToday | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.Today`. |
| IsDayStateSelected | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.Selected`. |
| IsDayStateInvalid | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.Invalid`. |
| CurrentMonthCommand | `ICommand`| The command to execute when tapping on a day in the `DayState.CurrentMonth` state. |
| OtherMonthCommand | `ICommand`| The command to execute when tapping on a day in the `DayState.OtherMonth` state. |
| TodayCommand | `ICommand`| The command to execute when tapping on a day in the `DayState.Today` state. |
| SelectedCommand | `ICommand`| The command to execute when tapping on a day in the `DayState.Selected` state. |
| InvalidCommand | `ICommand`| The command to execute when tapping on a day in the `DayState.Invalid` state. |
| CurrentMonthCommandParameter | `object`| The command parameter used for [`CurrentMonthCommand`](#CurrentMonthCommand) |
| OtherMonthCommandParameter | `object`| The command parameter used for [`OtherMonthCommand`](#OtherMonthCommand) |
| TodayCommandParameter | `object`| The command parameter used for [`TodayCommand`](#TodayCommand) |
| SelectedCommandParameter | `object`| The command parameter used for [`SelectedCommand`](#SelectedCommand) |
| InvalidCommandParameter | `object`| The command parameter used for [`InvalidCommand`](#InvalidCommand) |
| [[DayState]](#DayState)TextColor | `Color`| The `TextColor` to use when it is in the [[DayState]](#DayState) state. |
| [[DayState]](#DayState)BackgroundColor | `Color`| The `BackgroundColor` to use when it is in the [[DayState]](#DayState) state. |
| [[DayState]](#DayState)BorderColor | `Color`| The `BorderColor` to use when it is in the [[DayState]](#DayState) state. |
  
## DayStates
There are 5 DayStates a CalendarDayView can be in:
* `CurrentMonth`
* `OtherMonth`
* `Today`
* `Selected`
* `Invalid`
<img src="https://user-images.githubusercontent.com/73718829/172160136-866ab333-636d-49e8-9630-963f5e950a09.png" width="45%">

Using the above screenshot as an example:
* The dates from 30th May - 2nd June are `Invalid`,
* 6th June is `Today`
* 15th June, 17th June, 18th June are `Selected`
* 1st July - 10th July are `OtherMonth`
* The rest are `CurrentMonth`.