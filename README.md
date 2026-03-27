# calender.py
import calendar
from datetime import date

year = int(input("Enter year : "))
month = int(input("Enter month : "))
day= int(input("Enter date : "))

print(calendar.month(year, month))

try:
    d = date(year, month, day)
    date_name = d.strftime("%A")
    print(f"Selected Date: {date}/{month}/{year}")
    print(f"DAY: *** {date_name.upper()} ***")
except ValueError:
    print(f"Date {date}/{month}/{year} is INVALID")
