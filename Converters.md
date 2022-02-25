## StringCharLimitConverter  
  
Truncates the end of the binded string until its length is equal to the number specified in the ConverterParameter. Useful for displaying days of the week.  

In this example:
```xaml
<ContentPage 
    xmlns="http://xamarin.com/schemas/2014/forms" 
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml" 
    x:Class="XCalendarSample.Views.MainPage"
    xmlns:xcConverters="clr-namespace:XCalendar.Converters;assembly=XCalendar">

    <ContentPage.Resources>
        <xcConverters:StringCharLimitConverter x:Key="StringCharLimitConverter"/>
    </ContentPage.Resources>

    <Label Text="{Binding MyString, Converter={StaticResource StringCharLimitConverter}, ConverterParameter=3}"/>

</ContentPage>
``` 
* "Never" = "Nev"
* "Gonna" = "Gon"
* "Give" = "Giv"
* "You" = "You"
* "Up" = "Up"
  
## EnumToStringConverter  
  
Converts the binded enum to its string representation.