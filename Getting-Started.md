# .NET

#### Install the NuGet package
* https://www.nuget.org/packages/XCalendar.Core/

#### Now you can use the Calendar
```C#
public Calendar<CalendarDay> Calendar { get; set; } = new Calendar<CalendarDay>();
```

# Xamarin Forms

#### Install the NuGet package
* https://www.nuget.org/packages/XCalendar.Forms/

#### Create a Calendar in your ViewModel
```C#
public Calendar<CalendarDay> Calendar { get; set; } = new Calendar<CalendarDay>();
```

#### Add the following xmlns to your page or view
```xaml
xmlns:xcViews="clr-namespace:XCalendar.Forms.Views;assembly=XCalendar.Forms"
```

#### Bind to the properties of your Calendar
```xaml
<ContentPage 
    xmlns="http://xamarin.com/schemas/2014/forms"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="XCalendarFormsSample.Views.PlaygroundPage"
    xmlns:xcViews="clr-namespace:XCalendar.Forms.Views;assembly=XCalendar.Forms">

    <xcViews:CalendarView
        Days="{Binding Calendar.Days}"
        DaysOfWeek="{Binding Calendar.DayNamesOrder}"
        NavigatedDate="{Binding Calendar.NavigatedDate}"/>

</ContentPage>
```

# .NET MAUI

#### Install the NuGet package (Make sure 'Include prerelease' is ticked if trying to find this manually)
* https://www.nuget.org/packages/XCalendar.Maui/

#### Create a Calendar in your ViewModel
```C#
public Calendar<CalendarDay> Calendar { get; set; } = new Calendar<CalendarDay>();
```

#### Add the following xmlns to your page or view
```xaml
xmlns:xcViews="clr-namespace:XCalendar.Maui.Views;assembly=XCalendar.Maui"
```

#### Bind to the properties of your Calendar
```xaml
<ContentPage 
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="XCalendarMauiSample.Views.PlaygroundPage"
    xmlns:xcViews="clr-namespace:XCalendar.Maui.Views;assembly=XCalendar.Maui">

    <xcViews:CalendarView
        Days="{Binding Calendar.Days}"
        DaysOfWeek="{Binding Calendar.DayNamesOrder}"
        NavigatedDate="{Binding Calendar.NavigatedDate}"/>

</ContentPage>
```