## Properties

| Property | Type | Description |
| ---------| -----| ----------- |
| DayTemplate| `DataTemplate` | How an individual `CalendarDay` should be displayed. The `DataTemplate` will be passed a `CalendarDay` which contains the `DateTime` property indicating what date its on. |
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