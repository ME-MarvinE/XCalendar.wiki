# Implementation
The `CalendarDayView` provides default functionality such as being selectable or changing colours by setting only two of its properties: `CalendarView` and `DateTime`.
  
Barebones implementation: 

```xaml
<ContentPage 
    xmlns="http://xamarin.com/schemas/2014/forms" 
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml" 
    x:Class="XCalendarSample.Views.MainPage"
    xmlns:xc="clr-namespace:XCalendar;assembly=XCalendar"
    xmlns:xcModels="clr-namespace:XCalendar.Models;assembly=XCalendar">

    <-- Inside the CalendarView -->

    <xc:CalendarView x:Name="MyCalendar">
        <xc:CalendarView.DayTemplate>
            <DataTemplate x:DataType="{x:Type xcModels:CalendarDay}">
                <xc:CalendarDayView
                    CalendarView="{Binding ., Source={x:Reference MyCalendar}}"
                    DateTime="{Binding DateTime}"/>
              </DataTemplate>
        <xc:CalendarView.DayTemplate>
    </xc:CalendarView>
   
    <-- Outside the CalendarView -->

    <xc:CalendarDayView
    CalendarView="{Binding ., Source={x:Reference MyCalendar}}"
    DateTime="2/07/2022"/>
    

</ContentPage>
``` 
  
# Properties

The `CalendarDayView` inherits from `FramedLabel`. More info in [[Misc]].

| Property | Type | Description |
| ---------| -----| ----------- |
| CalendarView | `CalendarView`| The `CalendarView` the view is linked to. This is used for default implementation e.g determining if it is selected, if its out of range or determining when to redraw the view. |
| DateTime | `DateTime`| The date the view represents. |
| [[State]](#day-states)TextColor | `Color`| The `TextColor` to use when it is in the [[State]](#day-states) state. |
| [[State]](#day-states)BackgroundColor | `Color`| The `BackgroundColor` to use when it is in the [[State]](#day-states) state. |
| [[State]](#day-states)BorderColor | `Color`| The `BorderColor` to use when it is in the [[State]](#day-states) state. |
| [[State]](#day-states)Command | `ICommand`| The command to execute when tapping on a day in the [[State]](#day-states) state. |
| [[State]](#day-states)CommandParameter | `object`| The parameter of the command used when tapping on a day in the [[State]](#day-states) state. |
| Command | `ICommand`| The current command to execute when tapped. (Using XCT's TouchEffect.) |
| CommandParameter | `object`| The current CommandParameter of the command used when tapped. (Using XCT's TouchEffect.) |
| IsCurrentMonth | `object`| If the `DateTime` is in the same month as the `CalendarView's` `NavigatedDate` property. See [[Navigation]]. |
| IsToday | `bool`| If the `DateTime`'s date is equal to the `CalendarView`'s `TodayDate` property. See [[Navigation]]. |
| IsSelected | `bool`| If the `DateTime` is in the `CalendarView`'s `SelectedDates` property. See [[Date Selection]]. |
| IsOutOfRange | `bool`| If the `DateTime` is outside the `CalendarView`'s `DayRangeMinimumDate` and `DayRangeMaximumDate`. See [[Navigation]]. |

## Default Values

(Excluding colours. Too much typing. View from the source code if needed.)

| Property | Value |
| ---------| ----- |
| Text | Binded to the `DateTime` property. |
| CurrentMonthCommand | Binded to the CalendarView's `UpdateDateSelectionCommand`. |
| CurrentMonthCommandParameter | Binded to the `DateTime` property. |
| TodayCommand | Binded to the CalendarView's `UpdateDateSelectionCommand`. |
| TodayCommandParameter | Binded to the `DateTime` property. |
| SelectedCommand | Binded to the CalendarView's `UpdateDateSelectionCommand`. |
| SelectedCommandParameter | Binded to the `DateTime` property. |

# Day States
The `CalendarDayView` provides methods and properties for determining whether the following properties are `true` or `false` - **These are not mutually exclusive themselves**.
* IsCurrentMonth
* IsOtherMonth (Doesn't have it's own method or property as it is just the opposite of IsCurrentMonth)
* IsToday
* IsOutOfRange
* IsSelected

Based on the values of these properties, the `UpdateView` method in the `CalendarDayView` **evaluates an exclusive state** and updates the view with the associated properties.

Each exclusive state has a `BackgroundColor`, `TextColor`, `BorderColor`, `Command`, and `CommandParameter` property to go with it.  
For Example:
* `TodayBackgroundColor`
* `SelectedBorderColor`
* `OutOfRangeTextColor`
* `OtherMonthCommand`.
* `CurrentMonthCommandParameter`.

