# Navigation
## Performing Navigation
### From UI
Navigation can be performed on the Calendar by tapping on the backwards and forwards arrows at the top.  
The backwards arrow calls the `NavigateCalendarCommand` passing the `BackwardsNavigationAmount` property as the parameter.  
The forwards arrow calls the `NavigateCalendarCommand` passing the `ForwardsNavigationAmount` property as the parameter.

### From Code
Navigation can be performed from code by calling the `NavigateCalendarCommand` which calls the `NavigateCalendar` method internally.  
Navigation can also be performed from code by changing the `NavigatedDate` property.

## Navigation Options

### Limiting to a range
Navigation can be limited to a specific range of dates by setting `ClampNavigationToDayRange` to `true`.  
You can modify the range by changing the `DayRangeMinimumDate` and `DayRangeMaximumDate` properties.

### Looping
You can specify the behaviour of the Calendar when trying to navigate outside the bounds of the day range by changing the `NavigationLoopMode` property.

### Navigation Amount
You can change the time unit the Calendar navigates in by changing the `NavigationTimeUnit` property.  
You can use the `BackwardsNavigationAmount` and `ForwardsNavigationAmount` properties as parameters when calling `NavigateCalendarCommand`.

## Properties
| Property | Type | Description |
| ----------- | -----| ------------|
| NavigatedDate | `DateTime` | The date the calendar is currently navigated to.  |
| DayRangeMinimumDate| `DateTime` | The inclusive lower bound of the 'In Range' dates. |
| DayRangeMaximumDate| `DateTime` | The inclusive upper bound of the 'In Range' dates. |
| ClampNavigationToDayRange | `bool` | When set to `true`, navigation past the `DayRangeMinimumDate` and `DayRangeMaximumDate` will not be allowed. When set to `false`, it is allowed. |
| NavigationTimeUnit | `NavigationTimeUnit` | The time unit the `NavigatedDate` will change by when navigating.<br/> `None` Do nothing when navigating.<br/> `Week` Add/subtract 7 days when navigating.<br/> `Month` Add/subtract 1 month when navigating.<br/> `Year` Add/subtract 1 year when navigating.<br/> `Page` Add/subtract by `Rows` * 7 |
| NavigationLoopMode | `NavigationLoopMode` | The behaviour of the calendar when navigating outside the allowed range.<br/> `DontLoop` Don't loop when navigating outside the allowed range.<br/> `LoopMinimum` Loop to the upper bound of the allowed range when navigating past the lower bound of the allowed range.<br/> `LoopMaximum` Loop to the lower bound of the allowed range when navigating past the upper bound of the allowed range.<br/> `LoopMiniumAndMaximum` Loop as defined in both `LoopMinimum` and `LoopMaximum`.<br/> |
| NavigateCalendarCommand | `ICommand` | *(ReadOnly Property)* The command used to navigate the calendar. Takes a parameter of type `bool` indicating whether to navigate forwards (true) or backwards (false).  |