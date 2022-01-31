# Welcome to the XCalendar wiki!

Every single control property can be modified within the sample app. If a property doesn't seem to make sense, try experimenting with it!
All properties are backed by a BindableProperty unless stated otherwise.
## Functional Properties
| Property | Type | Description |
| ----------- | -----| ------------|
| NavigatedDate | `DateTime?` | The date the calendar is currently navigated to.  |
| TodayDate | `DateTime` | The date the calendar will treat as 'Today'.  |
| DayRangeMinimumDate| `DateTime` | The lower bound of the dates the calendar considers as 'In Range'. Inclusive.  |
| DayRangeMaximumDate| `DateTime` | The upper bound of the dates the calendar considers as 'In range'. Inclusive.  |
| ClampNavigatedDateToDayRange | `bool` | When set to `true`, navigation past the `DayRangeMinimumDate` and `DayRangeMaximumDate` will not be allowed. When set to `false`, it is allowed. |
| StartOfWeek | `DayOfWeek` | The day of the week that will be considered as the start of the week. |
| StartOfWeekDayNamesOrder  | `ReadOnlyObservableCollection<DayOfWeek>` | *(ReadOnly BindableProperty)* The order that the days of week are in based on the `StartOfWeek` property. |
| CustomDayNamesOrder | `ObservableRangeCollection<DayOfWeek>` | A custom list of days of the week to display when `UseCustomDayNamesOrder` is set to true.  |
| UseCustomDayNamesOrder | `bool` | Determines if the calendar should display the `CustomDayNamesOrder` or the `StartOfWeekDayNamesOrder`.  |
| DayNamesOrder | `ReadOnlyObservableCollection<DayOfWeek>` | *(ReadOnly BindableProperty)* The order that the days of the week are currently displayed in. This can either be the value of `StartOfWeekDayNamesOrder` or `CustomDayNamesOrder`. This is purely cosmetic. |
| Rows| `int` | The number of rows to display. Each row represents one week.  |
| AutoRows| `bool` | Whether the calendar should automatically determine the minimum number of rows needed to display the month or not. |
| AutoRowsIsConsistent| `bool` | Determines if the `AutoRows` property should display the same number of rows throughout each month in the year. For example (When StartOfWeek is Monday) April 2022 has 5 rows but May 2022 has 6 rows, so April will also be displayed with 6 rows. |
| NavigationTimeUnit | `NavigationTimeUnit` | The time unit the `NavigatedDate` will change by when navigating.<br/> `None` Do nothing when navigating.<br/> `Week` Add/subtract 7 days when navigating.<br/> `Month` Add/subtract 1 month when navigating.<br/> `Year` Add/subtract 1 year when navigating.<br/> `Page` Add/subtract by `Rows` * 7 |
| NavigationLoopMode | `NavigationLoopMode` | The behaviour of the calendar when navigating outside the allowed range.<br/> `DontLoop` Don't loop when navigating outside the allowed range.<br/> `LoopMinimum` Loop to the upper bound of the allowed range when navigating past the lower bound of the allowed range.<br/> `LoopMaximum` Loop to the lower bound of the allowed range when navigating past the upper bound of the allowed range.<br/> `LoopMiniumAndMaximum` Loop as defined in both `LoopMinimum` and `LoopMaximum`.<br/> |
| PageStartMode | `PageStartMode` | How the calendar will use the `NavigatedDate` to generate the first date in the page (and therefore the subsequent sequence of dates).<br/> `FirstDayOfWeek` Use the first date in `NavigatedDate`'s Week.<br/> `FirstDayOfMonth` Use the first date in the first week of `NavigatedDate`'s Month.<br/> `FirstDayOfYear` Use the first date in the first week of `NavigatedDate`'s Year.<br/>  |
| Days | `ReadOnlyObservableCollection<CalendarDay>` | *(ReadOnly BindableProperty)* The days displayed by the current page. Note that displayed days != displayed dates.<br/> For example if `DayNamesOrder` is "Monday, Monday, Monday Tuesday" and the row is displaying the week of 10th January 2022 - 16th January 2022, there would be 4 days displayed but only 2 dates displayed: 10th January 2022 and 11th January 2022.  |
| NavigateCalendarCommand | `ICommand` | *(ReadOnly Property)* The command used to navigate the calendar. Takes a parameter of type `bool` indicating whether to navigate forwards (true) or backwards (false).  |
| ChangeDateSelectionCommand | `ICommand` | *(ReadOnly Property)* The command uses to select/unselect a date. Takes a parameter of type `DateTime` indicating what date to select/unselect.  |



## Cosmetic Properties
If you define a template, you may need to implement their associated properties too depending on if you plan to use them from the calendar or not.
You can access the properties of a control inside a DataTemplate by setting its ControlTemplate to a ContentPresenter, then using RelativeSource bindings. This is done in the sample.

| Property | Type | Description | Related Functional Properties | Related Cosmetic Properties |
| -------- | -----| ------------| ----------------------------- | --------------------------- |
| NavigationTemplate | `ControlTemplate` | Control what the view displaying the navigation should be.  |  `NavigateCalendarCommand`<br/> `NavigatedDate` | `NavigationHeightRequest`<br/> `NavigationTextColor`<br/> `NavigationArrowColor`<br/> `NavigationArrowBackgroundColor`<br/> `NavigationArrowCornerRadius`
| NavigatedDate | `DateTime` | The date the calendar is currently navigated to.  | grgrg | fefeef |
| NavigatedDate | `DateTime` | The date the calendar is currently navigated to.  | grgrg | fefeef |
| NavigatedDate | `DateTime` | The date the calendar is currently navigated to.  | grgrg | fefeef |
| NavigatedDate | `DateTime` | The date the calendar is currently navigated to.  | grgrg | fefeef |
| NavigatedDate | `DateTime` | The date the calendar is currently navigated to.  | grgrg | fefeef |
#### `NavigationTemplate`
Control what the view displaying the navigation should be.
##### Associated Control Properties
* `NavigateCalendarCommand`
* `NavigatedDate`
##### Associated Customisation Properties
* `NavigationHeightRequest`
* `NavigationTextColor`
* `NavigationArrowColor`
* `NavigationArrowBackgroundColor`
* `NavigationArrowCornerRadius`

#### `DayNamesTemplate`
Control what the view displaying the `DayNamesOrder` should be.
##### Associated Control Properties
* `DayNamesOrder`
##### Associated Customisation Properties
* `DayNamesHeightRequest`
* `DayNameTemplate`
* `DayNameVerticalSpacing`
* `DayNameHorizontalSpacing`

#### `DayNameTemplate`
Control how an individual `DayOfWeek` should be displayed.
##### Associated Control Properties
##### Associated Customisation Properties
* `DayNameTextColor`

#### `MonthViewTemplate`
Control what the view displaying the `Days` should be.
##### Associated Control Properties
`Days`
##### Associated Customisation Properties
* `MonthViewHeightRequest`
* `DayTemplate`

#### `DayTemplate`
Control how an individual `CalendarDay` should be displayed.
##### Associated Control Properties
* `ChangeDateSelectionCommand`
##### Associated Customisation Properties
* `DateTime` (From the CalendarDay in the BindingContext of the DataTemplate)
* `DayHeightRequest`
* `DayCurrentMonthTextColor`
* `DayTodayTextColor`
* `DayOtherMonthTextColor`
* `DayOutOfRangeTextColor`
* `DaySelectedTextColor`
