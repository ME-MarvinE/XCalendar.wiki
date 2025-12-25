## Features (Xamarin Forms/Maui)
* YearView
* DecadeView
* CenturyView
* Default feature-based calendar controls such as "EventCalendar"/"AppointmentCalendar"
* Default calendar control that exposes many customisation properties, making the calendar easier to use out-of-the-box instead of requiring usage of templates and styles.
* Some type of time schedule control? [Discussion 153](https://github.com/ME-MarvinE/XCalendar/discussions/153)
* `Culture`/`Locale` property for CalendarView
* Default implementation of selection and navigation commands, making the calendar easier to use out-of-the-box.
* Day, Month, and year properties as an alternative to NavigatedDate.

## Misc
* Remove `DayState` from XCalendar.Core. It's only used by DayView in XCalendar.[Forms/Maui] so it should be specific to those packages.
* Remove "PropertyChanged" event from models in XCalendar.Core and instead add implementations in the platform-specific code

## Maui Community Toolkit
Follow the discussion for moving XCalendar into the Maui Community Toolkit [here](https://github.com/CommunityToolkit/Maui/discussions/265).