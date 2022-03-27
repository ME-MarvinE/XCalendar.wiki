### More complex examples can be found in the sample app by navigating to the 'Examples' page from the flyout menu.


## Individual Days
If you want to change the properties of an individual day in any way, you can set the `CalendarDayView.DayTemplate` property. Most often this will be a [[CalendarDayView]].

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

### Changing the `BackgroundColor` and `TextColor` and `BorderColor` of a selected day:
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


### Changing the `BackgroundColor` and `TextColor` and `BorderColor` of a normal day:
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
    <xc:CalendarView.DayTemplate>

</xc:CalendarView>
```

### Changing the `BackgroundColor` and `TextColor` and `BorderColor` of multiple states of days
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
                TodayMonthBorderColor="Pink"
                TodayTextColor="White"
                OutOfRangeBackgroundColor="Transparent"
                OutOfRangeBorderColor="Red"
                OutOfRangeTextColor="Red"/>
        </DataTemplate>
    <xc:CalendarView.DayTemplate>

</xc:CalendarView>
```

### Changing the `BackgroundColor` and `TextColor` and `BorderColor` of a selected day using custom logic ([Data Triggers](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/triggers#data-triggers))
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
                             <DataTrigger TargetType="{x:Type xc:CalendarDayView}" Binding="{Binding IsToggled, Source={x:Reference DarkModeSwitch}}" Value="True">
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