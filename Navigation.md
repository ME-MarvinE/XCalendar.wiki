# From UI
Navigation can be performed on the Calendar by tapping on the backwards and forwards arrows at the top.  

# From Code
Navigation can be performed by executing the `NavigateCalendarCommand` which calls the `NavigateCalendar` method internally.  
Navigation can also be performed by changing the `NavigatedDate` property.

# Navigation Options

### Navigation Amount
You can change the time unit the calendar navigates in by changing the `NavigationTimeUnit` property.  
You can change the amount the forwards and backwards arrows navigate by by changing the `BackwardsNavigationAmount` and `ForwardsNavigationAmount` properties.  
For example:  
* `NavigationTimeUnit.Day` + a NavigationAmount of 15 will move the calendar 15 days forward.
* `NavigationTimeUnit.Day` + a NavigationAmount of -15 will move the calendar 15 days backward.
* `NavigationTimeUnit.Month` + a NavigationAmount of 3 will move the calendar 3 months forward.
* `NavigationTimeUnit.Year` + a NavigationAmount of -8 will move the calendar 8 years backward.

### Limiting
Navigation can be limited to a specific range of dates by setting `ClampNavigationToDayRange` to `true` and changing the `DayRangeMinimumDate` and `DayRangeMaximumDate` properties.

### Looping
You can specify the behaviour of the Calendar when trying to navigate outside the bounds of the day range by changing the `NavigationLoopMode` property.