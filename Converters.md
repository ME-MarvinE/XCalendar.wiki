## StringCharLimitConverter  
  
Truncates the end of the binded string until its length is equal to the number specified in the ConverterParameter. Useful for displaying days of the week.  

In this example:
```xaml
<Label Text="{Binding StartOfWeekString, Converter={StaticResource StringCharLimitConverter}, ConverterParameter=3}"/>
``` 
* "Monday" would give "Mon"
* "Tuesday" would give "Tue"
* "Wednesday" would give "Wed"
* "Th" would give "Th"
  
## EnumToStringConverter  
  
Converts the binded enum to its string representation.