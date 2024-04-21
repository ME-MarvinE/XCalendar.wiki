## Properties

| Property | Type | Description |
| ---------| -----| ----------- |
| <h4>NavigatedDate</h4> | `DateTime` | The date used to generate the days that are currently being displayed. |
| <h4>Days</h4> | `IEnumerable<object>`<br/> | The days currently being displayed by the calendar. The objects should implement the `ICalendarDay` interface. |
| <h4>DaysOfWeek</h4> | `IList<DayOfWeek>`<br/> | The days of the week currently being displayed by the calendar. |
| <h4>LeftArrowCommand</h4> | `ICommand`<br/> | The `LeftArrowCommand` of the [NavigationView](https://github.com/ME-MarvinE/XCalendar/wiki/NavigationView-Properties). |
| <h4>LeftArrowCommandParameter</h4> | `object`<br/> | The `LeftArrowCommandParameter` of the [NavigationView](https://github.com/ME-MarvinE/XCalendar/wiki/NavigationView-Properties). |
| <h4>RightArrowCommand</h4> | `ICommand`<br/> | The `RightArrowCommand` of the [NavigationView](https://github.com/ME-MarvinE/XCalendar/wiki/NavigationView-Properties).|
| <h4>RightArrowCommandParameter</h4> | `object`<br/> | The `RightArrowCommandParameter` of the [NavigationView](https://github.com/ME-MarvinE/XCalendar/wiki/NavigationView-Properties). |
| <h4>DayTemplate</h4> | `DataTemplate` | How an individual day in [`Days`](CalendarView-Properties#Days) should be displayed. The `DataTemplate`'s `BindingContext` will be an `object` which should implement `ICalendarDay`.|
| <h4>NavigationViewTemplate</h4> | `ControlTemplate` | How the navigation bar is displayed. |
| <h4>DayNamesTemplate</h4> | `ControlTemplate` | How the [`DaysOfWeek`](CalendarView-Properties#DaysOfWeek) should be displayed. |
| <h4>DayNamesHeightRequest</h4> | `double`| The `HeightRequest` of the DayNamesView. |
| <h4>DayNameTemplate</h4> | `DataTemplate` | How an individual `DayOfWeek` in the [`DaysOfWeek`](CalendarView-Properties#DaysOfWeek) should be displayed. The `DataTemplate`'s `BindingContext` will be an `ICalendarDay`. |
| <h4>DayNameVerticalSpacing</h4> | `double`| The vertical spacing between the DayNames in the DayNamesView. |
| <h4>DayNameHorizontalSpacing</h4> | `double`| The horizontal spacing between the day names in the days of week. |
| <h4>DaysViewTemplate</h4> | `ControlTemplate` | How [`Days`](CalendarView-Properties#Days) should be displayed. |
| <h4>DaysViewHeightRequest</h4> | `double`| The `HeightRequest` of the DaysView.|