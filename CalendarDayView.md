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
| CurrentMonthCommandParameter | `object`| The command parameter used for [`CurrentMonthCommand`](#CurrentMonthCommand) |
| CurrentMonthBackgroundColor | `Color`| The `BackgroundColor` to use in the `DayState.CurrentMonth` [`DayState`](#DayState) |
| CurrentMonthTextColor | `Color`| The `TextColor` to use in the `DayState.CurrentMonth` [`DayState`](#DayState) |
| CurrentMonthBorderColor | `Color`| The `BorderColor` to use in the `DayState.CurrentMonth` [`DayState`](#DayState) |
| OtherMonthCommand | `ICommand`| The command to execute when tapping on a day in the `DayState.OtherMonth` state. |
| OtherMonthCommandParameter | `object`| The command parameter used for [`OtherMonthCommand`](#OtherMonthCommand) |
| OtherMonthBackgroundColor | `Color`| The `BackgroundColor` to use in the `DayState.OtherMonth` [`DayState`](#DayState) |
| OtherMonthTextColor | `Color`| The `TextColor` to use in the `DayState.OtherMonth` [`DayState`](#DayState) |
| OtherMonthBorderColor | `Color`| The `BorderColor` to use in the `DayState.OtherMonth` [`DayState`](#DayState) |
| TodayCommand | `ICommand`| The command to execute when tapping on a day in the `DayState.Today` state. |
| TodayCommandParameter | `object`| The command parameter used for [`TodayCommand`](#TodayCommand) |
| TodayBackgroundColor | `Color`| The `BackgroundColor` to use in the `DayState.Today` [`DayState`](#DayState) |
| TodayTextColor | `Color`| The `TextColor` to use in the `DayState.Today` [`DayState`](#DayState) |
| TodayBorderColor | `Color`| The `BorderColor` to use in the `DayState.Today` [`DayState`](#DayState) |
| SelectedCommand | `ICommand`| The command to execute when tapping on a day in the `DayState.Selected` state. |
| SelectedCommandParameter | `object`| The command parameter used for [`SelectedCommand`](#SelectedCommand) |
| SelectedBackgroundColor | `Color`| The `BackgroundColor` to use in the `DayState.Selected` [`DayState`](#DayState) |
| SelectedTextColor | `Color`| The `TextColor` to use in the `DayState.Selected` [`DayState`](#DayState) |
| SelectedBorderColor | `Color`| The `BorderColor` to use in the `DayState.Selected` [`DayState`](#DayState) |
| InvalidCommand | `ICommand`| The command to execute when tapping on a day in the `DayState.Invalid` state. |
| InvalidCommandParameter | `object`| The command parameter used for [`InvalidCommand`](#InvalidCommand) |
| InvalidBackgroundColor | `Color`| The `BackgroundColor` to use in the `DayState.Invalid` [`DayState`](#DayState) |
| InvalidTextColor | `Color`| The `TextColor` to use in the `DayState.Invalid` [`DayState`](#DayState) |
| InvalidBorderColor| `Color`| The `BorderColor` to use in the `DayState.Invalid` [`DayState`](#DayState) |
  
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