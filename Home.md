Welcome to the ICalendarNet wiki!

# Base Types
## CalendarObject

## CalendarOccurableObject

## CalendarRecurrableObject

# Types
## Calendar
Main calendar class that holds CalendarObjects

## [CalendarAlarm](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.6)
CalendarObject for setting alarms
Specific Properties:
* Action: enum AlarmAction can be AUDIO, DISPLAY, EMAIL
* Trigger: class that holds TimeValue (TimeSpan?) and DateValue (DateTimeOffset?)
* Duration: TimeSpan?
* Repeat: bool

## [CalendarDaylight](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.5) & [CalendarStandard](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.5)
CalendarRecurrableObject for setting the different active timezones of that calendar

## [CalendarEvent](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.1)
CalendarRecurrableObject for main calendar events

## [CalendarFreeBusy](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.4)
CalendarOccurableObject to specify calendar availability

## [CalendarJournal](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.3)
CalendarRecurrableObject 

## [CalendarTimeZone](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.5)
CalendarObject to hold the different CalendarDaylight and CalendarStandard objects

## [CalendarTodo](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.2)
CalendarRecurrableObject object for todo's