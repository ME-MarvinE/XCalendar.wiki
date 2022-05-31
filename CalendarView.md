## Properties

| Property | Type | Description |
| ---------| -----| ----------- |
| <h4>DayTemplate</h4> | `DataTemplate` | How an individual day in [`Days`](#Days) should be displayed. The `DataTemplate`'s `BindingContext` will be an `ICalendarDay`.|
| <h4>NavigationTemplate</h4> | `ControlTemplate` | How the navigation is displayed.<br/><br/> [`NavigateCalendarCommand`](#NavigateCalendarCommand), [`NavigatedDate`](#NavigatedDate) |
| <h4>NavigationHeightRequest</h4> | `double` | The `HeightRequest` of the NavigationView. |
| <h4>NavigationBackgroundColor</h4> | `Color` | The `BackgroundColor` of the NavigationView. |
| <h4>NavigationTextColor</h4> | `Color` | The `TextColor` of the `NavigatedDate` text in the NavigationView. |
| <h4>NavigationArrowColor</h4> | `Color`| The colour of the arrows in the NavigationView. |
| <h4>NavigationArrowBackgroundColor</h4> | `Color` | The `BackgroundColor` of the arrows in the NavigationView. |
| <h4>NavigationArrowCornerRadius</h4> | `float`| The `CornerRadius` of the arrows in the NavigationView. |
| <h4>DayNamesTemplate</h4> | `ControlTemplate` | How the [`DayNamesOrder`](#DayNamesOrder) should be displayed. <br/><br/>[`DayNamesOrder`](#DayNamesOrder), [`CustomDayNamesOrder`](#CustomDayNamesOrder), [`StartOfWeekDayNamesOrder`](#StartOfWeekDayNamesOrder), [`DayNameTemplate`](#DayNameTemplate)|
| <h4>DayNamesHeightRequest</h4> | `double`| The `HeightRequest` of the DayNamesView. |
| <h4>DayNameTemplate</h4> | `DataTemplate` | How an individual `DayOfWeek` in the [`DayNamesOrder`](#DayNamesOrder) should be displayed. The `DataTemplate`'s `BindingContext` will be an `ICalendarDay`. <br/><br/>[`DayNamesOrder`](#DayNamesOrder), [`CustomDayNamesOrder`](#CustomDayNamesOrder), [`StartOfWeekDayNamesOrder`](#StartOfWeekDayNamesOrder) |
| <h4>DayNameVerticalSpacing</h4> | `double`| The vertical spacing between the DayNames in the DayNamesView. |
| <h4>DayNameHorizontalSpacing</h4> | `double`| The horizontal spacing between the DayNames in the DayNamesView. |
| <h4>DayNameTextColor</h4> | `Color`| The `TextColor` of an individual DayName in the DayNamesView.|
| <h4>MonthViewTemplate</h4> | `ControlTemplate` | How the [`Days`](#Days) should be displayed.<br/><br/>[`Days`](#Days), [`DayTemplate`](#DayTemplate) |
| <h4>MonthViewHeightRequest</h4> | `double`| The `HeightRequest` of the MonthView.|
| <h4>NavigatedDate</h4> | `DateTime` | The date the CalendarView is currently navigated to.  |
| <h4>TodayDate</h4> | `DateTime` | The date the CalendarView will treat as 'Today'.  |
| <h4>NavigateCalendarCommand</h4> | `ICommand`<br/>*(Readonly Property)* | The command used to navigate the calendar.<br/>Calls `NavigateCalendar` internally which takes a parameter of type `int` indicating how many `NavigationTimeUnit`s to navigate by.  |
| <h4>NavigationTimeUnit</h4> | `NavigationTimeUnit` | The time unit the `NavigatedDate` will change by when navigating.<br/><br/>`NavigationTimeUnit.Day` Navigate by a day.<br/>`NavigationTimeUnit.Week` Navigate by a week.<br/>`NavigationTimeUnit.Month` Navigate by a month.<br/>`NavigationTimeUnit.Year` Navigate by a year.
| <h4>ForwardsNavigationAmount</h4> | `int` | The number of `NavigationTimeUnit`s to navigate by when navigating forwards. |
| <h4>BackwardsNavigationAmount</h4> | `int` | The number of `NavigationTimeUnit`s to navigate by when navigating backwards. |
| <h4>NavigationLowerBound</h4> | `DateTime` | The inclusive lower bound of the range of dates the CalendarView can navigate to. |
| <h4>NavigationUpperBound</h4>| `DateTime` | The inclusive upper bound of the range of dates the CalendarView can navigate to. |
| <h4>NavigationLoopMode</h4> | `NavigationLoopMode` | The behaviour of the calendar when navigating outside the allowed range.<br/>`NavigationLoopMode.DontLoop` Don't loop.<br/>`NavigationLoopMode.LoopMinimum` Loop to the upper bound when navigating past the lower bound.<br/>`NavigationLoopMode.LoopMaximum` Loop to the lower bound when navigating past the upper bound.<br/>`NavigationLoopMode.LoopMiniumAndMaximum` Loop as defined in both `LoopMinimum` and `LoopMaximum`.<br/> |
| <h4>ChangeDateSelectionCommand</h4> | `ICommand`<br/>*(Readonly Property)* | Calls the `ChangeDateSelection` method internally. Takes a parameter of type `DateTime` specifying what date should be used to perform selection. |
| <h4>SelectionType</h4> | `SelectionType` | Defines how the user is able to select dates.<br/><br/>`SelectionType.None` Tapping on a date does nothing.<br/>`SelectionType.Single` The user can tap on a date to perform selection on.<br/> `SelectionType.Range` The user can specify a range of dates to perform selection on. The user can tap on a date to specify the start of the range (The user can tap on the start date again to remove it), then tap on another date to specify the end of the range which then triggers selection for all the dates in the range inclusive. |
| <h4>SelectionAction</h4> | `SelectionAction` | Defines what happens when a date is selected via the `ChangeDateSelection` or `CommitRangeSelection` methods.<br/><br/>`SelectionAction.Add` The dates will be added to the selection if not already present.<br/>`SelectionAction.Remove` The dates will be removed from the selection if present.<br/>`SelectionAction.Modify` Performs both `SelectionAction.Add` and `SelectionAction.Remove` on the selection.<br/>`SelectionAction.Replace` Will replace the current selection with the dates if they are not the same. |
| <h4>RangeSelectionStart</h4> | `DateTime?` | The start of the range of dates to perform selection on inclusive.<br/>If `RangeSelectionStart` and `RangeSelectionEnd` are not null, `CommitRangeSelection` will be called and their values will be set back to null. |
| <h4>RangeSelectionEnd</h4> | `DateTime?` | The end of the range of dates to perform selection on inclusive.<br/>If `RangeSelectionStart` and `RangeSelectionEnd` are not null, `CommitRangeSelection` will be called and their values will be set back to null. |
| <h4>DateSelectionChanged</h4> | `Event<DateSelectionChangedEventArgs>` | The event raised when `SelectedDates` is changed or modified. The `DateSelectionChangedEventArgs` expose the `PreviousSelection` and `CurrentSelection` properties.<br/><br/>**Note:** `DateSelectionChanged` will still be called if the collection contains the same elements but in a different order. Having duplicates may also cause unexpected behaviour. |
| <h4>Rows</h4> | `int` | The number of rows to display. Each row represents one week.  |
| <h4>AutoRows</h4> | `bool` | Whether the calendar should automatically determine the minimum number of rows needed to display the month or not. |
| <h4>AutoRowsIsConsistent</h4> | `bool` | Determines if the `AutoRows` property should display the same number of rows throughout each month in the year.  |
| <h4>StartOfWeek</h4> | `DayOfWeek` | The day of the week that will be considered as the start of the week. |
| <h4>DayNamesOrder</h4> | `ReadOnlyObservableCollection<DayOfWeek>`<br/> *(Readonly BindableProperty)* | The order that the days of the week are currently displayed in. This can either be the value of `StartOfWeekDayNamesOrder` or `CustomDayNamesOrder`. |
| <h4>StartOfWeekDayNamesOrder</h4>  | `ReadOnlyObservableCollection<DayOfWeek>`<br/> *(Readonly BindableProperty)* | The order the days of week are in based on the `StartOfWeek` property. |
| CustomDayNamesOrder</h4> | `ObservableRangeCollection<DayOfWeek>` | The days of the week to display when `UseCustomDayNamesOrder` is set to `true`. |
| <h4>UseCustomDayNamesOrder</h4> | `bool` | Determines if the calendar should display the `CustomDayNamesOrder` or the `StartOfWeekDayNamesOrder`.  |
| <h4>PageStartMode</h4> | `PageStartMode` | How the calendar will use the `NavigatedDate` to generate the first date in the page (and therefore the subsequent sequence of dates).<br/><br/>`PageStartMode.FirstDayOfWeek` Use the first date in `NavigatedDate`'s Week.<br/> `PageStartMode.FirstDayOfMonth` Use the first date in the first week of `NavigatedDate`'s Month.<br/> `PageStartMode.FirstDayOfYear` Use the first date in the first week of `NavigatedDate`'s Year.<br/>  |
| <h4>Days</h4> | `ReadOnlyObservableCollection<CalendarDay>`<br/> *(Readonly BindableProperty)* | The [`Days`](#Days) currently being displayed by the calendar.<br/><br/>**Note:** Displayed days != displayed dates.<br/> For example if `DayNamesOrder` is "Monday, Monday, Monday Tuesday" and the row is displaying the week of 10th January 2022 - 16th January 2022, there would be 4 **days** displayed but only 2 **dates** displayed: 10th January 2022 and 11th January 2022. |
| <h4>DayResolver</h4> | `ICalendarDayResolver` | The `ICalendarDayResolver` the CalendarView will use to update [`Days`](#Days).  |