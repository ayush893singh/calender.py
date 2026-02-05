# calender.py
import calendar
from datetime import date

year = int(input("Enter year: "))
month = int(input("Enter month: "))
day = int(input("Enter day: "))

print(calendar.month(year, month))

try:
    d = date(year, month, day)
    day_name = d.strftime("%A")
    print(f"Selected Date: {day}/{month}/{year}")
    print(f"DAY: *** {day_name.upper()} ***")
except ValueError:
    print(f"Date {day}/{month}/{year} is INVALID")
