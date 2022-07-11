## Properties

| Property | Type | Description |
| ---------| -----| ----------- |
| <h4>NavigatedDate</h4> | `DateTime` | The date the CalendarView is currently navigated to.  |
| <h4>Days</h4> | `IEnumerable<ICalendarDay>`<br/> | The days currently being displayed by the calendar. |
| <h4>DaysOfWeek</h4> | `IList<DayOfWeek>`<br/> | The days of the week currently being displayed by the calendar. |
| <h4>ForwardsArrowCommand</h4> | `ICommand`<br/> | The command to execute when the right arrow is pressed. |
| <h4>ForwardsArrowCommandParameter</h4> | `object`<br/> | The command parameter used for `ForwardsArrowCommand` |
| <h4>BackwardsArrowCommand</h4> | `ICommand`<br/> | The command to execute when the left arrow is pressed. |
| <h4>BackwardsArrowCommandParameter</h4> | `object`<br/> | The command parameter used for `BackwardsArrowCommand` |
| <h4>DayTemplate</h4> | `DataTemplate` | How an individual day in [`Days`](CalendarView-Properties#Days) should be displayed. The `DataTemplate`'s `BindingContext` will be an `ICalendarDay`.|
| <h4>NavigationTemplate</h4> | `ControlTemplate` | How the navigation is displayed.<br/><br/> [`NavigateCalendarCommand`](CalendarView-Properties#NavigateCalendarCommand), [`NavigatedDate`](CalendarView-Properties#NavigatedDate) |
| <h4>NavigationHeightRequest</h4> | `double` | The `HeightRequest` of the NavigationView. |
| <h4>NavigationBackgroundColor</h4> | `Color` | The `BackgroundColor` of the NavigationView. |
| <h4>NavigationTextColor</h4> | `Color` | The `TextColor` of the `NavigatedDate` text in the NavigationView. |
| <h4>NavigationArrowColor</h4> | `Color`| The colour of the arrows in the NavigationView. |
| <h4>NavigationArrowBackgroundColor</h4> | `Color` | The `BackgroundColor` of the arrows in the NavigationView. |
| <h4>NavigationArrowCornerRadius</h4> | `float`| The `CornerRadius` of the arrows in the NavigationView. |
| <h4>DayNamesTemplate</h4> | `ControlTemplate` | How the [`DayNamesOrder`](CalendarView-Properties#DayNamesOrder) should be displayed. <br/><br/>[`DayNamesOrder`](CalendarView-Properties#DayNamesOrder), [`CustomDayNamesOrder`](CalendarView-Properties#CustomDayNamesOrder), [`StartOfWeekDayNamesOrder`](CalendarView-Properties#StartOfWeekDayNamesOrder), [`DayNameTemplate`](CalendarView-Properties#DayNameTemplate)|
| <h4>DayNamesHeightRequest</h4> | `double`| The `HeightRequest` of the DayNamesView. |
| <h4>DayNameTemplate</h4> | `DataTemplate` | How an individual `DayOfWeek` in the [`DayNamesOrder`](CalendarView-Properties#DayNamesOrder) should be displayed. The `DataTemplate`'s `BindingContext` will be an `ICalendarDay`. <br/><br/>[`DayNamesOrder`](CalendarView-Properties#DayNamesOrder), 
| <h4>DayNameVerticalSpacing</h4> | `double`| The vertical spacing between the DayNames in the DayNamesView. |
| <h4>DayNameHorizontalSpacing</h4> | `double`| The horizontal spacing between the DayNames in the DayNamesView. |
| <h4>DayNameTextColor</h4> | `Color`| The `TextColor` of an individual DayName in the DayNamesView.|
| <h4>MonthViewTemplate</h4> | `ControlTemplate` | How the [`Days`](CalendarView-Properties#Days) should be displayed.<br/><br/>[`Days`](CalendarView-Properties#Days), [`DayTemplate`](CalendarView-Properties#DayTemplate) |
| <h4>MonthViewHeightRequest</h4> | `double`| The `HeightRequest` of the MonthView.|