## Properties
The `CalendarDayView` provides default functionality such as being selectable or changing colours by setting only two of its properties: [`CalendarView`](#CalendarView) and [`DateTime`](#DateTime).

The `CalendarDayView` inherits from [[FramedLabel]].

| Property | Type | Description |
| ---------| -----| ----------- |
| CalendarView | `CalendarView`| The [`CalendarView`](CalendarView) the view is linked to. This is used for default implementation e.g determining if it is selected, if its out of range or determining when to redraw the view. |
| DateTime | `DateTime`| The date the view represents. |
| DayState | `DayState `| The exclusive state the CalendarDayView is in. <br/><br/>`DayState.CurrentMonth` <br/>`DayState.OtherMonth` <br/>`DayState.Today` <br/>`DayState.Selected` <br/>`DayState.Invalid` |
| [[State]](#day-states)TextColor | `Color`| The `TextColor` to use when it is in the [[State]](#day-states) state. |
| [[State]](#day-states)BackgroundColor | `Color`| The `BackgroundColor` to use when it is in the [[State]](#day-states) state. |
| [[State]](#day-states)BorderColor | `Color`| The `BorderColor` to use when it is in the [[State]](#day-states) state. |
| [[State]](#day-states)Command | `ICommand`| The command to execute when tapping on a day in the [[State]](#day-states) state. |
| [[State]](#day-states)CommandParameter | `object`| The parameter of the command used when tapping on a day in the [[State]](#day-states) state. |
| IsDayState[[State]](#day-states) | `bool`| A boolean indicating if [`DayState`](#DayState) is set to [[State]](#day-states). |
| Command | `ICommand`| The current command to execute when tapped. (Using XCT's TouchEffect.) |
| CommandParameter | `object`| The current CommandParameter of the command used when tapped. (Using XCT's TouchEffect.) |
| IsCurrentMonth | `object`| If the `DateTime` is in the same month as the `CalendarView's` `NavigatedDate` property. See [[Navigation]]. |
| IsToday | `bool`| If the `DateTime`'s date is equal to the `CalendarView`'s `TodayDate` property. See [[Navigation]]. |
| IsSelected | `bool`| If the `DateTime` is in the `CalendarView`'s `SelectedDates` property. See [[Date Selection]]. |
| IsInvalid | `bool`| If the `DateTime` is outside the `CalendarView`'s `DayRangeMinimumDate` and `DayRangeMaximumDate`. See [[Navigation]]. |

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