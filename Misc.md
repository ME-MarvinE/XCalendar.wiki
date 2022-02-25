# Misc  
  
## Extensions  
Namespace: `XCalendar.Extensions`  
  
#### DateTimeExtensions
A set of very useful methods for acquiring collections of dates related to a Calendar.  
  
#### DayOfWeekExtensions
Contains methods for getting different orders of the days of the week.  
  
## Controls  
Namespace: `XCalendar`  
#### FramedLabel  
This is just a `Frame` exposing the properties of a `Label` it contains.  
  
## Converters  
Namespace: `XCalendar.Converters`  
#### StringCharLimitConverter  
Truncates the end of the binded string until its length is equal to the number specified in the ConverterParameter. Useful for displaying days of the week.  
```xaml
<Label Text="{Binding StartOfWeek, Converter={StaticResource StringCharLimitConverter}, ConverterParameter=3}"/>
"Monday" would give "Mon"
"Tuesday" would give "Tue"
"Wednesday" would give "Wed"
```
#### EnumToStrngConverter  
Converts the binded enum to its string representation.  