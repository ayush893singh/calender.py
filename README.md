## Calendar & Day Finder (Python)
A simple Python program that displays a monthly calendar and finds the day of the week for a given date.

## Technologies Used
Built-in modules:
calendar – to display the monthly calendar
datetime – to validate date and get the day name

##  How It Works
The user inputs:
Year
Month
Day
The program:
Displays the calendar for the entered month
Validates the entered date using datetime.date
If valid:
Finds the day (e.g., Monday, Tuesday)
Prints it in uppercase format
If invalid:
Shows an error message

## Code
```
import calendar
from datetime import date

year = int(input("Enter year : "))
month = int(input("Enter month : "))
day = int(input("Enter date : "))

print(calendar.month(year, month))

try:
    d = date(year, month, day)
    date_name = d.strftime("%A")
    print(f"Selected Date: {day}/{month}/{year}")
    print(f"DAY: *** {date_name.upper()} ***")
except ValueError:
    print(f"Date {day}/{month}/{year} is INVALID")
```

## Output
```
Enter year : 2026
Enter month : 4
Enter date : 2

     April 2026
Mo Tu We Th Fr Sa Su
       1  2  3  4  5
 6  7  8  9 10 11 12
13 14 15 16 17 18 19
20 21 22 23 24 25 26
27 28 29 30

Selected Date: 2/4/2026
DAY: *** THURSDAY ***
```

## Author
Ayush Singh
[GitHub: https://github.com/ayush893singh](https://github.com/ayush893singh)
