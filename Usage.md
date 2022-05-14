## Install the NuGet package depending on your target platform
  * https://www.nuget.org/packages/XCalendar.Forms/
  * https://www.nuget.org/packages/XCalendar.Maui/
  
## Add the following xmlns to your page
```xaml
xmlns:xc="clr-namespace:XCalendar.Forms;assembly=XCalendar.Forms"
```
## Now you can start using the CalendarView
```xaml
<ContentPage 
    xmlns="http://xamarin.com/schemas/2014/forms" 
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml" 
    x:Class="XCalendarSample.Views.MainPage"
    xmlns:xc="clr-namespace:XCalendar.Forms;assembly=XCalendar.Forms">

    <xc:CalendarView/>

</ContentPage>
```