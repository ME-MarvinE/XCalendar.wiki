## Properties
The `DayView` contains all the properties of a [Label](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/text/label).

| Property | Type | Description |
| ---------| -----| ----------- |
| <h4>DateTime</h4> | `DateTime`| The date the view represents. |
| <h4>Command</h4> | `ICommand`| The command to execute when pressed. |
| <h4>CommandParameter</h4> | `object`| The command parameter of the command used when pressed. |
| <h4>IsCurrentMonth</h4> | `bool`| The value used to determine if the CalendarDayView can be in the DayState.CurrentMonth or `DayState.OtherMonth` [DayState](#DayState). |
| <h4>IsToday</h4> | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Today` [DayState](#DayState). |
| <h4>IsSelected</h4> | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Selected` [DayState](#DayState). |
| <h4>IsInvalid</h4> | `bool`| The value used to determine if the CalendarDayView can be in the `DayState.Invalid` [DayState](#DayState). |  
| <h4>DayState</h4> | `DayState `| The exclusive state the CalendarDayView is in. |
| <h4>AutoSetStyleBasedOnDayState</h4> | `bool`| When set to `true` (which is its default value), the DayView will update its active style based on any properties that may change the [`DayState`](#DayState). For example `DateTime` or `IsCurrentMonth` |
| <h4>IsDayStateCurrentMonth</h4> | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.CurrentMonth`. |
| <h4>IsDayStateOtherMonth</h4> | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.OtherMonth`. |
| <h4>IsDayStateToday</h4> | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.Today`. |
| <h4>IsDayStateSelected</h4> | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.Selected`. |
| <h4>IsDayStateInvalid</h4> | `bool`| Indicates if the CalendarDayView's [`DayState`](#DayState) is `DayState.Invalid`. |
| <h4>CurrentMonthStyle</h4> | `Style`| The style to apply to the control when it is in the `DayState.CurrentMonth` [`DayState`](#DayState). The default value for this can be accessed in the `XCalendar.[Forms/Maui].Styles.DefaultStyles` class which can also be referenced in XAML using the `{x:Static}` markup extension. |
| <h4>OtherMonthStyle</h4> | `Style`| The style to apply to the control when it is in the `DayState.OtherMonth` [`DayState`](#DayState). The default value for this can be accessed in the `XCalendar.[Forms/Maui].Styles.DefaultStyles` class which can also be referenced in XAML using the `{x:Static}` markup extension. |
| <h4>TodayStyle</h4> | `Style`| The style to apply to the control when it is in the `DayState.Today` [`DayState`](#DayState). The default value for this can be accessed in the `XCalendar.[Forms/Maui].Styles.DefaultStyles` class which can also be referenced in XAML using the `{x:Static}` markup extension. |
| <h4>SelectedStyle</h4> | `Style`| The style to apply to the control when it is in the `DayState.Selected` [`DayState`](#DayState). The default value for this can be accessed in the `XCalendar.[Forms/Maui].Styles.DefaultStyles` class which can also be referenced in XAML using the `{x:Static}` markup extension. 
| <h4>InvalidStyle</h4> | `Style`| The style to apply to the control when it is in the `DayState.Invalid` [`DayState`](#DayState). The default value for this can be accessed in the `XCalendar.[Forms/Maui].Styles.DefaultStyles` class which can also be referenced in XAML using the `{x:Static}` markup extension. |
| <h4>Events</h4> | `IEnumerable<IEvent>`| The events to be shown. The default look is an indicator, the default indicator look only works with events that have a `Color` property such as the `ColoredEvent` classes in `XCalendar.Forms.Models` and `XCalendar.Maui.Models`. |
| <h4>EventsTemplate</h4> | `ControlTemplate`| The template used to display the events of the `Events` property. |
| <h4>EventTemplate</h4> | `DataTemplate`| The template used to display an event. |
| <h4>EventWidthRequest</h4> | `double`| The `WidthRequest` of a displayed event. |
| <h4>EventHeightRequest</h4> | `double`| The `HeightRequest` of a displayed event. |
| <h4>EventsSpacing</h4> | `double`| The spacing of displayed events. |
| <h4>EventsOrientation</h4> | `StackOrientation`| The orientation of the events. This can either be vertical or horizontal. |
| <h4>AutoEventsViewVisibility</h4> | `bool`| When this is `true`, the view for events is only shown if there is at least one event. If there are no events, the view is collapsed.<br/>When this is `false`, the view for events is always shown. This is useful if you're using templates and want to use custom logic that depends on the events view always being shown. |
  
## DayStates
There are 5 DayStates a CalendarDayView can be in:
* `CurrentMonth`
* `OtherMonth`
* `Today`
* `Selected`
* `Invalid`
<img src="https://user-images.githubusercontent.com/73718829/172160136-866ab333-636d-49e8-9630-963f5e950a09.png" width="45%">

Using the above screenshot as an example:
* The dates from 30th May - 2nd June are `Invalid`,
* 6th June is `Today`
* 15th June, 17th June, 18th June are `Selected`
* 1st July - 10th July are `OtherMonth`
* The rest are `CurrentMonth`.