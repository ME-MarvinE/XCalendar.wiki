## Properties
The `CalendarDayView` inherits from [[FramedLabel]].

| Property | Type | Description |
| ---------| -----| ----------- |
| <h4>DateTime</h4> | `DateTime`| The date the view represents. |
| <h4>Command</h4> | `ICommand`| The command to execute when tapped. |
| <h4>CommandParameter</h4> | `object`| The command parameter of the command used when tapped. |
| <h4>IsCurrentMonth</h4> | `bool`| The value used to determine if the CalendarDayView can be in the DayState.CurrentMonth or `DayState.OtherMonth` [DayState](#DayState). |
| <h4>IsToday</h4> | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Today` [DayState](#DayState). |
| <h4>IsSelected</h4> | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Selected` [DayState](#DayState). |
| <h4>IsInvalid</h4> | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Invalid` [DayState](#DayState). |  
| <h4>DayState</h4> | `DayState `| The exclusive state the CalendarDayView is in. |
| <h4>IsDayStateCurrentMonth</h4> | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.CurrentMonth`. |
| <h4>IsDayStateOtherMonth</h4> | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.OtherMonth`. |
| <h4>IsDayStateToday</h4> | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.Today`. |
| <h4>IsDayStateSelected</h4> | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.Selected`. |
| <h4>IsDayStateInvalid</h4> | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.Invalid`. |
| <h4>CurrentMonthCommand</h4> | `ICommand`| The command to execute when tapping on a day in the `DayState.CurrentMonth` [`DayState`](#DayState). |
| <h4>CurrentMonthCommandParameter</h4> | `object`| The command parameter used for [`CurrentMonthCommand`](#CurrentMonthCommand) |
| <h4>CurrentMonthBackgroundColor</h4> | `Color`| The `BackgroundColor` to use in the `DayState.CurrentMonth` [`DayState`](#DayState) |
| <h4>CurrentMonthTextColor</h4> | `Color`| The `TextColor` to use in the `DayState.CurrentMonth` [`DayState`](#DayState) |
| <h4>CurrentMonthBorderColor</h4> | `Color`| The `BorderColor` to use in the `DayState.CurrentMonth` [`DayState`](#DayState) |
| <h4>OtherMonthCommand</h4> | `ICommand`| The command to execute when tapping on a day in the `DayState.OtherMonth` [`DayState`](#DayState). |
| <h4>OtherMonthCommandParameter</h4> | `object`| The command parameter used for [`OtherMonthCommand`](#OtherMonthCommand) |
| <h4>OtherMonthBackgroundColor</h4> | `Color`| The `BackgroundColor` to use in the `DayState.OtherMonth` [`DayState`](#DayState) |
| <h4>OtherMonthTextColor</h4> | `Color`| The `TextColor` to use in the `DayState.OtherMonth` [`DayState`](#DayState) |
| <h4>OtherMonthBorderColor</h4> | `Color`| The `BorderColor` to use in the `DayState.OtherMonth` [`DayState`](#DayState) |
| <h4>TodayCommand</h4> | `ICommand`| The command to execute when tapping on a day in the `DayState.Today` [`DayState`](#DayState). |
| <h4>TodayCommandParameter</h4> | `object`| The command parameter used for [`TodayCommand`](#TodayCommand) |
| <h4>TodayBackgroundColor</h4> | `Color`| The `BackgroundColor` to use in the `DayState.Today` [`DayState`](#DayState) |
| <h4>TodayTextColor</h4> | `Color`| The `TextColor` to use in the `DayState.Today` [`DayState`](#DayState) |
| <h4>TodayBorderColor</h4> | `Color`| The `BorderColor` to use in the `DayState.Today` [`DayState`](#DayState) |
| <h4>SelectedCommand</h4> | `ICommand`| The command to execute when tapping on a day in the `DayState.Selected` [`DayState`](#DayState). |
| <h4>SelectedCommandParameter</h4> | `object`| The command parameter used for [`SelectedCommand`](#SelectedCommand) |
| <h4>SelectedBackgroundColor</h4> | `Color`| The `BackgroundColor` to use in the `DayState.Selected` [`DayState`](#DayState) |
| <h4>SelectedTextColor</h4> | `Color`| The `TextColor` to use in the `DayState.Selected` [`DayState`](#DayState) |
| <h4>SelectedBorderColor</h4> | `Color`| The `BorderColor` to use in the `DayState.Selected` [`DayState`](#DayState) |
| <h4>InvalidCommand</h4> | `ICommand`| The command to execute when tapping on a day in the `DayState.Invalid` [`DayState`](#DayState). |
| <h4>InvalidCommandParameter</h4> | `object`| The command parameter used for [`InvalidCommand`](#InvalidCommand) |
| <h4>InvalidBackgroundColor</h4> | `Color`| The `BackgroundColor` to use in the `DayState.Invalid` [`DayState`](#DayState) |
| <h4>InvalidTextColor</h4> | `Color`| The `TextColor` to use in the `DayState.Invalid` [`DayState`](#DayState) |
| <h4>InvalidBorderColor</h4> | `Color`| The `BorderColor` to use in the `DayState.Invalid` [`DayState`](#DayState) |
  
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