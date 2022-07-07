# Xamarin Forms

#### Install the NuGet package
* https://www.nuget.org/packages/XCalendar.Forms/

#### Add the following xmlns to your page or view
```xaml
xmlns:xcViews="clr-namespace:XCalendar.Forms.Views;assembly=XCalendar.Forms"
```

#### Now you can start using the CalendarView
```xaml
<ContentPage 
    xmlns="http://xamarin.com/schemas/2014/forms"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="XCalendarFormsSample.Views.PlaygroundPage"
    xmlns:xcViews="clr-namespace:XCalendar.Forms.Views;assembly=XCalendar.Forms">

    <xcViews:CalendarView/>

</ContentPage>
```

# .NET MAUI

#### Install the NuGet package (Make sure 'Include prerelease' is ticked if trying to find this manually)
* https://www.nuget.org/packages/XCalendar.Maui/

#### Add the following xmlns to your page or view
```xaml
xmlns:xcViews="clr-namespace:XCalendar.Maui.Views;assembly=XCalendar.Maui"
```

#### Now you can start using the CalendarView
```xaml
<ContentPage 
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="XCalendarMauiSample.Views.PlaygroundPage"
    xmlns:xcViews="clr-namespace:XCalendar.Maui.Views;assembly=XCalendar.Maui">

    <xcViews:CalendarView/>

</ContentPage>
```