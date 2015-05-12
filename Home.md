# Welcome to the pharo-ical wiki!
## Examples
Here are some basic examples of what you can do with this library:

### Create an ICCalendar object:
The easiest way to get an ICCalendar object from an existing file is the following:
~~~
iCal := ICCalendarHandParser parseCalendarFile: (FileLocator home / 'path' / 'to' / 'your' / 'calendar.ics').
~~~

It's also possible to create an ICCalendar object from an iCal on a remote server:
~~~
iCal := c := ICCalendarHandParser parseCalendarFileAtUrl: 'http://www.foo.com/bar.ics
~~~
Others methods exists, check ICCalendarHandParser class side messages!

### Accessing elements of an ICCalendar
From an ICCalendar object, you can access:

~~~
iCal events.
iCal categories.
iCal freeBusy.
iCal journals.
iCal todos.
iCal timezones.
~~~

or even all components in a single collection:
~~~
iCal components. "This return an Array containing events, todos, journals, timezones and free busy"
~~~

### Manipulating ICCalendar components:
It's possible to iterate over events (for example) using this message:
~~~
iCal eventsDo: aBlock. "aBlock take 1 parameter"
~~~

If you want to sort events chronologically you will probably do something like:
~~~
events := iCal events.
events sort: [ :x :y | x start < y start ].
"Do something with events here"
~~~

### Exporting an ICCalendar:
You can export an ICCalendar object as a String using ICCalendarExporter class:
~~~
exporter := ICCalendarExporter calendar: iCal.
exporter export.
iCalAsString := exporter contents.
~~~