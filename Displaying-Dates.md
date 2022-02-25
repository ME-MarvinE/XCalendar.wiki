# Display Options
  
## Rows
You can set how many rows you want to display by setting the `Rows` property.  
  
The amount of rows can be automatically calculated based on the month by setting `AutoRows` to `true`.  
To make sure that the amount of rows displayed is the same for each month, `AutoRowsIsConsistent` can be set to `true`.
For example:  
* When `StartOfWeek` is Monday, the highest number of rows a month can have in 2022 is January, May, or October with 6. So despite other months needing less rows (Such as June needing 5), 6 rows will be shown for them too.
* When `StartOfWeek` is Monday, the highest number of rows a month can have in 2021 is May or August with 6. So despite other months needing less rows (Such as February needing 4), 6 rows will be shown for them too.

**Note:** `AutoRows` must be set *before* `Rows` so that the calendar initialises the page correctly with the given `Rows` value.
  
## Start of the Week

You can change the `StartOfWeek` property in order to specify what day of the week should be considered as the start.
For Example:
* The first row of February 2022 would display 1st Feb - 7th Feb when `StartOfWeek` is Monday.
* The first row of February 2022 would display 31st Jan - 6th Feb when `StartOfWeek` is Sunday.
* The first row of February 2022 would display 26th Jan - 1st Feb when `StartOfWeek` is Wednesday.
  
## Custom Day Names Order

You can specify a custom list of `DayOfWeek` to display on the calendar by changing/modifying the `CustomDayNamesOrder` collection and setting the `UseCustomDayNamesOrder` to `true`. This supports duplicates, non-chronological orders, and can be any length > 0.  
  
**This is purely visual**. The calendar first determines what dates to display based on the `StartOfWeek`, then it applies the `CustomDayNamesOrder` to the result. For example:  
When CustomDayNamesOrder is Sunday, Saturday, Friday, Thursday, Wednesday, Tuesday, Monday. The first row of February would be
```
With a StartOfWeek of Monday:
31st-Jan, 1st-Feb, 2nd-Feb, 3rd-Feb, 4th-Feb, 5th-Feb, 6th-Feb Normally.
6th-Feb, 5th-Feb, 4th-Feb, 3rd-Feb, 2nd-Feb, 1st-Feb, 31st-Jan With CustomDayNamesOrder.
```

```
With a StartOfWeek of Sunday:
30th-Jan, 31st-Jan, 1st-Feb, 2nd-Feb, 3rd-Feb, 4th-Feb, 5th-Feb Normally.
30th-Jan, 5th-Feb, 4rd-Feb, 3nd-Feb, 2nd-Feb, 1st-Feb, 31st-Jan With CustomDayNamesOrder.
```

```
With a StartOfWeek of Wednesday:
26th-Jan, 27th-Jan, 28th-Jan, 29th-Jan, 30th-Jan, 31st-Jan, 1st-Feb Normally.
30th-Jan, 29th-Jan, 28th-Jan, 27th-Jan, 26th-Jan, 1st-Feb, 31st-Jan With CustomDayNamesOrder.
```
  
## Page Start Mode
The `PageStartMode` can be set in order to determine what week the page will start on.  
For Example:  
  
* If you had `Rows` set to 1, `PageStartMode.FirstDayOfMonth` would only ever display the first week of the `NavigatedDate`'s month.
* If you had `Rows` set to 6, `PageStartMode.FirstDayOfYear` would only ever display the first 6 weeks of the `NavigatedDate`'s year.

The general rule is that your `PageStartMode` should always be smaller than or equal to the `NavigationTimeUnit`. You can find more info on this in [[Navigation]]  
  
# Properties
| Property | Type | Description |
| ----------- | -----| ------------|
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