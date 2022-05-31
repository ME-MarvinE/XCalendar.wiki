## Properties

| Property | Type | Description |
| ---------| -----| ----------- |
| <h5>DayTemplate</h5> | `DataTemplate` | How an individual `CalendarDay` should be displayed. The `DataTemplate` will be passed a `CalendarDay` which contains the `DateTime` property indicating what date its on. |
| NavigationTemplate | `ControlTemplate` | What the view displaying the navigation should be.<br/>**Useful:** `NavigateCalendarCommand`, `NavigatedDate` |
| NavigationHeightRequest | `double` | The `HeightRequest` of the NavigationView. |
| NavigationBackgroundColor | `Color` | The `BackgroundColor` of the NavigationView. |
| NavigationTextColor | `Color` | The `TextColor` of the `NavigatedDate` text in the NavigationView. |
| NavigationArrowColor | `Color`| The colour of the arrows in the NavigationView. |
| NavigationArrowBackgroundColor | `Color` | The `BackgroundColor` of the arrows in the NavigationView. |
| NavigationArrowCornerRadius | `float`| The `CornerRadius` of the arrows in the NavigationView. |
| DayNamesTemplate | `ControlTemplate` | What the view displaying the `DayNamesOrder` should be.<br/>**Useful:** `DayNamesOrder`, `DayNameTemplate` |
| DayNamesHeightRequest | `double`| The HeightRequest of the DayNamesView. |
| DayNameTemplate | `DataTemplate` | How an individual `DayOfWeek` should be displayed. |
| DayNameVerticalSpacing | `double`| The vertical spacing between the DayNames in the DayNamesView. |
| DayNameHorizontalSpacing | `double`| The horizontal spacing between the DayNames in the DayNamesView. |
| DayNameTextColor | `Color`| The `TextColor` of an individual DayName.|
| MonthViewTemplate| `ControlTemplate` | What the view displaying the `Days` should be.<br/>**Useful:** `Days`, `DayTemplate` |
| MonthViewHeightRequest | `double`| The `HeightRequest` of the MonthView.|
| NavigatedDate | `DateTime` | The date the calendar is currently navigated to.  |
| TodayDate | `DateTime` | The date the calendar will treat as 'Today'.  |
| NavigateCalendarCommand | `ICommand`<br/>*(Readonly Property)* | The command used to navigate the calendar.<br/>Calls `NavigateCalendar` internally which takes a parameter of type `int` indicating how many of the `NavigationTimeUnit` to navigate by.  |
| NavigationTimeUnit | `NavigationTimeUnit` | The time unit the `NavigatedDate` will change by when navigating.<br/><br/>`Day` Navigate by a day.<br/>`Week` Navigate by a week.<br/>`Month` Navigate by a month.<br/>`Year` Navigate by a year.
| ForwardsNavigationAmount| `int` | The number of `NavigationTimeUnit` to navigate by when navigating forwards. |
| BackwardsNavigationAmount| `int` | The number of `NavigationTimeUnit` to navigate by when navigating backwards. |
| DayRangeMinimumDate| `DateTime` | The inclusive lower bound of the 'Day Range'. |
| DayRangeMaximumDate| `DateTime` | The inclusive upper bound of the 'Day Range'. |
| ClampNavigationToDayRange | `bool` | Determines whether to treat `DayRangeMinimumDate` and `DayRangeMaximumDate` as the bounds for navigation as opposed to `DateTime.MinValue` and `DateTime.MaxValue`. |
| NavigationLoopMode | `NavigationLoopMode` | The behaviour of the calendar when navigating outside the allowed range.<br/><br/>`DontLoop` Don't loop.<br/>`LoopMinimum` Loop to the upper bound when navigating past the lower bound.<br/>`LoopMaximum` Loop to the lower bound when navigating past the upper bound.<br/>`LoopMiniumAndMaximum` Loop as defined in both `LoopMinimum` and `LoopMaximum`.<br/> |
| ChangeDateSelectionCommand | `ICommand`<br/>*(Readonly Property)* | Calls the `ChangeDateSelection` method internally. Takes a parameter of type `DateTime` specifying what date should be used to perform selection. |
| SelectionType | `SelectionType` | Defines how the user is able to select dates.<br/><br/>`SelectionType.None` Tapping on a date does nothing.<br/>`SelectionType.Single` The user can tap on a date to perform selection on.<br/> `SelectionType.Range` The user can specify a range of dates to perform selection on. The user can tap on a date to specify the start of the range (The user can tap on the start date again to remove it), then tap on another date to specify the end of the range which then triggers selection for all the dates in the range inclusive. |
| SelectionAction | `SelectionAction` | Defines what happens when a date is selected via the `ChangeDateSelection` or `CommitRangeSelection` methods.<br/><br/>`SelectionAction.Add` The dates will be added to the selection if not already present.<br/>`SelectionAction.Remove` The dates will be removed from the selection if present.<br/>`SelectionAction.Modify` Performs both `SelectionAction.Add` and `SelectionAction.Remove` on the selection.<br/>`SelectionAction.Replace` Will replace the current selection with the dates if they are not the same. |
| RangeSelectionStart | `DateTime?` | The start of the range of dates to perform selection on inclusive.<br/>If `RangeSelectionStart` and `RangeSelectionEnd` are not null, `CommitRangeSelection` will be called and their values will be set back to null. |
| RangeSelectionEnd | `DateTime?` | The end of the range of dates to perform selection on inclusive.<br/>If `RangeSelectionStart` and `RangeSelectionEnd` are not null, `CommitRangeSelection` will be called and their values will be set back to null. |
| DateSelectionChanged | `Event<DateSelectionChangedEventArgs>` | The event raised when `SelectedDates` is changed or modified. The `DateSelectionChangedEventArgs` expose the `PreviousSelection` and `CurrentSelection` properties.<br/><br/>**Note:** `DateSelectionChanged` will still be called if the collection contains the same elements but in a different order. Having duplicates may also cause unexpected behaviour. |
| Rows| `int` | The number of rows to display. Each row represents one week.  |
| AutoRows| `bool` | Whether the calendar should automatically determine the minimum number of rows needed to display the month or not. |
| AutoRowsIsConsistent| `bool` | Determines if the `AutoRows` property should display the same number of rows throughout each month in the year.  |
| StartOfWeek | `DayOfWeek` | The day of the week that will be considered as the start of the week. |
| DayNamesOrder | `ReadOnlyObservableCollection<DayOfWeek>`<br/> *(Readonly BindableProperty)* | The order that the days of the week are currently displayed in. This can either be the value of `StartOfWeekDayNamesOrder` or `CustomDayNamesOrder`. |
| StartOfWeekDayNamesOrder  | `ReadOnlyObservableCollection<DayOfWeek>`<br/> *(Readonly BindableProperty)* | The order the days of week are in based on the `StartOfWeek` property. |
| CustomDayNamesOrder | `ObservableRangeCollection<DayOfWeek>` | The days of the week to display when `UseCustomDayNamesOrder` is set to `true`. |
| UseCustomDayNamesOrder | `bool` | Determines if the calendar should display the `CustomDayNamesOrder` or the `StartOfWeekDayNamesOrder`.  |
| PageStartMode | `PageStartMode` | How the calendar will use the `NavigatedDate` to generate the first date in the page (and therefore the subsequent sequence of dates).<br/><br/>`FirstDayOfWeek` Use the first date in `NavigatedDate`'s Week.<br/> `FirstDayOfMonth` Use the first date in the first week of `NavigatedDate`'s Month.<br/> `FirstDayOfYear` Use the first date in the first week of `NavigatedDate`'s Year.<br/>  |
| Days | `ReadOnlyObservableCollection<CalendarDay>`<br/> *(Readonly BindableProperty)* | The days currently displayed by the calendar.<br/><br/>**Note:** Displayed days != displayed dates.<br/> For example if `DayNamesOrder` is "Monday, Monday, Monday Tuesday" and the row is displaying the week of 10th January 2022 - 16th January 2022, there would be 4 **days** displayed but only 2 **dates** displayed: 10th January 2022 and 11th January 2022. |