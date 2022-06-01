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