## Properties

The `CalendarDayView` inherits from [[FramedLabel]].

| Property | Type | Description |
| ---------| -----| ----------- |
| CalendarView | `CalendarView`| The `CalendarView` the view is linked to. This is used for default implementation e.g determining if it is selected, if its out of range or determining when to redraw the view. |
| DateTime | `DateTime`| The date the view represents. |
| [[State]](#day-states)TextColor | `Color`| The `TextColor` to use when it is in the [[State]](#day-states) state. |
| [[State]](#day-states)BackgroundColor | `Color`| The `BackgroundColor` to use when it is in the [[State]](#day-states) state. |
| [[State]](#day-states)BorderColor | `Color`| The `BorderColor` to use when it is in the [[State]](#day-states) state. |
| [[State]](#day-states)Command | `ICommand`| The command to execute when tapping on a day in the [[State]](#day-states) state. |
| [[State]](#day-states)CommandParameter | `object`| The parameter of the command used when tapping on a day in the [[State]](#day-states) state. |
| Command | `ICommand`| The current command to execute when tapped. (Using XCT's TouchEffect.) |
| CommandParameter | `object`| The current CommandParameter of the command used when tapped. (Using XCT's TouchEffect.) |
| IsCurrentMonth | `object`| If the `DateTime` is in the same month as the `CalendarView's` `NavigatedDate` property. See [[Navigation]]. |
| IsToday | `bool`| If the `DateTime`'s date is equal to the `CalendarView`'s `TodayDate` property. See [[Navigation]]. |
| IsSelected | `bool`| If the `DateTime` is in the `CalendarView`'s `SelectedDates` property. See [[Date Selection]]. |
| IsOutOfRange | `bool`| If the `DateTime` is outside the `CalendarView`'s `DayRangeMinimumDate` and `DayRangeMaximumDate`. See [[Navigation]]. |