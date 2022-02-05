# Welcome to the XCalendar wiki!

Every single functional property can be modified within the sample app. If a property doesn't seem to make sense, try experimenting with it!
All properties are backed by a BindableProperty unless stated otherwise.
## Functional Properties
| Property | Type | Description |
| ----------- | -----| ------------|
| TodayDate | `DateTime` | The date the calendar will treat as 'Today'.  |

## Cosmetic Properties

| Property | Type | Description |
| ---------| -----| ----------- |
| NavigationHeightRequest | `double` | The HeightRequest of the NavigationView. |
| NavigationTextColor | `Color` | The colour of the text showing the `NavigatedDate` in the NavigationView. |
| NavigationArrowColor | `Color`| The colour of the arrows in the NavigationView. |
| NavigationArrowBackgroundColor | `Color`| The background colour of the arrows in the NavigationView. |
| NavigationArrowCornerRadius | `float`| The CornerRadius of the arrows in the NavigationView. |
| DayNamesHeightRequest | `double`| The HeightRequest of the DayNamesView. |
| DayNameVerticalSpacing | `double`| The vertical spacing between the DayNames in the DayNamesView. |
| DayNameHorizontalSpacing | `double`| The horizontal spacing between the DayNames in the DayNamesView. |
| DayNameTextColor | `Color`| ------------ |
| MonthViewHeightRequest | `double`| The HeightRequest of the MonthView.|
| DayHeightRequest | `double`| The HeightRequest of an individual CalendarDay in the MonthView. |
| DayCurrentMonthTextColor | `Color`| The colour of the CalendarDay text when its date is CurrentMonth |
| DayOtherMonthTextColor | `Color`| The colour of the CalendarDay text when its date is OtherMonth |
| DayOutOfRangeTextColor | `Color`| The colour of the CalendarDay text when its date is OutOfRange |
| DaySelectedTextColor | `Color`| The colour of the CalendarDay text when its date is Selected |

### Templates
If you define a template, you may need to implement their associated properties too depending on if you plan to use them from the calendar or not.
You can access the properties of a control inside a DataTemplate by setting its ControlTemplate to a ContentPresenter, then using RelativeSource bindings. This is done in the sample.

| Template | Type | Description | Related Functional Properties | Related Cosmetic Properties |
| -------- | -----| ------------| ----------------------------- | --------------------------- |
| NavigationTemplate | `ControlTemplate` | Control what the view displaying the navigation should be.  |  `NavigateCalendarCommand`<br/> `NavigatedDate` | `NavigationHeightRequest`<br/> `NavigationTextColor`<br/> `NavigationArrowColor`<br/> `NavigationArrowBackgroundColor`<br/> `NavigationArrowCornerRadius`
| DayNamesTemplate | `ControlTemplate` | Control what the view displaying the `DayNamesOrder` should be.  | `DayNamesOrder` | `DayNamesHeightRequest`<br/> `DayNameTemplate`<br/> `DayNameVerticalSpacing`<br/> `DayNameHorizontalSpacing`|
| DayNameTemplate | `DataTemplate` | Control how an individual `DayOfWeek` should be displayed.  | | `DayNameTextColor` |
| MonthViewTemplate| `ControlTemplate` | Control what the view displaying the `Days` should be.  | `Days`| `MonthViewHeightRequest`<br/> `DayTemplate`|
| DayTemplate| `DataTemplate` | Control how an individual `CalendarDay` should be displayed.  | `ChangeDateSelectionCommand` | `DateTime` (From the CalendarDay in the BindingContext of the DataTemplate)<br/> `DayHeightRequest`<br/> `DayCurrentMonthTextColor`<br/> `DayTodayTextColor`<br/> `DayOtherMonthTextColor`<br/> `DayOutOfRangeTextColor`<br/> `DaySelectedTextColor` |