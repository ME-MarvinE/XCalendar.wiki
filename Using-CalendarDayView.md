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