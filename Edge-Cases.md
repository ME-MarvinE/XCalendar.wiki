* When setting the value of [`DayNameTemplate`](CalendarView#DayNameTemplate), in some cases, the `DataTemplate`'s `x:DataType` property needs to be set in order for Converters or DataTriggers to work.

* [`AutoRows`](CalendarView#AutoRows) must be set before [`Rows`](CalendarView#Rows) so that the CalendarView initialises the page correctly with the given [`Rows`](CalendarView#Rows) value.