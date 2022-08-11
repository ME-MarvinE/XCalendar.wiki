* When setting the value of [`DayNameTemplate`](CalendarView-Properties#DayNameTemplate), in some cases, the `DataTemplate`'s `x:DataType` property needs to be set in order for Converters or DataTriggers to work. [Maui Issue](https://github.com/dotnet/maui/issues/8182)?

* [`AutoRows`](Calendar-Properties#AutoRows) must be set before [`Rows`](Calendar-Properties#Rows) so that the CalendarView initialises the page correctly with the given [`Rows`](Calendar-Properties#Rows) value.

* Custom Controls such as the `CalendarDayView` bind to themselves using the `{x:Reference}` markup extension using "This" as their name. Nesting these custom views inside others with the same name may lead to inconsistent bindings.  
  * The following code returns `SomeCustomView` instead of `SomeView` for the BindingContext of `Text`.
  ```xaml
  <SomeView x:Name="This">
    <SomeCustomView Text={Binding ., Source={x:Reference This}}/>
  </SomeView>
  ```
  One workaround is to explicitly set the binding context of 'SomeCustomView'. This will be fixed in 4.1.