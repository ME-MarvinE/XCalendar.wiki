### Install the NuGet package depending on your target platform
  * https://www.nuget.org/packages/XCalendar.Forms/
  * https://www.nuget.org/packages/XCalendar.Maui/
  
### Add the following xmlns to your page
#### Forms
```xaml
xmlns:xcViews="clr-namespace:XCalendar.Forms.Views;assembly=XCalendar.Forms"
```
#### Maui
```xaml
xmlns:xcViews="clr-namespace:XCalendar.Maui.Views;assembly=XCalendar.Maui"
```
### Now you can start using the CalendarView
#### Forms
```xaml
<ContentPage 
    xmlns="http://xamarin.com/schemas/2014/forms"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="XCalendarFormsSample.Views.PlaygroundPage"
    xmlns:xcViews="clr-namespace:XCalendar.Forms.Views;assembly=XCalendar.Forms">

    <xcViews:CalendarView/>

</ContentPage>
```
#### Maui
```xaml
<ContentPage 
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="XCalendarMauiSample.Views.PlaygroundPage"
    xmlns:xcViews="clr-namespace:XCalendar.Maui.Views;assembly=XCalendar.Maui">

    <xcViews:CalendarView/>

</ContentPage>
```