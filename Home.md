Welcome to the ICalendarNet wiki!

# Base Types
## CalendarObject
Object of a calendar, holds different properties and sub-calendarobjects

## CalendarOccurableObject
CalendarObject that holds a DateTimeStart (DateTimeOffset?)

## CalendarRecurrableObject
CalendarOccurableObject with an [RRULE](https://datatracker.ietf.org/doc/html/rfc5545#section-3.3.10) that can repeat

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
Specific Properties:
* TimezoneOffsetFrom: string (offset of previous timezone)
* TimezoneOffsetTo: string (offset of current timezone)
* TimezoneName: string

## [CalendarEvent](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.1)
CalendarRecurrableObject for main calendar events

## [CalendarFreeBusy](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.4)
CalendarOccurableObject to specify calendar availability
Specific Properties:
* GetFreeBusy(): returns CalendarPeriod when active

## [CalendarJournal](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.3)
CalendarRecurrableObject 
Specific Properties:
* Descriptions: IEnumerable<string>?

## [CalendarTimeZone](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.5)
CalendarObject to hold the different CalendarDaylight and CalendarStandard objects
Specific Properties:
* TimeZoneId: string to reference this timzone in the different datetime fields

## [CalendarTodo](https://datatracker.ietf.org/doc/html/rfc5545#section-3.6.2)
CalendarRecurrableObject object for todo's
Specific Properties:
* Status: string
* Due: DateTimeOffset?