### The following examples can be found in the [Sample App](https://github.com/ME-MarvinE/XCalendar/wiki/Sample-App#Examples):
* **Event Calendar**
* **Custom DatePicker Dialog**
* **Date Selection**
* **Using CalendarDayView**


## Individual Days
Changing the properties of an individual day can be done by setting the [DayTemplate](https://github.com/ME-MarvinE/XCalendar/wiki/CalendarView/#DayTemplate) property in the CalendarView. Most often this will be a [[CalendarDayView]].

### Skeleton
The following examples have this structure:
```xaml
<ContentPage 
    xmlns="http://xamarin.com/schemas/2014/forms" 
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml" 
    x:Class="XCalendarSample.Views.MainPage"
    xmlns:xc="clr-namespace:XCalendar;assembly=XCalendar"
    xmlns:xcModels="clr-namespace:XCalendar.Models;assembly=XCalendar">

    (Example goes here)

</ContentPage>
```

### Changing the `BackgroundColor`, `TextColor`, `BorderColor` of a selected day:
Example is inside a [skeleton](#skeleton).
```xaml
<xc:CalendarView x:Name="MainCalendarView">

    <xc:CalendarView.DayTemplate>
        <DataTemplate x:DataType="{x:Type xcModels:CalendarDay}">
            <xc:CalendarDayView
                CalendarView="{Binding ., Source={x:Reference MainCalendarView}}"
                DateTime="{Binding DateTime}"
                SelectedBackgroundColor="Orange"
                SelectedBorderColor="Blue"
                SelectedTextColor="Green"/>
        </DataTemplate>
    <xc:CalendarView.DayTemplate>

</xc:CalendarView>
```


### Changing the `BackgroundColor`, `TextColor`, `BorderColor` of a normal day:
Example is inside a [skeleton](#skeleton).
```xaml
<xc:CalendarView x:Name="MainCalendarView">

    <xc:CalendarView.DayTemplate>
        <DataTemplate x:DataType="{x:Type xcModels:CalendarDay}">
            <xc:CalendarDayView
                CalendarView="{Binding ., Source={x:Reference MainCalendarView}}"
                DateTime="{Binding DateTime}"
                CurrentMonthBackgroundColor="Black"
                CurrentMonthBorderColor="Blue"
                CurrentMonthTextColor="White"/>
        </DataTemplate>
    </xc:CalendarView.DayTemplate>

</xc:CalendarView>
```

### Changing the `BackgroundColor`, `TextColor`, `BorderColor` of multiple states of days
Example is inside a [skeleton](#skeleton).
```xaml
<xc:CalendarView x:Name="MainCalendarView">

    <xc:CalendarView.DayTemplate>
        <DataTemplate x:DataType="{x:Type xcModels:CalendarDay}">
            <xc:CalendarDayView
                CalendarView="{Binding ., Source={x:Reference MainCalendarView}}"
                DateTime="{Binding DateTime}"
                CurrentMonthBackgroundColor="Black"
                CurrentMonthBorderColor="Transparent"
                CurrentMonthTextColor="White"
                OtherMonthBackgroundColor="Transparent"
                OtherMonthBorderColor="Transparent"
                OtherMonthTextColor="Transparent"
                TodayBackgroundColor="Gray"
                TodayBorderColor="Pink"
                TodayTextColor="White"
                OutOfRangeBackgroundColor="Transparent"
                OutOfRangeBorderColor="Red"
                OutOfRangeTextColor="Red"/>
        </DataTemplate>
    </xc:CalendarView.DayTemplate>

</xc:CalendarView>
```

### Changing the `BackgroundColor`, `TextColor` of a selected day using custom logic ([Triggers](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/triggers))
Example is inside a [skeleton](#skeleton).
```xaml
<Switch x:Name="DarkModeSwitch"/>

<xc:CalendarView x:Name="MainCalendarView">

    <xc:CalendarView.DayTemplate>
        <DataTemplate x:DataType="{x:Type xcModels:CalendarDay}">
            <xc:CalendarDayView
                CalendarView="{Binding ., Source={x:Reference MainCalendarView}}"
                DateTime="{Binding DateTime}">

                <xc:CalendarDayView.Style>
                    <Style TargetType="{x:Type xc:CalendarDayView}">
                        <Setter Property="CurrentMonthBackgroundColor" Value="White">
                        <Setter Property="CurrentMonthTextColor" Value="Black">

                        <Style.Triggers>
                            <DataTrigger
                                 TargetType="{x:Type xc:CalendarDayView}"
                                 Binding="{Binding IsToggled, Source={x:Reference DarkModeSwitch}}"
                                 Value="True">
                                    <Setter Property="CurrentMonthBackgroundColor" Value="Black">
                                <Setter Property="CurrentMonthTextColor" Value="White">
                            </DataTrigger>
                        </Style.Triggers>

                    </Style>
                </xc:CalendarDayView.Style>

            </xc:CalendarDayView>
        </DataTemplate>
    </xc:CalendarView.DayTemplate>

</xc:CalendarView>
```