## Properties
The `CalendarDayView` provides default functionality such as being selectable or changing colours by setting only two of its properties: [`CalendarView`](#CalendarView) and [`DateTime`](#DateTime).

The `CalendarDayView` inherits from [[FramedLabel]].

| Property | Type | Description |
| ---------| -----| ----------- |
| CalendarView | `CalendarView`| The [`CalendarView`](CalendarView) the view is linked to. This is used for default implementation e.g determining if it is selected, if its out of range or determining when to redraw the view. |
| DateTime | `DateTime`| The date the view represents. |
| DayState | `DayState `| The exclusive state the CalendarDayView is in. <br/><br/>`DayState.CurrentMonth` <br/>`DayState.OtherMonth` <br/>`DayState.Today` <br/>`DayState.Selected` <br/>`DayState.Invalid` |
| IsDayState[[DayState]](#DayState) | `bool`| A boolean indicating if [`DayState`](#DayState) is in the [[DayState]](#DayState) state. |
| [[DayState]](#DayState)TextColor | `Color`| The `TextColor` to use when it is in the [[DayState]](#DayState) state. |
| [[DayState]](#DayState)BackgroundColor | `Color`| The `BackgroundColor` to use when it is in the [[DayState]](#DayState) state. |
| [[DayState]](#DayState)BorderColor | `Color`| The `BorderColor` to use when it is in the [[DayState]](#DayState) state. |
| [[DayState]](#DayState)Command | `ICommand`| The command to execute when tapping on a day in the [[DayState]](#DayState) state. |
| [[DayState]](#DayState)CommandParameter | `object`| The parameter of the command used when tapping on a day in the [[DayState]](#DayState) state. |
| Command | `ICommand`| The current command to execute when tapped. (Using XCT's TouchEffect.) |
| CommandParameter | `object`| The current CommandParameter of the command used when tapped. (Using XCT's TouchEffect.) |
| IsCurrentMonth | `bool`| The value used to determine if the CalendarDayView can be in the DayState.CurrentMonth or `DayState.OtherMonth` [DayState](#DayState). <br/><br/> Default: If the [`DateTime`](#DateTime) is in the same month as the CalendarView's [`NavigatedDate`](https://github.com/ME-MarvinE/XCalendar/wiki/CalendarView/#NavigatedDate) property. |
| IsToday | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Today` [DayState](#DayState). <br/><br/> Default: If the [`DateTime`](#DateTime)'s date is equal to the CalendarView's [`TodayDate`](https://github.com/ME-MarvinE/XCalendar/wiki/CalendarView/#TodayDate) property. |
| IsSelected | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Selected` [DayState](#DayState). <br/><br/> Default: If the [`DateTime`](#DateTime) is in the CalendarView's [`SelectedDates`](https://github.com/ME-MarvinE/XCalendar/wiki/CalendarView/#SelectedDates) property. |
| IsInvalid | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Invalid` [DayState](#DayState). <br/><br/> Default: If the [`DateTime`](#DateTime) is outside the CalendarView's [`DayRangeMinimumDate`](https://github.com/ME-MarvinE/XCalendar/wiki/CalendarView/#DayRangeMinimumDate) and [`DayRangeMaximumDate`](https://github.com/ME-MarvinE/XCalendar/wiki/CalendarView/#DayRangeMaximumDate). |

# Day States
The `CalendarDayView` provides methods and properties for determining whether the following properties are `true` or `false` - (**These are not mutually exclusive**. This allows more complex customisation using [Data Triggers](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/triggers#data-triggers).)
* IsCurrentMonth
* IsOtherMonth (Doesn't have it's own method or property as it is just the opposite of IsCurrentMonth)
* IsToday
* IsInvalid
* IsSelected

Based on the values of these properties, the `UpdateView` method in the `CalendarDayView` **evaluates an exclusive state** and updates the view with the associated properties.

Each exclusive state has a `BackgroundColor`, `TextColor`, `BorderColor`, `Command`, and `CommandParameter` property to go with it.  
For Example:
* `TodayBackgroundColor`
* `SelectedBorderColor`
* `InvalidTextColor`
* `OtherMonthCommand`.
* `CurrentMonthCommandParameter`.