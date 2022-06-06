# Rows
You can set how many rows you want to display by setting the [`Rows`](CalendarView#Rows) property.  
  
The amount of rows can be automatically calculated based on the month by setting [`AutoRows`](CalendarView#AutoRows) to `true`.  
To make sure that the amount of rows displayed is the same for each month, [`AutoRowsIsConsistent`](CalendarView#AutoRowsIsConsistent) can be set to `true`.
For example:  
* When [`StartOfWeek`](CalendarView#StartOfWeek) is Monday, the highest number of rows a month can have in 2022 is January, May, or October with 6. So despite other months needing less rows (Such as June needing 5), 6 rows will be shown for them too.
* When [`StartOfWeek`](CalendarView#StartOfWeek) is Monday, the highest number of rows a month can have in 2021 is May or August with 6. So despite other months needing less rows (Such as February needing 4), 6 rows will be shown for them too.

**Note:** Please see the [Edge Cases](Edge-Cases) page about the [`Rows`](CalendarView#Rows) property.
  
# Start of the Week

You can change the [`StartOfWeek`](CalendarView#StartOfWeek) property in order to specify what day of the week should be considered as the start.
For Example:
* The first row of February 2022 would display 1st Feb - 7th Feb when [`StartOfWeek`](CalendarView#StartOfWeek)` is Monday.
* The first row of February 2022 would display 31st Jan - 6th Feb when [`StartOfWeek`](CalendarView#StartOfWeek)` is Sunday.
* The first row of February 2022 would display 26th Jan - 1st Feb when [`StartOfWeek`](CalendarView#StartOfWeek)` is Wednesday.
  
# Custom Day Names Order

You can specify a custom list of `DayOfWeek` to display on the calendar by changing/modifying the [`CustomDayNamesOrder`](CalendarView#CustomDayNamesOrder) collection and setting the [`UseCustomDayNamesOrder`](CalendarView#UseCustomDayNamesOrder) to `true`. This supports duplicates, non-chronological orders, and can be any length greater than 0.  
  
**This is purely visual**. The calendar first determines what dates to display based on the [`StartOfWeek`](CalendarView#StartOfWeek), then it applies the [`CustomDayNamesOrder`](CalendarView#CustomDayNamesOrder) to the result. For example:  
When [`CustomDayNamesOrder`](CalendarView#CustomDayNamesOrder)is Sunday, Saturday, Friday, Thursday, Wednesday, Tuesday, Monday. The first row of February would be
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
  
# Page Start Mode
The [`PageStartMode`](CalendarView#PageStartMode) can be set in order to determine what week the page will start on.  
For Example:  
  
* If [`Rows`](CalendarView#Rows) is set to 1, `PageStartMode.FirstDayOfMonth` would only ever display the first week of the [`NavigatedDate`](CalendarView#NavigatedDate)'s month.
* If [`Rows`](CalendarView#Rows) is set to 6, `PageStartMode.FirstDayOfYear` would only ever display the first 6 weeks of the [`NavigatedDate`](CalendarView#NavigatedDate)'s year.

The general rule is that your [`PageStartMode`](CalendarView#PageStartMode) should always be smaller than or equal to the [`NavigationTimeUnit`](CalendarView#NavigationTimeUnit). You can find more info on this in [[Navigation]]

# DayStates
There are 5 DayStates a CalendarDayView can be in:
* CurrentMonth
* OtherMonth
* Today
* Selected
* Invalid
![Screenshot_20220606_132108_com companyname XCalendarFormsSample](https://user-images.githubusercontent.com/73718829/172160136-866ab333-636d-49e8-9630-963f5e950a09.png)

Using the above screenshot as an example, the dates from 30th May - 2nd June are `Invalid`, 6th June is `Today`, 15th June, 17th June, 18th June are `Selected`, 1st July - 10th July are `OtherMonth`, and the rest are `CurrentMonth`.