# Modifier Methods

## Start Of Day
Set time `00:00:00` of the day.

    $today->jalali('1399/01/15 11:22:00')->startOfDay()->format('yyyy/MM/dd hh:mm:ss'); // 1399/01/15 00:00:00

## End Of Day
Set time `23:59:59` of the day.

    $today->jalali('1399/01/15 11:22:00')->endOfDay()->format('yyyy/MM/dd hh:mm:ss'); // 1399/01/15 23:59:59
