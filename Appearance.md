## CalendarView
The CalendarView defines several properties and templates to customise its appearance.

## Navigation

| Property | Type | Description |
| ---------| -----| ----------- |
| NavigationTemplate | `ControlTemplate` | What the view displaying the navigation should be.<br/>**Useful:** `NavigateCalendarCommand`, `NavigatedDate` |
| NavigationHeightRequest | `double` | The `HeightRequest` of the NavigationView. |
| NavigationTextColor | `Color` | The `TextColor` of the `NavigatedDate` text in the NavigationView. |
| NavigationArrowColor | `Color`| The colour of the arrows in the NavigationView. |
| NavigationArrowBackgroundColor | `Color` | The `BackgroundColor` of the arrows in the NavigationView. |
| NavigationArrowCornerRadius | `float`| The `CornerRadius` of the arrows in the NavigationView. |

## DayNames

| Property | Type | Description |
| ---------| -----| ----------- |
| DayNamesTemplate | `ControlTemplate` | What the view displaying the `DayNamesOrder` should be.<br/>**Useful:** `DayNamesOrder`, `DayNameTemplate` |
| DayNamesHeightRequest | `double`| The HeightRequest of the DayNamesView. |
| DayNameTemplate | `DataTemplate` | How an individual `DayOfWeek` should be displayed. |
| DayNameVerticalSpacing | `double`| The vertical spacing between the DayNames in the DayNamesView. |
| DayNameHorizontalSpacing | `double`| The horizontal spacing between the DayNames in the DayNamesView. |
| DayNameTextColor | `Color`| The `TextColor` of an individual DayName.|

## MonthView

| Property | Type | Description |
| ---------| -----| ----------- |
| MonthViewTemplate| `ControlTemplate` | What the view displaying the `Days` should be.<br/>**Useful:** `Days`, `DayTemplate` |
| MonthViewHeightRequest | `double`| The `HeightRequest` of the MonthView.|
| DayTemplate| `DataTemplate` | How an individual `CalendarDay` should be displayed.<br/>**Useful:** `ChangeDateSelectionCommand`, `DateTime` (From the `CalendarDay` in the BindingContext of the `DataTemplate`)
| DayVerticalOptions | `LayoutOptions`| The `VerticalOptions` of each day in the MonthView. |
| DayHorizontalOptions | `LayoutOptions`| The `HorizontalOptions` of each day in the MonthView. |
| DayWidthRequest | `double`| The `WidthRequest` of each day in the MonthView. |
| DayHeightRequest | `double`| The `HeightRequest` of each day in the MonthView. |
| DayMargin | `Thickness`| The `Margin` of each day in the MonthView. |
| DayPadding | `Thickness`| The `Padding` of each day in the MonthView. |
| DayCornerRadius| `float`| The `CornerRadius` of each day in the MonthView. |
| DayHasShadow | `bool`| Whether each day in the MonthView has a shadow or not. |
| Day[[State]](#calendardayview-states)TextColor | `Color`| The `TextColor` of a day in the MonthView when it is in the [[State]](#calendardayview-states) state. |
| Day[[State]](#calendardayview-states)BackgroundColor | `Color`| The `BackgroundColor` of a day in the MonthView when it is in the [[State]](#calendardayview-states) state. |
| Day[[State]](#calendardayview-states)BorderColor | `Color`| The `BorderColor` of a day in the MonthView when it is in the [[State]](#calendardayview-states) state. |

### Day States
The `CalendarDayView` provides methods and properties for determining whether the following states are `true` or `false`. These are not mutually exclusive:
* CurrentMonth
* OtherMonth (Doesn't have it's own method or property as it is just the opposite of IsCurrentMonth)
* Today
* OutOfRange
* Selected

Each state has a `BackgroundColor`, `TextColor`, and `BorderColor` property to go with it.  
For example `TodayBackgroundColor`, `OtherMonthBorderColor`, or `OutOfRangeTextColor`.

Based on the values of these states, the `UpdateView` method in the `CalendarDayView` evaluates an exclusive state and updates the view with its associated properties.
