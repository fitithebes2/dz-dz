# dz-dz
from datetime import datetime

day = int(input("Введіть день: "))
month = int(input("Введіть місяць: "))

current_year = datetime.now().year

filename = "birthdays.txt"

with open(filename, "w", encoding="utf-8") as f:
    f.write(f"Date: {day}.{month}\n\n")

    for year in range(current_year, current_year + 20):
        date = datetime(year, month, day)
        weekday = date.strftime("%A")   # день тижня англійською
        f.write(f"{day:02d}.{month:02d}.{year} — {weekday}\n")

print(f"Файл '{filename}' створено!")
