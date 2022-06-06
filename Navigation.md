# From UI
Navigation can be performed on the Calendar by tapping on the backwards and forwards arrows at the top.  

# From Code
Navigation can be performed by executing the [`NavigateCalendarCommand`](CalendarView#NavigateCalendarCommand) which calls the 'NavigateCalendar' method internally.  
Navigation can also be performed by changing the [`NavigatedDate`](CalendarView#NavigatedDate) property.

# Navigation Options

### Navigation Amount
You can change the time unit the calendar navigates in by changing the [`NavigationTimeUnit`](CalendarView#NavigationTimeUnit) property.  
You can change the amount the forwards and backwards arrows navigate by by changing the [`BackwardsNavigationAmount`](CalendarView#BackwardsNavigationAmount) and [`ForwardsNavigationAmount`](CalendarView#ForwardsNavigationAmount) properties.  
For example:  
* `NavigationTimeUnit.Day` + a NavigationAmount of 15 will move the calendar 15 days forward.
* `NavigationTimeUnit.Day` + a NavigationAmount of -15 will move the calendar 15 days backward.
* `NavigationTimeUnit.Month` + a NavigationAmount of 3 will move the calendar 3 months forward.
* `NavigationTimeUnit.Year` + a NavigationAmount of -8 will move the calendar 8 years backward.

### Limiting
Navigation can be limited to a specific range of dates by changing the [`NavigationLowerBound`](CalendarView#NavigationLowerBound) and [`NavigationUpperBound`](CalendarView#NavigationUpperBound) properties.

### Looping
You can specify the behaviour of the CalendarView when trying to navigate outside the bounds defined by [`NavigationLowerBound`](CalendarView#NavigationLowerBound) and [`NavigationUpperBound`](CalendarView#NavigationUpperBound) by changing the [`NavigationLoopMode`](CalendarView#NavigationLoopMode) property.