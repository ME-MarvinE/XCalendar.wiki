## Features

* Multi-range selection?
* Expose a property that lets you see all the ranges of dates that are consecutively selected. e.g 25th = 28th or 4th - 7th. This will make it easier to use templates to for example connect them.
* Better documentation of DayOfWeek extensions and DateTime extensions.

## Improvements

* Better customisability for DayView. Currently there are 5 states to choose from and they are set in the code behind, overriding any bindings. Each state also only has a Color, BackgroundColor, and Command property. Preferably the user would instead be able to specify a style or ControlTemplate for each of these states. They would also be able to create multiple custom states.

## MAUI
I plan to get this into the [MAUI Community Toolkit](https://github.com/CommunityToolkit/Maui).
Follow the discussion [here](https://github.com/CommunityToolkit/Maui/discussions/265).